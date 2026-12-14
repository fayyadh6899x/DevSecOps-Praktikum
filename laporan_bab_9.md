# BAB 9 — Implementasi Identity and Access Management (IAM) dan Role-Based Access Control (RBAC) Menggunakan Keycloak dan Flask

## 9.1 Persiapan Struktur Direktori Praktikum

Tahap awal praktikum dimulai dengan membentuk struktur direktori kerja pada `~/docker-lab-github/bab-09` yang memisahkan komponen kode aplikasi web, definisi *realm* Keycloak, skrip otomatisasi validasi/pengujian, serta direktori penyimpanan bukti (*evidence*).

```bash
mkdir -p bab-09/{app,realm,scripts,reports}
cd bab-09
pwd
```

![Persiapan Struktur Direktori Bab 9](assets/bab-9-/assets/prak-1.png)

## 9.2 Konfigurasi Variabel Lingkungan dan Perlindungan Berkas Sensitif

Untuk memisahkan kredensial sensitif dari kode sumber yang dilacak oleh Git, dibuat berkas templat `.env.example` sebagai referensi parameter lingkungan yang diperlukan oleh PostgreSQL, Keycloak, dan aplikasi Flask.

```bash
nano .env.example
```

**Source Code `.env.example`:**

```env
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=GANTI_DENGAN_NILAI_ACAK

KC_BOOTSTRAP_ADMIN_USERNAME=kcadmin
KC_BOOTSTRAP_ADMIN_PASSWORD=GANTI_DENGAN_NILAI_ACAK

FLASK_CLIENT_ID=flask-app
FLASK_CLIENT_SECRET=GANTI_DENGAN_NILAI_ACAK
FLASK_SESSION_SECRET=GANTI_DENGAN_NILAI_ACAK

MAHASISWA_PASSWORD=GANTI_DENGAN_NILAI_ACAK
ADMINLAB_PASSWORD=GANTI_DENGAN_NILAI_ACAK
```

![Konfigurasi .env.example](assets/bab-9-/assets/prak-2.png)

Selanjutnya, dikonfigurasi berkas `.gitignore` untuk mengecualikan berkas `.env`, seluruh hasil bukti di dalam `reports/*` (kecuali berkas penanda `.gitkeep`), serta berkas *cache* Python agar tidak ikut terunggah ke repositori GitHub.

```bash
nano .gitignore
```

**Source Code `.gitignore`:**

```gitignore
.env
reports/*
!reports/.gitkeep
__pycache__/
*.py[cod]
.pytest_cache/
```

![Konfigurasi .gitignore](assets/bab-9-/assets/prak-3.png)

Berkas penanda `reports/.gitkeep` dibuat agar direktori `reports` tetap terstruktur dalam repositori tanpa mengekspos bukti sensitif. Kemudian, dibuat berkas `.dockerignore` untuk mencegah penyalinan berkas rahasia (`.env`, `.git`, `realm`, `scripts`, `reports`) ke dalam *build context* image Docker aplikasi.

```bash
touch reports/.gitkeep
nano .dockerignore
```

**Source Code `.dockerignore`:**

```dockerignore
.env
.git
.gitignore
reports
realm
scripts
__pycache__
*.pyc
*.pyo
```

![Konfigurasi .dockerignore](assets/bab-9-/assets/prak-4.png)

## 9.3 Konfigurasi Realm Keycloak (`devsecops-lab-realm.json`)

Konfigurasi identitas, peran (*roles*), klien OpenID Connect (OIDC), dan pengguna awal didefinisikan secara deklaratif pada berkas `realm/devsecops-lab-realm.json`. Konfigurasi ini menerapkan perlindungan *brute-force*, menonaktifkan aliran usang (*Implicit Flow* dan *Direct Access Grants*), mewajibkan PKCE (`S256`), serta menetapkan *redirect URI* secara eksak.

```bash
nano realm/devsecops-lab-realm.json
```

**Source Code `realm/devsecops-lab-realm.json`:**

