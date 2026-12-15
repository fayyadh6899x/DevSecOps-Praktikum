# BAB 6 — Implementasi Sentralisasi Log Menggunakan Fluent Bit, PostgreSQL, dan Visualisasi Grafana

## 6.1 Persiapan Struktur Direktori

Tahap awal dilakukan dengan menyiapkan struktur direktori kerja untuk menyimpan skrip inisialisasi basis data, konfigurasi pengumpul log, kueri analisis, serta skrip otomatisasi pengujian. Seluruh berkas praktikum ditempatkan di dalam direktori `~/docker-lab/bab-6`.

Perintah `mkdir -p` dengan ekspansi kurung kurawal (*brace expansion*) digunakan untuk membuat empat subdirektori utama secara bersamaan, yaitu `init`, `fluent-bit`, `queries`, dan `scripts`. Selanjutnya, perintah `cd` digunakan untuk berpindah ke direktori `bab-6`, diikuti perintah `ls` untuk memastikan seluruh direktori telah terbentuk.

```bash
mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}
cd ~/docker-lab/bab-6
ls
```

![Pembuatan struktur direktori kerja Bab 6](assets/bab-6-grafana/assets-grafana/prak-1.png)

## 6.2 Konfigurasi Variabel Lingkungan dan Perlindungan Berkas Sensitif

Parameter kredensial untuk basis data PostgreSQL dan akses Fluent Bit dipisahkan dari berkas konfigurasi utama menggunakan variabel lingkungan. Langkah pertama adalah menyiapkan berkas templat `.env.example`.

```bash
nano .env.example
cat .env.example
```

Berkas `.env.example` mendefinisikan nama basis data (`labdb`), pengguna administrator (`labadmin`), kata sandi administrator (`labadminpass123`), serta kredensial khusus pengguna Fluent Bit (`fluentbit_user` dan `fluentbitpass123`).

![Konfigurasi templat variabel lingkungan .env.example](assets/bab-6-grafana/assets-grafana/prak-2.png)

Selanjutnya, berkas konfigurasi aktif `.env` dibuat dengan menyalin templat `.env.example` menggunakan perintah `cp`, diikuti pengaturan izin berkas `chmod 600` agar hanya pemilik berkas yang memiliki hak akses baca dan tulis terhadap kredensial sensitif tersebut.

```bash
cp .env.example .env
chmod 600 .env
```

![Salin .env.example ke .env dan pengaturan hak akses](assets/bab-6-grafana/assets-grafana/prak-3.png)

Untuk mencegah berkas kredensial `.env`, berkas log sementara (`*.log`), dan direktori laporan (`reports/`) ikut terunggah ke repositori publik GitHub, ditambahkan aturan pengecualian di dalam berkas `.gitignore`.

```bash
nano .gitignore
cat .gitignore
```

![Konfigurasi berkas .gitignore](assets/bab-6-grafana/assets-grafana/prak-4.png)

## 6.3 Konfigurasi Arsitektur Layanan Docker Compose

Arsitektur sentralisasi pencatatan log dirancang di dalam berkas `compose.yaml` di atas jaringan virtual berjenis *bridge* bernama `logging-net` dengan dukungan volume persisten `pg-data` dan `flb-storage`.

```bash
nano compose.yaml
cat compose.yaml
```

Konfigurasi layanan pada `compose.yaml` mencakup komponen-komponen berikut:

- **postgres-db**: menggunakan image `postgres:16-alpine` sebagai basis data penyimpanan log terpusat. Layanan ini membaca parameter kredensial dari `.env`, memasang volume persisten `pg-data` ke `/var/lib/postgresql/data`, serta memuat direktori lokal `./init` ke `/docker-entrypoint-initdb.d` secara *read-only* untuk menjalankan skrip inisialisasi otomatis. Kesiapan basis data dipantau melalui `healthcheck` menggunakan utilitas `pg_isready` setiap 5 detik.

