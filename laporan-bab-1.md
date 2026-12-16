# BAB I — Fondasi Teoretis dan Kerangka Kerja DevSecOps

## 1.1 Penetapan Baseline Direktori Laboratorium

Tahap awal praktikum dimulai dengan membangun struktur direktori *baseline* yang terorganisasi di dalam `~/docker-lab-github/bab-1` menggunakan ekspansi kurung kurawal (*brace expansion*) pada perintah `mkdir -p`. Pemisahan direktori ini mencerminkan prinsip *separation of concerns* dalam arsitektur DevSecOps:

* **`app`**: menyimpan kode sumber atau aset aplikasi yang diperbolehkan untuk diakses oleh publik.
* **`keys`**: menyimpan kunci kriptografi, kredensial, atau berkas rahasia (*secrets*) yang wajib diisolasi dari jaringan publik.
* **`policy`**: menyimpan aturan kebijakan keamanan (*Policy-as-Code*).
* **`reports`**: menyimpan hasil pemindaian kerentanan (*vulnerability scan*) dan audit keamanan.
* **`sbom`**: menyimpan *Software Bill of Materials* untuk transparansi rantai pasok perangkat lunak (*software supply chain*).

Perintah `cd bab-1`, `pwd`, dan `ls -la` dijalankan untuk memverifikasi lokasi jalur kerja aktif (`/home/reusz/docker-lab-github/bab-1`) serta memastikan kelima subdirektori telah terbentuk dengan izin akses baku `drwxrwxr-x`.

```bash
mkdir -p bab-1/{app,policy,reports,sbom,keys}
cd bab-1
pwd
ls -la
```

![Penetapan baseline direktori kerja laboratorium Bab 1](assets/bab-1/assets/prak-1.png)

## 1.2 Pemeriksaan Baseline Environment dan Perkakas Pendukung

Sebelum menerapkan kontrol keamanan pada kontainer, dilakukan inventarisasi dan verifikasi kesiapan seluruh komponen perangkat lunak dasar (*toolchain*) pada lingkungan *host* agar versi dan konfigurasi keamanan bawaan terdokumentasi secara akurat:

1. **Docker Engine (`docker version`)**: memverifikasi bahwa komponen **Client** dan **Server** (Docker Engine - Community versi `29.8.0`, API versi `1.56`, `containerd` `v2.3.4`, serta `runc` `1.5.1`) aktif dan dapat berkomunikasi tanpa kendala.

```bash
docker version
```

![Pemeriksaan versi Docker Engine Client dan Server](assets/bab-1/assets/prak-2.png)

2. **Docker Compose (`docker compose version`)**: memastikan pengaya orkestrasi multi-kontainer Docker Compose (`v5.5.1`) telah terpasang.

```bash
docker compose version
```

![Pemeriksaan versi Docker Compose](assets/bab-1/assets/prak-3.png)

3. **Git (`git --version`)**: memverifikasi ketersediaan sistem kontrol versi Git (`2.43.0`) sebagai fondasi pelacakan perubahan kode dan konfigurasi (*auditable history*).

```bash
git --version
```

![Pemeriksaan versi Git](assets/bab-1/assets/prak-4.png)

4. **OpenSSL (`openssl version`)**: memastikan perangkat kriptografi OpenSSL (`3.0.13`) tersedia untuk kebutuhan pembuatan kunci dan sertifikat digital.

```bash
openssl version
```

![Pemeriksaan versi OpenSSL](assets/bab-1/assets/prak-5.png)

5. **cURL (`curl --version`)**: memverifikasi alat pengujian komunikasi HTTP/HTTPS melalui baris perintah (`curl 8.5.0`) beserta dukungan protokol keamanan TLS.

```bash
curl --version
```

![Pemeriksaan versi cURL dan dukungan protokol](assets/bab-1/assets/prak-6.png)

6. **Konfigurasi Keamanan Runtime Docker (`docker info --format '{{json .SecurityOptions}}'`)**: memeriksa modul isolasi kernel Linux yang aktif pada *daemon* Docker, yang mengonfirmasi berjalannya **AppArmor** (`profile=default`), **Seccomp** (`profile=builtin`), serta isolasi **Cgroup Namespace** (`cgroupns`).

