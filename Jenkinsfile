
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out project from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Portfolio Application'
                bat 'docker build -t harshitha-portfolio:%BUILD_NUMBER% .'
            }
        }

        stage('Verify') {
            steps {
                echo 'Verifying Docker Image'
                bat 'docker image inspect harshitha-portfolio:%BUILD_NUMBER%'
            }
        }
    }
}
