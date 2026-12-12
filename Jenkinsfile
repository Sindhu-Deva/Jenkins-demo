pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Application Build Started'
            }
        }

        stage('Test') {
            steps {
                echo 'Application Testing Started'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application Deployment Started'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
