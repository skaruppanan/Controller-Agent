pipeline {

    agent {
        label 'linux'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'ls -la'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh '''
                sudo cp index.html /usr/share/nginx/html/index.html
                '''
            }
        }
    }
}
