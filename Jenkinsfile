
pipeline {
    agent any

    environment {
        APP_NAME = 'note-app'
        DOCKER_IMAGE = 'note-app:latest'
        APP_DIR = '/opt/note-app'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    echo "Checking out application code..."
                    // In real scenario, use: git clone <repo_url>
                    echo "Code ready for deployment"
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    echo "Building Docker image..."
                    sh '''
                        cd ${APP_DIR}
                        docker build -t ${DOCKER_IMAGE} .
                    '''
                }
            }
        }

        stage('Deploy with Ansible') {
            steps {
                script {
                    echo "Deploying application using Ansible..."
                    sh '''
                        ansible-playbook -i localhost, -c local deploy.yml
                    '''
                }
            }
        }

        stage('Health Check') {
            steps {
                script {
                    echo "Checking application health..."
                    sh '''
                        sleep 10
                        curl -f http://localhost/api/health || exit 1
                    '''
                }
            }
        }

        stage('Verify Timestamp') {
            steps {
                script {
                    echo "Verifying live timestamp API..."
                    sh '''
                        curl http://localhost/api/timestamp | grep -o timestamp
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✓ Deployment successful!"
            echo "Application is running at http://localhost"
            echo "Timestamp updates every second at /api/timestamp"
        }
        failure {
            echo "✗ Deployment failed!"
        }
    }
}
