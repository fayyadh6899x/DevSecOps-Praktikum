# BAB 2 — Instalasi Docker Engine, Manajemen Kontainer Dasar, dan Pembuatan Custom Image dengan Dockerfile

## 2.1 Inisialisasi Direktori dan Workspace Praktikum

Tahap awal praktikum dimulai dengan menyiapkan direktori kerja khusus untuk Bab 2 di dalam repositori `~/docker-lab-github`. Perintah `mkdir bab-2` digunakan untuk membuat folder proyek baru yang terisolasi dari bab praktikum lainnya, diikuti perintah `cd bab-2` untuk berpindah ke dalam direktori kerja tersebut. Pemeriksaan menggunakan `la -la` mengonfirmasi bahwa direktori `bab-2` telah berhasil dibuat dengan hak akses standar `drwxrwxr-x` milik pengguna `reusz` dan dalam keadaan kosong sebelum berkas konfigurasi ditambahkan.

```bash
mkdir bab-2
cd bab-2
la -la
```

![Inisialisasi direktori kerja bab-2](assets/bab-2/assets/prak-1.png)

## 2.2 Instalasi Docker Engine dan Konfigurasi Akses Non-Root

### 2.2.1 Instalasi Paket Dependensi dan Direktori Keyrings

Sebelum menambahkan repositori resmi Docker ke sistem operasi Ubuntu, indeks paket lokal diperbarui menggunakan `sudo apt update`. Selanjutnya, diinstal empat paket prasyarat utama:

* **`ca-certificates`**: memungkinkan sistem memverifikasi keaslian sertifikat SSL/TLS saat mengunduh paket melalui protokol HTTPS.
* **`curl`**: alat transfer data melalui baris perintah untuk mengambil kunci GPG publik dari server Docker.
* **`gnupg`**: perangkat lunak kriptografi untuk mengelola dan memverifikasi tanda tangan digital paket.
* **`lsb-release`**: utilitas untuk mendeteksi nama kode distribusi Ubuntu (seperti `jammy` atau `noble`) secara otomatis.

Setelah dependensi terpasang, dibuat direktori `/etc/apt/keyrings` dengan izin `0755` (`rwxr-xr-x`) sebagai lokasi penyimpanan kunci kriptografi repositori pihak ketiga sesuai standar keamanan modern APT.

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release
sudo install -m 0755 -d /etc/apt/keyrings
```

### 2.2.2 Konfigurasi GPG Keyring dan Official Repository Docker

Kunci GPG resmi Docker diunduh menggunakan `curl -fsSL` dan dikonversi ke format biner menggunakan `gpg --dearmor` ke `/etc/apt/keyrings/docker.gpg`, lalu diberikan izin baca global (`chmod a+r`) agar proses `apt` dapat memverifikasi tanda tangan paket. Setelah itu, alamat repositori stabil Docker ditambahkan ke `/etc/apt/sources.list.d/docker.list` dengan menyesuaikan arsitektur perangkat keras (`dpkg --print-architecture`) dan versi rilis OS (`lsb_release -cs`).

Pembaruan indeks paket kembali dijalankan agar `apt` mengenali paket dari repositori baru, diikuti instalasi paket inti Docker:

* **`docker-ce` & `docker-ce-cli`**: *daemon* Docker Engine (Server) dan antarmuka baris perintah (Client).
* **`containerd.io`**: *container runtime* standar industri yang mengelola siklus hidup kontainer.
* **`docker-buildx-plugin` & `docker-compose-plugin`**: pengaya resmi untuk membangun *image* modern (BuildKit) serta menjalankan orkestrasi multi-kontainer.

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 2.2.3 Pengaturan Hak Akses User Non-Root dan Verifikasi Versi

Secara bawaan, *daemon* Docker terikat pada Unix socket `/var/run/docker.sock` yang hanya dimiliki oleh pengguna `root` dan grup `docker`. Agar pengguna biasa dapat mengeksekusi perintah `docker` tanpa harus selalu mengetik `sudo`, akun pengguna saat ini (`$USER`) ditambahkan ke dalam grup `docker` menggunakan `sudo usermod -aG docker $USER`, lalu keanggotaan grup tersebut langsung diaktifkan pada sesi terminal berjalan menggunakan `newgrp docker`.

Verifikasi menggunakan `docker version` mengonfirmasi bahwa komponen **Client** (Docker Engine - Community versi `29.8.0`) dan **Server** (Docker Engine versi `29.8.0`, `containerd` `v2.3.4`, serta `runc` `1.5.1`) telah aktif dan berkomunikasi dengan lancar tanpa memerlukan hak akses `root`.

```bash
sudo usermod -aG docker $USER
newgrp docker
docker version
```

![Verifikasi instalasi Docker Engine Client dan Server sebagai user non-root](assets/bab-2/assets/prak-2.png)

## 2.3 Deployment dan Monitoring Kontainer Web Server (`nginx`)

Pada tahap ini dilakukan pengujian menjalankan layanan *web server* berbasis kontainer menggunakan *official image* `nginx:1.26`:

1. **`docker pull nginx:1.26`**: mengunduh *image* `nginx` versi `1.26` dari Docker Hub beserta verifikasi integritas *digest* SHA-256 (`sha256:41b19446...`).
2. **`docker run -d --name web-public-bab-2 -p 8080:80 nginx:1.26`**: membuat dan menjalankan kontainer baru di latar belakang (*detached mode* `-d`) dengan nama `web-public-bab-2`, sekaligus memetakan port `8080` pada mesin *host* ke port `80` di dalam kontainer (`-p 8080:80`).
3. **`docker ps`**: menampilkan daftar kontainer yang sedang aktif berjalan, mengonfirmasi bahwa kontainer `web-public-bab-2` memiliki status `Up` dengan pemetaan jaringan `0.0.0.0:8080->80/tcp`.
4. **`docker logs --tail 20 web-public-bab-2`**: memeriksa 20 baris terakhir catatan keluaran standar (`stdout`/`stderr`) dari proses utama Nginx di dalam kontainer untuk memastikan tidak terdapat galat konfigurasi saat inisialisasi *worker process*.

```bash
docker pull nginx:1.26
docker run -d --name web-public-bab-2 -p 8080:80 nginx:1.26
docker ps
docker logs --tail 20 web-public-bab-2
```

![Deployment dan monitoring log kontainer web-public-bab-2](assets/bab-2/assets/prak-3.png)

## 2.4 Validasi Pengujian Web Server via CLI dan Browser

Untuk memastikan layanan *web server* di dalam kontainer dapat menerima koneksi dari jaringan *host* melalui port `8080`, dilakukan pengujian dari dua sisi:

* **Pengujian melalui CLI (`curl http://localhost:8080`)**: perintah `curl` mengirimkan permintaan HTTP GET ke alamat lokal port `8080` dan menerima respons berupa dokumen HTML lengkap bertajuk `"Welcome to nginx!"`, yang membuktikan bahwa *port forwarding* berjalan dengan benar.