```json
{
  "realm": "devsecops-lab",
  "displayName": "Laboratorium DevSecOps",
  "enabled": true,
  "registrationAllowed": false,
  "resetPasswordAllowed": false,
  "rememberMe": false,
  "verifyEmail": false,
  "bruteForceProtected": true,
  "accessTokenLifespan": 300,
  "ssoSessionIdleTimeout": 900,
  "ssoSessionMaxLifespan": 28800,
  "roles": {
    "realm": [
      {
        "name": "viewer",
        "description": "Membaca resource yang telah diautentikasi"
      },
      {
        "name": "admin",
        "description": "Mengakses endpoint administrasi aplikasi lab"
      }
    ]
  },
  "clients": [
    {
      "clientId": "${FLASK_CLIENT_ID}",
      "name": "Flask DevSecOps Lab",
      "enabled": true,
      "protocol": "openid-connect",
      "publicClient": false,
      "secret": "${FLASK_CLIENT_SECRET}",
      "clientAuthenticatorType": "client-secret",
      "standardFlowEnabled": true,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": false,
      "serviceAccountsEnabled": false,
      "fullScopeAllowed": false,
      "rootUrl": "http://localhost:5000",
      "baseUrl": "http://localhost:5000/",
      "redirectUris": [
        "http://localhost:5000/callback"
      ],
      "webOrigins": [
        "http://localhost:5000"
      ],
      "attributes": {
        "pkce.code.challenge.method": "S256",
        "post.logout.redirect.uris": "http://localhost:5000/logged-out"
      },
      "defaultClientScopes": [
        "web-origins",
        "acr",
        "roles",
        "profile",
        "basic",
        "email"
      ]
    }
  ],
  "scopeMappings": [
    {
      "client": "${FLASK_CLIENT_ID}",
      "roles": [
        "viewer",
        "admin"
      ]
    }
  ],
  "users": [
    {
      "username": "mahasiswa1",
      "enabled": true,
      "emailVerified": true,
      "firstName": "Mahasiswa",
      "lastName": "Viewer",
      "email": "mahasiswa1@example.invalid",
      "realmRoles": [
        "viewer"
      ],
      "credentials": [
        {
          "type": "password",
          "value": "${MAHASISWA_PASSWORD}",
          "temporary": false
        }
      ]
    },
    {
      "username": "adminlab",
      "enabled": true,
      "emailVerified": true,
      "firstName": "Administrator",
      "lastName": "Laboratorium",
      "email": "adminlab@example.invalid",
      "realmRoles": [
        "viewer",
        "admin"
      ],
      "credentials": [
        {
          "type": "password",
          "value": "${ADMINLAB_PASSWORD}",
          "temporary": false
        }
      ]
    }
  ]
}
```

## 9.4 Pengembangan Aplikasi Flask OIDC & RBAC serta Dockerfile

### 9.4.1 Daftar Dependensi (`app/requirements.txt`)

```bash
nano app/requirements.txt
```

**Source Code `app/requirements.txt`:**

```text
Flask==3.1.3
Authlib==1.7.2
gunicorn==26.1.0
requests>=2.32.3
```

### 9.4.2 Kode Sumber Aplikasi (`app/app.py`)

Aplikasi web berbasis Flask diintegrasikan dengan Keycloak menggunakan pustaka `Authlib` dengan alur *Authorization Code + PKCE (`S256`)*. Dekorator `@require_role` diterapkan untuk menegakkan kontrol akses berbasis peran (RBAC) pada rute `/viewer` dan `/admin`.

```bash
nano app/app.py
```

**Source Code `app/app.py`:**

