pipeline {
    agent any

    environment {
        AWS_REGION = "us-east-1"
        AWS_ACCOUNT = "210173034558"

        ECR_REPO = "${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazon.com/revision-python-app"

        IMAGE_TAG = "${ECR_REPO}:vote-v${BUILD_NUMBER}"

        APP_USER = "ubuntu"

        APP_HOST = "10.0.4.232"

        SSH_KEY_ID = "app-host-key"
    }
    
    stages {

        stage('Build and Push Image') {
            steps {
                sh '''
                    cd vote

                    aws ecr get-login-password --region ${AWS_REGION} | \
                    docker login --username AWS --password-stdin ${ECR_REPO}

                    docker build -t ${IMAGE_TAG} .

                    docker push ${IMAGE_TAG}
                '''
            }
        }

        stage('Deploy to App Server') {
            steps {
                sshagent(credentials: ["${SSH_KEY_ID}"]) {

                    sh '''
                    ssh -o StrictHostKeyChecking=no ${APP_USER}@${APP_HOST} "

                        docker pull ${IMAGE_TAG} &&

                        docker stop vote || true &&

                        docker rm vote || true &&

                        docker run -d -p 80:80 --name vote ${IMAGE_TAG}
                    "
                    '''
                }
            }
        }
    }
}
