pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'sajjanar/employee-website'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
            }
        }

        stage('Validate') {
            steps {
                sh 'test -f frontend/index.html'
                sh 'test -f frontend/Dockerfile'
                echo 'Website files validated'
            }
        }
       
       stage('SonarQube Analysis') {
    steps {
        withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
            sh '''
                set +x
                docker run --rm \
                  --network host \
                  -e SONAR_HOST_URL=http://localhost:9000 \
                  -e SONAR_TOKEN \
                  -v "$WORKSPACE:/usr/src" \
                  sonarsource/sonar-scanner-cli:latest
            '''
        }
    }
}

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:v1 ./frontend'
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh 'trivy image --severity HIGH,CRITICAL --exit-code 1 ${DOCKER_IMAGE}:v1'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds-clean',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:v1
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}