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

                sh 'if not exist index.html exit /b 1'
                sh 'echo Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'

                sh 'findstr /C:"Hello DevOps Engineer!" index.html'
                sh 'echo Application test passed'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging application'

                sh 'if not exist build mkdir build'
                sh 'copy /Y index.html build\\index.html'
                sh 'copy /Y README.md build\\README.md'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application locally'

                sh '''
                    if not exist "%DEPLOY_DIR%" mkdir "%DEPLOY_DIR%"
                    xcopy /E /I /Y build "%DEPLOY_DIR%"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployed application'

                sh 'if not exist "%DEPLOY_DIR%\\index.html" exit /b 1'
                sh 'findstr /C:"Hello DevOps Engineer!" "%DEPLOY_DIR%\\index.html"'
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
