
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Verifying Python syntax..."
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building Docker image..."
                bat 'docker build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing images to local registry..."
                bat 'docker push localhost:5000/student-demo-app:%BUILD_NUMBER%'
                bat 'docker push localhost:5000/student-demo-app:latest'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Docker image pushed successfully."
        }
    }
}