```bash
docker info --format '{{json .SecurityOptions}}'
```

![Pemeriksaan modul keamanan bawaan pada Docker Daemon](assets/bab-1/assets/prak-7.png)

7. **Verifikasi Kontainer Aktif (`docker ps`)**: memastikan pengguna non-root memiliki hak akses komunikasi terhadap *Docker Daemon* serta memeriksa status kontainer yang sedang berjalan di lingkungan *host*.

```bash
docker ps
```

![Verifikasi akses Docker Daemon dan daftar kontainer aktif](assets/bab-1/assets/prak-8.png)

## 1.3 Pengujian Skenario Isolasi Web Root

Skenario ini bertujuan membuktikan prinsip *least privilege* dan pembatasan permukaan serangan (*attack surface reduction*) dengan memisahkan direktori publik (`app/`) dari direktori sensitif (`keys/`), lalu memastikan berkas rahasia di luar *web root* tidak dapat diakses melalui layanan *web server*.

### 1.3.1 Pembuatan Aset Publik dan Berkas Rahasia

Struktur pemisahan aset pada direktori `bab-1/` dirancang sebagai berikut:

```text
bab-1/
├── app/
│   └── index.html
├── keys/
│   └── secret.txt
├── policy/
├── reports/
└── sbom/
```

Pertama, dibuat berkas halaman web publik `index.html` di dalam direktori `app/` yang memang diperuntukkan bagi pengunjung *web server*.

```bash
echo "Ini halaman publik" > ~/docker-lab-github/bab-1/app/index.html
```

![Pembuatan berkas halaman publik index.html pada direktori app](assets/bab-1/assets/prak-9.png)

Kedua, dibuat berkas simulasi data sensitif `secret.txt` di dalam direktori terpisah `keys/` untuk menguji apakah mekanisme isolasi *bind mount* mampu mencegah kebocoran berkas di luar direktori publik.

```bash
echo "Ini kunci rahasia, tidak boleh bocor" > ~/docker-lab-github/bab-1/keys/secret.txt
```

![Pembuatan berkas rahasia secret.txt pada direktori keys](assets/bab-1/assets/prak-10.png)

### 1.3.2 Deployment Kontainer Nginx dengan Read-Only Bind Mount

Kontainer *web server* dijalankan menggunakan *image* ringan `nginx:alpine` dengan hanya memetakan direktori `bab-1/app` ke direktori *web root* Nginx (`/usr/share/nginx/html`) dalam mode hanya-baca (`:ro`):

```bash
docker run -d --name test-web-root -p 8081:80 -v ~/docker-lab-github/bab-1/app:/usr/share/nginx/html:ro nginx:alpine
```

| Parameter / Flag | Fungsi Teknis |
| :--- | :--- |
| **`-d`** | Menjalankan kontainer di latar belakang (*detached mode*). |
| **`--name test-web-root`** | Memberikan identitas nama unik pada kontainer pengujian. |
| **`-p 8081:80`** | Meneruskan koneksi dari port `8081` mesin *host* ke port `80` kontainer. |
| **`-v ...:/usr/share/nginx/html:ro`** | Memetakan hanya direktori `app/` sebagai *web root* Nginx dengan izin *read-only* (`:ro`) sehingga proses di dalam kontainer tidak dapat memodifikasi berkas di *host*. |
| **`nginx:alpine`** | Menggunakan distribusi *image* Nginx berbasis Alpine Linux yang minimal. |

![Menjalankan kontainer Nginx dengan pemetaan volume read-only](assets/bab-1/assets/prak-11.png)

Pemeriksaan menggunakan `docker ps --filter "name=test-web-root"` mengonfirmasi kontainer telah berstatus `Up` dan mendengarkan trafik pada port `8081`.

```bash
docker ps --filter "name=test-web-root"
```

![Verifikasi status berjalan kontainer test-web-root](assets/bab-1/assets/prak-12.png)

