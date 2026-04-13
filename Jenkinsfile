pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "django-demo-app"
        CONTAINER_NAME = "django-demo-container"
        PORT = "8000"
    }

    stages {
        stage('Checkout Code') {
            steps {
                // Pull code from GitHub
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    echo "Building the Docker image..."
                    sh "docker build -t ${DOCKER_IMAGE}:latest ."
                }
            }
        }

        stage('Deploy Container') {
            steps {
                script {
                    echo "Removing old container if it exists..."
                    sh "docker rm -f ${CONTAINER_NAME} || true"

                    echo "Running new container..."
                    // Run the container on the Jenkins host machine
                    sh "docker run -d -p ${PORT}:8000 --name ${CONTAINER_NAME} ${DOCKER_IMAGE}:latest"
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline finished. Cleaning up unused Docker images..."
            sh "docker image prune -f"
        }
    }
}