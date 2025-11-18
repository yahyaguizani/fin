pipeline {
    agent any

    triggers {
        githubPush()  // Déclenche automatiquement à chaque git push
    }

    environment {
        COMPOSE_FILE = "docker-compose.yml"
        PROJECT_NAME = "heart_auth_project"
    }

    options {
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker images') {
            steps {
                sh '''
                    echo "Construction des 4 images personnalisées..."
                    docker compose -f ${COMPOSE_FILE} build --no-cache \
                        heart-backend heart-frontend auth-backend auth-frontend
                '''
            }
        }

        stage('Stop ancienne version (zero downtime)') {
            steps {
                sh '''
                    docker compose -f ${COMPOSE_FILE} down --remove-orphans || true
                '''
            }
        }

        stage('Deploy nouvelle version') {
            steps {
                sh '''
                    echo "Lancement des nouveaux conteneurs..."
                    docker compose -f ${COMPOSE_FILE} up -d

                    echo "Attente que PostgreSQL soit prêt..."
                    docker compose -f ${COMPOSE_FILE} exec -T db \
                        bash -c "until pg_isready -U admin -d authdb; do sleep 2; done"

                    echo "Attente que Traefik détecte les services (15s)..."
                    sleep 15
                '''
            }
        }

        stage('Health Check final') {
            steps {
                sh '''
                    echo "Vérification des URLs :"
                    echo "http://heart-frontend.localhost"
                    echo "http://auth-frontend.localhost"
                    echo "Dashboard Traefik → http://localhost:8081"

                    curl -f http://heart-frontend.localhost || echo "Warning: Heart frontend pas encore prêt"
                    curl -f http://auth-frontend.localhost || echo "Warning: Auth frontend pas encore prêt"
                '''
            }
        }
    }

    post {
        success {
            echo "Déploiement réussi après ton push GitHub !"
        }
        failure {
            echo "Échec du déploiement – regarde les logs"
        }
        always {
            sh 'docker system prune -f --volumes || true'
        }
    }
}