```python
import os
from functools import wraps
from authlib.integrations.base_client.errors import OAuthError
from authlib.integrations.flask_client import OAuth
from flask import Flask, jsonify, redirect, render_template_string, session, url_for

ISSUER = os.getenv(
    "OIDC_ISSUER",
    "http://keycloak.localhost:8080/realms/devsecops-lab",
).rstrip("/")
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SESSION_SECRET"]
app.config.update(
    SESSION_COOKIE_NAME="devsecops_lab_session",
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    SESSION_COOKIE_SECURE=False,
    PERMANENT_SESSION_LIFETIME=900,
)

oauth = OAuth(app)
oauth.register(
    name="keycloak",
    client_id=CLIENT_ID,
    client_secret=os.environ["OIDC_CLIENT_SECRET"],
    server_metadata_url=f"{ISSUER}/.well-known/openid-configuration",
    client_kwargs={
        "scope": "openid profile email roles",
        "code_challenge_method": "S256",
        "token_endpoint_auth_method": "client_secret_basic",
    },
)


def current_user():
    return session.get("user")


def require_role(required_role):
    def decorator(view):
        @wraps(view)
        def wrapped(*args, **kwargs):
            user = current_user()
            if not user:
                return redirect(url_for("login"))
            if required_role not in user.get("roles", []):
                return jsonify(
                    error="forbidden",
                    required_role=required_role,
                ), 403
            return view(*args, **kwargs)

        return wrapped

    return decorator


@app.get("/")
def home():
    return render_template_string(
        """
        <!doctype html>
        <html lang="id">
        <head>
          <meta charset="utf-8">
          <title>DevSecOps IAM Lab</title>
          <style>
            body { font: 16px system-ui; max-width: 820px; margin: 3rem auto; }
            nav a { margin-right: 1rem; }
            code, pre { background: #f3f4f6; padding: .2rem .4rem; }
            pre { padding: 1rem; overflow: auto; }
          </style>
        </head>
        <body>
          <h1>Laboratorium IAM dan RBAC</h1>
          <nav>
            <a href="{{ url_for('login') }}">Login</a>
            <a href="{{ url_for('viewer') }}">Viewer</a>
            <a href="{{ url_for('admin') }}">Admin</a>
            <a href="{{ url_for('local_logout') }}">Logout lokal</a>
            <a href="{{ url_for('sso_logout') }}">Logout SSO</a>
          </nav>
          {% if user %}
            <h2>Identitas tervalidasi</h2>
            <pre>{{ user | tojson(indent=2) }}</pre>
          {% else %}
            <p>Belum terdapat sesi lokal. Gunakan tautan <strong>Login</strong>.</p>
          {% endif %}
        </body>
        </html>
        """,
        user=current_user(),
    )


@app.get("/login")
def login():
    redirect_uri = url_for("callback", _external=True)
    return oauth.keycloak.authorize_redirect(redirect_uri)


@app.get("/callback")
def callback():
    token = oauth.keycloak.authorize_access_token()
    claims = token.get("userinfo", {})
    roles = claims.get("realm_access", {}).get("roles", [])
    session.clear()
    session["user"] = {
        "sub": claims.get("sub"),
        "preferred_username": claims.get("preferred_username"),
        "email": claims.get("email"),
        "roles": sorted(set(roles)),
    }
    return redirect(url_for("home"))


@app.get("/viewer")
@require_role("viewer")
def viewer():
    return jsonify(
        result="PASS",
        message="Role viewer diterima.",
        user=current_user()["preferred_username"],
    )


@app.get("/admin")
@require_role("admin")
def admin():
    return jsonify(
        result="PASS",
        message="Role admin diterima.",
        user=current_user()["preferred_username"],
    )


@app.get("/logout")
def local_logout():
    session.clear()
    return redirect(url_for("home"))


@app.get("/logout-sso")
def sso_logout():
    session.clear()
    return oauth.keycloak.logout_redirect(
        post_logout_redirect_uri=url_for("logged_out", _external=True),
        client_id=CLIENT_ID,
    )


@app.get("/logged-out")
def logged_out():
    oauth.keycloak.validate_logout_response()
    session.clear()
    return redirect(url_for("home"))


@app.get("/healthz")
def healthz():
    return jsonify(status="UP")


@app.errorhandler(OAuthError)
def oauth_error(error):
    app.logger.warning("OIDC request rejected: %s", error.error)
    return jsonify(error="oidc_request_rejected"), 400
```

### 9.4.3 Konfigurasi Multi-Stage Build (`app/Dockerfile`)

`Dockerfile` disusun menggunakan pola *multi-stage build* dan menjalankan proses Gunicorn sebagai pengguna non-root (`UID/GID 10001`).

```bash
nano app/Dockerfile
```

**Source Code `app/Dockerfile`:**

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.11.16-slim AS builder
ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONDONTWRITEBYTECODE=1
WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:${PATH}"
COPY requirements.txt .
RUN pip install --no-cache-dir --requirement requirements.txt

