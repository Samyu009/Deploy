
pipeline {
    agent any

    triggers {
        githubPush()
    }

    environment {
        IMAGE_NAME = 'webApp'
        CONTAINER_NAME = 'webApp cont'
        HOST_PORT = '8081'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm https://github.com/Samyu009/prepareN.git
            }
        }

        stage('Validate Files') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    test -f Dockerfile
                    echo "All required files are available"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${webApp}:${2000} .
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f ${webApp cont} || true

                    docker run -d \
                      --name ${webApp cont} \
                      --restart unless-stopped \
                      -p ${8081}:80 \
                      ${WebApp}:${2000}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker ps
                    echo "Application deployed successfully"
                '''
            }
        }
    }
}
