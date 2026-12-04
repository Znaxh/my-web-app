pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-web-app"
        IMAGE_TAG  = "v${env.BUILD_NUMBER}"
        KIND_CLUSTER = "my-cluster"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Load Image into Kind') {
            steps {
                sh "kind load docker-image ${IMAGE_NAME}:${IMAGE_TAG} --name ${KIND_CLUSTER}"
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    // Replace the image tag in deployment.yaml with the new build version
                    sh "sed -i 's|image: ${IMAGE_NAME}:.*|image: ${IMAGE_NAME}:${IMAGE_TAG}|g' deployment.yaml"
                    
                    // Apply updated manifest and wait for rollout to finish
                    sh "kubectl apply -f deployment.yaml"
                    sh "kubectl rollout status deployment/my-web-app-deployment"
                }
            }
        }
    }

    post {
        success {
            echo "Deployment successful! Running ${IMAGE_NAME}:${IMAGE_TAG} on Kubernetes."
        }
        failure {
            echo "Pipeline failed. Check the stage logs above."
        }
    }
}

