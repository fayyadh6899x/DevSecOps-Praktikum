# BAB 6 — Arsitektur Logging Terpusat (Fluent Bit), Korelasi Request ID, Redaction, dan Analisis Insiden DevSecOps

## 6.1 Verifikasi Direktori Kerja dan Konfigurasi `.gitignore`

Tahap awal praktikum dimulai dengan memastikan lokasi kerja berada di dalam direktori proyek `~/docker-lab-github/bab-6-pmb/pmb-devsecops-lab` menggunakan perintah `pwd`.

```bash
cd ~/docker-lab-github/bab-6-pmb/pmb-devsecops-lab
pwd
```

![Verifikasi direktori kerja bab-6-pmb](assets/bab-6-pmb/assets-pmb/prak-1.png)

Selanjutnya, berkas `.gitignore` diperiksa untuk memastikan kredensial lingkungan (`.env`), laporan hasil pengujian (`reports/*` kecuali `.gitkeep`), berkas log sementara (`*.log`), dan artefak Python tidak ter-commit ke repositori Git.

```bash
nano .gitignore
```

**Source Code `.gitignore`:**

```gitignore
.env
reports/*
!reports/.gitkeep
*.log
__pycache__/
*.py[cod]
.pytest_cache/
.coverage
cookies.txt
```

![Konfigurasi .gitignore](assets/bab-6-pmb/assets-pmb/prak-2.png)

## 6.2 Arsitektur Layanan (`compose.yaml`) dan Struktur Proyek

Berkas `compose.yaml` mengorkestrasi enam layanan yang dipisahkan ke dalam dua jaringan logis (`app-net` dan `logging-net`) serta menerapkan penguatan keamanan kontainer (`no-new-privileges:true`, `read_only: true` dengan `tmpfs` pada `/tmp`, dan pengiriman log melalui driver `fluentd` ke `127.0.0.1:24224`):

1. **`app-db` (`postgres:16-alpine`)**: basis data utama untuk menyimpan transaksi pendaftaran aplikasi pada jaringan `app-net`.
2. **`log-db` (`postgres:16-alpine`)**: basis data terpisah khusus untuk menampung aliran log terpusat pada jaringan `logging-net`.
3. **`fluent-bit` (`fluent/fluent-bit:4.2.8`)**: pengumpul dan penyalur (*forwarder*) log yang menerima log dari kontainer aplikasi pada port `24224`, menyediakan endpoint pemantauan pada port `2020`, dan menyimpannya secara persisten ke `log-db` dengan mekanisme *buffering* (`fluent-bit-buffer`).
4. **`auth-service`**: layanan autentikasi internal yang berjalan pada port `8081`.
5. **`registration-api`**: portal web dan API pendaftaran mahasiswa baru yang diekspos pada `127.0.0.1:8080`.
6. **`verification-worker`**: pekerja latar belakang (*background worker*) yang memproses antrean verifikasi pendaftaran secara asinkron.

```bash
nano compose.yaml
```

**Source Code `compose.yaml`:**

