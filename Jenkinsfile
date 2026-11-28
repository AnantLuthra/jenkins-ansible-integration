pipeline{
    agent any
    environment{
        ANSIBLE_SERVER="68.183.82.126"
    }
    stages{
        stage("copy files to ansible server"){
            steps{
                script{
                    echo "Copying all necessary files to ansible control node..."
                    sshagent(credentials: ['ansible-server-key'], executable: '') {
                        sh "scp -o StrictHostKeyChecking=no ansible/* root@${ANSIBLE_SERVER}:/root"

                        withCredentials([sshUserPrivateKey(credentialsId: 'ec2-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]){
                            sh 'scp $keyfile root@$ANSIBLE_SERVER:/root/MyKpCLI.pem'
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
                    remote.host = ANSIBLE_SERVER
                    remote.allowAnyHosts = true
                    withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]){
                        remote.user = user
                        remote.identityFile = keyfile
                        

                        def userInput = input(
                            id: 'DeployApproval',
                            message: 'Want to install ansible requirements?',
                            parameters: [
                                choice(
                                    name: 'DEPLOY_CHOICE',
                                    choices: ['No', 'Yes'], 
                                    description: 'Select Yes to proceed with deployment'
                                )
                            ]
                        )

                        // Act accordingly based on the selection
                        if (userInput == 'Yes') {
                            echo 'User selected YES. Deploying now...'
                            sshCommand remote: remote, script: "./pre-req-install.sh"
                        }

                        sshCommand remote: remote, command: "ansible-playbook deploy-docker.yaml"
                    }
                }
            }
        }
    }
}