pipeline {
    agent {
        label 'vinod'
    }
    parameters {
        string(
            name: "APP_NAME",
            default_value: "my-app",
            description: "Enter application name"
        )
    }
    stages {
        stage('Build') {
            steps {
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Job Name: ${env.JOB_NAME}"
                echo "Agent Name: ${env.NODE_NAME}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Building application: ${params.APP_NAME}"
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
