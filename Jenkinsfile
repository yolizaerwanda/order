pipeline {
    agent any

    tools {
        gradle 'Gradle'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                bat 'git --version'
                bat 'gradle --version'
            }
        }

        stage('Build') {
            steps {
                bat 'gradle build'
            }
        }
    }
}
