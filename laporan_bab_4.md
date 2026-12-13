# BAB 4 — Implementasi Reverse Proxy, HTTPS, dan Isolasi Jaringan

## 4.1 Persiapan Struktur Direktori

Tahap awal dilakukan dengan menyiapkan struktur direktori kerja untuk menyimpan berkas konfigurasi reverse proxy, konten web statis, kode sumber aplikasi backend, sertifikat SSL/TLS, serta catatan log layanan. Seluruh berkas proyek ditempatkan di dalam direktori `~/docker-lab-github/bab-4`.

Perintah `mkdir -p` dengan ekspansi kurung kurawal (*brace expansion*) digunakan untuk membuat lima direktori utama beserta subdirektorinya secara otomatis dalam satu langkah, yaitu `apache/sites`, `nginx/conf`, `certs`, `logs/nginx`, dan `app`. Selanjutnya, perintah `cd` digunakan untuk berpindah ke direktori `bab-4`.

```bash
mkdir -p bab-4/{apache/sites,nginx/conf,certs,logs/nginx,app}
cd bab-4
```

Untuk memastikan seluruh direktori komponen arsitektur layanan telah terbentuk sesuai rancangan, dilakukan pemeriksaan isi direktori menggunakan perintah `ls -a`.

![Struktur direktori kerja proyek](bab-4/assets/prak-1.png)

## 4.2 Pembuatan Sertifikat SSL/TLS Self-Signed

Untuk mengamankan komunikasi HTTP menggunakan enkripsi TLS/SSL pada lingkungan pengujian lokal, dibuat pasangan kunci privat dan sertifikat publik *self-signed* menggunakan utilitas `openssl`.

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key \
  -out certs/lab.crt \
  -subj "/CN=localhost/O=DevSecOps Docker Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

Perintah tersebut menghasilkan kunci privat RSA 2048-bit (`certs/lab.key`) dan sertifikat publik X.509 (`certs/lab.crt`) yang berlaku selama 365 hari untuk domain `localhost` serta alamat IP `127.0.0.1`. Setelah sertifikat terbentuk, hak akses berkas diatur untuk menjaga keamanan kunci privat:

```bash
chmod 600 certs/lab.key
chmod 644 certs/lab.crt
```

Pengaturan izin `600` memastikan kunci privat hanya dapat dibaca dan ditulis oleh pemiliknya, sedangkan izin `644` mengizinkan sertifikat publik dibaca oleh layanan yang membutuhkannya.

## 4.3 Konfigurasi Arsitektur Layanan Docker Compose

Arsitektur aplikasi multi-kontainer diatur di dalam berkas `compose.yaml` menggunakan satu jaringan internal berjenis *bridge* bernama `web-net`.

```bash
nano compose.yaml
```

Konfigurasi tersebut mendefinisikan tiga layanan utama dengan pembagian peran dan batasan akses sebagai berikut:

- **proxy**: menggunakan image `nginx:alpine` sebagai pintu masuk utama (*reverse proxy*). Layanan ini memetakan port lokal host `8080` ke port `80` kontainer dan port `8443` ke port `443` kontainer. Berkas konfigurasi Nginx, sertifikat SSL, serta direktori `logs/nginx` dipasang (*mount*) ke dalam kontainer. Layanan `proxy` dikonfigurasi agar berjalan hanya setelah `apache-web` aktif dan `flask-app` berstatus sehat (`healthy`).
- **apache-web**: menggunakan image `httpd:2.4-alpine` untuk menyajikan halaman web statis dari direktori `./apache/sites` secara *read-only* pada port internal `80`.
- **flask-app**: dibangun dari direktori lokal `./app` dan dilengkapi mekanisme *healthcheck* internal yang memeriksa kesiapan rute `/health` pada port internal `5000`.

Untuk menjamin layanan backend hanya dapat diakses melalui *reverse proxy*, hanya layanan `proxy` yang mendefinisikan pemetaan `ports:` ke mesin host. Layanan `apache-web` dan `flask-app` tidak mengekspos port ke host dan hanya berkomunikasi di dalam jaringan internal `web-net`.

![Konfigurasi Docker Compose](bab-4/assets/prak-2.png)

## 4.4 Konfigurasi Nginx sebagai Reverse Proxy dan Terminasi TLS

Pengaturan routing lalu lintas serta enkripsi HTTPS pada Nginx disimpan di dalam berkas `nginx/conf/default.conf`.

```bash
nano nginx/conf/default.conf
```