```bash
curl http://localhost:8080
```

![Validasi respons HTML Nginx melalui CLI menggunakan curl](assets/bab-2/assets/prak-4.png)

* **Pengujian melalui Web Browser (`http://localhost:8080`)**: peramban menampilkan halaman sambutan baku Nginx secara visual, mengonfirmasi bahwa layanan dapat diakses oleh klien eksternal melalui antarmuka HTTP.

![Validasi tampilan halaman Nginx melalui browser](assets/bab-2/assets/prak-5.png)

## 2.5 Eksplorasi Kontainer Interaktif (`ubuntu:22.04`)

Selain menjalankan layanan latar belakang (*daemon*), Docker juga mendukung eksekusi kontainer secara interaktif untuk keperluan pengujian lingkungan sistem operasi maupun *debugging*. Perintah `docker run -it --name ubuntu-test-bab-2 ubuntu:22.04 /bin/bash` menggabungkan flag `-i` (*interactive*, menjaga `STDIN` tetap terbuka) dan `-t` (*pseudo-TTY*, mengalokasikan terminal virtual) untuk masuk langsung ke shell `/bin/bash` milik *image* `ubuntu:22.04`.

Di dalam lingkungan terisolasi tersebut (`root@f401060c0509:/#`), perintah `cat /etc/os-release` dijalankan dan menampilkan identitas sistem operasi tamu yaitu **Ubuntu 22.04.5 LTS (Jammy Jellyfish)**, meskipun kernel yang digunakan tetap berbagi dengan sistem operasi *host*. Setelah pemeriksaan selesai, perintah `exit` digunakan untuk keluar dari sesi shell sekaligus menghentikan proses utama kontainer.

```bash
docker run -it --name ubuntu-test-bab-2 ubuntu:22.04 /bin/bash
cat /etc/os-release
exit
```

![Eksplorasi terminal interaktif di dalam kontainer Ubuntu 22.04](assets/bab-2/assets/prak-6.png)

## 2.6 Pembuatan Custom Image Menggunakan `Dockerfile`

Untuk mengemas aplikasi web kustom ke dalam *image* mandiri yang portabel, dibuat subdirektori `custom-web` yang berisi dua berkas utama:

