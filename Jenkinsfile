pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {

                git branch: 'main',
                url: 'https://github.com/Sangamesh080/GDJ_Project.git'

            }

        }

        stage('Install Dependencies') {

            steps {

                sh '''
                sudo python3 -m venv venv
                . venv/bin/activate
                sudo pip install -r requirements.txt
                '''

            }

        }

        stage('Run Tests') {

            steps {

                sh '''
                pytest
                '''

            }

        }

        stage('Build Docker Image') {

            steps {

                sh '''
                docker build -t flask-devops-app:01 .
                '''

            }

        }

        stage('Deploy Container') {

            steps {

                sh '''
                docker stop flask-container || true

                docker rm flask-container || true

                docker run -d \
                -p 5000:5000 \
                --name flask-container \
                flask-devops-app:01
                '''

            }

        }

    }

}
