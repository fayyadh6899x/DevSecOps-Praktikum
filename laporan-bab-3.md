# BAB 3 — Implementasi dan Pengujian Docker Compose

## 3.1 Persiapan Struktur Direktori

Tahap awal dilakukan dengan menyiapkan struktur direktori kerja untuk menyimpan berkas konfigurasi, kode sumber aplikasi backend, dan halaman web statis. Seluruh berkas ditempatkan di dalam direktori `~/docker-lab-github/bab-3`.

Direktori `app` digunakan untuk menyimpan kode sumber dan konfigurasi pembangunan image aplikasi Flask, sedangkan direktori `html` digunakan untuk menyimpan berkas halaman web statis yang akan disajikan oleh Nginx. Perintah `mkdir -p` digunakan agar direktori beserta direktori induknya dapat dibuat secara otomatis apabila belum tersedia.

```bash
mkdir -p ~/docker-lab-github/bab-3/app
mkdir -p ~/docker-lab-github/bab-3/html
cd ~/docker-lab-github/bab-3
```

Setelah direktori dibuat, perintah `cd` digunakan untuk berpindah ke direktori `bab-3`. Lokasi kerja aktif dapat dikenali melalui prompt terminal.

![Pembuatan struktur direktori kerja](bab-3/assets/prak-1.png)

## 3.2 Konfigurasi Arsitektur Layanan

Arsitektur aplikasi disusun menggunakan Docker Compose dan terdiri atas tiga layanan utama, yaitu `web`, `app`, dan `db`. Ketiga layanan tersebut memiliki peran yang berbeda dan saling berkomunikasi melalui jaringan Docker yang telah ditentukan.

- **web**: menggunakan image `nginx:alpine` sebagai web server sekaligus reverse proxy. Layanan ini menerima permintaan dari host melalui port `8080` dan meneruskannya ke layanan backend melalui jaringan `frontend`.
- **app**: merupakan aplikasi backend berbasis Flask yang dibangun dari direktori lokal `./app`. Layanan ini menerima konfigurasi koneksi basis data melalui environment variables dan terhubung ke jaringan `frontend` serta `backend`.
- **db**: menggunakan image `postgres:16-alpine` sebagai layanan basis data PostgreSQL. Data basis data disimpan secara persisten menggunakan volume `pg-data` dan kesiapan layanan diperiksa melalui mekanisme healthcheck.

Layanan `app` dikonfigurasi agar bergantung pada kondisi kesehatan layanan `db`. Dengan demikian, backend baru dijalankan setelah PostgreSQL dinyatakan sehat. Pemisahan jaringan `frontend` dan `backend` juga membatasi komunikasi antarlayanan sesuai kebutuhan arsitektur.

Berkas konfigurasi dibuat atau disunting menggunakan:

```bash
nano compose.yaml
```

![Konfigurasi Docker Compose](bab-3/assets/prak-2.png)

## 3.3 Menyiapkan Dependensi Aplikasi

Aplikasi backend membutuhkan beberapa pustaka Python yang dicantumkan di dalam berkas `requirements.txt`. Berkas ini digunakan oleh `pip` ketika image aplikasi dibangun.

```bash
nano app/requirements.txt
```

Dependensi yang digunakan adalah:

- **Flask**: framework Python untuk membangun aplikasi web dan menyediakan endpoint HTTP.
- **psycopg**: adaptor PostgreSQL untuk Python yang memungkinkan aplikasi melakukan koneksi dan menjalankan perintah SQL pada basis data.
- **Gunicorn**: server WSGI untuk menjalankan aplikasi Flask pada lingkungan kontainer. Gunicorn digunakan sebagai server aplikasi, bukan server pengembangan bawaan Flask.

![Dependensi aplikasi Python](bab-3/assets/prak-ketinggalan.png)

## 3.4 Implementasi Aplikasi Backend Flask

Kode sumber backend disimpan pada berkas `app.py` di dalam direktori `app`.

```bash
nano app/app.py
```

Aplikasi menggunakan Flask untuk menyediakan endpoint HTTP dan `psycopg` untuk berkomunikasi dengan PostgreSQL. Fungsi `database_connection()` menyiapkan koneksi berdasarkan parameter yang dibaca dari environment variables, seperti host, port, nama basis data, nama pengguna, dan kata sandi. Pendekatan ini memungkinkan konfigurasi koneksi diatur melalui Docker Compose tanpa menuliskan kredensial secara langsung di dalam kode aplikasi.

