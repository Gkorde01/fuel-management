pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }    

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking application source code'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t fuel-management:v2 .'
            }
        }

        stage('Test Application') {
            steps {
                sh 'docker run --rm fuel-management:v2 python -c "import app; print(\'Application test passed\')"'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f fuel-app || true'
                sh 'docker run -d --name fuel-app -p 5000:5000 fuel-management:v2'
            }
        }
    }
}
