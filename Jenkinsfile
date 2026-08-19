pipeline {
    agent any

    options {
        // Automatically stops the build if it gets stuck for more than 10 minutes
        timeout(time: 10, unit: 'MINUTES')
        // Keeps only the last 5 build logs to save Jenkins disk space
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    stages {
        stage('Checkout & Environment Scan') {
            steps {
                echo "🚀 Starting Pipeline Simulation..."
                echo "🌿 Current Branch Being Tested: ${env.BRANCH_NAME}"
                echo "🔢 Jenkins Build Number: #${env.BUILD_NUMBER}"
            }
        }

        stage('Parallel Build & Quality Check') {
            parallel {
                stage('Simulate Code Compilation') {
                    steps {
                        echo "🏗️ Compiling dummy source files..."
                        echo "⚙️ Running fictional build scripts..."
                    }
                }
                stage('Simulate Static Code Analysis') {
                    steps {
                        echo "🛡️ Scanning code for bugs and formatting issues..."
                        echo "📊 Code quality looks great! 0 errors found."
                    }
                }
            }
        }

        stage('Parallel Testing') {
            parallel {
                stage('Simulate Unit Tests') {
                    steps {
                        echo "🧪 Running unit test suite (142 tests passing)..."
                    }
                }
                stage('Simulate Security Scan') {
                    steps {
                        echo "🔍 Scanning third-party dependencies for vulnerabilities..."
                        echo "🔒 No high-severity issues detected."
                    }
                }
            }
        }

        stage('Simulate Build Artifact Packaging') {
            // This stage runs for every branch to simulate packaging
            steps {
                echo "📦 Packaging code into a mock Docker image registry tag..."
                echo "🏷️ Image Label: my-mock-app:${env.BRANCH_NAME}-${env.BUILD_NUMBER}"
            }
        }

        stage('Simulate Staging Deployment') {
            // This stage will ONLY execute if your branch is named 'develop'
            when {
                branch 'develop'
            }
            steps {
                echo "🚚 [STAGING] Deploying mock container to the Staging Environment..."
                echo "✨ Staging deployment completed successfully!"
            }
        }

        stage('Simulate Production Deployment') {
            // This stage will ONLY execute if your branch is named 'main' or 'master'
            when {
                expression { return env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'master' }
            }
            steps {
                echo "🔒 [PRODUCTION] Deploying mock container to the Production Environment..."
                echo "🎉 Production deployment completed successfully!"
            }
        }
    }

    post {
        always {
            echo "🧹 Workspace cleanup simulated successfully."
        }
        success {
            echo "✅ Pipeline test execution finished with status: SUCCESS!"
        }
        failure {
            echo "❌ Pipeline test execution finished with status: FAILED!"
        }
    }
}

