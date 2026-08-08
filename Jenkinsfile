pipeline {
    agent any

    parameters {
        string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Branch to deploy')
    }

    environment {
        JENKINS_JOB_WEBHOOK_URL = credentials('jenkins-job-webhook-url')
        // Set COMPOSE_PROJECT_NAME to avoid conflicts in other compose projects run nearby
        COMPOSE_PROJECT_NAME = 'docker-app-media-stack'
        // Define the compose file path relative to the workspace root
        COMPOSE_FILE = 'docker-compose.yaml'
        BASE_ETC = '/etc'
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
                echo "Deploying Media Stack using ${env.COMPOSE_FILE}..."
                withCredentials([
                    file(credentialsId: 'qbittorrent-env-file', variable: 'ENV_FILE')
                ]) {
                    sh """
                        echo "[+] Injecting .env from Jenkins secret"
                        cp "${ENV_FILE}" .env

                        echo "[+] Creating configuration directories for services..."
                        mkdir -p ${env.BASE_ETC}/qbittorrent/config
                        mkdir -p ${env.BASE_ETC}/prowlarr/config
                        mkdir -p ${env.BASE_ETC}/sonarr/config
                        mkdir -p ${env.BASE_ETC}/radarr/config

                        echo "[+] Setting ownership and permissions for Host User 1000..."
                        chown -R 1000:1000 ${env.BASE_ETC}/qbittorrent
                        chown -R 1000:1000 ${env.BASE_ETC}/prowlarr
                        chown -R 1000:1000 ${env.BASE_ETC}/sonarr
                        chown -R 1000:1000 ${env.BASE_ETC}/radarr

                        chmod -R 755 ${env.BASE_ETC}/qbittorrent/config
                        chmod -R 755 ${env.BASE_ETC}/prowlarr/config
                        chmod -R 755 ${env.BASE_ETC}/sonarr/config
                        chmod -R 755 ${env.BASE_ETC}/radarr/config

                        echo "[+] Pulling latest images..."
                        docker compose -f ${env.COMPOSE_FILE} pull

                        echo "[+] Starting Media Stack Services..."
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