![Konfigurasi layanan postgres-db pada compose.yaml](assets/bab-6-grafana/assets-grafana/prak-5.png)

- **fluent-bit**: menggunakan image `fluent/fluent-bit:4.2.8` sebagai pengumpul dan penerus log (*log aggregator*). Layanan ini memasang berkas konfigurasi `./fluent-bit/fluent-bit.conf` secara *read-only*, menggunakan volume `flb-storage` di `/var/log/flb-storage` untuk *buffering* penyimpanan sementara, serta memetakan port lokal `127.0.0.1:24224` (penerima log) dan `127.0.0.1:2020` (endpoint monitoring HTTP). Layanan ini baru dijalankan setelah `postgres-db` mencapai status `service_healthy` serta menerapkan opsi keamanan `no-new-privileges:true`.

![Konfigurasi layanan fluent-bit pada compose.yaml](assets/bab-6-grafana/assets-grafana/prak-6.png)

- **generator-auth** dan **generator-api**: menggunakan image `alpine:3.20` untuk mensimulasikan penghasil log aplikasi secara berkala sebanyak 20 iterasi dengan jeda 1 detik. Layanan `generator-auth` menghasilkan log berformat JSON dengan tingkat keparahan `INFO` (`event: login_test`), sedangkan `generator-api` menghasilkan log dengan tingkat keparahan `WARN` (`event: latency_test`). Keduanya menggunakan Docker *logging driver* bertipe `fluentd` yang mengirimkan log secara asinkron (`fluentd-async: "true"`) ke `127.0.0.1:24224` dengan tag `docker.{{.Name}}`.

![Konfigurasi generator-auth dan generator-api pada compose.yaml](assets/bab-6-grafana/assets-grafana/prak-7.png)

- **generator-worker**: merupakan simulator ketiga berbasis `alpine:3.20` yang mencetak 20 baris log JSON bertema pemrosesan tugas latar belakang dengan tingkat keparahan `ERROR` (`event: retry_test`) dan meneruskannya melalui *driver* `fluentd` ke Fluent Bit. Pada bagian akhir berkas `compose.yaml`, dideklarasikan volume global (`pg-data` dan `flb-storage`) serta jaringan internal `logging-net`.

![Konfigurasi generator-worker, volumes, dan networks pada compose.yaml](assets/bab-6-grafana/assets-grafana/prak-8.png)

## 6.4 Pembuatan Skrip Inisialisasi Skema Basis Data

Skrip inisialisasi awal basis data ditulis pada berkas `init/01-init-logging.sh` agar dieksekusi otomatis saat kontainer PostgreSQL pertama kali dibuat.

```bash
nano init/01-init-logging.sh
cat init/01-init-logging.sh
```

Pada bagian awal, skrip menerapkan mode keamanan ketat `set -Eeuo pipefail` serta memvalidasi keberadaan empat variabel lingkungan wajib (`POSTGRES_USER`, `POSTGRES_DB`, `FLUENTBIT_DB_USER`, dan `FLUENTBIT_DB_PASSWORD`). Selanjutnya, skrip menjalankan perintah `psql` dengan opsi `ON_ERROR_STOP=1` untuk membuat *role* database khusus `fluentbit_user` secara dinamis apabila belum terdaftar pada `pg_roles`.

![Skrip inisialisasi pembuatan role dan skema pada 01-init-logging.sh](assets/bab-6-grafana/assets-grafana/prak-9.png)

Setelah *role* dibuat, skrip membangun skema `logs` dan tabel `logs.fluentbit` yang terdiri atas kolom `tag` (`TEXT`), `time` (`TIMESTAMP WITHOUT TIME ZONE`), dan `data` (`JSONB`). Untuk mempercepat kueri pencarian dan analisis log, ditambahkan tiga indeks (`idx_fluentbit_time`, `idx_fluentbit_tag`, dan indeks GIN `idx_fluentbit_data_gin`), diikuti pembuatan *view* `logs.recent_logs` untuk menampilkan 100 catatan log terbaru beserta cuplikan isi pesan.

