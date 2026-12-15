# BAB 4 — Implementasi Reverse Proxy Nginx, Terminasi SSL/TLS, dan Isolasi Layanan (Apache dan Flask)

## 4.1 Persiapan Struktur Direktori Praktikum

Tahap awal praktikum dimulai dengan menyiapkan struktur direktori kerja di dalam `~/docker-lab-github/bab-4`. Menggunakan perintah `mkdir -p`, dibentuk lima komponen direktori utama arsitektur layanan, yaitu `apache/sites` untuk konten web statis Apache, `nginx/conf` untuk berkas konfigurasi *reverse proxy*, `certs` untuk menyimpan pasangan kunci dan sertifikat SSL/TLS, `logs/nginx` untuk penyimpanan log persisten pada host, serta `app` untuk kode sumber aplikasi backend Flask.

```bash
mkdir -p bab-4/{apache/sites,nginx/conf,certs,logs/nginx,app}
cd bab-4
la -a
```

![Struktur direktori kerja bab-4](assets/bab-4-/assets/prak-1.png)

## 4.2 Pembuatan Sertifikat SSL/TLS Self-Signed

Untuk mengamankan komunikasi HTTP menggunakan HTTPS, dibuat sertifikat SSL/TLS *self-signed* berenkripsi RSA 2048-bit yang berlaku selama 365 hari untuk nama domain `localhost` dan alamat IP `127.0.0.1` menggunakan utilitas `openssl`. Setelah kunci privat (`certs/lab.key`) dan sertifikat publik (`certs/lab.crt`) terbentuk, hak akses berkas dikeraskan menggunakan `chmod 600` pada kunci privat agar hanya dapat diakses oleh pemiliknya dan `chmod 644` pada sertifikat publik.

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key \
  -out certs/lab.crt \
  -subj "/CN=localhost/O=DevSecOps Docker Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
chmod 600 certs/lab.key
chmod 644 certs/lab.crt
```

## 4.3 Konfigurasi Orkestrasi Layanan (`compose.yaml`)

Berkas `compose.yaml` mengorkestrasi tiga layanan di dalam jaringan *bridge* internal bernama `web-net`:

* **`proxy` (`nginx:alpine`)**: bertindak sebagai satu-satunya pintu gerbang eksternal dengan memetakan port lokal `127.0.0.1:8080:80` dan `127.0.0.1:8443:443`. Layanan ini memasang (*mount*) berkas konfigurasi Nginx serta sertifikat SSL secara *read-only* (`:ro`), menyinkronkan direktori log ke `./logs/nginx`, serta menunggu `apache-web` berjalan dan `flask-app` mencapai status `healthy`.
* **`apache-web` (`httpd:2.4-alpine`)**: menyajikan berkas web statis dari `./apache/sites` secara *read-only* pada jaringan internal tanpa mengekspos port ke host.
* **`flask-app` (dibangun dari `./app`)**: layanan API backend berbasis Python yang berjalan pada jaringan internal dan dilengkapi mekanisme *healthcheck* menggunakan modul `urllib.request` ke rute `http://127.0.0.1:5000/health`.

```bash
nano compose.yaml
```

**Source Code `compose.yaml`:**

```yaml
services:
  proxy:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
      - "127.0.0.1:8443:443"
    volumes:
      - ./nginx/conf:/etc/nginx/conf.d:ro
      - ./certs:/etc/nginx/certs:ro
      - ./logs/nginx:/var/log/nginx
    networks:
      - web-net
    depends_on:
      apache-web:
        condition: service_started
      flask-app:
        condition: service_healthy
  apache-web:
    image: httpd:2.4-alpine
    volumes:
      - ./apache/sites:/usr/local/apache2/htdocs:ro
    networks:
      - web-net
  flask-app:
    build:
      context: ./app
    networks:
      - web-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 5s
networks:
  web-net:
    driver: bridge
```

![Konfigurasi compose.yaml](assets/bab-4-/assets/prak-2.png)

## 4.4 Konfigurasi Reverse Proxy Nginx dan Layanan Apache

### 4.4.1 Konfigurasi Virtual Host dan Terminasi TLS (`nginx/conf/default.conf`)

