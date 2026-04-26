pipeline{
    agent any

    environment {
        IMAGE = "rakesh/demo-app:latest"
    }

    stages{
        stage('Clone'){
            steps{
                git 'https://github.com/gitrak/demo-app.git'
            }
        }

        stage('Build Image'){
            steps{
                sh 'docker build -t $IMAGE .'                 
            }
        }

        stage('Login to Dockerhub'){
            steps{
                withCredentials([usernamePassword(
                    credentialsId: 'docker-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]){
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                }
            }

        }

        stage('Push Image'){
            steps{
                sh 'docker push $IMAGE'
            }
        }

        stage('Deploy'){
            steps{
                sh '''
                kubectl set image deployment/demo-app demo-app=$IMAGE
                '''
            }
        }
    }
}