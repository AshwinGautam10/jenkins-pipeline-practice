pipeline {
    agent {
        label 'agent1'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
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
