pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/<your-username>/nginx-web-pipeline.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build('nginx-web')
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    docker.image('nginx-web').run('-p 3000:80')
                }
            }
        }
    }
}
