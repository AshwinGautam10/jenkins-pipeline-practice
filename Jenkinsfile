pipeline {
    agent {
        label 'vinod'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
                echo 'Hello Jenkins! Automatic build triggered by GitHub webhook.'
                sh 'whoami'
                sh 'hostname'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'java -version'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application deployed successfully!'
            }
        }
    }
}
