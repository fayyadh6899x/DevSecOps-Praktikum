# BAB 3 — Orkestrasi Aplikasi Multi-Kontainer Menggunakan Docker Compose (Nginx, Flask, dan PostgreSQL)

## 3.1 Persiapan Struktur Direktori Praktikum

Tahap awal praktikum dimulai dengan menyiapkan struktur direktori kerja di dalam `~/docker-lab-github/bab-3`. Menggunakan perintah `mkdir -p`, dibuat dua subdirektori terpisah yaitu `app` untuk menyimpan kode sumber dan definisi image layanan backend Python/Flask, serta `html` untuk menampung berkas halaman statis yang akan dipasang (*bind mount*) ke layanan web server Nginx.

```bash
mkdir -p ~/docker-lab-github/bab-3/app
mkdir -p ~/docker-lab-github/bab-3/html
cd ~/docker-lab-github/bab-3
```

![Pembuatan Struktur Direktori Kerja Bab 3](assets/bab-3-/assets/prak-1.png)

## 3.2 Konfigurasi Arsitektur Layanan (`compose.yaml`)

Arsitektur aplikasi multi-kontainer didefinisikan secara deklaratif pada berkas `compose.yaml`. Konfigurasi ini mengorkestrasi tiga layanan utama yang terisolasi dalam dua segmen jaringan virtual (`frontend` dan `backend`):

* **`web` (`nginx:alpine`)**: bertindak sebagai *reverse proxy* dan *web server* statis yang dipetakan ke antarmuka lokal `127.0.0.1:8080`. Layanan ini hanya terhubung ke jaringan `frontend` dan bergantung pada layanan `app`.
* **`app` (dibangun dari `./app`)**: layanan backend Flask yang terhubung ke jaringan `frontend` dan `backend` sebagai perantara komunikasi antara *reverse proxy* dan basis data. Layanan ini dikonfigurasi dengan `depends_on` berbasis kondisi `service_healthy` agar baru dijalankan setelah layanan `db` siap menerima koneksi.
* **`db` (`postgres:16-alpine`)**: layanan basis data relasional PostgreSQL yang terisolasi pada jaringan `backend` dengan penyimpanan data persisten melalui volume bernama `pg-data`, serta dilengkapi *healthcheck* menggunakan `pg_isready`.

```bash
nano compose.yaml
```

**Source Code `compose.yaml`:**

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - frontend
    depends_on:
      - app
  app:
    build:
      context: ./app
    environment:
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: labdb
      DB_USER: labuser
      DB_PASS: labpass123
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: labdb
      POSTGRES_USER: labuser
      POSTGRES_PASSWORD: labpass123
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U labuser -d labdb
      interval: 5s
      timeout: 5s
      retries: 5
volumes:
  pg-data:
networks:
  frontend:
  backend:
```

![Konfigurasi Docker Compose](assets/bab-3-/assets/prak-2.png)

## 3.3 Pengembangan Layanan Backend Flask dan Dockerfile

### 3.3.1 Daftar Dependensi (`app/requirements.txt`)

Berkas `app/requirements.txt` mendefinisikan tiga pustaka utama yang dibutuhkan oleh aplikasi backend:

* **`Flask==3.1.2`**: *micro-framework* web Python ringan yang menangani perutean HTTP dan serialisasi respons JSON.
* **`psycopg[binary]==3.2.9`**: adaptor dan driver basis data PostgreSQL modern untuk Python (Psycopg 3) dengan paket biner siap pakai agar tidak memerlukan kompilasi pustaka C secara manual saat pembangunan image.
* **`gunicorn==23.0.0`**: server HTTP WSGI (*Web Server Gateway Interface*) kelas produksi untuk menjalankan aplikasi Flask secara stabil dengan dukungan multi-pekerja (*multi-worker*).

```bash
nano app/requirements.txt
```

**Source Code `app/requirements.txt`:**

```text
Flask==3.1.2
psycopg[binary]==3.2.9
gunicorn==23.0.0
```

![Konfigurasi Requirements Aplikasi Python](assets/bab-3-/assets/prak-3.png)

### 3.3.2 Kode Sumber Aplikasi (`app/app.py`)

Kode sumber `app/app.py` mengatur koneksi ke basis data PostgreSQL melalui fungsi `database_connection()` yang membaca konfigurasi dari variabel lingkungan. Aplikasi ini menyediakan dua *endpoint* HTTP:

* **`/`**: mengeksekusi kueri `SELECT version();` untuk mengonfirmasi konektivitas antara Nginx, Flask, dan PostgreSQL serta menampilkan versi sistem basis data dalam format JSON.
* **`/health`**: mengeksekusi kueri ringan `SELECT 1;` sebagai titik pemeriksaan kesehatan layanan yang mengembalikan kode status HTTP `200` (`healthy`) atau `503` (`unhealthy`).

```bash
nano app/app.py
```

**Source Code `app/app.py`:**

```python
import os
import psycopg
from flask import Flask, jsonify

