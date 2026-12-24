pipeline {
    agent any

    environment {
        DEPLOY_SERVER = 'DEPLOYMENT_PRIVATE_IP'
        DEPLOY_PATH = '/var/www/html'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing website files'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    echo "Website validation successful"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['deployment-ssh-key']) {
                    sh '''
                        scp -o StrictHostKeyChecking=yes \
                        index.html style.css \
                        deploy@$DEPLOY_SERVER:$DEPLOY_PATH/
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Website deployment successful!'
        }

        failure {
            echo 'Website deployment failed!'
        }
    }
}
