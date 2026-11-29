pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code retrieved successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'mkdir -p build'
                sh 'cp index.html build/'
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f build/index.html'
                sh 'grep -q "Student Portal" build/index.html'
                echo 'Testing completed successfully'
            }
        }
    }
}
