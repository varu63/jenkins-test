pipeline {

    agent any

    stages {
        
        stage('Checkout') {
            steps {
                echo 'Downloading source code'
            }
        }
        stage('Test') {
            steps {
               echo 'Testing the application'
            }
        }


        stage('Install Dependencies') {
            when{
                expression{
                    Branch == 'main'
                }
            }
            steps {
                echo 'Installing dependencies'
            }
        }

        stage('Build') {
            when{
                expression{
                    Branch == 'main'
                }
            }
            steps {
                echo 'Building the application  '
            }
        }

        
    }
}