// Builds the Sphinx HTML docs in docs/ on the Linux agent.
// conf.py and the layout template were updated for current Sphinx, so
// dependencies come from requirements.txt.
pipeline {
    agent { label 'linux' }
    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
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
    post {
        cleanup {
            // Delete the whole workspace after every build, so the agents don't run out of
            // disk. cleanWs leaves the @tmp and @script folders next to the workspace, so those
            // are removed too. A cleanup problem never fails the build.
            catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                cleanWs(deleteDirs: true, notFailBuild: true)
                dir("${env.WORKSPACE}@tmp") { deleteDir() }
                dir("${env.WORKSPACE}@script") { deleteDir() }
            }
        }
    }
}