FROM python:3.11.16-slim AS runtime
ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
RUN groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid appgroup --no-create-home --shell /usr/sbin/nologin appuser
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app.py .
USER 10001:10001
EXPOSE 5000
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=5 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/healthz', timeout=2)"]
CMD ["gunicorn", "--bind=0.0.0.0:5000", "--workers=2", "--threads=2", "--timeout=30", "app:app"]
```

![Konfigurasi app/Dockerfile](assets/bab-9-/assets/prak-5.png)

## 9.5 Orkestrasi Layanan dan Hardening Kontainer (`compose.yaml`)

Berkas `compose.yaml` mengorkestrasi tiga layanan (`db`, `keycloak`, dan `app`) di dalam jaringan terisolasi `iam-net` (`internal: true`) dengan penerapan pembatasan kapabilitas Linux (`cap_drop: ALL`), sistem berkas *read-only* pada kontainer aplikasi, serta pembatasan memori dan jumlah proses (`pids_limit`).

```bash
nano compose.yaml
```

**Source Code `compose.yaml`:**

```yaml
name: devsecops-bab09
services:
  db:
    image: postgres:17.11-alpine3.24
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:?POSTGRES_DB wajib diisi}
      POSTGRES_USER: ${POSTGRES_USER:?POSTGRES_USER wajib diisi}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?POSTGRES_PASSWORD wajib diisi}
    volumes:
      - keycloak-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 20
    networks:
      - iam-net
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - FOWNER
      - SETGID
      - SETUID
    pids_limit: 200
    mem_limit: 512m

  keycloak:
    image: quay.io/keycloak/keycloak:26.7.2
    restart: unless-stopped
    command:
      - start-dev
      - --import-realm
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      KC_DB_USERNAME: ${POSTGRES_USER}
      KC_DB_PASSWORD: ${POSTGRES_PASSWORD}
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KC_BOOTSTRAP_ADMIN_USERNAME}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KC_BOOTSTRAP_ADMIN_PASSWORD}
      KC_HOSTNAME: http://keycloak.localhost:8080
      KC_HEALTH_ENABLED: "true"
      KC_METRICS_ENABLED: "true"
      FLASK_CLIENT_ID: ${FLASK_CLIENT_ID}
      FLASK_CLIENT_SECRET: ${FLASK_CLIENT_SECRET}
      MAHASISWA_PASSWORD: ${MAHASISWA_PASSWORD}
      ADMINLAB_PASSWORD: ${ADMINLAB_PASSWORD}
    volumes:
      - ./realm/devsecops-lab-realm.json:/opt/keycloak/data/import/devsecops-lab-realm.json:ro
    ports:
      - "127.0.0.1:8080:8080"
      - "127.0.0.1:9000:9000"
    depends_on:
      db:
        condition: service_healthy
    networks:
      iam-net:
        aliases:
          - keycloak.localhost
    security_opt:
      - no-new-privileges:true
    pids_limit: 400
    mem_limit: 1024m

  app:
    build:
      context: ./app
      network: host
    image: devsecops-bab09-flask:1.0
    restart: unless-stopped
    environment:
      FLASK_SESSION_SECRET: ${FLASK_SESSION_SECRET}
      OIDC_CLIENT_ID: ${FLASK_CLIENT_ID}
      OIDC_CLIENT_SECRET: ${FLASK_CLIENT_SECRET}
      OIDC_ISSUER: http://keycloak.localhost:8080/realms/devsecops-lab
    ports:
      - "127.0.0.1:5000:5000"
    depends_on:
      - keycloak
    networks:
      - iam-net
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    pids_limit: 100
    mem_limit: 256m

networks:
  iam-net:
    internal: true

volumes:
  keycloak-db-data:
```

## 9.6 Pembuatan Skrip Otomatisasi Laboratorium

### 9.6.1 Skrip Pembangkit Kredensial (`scripts/generate-env.sh`)

Skrip ini membangkitkan berkas `.env` dengan izin akses ketat (`0600`) menggunakan nilai acak heksadesimal dari `openssl rand -hex 24`, serta menolak menimpa berkas `.env` yang sudah ada agar tidak merusak kredensial yang telah tersimpan di database.

```bash
nano scripts/generate-env.sh
```

**Source Code `scripts/generate-env.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "${BASH_SOURCE[0]}")/.."
umask 077

