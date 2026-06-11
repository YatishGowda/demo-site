pipeline {
    agent any

    stages {

        stage('Checkout') {

            steps {
                git branch: 'main',
                url: 'https://github.com/username/demo-site.git'
            }
        }

        stage('Deploy') {

            steps {
                sh '''
                cp index.html /var/www/demo-site/
                '''
            }
        }
    }
}
