pipeline {
    agent any

    options {
        timeout(time: 10, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    environment {
        // Flag to check if we are on a main tracking track
        IS_MAIN_OR_MASTER = "${env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'master'}"
    }

    stages {
        stage('Branch Verification Shield') {
            steps {
                echo "🚀 Starting Pipeline Simulation..."
                echo "🌿 Current Active Branch: ${env.BRANCH_NAME}"
                echo "🔢 Jenkins Build Number: #${env.BUILD_NUMBER}"
                
                script {
                    if (env.IS_MAIN_OR_MASTER == 'true') {
                        echo "⚠️🔴 CRITICAL WARNING: You are running on a MAIN production branch (${env.BRANCH_NAME})!"
                    } else {
                        echo "🛡️🟢 CONFIRMED: This is a SAFE sandbox feature branch (${env.BRANCH_NAME}). Production is locked."
                    }
                }
            }
        }

        stage('Parallel Build & Quality Check') {
            parallel {
                stage('Simulate Code Compilation') {
                    steps {
                        echo "🏗️ [${env.BRANCH_NAME}] Compiling dummy source files..."
                        echo "⚙️ [${env.BRANCH_NAME}] Running fictional build scripts..."
                    }
                }
                stage('Simulate Static Code Analysis') {
                    steps {
                        echo "🛡️ [${env.BRANCH_NAME}] Scanning code for bugs and formatting issues..."
                        echo "📊 [${env.BRANCH_NAME}] Code quality looks great! 0 errors found."
                    }
                }
            }
        }

        stage('Parallel Testing') {
            parallel {
                stage('Simulate Unit Tests') {
                    steps {
                        echo "🧪 [${env.BRANCH_NAME}] Running unit test suite (142 tests passing)..."
                    }
                }
                stage('Simulate Security Scan') {
                    steps {
                        echo "🔍 [${env.BRANCH_NAME}] Scanning third-party dependencies for vulnerabilities..."
                    }
                }
            }
        }

        stage('Simulate Build Artifact Packaging') {
            steps {
                echo "📦 Packaging code into a mock Docker image registry tag..."
                echo "🏷️ Image Label: my-mock-app:${env.BRANCH_NAME}-${env.BUILD_NUMBER}"
            }
        }

        stage('Simulate Staging Deployment') {
            when {
                branch 'develop'
            }
            steps {
                echo "🚚 [STAGING ONLY] Deploying mock container to the Staging Environment..."
                echo "✨ Staging deployment completed successfully!"
            }
        }

        stage('Simulate Production Deployment') {
            when {
                expression { return env.IS_MAIN_OR_MASTER == 'true' }
            }
            steps {
                echo "🔒 [🔥 PRODUCTION ONLY 🔥] Deploying mock container to the Production Environment..."
                echo "🎉 Production deployment completed successfully!"
            }
        }
    }

    post {
        always {
            echo "🧹 [${env.BRANCH_NAME}] Workspace cleanup simulated successfully."
        }
        success {
            echo "✅ Pipeline test execution finished on branch [${env.BRANCH_NAME}] with status: SUCCESS!"
        }
        failure {
            echo "❌ Pipeline test execution finished on branch [${env.BRANCH_NAME}] with status: FAILED!"
        }
    }
}