Aplikasi menyediakan dua endpoint utama:

1. **`/`** — menjalankan kueri `SELECT version();` untuk memeriksa konektivitas ke PostgreSQL dan mengambil informasi versi basis data. Hasilnya dikembalikan dalam format JSON.
2. **`/health`** — menjalankan kueri sederhana `SELECT 1;` untuk memeriksa apakah aplikasi dapat berkomunikasi dengan basis data. Jika pemeriksaan berhasil, endpoint mengembalikan status HTTP `200` dengan status kesehatan `healthy`. Jika terjadi kegagalan, aplikasi mengembalikan status HTTP `503`.

![Kode sumber aplikasi Flask](bab-3/assets/prak-3.png)

## 3.5 Membuat Dockerfile Aplikasi

Berkas `Dockerfile` digunakan untuk membangun image bagi aplikasi backend.

```bash
nano app/Dockerfile
```

Pembangunan image menggunakan `python:3.12-slim` sebagai base image agar lingkungan Python yang digunakan relatif ringan. Direktori kerja kontainer ditetapkan ke `/app`. Selanjutnya, `requirements.txt` disalin ke dalam image dan dependensi dipasang menggunakan `pip install --no-cache-dir`. Opsi tersebut mencegah penyimpanan cache instalasi pip yang tidak diperlukan sehingga membantu menjaga ukuran image.

Setelah dependensi terpasang, kode sumber `app.py` disalin ke dalam image. Untuk mengurangi hak akses yang tidak diperlukan, Dockerfile membuat pengguna non-root bernama `appuser` dengan UID `10001`, kemudian menetapkan pengguna tersebut sebagai pengguna yang menjalankan proses aplikasi.

Kontainer menyediakan port `5000` untuk layanan backend dan menjalankan aplikasi menggunakan Gunicorn dengan dua worker. Penggunaan Gunicorn ditujukan untuk menjalankan aplikasi WSGI pada lingkungan operasional kontainer.

![Dockerfile aplikasi backend](bab-3/assets/prak-4.png)

## 3.6 Konfigurasi Nginx sebagai Reverse Proxy

Nginx dikonfigurasi sebagai pintu masuk aplikasi sekaligus web server untuk berkas statis. Konfigurasi disimpan dalam berkas `nginx.conf`.

```bash
nano nginx.conf
```

Pada konfigurasi tersebut, blok `upstream` dengan nama `flask_backend` menentukan layanan backend yang dituju, yaitu kontainer `app` pada port `5000`. Blok `server` mengatur Nginx agar menerima permintaan HTTP pada port `80` di dalam kontainer.

Aturan `location /` meneruskan permintaan ke backend Flask melalui `proxy_pass`. Sejumlah header diteruskan agar backend dapat memperoleh informasi permintaan dan klien, yaitu `Host`, `X-Real-IP`, `X-Forwarded-For`, dan `X-Forwarded-Proto`. Konfigurasi juga menetapkan batas waktu koneksi selama 5 detik dan batas waktu pembacaan respons selama 30 detik.

Sementara itu, aturan `location = /static.html` menangani permintaan terhadap halaman statis secara langsung dari direktori `/usr/share/nginx/html`. Karena rute ini ditangani oleh Nginx, permintaan tersebut tidak perlu diteruskan ke backend Flask.

![Konfigurasi Nginx](bab-3/assets/prak-5.png)

## 3.7 Menyiapkan Halaman Web Statis

Halaman statis disimpan pada `html/index.html` di direktori kerja host.

```bash
nano html/index.html
```

Berkas HTML menggunakan struktur HTML5, atribut bahasa `id`, dan pengodean karakter UTF-8. Halaman memuat judul dokumen **Laboratorium Docker Compose** serta elemen utama berupa judul **Docker Compose Bab 3** dan paragraf **Bind mount Nginx berhasil digunakan.**

Berkas tersebut digunakan untuk menguji mekanisme bind mount, yaitu memasang berkas atau direktori dari host ke dalam kontainer sehingga Nginx dapat menyajikan konten lokal tersebut.

![Halaman HTML statis](bab-3/assets/prak-6.png)

Halaman dapat diuji melalui alamat berikut setelah layanan dijalankan:

```text
http://localhost:8080/static.html
```

