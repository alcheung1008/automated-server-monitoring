pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Create Environment File') {
            steps {
                withCredentials([
                    string(credentialsId: 'webex-bot-token', variable: 'WEBEX_BOT_TOKEN'),
                    string(credentialsId: 'webex-room-id', variable: 'WEBEX_ROOM_ID')
                ]) {
                    sh '''
                        set +x
                        umask 077
                        printf 'WEBEX_BOT_TOKEN=%s\\n' "$WEBEX_BOT_TOKEN" > .env
                        printf 'WEBEX_ROOM_ID=%s\\n' "$WEBEX_ROOM_ID" >> .env
                    '''
                }
            }
        }

        stage('Validate Compose Configuration') {
            steps {
                sh 'docker compose config -q'
            }
        }

        stage('Build Images') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh 'docker compose run --rm --no-deps notification-service pytest -q'
            }
        }

        stage('Build and Deploy') {
            steps {
                sh 'docker compose up -d --build'
            }
        }

        stage('Smoke Tests') {
            steps {
                // Run on the application's network, using Compose service names.
                sh '''
docker compose exec -T demo-target python - <<'PY'
import time
import urllib.error
import urllib.request

# Check the deployed services from inside the Compose network.
urls = [
    "http://demo-target:8000/health",
    "http://notification-service:5000/health",
    "http://prometheus:9090/-/ready",
    "http://alertmanager:9093/-/ready",
]
opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))
for url in urls:
    for attempt in range(30):
        try:
            with opener.open(url, timeout=5) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP status {response.status}")
                print(f"PASS {url}: HTTP {response.status}", flush=True)
            break
        except (OSError, urllib.error.URLError, RuntimeError) as exc:
            if attempt == 29:
                raise SystemExit(f"FAIL {url}: {exc}")
            print(f"Waiting for {url}: {exc}", flush=True)
            time.sleep(2)
PY
'''
            }
        }
    }

    post {
        failure {
            sh 'docker compose logs --tail=80 database demo-target prometheus alertmanager || true'
        }
        always {
            sh 'docker compose ps -a || true'
            sh 'rm -f .env'
        }
    }
}
