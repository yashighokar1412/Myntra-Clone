
stage('SonarQube Code Analysis') {
    steps {
        script {
            def scannerHome = tool 'sonar'

            withSonarQubeEnv('sonar') {
                sh """
                    ${scannerHome}/bin/sonar-scanner \
                    -Dsonar.projectKey=myntra \
                    -Dsonar.projectName=Myntra-Clone \
                    -Dsonar.projectVersion=1.0 \
                    -Dsonar.sources=src \
                    -Dsonar.exclusions=**/node_modules/**,**/build/**,**/public/** \
                    -Dsonar.sourceEncoding=UTF-8
                """
            }
        }
    }
}