![Pembuatan tabel, indeks, dan view pada 01-init-logging.sh](assets/bab-6-grafana/assets-grafana/prak-10.png)

Pada bagian akhir skrip, diatur `search_path` untuk pengguna Fluent Bit ke skema `logs, public` serta diberikan hak akses `USAGE` dan `CREATE` pada skema `logs`, hak akses `SELECT` dan `INSERT` pada tabel `logs.fluentbit`, serta hak akses `SELECT` pada *view* `logs.recent_logs`.

![Pemberian hak akses database pada 01-init-logging.sh](assets/bab-6-grafana/assets-grafana/prak-11.png)

Skrip inisialisasi kemudian diberikan izin eksekusi menggunakan perintah `chmod +x`:

```bash
chmod +x init/01-init-logging.sh
```

![Pengaturan izin eksekusi skrip init/01-init-logging.sh](assets/bab-6-grafana/assets-grafana/prak-12.png)

## 6.5 Konfigurasi Pengumpul Log Fluent Bit

Pengaturan pipeline pengumpulan, *buffering*, dan penerusan log ke PostgreSQL didefinisikan di dalam berkas `fluent-bit/fluent-bit.conf`.

```bash
nano fluent-bit/fluent-bit.conf
cat fluent-bit/fluent-bit.conf
```

Konfigurasi terdiri atas empat blok utama:

1. **`[SERVICE]`**: mengatur interval *flush* setiap 1 detik, menjalankan proses di *foreground* (`Daemon Off`), mengaktifkan server HTTP pemantauan pada port `2020`, serta mengonfigurasi penyimpanan *buffer* berbasis disk di `/var/log/flb-storage` dengan pemeriksaan integritas (`storage.checksum on`) dan batas memori backlog `10M`.
2. **`[INPUT]`**: menggunakan plugin `forward` pada port `24224` untuk menerima aliran log dari Docker *logging driver* dengan tipe penyimpanan buffer `filesystem`.
3. **`[OUTPUT]` (`pgsql`)**: meneruskan seluruh log (`Match *`) ke host `postgres-db` port `5432` pada tabel `fluentbit` menggunakan kredensial variabel lingkungan dengan batas total ukuran buffer disk sebesar `256M`.
4. **`[OUTPUT]` (`stdout`)**: menduplikasi aliran log ke keluaran standar kontainer dalam format `json_lines` untuk memudahkan pemantauan langsung melalui `docker compose logs`.

![Konfigurasi pipeline Fluent Bit pada fluent-bit.conf](assets/bab-6-grafana/assets-grafana/prak-13.png)

## 6.6 Penyusunan Kueri Analisis Log

Kueri SQL untuk menganalisis riwayat log yang tersimpan di dalam tabel `logs.fluentbit` disusun di dalam berkas `queries/analysis.sql`.

```bash
nano queries/analysis.sql
cat queries/analysis.sql
```

Tiga kueri pertama pada berkas tersebut berfungsi untuk menghitung total keseluruhan event beserta rentang waktu awal dan akhir (`min(time)` dan `max(time)`), mengelompokkan distribusi jumlah log berdasarkan `tag` kontainer Docker, serta mengekstrak metadata terstruktur (`container_name`, `source`, dan cuplikan 160 karakter pertama dari field `log`) untuk 15 event terbaru.

![Kueri statistik dasar dan metadata terstruktur pada analysis.sql](assets/bab-6-grafana/assets-grafana/prak-14.png)

Dua kueri berikutnya menyaring pesan log dengan tingkat keparahan `ERROR` menggunakan pencocokan pola `ILIKE '%"severity":"ERROR"%'` serta menghitung laju masuknya log (*ingest rate*) per menit menggunakan fungsi `date_trunc('minute', time)`.

![Kueri penyaringan error dan ringkasan per menit pada analysis.sql](assets/bab-6-grafana/assets-grafana/prak-15.png)

