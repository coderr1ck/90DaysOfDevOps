pipeline {
    agent any

    // Runtime Parameters Selection Panel
    parameters {
        choice(
            name: 'TARGET_ENV', 
            choices: ['sandbox', 'staging', 'production'], 
            description: 'Target deployment infrastructure cloud track'
        )
        string(
            name: 'APP_VERSION', 
            defaultValue: '1.0.0-rc1', 
            description: 'Semantic version tag applied to the built artifact registry image'
        )
        booleanParam(
            name: 'RUN_SECURITY_SCAN', 
            defaultValue: true, 
            description: 'Toggle deep security compliance scanning (OWASP/Trivy)'
        )
    }

    options {
        timeout(time: 10, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    stages {
        stage('Branch Verification Shield') {
            steps {
                echo "🚀 Initializing Parameterized Execution..."
                echo "🌿 Active Branch Engine: ${env.BRANCH_NAME}"
                echo "🔢 Build Execution Tag: #${env.BUILD_NUMBER}"
                echo "📦 Targeted Version: ${params.APP_VERSION}"
                echo "🌐 Target Environment: ${params.TARGET_ENV.toUpperCase()}"
            }
        }

        stage('Parallel Build & Validation') {
            parallel {
                stage('Simulate Compilation') {
                    steps {
                        echo "🏗️ [${env.BRANCH_NAME}] Compiling app version ${params.APP_VERSION}..."
                    }
                }
                stage('Static Code Evaluation') {
                    steps {
                        echo "🛡️ [${env.BRANCH_NAME}] Checking quality gates against version ${params.APP_VERSION}..."
                    }
                }
            }
        }

        stage('Conditional Security Sweep') {
            when {
                expression { return params.RUN_SECURITY_SCAN == true }
            }
            steps {
                echo "🔍 [ALERT] Deep security container scan is ACTIVE for target: ${params.TARGET_ENV}."
            }
        }

        stage('Simulate Deploy Phase') {
            steps {
                script {
                    // Logic gate checking runtime input parameters alongside branching paths
                    if (params.TARGET_ENV == 'production' && (env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'master')) {
                        echo "🔒 [PROD ACTIVATED] Successfully rolled out v${params.APP_VERSION} straight to PRODUCTION live pods!"
                    } else if (params.TARGET_ENV == 'production') {
                        echo "❌ [BLOCK] Aborted! You cannot select 'production' as a parameter while running on a feature branch [${env.BRANCH_NAME}]."
                        currentBuild.result = 'ABORTED'
                        error("Deployment safety violation: Production targets restricted to primary release streams.")
                    } else {
                        echo "🚚 [NON-PROD] Deploying v${params.APP_VERSION} smoothly to the experimental [${params.TARGET_ENV}] environment."
                    }
                }
            }
        }
    }

    post {
        always {
            echo "🧹 Workspace cleanup simulated successfully."
        }
    }
}

