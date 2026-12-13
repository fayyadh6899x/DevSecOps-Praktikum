# BAB 5 — Manajemen Basis Data Persisten, Pencadangan, dan Pemulihan pada Docker Compose

## 5.1 Persiapan Struktur Direktori

Tahap awal dilakukan dengan menyiapkan struktur direktori kerja untuk menyimpan skrip inisialisasi skema basis data, hasil pencadangan (*backup*), konfigurasi koneksi pgAdmin, serta skrip otomatisasi pencadangan dan pemulihan. Seluruh berkas proyek ditempatkan di dalam direktori `~/docker-lab-github/bab-5`.

Perintah `mkdir` dengan ekspansi kurung kurawal (*brace expansion*) digunakan untuk membuat empat subdirektori utama secara bersamaan, yaitu `init`, `backup`, `pgadmin`, dan `scripts`. Selanjutnya, perintah `cd` digunakan untuk berpindah ke direktori kerja `bab-5`.

```bash
mkdir bab-5/{init,backup,pgadmin,scripts}
cd bab-5
```

Untuk memastikan seluruh direktori kerja telah terbentuk sesuai rancangan, dilakukan pemeriksaan struktur direktori menggunakan perintah `ls -a`.

![Persiapan struktur direktori proyek](bab-5/assets/prak-1.png)

## 5.2 Konfigurasi Variabel Lingkungan dan Perlindungan Berkas Sensitif

Parameter kredensial untuk layanan PostgreSQL dan pgAdmin dipisahkan dari berkas konfigurasi utama menggunakan variabel lingkungan. Langkah pertama adalah menyiapkan templat konfigurasi pada berkas `.env.example`.

```bash
nano .env.example
```

Berkas templat tersebut menetapkan parameter awal untuk layanan basis data—meliputi nama basis data (`labdb`), nama pengguna (`labuser`), dan kata sandi (`labpass123`)—serta kredensial akses antarmuka pgAdmin berupa alamat surel (`admin@example.com`) dan kata sandi (`admin123`).

![Konfigurasi templat variabel lingkungan](bab-5/assets/prak-2.png)

Selanjutnya, berkas konfigurasi aktif `.env` dibuat dengan menyalin templat `.env.example`, diikuti pengaturan hak akses berkas menggunakan `chmod 600` agar kredensial sensitif hanya dapat dibaca dan diubah oleh pemilik berkas:

```bash
cp .env.example .env
chmod 600 .env
```

Untuk mencegah kredensial aktif dan berkas cadangan basis data ikut terunggah ke repositori Git, aturan pengecualian ditambahkan ke dalam berkas `.gitignore`.

```bash
nano .gitignore
```

Konfigurasi `.gitignore` mengecualikan berkas `.env` serta seluruh artifak pencadangan di dalam direktori `backup/` yang berekstensi `.dump`, `.sha256`, dan `.log`.

![Konfigurasi pengecualian berkas pada .gitignore](bab-5/assets/prak-3.png)

## 5.3 Konfigurasi Arsitektur Layanan Docker Compose

Arsitektur pengelolaan basis data disusun di dalam berkas `compose.yaml` menggunakan jaringan internal berjenis *bridge* bernama `data-net` serta dua volume persisten, yaitu `pg-data` dan `pgadmin-data`.

```bash
nano compose.yaml
```

Konfigurasi tersebut mengatur dua layanan utama dengan pembagian fungsi sebagai berikut:

- **postgres-db**: menggunakan image `postgres:16-alpine` dan terikat pada antarmuka lokal `127.0.0.1:5432`. Layanan ini memuat skrip inisialisasi SQL dari direktori `./init` secara *read-only*, menyimpan data secara persisten ke dalam volume `pg-data`, serta dilengkapi *healthcheck* menggunakan utilitas `pg_isready`.
- **pgadmin**: menggunakan image `dpage/pgadmin4` yang beroperasi pada port lokal `127.0.0.1:5050`. Layanan ini memuat konfigurasi daftar server otomatis dari berkas `pgadmin/servers.json`, menyimpan data sesi pada volume `pgadmin-data`, serta diatur agar baru dijalankan setelah layanan `postgres-db` mencapai status sehat (`healthy`).

![Konfigurasi Docker Compose layanan basis data dan pgAdmin](bab-5/assets/prak-4.png)

## 5.4 Menyiapkan Skrip Inisialisasi Skema dan Data Awal

Skrip SQL untuk menyiapkan struktur tabel beserta data awal basis data secara otomatis saat kontainer pertama kali dijalankan disimpan pada berkas `init/01-schema.sql`.

```bash
nano init/01-schema.sql
```

Skrip inisialisasi tersebut menjalankan tiga operasi utama:

1. Membuat tabel `students` dengan kolom `id`, `nrp`, `name`, dan `created_at`.
2. Menyisipkan dua baris data awal mahasiswa dengan klausul penanganan duplikasi `ON CONFLICT DO NOTHING`.
3. Membuat indeks `idx_students_name` pada kolom `name` untuk mempercepat proses pencarian data.

![Skrip inisialisasi skema dan data awal PostgreSQL](bab-5/assets/prak-5.png)

## 5.5 Konfigurasi Server Otomatis pada pgAdmin

Agar koneksi menuju server PostgreSQL langsung tersedia tanpa perlu pendaftaran manual melalui antarmuka web, profil koneksi server didefinisikan di dalam berkas `pgadmin/servers.json`.

```bash
nano pgadmin/servers.json
```

Konfigurasi JSON tersebut mendaftarkan profil server bernama **PostgreSQL Bab 5** di dalam grup **Laboratorium DevSecOps**. Koneksi diarahkan langsung ke kontainer host internal `postgres-db` pada port `5432` menggunakan basis data `labdb`, pengguna `labuser`, serta mode enkripsi koneksi `prefer`.

![Konfigurasi profil server otomatis pada pgAdmin](bab-5/assets/prak-6.png)

## 5.6 Pembuatan Skrip Otomatisasi Pencadangan dan Pemulihan

### 5.6.1 Skrip Pencadangan Basis Data (`backup.sh`)

Otomatisasi proses pencadangan (*backup*) basis data PostgreSQL ditulis menggunakan skrip Bash pada berkas `scripts/backup.sh`.

```bash
nano scripts/backup.sh
```

Skrip ini memuat parameter kredensial dari berkas `.env`, mengekspor isi basis data `labdb` dari kontainer `postgres-db` menggunakan utilitas `pg_dump` ke dalam format kustom (`.dump`) dengan penamaan berbasis stempel waktu UTC di direktori `backup/`, serta menghasilkan berkas *checksum* SHA-256 (`.sha256`) menggunakan `sha256sum` untuk keperluan verifikasi integritas berkas cadangan.

![Skrip otomatisasi pencadangan basis data](bab-5/assets/prak-7.png)

### 5.6.2 Skrip Uji Pemulihan Basis Data (`restore-test.sh`)

Untuk menguji keandalan berkas cadangan secara terisolasi tanpa mengganggu basis data utama, dibuat skrip pengujian pemulihan pada berkas `scripts/restore-test.sh`.

```bash
nano scripts/restore-test.sh
```

Alur kerja skrip pengujian pemulihan meliputi:

1. Memeriksa keutuhan berkas cadangan `.dump` menggunakan `sha256sum --check`.
2. Membuat ulang basis data uji sementara (`${POSTGRES_DB}_restore_test`) di dalam kontainer `postgres-db`.
3. Memulihkan seluruh skema dan data dari berkas cadangan ke basis data uji menggunakan utilitas `pg_restore`.
4. Menjalankan kueri `SELECT COUNT(*)` pada tabel `students` untuk memastikan seluruh data berhasil dipulihkan.

![Skrip otomatisasi uji pemulihan basis data](bab-5/assets/prak-8.png)

### 5.6.3 Pengaturan Izin Eksekusi dan Verifikasi Struktur Berkas

Kedua skrip Bash diberikan izin eksekusi menggunakan perintah `chmod +x`, kemudian kelengkapan seluruh berkas proyek diverifikasi menggunakan perintah `find`:

```bash
chmod +x scripts/backup.sh scripts/restore-test.sh
find . -maxdepth 3 -type f | sort
```

Keluaran perintah menampilkan delapan berkas utama yang telah tersusun rapi sesuai struktur proyek, meliputi `compose.yaml`, `.env`, `.env.example`, `.gitignore`, `init/01-schema.sql`, `pgadmin/servers.json`, `scripts/backup.sh`, dan `scripts/restore-test.sh`.

![Verifikasi kelengkapan struktur berkas proyek](bab-5/assets/prak-9.png)

## 5.7 Validasi Konfigurasi dan Menjalankan Layanan

Sebelum menjalankan layanan, validasi sintaksis berkas `compose.yaml` dan pemeriksaan daftar layanan dilakukan menggunakan perintah:

```bash
docker compose config --services
```

Keluaran terminal mengonfirmasi dua layanan aktif tanpa pesan kesalahan, yaitu `postgres-db` dan `pgadmin`.

![Validasi daftar layanan Docker Compose](bab-5/assets/prak-10.png)

Selanjutnya, seluruh layanan dijalankan di latar belakang (*detached mode*) dan diperiksa status operasionalnya menggunakan perintah:

```bash
docker compose up -d
docker compose ps
```