## 6.7 Pembuatan Skrip Otomatisasi Pengujian

### 6.7.1 Skrip Pembangkit Log (`generate-logs.sh`)

Skrip `scripts/generate-logs.sh` dibuat untuk mengotomatiskan proses pengaktifan layanan inti dan peluncuran ketiga kontainer generator log.

```bash
nano scripts/generate-logs.sh
cat scripts/generate-logs.sh
```

Skrip memvalidasi keberadaan berkas `.env`, menjalankan `postgres-db` dan `fluent-bit` di latar belakang, melakukan pemeriksaan kesiapan endpoint kesehatan Fluent Bit (`http://127.0.0.1:2020/api/v1/health`) hingga 30 kali percobaan, lalu menjalankan ulang ketiga kontainer generator menggunakan opsi `--force-recreate`.

![Skrip otomatisasi pembangkit log generate-logs.sh](assets/bab-6-grafana/assets-grafana/prak-16.png)

### 6.7.2 Skrip Pengujian Buffering (`test-buffering.sh`)

Untuk menguji ketahanan Fluent Bit dalam menahan log sementara ketika basis data PostgreSQL mengalami gangguan (*downtime*), disusun skrip `scripts/test-buffering.sh`.

```bash
nano scripts/test-buffering.sh
cat scripts/test-buffering.sh
```

Pada tahap awal, skrip memuat kredensial dari `.env`, mencatat jumlah baris awal pada tabel `logs.fluentbit` melalui fungsi `count_rows()`, menghentikan layanan `postgres-db` menggunakan `docker compose stop postgres-db`, serta menjalankan kembali ketiga generator log agar tetap memproduksi log selama 25 detik saat basis data tidak aktif.

![Bagian awal skrip pengujian buffering test-buffering.sh](assets/bab-6-grafana/assets-grafana/prak-17.png)

Setelah jeda 25 detik selesai, skrip menyalakan kembali kontainer `postgres-db` melalui `docker compose start postgres-db`, menunggu kesiapan basis data dengan `pg_isready`, lalu memantau kenaikan jumlah baris pada `logs.fluentbit` hingga seluruh data yang tertahan di dalam buffer berhasil diteruskan ke PostgreSQL.

![Bagian pemulihan dan validasi pada test-buffering.sh](assets/bab-6-grafana/assets-grafana/prak-18.png)

Apabila hingga batas waktu percobaan tidak terdeteksi penambahan baris data setelah basis data pulih, skrip akan menampilkan status `[FAIL]` beserta petunjuk pemeriksaan log kontainer `fluent-bit` dan keluar dengan kode galat `1`.

![Penanganan kegagalan pada akhir skrip test-buffering.sh](assets/bab-6-grafana/assets-grafana/prak-19.png)

Kedua skrip otomatisasi kemudian diberikan hak akses eksekusi menggunakan perintah `chmod +x`:

```bash
chmod +x scripts/generate-logs.sh scripts/test-buffering.sh
```

![Pengaturan izin eksekusi pada skrip otomatisasi](assets/bab-6-grafana/assets-grafana/prak-20.png)

## 6.8 Validasi Sintaks dan Menjalankan Layanan Inti

Sebelum menjalankan layanan, dilakukan pemeriksaan sintaks terhadap seluruh skrip shell menggunakan `bash -n` (mode *no-exec*) serta validasi struktur konfigurasi Docker Compose menggunakan `docker compose config --quiet`.

```bash
bash -n init/01-init-logging.sh
bash -n scripts/generate-logs.sh
bash -n scripts/test-buffering.sh
docker compose config --quiet
```

Tidak munculnya pesan kesalahan pada terminal menandakan seluruh skrip dan konfigurasi YAML telah valid.

![Validasi sintaks skrip dan konfigurasi Docker Compose](assets/bab-6-grafana/assets-grafana/prak-21.png)

Selanjutnya, layanan basis data `postgres-db` dan pengumpul log `fluent-bit` dijalankan di latar belakang menggunakan perintah:

```bash
docker compose up -d postgres-db fluent-bit
```

Keluaran menunjukkan proses pengunduhan image `fluent/fluent-bit:4.2.8`, pembuatan volume `bab-6_pg-data` dan `bab-6_flb-storage`, pembentukan jaringan `bab-6_logging-net`, serta aktivasi `bab-6-postgres-db-1` hingga berstatus `Healthy` dan `bab-6-fluent-bit-1` berstatus `Started`.

![Menjalankan layanan postgres-db dan fluent-bit](assets/bab-6-grafana/assets-grafana/prak-22.png)

Status operasional kedua kontainer diperiksa menggunakan perintah `docker compose ps`:

```bash
docker compose ps
```

Tabel keluaran mengonfirmasi bahwa `bab-6-fluent-bit-1` aktif melayani port lokal `127.0.0.1:2020` dan `127.0.0.1:24224`, sedangkan `bab-6-postgres-db-1` berjalan dengan status `healthy` pada port internal `5432/tcp`.

![Pemeriksaan status kontainer inti](assets/bab-6-grafana/assets-grafana/prak-23.png)

Catatan log inisialisasi Fluent Bit diperiksa untuk memastikan koneksi ke basis data PostgreSQL berhasil dibuka tanpa galat:

```bash
docker compose logs --tail 100 fluent-bit
```

Log menampilkan informasi `host=postgres-db port=5432 dbname=labdb OK`, inisialisasi `input:forward` pada port `24224`, serta aktivasi `http_server` pada port `2020`.

![Pemeriksaan log layanan Fluent Bit](assets/bab-6-grafana/assets-grafana/prak-24.png)

## 6.9 Pengujian Pipeline Pengumpulan Log, Analisis SQL, dan Buffering

### 6.9.1 Menjalankan Generator Log Simulasi

Skrip `./scripts/generate-logs.sh` dijalankan untuk memproduksi aliran log dari tiga layanan simulasi, diikuti jeda `sleep 25` dan pemeriksaan status seluruh kontainer dengan `docker compose ps --all`.

```bash
./scripts/generate-logs.sh
sleep 25
docker compose ps --all
```

Hasil eksekusi menunjukkan ketiga kontainer generator (`generator-api`, `generator-auth`, dan `generator-worker`) selesai menjalankan perulangan pencetakan log dan berhenti secara normal dengan status `Exited (0)`, sementara `fluent-bit` dan `postgres-db` tetap berjalan aktif (`Up`).

![Eksekusi skrip generate-logs.sh dan status kontainer](assets/bab-6-grafana/assets-grafana/prak-25.png)

### 6.9.2 Pemeriksaan Endpoint Kesehatan dan Metrik Fluent Bit

Kesiapan endpoint HTTP internal serta statistik pemrosesan log Fluent Bit diperiksa menggunakan perintah `curl -fsS`:

```bash
curl -fsS http://127.0.0.1:2020/api/v1/health
curl -fsS http://127.0.0.1:2020/api/v1/metrics
```

Endpoint `/api/v1/health` mengembalikan versi `4.2.8` edisi `Community` beserta daftar fitur yang aktif, sedangkan `/api/v1/metrics` mengonfirmasi bahwa input `forward.0` menerima `60` record (`14233` bytes) dan output `pgsql.0` memproses seluruh `60` record tersebut tanpa *error* maupun *dropped records*.

![Pemeriksaan endpoint health dan metrics Fluent Bit](assets/bab-6-grafana/assets-grafana/prak-26.png)

### 6.9.3 Analisis Data Log pada PostgreSQL

Variabel lingkungan dari `.env` dimuat ke sesi terminal aktif menggunakan blok perintah `set -a`, `source .env`, dan `set +a`:

```bash
set -a
source .env
set +a
```

![Memuat variabel lingkungan dari .env](assets/bab-6-grafana/assets-grafana/prak-27.png)