if [[ -e .env ]]; then
  echo "ERROR: .env sudah ada; file tidak ditimpa." >&2
  exit 1
fi

command -v openssl >/dev/null 2>&1 || {
  echo "ERROR: openssl tidak ditemukan." >&2
  exit 1
}

random_hex() {
  openssl rand -hex 24
}

cat > .env <<EOF
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=$(random_hex)
KC_BOOTSTRAP_ADMIN_USERNAME=kcadmin
KC_BOOTSTRAP_ADMIN_PASSWORD=$(random_hex)
FLASK_CLIENT_ID=flask-app
FLASK_CLIENT_SECRET=$(random_hex)
FLASK_SESSION_SECRET=$(random_hex)
MAHASISWA_PASSWORD=$(random_hex)
ADMINLAB_PASSWORD=$(random_hex)
EOF

chmod 600 .env 2>/dev/null || true
echo "PASS: .env dibuat. Simpan kredensial di password manager; jangan commit file ini."
```

![Konfigurasi scripts/generate-env.sh](assets/bab-9-/assets/prak-6.png)

### 9.6.2 Skrip Validasi Statis (`scripts/validate-lab.sh`)

Skrip ini memvalidasi struktur JSON realm, kebijakan OIDC/RBAC (PKCE `S256`, *redirect URI* eksak tanpa *wildcard*, pemetaan peran `viewer` dan `admin`), kompilasi sintaks Python, konfigurasi non-root pada `Dockerfile`, parameter *hardening* pada `compose.yaml`, serta validasi konfigurasi Docker Compose.

```bash
nano scripts/validate-lab.sh
```

**Source Code `scripts/validate-lab.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "${BASH_SOURCE[0]}")/.."

python3 - <<'PY'
import json
from pathlib import Path

realm_path = Path("realm/devsecops-lab-realm.json")
realm = json.loads(realm_path.read_text(encoding="utf-8"))

assert realm["realm"] == "devsecops-lab"
assert realm["bruteForceProtected"] is True

clients = realm["clients"]
assert len(clients) == 1
client = clients[0]
assert client["publicClient"] is False
assert client["standardFlowEnabled"] is True
assert client["implicitFlowEnabled"] is False
assert client["directAccessGrantsEnabled"] is False
assert client["serviceAccountsEnabled"] is False
assert client["fullScopeAllowed"] is False
assert client["redirectUris"] == ["http://localhost:5000/callback"]
assert all("*" not in uri for uri in client["redirectUris"])
assert client["attributes"]["pkce.code.challenge.method"] == "S256"
assert client["secret"] == "${FLASK_CLIENT_SECRET}"

roles = {item["name"] for item in realm["roles"]["realm"]}
assert roles == {"viewer", "admin"}

users = {item["username"]: set(item["realmRoles"]) for item in realm["users"]}
assert users["mahasiswa1"] == {"viewer"}
assert users["adminlab"] == {"viewer", "admin"}

print("PASS: JSON realm dan kebijakan OIDC/RBAC valid.")
PY

python3 -m py_compile app/app.py
grep -q '^USER 10001:10001$' app/Dockerfile
grep -q 'read_only: true' compose.yaml
grep -q 'cap_drop:' compose.yaml

if [[ -f .env ]]; then
  docker compose config --quiet
else
  echo "INFO: .env belum ada; jalankan scripts/generate-env.sh sebelum validasi Compose."
fi

echo "PASS: validasi statis selesai."
```

![Konfigurasi scripts/validate-lab.sh](assets/bab-9-/assets/prak-7.png)

### 9.6.3 Skrip Pengujian Negatif (`scripts/negative-tests.sh`)

Skrip ini menguji ketahanan kontrol keamanan OIDC dan RBAC terhadap lima skenario negatif: akses rute terproteksi tanpa sesi aktif, penggunaan *redirect URI* tidak sah, permintaan otorisasi tanpa parameter PKCE, serta percobaan aliran *Direct Access Grant* (`grant_type=password`).

```bash
nano scripts/negative-tests.sh
```

**Source Code `scripts/negative-tests.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "${BASH_SOURCE[0]}")/.."
mkdir -p reports