```yaml
name: pmb-lab
x-fluentd-logging: &fluentd-logging
  driver: fluentd
  options:
    fluentd-address: "127.0.0.1:24224"
    fluentd-async: "true"
    fluentd-buffer-limit: "4096"
    tag: "pmb.{{.Name}}"
x-app-environment: &app-environment
  APP_DB_HOST: app-db
  APP_DB_PORT: "5432"
  APP_DB_NAME: ${APP_DB_NAME}
  APP_DB_USER: ${APP_DB_USER}
  APP_DB_PASSWORD: ${APP_DB_PASSWORD}
x-app-security: &app-security
  security_opt:
    - no-new-privileges:true
  read_only: true
  tmpfs:
    - /tmp:size=16M,mode=1777
  extra_hosts:
    - "host.docker.internal:host-gateway"
services:
  app-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${APP_DB_NAME}
      POSTGRES_USER: ${APP_DB_ADMIN_USER}
      POSTGRES_PASSWORD: ${APP_DB_ADMIN_PASSWORD}
      APP_DB_USER: ${APP_DB_USER}
      APP_DB_PASSWORD: ${APP_DB_PASSWORD}
    volumes:
      - app-db-data:/var/lib/postgresql/data
      - ./init-app:/docker-entrypoint-initdb.d:ro
    networks:
      - app-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 10s
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
  log-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${LOG_DB_NAME}
      POSTGRES_USER: ${LOG_DB_ADMIN_USER}
      POSTGRES_PASSWORD: ${LOG_DB_ADMIN_PASSWORD}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - log-db-data:/var/lib/postgresql/data
      - ./init-log:/docker-entrypoint-initdb.d:ro
    networks:
      - logging-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 10s
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
  fluent-bit:
    image: fluent/fluent-bit:4.2.8
    environment:
      LOG_DB_NAME: ${LOG_DB_NAME}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - ./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro
      - fluent-bit-buffer:/var/log/flb-storage
    ports:
      - "127.0.0.1:24224:24224"
      - "127.0.0.1:2020:2020"
    networks:
      - logging-net
    depends_on:
      log-db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
  auth-service:
    build:
      context: ./app
      network: host
    command:
      - gunicorn
      - --no-control-socket
      - --bind
      - 0.0.0.0:8081
      - --workers
      - "2"
      - --threads
      - "2"
      - --access-logfile
      - "-"
      - --error-logfile
      - "-"
      - auth_service:app
    environment:
      HOME: /tmp
      PYTHONUNBUFFERED: "1"
      LAB_USERNAME: ${LAB_USERNAME}
      LAB_USER_REF: ${LAB_USER_REF}
      LAB_PASSWORD_SALT: ${LAB_PASSWORD_SALT}
      LAB_PASSWORD_HASH: ${LAB_PASSWORD_HASH}
    networks:
      - app-net
    depends_on:
      fluent-bit:
        condition: service_started
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8081/healthz', timeout=2)"]
      interval: 5s
      timeout: 3s
      retries: 20
    <<: *app-security
    logging: *fluentd-logging
    restart: unless-stopped
  registration-api:
    build:
      context: ./app
      network: host
    command:
      - gunicorn
      - --no-control-socket
      - --bind
      - 0.0.0.0:8080
      - --workers
      - "2"
      - --threads
      - "2"
      - --access-logfile
      - "-"
      - --error-logfile
      - "-"
      - registration_api:app
    environment:
      <<: *app-environment
      HOME: /tmp
      PYTHONUNBUFFERED: "1"
      AUTH_URL: ${AUTH_URL}
      SESSION_SECRET: ${SESSION_SECRET}
      WORKER_POLL_SECONDS: ${WORKER_POLL_SECONDS}
    ports:
      - "127.0.0.1:8080:8080"
    networks:
      - app-net
    depends_on:
      app-db:
        condition: service_healthy
      auth-service:
        condition: service_healthy
      fluent-bit:
        condition: service_started
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2)"]
      interval: 5s
      timeout: 3s
      retries: 20
    <<: *app-security
    logging: *fluentd-logging
    restart: unless-stopped
  verification-worker:
    build:
      context: ./app
      network: host
    command: ["python", "worker.py"]
    environment:
      <<: *app-environment
      HOME: /tmp
      PYTHONUNBUFFERED: "1"
      WORKER_POLL_SECONDS: ${WORKER_POLL_SECONDS}
    networks:
      - app-net
    depends_on:
      app-db:
        condition: service_healthy
      fluent-bit:
        condition: service_started
    <<: *app-security
    logging: *fluentd-logging
    restart: unless-stopped
volumes:
  app-db-data:
  log-db-data:
  fluent-bit-buffer:
networks:
  app-net:
    internal: false
  logging-net:
    internal: false
```

Kelengkapan berkas proyek dan validasi nama layanan diverifikasi menggunakan `find` dan `docker compose config --services`.

```bash
find . -maxdepth 3 -type f | sort
```

![Struktur lengkap direktori proyek pmb-devsecops-lab](assets/bab-6-pmb/assets-pmb/prak-3.png)

```bash
docker compose config --services
```

![Daftar enam layanan aktif pada compose.yaml](assets/bab-6-pmb/assets-pmb/prak-4.png)

## 6.3 Inisialisasi Kredensial (`setup.sh`) dan Validasi Statis (`validate.sh`)

Skrip `./scripts/setup.sh` menyalin templat `.env.example` menjadi `.env` dengan izin akses `600`, menghasilkan nilai kredensial heksadesimal acak untuk basis data maupun *session secret*, serta memberikan izin eksekusi pada seluruh skrip inisialisasi dan skrip otomatisasi.