Selanjutnya, skrip kueri `queries/analysis.sql` dieksekusi di dalam kontainer `postgres-db` menggunakan `psql`:

```bash
docker compose exec -T postgres-db \
  psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -f /dev/stdin < queries/analysis.sql
```

Hasil kueri pertama hingga ketiga menampilkan total `60` event log dengan distribusi merata masing-masing `20` baris log untuk setiap kontainer generator (`generator-api`, `generator-auth`, dan `generator-worker`) beserta ekstraksi metadata terstruktur.

![Hasil eksekusi kueri statistik dan distribusi log](assets/bab-6-grafana/assets-grafana/prak-28.png)

Bagian lanjutan keluaran menampilkan `20` baris log berstatus tingkat keparahan `ERROR` yang berasal dari layanan `generator-worker` serta ringkasan laju masuknya data (*ingest rate*) sebanyak `60` event pada rentang waktu menit yang sama.

![Hasil penyaringan log ERROR dan ringkasan per menit](assets/bab-6-grafana/assets-grafana/prak-29.png)

Pemeriksaan ringkas terhadap *view* `logs.recent_logs` juga dilakukan menggunakan perintah SQL langsung:

```bash
docker compose exec -T postgres-db \
  psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c 'TABLE logs.recent_logs;'
```

Tampilan tabel memperlihatkan urutan log terbaru lengkap dengan kolom waktu, tag kontainer, nama kontainer, sumber aliran (`stdout`), dan pratinjau pesan JSON.

![Tampilan awal view logs.recent_logs](assets/bab-6-grafana/assets-grafana/prak-30.png)

Seluruh `60` baris log tercatat berurutan mulai dari iterasi ke-20 hingga iterasi ke-1, membuktikan bahwa tidak ada catatan log yang hilang selama proses pengiriman dari Docker ke PostgreSQL.

![Kelengkapan 60 baris data pada view logs.recent_logs](assets/bab-6-grafana/assets-grafana/prak-31.png)

### 6.9.4 Pengujian Ketahanan Buffering Fluent Bit

Mekanisme penyimpanan sementara (*buffering*) diuji dengan menjalankan skrip `./scripts/test-buffering.sh`:

```bash
./scripts/test-buffering.sh
```

Keluaran menunjukkan jumlah awal `60` baris sebelum `postgres-db` dihentikan. Selama 25 detik basis data mati dan generator tetap berjalan, Fluent Bit menampung seluruh log baru di dalam buffer disk. Setelah `postgres-db` dinyalakan kembali hingga `Healthy`, data tertunda dikirim ulang secara otomatis dan divalidasi oleh hasil `[PASS] Jumlah sesudah pemulihan: 120` dengan `[INFO] Kenaikan record: 60`.

![Hasil pengujian buffering Fluent Bit saat PostgreSQL berhenti sementara](assets/bab-6-grafana/assets-grafana/prak-32.png)

## 6.10 Integrasi Visualisasi Dashboard Menggunakan Grafana

Sebagai pengembangan tambahan di luar skenario dasar, ditambahkan layanan Grafana untuk memvisualisasikan data log yang tersimpan di PostgreSQL secara interaktif.

### 6.10.1 Penambahan Kredensial dan Peran Database Read-Only

Langkah pertama adalah menambahkan parameter kredensial pengguna khusus pembaca log (`GRAFANA_DB_USER`, `GRAFANA_DB_PASSWORD`) serta kata sandi administrator Grafana (`GRAFANA_ADMIN_PASSWORD`) ke dalam berkas `.env`.

```bash
nano .env
cat .env
```

![Penambahan variabel lingkungan Grafana pada berkas .env](assets/bab-6-grafana/assets-grafana/prak-33.png)

Selanjutnya, dibuat peran basis data khusus bernama `grafana_reader` dengan hak akses terbatas (*read-only* / hanya `SELECT` pada skema `logs`) menggunakan `psql` agar dasbor visualisasi tidak memiliki hak modifikasi atau penghapusan data log.