### 1.3.3 Pengujian Akses Endpoint Publik dan Perlindungan Berkas Rahasia

Pengujian pertama dilakukan terhadap sumber daya publik `/index.html` menggunakan `curl`, yang berhasil mengembalikan isi konten `"Ini halaman publik"`.

```bash
curl http://localhost:8081/index.html
```

![Pengujian akses berkas publik index.html melalui HTTP](assets/bab-1/assets/prak-13.png)

Pengujian kedua dilakukan dengan mencoba mengakses berkas sensitif `/secret.txt` menggunakan opsi `-i` pada `curl` untuk menampilkan *HTTP response headers* secara lengkap. Server merespons dengan kode status **`HTTP/1.1 404 Not Found`**.

```bash
curl -i http://localhost:8081/secret.txt
```

![Pengujian perlindungan berkas rahasia secret.txt menghasilkan HTTP 404](assets/bab-1/assets/prak-14.png)

### 1.3.4 Analisis Hasil Pengujian Isolasi

| Skenario Pengujian | Hasil Respons | Kesimpulan Teknis |
| :--- | :--- | :--- |
| **`GET /index.html`** | `HTTP 200 OK` (konten tampil) | Berkas di dalam direktori `app/` tersedia dan dilayani dengan normal oleh Nginx. |
| **`GET /secret.txt`** | `HTTP 404 Not Found` | Berkas rahasia di dalam `keys/` tidak terekspos melalui antarmuka *web server*. |

**Mengapa `secret.txt` menghasilkan `HTTP 404`?** Hal ini terjadi karena mekanisme *bind mount* hanya memetakan subdirektori `bab-1/app/` ke dalam *filesystem* kontainer (`/usr/share/nginx/html`). Direktori `bab-1/keys/` berada di luar cakupan *mount namespace* kontainer tersebut sehingga proses Nginx tidak memiliki visibilitas maupun jalur akses ke berkas `secret.txt`.

> **Catatan Batasan Kontrol (*Scope Limitation*):** Pengujian ini membuktikan bahwa `secret.txt` tidak dapat diakses melalui layanan HTTP pada *endpoint* web `test-web-root`. Namun, hal ini bukan merupakan bukti mutlak bahwa berkas tersebut terlindungi dari seluruh vektor ancaman lainnya di tingkat sistem operasi *host* (seperti akses lokal oleh pengguna lain jika izin berkas *host* tidak diperketat).

### 1.3.5 Pembersihan Kontainer Pengujian

Setelah seluruh bukti pengujian (*evidence*) dikumpulkan, kontainer `test-web-root` dihapus menggunakan `docker rm -f` dan diverifikasi ketiadaannya dengan `docker ps -a`.

```bash
docker rm -f test-web-root
docker ps -a --filter "name=test-web-root"
```

![Penghapusan dan verifikasi kebersihan kontainer pengujian](assets/bab-1/assets/prak-15.png)

## 1.4 Evaluasi dan Latihan Mandiri

### 1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan *scanner* pada *pipeline*?

DevSecOps merupakan pendekatan holistik yang mengintegrasikan praktik keamanan ke dalam seluruh siklus hidup pengembangan perangkat lunak (*Software Development Life Cycle* / SDLC) melalui sinergi tiga pilar utama: **manusia (*people*)**, **proses (*process*)**, dan **teknologi (*technology*)**. Oleh karena itu, implementasi DevSecOps tidak cukup hanya dengan menyisipkan perkakas pemindai otomatis seperti SAST (*Static Application Security Testing*), DAST (*Dynamic Application Security Testing*), maupun SCA (*Software Composition Analysis*) ke dalam *pipeline* CI/CD:

* **Deteksi bukanlah remediasi**: *Scanner* hanya berfungsi mengidentifikasi potensi kerentanan atau miskonfigurasi. Tanpa proses triase, penentuan prioritas berbasis risiko, serta tindakan perbaikan (*remediation*) oleh tim terkait, laporan hasil pemindaian hanya akan menumpuk tanpa menurunkan risiko aktual.
* **Prinsip *Shift-Left Security* dan *Policy-as-Code***: DevSecOps menuntut pergeseran budaya keamanan sejak tahap desain arsitektur (*threat modeling*) dan penulisan kode, serta penegakan kebijakan otomatis (*Policy-as-Code*) yang mencegah artefak tidak aman melaju ke lingkungan produksi.

