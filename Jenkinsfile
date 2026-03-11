pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/SUMANREDDY1111/devops-java-app.git'
            }
        }

        stage('Build Jar') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t devops-java-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run --rm devops-java-app'
            }
        }
    }
}
