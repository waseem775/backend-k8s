pipeline {
    agent any

    environment {
        KUBECONFIG = credentials('kubeconfig')
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/waseem775/backend-k8s.git', branch: 'main'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('app') {
                    sh 'composer install'
                }
            }
        }

        stage('Laravel Permissions & Key') {
            steps {
                dir('app') {
                    sh 'php artisan config:clear || true'
                    sh 'php artisan key:generate || true'
                    sh 'chmod -R 775 storage bootstrap/cache || true'
                }
            }
        }

        stage('Deploy to Minikube') {
            steps {
                sh 'kubectl apply -f k8s/mysql-deployment.yaml'
                sh 'kubectl apply -f k8s/backend-deployment.yaml'
            }
        }
    }
}

