
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        APP_NAME = 'jenkins-cicd-lab'
        DEPLOY_DIR = 'C:\\jenkins-lab\\deploy'
    }

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'

                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'

                bat 'if not exist index.html exit /b 1'
                bat 'echo Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'

                bat 'findstr /C:"Hello DevOps Engineer!" index.html'
                bat 'echo Application test passed'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging application'

                bat 'if not exist build mkdir build'
                bat 'copy /Y index.html build\\index.html'
                bat 'copy /Y README.md build\\README.md'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application locally'

                bat '''
                    if not exist "%DEPLOY_DIR%" mkdir "%DEPLOY_DIR%"
                    xcopy /E /I /Y build "%DEPLOY_DIR%"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployed application'

                bat 'if not exist "%DEPLOY_DIR%\\index.html" exit /b 1'
                bat 'findstr /C:"Hello DevOps Engineer!" "%DEPLOY_DIR%\\index.html"'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI/CD completed!'
        }

        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
