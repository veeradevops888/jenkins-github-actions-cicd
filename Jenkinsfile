pipeline {
    agent any

    environment {
        APP_NAME = "sre-demo-app"
        IMAGE_NAME = "veeradevops888/sre-demo-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
        KUBE_NAMESPACE = "sre-platform"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running unit tests'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG app/'
            }
        }

        stage('Security Scan Placeholder') {
            steps {
                sh 'echo Run container scan here using Trivy or similar tool'
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'echo Push image to registry after docker login'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                helm upgrade --install $APP_NAME helm/sre-demo-app                   --namespace $KUBE_NAMESPACE                   --create-namespace                   --set image.repository=$IMAGE_NAME                   --set image.tag=$IMAGE_TAG
                '''
            }
        }

        stage('Post Deployment Check') {
            steps {
                sh 'kubectl rollout status deployment/$APP_NAME -n $KUBE_NAMESPACE'
            }
        }
    }
}
