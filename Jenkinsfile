pipeline {
    agent any
    
    stages {
        stage('Fresh Clone & Build') {
            steps {
                echo 'Cloning Fresh Code and Building Docker Image...'
                // Ek hi baar mein fresh clone aur build bina kisi cache ke
                sh """
                rm -rf Test_DevOps
                git clone https://github.com/nadeem0601/Test_DevOps.git
                cd Test_DevOps
                docker build -t nadeem0601/my-devops-app:latest .
                """
            }
        }
    }
}
