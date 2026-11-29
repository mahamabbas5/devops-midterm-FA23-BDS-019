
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
                    echo "Training dataset:"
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
                        credentialsId: 'dockerhub-credentials',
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
        always {
            script {
                def commitEmail = sh(
                    script: 'git log -1 --format=%ae',
                    returnStdout: true
                ).trim()

                if (commitEmail && commitEmail.contains('@') &&
                    !commitEmail.endsWith('@users.noreply.github.com')) {

                    emailext(
                        to: commitEmail,
                        subject: "FA23-BDS-019 - Jenkins Build #${BUILD_NUMBER} - ${currentBuild.currentResult}",
                        body: """
Student ID: FA23-BDS-019
Build Number: ${BUILD_NUMBER}
Build Status: ${currentBuild.currentResult}
Git Commit: ${GIT_COMMIT}
Commit Author Email: ${commitEmail}
Docker Image: ${IMAGE_NAME}:${BUILD_NUMBER}
Build URL: ${BUILD_URL}

Your GitHub commit has triggered the Jenkins pipeline.

Regards,
FA23-BDS-019
"""
                    )
                } else {
                    echo "No usable commit author email found. Notification skipped."
                }
            }
        }
    }
}