set -a
# shellcheck disable=SC1091
source .env
set +a

failures=0

expect_status() {
  local name="$1"
  local expected="$2"
  local url="$3"
  local actual
  actual="$(curl --silent --output /dev/null --write-out '%{http_code}' "$url")"
  if [[ "$actual" == "$expected" ]]; then
    printf 'PASS: %s menghasilkan HTTP %s\n' "$name" "$actual"
  else
    printf 'FAIL: %s menghasilkan HTTP %s; diharapkan %s\n' "$name" "$actual" "$expected" >&2
    failures=$((failures + 1))
  fi
}

expect_status "viewer tanpa sesi" "302" "http://localhost:5000/viewer"
expect_status "admin tanpa sesi" "302" "http://localhost:5000/admin"

bad_redirect_status="$(curl --silent --output reports/invalid-redirect.html \
  --write-out '%{http_code}' \
  --get 'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/auth' \
  --data-urlencode "client_id=${FLASK_CLIENT_ID}" \
  --data-urlencode 'response_type=code' \
  --data-urlencode 'scope=openid' \
  --data-urlencode 'redirect_uri=http://attacker.invalid/callback' \
  --data-urlencode 'code_challenge=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA' \
  --data-urlencode 'code_challenge_method=S256')"

if [[ "$bad_redirect_status" == "400" ]]; then
  echo "PASS: redirect URI tidak terdaftar ditolak dengan HTTP 400."
else
  echo "FAIL: redirect URI tidak sah menghasilkan HTTP ${bad_redirect_status}." >&2
  failures=$((failures + 1))
fi

missing_pkce_status="$(curl --silent --output reports/missing-pkce.html \
  --write-out '%{http_code}' \
  --get 'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/auth' \
  --data-urlencode "client_id=${FLASK_CLIENT_ID}" \
  --data-urlencode 'response_type=code' \
  --data-urlencode 'scope=openid' \
  --data-urlencode 'redirect_uri=http://localhost:5000/callback')"

if [[ "$missing_pkce_status" == "400" ]]; then
  echo "PASS: permintaan tanpa PKCE ditolak dengan HTTP 400."
else
  echo "FAIL: permintaan tanpa PKCE menghasilkan HTTP ${missing_pkce_status}." >&2
  failures=$((failures + 1))
fi

direct_grant_status="$(curl --silent --output reports/direct-grant.json \
  --write-out '%{http_code}' \
  --request POST \
  --user "${FLASK_CLIENT_ID}:${FLASK_CLIENT_SECRET}" \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'username=nonexistent-user' \
  --data-urlencode 'password=not-a-real-password' \
  'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/token')"

if [[ "$direct_grant_status" == "400" || "$direct_grant_status" == "401" ]]; then
  echo "PASS: Direct Access Grant dinonaktifkan dan permintaan ditolak."
else
  echo "FAIL: Direct Access Grant menghasilkan HTTP ${direct_grant_status}." >&2
  failures=$((failures + 1))
fi

printf 'Jumlah kegagalan: %d\n' "$failures"
exit "$failures"
```

### 9.6.4 Skrip Pengumpulan Bukti (`scripts/collect-evidence.sh`)

Skrip ini mengumpulkan artefak status layanan, log kontainer, metadata konfigurasi OpenID, hash SHA-256 berkas sumber, serta memastikan tidak ada nilai `FLASK_CLIENT_SECRET` yang bocor ke dalam direktori `reports/`.

```bash
nano scripts/collect-evidence.sh
```

**Source Code `scripts/collect-evidence.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "${BASH_SOURCE[0]}")/.."
mkdir -p reports

docker compose ps > reports/compose-ps.txt
docker compose images > reports/compose-images.txt
docker compose config --no-interpolate > reports/compose-no-interpolate.yaml
docker compose logs --no-color --tail 200 > reports/service-logs.txt

set -a
# shellcheck disable=SC1091
source .env
set +a