**Source Code `scripts/setup.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "$0")/.."
if [[ -f .env ]]; then
    echo "[INFO] .env sudah ada; konfigurasi dipertahankan."
else
    cp .env.example .env
    chmod 600 .env
    random_hex() {
        if command -v openssl >/dev/null 2>&1; then
            openssl rand -hex 24
        else
            python3 -c 'import secrets; print(secrets.token_hex(24))'
        fi
    }
    sed -i "s/change-me-app-admin/$(random_hex)/" .env
    sed -i "s/change-me-app-writer/$(random_hex)/" .env
    sed -i "s/change-me-log-admin/$(random_hex)/" .env
    sed -i "s/change-me-log-writer/$(random_hex)/" .env
    sed -i "s/change-me-session-secret/$(random_hex)/" .env
    echo "[PASS] .env dibuat dengan credential acak."
fi
chmod +x init-app/01-init-app.sh init-log/01-init-log.sh
chmod +x scripts/*.sh
echo "[INFO] Login laboratorium: student / StudentLab!2026"
echo "[INFO] Berikutnya: make validate && make up"
```

```bash
./scripts/setup.sh
```

![Tampilan skrip setup.sh](assets/bab-6-pmb/assets-pmb/prak-5.png)

![Keluaran eksekusi setup.sh](assets/bab-6-pmb/assets-pmb/prak-7.png)

Selanjutnya, skrip `./scripts/validate.sh` menjalankan pemeriksaan sintaks Bash/Shell, kompilasi kode Python, verifikasi skema YAML `compose.yaml`, *unit test* modul `test_common.py`, serta validasi `docker compose config`.

**Source Code `scripts/validate.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "$0")/.."
for script in scripts/*.sh; do
    bash -n "$script"
done
sh -n init-app/01-init-app.sh
sh -n init-log/01-init-log.sh
python3 -m compileall -q app tests 2>/dev/null || python3 -m compileall -q app
python3 - <<'PY'
from pathlib import Path
import yaml
with Path("compose.yaml").open(encoding="utf-8") as stream:
    document = yaml.safe_load(stream)
assert isinstance(document, dict)
assert set(document["services"]) == {
    "app-db", "log-db", "fluent-bit", "auth-service",
    "registration-api", "verification-worker"
}
print("[PASS] YAML Compose dapat diparse dan enam service ditemukan")
PY
python3 -m unittest discover -s app/tests -v
if command -v docker >/dev/null 2>&1; then
    [[ -f .env ]] || { echo "[FAIL] Jalankan ./scripts/setup.sh terlebih dahulu" >&2; exit 1; }
    docker compose config --quiet
    echo "[PASS] docker compose config"
else
    echo "[SKIP] Docker CLI tidak tersedia; validasi runtime dijalankan di laptop laboratorium."
fi
echo "[PASS] Validasi statis selesai."
```

```bash
./scripts/validate.sh
```

![Tampilan skrip validate.sh](assets/bab-6-pmb/assets-pmb/prak-6.png)

![Keluaran eksekusi validate.sh](assets/bab-6-pmb/assets-pmb/prak-8.png)

## 6.4 Aktivasi Layanan dan Pemeriksaan Kesiapan Endpoint

Seluruh kontainer dibangun dan dijalankan di latar belakang menggunakan `docker compose up -d --build`. Kesiapan layanan kemudian diverifikasi melalui `docker compose ps`, endpoint kesehatan `registration-api` (`http://127.0.0.1:8080/healthz`), HTTP server pemantauan `fluent-bit` (`http://127.0.0.1:2020/api/v1/health`), serta antarmuka halaman login portal PMB (`http://127.0.0.1:8080/login`).

```bash
docker compose up -d --build
```

![Aktivasi enam layanan pmb-lab](assets/bab-6-pmb/assets-pmb/prak-9.png)

```bash
docker compose ps
```

![Pemeriksaan status kontainer melalui docker compose ps](assets/bab-6-pmb/assets-pmb/prak-10.png)

```bash
curl -fsS http://127.0.0.1:8080/healthz
```

![Respons healthz dari registration-api](assets/bab-6-pmb/assets-pmb/prak-11.png)

```bash
curl -fsS http://127.0.0.1:2020/api/v1/health
```

![Respons health dari Fluent Bit API](assets/bab-6-pmb/assets-pmb/prak-12.png)

![Halaman login Portal Pendaftaran Mahasiswa Baru](assets/bab-6-pmb/assets-pmb/prak-13.png)

