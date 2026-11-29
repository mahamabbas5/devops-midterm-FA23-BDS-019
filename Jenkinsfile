
pipeline {
    agent any

    environment {
        STUDENT_ID = 'FA23-BDS-019'
        IMAGE_NAME = 'syedamahamzaidi/midterm-api'
        CONTAINER_NAME = 'midterm-api'
        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                sh '''
                    echo "Student ID: ${STUDENT_ID}"
                    echo "Git Commit: ${GIT_COMMIT}"
                    echo "Latest training dataset:"
                    wc -l dataset/train.csv
                '''
            }
        }

        stage('Install Dependencies and Train Model') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE:/app" \
                      -w /app \
                      -e GIT_COMMIT="$GIT_COMMIT" \
                      python:3.12-slim \
                      sh -c "pip install --no-cache-dir -r requirements.txt && python train.py"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIALS}",
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKERHUB_PASSWORD" | docker login \
                          -u "$DOCKERHUB_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy on EC2') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --restart unless-stopped \
                      --name ${CONTAINER_NAME} \
                      -p 8000:8000 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Test API') {
            steps {
                sh '''
                    sleep 5

                    echo "Checking health endpoint..."
                    curl --fail --retry 5 --retry-delay 2 \
                      http://localhost:8000/health

                    echo "Checking metrics endpoint..."
                    curl --fail --retry 5 --retry-delay 2 \
                      http://localhost:8000/metrics

                    echo "API tests completed successfully."
                '''
            }
        }
    }

    post {
        success {
            script {
                emailext(
                    to: 'qasimalik@gmail.com',
                    subject: "FA23-BDS-019 - Jenkins Build #${BUILD_NUMBER} - SUCCESS",
                    body: """
Hello Sir,

The DevOps midterm pipeline completed successfully.

Student ID: FA23-BDS-019
Build Number: ${BUILD_NUMBER}
Build Status: ${currentBuild.currentResult}
Git Commit: ${GIT_COMMIT}
Docker Image: syedamahamzaidi/midterm-api:${BUILD_NUMBER}
API Metrics: http://16.192.176.80:8000/metrics
Build URL: ${BUILD_URL}

The model was trained using the latest committed training dataset, the Docker image was built and pushed, and the application was redeployed on EC2.

Regards,
FA23-BDS-019
"""
                )
            }
        }

        failure {
            script {
                emailext(
                    to: 'qasimalik@gmail.com',
                    subject: "FA23-BDS-019 - Jenkins Build #${BUILD_NUMBER} - FAILED",
                    body: """
The DevOps midterm pipeline failed.

Student ID: FA23-BDS-019
Build Number: ${BUILD_NUMBER}
Git Commit: ${GIT_COMMIT}
Build URL: ${BUILD_URL}

Please check the Jenkins console output for details.
"""
                )
            }
        }
    }
}

