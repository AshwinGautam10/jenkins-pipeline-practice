pipeline {
    agent {
        label 'vinod'
    }
    parameters {
        string(
            name: "APP_NAME",
            defaultValue: "my-app",
            description: "Enter application name"
        )
        choice(
            name: "ENVIRONMENT",
            choices: ["dev", "test", "production"],
            description: 'Select deployment environment'
        )
        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run automated tests?'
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
                echo "Selected Environment: ${params.ENVIRONMENT}"
                echo "Run Tests: ${params.RUN_TESTS}"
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