Konfigurasi mendefinisikan dua blok `upstream` internal untuk merujuk layanan backend di jaringan `web-net`, yaitu `apache_backend` yang mengarah ke `apache-web:80` dan `flask_backend` yang mengarah ke `flask-app:5000`.

Pada blok `server` port `80`, seluruh permintaan HTTP biasa dialihkan secara permanen menuju jalur HTTPS pada port `8443` menggunakan kode status `301`. Sementara itu, blok `server` port `443` mengaktifkan protokol enkripsi `TLSv1.2` dan `TLSv1.3` menggunakan sertifikat `lab.crt` dan kunci privat `lab.key`, serta menyertakan header keamanan HTTP. Pengaturan `proxy_pass` kemudian meneruskan lalu lintas rute utama (`/`) ke `apache_backend` dan rute `/api/` ke `flask_backend`.

![Konfigurasi Nginx sebagai reverse proxy](bab-4/assets/prak-3.png)

## 4.5 Menyiapkan Halaman Web Statis Apache

Konten halaman web statis yang akan dilayani oleh kontainer `apache-web` disimpan pada berkas `apache/sites/index.html`.

```bash
nano apache/sites/index.html
```

Berkas HTML tersebut memuat judul dokumen **DevSecOps Bab 4**, judul utama **Apache di Belakang Nginx**, keterangan konfirmasi penyajian halaman melalui *reverse proxy*, serta sebuah tautan menuju rute `/api/` untuk menguji penerusan permintaan ke layanan backend Flask.

![Halaman web statis Apache](bab-4/assets/prak-4.png)

## 4.6 Menyiapkan Dependensi Aplikasi Backend

Aplikasi backend membutuhkan pustaka Python yang dicantumkan di dalam berkas `app/requirements.txt` agar dapat dipasang oleh `pip` saat pembangunan image.

```bash
nano app/requirements.txt
```

Dependensi yang didefinisikan dikunci pada versi spesifik untuk menjaga konsistensi lingkungan pembangunan kontainer, yaitu:

- **`Flask==3.1.2`**: framework web Python untuk menyediakan endpoint API HTTP.
- **`gunicorn==23.0.0`**: server WSGI untuk menjalankan aplikasi Flask pada lingkungan kontainer.

![Dependensi aplikasi backend](bab-4/assets/prak-5.png)

## 4.7 Implementasi Aplikasi Backend Flask

Kode sumber aplikasi backend disimpan pada berkas `app/app.py`.

```bash
nano app/app.py
```

Aplikasi menyediakan dua endpoint HTTP `GET`:

1. **`/`** — mengembalikan respons dalam format JSON yang memuat status layanan (`ok`), pesan konfirmasi akses melalui Nginx, serta nilai header `X-Forwarded-Proto` yang diteruskan oleh *reverse proxy*.
2. **`/health`** — mengembalikan respons JSON `{"status": "healthy"}` dengan kode status HTTP `200` untuk kebutuhan pemeriksaan kesehatan (*healthcheck*) oleh Docker Compose.

![Kode sumber aplikasi Flask](bab-4/assets/prak-6.png)

## 4.8 Membuat Dockerfile Aplikasi Backend

Berkas `app/Dockerfile` digunakan untuk membangun image kontainer bagi layanan `flask-app`.

```bash
nano app/Dockerfile
```

Pembangunan image menggunakan `python:3.12-slim` sebagai *base image* dengan direktori kerja `/app`. Setelah dependensi dari `requirements.txt` dipasang dan `app.py` disalin ke dalam image, Dockerfile membuat pengguna sistem non-root bernama `appuser` dengan UID `10001` untuk meningkatkan keamanan eksekusi kontainer. Kontainer membuka port `5000` dan menjalankan aplikasi menggunakan Gunicorn dengan dua proses pekerja (*workers*).

![Dockerfile aplikasi backend](bab-4/assets/prak-7.png)

## 4.9 Validasi Konfigurasi Docker Compose

Sebelum menjalankan layanan, validasi sintaksis dan daftar layanan pada berkas `compose.yaml` dilakukan menggunakan perintah:

```bash
docker compose config --services
```

Keluaran terminal menampilkan tiga layanan yang dikenali tanpa pesan kesalahan, yaitu `flask-app`, `apache-web`, dan `proxy`. Hasil ini memastikan struktur konfigurasi YAML telah valid.

![Validasi daftar layanan Docker Compose](bab-4/assets/prak-8.png)

## 4.10 Membangun dan Menjalankan Kontainer

Seluruh image layanan dibangun dan dijalankan di latar belakang (*detached mode*) menggunakan perintah:

```bash
docker compose up -d --build
```

