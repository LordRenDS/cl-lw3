pipeline {
    agent any
    environment {
        PROJECT_ID = 'cl-lw3'
        CLUSTER_NAME = 'cluster-lw3'
        LOCATION = 'europe-west3'
        CREDENTIALS_ID = '5fe3b8e5-549b-4845-8dbc-c7fe4ca12523'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build image') {
            steps {
                script {
                    app = docker.build("zetzo/pipeline:${env.BUILD_ID}")
                }

            }
        }
        stage('Deploy to K8s') {
            steps {
                echo "Deployment started ..."
                sh 'ls -ltr'
                sh 'pwd'
                sh "sed -i 's/pipeline:latest/pipeline:${env.BUILD_ID}/g' deployment.yaml"
                sh "kubectl apply -f deployment.yaml"
            }
        }
    }
}
