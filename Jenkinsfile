pipeline{
    agents any
    stages{
        stage("copy files to ansible server"){
            steps{
                script{
                    echo "Copying all necessary files to ansible control node..."
                    sshagent(credentials: ['ansible-server-key'], executable: '') {
                        sh "scp -o StrictHostKeyChecking=no ansible/* root@68.183.82.126:/root"

                        withCredentials([sshUserPrivateKey(credentialsId: 'ec2-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]){
                            sh "scp ${keyfile} root@68.183.82.126:/root/MyKpCLI.pem"
                        }
                    }
                }
            }
        }
    }
}