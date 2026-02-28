pipeline {
    agent any

    parameters {
        string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Branch to deploy')
    }

    environment {
        JENKINS_JOB_WEBHOOK_URL = credentials('jenkins-job-webhook-url')
        // Set COMPOSE_PROJECT_NAME to avoid conflicts in other compose projects run nearby
        COMPOSE_PROJECT_NAME = 'docker-app-qbittorrent'
        // Define the compose file path relative to the workspace root
        COMPOSE_FILE = 'docker-compose.yaml'
        BASE_CONFIG = '/etc/qbittorrent'
    }

    options {
        // Prevent the first automatic checkout
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir() // clean start to avoid partial git dirs
                checkout scm
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                echo "Deploying QBittorrent using ${env.COMPOSE_FILE}..."
                withCredentials([
                    file(credentialsId: 'qbittorrent-env-file', variable: 'ENV_FILE')
                ]) {
                    sh """
                        echo "[+] Injecting .env from Jenkins secret"
                        cp "${ENV_FILE}" .env

                        echo "Creating qbittorrent directory structure..."
                        mkdir -p ${env.BASE_CONFIG}/config
                        mkdir -p ${env.BASE_CONFIG}/downloads

                        echo "[+] Set permissions for Host User 1000"
                        chown -R 1000:1000 ${env.BASE_CONFIG}
                        chmod -R 755 ${env.BASE_CONFIG}/config
                        chmod -R 755 ${env.BASE_CONFIG}/downloads

                        echo "Pulling latest images..."
                        docker compose -f ${env.COMPOSE_FILE} pull

                        echo "Starting QBittorrent Service..."
                        # Use -d for detached mode
                        docker compose -f ${env.COMPOSE_FILE} up -d --remove-orphans --force-recreate
                    """
                }
            }
        }

        stage('Post-Deploy Check') {
            steps {
                echo "[+] Verifying running containers for project ${env.COMPOSE_PROJECT_NAME}..."
                // Basic check to see if containers are running
                sh "docker compose -f ${env.COMPOSE_FILE} ps"
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
            // Optional: Clean up workspace if desired.
            cleanWs()
        }
        success {
            echo 'Deployment successful!'
        }
        failure {
            echo 'Deployment failed.'
            // Send failure notification to pumble
            sh """
                curl -X POST -H 'Content-type: application/json' \\
                --data '{
                    "text": "🚨 Build Failed! Job: `${env.JOB_NAME}` Build: `${env.BUILD_NUMBER}`. Check logs: ${env.BUILD_URL}"
                }' \\
                ${JENKINS_JOB_WEBHOOK_URL}
            """
        }
    }
}