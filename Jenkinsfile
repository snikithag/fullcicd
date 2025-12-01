pipeline {
    agent any
    environment {
        IMAGE_NAME = "snikithagovindu/mywebapp"
        IMAGE_TAG = "1.0"
        // Update kubeconfig path for your Windows user
        KUBECONFIG_PATH = "C:\\Users\\sniki\\.kube\\config"
    }
    stages {
        stage('Checkout') {
            steps {
                // Explicitly specify branch
                git branch: 'main', url: 'https://github.com/snikithag/fullcicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                // Use workspace path
                bat "cd C:\\Users\\sniki\\OneDrive\\Desktop\\k8s-webapp && docker build -t %IMAGE_NAME%:%IMAGE_TAG% ."
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat "docker login -u %DOCKER_USER% -p %DOCKER_PASS%"
                    bat "cd C:\\Users\\sniki\\OneDrive\\Desktop\\k8s-webapp && docker push %IMAGE_NAME%:%IMAGE_TAG%"
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat "set KUBECONFIG=%KUBECONFIG_PATH% && cd C:\\Users\\sniki\\OneDrive\\Desktop\\k8s-webapp && kubectl apply -f deployment.yaml --validate=false"
            }
        }

        stage('Verify Deployment') {
            steps {
                bat "set KUBECONFIG=%KUBECONFIG_PATH% && kubectl get pods"
                bat "set KUBECONFIG=%KUBECONFIG_PATH% && kubectl get svc"
            }
        }
    }
}

