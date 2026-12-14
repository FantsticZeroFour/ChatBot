pipeline{
    agent any

    stages{
        stage('Checkout'){
            steps{
                sh '''
                    echo "Checking out the code from the repository"
                '''
            }
            
        }

        stage('Build'){
            steps{
                sh '''
                    echo "Building the code"
                '''
            }
        }

        stage('Deploy'){
            steps{
                sh '''
                    echo "Deploying the application"
                '''
            }
        }
    }
}