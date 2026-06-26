pipeline {
    agent any
    
    stages {
        stage('Clone Code') {
            steps {
                echo 'Code successfully fetched from GitHub...'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image...'
                // Pure shell command without relying on internal tools config
                sh "docker build -t nadeem0601/my-devops-app:latest ."
            }
        }
    }
}