```bash
set -a
source .env
set +a
docker compose exec -T postgres-db \
  psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -v grafana_password="$GRAFANA_DB_PASSWORD" <<'SQL'
SELECT format(
  'CREATE ROLE grafana_reader LOGIN PASSWORD %L',
  :'grafana_password'
)
WHERE NOT EXISTS (
  SELECT 1 FROM pg_roles WHERE rolname = 'grafana_reader'
)
\gexec
GRANT CONNECT ON DATABASE labdb TO grafana_reader;
GRANT USAGE ON SCHEMA logs TO grafana_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA logs TO grafana_reader;
ALTER DEFAULT PRIVILEGES IN SCHEMA logs
  GRANT SELECT ON TABLES TO grafana_reader;
SQL
```

![Pembuatan role read-only grafana_reader pada PostgreSQL](assets/bab-6-grafana/assets-grafana/prak-34.png)

### 6.10.2 Pembaruan Konfigurasi Docker Compose untuk Grafana

Berkas `compose.yaml` diperbarui dengan menambahkan definisi layanan `grafana` menggunakan image `grafana/grafana:latest` serta volume persisten `grafana-storage`.

```bash
nano compose.yaml
cat compose.yaml
```

![Konfigurasi layanan inti pada pembaruan compose.yaml](assets/bab-6-grafana/assets-grafana/prak-35.png)

Layanan `grafana` diatur untuk membaca kata sandi administrator dari `${GRAFANA_ADMIN_PASSWORD}`, memetakan port lokal `127.0.0.1:3000` ke port `3000` kontainer, terhubung ke jaringan internal `logging-net`, serta menunggu status `service_healthy` dari `postgres-db`.

![Penambahan definisi service grafana pada compose.yaml](assets/bab-6-grafana/assets-grafana/prak-36.png)

Pada bagian akhir `compose.yaml`, volume `grafana-storage` turut didaftarkan pada blok global `volumes`.

![Deklarasi volume grafana-storage pada compose.yaml](assets/bab-6-grafana/assets-grafana/prak-37.png)

Konfigurasi diperiksa kembali dengan `docker compose config --quiet`, kemudian layanan `grafana` dijalankan dan diperiksa statusnya menggunakan `docker compose ps`:

```bash
docker compose config --quiet
docker compose up -d grafana
docker compose ps
```

Keluaran mengonfirmasi bahwa kontainer `bab-6-grafana-1` berhasil dijalankan dan aktif pada port lokal `127.0.0.1:3000` berdampingan dengan `fluent-bit` dan `postgres-db`.

![Menjalankan kontainer Grafana dan memeriksa status layanan](assets/bab-6-grafana/assets-grafana/prak-38.png)

Log inisialisasi kontainer `grafana` diperiksa menggunakan `docker compose logs --tail 50 grafana` untuk memastikan proses migrasi skema internal Grafana selesai tanpa pesan kesalahan:

```bash
docker compose logs --tail 50 grafana
```

![Pemeriksaan log proses migrasi awal Grafana](assets/ab-6-grafana/assets-grafana/prak-39.png)

### 6.10.3 Konfigurasi Data Source PostgreSQL dan Dashboard Visualisasi

Untuk mengakses antarmuka web Grafana dari mesin lokal secara aman melalui koneksi terenkripsi, dibuat *SSH local port forwarding* ke port `3000`, lalu dibuka alamat `http://localhost:3000` pada peramban:

```bash
ssh -L 3000:127.0.0.1:3000 ubuntu-107@10.252.108.107
```

Peramban menampilkan halaman masuk (*login*) **Welcome to Grafana** yang memuat kolom *Email or username* dan *Password*.

![Halaman login antarmuka web Grafana](assets/bab-6-grafana/assets-grafana/prak-40.png)

Setelah berhasil masuk menggunakan akun administrator, ditampilkan halaman beranda utama Grafana yang menyediakan menu navigasi **Connections**, **Explore**, dan **Dashboards**.

