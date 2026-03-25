pipeline {

    agent any



    stages {



        stage('Build Docker Image') {

            steps {

                sh 'docker build -t myapp .'

            }

        }



        stage('Deploy to Test Environment') {

            when {

                branch 'dev'

            }

            steps {

                sh '''

                docker stop test-container || true

                docker rm test-container || true

                docker run -d -p 8081:80 --name test-container myapp

                '''

            }

        }



        stage('Deploy to Production') {

            when {

                branch 'main'

            }

            steps {

                sh '''

                docker stop prod-container || true

                docker rm prod-container || true

                docker run -d -p 8082:80 --name prod-container myapp

                '''

            }

        }



    }

}