curl --fail --silent --show-error \
  http://localhost:9000/health/ready \
  > reports/keycloak-readiness.json

curl --fail --silent --show-error \
  http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration \
  > reports/openid-configuration.json

curl --fail --silent --show-error \
  http://localhost:5000/healthz \
  > reports/app-health.json

sha256sum \
  compose.yaml \
  realm/devsecops-lab-realm.json \
  app/Dockerfile \
  app/app.py \
  app/requirements.txt \
  > reports/source-sha256.txt

if grep -R --fixed-strings --quiet "${FLASK_CLIENT_SECRET:-VALUE_NOT_SET}" reports; then
  echo "FAIL: client secret terdeteksi dalam reports." >&2
  exit 1
fi

echo "PASS: evidence tersimpan pada reports/. Tinjau ulang sebelum dibagikan."
```

![Konfigurasi scripts/collect-evidence.sh](assets/bab-9-/assets/prak-8.png)

## 9.7 Pembangkitan Kredensial dan Validasi Statis

Seluruh skrip diberi izin eksekusi (`chmod +x`), kemudian dijalankan `./scripts/generate-env.sh` untuk membangkitkan berkas `.env` dengan izin akses `-rw-------` (`600`). Perintah `sed` digunakan untuk memverifikasi daftar variabel tanpa mengekspos nilainya.

```bash
chmod +x scripts/*.sh
./scripts/generate-env.sh
ls -l .env
sed -n 's/^\([^=]*\)=.*/\1=<REDACTED>/p' .env
```

![Pembangkitan .env dan Verifikasi Redacted](assets/bab-9-/assets/prak-9.png)

Selanjutnya dijalankan validasi statis menggunakan `./scripts/validate-lab.sh` serta pemeriksaan layanan dan image yang terdaftar pada `compose.yaml`.

```bash
./scripts/validate-lab.sh
docker compose config --services
docker compose config --images
```

![Validasi Statis dan Konfigurasi Compose](assets/bab-9-/assets/prak-10.png)

## 9.8 Pembangunan Image dan Aktivasi Layanan Laboratorium

Image aplikasi Flask dibangun menggunakan `docker compose build --pull app` untuk memastikan lapisan *multi-stage* dan pengguna non-root (`10001:10001`) terbentuk dengan benar.

```bash
docker compose build --pull app
```

![Build Image Aplikasi Flask](assets/bab-9-/assets/prak-11.png)

Setelah image berhasil dibangun, seluruh layanan dijalankan di latar belakang menggunakan `docker compose up -d` dan diperiksa status kesehatannya dengan `docker compose ps`.

```bash
docker compose up -d
```

![Aktivasi Layanan Docker Compose](assets/bab-9-/assets/prak-12.png)

```bash
docker compose ps
```

![Status Kontainer Docker Compose](assets/bab-9-/assets/prak-13.png)

Log kontainer `keycloak` diperiksa untuk memverifikasi bahwa proses impor otomatis realm `devsecops-lab` dari `/opt/keycloak/data/import/devsecops-lab-realm.json` berhasil diselesaikan tanpa galat.

```bash
docker compose logs --tail 100 keycloak
```

![Log Impor Realm Keycloak](assets/bab-9-/assets/prak-14.png)

Pengujian kesiapan titik akhir kesehatan Keycloak (`:9000/health/ready`), aplikasi Flask (`:5000/healthz`), serta metadata penemuan OpenID Connect (`/.well-known/openid-configuration`) dijalankan untuk memastikan seluruh layanan siap melayani autentikasi.

```bash
until curl --fail --silent http://localhost:9000/health/ready >/dev/null; do sleep 3; done
curl --fail http://localhost:5000/healthz
curl --fail http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration | python3 -m json.tool | sed -n '1,30p'
```

![Verifikasi Endpoint Kesehatan dan OpenID Configuration](assets/bab-9-/assets/prak-15.png)

## 9.9 Pengujian Autentikasi SSO dan Otorisasi RBAC

Pengujian fungsional dilakukan melalui peramban dengan melakukan autentikasi sebagai pengguna `mahasiswa1` (yang hanya memiliki peran `viewer`). Halaman utama menampilkan klaim identitas yang berhasil divalidasi dari token OIDC.

![Identitas Tervalidasi Pengguna mahasiswa1](assets/bab-9-/assets/prak-16.png)

Saat pengguna `mahasiswa1` mengakses endpoint `/viewer`, server mengembalikan respons HTTP 200 dengan pesan `Role viewer diterima.`.

![Akses Endpoint Viewer oleh mahasiswa1](assets/bab-9-/assets/prak-17.png)

Sebaliknya, ketika `mahasiswa1` mencoba mengakses endpoint `/admin`, mekanisme RBAC menolak permintaan tersebut dengan kode status HTTP 403 (`{"error":"forbidden","required_role":"admin"}`).

![Penolakan Akses Endpoint Admin oleh mahasiswa1](assets/bab-9-/assets/prak-18.png)

Selanjutnya dilakukan **Logout SSO** dan autentikasi ulang menggunakan akun `adminlab` yang memiliki peran `viewer` dan `admin`.

![Identitas Tervalidasi Pengguna adminlab](assets/bab-9-/assets/prak-19.png)

Dengan peran yang dimiliki, pengguna `adminlab` berhasil mengakses endpoint `/viewer` maupun endpoint `/admin` dengan respons HTTP 200.

![Akses Endpoint Viewer oleh adminlab](assets/bab-9-/assets/prak-20.png)

![Akses Endpoint Admin oleh adminlab](assets/bab-9-/assets/prak-21.png)

## 9.10 Pengujian Negatif, Hardening, Persistensi, dan Pengumpulan Bukti

Pengujian negatif dijalankan menggunakan skrip `./scripts/negative-tests.sh` untuk memverifikasi penolakan terhadap akses tanpa sesi, *redirect URI* tidak terdaftar, permintaan tanpa PKCE, dan *Direct Access Grant*.

```bash
./scripts/negative-tests.sh
```

![Hasil Pengujian Negatif Otomatis](assets/bab-9-/assets/prak-22.png)

Selanjutnya dilakukan inspeksi *hardening* pada kontainer `app` untuk memastikan kontainer berjalan sebagai `uid=10001(appuser)`, memiliki sistem berkas utama bersifat *read-only* (`ReadOnly=true`), `CapDrop=["ALL"]`, serta hanya mengizinkan penulisan sementara pada direktori `/tmp`.

```bash
docker compose exec app id
docker inspect devsecops-bab09-app-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
docker compose exec app sh -c 'touch /should-fail'
docker compose exec app sh -c 'touch /tmp/allowed && test -f /tmp/allowed'
```

![Verifikasi Hardening Kontainer Aplikasi](assets/bab-9-/assets/prak-23.png)

Persistensi data *realm* pada volume PostgreSQL diuji dengan melakukan *restart* pada layanan `keycloak` dan memastikan titik akhir konfigurasi OpenID `devsecops-lab` tetap tersedia.

```bash
docker compose exec db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
docker compose restart keycloak
curl --fail http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration >/dev/null
```

![Pengujian Persistensi Realm Setelah Restart Keycloak](assets/bab-9-/assets/prak-24.png)

Seluruh bukti pengujian dikumpulkan secara otomatis melalui skrip `./scripts/collect-evidence.sh` dan dibuatkan manifes integritas berkas `reports-manifest-sha256.txt`.

```bash
./scripts/collect-evidence.sh
find reports -maxdepth 1 -type f -printf '%f\n' 2>/dev/null | sort
sha256sum reports/* > reports-manifest-sha256.txt
```

![Pengumpulan Evidence dan Manifes SHA-256](assets/bab-9-/assets/prak-25.png)

## 9.11 Pembersihan Lingkungan Praktikum

Setelah seluruh pengujian dan pengumpulan bukti selesai, layanan laboratorium dihentikan menggunakan perintah pembersihan standar (mempertahankan volume database) maupun pembersihan penuh apabila data laboratorium tidak lagi diperlukan:

```bash
# Pembersihan standar (mempertahankan volume database)
docker compose down --remove-orphans

# Pembersihan penuh (menghapus volume database dan image lokal)
docker compose down --volumes --remove-orphans
docker image rm devsecops-bab09-flask:1.0
```