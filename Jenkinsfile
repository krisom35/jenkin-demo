pipeline {
    agent any

    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run test stage')
    }

    stages {
        stage('Build') {
            steps {
                echo "Building for ${params.ENVIRONMENT}..."
                sh 'ls -la && git log -1 --oneline'
            }
        }
        stage('Test') {
            when {
                expression { return params.RUN_TESTS }
            }
            steps {
                echo "Running checks on ${params.ENVIRONMENT}..."
                sh 'whoami && pwd'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}..."
            }
        }
    }

    post {
        success {
            echo "Finished cleanly for ${params.ENVIRONMENT}."
        }
        failure {
            echo 'Build failed. Check Console Output.'
        }
    }
}
