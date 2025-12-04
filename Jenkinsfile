pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the project...'
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh '''
                    . venv/bin/activate
                    pytest -q
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                // For now just simulate deploy
                sh '''
                    mkdir -p deploy
                    cp app.py deploy/
                    echo "Deployed at: $(date)" > deploy/deploy_info.txt
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished (success or failure).'
        }
        success {
            echo 'Pipeline succeeded! 🎉'
        }
        failure {
            echo 'Pipeline failed! ❌'
        }
    }
}
