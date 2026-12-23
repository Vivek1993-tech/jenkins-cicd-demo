
pipeline {
    agent any

    stages {

        stage('Check Environment') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'echo Jenkins is running on Linux. This is my Linux Machine.'
                        sh 'whoami'
                        sh 'pwd'
                    } else {
                        bat 'echo Jenkins is running on Windows. This is my Windows Machine.'
                        bat 'whoami'
                        bat 'cd'
                    }
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'echo Building application...'
                    } else {
                        bat 'echo Building application...'
                    }
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'echo Testing application...'
                    } else {
                        bat 'echo Testing application...'
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'echo Deploying application...'
                    } else {
                        bat 'echo Deploying application...'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
ss
        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Jenkins execution finished.'
        }
    }
}