Hasil eksekusi menunjukkan kedua kontainer aktif beroperasi: `bab-5-postgres-db-1` berjalan pada `127.0.0.1:5432` dengan status sehat (`healthy`), sedangkan `bab-5-pgadmin-1` berjalan pada `127.0.0.1:5050`.

![Status operasional kontainer PostgreSQL dan pgAdmin](bab-5/assets/prak-11.png)

## 5.8 Pengujian Antarmuka Web pgAdmin dan Inisialisasi Skema

### 5.8.1 Pengujian Akses Antarmuka Web pgAdmin

Kesiapan layanan pgAdmin diuji dengan mengakses alamat berikut melalui peramban web:

```text
http://localhost:5050
```

Peramban menampilkan halaman masuk (*login*) pgAdmin yang memuat formulir autentikasi pengguna (*Email Address / Username* dan *Password*), menandakan layanan web antarmuka pengelolaan basis data telah siap digunakan.

![Halaman masuk antarmuka web pgAdmin](bab-5/assets/prak-12.png)

Setelah masuk menggunakan kredensial `admin@example.com` yang telah dikonfigurasi pada `.env`, panel *Object Explorer* di sisi kiri dasbor menampilkan grup server **Laboratorium DevSecOps** beserta profil **PostgreSQL Bab 5** yang termuat secara otomatis dari `servers.json`.

![Dasbor utama pgAdmin dengan profil server otomatis](bab-5/assets/prak-13.png)

### 5.8.2 Verifikasi Tabel dan Data Awal PostgreSQL

Untuk memastikan skrip `init/01-schema.sql` telah dieksekusi secara otomatis saat inisialisasi kontainer, dilakukan pemeriksaan daftar tabel di dalam basis data `labdb` menggunakan utilitas `psql`:

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "\dt"
```

Keluaran terminal mengonfirmasi keberadaan tabel `students` pada skema `public` dengan pemilik `labuser`.

![Verifikasi tabel hasil inisialisasi otomatis](bab-5/assets/prak-14.png)

Selanjutnya, isi data awal pada tabel `students` diperiksa dengan menjalankan kueri `SELECT`:

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT id, nrp, name, created_at FROM students ORDER BY id;"
```

Hasil kueri menampilkan dua baris data awal mahasiswa (`31230001` - `Mahasiswa Satu` dan `31230002` - `Mahasiswa Dua`) lengkap dengan stempel waktu pembuatannya.

![Verifikasi isi data awal pada tabel students](bab-5/assets/prak-15.png)

## 5.9 Pengujian Persistensi Data pada Docker Volume

Untuk menguji kemampuan penyimpanan persisten volume `pg-data`, disisipkan satu baris data mahasiswa baru (`31230003` - `Mahasiswa Tiga`) ke dalam tabel `students`:

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "INSERT INTO students(nrp, name) VALUES ('31230003', 'Mahasiswa Tiga') ON CONFLICT DO NOTHING;"
```

![Penyisipan data baru untuk pengujian persistensi volume](bab-5/assets/prak-16.png)

Setelah data ditambahkan, seluruh kontainer layanan dan jaringan internal dihentikan serta dihapus menggunakan perintah:

```bash
docker compose down
```

Keluaran terminal mengonfirmasi bahwa kontainer `bab-5-pgadmin-1`, kontainer `bab-5-postgres-db-1`, serta jaringan `bab-5_data-net` telah dihapus, sementara volume bernama tetap dipertahankan oleh Docker.

![Penghentian dan penghapusan kontainer layanan](bab-5/assets/prak-17.png)

Layanan kemudian diaktifkan kembali menggunakan perintah:

```bash
docker compose up -d
```

Docker Compose membentuk ulang jaringan `bab-5_data-net`, menjalankan kembali kontainer `bab-5-postgres-db-1` hingga mencapai status `Healthy`, dan mengaktifkan `bab-5-pgadmin-1`.

![Menjalankan kembali layanan setelah proses down](bab-5/assets/prak-18.png)

Verifikasi akhir dilakukan dengan membaca kembali seluruh rekaman pada tabel `students`:

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"
```

Keluaran terminal menunjukkan ketiga baris data mahasiswa—termasuk entri tambahan `31230003` (`Mahasiswa Tiga`)—masih tersimpan utuh. Hasil ini membuktikan bahwa volume `pg-data` mempertahankan data secara persisten meskipun kontainer telah dihapus dan dibuat ulang.

![Verifikasi keutuhan data setelah siklus down dan up](bab-5/assets/prak-19.png)

## 5.10 Pengujian Pencadangan dan Pemulihan Basis Data

### 5.10.1 Eksekusi dan Verifikasi Integritas Pencadangan (`Backup`)