app = Flask(__name__)


def database_connection():
    return psycopg.connect(
        host=os.environ["DB_HOST"],
        port=os.getenv("DB_PORT", "5432"),
        dbname=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASS"],
    )


@app.get("/")
def index():
    try:
        with database_connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT version();")
                database_version = cursor.fetchone()[0]
        return jsonify(
            status="ok",
            message="Nginx, Flask, dan PostgreSQL berhasil terhubung",
            database=database_version,
        )
    except Exception as error:
        return jsonify(
            status="error",
            message="Koneksi database gagal",
            detail=str(error),
        ), 500


@app.get("/health")
def health():
    try:
        with database_connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT 1;")
                cursor.fetchone()
        return jsonify(status="healthy"), 200
    except Exception:
        return jsonify(status="unhealthy"), 503
```

![Kode Sumber Aplikasi Backend Flask](assets/bab-3-/assets/prak-4.png)

### 3.3.3 Konfigurasi Image Kontainer (`app/Dockerfile`)

`app/Dockerfile` menggunakan *base image* `python:3.12-slim` untuk menjaga ukuran image tetap ringkas. Untuk menerapkan prinsip keamanan *least privilege*, dibuat pengguna sistem non-root `appuser` dengan `UID 10001` sebelum aplikasi dijalankan menggunakan Gunicorn pada port `5000` dengan 2 proses pekerja.

```bash
nano app/Dockerfile
```

**Source Code `app/Dockerfile`:**

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd --system --uid 10001 appuser
USER appuser
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

![Konfigurasi Dockerfile Layanan Backend](assets/bab-3-/assets/prak-5.png)

## 3.4 Konfigurasi Reverse Proxy Nginx dan Konten Statis

### 3.4.1 Konfigurasi Reverse Proxy (`nginx.conf`)

Berkas `nginx.conf` mengatur Nginx agar meneruskan seluruh permintaan HTTP pada rute `/` ke grup *upstream* `flask_backend` (`app:5000`) sembari menyisipkan header informasi klien asli (`Host`, `X-Real-IP`, `X-Forwarded-For`, dan `X-Forwarded-Proto`). Selain itu, blok `location = /static.html` dikonfigurasi untuk menyajikan berkas HTML statis secara langsung dari direktori `/usr/share/nginx/html`.

```bash
nano nginx.conf
```

**Source Code `nginx.conf`:**

```nginx
upstream flask_backend {
    server app:5000;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://flask_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    location = /static.html {
        root /usr/share/nginx/html;
    }
}
```

![Konfigurasi Reverse Proxy Nginx](assets/bab-3-/assets/prak-6.png)

### 3.4.2 Halaman Web Statis (`html/static.html` / `html/index.html`)

Berkas HTML statis disiapkan di dalam direktori lokal `html/` untuk menguji mekanisme *bind mount* (*read-only*) ke dalam kontainer `web` dan dapat diakses melalui alamat `http://localhost:8080/static.html`.

```bash
nano html/index.html
```

**Source Code `html/static.html`:**

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Laboratorium Docker Compose</title>
</head>
<body>
    <h1>Docker Compose Bab 3</h1>
    <p>Bind mount Nginx berhasil digunakan.</p>
