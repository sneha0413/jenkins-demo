pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building project...'
            }
        }

        stage('Run') {
            steps {
                sh 'python app.py'
            }
        }
    }
}