## 6.5 Pengujian Skenario Alur Normal dan Skenario Insiden (`timeout`)

### 6.5.1 Skenario Alur Normal (`VERIFIED`)

Pengujian alur normal dijalankan secara otomatis melalui `./scripts/demo-normal.sh` maupun secara manual melalui peramban dengan akun sintetis `student / StudentLab!2026`. Alur transaksi berjalan dari `login_success` $\rightarrow$ `registration_submitted` $\rightarrow$ `verification_started` $\rightarrow$ `verification_completed` sehingga menghasilkan status `VERIFIED` pada percobaan pertama (`attempt = 1`).

```bash
./scripts/demo-normal.sh
```

![Hasil eksekusi otomatis demo-normal.sh](assets/bab-6-pmb/assets-pmb/prak-14.png)

![Pengisian formulir pendaftaran manual pada mode normal](assets/bab-6-pmb/assets-pmb/prak-15.png)

![Halaman status verifikasi menampilkan status VERIFIED](assets/bab-6-pmb/assets-pmb/prak-16.png)

### 6.5.2 Skenario Insiden Gangguan (`FAILED` / `VERIFY-TIMEOUT`)

Untuk menguji ketahanan sistem serta keterlacakan insiden, diaktifkan simulasi gangguan ketergantungan eksternal menggunakan `./scripts/demo-incident.sh` dan `./scripts/set-incident.sh timeout`. Pekerja latar belakang (`verification-worker`) melakukan percobaan ulang sebanyak tiga kali (`verification_retry × 3`) sebelum mencatat kegagalan `dependency_timeout` dengan kode `VERIFY-TIMEOUT` dan status akhir `FAILED`.

```bash
./scripts/demo-incident.sh
```

![Hasil eksekusi otomatis demo-incident.sh](assets/bab-6-pmb/assets-pmb/prak-17.png)

![Pengiriman pendaftaran manual saat mode insiden timeout aktif](assets/bab-6-pmb/assets-pmb/prak-18.png)

![Halaman status verifikasi menampilkan status FAILED dan kode VERIFY-TIMEOUT](assets/bab-6-pmb/assets-pmb/prak-19.png)

Setelah pengujian insiden selesai, mode gangguan dikembalikan ke normal melalui `./scripts/set-incident.sh none`.

## 6.6 Korelasi `request_id` dan Analisis Insiden pada Basis Data Log

Setiap transaksi yang masuk dibekali pengenal unik `X-Request-ID` yang disimpan pada tabel `registrations` di `app-db` sekaligus diteruskan ke setiap baris log JSON di `log-db` (`logs.fluentbit`). Penelusuran dilakukan dengan mengambil `request_id` transaksi yang gagal (`REQ-4c6b0936a7864aa3a70e49ffe3cd4c15`) dan mengeksekusi kueri rekonstruksi insiden `queries/incident-analysis.sql`.

```bash
set -a; source .env; set +a
docker compose exec -T app-db \
  psql -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" \
  -c 'SELECT public_id, status, attempt, failure_code, request_id FROM registrations ORDER BY submitted_at DESC;'
```

![Daftar transaksi dan request_id pada app-db](assets/bab-6-pmb/assets-pmb/prak-20.png)

```bash
nano queries/incident-analysis.sql
```

![Konfigurasi variabel investigated_request_id pada incident-analysis.sql](assets/bab-6-pmb/assets-pmb/prak-21.png)

```bash
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  --file=/dev/stdin < queries/incident-analysis.sql
```

![Hasil rekonstruksi lini masa kejadian berdasarkan request_id](assets/bab-6-pmb/assets-pmb/prak-22.png)

Hasil kueri memperlihatkan lini masa lengkap dari satu `request_id` lintas layanan (`registration-api` dan `verification-worker`), dimulai dari `registration_submitted`, `http_request`, `verification_started`, tiga kali `verification_retry` berlevel `WARN`, hingga ditutup oleh `dependency_timeout` berlevel `ERROR` dengan `error_code = VERIFY-TIMEOUT`.

## 6.7 Pengujian Pipeline, Redaction, Buffering Log, dan Pengumpulan Bukti

### 6.7.1 Verifikasi Menyeluruh dan Unit Test Redaction