</body>
</html>
```

![Kode Sumber Halaman Web Statis HTML](assets/bab-3-/assets/prak-7.png)

## 3.5 Validasi Sintaks dan Aktivasi Layanan Docker Compose

Sebelum menjalankan kontainer, validasi sintaks berkas `compose.yaml` dilakukan menggunakan perintah `docker compose config` dan `docker compose config --services`. Keluaran daftar layanan (`db`, `app`, dan `web`) tanpa pesan galat memastikan struktur YAML telah valid.

```bash
docker compose config
docker compose config --services
```

![Validasi Struktur dan Daftar Layanan Docker Compose](assets/bab-3-/assets/prak-8.png)

Selanjutnya, pembangunan image dan aktivasi seluruh layanan di latar belakang dijalankan menggunakan perintah `docker compose up -d --build`. Docker secara berurutan membentuk jaringan terisolasi `bab-3_backend` dan `bab-3_frontend`, menunggu kontainer `bab-3-db-1` mencapai status `Healthy`, lalu mengaktifkan kontainer `bab-3-app-1` dan `bab-3-web-1`.

```bash
docker compose up -d --build
```

![Pembangunan Image dan Aktivasi Layanan Kontainer](assets/bab-3-/assets/prak-9.png)

Status operasional seluruh layanan diverifikasi menggunakan `docker compose ps`, yang menunjukkan `bab-3-db-1` berstatus `Up (healthy)`, `bab-3-app-1` aktif pada port internal `5000/tcp`, dan `bab-3-web-1` melayani permintaan eksternal melalui pemetaan `127.0.0.1:8080->80/tcp`.

```bash
docker compose ps
```

![Pemeriksaan Status Operasional Kontainer](assets/bab-3-/assets/prak-10.png)

## 3.6 Pengujian Konektivitas, Health Check, dan Log Layanan

Pengujian integrasi penuh (*end-to-end*) dilakukan menggunakan utilitas `curl`:

1. **Pengujian Rute Utama (`/`)**: Mengirimkan permintaan ke `http://localhost:8080/` yang diteruskan oleh Nginx ke Flask dan PostgreSQL, menghasilkan respons JSON `"status": "ok"` beserta informasi versi `PostgreSQL 16.15`.

```bash
curl http://localhost:8080/
```

![Pengujian Konektivitas Rute Utama Aplikasi](assets/bab-3-/assets/prak-11.png)

2. **Pengujian Endpoint Kesehatan (`/health`)**: Mengirimkan permintaan dengan opsi `-i` ke `http://localhost:8080/health` untuk memeriksa header respons HTTP, yang mengembalikan `HTTP/1.1 200 OK` dan payload `{"status":"healthy"}`.

```bash
curl -i http://localhost:8080/health
```

![Pengujian Endpoint Health Check](assets/bab-3-/assets/prak-12.png)

3. **Pengujian Konten Statis (`/static.html`)**: Mengakses `http://localhost:8080/static.html` membuktikan bahwa Nginx melayani berkas HTML hasil *bind mount* secara langsung.

```bash
curl http://localhost:8080/static.html
```

![Pengujian Akses Halaman Web Statis](assets/bab-3-/assets/prak-13.png)

4. **Pemeriksaan Log Gabungan**: Perintah `docker compose logs --tail 5` digunakan untuk meninjau log kesiapan basis data PostgreSQL, proses *worker* Gunicorn pada kontainer `app-1`, serta riwayat kode respons HTTP `200` pada kontainer `web-1`.

```bash
docker compose logs --tail 5
```

![Pemeriksaan Log Gabungan Seluruh Layanan](assets/bab-3-/assets/prak-14.png)

## 3.7 Pembersihan Lingkungan Praktikum

Setelah seluruh tahapan pengujian selesai, kontainer dan jaringan virtual yang dibuat dapat dihentikan menggunakan perintah berikut:

```bash
# Menghentikan kontainer dan jaringan (mempertahankan volume pg-data)
docker compose down

# Menghentikan kontainer sekaligus menghapus volume database persisten
docker compose down -v
```