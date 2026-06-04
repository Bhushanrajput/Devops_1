pipeline {

    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Bhushanrajput/Devops_1.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t bhushan432/devops_1:v1 .'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push bhushan432/devops_1:v1'
            }
        }

    }
}