Proses pencadangan otomatis dijalankan melalui skrip `backup.sh`, kemudian hasil keluaran di dalam direktori `backup/` diperiksa beserta validitas *checksum*-nya:

```bash
./scripts/backup.sh
ls -lh backup/
sha256sum --check backup/*.dump.sha256
```

Keluaran terminal menunjukkan berkas cadangan `labdb-20261212T182113Z.dump` (berukuran `3,4 KB`) dan berkas sidik jari kriptografi `.sha256` berhasil dibuat serta dinyatakan valid (`OK`) pada pengujian integritas.

![Eksekusi pencadangan otomatis dan verifikasi checksum](bab-5/assets/prak-20.png)

### 5.10.2 Eksekusi dan Verifikasi Uji Pemulihan (`Restore`)

Berkas cadangan terbaru yang dihasilkan sebelumnya diuji pemulihannya menggunakan skrip `restore-test.sh`:

```bash
latest_dump="$(find backup -maxdepth 1 -name '*.dump' -type f | sort | tail -n 1)"
./scripts/restore-test.sh "$latest_dump"
```

Skrip mengonfirmasi bahwa berkas cadangan lulus pemeriksaan integritas (`OK`), data berhasil dipulihkan sepenuhnya ke basis data uji sementara `labdb_restore_test` dengan total 3 baris data (`total_students: 3`), dan pengujian diakhiri dengan status `[PASS]`.

![Pengujian pemulihan otomatis menggunakan restore-test.sh](bab-5/assets/prak-21.png)

Untuk memastikan keakuratan setiap rekaman hasil pemulihan, dilakukan pemeriksaan langsung terhadap isi tabel `students` pada basis data uji `labdb_restore_test`:

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb_restore_test \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"
```

Hasil kueri menampilkan ketiga data mahasiswa (`31230001` hingga `31230003`) yang identik dengan basis data sumber `labdb`.

![Verifikasi isi rekaman pada basis data uji hasil pemulihan](bab-5/assets/prak-22.png)

## 5.11 Pemantauan Dasar Layanan dan Penyimpanan

Pemeriksaan kesehatan dan pemantauan dasar seluruh komponen dilakukan melalui serangkaian perintah berikut:

```bash
docker compose ps
docker compose logs postgres-db --tail 100
docker compose exec -T postgres-db pg_isready -U labuser -d labdb
docker volume ls
```

Rangkaian pemeriksaan tersebut mengonfirmasi empat hal: kedua kontainer berjalan aktif dan sehat (`docker compose ps`), catatan log PostgreSQL beroperasi normal tanpa galat (`docker compose logs`), server basis data siap menerima koneksi (`accepting connections`), serta kedua volume persisten (`bab-5_pg-data` dan `bab-5_pgadmin-data`) terdaftar di dalam sistem Docker.

![Pemantauan status kontainer, log, kesiapan koneksi, dan volume](bab-5/assets/prak-23.png)

## 5.12 Menghentikan dan Membersihkan Layanan

Setelah seluruh pengujian selesai dilakukan, kontainer dan jaringan yang dibuat oleh Docker Compose dihentikan serta dihapus menggunakan perintah:

```bash
docker compose down
```

Apabila diperlukan penghapusan menyeluruh termasuk menghapus volume persisten (`pg-data` dan `pgadmin-data`) yang menyimpan data basis data, dapat dijalankan perintah:

```bash
docker compose down -v
```

## 5.13 Kesimpulan

Berdasarkan rangkaian implementasi dan pengujian pada Bab 5, pengelolaan basis data PostgreSQL dan antarmuka pgAdmin menggunakan Docker Compose telah berjalan sesuai seluruh kriteria pengujian berikut:

- `[PASS]` Konfigurasi `docker compose config` tidak menghasilkan galat.
- `[PASS]` Layanan basis data PostgreSQL berstatus `healthy`.
- `[PASS]` Tabel `students` dan data awal tersedia secara otomatis melalui skrip inisialisasi.
- `[PASS]` Layanan pgAdmin dapat terhubung ke server basis data menggunakan hostname internal `postgres-db`.
- `[PASS]` Data tetap tersedia secara persisten setelah siklus `docker compose down` dan `docker compose up -d`.
- `[PASS]` Berkas cadangan (`backup/*.dump`) berhasil dibuat dengan ukuran lebih dari nol.
- `[PASS]` Verifikasi *checksum* SHA-256 berkas cadangan dinyatakan valid.
- `[PASS]` Proses pemulihan (*restore*) berhasil dijalankan pada basis data uji `labdb_restore_test`.
- `[PASS]` Jumlah dan isi rekaman hasil pemulihan sesuai dengan basis data sumber.
- `[PASS]` Berkas kredensial (`.env`) dan hasil cadangan (`backup/`) dikecualikan agar tidak masuk ke repositori Git.
