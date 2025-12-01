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
                // Checkout your GitHub repo with main branch
                git branch: 'main', url: 'https://github.com/snikithag/fullcicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                // Dockerfile is now in the repo root
                bat "docker build -t %IMAGE_NAME%:%IMAGE_TAG% ."
            }
        }

        stage('Push Docker Image') {
            steps {
                // Docker Hub credentials configured in Jenkins (ID: dockerhub-cred)
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat "docker login -u %DOCKER_USER% -p %DOCKER_PASS%"
                    bat "docker push %IMAGE_NAME%:%IMAGE_TAG%"
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                // Deploy using kubeconfig; skip validation if needed
                bat "set KUBECONFIG=%KUBECONFIG_PATH% && kubectl apply -f deployment.yaml --validate=false"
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