![Halaman beranda utama Grafana setelah login](assets/bab-6-grafana/assets-grafana/prak-41.png)

Selanjutnya, ditambahkan sumber data baru (*Data source*) bertipe **PostgreSQL** melalui menu **Connections > Data sources** dengan mengarahkan *Host URL* ke `postgres-db:5432` (atau `localhost:5432` sesuai pemetaan jaringan) dan *Database name* ke `labdb`.

![Konfigurasi koneksi Host URL dan Database pada Data Source PostgreSQL](assets/bab-6-grafana/assets-grafana/prak-42.png)

Pada bagian autentikasi sumber data, diisi kredensial basis data beserta pengaturan *TLS/SSL Mode* ke `disable` untuk komunikasi jaringan internal laboratorium.

![Pengaturan autentikasi pengguna dan mode SSL pada Data Source PostgreSQL](assets/bab-6-grafana/assets-grafana/prak-43.png)

Pengujian koneksi melalui tombol **Save & test** menghasilkan notifikasi hijau **Database Connection OK**, menandakan Grafana telah terhubung ke basis data PostgreSQL.

![Konfirmasi koneksi basis data berhasil pada Grafana](assets/bab-6-grafana/assets-grafana/prak-44.png)

Setelah sumber data terhubung, dibuat panel dasbor baru menggunakan kueri SQL terhadap tabel `logs.fluentbit` dengan filter waktu `$__timeFilter(time)` untuk menampilkan log terbaru dalam bentuk tabel interaktif.

![Penyusunan kueri SQL pada editor panel dasbor Grafana](assets/bab-6-grafana/assets-grafana/prak-45.png)

Tampilan akhir dasbor menyajikan panel tabel riwayat log terstruktur (waktu, tag layanan, dan isi pesan JSON) berdampingan dengan panel grafik visualisasi jumlah event log secara *real-time*.

![Tampilan dasbor visualisasi log terpusat pada Grafana](assets/bab-6-grafana/assets-grafana/prak-46.png)

## 6.11 Menghentikan dan Membersihkan Layanan

Setelah seluruh rangkaian pengujian dan visualisasi selesai dilakukan, seluruh kontainer dan jaringan yang dikelola oleh Docker Compose dihentikan menggunakan perintah:

```bash
docker compose down --remove-orphans
```

Apabila diperlukan penghapusan menyeluruh termasuk seluruh volume persisten (`pg-data`, `flb-storage`, dan `grafana-storage`), dapat dijalankan perintah:

```bash
docker compose down --volumes --remove-orphans
```

## 6.12 Kesimpulan

Berdasarkan rangkaian implementasi dan pengujian pada Bab 6, arsitektur sentralisasi logging dan visualisasi pemantauan berhasil dibangun dan diuji dengan hasil sebagai berikut:

- Pipeline pengumpulan log menggunakan Docker *logging driver* (`fluentd`), Fluent Bit, dan PostgreSQL berhasil menangkap serta menyimpan aliran log terstruktur dari berbagai layanan kontainer (`generator-auth`, `generator-api`, dan `generator-worker`).
- Kueri analisis SQL pada tabel `logs.fluentbit` dan *view* `logs.recent_logs` mampu mengelompokkan distribusi log berdasarkan tag layanan, menyaring pesan berdasarkan tingkat keparahan (`ERROR`), serta menghitung laju masuknya log per menit.
- Mekanisme penyimpanan sementara berbasis disk (*filesystem buffering*) pada Fluent Bit terbukti mampu menahan seluruh catatan log saat layanan basis data `postgres-db` mengalami gangguan sementara dan meneruskannya kembali secara otomatis tanpa kehilangan data setelah basis data pulih.
- Integrasi Grafana dengan peran akses *read-only* (`grafana_reader`) memungkinkan penyajian data log dari PostgreSQL ke dalam panel tabel dan grafik pemantauan secara aman dan interaktif.
