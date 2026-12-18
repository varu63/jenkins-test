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
            when {
    branch 'main'
}
            steps {
                echo 'Installing dependencies'
            }
        }

        stage('Build') {
           when {
    branch 'main'
}
            steps {
                echo 'Building the application  '
            }
        }

        
    }
}
