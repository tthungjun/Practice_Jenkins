pipeline {
    agent any

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }
        stage('2. Permission') {
            steps {
                // 맥/리눅스 빌드 서버를 위해 권한 부여
                sh 'chmod +x ./gradlew'
            }
        }
        stage('3. Build') {
            steps {
                // Gradle 빌드 실행
                sh './gradlew clean build'
            }
        }
    }

    post {
        success {
            echo '🎉 Jenkins Build Success!'
        }
    }
}