Hasil eksekusi menunjukkan bahwa Docker Compose membentuk jaringan internal `bab-4_web-net` dan menjalankan ketiga kontainer. Kontainer `bab-4-flask-app-1` mencapai status `Healthy`, sedangkan `bab-4-apache-web-1` dan `bab-4-proxy-1` aktif dengan status `Started`.

![Proses membangun dan menjalankan layanan](bab-4/assets/prak-9.png)

## 4.11 Memeriksa Status Kontainer

Status operasional dan pemetaan port seluruh layanan diperiksa menggunakan perintah:

```bash
docker compose ps
```

Keluaran tabel menunjukkan ketiga kontainer telah berjalan aktif selama 9 menit. Kontainer `bab-4-apache-web-1` dan `bab-4-flask-app-1` (berstatus `healthy`) hanya membuka port internal masing-masing (`80/tcp` dan `5000/tcp`), sementara `bab-4-proxy-1` memetakan port host `127.0.0.1:8080` ke `80/tcp` dan `127.0.0.1:8443` ke `443/tcp`.

![Status kontainer Docker Compose](bab-4/assets/prak-10.png)

## 4.12 Pengujian Pengalihan HTTP, HTTPS, dan Endpoint Aplikasi

### 4.12.1 Pengujian Pengalihan Otomatis HTTP ke HTTPS

Pengujian pertama dilakukan untuk memverifikasi pengalihan otomatis permintaan HTTP biasa pada port `8080` menuju port HTTPS `8443`:

```bash
curl -I http://localhost:8080/
```

Keluaran header menunjukkan kode status `HTTP/1.1 301 Moved Permanently` dengan nilai `Location: https://localhost:8443/`, yang membuktikan bahwa pengalihan permanen menuju jalur terenkripsi berfungsi sesuai konfigurasi.

![Pengujian pengalihan otomatis HTTP ke HTTPS](bab-4/assets/prak-11.png)

### 4.12.2 Pengujian Akses HTTPS ke Halaman Utama Apache

Pengujian akses ke rute utama melalui jalur HTTPS dilakukan menggunakan opsi `-k` (untuk menerima sertifikat *self-signed*) dan `-i` (untuk menampilkan header respons):

```bash
curl -k -i https://localhost:8443/
```

Hasil keluaran menampilkan status `HTTP/1.1 200 OK` beserta header keamanan HTTP (`X-Content-Type-Options`, `X-Frame-Options`, dan `Referrer-Policy`) diikuti kode HTML halaman statis dari layanan `apache-web`.

![Pengujian akses HTTPS ke halaman utama Apache](bab-4/assets/prak-12.png)

### 4.12.3 Pengujian Akses HTTPS ke Endpoint API Flask

Pengujian penerusan rute `/api/` ke layanan backend Flask dilakukan dengan perintah:

```bash
curl -k https://localhost:8443/api/
```

Keluaran terminal mengembalikan respons JSON dari `flask-app` dengan status `"ok"` dan nilai `"forwarded_proto": "https"`, yang membuktikan bahwa Nginx meneruskan permintaan terenkripsi beserta informasi protokol asalnya ke backend Flask.

![Pengujian akses HTTPS ke endpoint API Flask](bab-4/assets/prak-13.png)

### 4.12.4 Pengujian Endpoint Health Check melalui HTTPS

Pemeriksaan rute `/api/health` melalui jalur HTTPS dilakukan dengan perintah:

```bash
curl -k -i https://localhost:8443/api/health
```

Hasil pengujian menampilkan status `HTTP/1.1 200 OK` dengan tipe konten `application/json`, header keamanan HTTP, serta isi respons `{"status":"healthy"}`.

![Pengujian endpoint health check melalui HTTPS](bab-4/assets/prak-14.png)

### 4.12.5 Pengujian Negosiasi Protokol TLS/SSL

Detail jabat tangan (*handshake*) TLS/SSL dan informasi sertifikat diperiksa menggunakan `openssl s_client`:

```bash
openssl s_client \
  -connect localhost:8443 \
  -servername localhost \
  -brief </dev/null
```

Keluaran terminal mengonfirmasi koneksi berhasil terjalin (`CONNECTION ESTABLISHED`) dengan negosiasi protokol `TLSv1.3`, *ciphersuite* `TLS_AES_256_GCM_SHA384`, serta identitas sertifikat *self-signed* `CN = localhost, O = DevSecOps Docker Lab`.

![Pengujian negosiasi protokol TLS/SSL](bab-4/assets/prak-15.png)

## 4.13 Pemeriksaan Isolasi Jaringan dan Komunikasi Internal

