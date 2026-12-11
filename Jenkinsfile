// Builds the Sphinx HTML docs in docs/ on the Linux agent.
// conf.py and the layout template were updated for current Sphinx, so
// dependencies come from requirements.txt.
pipeline {
    agent { label 'linux' }
    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20', artifactNumToKeepStr: '5'))
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Install dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }
        stage('Build') {
            steps {
                sh '''
                    . .venv/bin/activate
                    cd docs
                    make html
                '''
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'docs/build/html/**', fingerprint: true, allowEmptyArchive: false
            }
        }
    }
}
