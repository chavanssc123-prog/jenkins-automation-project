pipeline {

    agent any

    environment {
        APP_DIR = '/opt/jenkins-cicd-project'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                python3 -m venv venv
                venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                venv/bin/python -c "
                from app import app
                client = app.test_client()
                response = client.get('/')
                assert response.status_code == 200
                assert client.get('/health').status_code == 200
                print('Application tests passed')
                "
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                rsync -a --delete \
                --exclude venv \
                --exclude .git \
                ./ "$APP_DIR/"

                cd "$APP_DIR"

                python3 -m venv venv

                venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Restart Application') {
            steps {
                sh '''
                sudo systemctl restart flaskapp

                sleep 3

                sudo systemctl status flaskapp --no-pager
                '''
            }
        }

    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Console Output.'
        }
    }
}
