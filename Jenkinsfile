pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building website'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website'
                sh 'test -f index.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website'
                sh 'cp index.html /var/www/html/index.html'
                sh 'chmod 644 /var/www/html/index.html'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