Skrip `./scripts/verify.sh` memastikan seluruh layanan sehat, ketersediaan rekaman log di `log-db`, serta kebersihan log dari kebocoran kredensial atau data pribadi (PII). Selain itu, *unit test* `test_common.py` dijalankan di dalam kontainer `registration-api` untuk memverifikasi penyamaran (*redaction*) atribut sensitif dan validasi format `request_id`.

```bash
./scripts/verify.sh
```

![Keluaran verifikasi menyeluruh melalui verify.sh](assets/bab-6-pmb/assets-pmb/prak-23.png)

```bash
docker compose run --rm --no-deps registration-api \
  python -m unittest discover -s tests -v
```

![Hasil pengujian unit test redaction dan validasi request_id](assets/bab-6-pmb/assets-pmb/prak-24.png)

### 6.7.2 Pengujian Ketahanan Buffering Fluent Bit

Untuk membuktikan keandalan penyimpanan sementara (*filesystem buffering*) pada Fluent Bit saat basis data log tidak tersedia:

1. Dicatat jumlah awal rekaman pada `logs.fluentbit` sebanyak **1.667 baris**.
2. Kontainer `log-db` dihentikan sementara menggunakan `docker compose stop log-db`.
3. Dilakukan pengiriman transaksi baru melalui portal (`REQ-bc8b67c52f654e198a28b8acf65c6745`) saat `log-db` dalam keadaan mati.
4. Kontainer `log-db` diaktifkan kembali menggunakan `docker compose start log-db`.
5. Jumlah rekaman pada `logs.fluentbit` meningkat menjadi **1.817 baris**, yang membuktikan bahwa seluruh log selama periode gangguan tersimpan aman di buffer Fluent Bit dan terkirim ulang secara otomatis setelah basis data log pulih.

![Jumlah awal record pada logs.fluentbit sebelum stop log-db](assets/bab-6-pmb/assets-pmb/prak-25.png)

![Penghentian sementara layanan log-db](assets/bab-6-pmb/assets-pmb/prak-26.png)

![Transaksi baru dikirim saat log-db sedang berhenti](assets/bab-6-pmb/assets-pmb/prak-27.png)

![Aktivasi kembali layanan log-db](assets/bab-6-pmb/assets-pmb/prak-28.png)

![Peningkatan jumlah record logs.fluentbit setelah log-db aktif kembali](assets/bab-6-pmb/assets-pmb/prak-29.png)

### 6.7.3 Pengumpulan Artefak Bukti (`collect-evidence.sh`)

Artefak bukti audit dikumpulkan ke dalam direktori `reports/` menggunakan `./scripts/collect-evidence.sh` tanpa menyertakan berkas `.env`.

```bash
./scripts/collect-evidence.sh
ls -a reports/
```

![Eksekusi skrip collect-evidence.sh](assets/bab-6-pmb/assets-pmb/prak-30.png)

![Daftar lima berkas bukti yang dihasilkan di direktori reports/](assets/bab-6-pmb/assets-pmb/prak-31.png)

## 6.8 Ringkasan Hasil Validasi dan Pembersihan Lingkungan

Berdasarkan seluruh pengujian yang telah dijalankan, berikut adalah ringkasan status validasi Bab 6:

* `[PASS]` Login sintetis berhasil; kegagalan dicatat tanpa password (tidak ada password atau cookie pada log).
* `[PASS]` Record `SUBMITTED` terbentuk dengan `request_id` dan dapat dikorelasikan lintas layanan.
* `[PASS]` Status transaksi berubah menjadi `VERIFIED` pada mode normal.
* `[PASS]` Tiga kali *retry* dan kode kegagalan `VERIFY-TIMEOUT` tercatat pada mode insiden `timeout`.
* `[PASS]` Ketiga layanan aplikasi (`auth-service`, `registration-api`, `verification-worker`) tercatat pada `logs.fluentbit`.
* `[PASS]` Transaksi baru kembali berhasil diproses setelah mode dikembalikan ke `none`.
* `[PASS]` Query pemeriksaan *secret* menghasilkan nol temuan kebocoran kredensial maupun data sensitif.

Setelah seluruh tahapan praktikum selesai, lingkungan laboratorium dibersihkan dengan perintah berikut:

```bash
# Menghentikan seluruh kontainer dan menghapus container yatim
docker compose down --remove-orphans

# Menghentikan kontainer sekaligus menghapus seluruh volume data persisten
docker compose down --volumes --remove-orphans
```
