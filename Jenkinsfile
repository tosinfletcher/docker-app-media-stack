@Library('tosinlab-jenkinslib') _

pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    parameters {
        string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Branch to deploy')
    }

    environment {
        APP_NAME = 'docker-app-media-stack'
    }

    stages {
        stage('Checkout') {
            steps {
                checkoutRepo(repo: env.APP_NAME)
            }
        }
        stage('Deploy') {
            steps {
                composeDeploy(
                    project: env.APP_NAME,
                    composeFile: 'docker-compose.yaml',
                    envFile: 'qbittorrent-env-file',
                    preDeploy: '''
                        set -e
                        set -a
                        . ./.env
                        set +a
                        for service in qbittorrent prowlarr sonarr radarr seerr; do
                            mkdir -p "${BASE_ETC:-/etc}/${service}/config"
                        done
                        for service in qbittorrent prowlarr sonarr radarr; do
                            chown -R "${PUID:-1000}:${PGID:-1000}" "${BASE_ETC:-/etc}/${service}"
                            chmod -R 755 "${BASE_ETC:-/etc}/${service}/config"
                        done
                    ''',
                    ps: true)
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
            pipelineDefaults()
        }
        success {
            echo 'Deployment successful!'
        }
        failure {
            echo 'Deployment failed.'
            pipelineDefaults(phase: 'failure')
        }
    }
}
