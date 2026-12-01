pipeline {
    agent {
        label 'agent_zorychta'
    }

    options {
        disableConcurrentBuilds()
        copyArtifactPermission('portal_zorychta')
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
        PORTAL_PROD_URL = 'http://www.zorychta.lan'
    }

    stages {
        stage('Kontrola środowiska') {
            steps {
                script {
                    def srodowisko = params.SRODOWISKO ?: 'TEST'

                    if (!(srodowisko in ['TEST', 'PROD'])) {
                        error("Nieobsługiwane środowisko: ${srodowisko}")
                    }

                    if (srodowisko == 'PROD') {
                        def wersja = (params.WERSJA ?: '').trim()

                        if (!wersja) {
                            error('Dla PROD musisz podać numer budowania w parametrze WERSJA.')
                        }

                        if (!(wersja ==~ /^[1-9][0-9]*$/)) {
                            error("Nieprawidłowa wartość WERSJA: ${wersja}. Podaj dodatni numer budowania.")
                        }
                    }
                }
            }
        }

        stage('Walidacja') {
            when {
                expression { (params.SRODOWISKO ?: 'TEST') == 'TEST' }
            }
            steps {
                sh 'ansible-playbook --syntax-check wdrozenie_portalu.yml'
                sh 'ansible-lint'
            }
        }

        stage('Przygotowanie paczki') {
            when {
                expression { (params.SRODOWISKO ?: 'TEST') == 'TEST' }
            }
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
            when {
                expression { (params.SRODOWISKO ?: 'TEST') == 'TEST' }
            }
            steps {
                ansiblePlaybook credentialsId: 'ansible-deploy', inventory: 'inventory.yml', limit: 'test', playbook: 'wdrozenie_portalu.yml', vaultTmpPath: ''
            }
        }

        stage('Test TEST') {
            when {
                expression { (params.SRODOWISKO ?: 'TEST') == 'TEST' }
            }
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
            when {
                expression { (params.SRODOWISKO ?: 'TEST') == 'TEST' }
            }
            steps {
                archiveArtifacts artifacts: "portal-${env.BUILD_NUMBER}.tar.gz", fingerprint: true
            }
        }

        stage('Pobranie paczki PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                sh 'rm -rf promocja && mkdir -p promocja'

                copyArtifacts(
                    projectName: env.JOB_NAME,
                    selector: specific("${params.WERSJA}"),
                    filter: "portal-${params.WERSJA}.tar.gz",
                    target: 'promocja',
                    flatten: true,
                    fingerprintArtifacts: true,
                    optional: false
                )

                sh '''#!/bin/bash
set -euo pipefail

PACKAGE="promocja/portal-${WERSJA}.tar.gz"

if [[ ! -s "$PACKAGE" ]]; then
    echo "Nie znaleziono artefaktu: $PACKAGE"
    exit 1
fi

echo "Pobrano paczkę:"
ls -lh "$PACKAGE"
'''
            }
        }

        stage('Weryfikacja paczki PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                sh '''#!/bin/bash
set -euo pipefail

PACKAGE="promocja/portal-${WERSJA}.tar.gz"
DEST="promocja/rozpakowana"

mkdir -p "$DEST"

tar -tzf "$PACKAGE" >/dev/null
tar -xzf "$PACKAGE" -C "$DEST"

for required in \
    "strona/version.json" \
    "wdrozenie_portalu.yml" \
    "zadania/docker.yml" \
    "inventory.yml" \
    "ansible.cfg" \
    "requirements.yml"
do
    if [[ ! -f "$DEST/$required" ]]; then
        echo "Brak wymaganego pliku w paczce: $required"
        exit 1
    fi
done

python3 - "$DEST/strona/version.json" "$WERSJA" <<'PYTHON'
import json
import sys
from pathlib import Path

file_path = Path(sys.argv[1])
expected_build = sys.argv[2]

with file_path.open(encoding="utf-8") as file:
    version = json.load(file)

if str(version.get("build")) != expected_build:
    raise SystemExit(
        f"Nieprawidłowy build w paczce: {version.get('build')}; "
        f"oczekiwano {expected_build}"
    )

commit = version.get("commit")
data = version.get("data")

if not commit or not data:
    raise SystemExit("Brak commita lub daty w version.json")

Path("promocja/commit.txt").write_text(str(commit), encoding="utf-8")

print(f"Numer budowania: {expected_build}")
print(f"Commit paczki: {commit}")
print(f"Data budowania: {data}")
PYTHON
'''
                script {
                    env.PROMOWANY_COMMIT = readFile('promocja/commit.txt').trim()
                    echo "Zweryfikowana paczka #${params.WERSJA}, commit ${env.PROMOWANY_COMMIT}"
                }
            }
        }

        stage('Zatwierdzenie PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                script {
                    input(
                        message: "Czy zatwierdzasz wdrożenie paczki z builda TEST #${params.WERSJA} na PROD?\nCommit: ${env.PROMOWANY_COMMIT}",
                        ok: 'Zatwierdź wdrożenie PROD'
                    )
                }
            }
        }

        stage('Wdrożenie PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                dir('promocja/rozpakowana') {
                    ansiblePlaybook(
                        credentialsId: 'ansible-deploy',
                        inventory: 'inventory.yml',
                        limit: 'prod',
                        playbook: 'wdrozenie_portalu.yml',
                        vaultTmpPath: ''
                    )
                }
            }
        }

        stage('Test PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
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
        "${PORTAL_PROD_URL}${path}")" || return 1

    if [[ "$status" != "200" ]]; then
        echo "Błędny kod HTTP dla ${path}: ${status}"
        return 1
    fi
}

check_dns() {
    local dns_server
    local answer

    for dns_server in 192.168.60.13 192.168.60.14; do
        answer="$(dig +short A www.zorychta.lan "@${dns_server}")" || return 1

        if ! grep -Fxq '192.168.60.13' <<< "$answer"; then
            echo "Nieprawidłowa odpowiedź DNS z ${dns_server}: ${answer}"
            return 1
        fi
    done
}

check_portal() {
    check_dns || return 1

    check_http "/" "$TMP_DIR/index.html" || return 1
    grep -qi 'Zorychta' "$TMP_DIR/index.html" || {
        echo "Strona nie zawiera nazwiska autora"
        return 1
    }

    check_http "/health" "$TMP_DIR/health" || return 1
    python3 - "$TMP_DIR/health" <<'PYTHON' || return 1
from pathlib import Path
import sys

if Path(sys.argv[1]).read_text(encoding="utf-8").strip() != "OK":
    print("Nieprawidłowa odpowiedź /health")
    sys.exit(1)
PYTHON

    check_http "/version.json" "$TMP_DIR/version.json" || return 1
    python3 - "$TMP_DIR/version.json" "$WERSJA" "$PROMOWANY_COMMIT" <<'PYTHON' || return 1
import json
import sys

with open(sys.argv[1], encoding="utf-8") as file:
    version = json.load(file)

if str(version.get("build")) != sys.argv[2]:
    print("Nieprawidłowy numer build:", version.get("build"))
    sys.exit(1)

if version.get("commit") != sys.argv[3]:
    print("Commit na PROD nie zgadza się z promowaną paczką")
    sys.exit(1)

if not version.get("data"):
    print("Brak daty budowania w version.json")
    sys.exit(1)
PYTHON

    check_http "/srodowisko.json" "$TMP_DIR/srodowisko.json" || return 1
    python3 - "$TMP_DIR/srodowisko.json" <<'PYTHON' || return 1
import json
import sys

with open(sys.argv[1], encoding="utf-8") as file:
    environment = json.load(file)

if environment.get("srodowisko") != "PROD":
    print("Nieprawidłowe środowisko:", environment.get("srodowisko"))
    sys.exit(1)
PYTHON

    return 0
}

for attempt in 1 2 3 4 5; do
    echo "Test portalu PROD - próba ${attempt}/5"

    if check_portal; then
        echo "Wszystkie testy portalu PROD zakończone sukcesem."
        exit 0
    fi

    if [[ "$attempt" -lt 5 ]]; then
        echo "Test nieudany. Ponawiam za 5 sekund."
        sleep 5
    fi
done

echo "Test portalu PROD nie powiódł się po 5 próbach."
exit 1
'''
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
