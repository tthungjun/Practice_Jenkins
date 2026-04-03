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
                sh 'chmod +x ./gradlew'
            }
        }
        stage('3. Build') {
            steps {
                shContext: './gradlew clean build'
            }
        }
    } // 👈 stages 블록이 여기서 끝납니다.

    post { // 👈 post는 stages와 같은 레벨에 있어야 합니다.
        success {
            echo '🎉 Jenkins Build Success!'
        }
        failure {
            echo '❌ Build Failed!'
        }
    }
}