pipeline {
    agent {
        label 'agent_zorychta'
    }

    options {
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    parameters {
        choice(
            name: 'SRODOWISKO',
            choices: ['TEST', 'PROD'],
            description: 'Środowisko wdrożenia portalu'
        )
        string(
            name: 'WERSJA',
            defaultValue: '',
            description: 'Numer budowania do promocji na PROD; parametr ignorowany dla TEST'
        )
    }

    environment {
        PORTAL_TEST_URL = 'http://www-test.zorychta.lan'
    }

    stages {
        stage('Kontrola środowiska') {
            steps {
                script {
                    if ((params.SRODOWISKO ?: 'TEST') != 'TEST') {
                        error('Ścieżka PROD zostanie dodana w części J4. Na tym etapie wybierz TEST.')
                    }
                }
            }
        }

        stage('Walidacja') {
            steps {
                sh 'ansible-playbook --syntax-check wdrozenie_portalu.yml'
                sh 'ansible-lint'
            }
        }

        stage('Przygotowanie paczki') {
            steps {
                sh '''#!/bin/bash
set -euo pipefail

COMMIT="$(git rev-parse --short=7 HEAD)"
BUILD_DATE="$(date --iso-8601=seconds)"

cat > strona/version.json <<EOF_VERSION
{
  "build": "${BUILD_NUMBER}",
  "commit": "${COMMIT}",
  "data": "${BUILD_DATE}"
}
EOF_VERSION

PACKAGE="portal-${BUILD_NUMBER}.tar.gz"

tar -czf "$PACKAGE" \
    strona \
    wdrozenie_portalu.yml \
    zadania \
    inventory.yml \
    ansible.cfg \
    requirements.yml

echo "Przygotowana paczka:"
tar -tzf "$PACKAGE"
'''
            }
        }

        stage('Wdrożenie TEST') {
            steps {
                ansiblePlaybook credentialsId: 'ansible-deploy', inventory: 'inventory.yml', limit: 'test', playbook: 'wdrozenie_portalu.yml', vaultTmpPath: ''
            }
        }

        stage('Test TEST') {
            steps {
                sh '''#!/bin/bash
set -euo pipefail

TMP_DIR="$(mktemp -d)"
trap 'rm -rf "$TMP_DIR"' EXIT

check_http() {
    local path="$1"
    local output="$2"
    local status

    status="$(curl --silent --show-error \
        --connect-timeout 5 \
        --max-time 15 \
        --output "$output" \
        --write-out '%{http_code}' \
        "${PORTAL_TEST_URL}${path}")" || return 1

    if [ "$status" != "200" ]; then
        echo "Błędny kod HTTP dla ${path}: ${status}"
        return 1
    fi
}

check_portal() {
    check_http "/" "$TMP_DIR/index.html" || return 1
    grep -qi 'Zorychta' "$TMP_DIR/index.html" || {
        echo "Strona nie zawiera nazwiska autora"
        return 1
    }

    check_http "/health" "$TMP_DIR/health" || return 1
    python3 - "$TMP_DIR/health" <<'PY' || return 1
from pathlib import Path
import sys

if Path(sys.argv[1]).read_text(encoding="utf-8").strip() != "OK":
    print("Nieprawidłowa odpowiedź /health")
    sys.exit(1)
PY

    check_http "/version.json" "$TMP_DIR/version.json" || return 1
    python3 - "$TMP_DIR/version.json" "$BUILD_NUMBER" <<'PY' || return 1
import json
import sys

with open(sys.argv[1], encoding="utf-8") as file:
    version = json.load(file)

if str(version.get("build")) != sys.argv[2]:
    print("Nieprawidłowy numer build w version.json:", version.get("build"))
    sys.exit(1)

if not version.get("commit") or not version.get("data"):
    print("Brak commit lub data w version.json")
    sys.exit(1)
PY

    check_http "/srodowisko.json" "$TMP_DIR/srodowisko.json" || return 1
    python3 - "$TMP_DIR/srodowisko.json" <<'PY' || return 1
import json
import sys

with open(sys.argv[1], encoding="utf-8") as file:
    environment = json.load(file)

if environment.get("srodowisko") != "TEST":
    print("Nieprawidłowe środowisko:", environment.get("srodowisko"))
    sys.exit(1)
PY

    return 0
}

for attempt in 1 2 3 4 5; do
    echo "Test portalu - próba ${attempt}/5"

    if check_portal; then
        echo "Wszystkie testy portalu TEST zakończone sukcesem."
        exit 0
    fi

    if [ "$attempt" -lt 5 ]; then
        echo "Test nieudany. Ponawiam za 5 sekund."
        sleep 5
    fi
done

echo "Test portalu TEST nie powiódł się po 5 próbach."
exit 1
'''
            }
        }

        stage('Archiwizacja paczki') {
            steps {
                archiveArtifacts artifacts: "portal-${env.BUILD_NUMBER}.tar.gz", fingerprint: true
            }
        }
    }

    post {
        failure {
            mail to: 'zorychta.przemek@gmail.com',
                 subject: "Potok ${env.JOB_NAME} #${env.BUILD_NUMBER} nie powiódł się",
                 body: "Szczegóły i logi: ${env.BUILD_URL}console"
        }
    }
}
