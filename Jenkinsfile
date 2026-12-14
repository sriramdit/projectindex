pipeline {
    agent any

    stages {
        stage('Check Website') {
            steps {
                sh 'ls'
                echo 'Website files found'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t mywebsite .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker rm -f mycontainer || true'
                sh 'docker run -d --name mycontainer -p 8082:80 mywebsite'
            }
        }
    }
}
