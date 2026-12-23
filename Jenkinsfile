pipeline {
    agent any

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-CD-Experiment9'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('Validation') {
            steps {
                powershell '''
                    if (!(Test-Path "index.html")) {
                        throw "Application file missing"
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Validation failed"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        stage('Build and Package') {
            steps {
                powershell '''
                    Compress-Archive `
                        -Path "index.html" `
                        -DestinationPath "food-delivery.zip" `
                        -Force

                    Write-Host "Package created successfully"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip'
            }
        }

        stage('Deploy to Staging') {
            steps {
                powershell '''
                    New-Item -ItemType Directory `
                        -Path $env:STAGING_DIR `
                        -Force | Out-Null

                    Expand-Archive `
                        -Path "food-delivery.zip" `
                        -DestinationPath $env:STAGING_DIR `
                        -Force

                    Write-Host "Deployment successful"
                '''
            }
        }

        stage('Smoke Testing') {
            steps {
                powershell '''
                    $file = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $file)) {
                        throw "Deployment failed"
                    }

                    Write-Host "Smoke testing successful"
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}