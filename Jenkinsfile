pipeline {
    agent any

    tools {
        git 'Default'
        gradle 'Gradle'
    }

    stages {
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
