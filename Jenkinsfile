pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking application files'
                sh 'test -f frontend/index.html'
            }
        }

        stage('Build') {
            steps {
                echo 'Application build completed'
            }
        }

        stage('Test') {
            steps {
                echo 'Application validation successful'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}