1. **`index.html`**: halaman web statis sederhana berisi judul `Docker Lab PENS` dan paragraf konfirmasi keberhasilan kontainer.
2. **`Dockerfile`**: resep deklaratif untuk membangun *image* baru dengan instruksi berikut:
   * `FROM nginx:1.26-alpine`: menggunakan *base image* Nginx 1.26 berbasis Alpine Linux yang sangat ringan dan memiliki permukaan serangan minimal.
   * `LABEL maintainer="admin@pens.ac.id"`: menambahkan metadata pengelola *image*.
   * `COPY index.html /usr/share/nginx/html/index.html`: menyalin berkas `index.html` dari direktori *build context* *host* ke direktori *root* dokumen Nginx di dalam *image*, menggantikan halaman bawaan.
   * `EXPOSE 80`: mendokumentasikan bahwa proses di dalam kontainer mendengarkan koneksi jaringan pada port `80` (bersifat metadata/dokumentasi dan tidak otomatis membuka port ke *host*).
   * `CMD ["nginx", "-g", "daemon off;"]`: menjalankan proses Nginx di latar depan (*foreground*) sebagai PID 1 agar kontainer tetap hidup selama layanan berjalan.

```bash
mkdir -p custom-web && cd custom-web

cat > index.html << 'EOF'
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan.</p>
EOF

cat > Dockerfile << 'EOF'
FROM nginx:1.26-alpine
LABEL maintainer="admin@pens.ac.id"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF
```

![Pembuatan berkas index.html dan Dockerfile di dalam direktori custom-web](assets/bab-2/assets/prak-7.png)

Selanjutnya, *image* dibangun menggunakan `docker build -t pens-web:1.0 .` (tanda titik `.` merujuk pada direktori saat ini sebagai *build context*), dijalankan sebagai kontainer bernama `pens-app` dengan pemetaan port host `9090` ke port kontainer `80` (`-p 9090:80`), dan diuji langsung menggunakan `curl http://localhost:9090`.

```bash
docker build -t pens-web:1.0 .
docker run -d --name pens-app -p 9090:80 pens-web:1.0
curl http://localhost:9090
```

![Proses build image pens-web:1.0 dan pengujian respons melalui curl](assets/bab-2/assets/prak-8.png)

## 2.7 Pengujian Custom Web Server via Browser dan Analisis Perbedaan `EXPOSE` vs `-p`

Pengujian akhir dilakukan dengan mengakses alamat `http://localhost:9090` melalui peramban, yang berhasil menampilkan konten kustom **"Docker Lab PENS — Container berhasil berjalan."** dari *image* `pens-web:1.0`.

![Tampilan halaman kustom pens-web:1.0 melalui browser pada port 9090](assets/bab-2/assets/prak-9.png)

### Perbedaan Teknis Instruksi `EXPOSE` dan Flag `-p` (`--publish`)

| Aspek Perbandingan | Instruksi `EXPOSE 80` (di dalam `Dockerfile`) | Flag `-p 9090:80` (pada `docker run`) |
| :--- | :--- | :--- |
| **Sifat & Fungsi** | Bersifat **dokumentasi / metadata** bagi pengembang maupun administrator mengenai port internal yang digunakan aplikasi di dalam kontainer. | Bersifat **operasional / aturan jaringan** (*port forwarding* NAT) yang benar-benar membuka dan meneruskan trafik dari port *host* (`9090`) ke port kontainer (`80`). |
| **Aksesibilitas Jaringan** | Tidak mengekspos port ke jaringan *host* atau jaringan luar; kontainer hanya dapat diakses oleh kontainer lain di jaringan Docker internal yang sama. | Membuka akses layanan ke jaringan *host* (`localhost:9090`) maupun jaringan eksternal sesuai antarmuka IP yang diikat. |
| **Waktu Penetapan** | Ditetapkan pada saat tahap pembangunan *image* (*build-time*). | Ditetapkan pada saat kontainer dijalankan (*runtime*). |

## 2.8 Ringkasan Hasil Validasi Praktikum Bab 2

Seluruh kriteria kelulusan praktikum Bab 2 telah terpenuhi dengan status validasi sebagai berikut:

* `[PASS]` Docker Engine aktif dan `docker version` menampilkan komponen Client serta Server versi `29.8.0`.
* `[PASS]` User non-root dapat menjalankan `docker ps` dan perintah manajemen kontainer lainnya tanpa `sudo`.
* `[PASS]` Kontainer Nginx (`web-public-bab-2`) dapat diakses dari CLI dan browser melalui port host `8080`.
* `[PASS]` Custom image `pens-web:1.0` berhasil dibangun dari `Dockerfile` dan dijalankan pada port host `9090`.
* `[PASS]` Perbedaan fungsional antara instruksi dokumentasi `EXPOSE` dan pemetaan jaringan runtime `-p` telah dipahami dan diuji.