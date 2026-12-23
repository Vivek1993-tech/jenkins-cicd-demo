
pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Downloading code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t jenkins-cicd-demo:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                bat '''
                docker rm -f jenkins-demo || exit /b 0
                docker run -d --name jenkins-demo -p 8081:3000 jenkins-cicd-demo:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline executed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }
    }
}
