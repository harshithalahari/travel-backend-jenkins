pipeline {
    agent any

    environment {
        BACKEND_REPO = 'https://github.com/harshithalahari/travel-backend-jenkins.git'
    }

    stages {
        stage('Clone Backend') {
            steps {
                echo 'Cloning backend repository...'
                bat 'git clone %BACKEND_REPO% backend || echo Already cloned'
            }
        }

        stage('Build Backend') {
            steps {
                echo 'Building backend using Maven...'
                bat 'cd backend && mvnw clean package -DskipTests'
            }
        }
    }

    post {
        success {
            echo '✅ Build successful!'
        }
        failure {
            echo '❌ Build failed.'
        }
    }
}