Untuk memverifikasi bahwa arsitektur menerapkan prinsip isolasi jaringan dengan satu pintu masuk (*single entry point*), dilakukan pemeriksaan ulang status port kontainer setelah layanan berjalan selama 6 jam:

```bash
docker compose ps
```

Hasil pemeriksaan mengonfirmasi bahwa `bab-4-apache-web-1` dan `bab-4-flask-app-1` tidak memiliki *published port* ke mesin host, sedangkan `bab-4-proxy-1` menjadi satu-satunya layanan yang terhubung ke antarmuka lokal `127.0.0.1:8080` dan `127.0.0.1:8443`.

![Pemeriksaan isolasi jaringan dan port kontainer](bab-4/assets/prak-16.png)

Selanjutnya, komunikasi internal antar-kontainer di dalam jaringan `web-net` diuji langsung dari dalam kontainer `proxy` menuju `apache-web` menggunakan resolusi DNS internal Docker:

```bash
docker compose exec proxy wget -qO- http://apache-web/
```

Keluaran terminal menampilkan kode sumber halaman HTML milik `apache-web`, yang membuktikan koneksi internal antar-layanan berjalan lancar.

![Pengujian komunikasi internal proxy ke apache-web](bab-4/assets/prak-17.png)

Pengujian serupa dilakukan dari kontainer `proxy` menuju layanan `flask-app` pada port internal `5000`:

```bash
docker compose exec proxy wget -qO- http://flask-app:5000/health
```

Keluaran terminal mengembalikan respons JSON `{"status":"healthy"}`, yang memastikan kontainer `proxy` dapat menjangkau endpoint internal backend Flask secara langsung.

![Pengujian komunikasi internal proxy ke flask-app](bab-4/assets/prak-18.png)

## 4.14 Pemeriksaan Log Layanan Nginx

Catatan riwayat akses Nginx yang disimpan secara persisten pada direktori host `logs/nginx/access.log` diperiksa menggunakan perintah:

```bash
tail -n 20 logs/nginx/access.log
```

Keluaran terminal menampilkan catatan permintaan dari klien (`curl/8.5.0`) melalui IP `172.18.0.1`, mencakup kode status pengalihan `301` pada akses HTTP serta kode sukses `200` pada akses HTTPS ke rute `/`, `/api/`, dan `/api/health`.

![Pemeriksaan access log Nginx](bab-4/assets/prak-19.png)

Pemeriksaan juga dilakukan terhadap catatan kesalahan Nginx pada berkas `logs/nginx/error.log`:

```bash
tail -n 20 logs/nginx/error.log
```

Isi log hanya menampilkan pesan informasi (`[notice]`) terkait inisialisasi layanan `nginx/1.31.5` dan aktivasi proses pekerja tanpa adanya pesan kesalahan (`[error]`), yang membuktikan bahwa layanan berjalan stabil.

![Pemeriksaan error log Nginx](bab-4/assets/prak-20.png)

## 4.15 Menghentikan dan Membersihkan Layanan

Setelah seluruh tahapan pengujian selesai dilakukan, kontainer dan jaringan yang dibuat oleh Docker Compose dihentikan dan dihapus menggunakan perintah:

```bash
docker compose down
```

Apabila diperlukan pembersihan menyeluruh termasuk menghapus volume yang terhubung dengan konfigurasi Compose, dapat digunakan perintah:

```bash
docker compose down -v
```

## 4.16 Kesimpulan

Berdasarkan rangkaian implementasi dan pengujian pada Bab 4, arsitektur aplikasi multi-kontainer dengan pola *reverse proxy* dan isolasi jaringan berhasil dijalankan sesuai kriteria pengujian berikut:

- `[PASS]` Konfigurasi `docker compose config` valid dan tidak menghasilkan galat.
- `[PASS]` Layanan backend `flask-app` berjalan normal dengan status `healthy`.
- `[PASS]` Permintaan HTTP pada port `8080` menghasilkan pengalihan permanen (`301`) ke HTTPS.
- `[PASS]` Akses HTTPS pada port `8443` berhasil menampilkan halaman statis dari `apache-web`.
- `[PASS]` Rute `/api/` berhasil diteruskan oleh Nginx dan mengembalikan respons JSON dari `flask-app`.
- `[PASS]` Koneksi terenkripsi berhasil dinegosiasikan menggunakan protokol `TLSv1.3`.
- `[PASS]` Layanan backend Apache dan Flask terisolasi di jaringan internal `web-net` tanpa mengekspos *published port* ke mesin host.
- `[PASS]` Seluruh aktivitas permintaan klien tercatat secara persisten pada berkas `access.log` Nginx.
