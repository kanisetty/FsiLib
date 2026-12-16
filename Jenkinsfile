pipeline {
    agent any

    // 1. Define the Generic Webhook Trigger
    triggers {
        GenericTrigger(
            // Extract variables from the incoming JSON payload
            genericVariables: [
                [key: 'BRANCH_NAME', value: '$.ref'],
                [key: 'COMMIT_ID', value: '$.after'],
                [key: 'REPO_NAME', value: '$.repository.name']
            ],
            
            // Security token to authenticate the webhook request
            token: 'my-secret-t20-token',
            tokenCredentialId: '', 
            
            // Print variables and payload in the build log for debugging
            printContributedVariables: true,
            printPostContent: true,
            silentResponse: false,
            
            // Optional: Filter to only trigger on specific conditions (e.g., only 'main' branch)
            

        )
    }

    stages {
        stage('Checkout & Info') {
            steps {
                script {
                    echo "========================================="
                    echo "Build Triggered via Generic Webhook!"
                    echo "Repository: ${env.REPO_NAME}"
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "Commit ID: ${env.COMMIT_ID}"
                    echo "========================================="
                }
            }
        }
        
        stage('Build') {
            steps {
                echo "Running build steps for commit ${env.COMMIT_ID}... "
                // Add your build commands here (e.g., sh 'mvn clean install')
                sh 'echo "Building the application..."'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                 sh 'podman build -t .'
            }
        }

            stage('Build') {
            steps {
                echo "Building container image for commit ${env.COMMIT_ID}..."
                // Fixed: Added a tag name 'fsilib:latest'
                sh 'podman build -t fsilib:latest .' 
            }
        }
    }
    
    post {
        success {
            echo "Pipeline completed successfully! Just like a perfect T20 chase! Thank You"
        }
        failure {
            echo "Pipeline failed. Time to review the playbook."
        }
    }
}
