pipeline {
    agent any

    environment {
        DEPLOY_SERVER = '172.31.15.74'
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
        echo 'Validating website files'

        sh '''
            test -f index.html
            grep -q '<html' index.html
            grep -q '<style>' index.html

            echo "Website validation successful"
        '''
    }
}

stage('Deploy') {
    steps {
        echo 'Deploying website to EC2'

        sshagent(credentials: ['deployment-ssh-keys']) {
            sh '''
                scp -o StrictHostKeyChecking=yes \
                index.html \
                deploy@$DEPLOY_SERVER:$DEPLOY_PATH/
            '''
        }
    }
}

    }

    post {
        success {
            echo 'Website deployment is successful!'
        }

        failure {
            echo 'Website deployment failed!'
        }
    }
}
