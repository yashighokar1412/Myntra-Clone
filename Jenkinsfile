
pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                    $SONAR_SCANNER_HOME/bin/sonar-scanner
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SonarQube analysis completed!'
        }
        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
