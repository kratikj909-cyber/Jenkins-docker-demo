pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/kratikj909-cyber/jenkins-docker-demo.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t demo-image .'
                }
            }
        }
        stage('Run Docker Container') {
            steps {
                script {
                    sh 'docker run --rm demo-image'
                }
            }
        }
    }
}