Dengan demikian, keberhasilan DevSecOps diukur dari kemampuan organisasi mengelola risiko secara berkelanjutan, mempercepat perbaikan kerentanan, serta mencegah berulangnya celah keamanan yang sama.

### 2. *Evidence* apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?

**Klaim kontrol** hanyalah pernyataan administratif bahwa suatu mekanisme pengamanan telah dikonfigurasi tanpa disertai bukti empiris. Sebaliknya, **kontrol yang terverifikasi (*verified controls*)** harus didukung oleh *evidence* yang objektif, relevan terhadap ancaman yang dimitigasi, serta dapat diuji ulang (*reproducible*).

Pada praktikum Bab I, perbedaan antara klaim dan bukti terverifikasi ditunjukkan melalui artefak pengujian berikut:

| Jenis *Evidence* | Hasil Observasi | Makna Verifikasi Teknis |
| :--- | :--- | :--- |
| **`docker info --format ...`** | Aktifnya `apparmor`, `seccomp`, dan `cgroupns` | Membuktikan bahwa lapisan isolasi kernel dan pembatasan *syscall* pada *runtime* Docker benar-benar aktif, bukan sekadar asumsi. |
| **`docker ps`** | Kontainer `test-web-root` berstatus `Up` | Membuktikan bahwa layanan yang diuji aktif berjalan sesuai konfigurasi. |
| **`curl http://localhost:8081/index.html`** | `HTTP 200` ("Ini halaman publik") | Memvalidasi fungsionalitas layanan publik berjalan semestinya (*positive test*). |
| **`curl -i http://localhost:8081/secret.txt`** | `HTTP 404 Not Found` | Memberikan bukti empiris bahwa isolasi *bind mount* berhasil mencegah akses HTTP ke direktori sensitif (*negative test*). |

### 3. Bagaimana *shared responsibility* memengaruhi *ownership* risiko dan tindak lanjut temuan?

Model ***Shared Responsibility*** mendistribusikan tanggung jawab keamanan secara proporsional sesuai lapisan arsitektur dan wewenang teknis masing-masing peran dalam organisasi. Pendekatan ini menghilangkan anggapan bahwa keamanan semata-mata merupakan tugas terpisah milik tim *Security*:

| Tim / Peran | *Ownership* Lapisan Risiko | Tanggung Jawab Teknis dan Tindak Lanjut |
| :--- | :--- | :--- |
| **Developer** | *Application & Dependency Layer* | Menulis kode yang aman (*secure coding*), memperbaiki *bug* keamanan aplikasi, dan memperbarui pustaka pihak ketiga yang rentan. |
| **Operations** | *Infrastructure & Runtime Layer* | Mengamankan sistem operasi *host*, jaringan, orkestrasi kontainer, pemetaan volume, dan konfigurasi *runtime* layanan. |
| **Security** | *Governance & Risk Verification* | Merumuskan standar kebijakan keamanan, memfasilitasi *threat modeling*, mengevaluasi tingkat keparahan risiko, dan memverifikasi efektivitas kontrol. |

Dalam tata kelola tindak lanjut temuan, setiap kerentanan yang ditemukan wajib memiliki pemilik tanggung jawab (*risk owner*), tingkat prioritas risiko, serta batas waktu penyelesaian (*Remediation SLA*). Sebagai contoh, apabila terjadi kesalahan konfigurasi *volume mount* Docker yang menyebabkan direktori `keys/` terekspos ke publik, tim **Operations** memegang tanggung jawab utama untuk memperbaiki konfigurasi kontainer, tim **Developer** menyesuaikan struktur konfigurasi penyebaran bila dikelola dalam repositori aplikasi, dan tim **Security** melakukan pengujian ulang untuk memverifikasi bahwa celah telah tertutup sepenuhnya.