## 3.8 Validasi Konfigurasi Docker Compose

Sebelum menjalankan layanan, konfigurasi YAML diperiksa menggunakan perintah:

```bash
docker compose config
```

Perintah tersebut memvalidasi dan menampilkan konfigurasi Docker Compose setelah pemrosesan. Konfigurasi dinyatakan lolos pemeriksaan apabila perintah berhasil menampilkan konfigurasi akhir tanpa pesan kesalahan. Jika terdapat kesalahan sintaks YAML, Docker Compose akan menampilkan pesan galat beserta informasi lokasi kesalahan, misalnya nomor baris.

Selanjutnya, daftar layanan diperiksa menggunakan:

```bash
docker compose config --services
```

Perintah ini menampilkan nama layanan yang dikenali oleh Docker Compose. Hasil pemeriksaan menunjukkan tiga layanan, yaitu `db`, `app`, dan `web`. Tidak munculnya pesan kesalahan serta tampilnya ketiga layanan tersebut menunjukkan bahwa Docker Compose dapat membaca struktur layanan yang didefinisikan.

![Validasi daftar layanan Docker Compose](bab-3/assets/prak-7.png)

## 3.9 Membangun dan Menjalankan Kontainer

Setelah konfigurasi dinyatakan valid, seluruh layanan dibangun dan dijalankan menggunakan perintah:

```bash
docker compose up -d --build
```

Opsi `--build` memerintahkan Docker Compose membangun ulang image yang diperlukan sebelum kontainer dijalankan. Sementara itu, opsi `-d` menjalankan kontainer dalam mode detached sehingga proses berjalan di latar belakang dan terminal dapat digunakan kembali.

Hasil eksekusi menunjukkan bahwa Docker Compose berhasil membuat dua jaringan virtual, yaitu `bab-3_frontend` dan `bab-3_backend`. Selanjutnya, layanan basis data dijalankan dan mencapai status `Healthy`. Setelah kondisi tersebut terpenuhi, layanan backend dan web server turut dijalankan.

![Proses membangun dan menjalankan layanan](bab-3/assets/prak-8.png)

## 3.10 Memeriksa Status Kontainer

Status layanan diperiksa menggunakan perintah:

```bash
docker compose ps
```

Perintah tersebut menampilkan daftar kontainer yang dikelola oleh Docker Compose beserta image, perintah, status, dan pemetaan port-nya. Hasil pemeriksaan memperlihatkan tiga kontainer:

- `bab-3-db-1` menjalankan PostgreSQL dari image `postgres:16-alpine` pada port internal `5432/tcp` dan berstatus `healthy`.
- `bab-3-app-1` menjalankan aplikasi backend menggunakan Gunicorn pada port internal `5000/tcp`.
- `bab-3-web-1` menjalankan Nginx dari image `nginx:alpine`. Port host `127.0.0.1:8080` dipetakan ke port `80` pada kontainer.

Hasil tersebut menunjukkan bahwa ketiga layanan telah berjalan dan pemetaan port Nginx tersedia untuk pengujian dari host.

![Status kontainer Docker Compose](bab-3/assets/prak-9.png)

## 3.11 Pengujian Endpoint Aplikasi

### 3.11.1 Pengujian Koneksi Nginx, Flask, dan PostgreSQL

Pengujian pertama dilakukan dengan mengirimkan permintaan HTTP ke endpoint akar melalui Nginx:

```bash
curl http://localhost:8080/
```

Permintaan diterima oleh Nginx pada port `8080`, kemudian diteruskan ke backend Flask. Backend menjalankan kueri untuk mengambil informasi versi PostgreSQL dan mengembalikan hasilnya dalam format JSON.

Respons yang diperoleh menunjukkan status `ok`, pesan bahwa Nginx, Flask, dan PostgreSQL berhasil terhubung, serta informasi versi PostgreSQL `16.15`. Hasil ini membuktikan bahwa permintaan dapat melewati reverse proxy, diproses oleh aplikasi backend, dan memperoleh respons dari basis data.

![Pengujian konektivitas layanan](bab-3/assets/prak-10.png)

### 3.11.2 Pengujian Endpoint Health Check

Pemeriksaan kesehatan aplikasi dilakukan dengan perintah:

```bash
curl -i http://localhost:8080/health
```

