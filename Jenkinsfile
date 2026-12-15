pipeline {
    agent any

    environment {
        SONAR_PROJECT_KEY = "my-website-cicd"
        DOCKER_SERVER_IP  = "54.252.217.10"
        APP_IMAGE_NAME    = "my-website-app"
        CONTAINER_NAME    = "my-website-container"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh """
                      if command -v sonar-scanner >/dev/null 2>&1; then
                        sonar-scanner \
                          -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                          -Dsonar.sources=.
                      else
                        echo "sonar-scanner CLI not installed on Jenkins node yet; skipping CLI scan"
                      fi
                    """
                }
            }
        }

        stage('Deploy to Docker-Server') {
            steps {
                sshagent(credentials: ['docker-server-ssh']) {
                    sh """
                      ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_SERVER_IP} '
                        set -e
                        cd ~
                        if [ -d repo ]; then
                          cd repo && git pull
                        else
                          git clone https://github.com/armanjaved67-stack/my-website-cicd.git repo
                          cd repo
                        fi
                        docker build -f dockerfile -t ${APP_IMAGE_NAME}:latest .
                        docker rm -f ${CONTAINER_NAME} || true
                        docker run -d --name ${CONTAINER_NAME} -p 80:80 ${APP_IMAGE_NAME}:latest
                      '
                    """
                }
            }
        }
    }
}
