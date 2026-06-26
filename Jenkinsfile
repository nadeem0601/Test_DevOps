pipeline {
    agent any
    
    tools {
        dockerTool 'default'
    }
    
    stages {
        stage('Clone Code') {
            steps {
                echo 'Code successfully fetched from GitHub...'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image...'
                sh "docker build -t nadeem0601/my-devops-app:latest ."
            }
        }
    }
}
