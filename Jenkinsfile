pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
    }

    post {
        success {
            echo 'Petstore build SUCCESS'
        }
        failure {
            echo 'Petstore build FAILED'
        }
    }
}
