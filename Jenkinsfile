pipeline{
    agent any
    environment{
        S3_BUCKET ='naresh-static-site-dev'
    }
    stages{
        stage('Checkout'){
            steps{
                git url: 'https://github.com/Naresh1770/s3-static-cicd.git',
                    branch: 'main'
            }
        }
        stage('Login credentials'){
            steps{
                
                withCredentials([usernamePassword(
                credentialsId: 'aws-credentials',
                usernameVariable: 'AWS_ACCESS_KEY_ID',
                passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]){
                sh 'aws s3 ls'
                }
            }
        }
        stage('Deploy s3'){
            steps{
                sh 'aws  s3 sync website/ s3://$S3_BUCKET --delete'
            }
        }
    }
}