Opsi `-i` digunakan agar keluaran `curl` menampilkan header HTTP beserta isi respons. Hasil pengujian menunjukkan kode status `HTTP/1.1 200 OK`, tipe konten `application/json`, dan isi respons:

```json
{"status":"healthy"}
```

Respons tersebut menunjukkan bahwa endpoint `/health` berhasil dijalankan. Karena pemeriksaan pada endpoint ini juga melakukan kueri ke PostgreSQL, hasil `200 OK` menunjukkan bahwa backend dapat menyelesaikan pemeriksaan koneksi basis data pada saat pengujian.

![Pengujian endpoint health check](bab-3/assets/prak-11.png)

### 3.11.3 Pengujian Halaman Web Statis

Pengujian halaman statis dilakukan menggunakan perintah:

```bash
curl http://localhost:8080/static.html
```

Permintaan terhadap `/static.html` ditangani langsung oleh aturan khusus pada konfigurasi Nginx. Oleh sebab itu, permintaan ini tidak diteruskan ke backend Flask. Hasil keluaran menampilkan kode HTML halaman statis, termasuk judul **Docker Compose Bab 3** dan paragraf **Bind mount Nginx berhasil digunakan.**

Tampilnya isi HTML tersebut menunjukkan bahwa Nginx dapat membaca dan menyajikan berkas statis yang dipasang melalui mekanisme bind mount.

![Pengujian halaman statis](bab-3/assets/prak-12.png)

## 3.12 Pemeriksaan Log Layanan

Aktivitas ketiga layanan diperiksa menggunakan perintah:

```bash
docker compose logs --tail 5
```

Opsi `--tail 5` membatasi keluaran agar hanya menampilkan lima baris log terakhir dari setiap layanan. Log PostgreSQL menunjukkan bahwa basis data telah siap menerima koneksi. Log backend memperlihatkan bahwa Gunicorn versi `23.0.0` berjalan pada port `5000` dengan dua worker. Sementara itu, log Nginx mencatat permintaan HTTP yang diterima untuk endpoint `/static.html`, `/`, dan `/health`, dengan respons sukses berkode `200`.

Catatan log tersebut melengkapi hasil pengujian sebelumnya dengan memperlihatkan aktivitas yang tercatat pada masing-masing layanan.

![Log ketiga layanan](bab-3/assets/prak-13.png)

## 3.13 Menghentikan dan Membersihkan Layanan

Setelah seluruh pengujian selesai, layanan dihentikan menggunakan:

```bash
docker compose down
```

Perintah tersebut menghentikan dan menghapus kontainer serta jaringan yang dibuat oleh Docker Compose. Secara default, volume bernama yang digunakan untuk menyimpan data persisten tidak dihapus.

Apabila diperlukan penghapusan volume yang dikelola oleh konfigurasi Compose, perintah berikut dapat digunakan:

```bash
docker compose down -v
```

Opsi `-v` juga menghapus volume bernama yang didefinisikan pada konfigurasi Compose. Karena volume `pg-data` digunakan untuk menyimpan data PostgreSQL secara persisten, penggunaan perintah ini akan menghapus data basis data yang tersimpan di volume tersebut. Oleh karena itu, perintah `docker compose down -v` hanya dijalankan apabila data memang tidak lagi diperlukan atau telah dicadangkan.

## 3.14 Kesimpulan

Berdasarkan implementasi dan pengujian yang telah dilakukan, arsitektur aplikasi multi-kontainer menggunakan Docker Compose berhasil dijalankan dengan tiga layanan utama, yaitu Nginx sebagai reverse proxy dan web server statis, Flask sebagai backend aplikasi, serta PostgreSQL sebagai basis data. Ketiga layanan terhubung melalui jaringan Docker yang dipisahkan menjadi jaringan `frontend` dan `backend`.

Hasil pengujian endpoint akar menunjukkan bahwa Nginx dapat meneruskan permintaan ke Flask dan aplikasi dapat mengambil informasi dari PostgreSQL. Endpoint `/health` memberikan respons `200 OK` dengan status `healthy`, sedangkan endpoint `/static.html` berhasil menyajikan berkas HTML statis melalui Nginx. Pemeriksaan status kontainer dan log juga menunjukkan bahwa layanan berjalan sesuai konfigurasi. Dengan demikian, implementasi Docker Compose pada Bab 3 telah memenuhi pengujian dasar konektivitas antarlayanan, pemeriksaan kesehatan aplikasi, dan penyajian konten statis.
