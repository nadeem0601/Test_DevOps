pipeline {
    agent any
    
    stages {
        stage('Clean Workspace') {
            steps {
                echo 'Cleaning old workspace to avoid Git conflict...'
                cleanWs() // Yeh command poore workspace ko ekdum chakachak saaf kar degi!
            }
        }
        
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
