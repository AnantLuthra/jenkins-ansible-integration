pipeline{
    agent any
    stages{
        stage("copy files to ansible server"){
            steps{
                script{
                    echo "Copying all necessary files to ansible control node..."
                    sshagent(credentials: ['ansible-server-key'], executable: '') {
                        sh "scp -o StrictHostKeyChecking=no ansible/* root@68.183.82.126:/root"

                        withCredentials([sshUserPrivateKey(credentialsId: 'ec2-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]){
                            sh 'scp $keyfile root@68.183.82.126:/root/MyKpCLI.pem'
                        }
                    }
                }
            }
        }
        stage("Execute ansible playbook"){
            steps{
                script{
                    echo "Calling ansible playbook to configure ec2-instances."
                    def remote = [:]
                    remote.name = "ansible-server"
                    remote.host = "68.183.82.126"
                    remote.allowAnyHosts = true
                    withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]){
                        remote.user = user
                        remote.identityFile = keyfile
                        sshCommand remote: remote, command: "ansible-playbook deploy-docker.yaml"
                    }
                }
            }
        }
    }
}