Konfigurasi Nginx mendefinisikan dua *upstream* internal (`apache_backend` pada `apache-web:80` dan `flask_backend` pada `flask-app:5000`). Blok `server` pada port `80` mengalihkan seluruh trafik HTTP ke `https://$host:8443$request_uri` dengan kode status permanen `301`. Pada blok `server` port `443 ssl`, diterapkan protokol `TLSv1.2` dan `TLSv1.3`, header keamanan HTTP (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`), serta perutean lalu lintas ke layanan Apache untuk `/` dan ke layanan Flask untuk `/api/`.

```bash
nano nginx/conf/default.conf
```

**Source Code `nginx/conf/default.conf`:**

```nginx
upstream apache_backend {
    server apache-web:80;
}
upstream flask_backend {
    server flask-app:5000;
}
server {
    listen 80;
    server_name localhost;
    return 301 https://$host:8443$request_uri;
}
server {
    listen 443 ssl;
    server_name localhost;
    ssl_certificate     /etc/nginx/certs/lab.crt;
    ssl_certificate_key /etc/nginx/certs/lab.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "no-referrer" always;
    location / {
        proxy_pass http://apache_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    location /api/ {
        proxy_pass http://flask_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

![Konfigurasi default.conf Nginx](assets/bab-4-/assets/prak-3.png)

### 4.4.2 Halaman Web Statis Apache (`apache/sites/index.html`)

Halaman utama untuk layanan `apache-web` disiapkan di dalam `apache/sites/index.html` sebagai bukti bahwa permintaan menuju rute akar (`/`) berhasil disajikan oleh server Apache di belakang *reverse proxy* Nginx, lengkap dengan tautan uji menuju `/api/`.

```bash
nano apache/sites/index.html
```

**Source Code `apache/sites/index.html`:**

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>DevSecOps Bab 4</title>
</head>
<body>
    <h1>Apache di Belakang Nginx</h1>
    <p>Halaman Bab 4 berhasil dilayani melalui reverse proxy.</p>
    <p><a href="/api/">Uji Flask API</a></p>
</body>
</html>
```

![Kode sumber index.html Apache](assets/bab-4-/assets/prak-4.png)

## 4.5 Pengembangan Layanan Backend Flask dan Dockerfile

### 4.5.1 Daftar Dependensi (`app/requirements.txt`)

Berkas `app/requirements.txt` mengunci versi paket *framework* web `Flask==3.1.2` dan server WSGI produksi `gunicorn==23.0.0`.

```bash
nano app/requirements.txt
```

**Source Code `app/requirements.txt`:**

```text
Flask==3.1.2
gunicorn==23.0.0
```

![Isi berkas requirements.txt](assets/bab-4-/assets/prak-5.png)

### 4.5.2 Kode Sumber Aplikasi (`app/app.py`)

Aplikasi backend `app/app.py` menyediakan *endpoint* `/` yang mengembalikan informasi status JSON beserta header `X-Forwarded-Proto` yang diteruskan oleh Nginx, serta *endpoint* `/health` untuk keperluan *healthcheck* internal Docker.

```bash
nano app/app.py
```

**Source Code `app/app.py`:**

```python
from flask import Flask, jsonify, request

app = Flask(__name__)


@app.get("/")
def index():
    return jsonify(
        status="ok",
        service="flask-app",
        message="API Bab 4 berhasil diakses melalui Nginx",
        forwarded_proto=request.headers.get("X-Forwarded-Proto"),
    )


@app.get("/health")
def health():
    return jsonify(status="healthy"), 200
```

![Kode sumber app.py](assets/bab-4-/assets/prak-6.png)

### 4.5.3 Konfigurasi Image Kontainer (`app/Dockerfile`)

`app/Dockerfile` membangun image backend berbasis `python:3.12-slim` dan menjalankan Gunicorn menggunakan akun sistem non-root `appuser` (`UID 10001`).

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
RUN useradd --system --uid 10001 --no-create-home appuser
USER appuser
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

![Konfigurasi Dockerfile](assets/bab-4-/assets/prak-7.png)

## 4.6 Validasi Sintaks dan Aktivasi Layanan

Validasi struktur konfigurasi Docker Compose dijalankan menggunakan perintah `docker compose config --services`, yang mengonfirmasi ketiga layanan (`flask-app`, `apache-web`, dan `proxy`) terdefinisi dengan benar tanpa kesalahan sintaks.

```bash
docker compose config --services
```

![Validasi layanan Docker Compose](assets/bab-4-/assets/prak-8.png)

Selanjutnya, pembangunan image dan aktivasi seluruh kontainer di latar belakang dijalankan dengan `docker compose up -d --build`. Ketiga kontainer berhasil aktif dengan layanan `bab-4-flask-app-1` mencapai status `Healthy`.

```bash
docker compose up -d --build
```

![Aktivasi kontainer Docker Compose](assets/bab-4-/assets/prak-9.png)

Status operasional layanan diverifikasi melalui `docker compose ps`, yang menunjukkan `bab-4-proxy-1` melayani port `127.0.0.1:8080->80/tcp` dan `127.0.0.1:8443->443/tcp`, sedangkan `bab-4-apache-web-1` dan `bab-4-flask-app-1` berjalan secara internal.

```bash
docker compose ps
```

![Status operasional layanan](assets/bab-4-/assets/prak-10.png)

## 4.7 Pengujian Pengalihan HTTP, Terminasi TLS, dan Perutean Reverse Proxy

1. **Pengujian Pengalihan HTTP ke HTTPS**: Permintaan `curl -I http://localhost:8080/` menghasilkan kode status `HTTP/1.1 301 Moved Permanently` dengan tujuan pengalihan `Location: https://localhost:8443/`.

```bash
curl -I http://localhost:8080/
```

![Pengujian redirect HTTP 301](assets/bab-4-/assets/prak-11.png)

2. **Pengujian Akses HTTPS ke Rute Utama (`/`)**: Permintaan `curl -k -i https://localhost:8443/` mengembalikan `HTTP/1.1 200 OK`, header keamanan HTTP (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`), serta halaman HTML milik layanan Apache.

```bash
curl -k -i https://localhost:8443/
```

![Pengujian akses HTTPS rute utama](assets/bab-4-/assets/prak-12.png)

3. **Pengujian Akses HTTPS ke API Backend (`/api/`)**: Permintaan `curl -k https://localhost:8443/api/` mengembalikan respons JSON dari layanan `flask-app` dengan nilai `"forwarded_proto": "https"`.

```bash
curl -k https://localhost:8443/api/
```

![Pengujian endpoint /api/](assets/bab-4-/assets/prak-13.png)

4. **Pengujian Endpoint Kesehatan Melalui Reverse Proxy (`/api/health`)**: Permintaan `curl -k -i https://localhost:8443/api/health` mengembalikan kode status `HTTP/1.1 200 OK` disertai header keamanan HTTP yang dikonfigurasi pada Nginx.

```bash
curl -k -i https://localhost:8443/api/health
```

![Pengujian endpoint /api/health](assets/bab-4-/assets/prak-14.png)

5. **Verifikasi Negosiasi Protokol TLS**: Pengujian dengan `openssl s_client` mengonfirmasi bahwa negosiasi koneksi terenkripsi berhasil terjalin menggunakan protokol `TLSv1.3` dengan *ciphersuite* `TLS_AES_256_GCM_SHA384` dan sertifikat `CN = localhost, O = DevSecOps Docker Lab`.

```bash
openssl s_client \
  -connect localhost:8443 \
  -servername localhost \
  -brief </dev/null
```

![Verifikasi negosiasi TLSv1.3](assets/bab-4-/assets/prak-15.png)

## 4.8 Pemeriksaan Isolasi Layanan dan Audit Log Nginx

Untuk memastikan layanan backend hanya dapat diakses melalui *reverse proxy*, aturan pada `compose.yaml` menempatkan seluruh layanan di dalam jaringan internal yang sama (`web-net`) namun hanya mendefinisikan pemetaan `ports:` pada layanan `proxy`. Layanan `apache-web` dan `flask-app` dibiarkan tanpa *published port* ke mesin host sehingga tidak dapat diakses langsung dari luar jaringan Docker, melainkan hanya melalui blok `upstream` dan `proxy_pass` pada Nginx.

Pemeriksaan kembali dengan `docker compose ps` mengonfirmasi tidak adanya port host yang terbuka pada kontainer backend.

```bash
docker compose ps
```

![Verifikasi isolasi port pada docker compose ps](assets/bab-4-/assets/prak-16.png)

Konektivitas internal dari dalam kontainer `proxy` menuju nama layanan `apache-web` dan `flask-app` diuji menggunakan perintah `docker compose exec`:

```bash
docker compose exec proxy wget -qO- http://apache-web/
```

![Uji komunikasi internal proxy ke apache-web](assets/bab-4-/assets/prak-17.png)

```bash
docker compose exec proxy wget -qO- http://flask-app:5000/health
```

![Uji komunikasi internal proxy ke flask-app](assets/bab-4-/assets/prak-18.png)

Selanjutnya, dilakukan pemeriksaan pada berkas log persisten Nginx di direktori host `logs/nginx/access.log` dan `logs/nginx/error.log`. Catatan `access.log` merekam seluruh riwayat permintaan pengujian (kode `301` dan `200`), sedangkan `error.log` hanya menampilkan pesan inisialisasi `[notice]` tanpa adanya galat.

```bash
tail -n 20 logs/nginx/access.log
```

![Pemeriksaan logs/nginx/access.log](assets/bab-4-/assets/prak-19.png)

```bash
tail -n 20 logs/nginx/error.log
```

![Pemeriksaan logs/nginx/error.log](assets/bab-4-/assets/prak-20.png)

## 4.9 Ringkasan Hasil Validasi dan Pembersihan Lingkungan

Berdasarkan seluruh pengujian yang telah dilakukan, berikut adalah ringkasan status verifikasi praktikum Bab 4:

* `[PASS]` `docker compose config` tidak menghasilkan galat.
* `[PASS]` `flask-app` berstatus `healthy`.
* `[PASS]` HTTP port `8080` menghasilkan *redirect* `301`.
* `[PASS]` HTTPS port `8443` menampilkan halaman Apache.
* `[PASS]` `/api/` menghasilkan JSON Flask.
* `[PASS]` `TLS 1.2` atau `TLS 1.3` berhasil dinegosiasikan.
* `[PASS]` Apache dan Flask tidak memiliki *published port*.
* `[PASS]` Request tercatat pada *access log* Nginx.

Setelah praktikum selesai, kontainer dan jaringan virtual yang digunakan dihentikan dengan perintah pembersihan berikut:

```bash
# Menghentikan kontainer dan menghapus jaringan virtual
docker compose down

# Menghentikan kontainer sekaligus menghapus volume terkait
docker compose down -v
```