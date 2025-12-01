pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/iam-mangalajagadeesh/jenkins-ci-cd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t myapp:latest .'
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    // Stop old container if exists
                    sh '''
                        docker stop myapp-container || true
                        docker rm myapp-container || true
                    '''

                    // Run new container
                    sh 'docker run -d -p 5000:5000 --name myapp-container myapp:latest'
                }
            }
        }
    }
}
