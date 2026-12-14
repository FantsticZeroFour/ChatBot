pipeline{
    agent {
        label 'DONOT'
    }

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

        stage('Test'){
            steps{
                sh '''
                    echo "Running tests"
                    chmod 777 sample.sh
                    ./sample.sh
                '''
            }
        }
    }
}