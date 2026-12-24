pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-App'
        DOCKER = "C:\Users\nehak\AppData\Local\Programs\DockerDesktop\Docker Desktop.exe"
    }

    stages {

        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                echo 'Validating application files'

                powershell '''
                    if (!(Test-Path "index.html")) {
                        throw "Application file is missing"
                    }

                    if (!(Test-Path "Dockerfile")) {
                        throw "Dockerfile is missing"
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Application validation failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Required food menu content is missing"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'

                powershell '''
                    if (Test-Path "food-delivery.zip") {
                        Remove-Item "food-delivery.zip" -Force
                    }

                    Compress-Archive `
                        -Path "index.html" `
                        -DestinationPath "food-delivery.zip" `
                        -Force

                    Write-Host "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                    fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'

                powershell '''
                    New-Item -ItemType Directory `
                        -Path $env:STAGING_DIR `
                        -Force | Out-Null

                    Get-ChildItem -Path $env:STAGING_DIR -Force `
                        -ErrorAction SilentlyContinue |
                        Remove-Item -Recurse -Force

                    Expand-Archive `
                        -Path "food-delivery.zip" `
                        -DestinationPath $env:STAGING_DIR `
                        -Force

                    Write-Host "Deployment to staging successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                echo 'Checking staging deployment'

                powershell '''
                    $app = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $app)) {
                        throw "Staging deployment failed"
                    }

                    $content = Get-Content $app -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Application heading verification failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Food menu verification failed"
                    }

                    Write-Host "Staging smoke test passed"
                '''
            }
        }

        stage('6. Build Docker Image') {
            steps {
                echo 'Building Docker image'

                powershell '''
                    if (!(Test-Path $env:DOCKER)) {
                        throw "Docker executable not found"
                    }

                    & $env:DOCKER build `
                        -t "food-delivery-app:$env:BUILD_NUMBER" .

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker image build failed"
                    }

                    Write-Host "Docker image built successfully"
                '''
            }
        }

        stage('7. Run Docker Container') {
            steps {
                echo 'Running Food Delivery Docker container'

                powershell '''
                    & $env:DOCKER rm -f food-delivery-app 2>$null

                    & $env:DOCKER run -d `
                        --name food-delivery-app `
                        -p 8081:80 `
                        "food-delivery-app:$env:BUILD_NUMBER"

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker container failed to start"
                    }

                    Start-Sleep -Seconds 5

                    $response = Invoke-WebRequest `
                        -Uri "http://localhost:8081" `
                        -UseBasicParsing

                    if ($response.StatusCode -ne 200) {
                        throw "Docker application verification failed"
                    }

                    if ($response.Content -notmatch "Food Delivery Application") {
                        throw "Docker application content verification failed"
                    }

                    Write-Host "Docker deployment and smoke test successful"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed, tested and running in Docker.'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed. Check Console Output.'
        }
    }
}