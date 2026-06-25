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
                // Isme hum tumhare Docker Hub username 'nadeem0601' ka use kar rahe hain
                sh "docker build -t nadeem0601/my-devops-app:latest ."
            }
        }
    }
}
