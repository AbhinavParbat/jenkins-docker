pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo "Branch Name: ${env.BRANCH_NAME}"
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building project..."
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                script {
                    if (env.BRANCH_NAME == "fail-branch") {
                        error("Test failed intentionally!")
                    }
                }
            }
        }
    }

    post {
        success {
            echo "Build SUCCESS"
        }
        failure {
            echo "Build FAILED"
        }
        always {
            echo "Pipeline completed"
        }
    }
}
