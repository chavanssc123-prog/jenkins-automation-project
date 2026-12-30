
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting code from GitHub'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh '''
                test -f index.html
                grep -q "CGOI Tech" index.html
                echo "Website test successful"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                sudo rsync -av --delete \
                --exclude='.git' \
                ./ /var/www/html/
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                test -f /var/www/html/index.html
                curl -f http://127.0.0.1/
                echo "Website deployed successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'Automatic deployment successful!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}
