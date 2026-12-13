# BAB 6 — Implementasi DevSecOps, Observabilitas Log, dan Penelusuran Insiden pada Aplikasi PMB

## 6.1 Persiapan Direktori Kerja dan Perlindungan Berkas Git

Tahap awal dilakukan dengan berpindah ke direktori proyek praktikum DevSecOps untuk aplikasi Portal Pendaftaran Mahasiswa Baru (PMB) di `~/docker-lab-github/bab-6-pmb/pmb-devsecops-lab` dan memverifikasi jalur kerja aktif menggunakan `pwd`.

```bash
cd ~/docker-lab-github/bab-6-pmb/pmb-devsecops-lab
pwd
```

Keluaran terminal mengonfirmasi path absolut `/home/reusz/docker-lab-github/bab-6-pmb/pmb-devsecops-lab` sehingga seluruh perintah konfigurasi dan pengujian berikutnya dijalankan pada direktori yang tepat.

![Verifikasi direktori kerja proyek](bab-6-pmb/assets-pmb/prak-1.png)

Selanjutnya, berkas `.gitignore` disusun untuk mencegah berkas kredensial, laporan hasil pemindaian atau bukti, serta berkas sementara Python ikut ter-commit ke repositori Git.

```bash
nano .gitignore
```

Aturan pada `.gitignore` mengecualikan `.env`, isi direktori `reports/` (kecuali `.gitkeep`), `*.log`, `__pycache__/`, `*.py[cod]`, `.pytest_cache/`, `.coverage`, dan `cookies.txt` sesuai praktik keamanan DevSecOps.

![Konfigurasi berkas .gitignore](bab-6-pmb/assets-pmb/prak-2.png)

## 6.2 Pemeriksaan Struktur Proyek dan Layanan Docker Compose

Kelengkapan berkas di dalam proyek diperiksa menggunakan perintah `find` hingga kedalaman tiga tingkat direktori dan diurutkan secara alfabetis melalui `sort`.

```bash
find . -maxdepth 3 -type f | sort
```

Struktur proyek mencakup kode aplikasi beserta pengujian dan template di `app/`, konfigurasi orkestrasi `compose.yaml`, pengaturan pengumpul log di `fluent-bit/`, skrip inisialisasi basis data (`init-app/` dan `init-log/`), skrip otomasi di `scripts/`, kueri analisis insiden di `queries/incident-analysis.sql`, serta berkas pendukung seperti `README.md`, `Makefile`, `.env.example`, `MANIFEST.sha256`, dan `VERSION`.

![Struktur berkas proyek PMB DevSecOps](bab-6-pmb/assets-pmb/prak-3.png)

Validasi awal terhadap sintaksis dan definisi layanan pada `compose.yaml` dilakukan menggunakan perintah:

```bash
docker compose config --services
```

Keluaran menampilkan enam layanan yang berhasil di-parse tanpa galat, yaitu `app-db`, `log-db`, `fluent-bit`, `auth-service`, `registration-api`, dan `verification-worker`.

![Validasi daftar layanan Docker Compose](bab-6-pmb/assets-pmb/prak-4.png)

## 6.3 Inisialisasi Variabel Lingkungan dan Validasi Statis

### 6.3.1 Menyiapkan Berkas Lingkungan dengan `setup.sh`

Skrip `scripts/setup.sh` digunakan untuk menyiapkan berkas `.env` secara aman. Jika `.env` belum ada, skrip menyalinnya dari `.env.example`, mengatur hak akses menjadi `600`, mengganti placeholder kredensial (`app-admin`, `app-writer`, `log-admin`, `log-writer`, dan `session-secret`) dengan nilai heksadesimal acak melalui `random_hex()`, memberikan izin eksekusi pada skrip inisialisasi dan skrip di `scripts/`, serta menampilkan informasi akun login laboratorium (`student` / `StudentLab!2026`).

```bash
./scripts/setup.sh
```

![Isi skrip setup.sh](bab-6-pmb/assets-pmb/prak-5.png)

Eksekusi `setup.sh` menghasilkan status `[PASS]` yang menandakan `.env` berhasil dibuat dengan kredensial acak beserta informasi akun laboratorium dan langkah lanjutan `make validate && make up`.

![Keluaran eksekusi setup.sh](bab-6-pmb/assets-pmb/prak-7.png)

### 6.3.2 Validasi Statis Proyek dengan `validate.sh`

Pemeriksaan statis dilakukan menggunakan skrip `scripts/validate.sh` yang memeriksa sintaks skrip shell (`bash -n` dan `sh -n`), mengompilasi kode Python (`compileall`), memverifikasi keberadaan enam layanan pada `compose.yaml`, menjalankan unit test pada `app/tests`, serta memeriksa konfigurasi Compose (`docker compose config --quiet`).

```bash
./scripts/validate.sh
```

![Isi skrip validate.sh](bab-6-pmb/assets-pmb/prak-6.png)

Hasil eksekusi menampilkan status `[PASS]` untuk parsing YAML Compose dengan enam layanan, kelulusan tiga pengujian unit pada `test_common.CommonTests` (`Ran 3 tests ... OK`), serta `[PASS] docker compose config` dan `[PASS] Validasi statis selesai.`. Pesan `Can't list 'tests'` berasal dari percobaan kompilasi pada direktori `tests` di akar proyek yang tidak ada dan tidak memengaruhi hasil akhir.

![Keluaran eksekusi validate.sh](bab-6-pmb/assets-pmb/prak-8.png)

## 6.4 Menjalankan Layanan dan Memeriksa Kesehatan Awal

Seluruh image dibangun dan keenam kontainer pada proyek `pmb-lab` dijalankan di latar belakang menggunakan perintah:

```bash
docker compose up -d --build
```

Keluaran menunjukkan `up 6/6` dengan `app-db`, `log-db`, dan `auth-service` berstatus `Healthy`, `verification-worker` dan `fluent-bit` berstatus `Running`, serta `registration-api` berstatus `Started`.

![Proses membangun dan menjalankan layanan PMB](bab-6-pmb/assets-pmb/prak-9.png)

Status rinci kontainer diperiksa menggunakan perintah:

```bash
docker compose ps
```

Terlihat `app-db`, `log-db`, dan `auth-service` berstatus `healthy`, sedangkan `registration-api` tampil `unhealthy` meskipun sudah berjalan selama 24 menit, sehingga perlu diperiksa endpoint dan log layanannya.

![Status awal kontainer Docker Compose](bab-6-pmb/assets-pmb/prak-10.png)

Pemeriksaan langsung ke endpoint kesehatan `registration-api` dilakukan melalui `curl`:

```bash
curl -fsS http://127.0.0.1:8080/healthz
```

Respons JSON `{"service":"registration-api","status":"ok"}` menunjukkan layanan aplikasi sebenarnya aktif dan merespons normal, sehingga status `unhealthy` pada `docker compose ps` berkaitan dengan konfigurasi pemeriksaan kesehatan kontainer.

![Pengujian endpoint healthz registration-api](bab-6-pmb/assets-pmb/prak-11.png)

Kesiapan HTTP server internal Fluent Bit pada port `2020` juga diverifikasi menggunakan perintah:

```bash
curl -fsS http://127.0.0.1:2020/api/v1/health
```

Respons mengembalikan informasi `fluent-bit` versi `4.2.8` edisi `Community` beserta flag fitur yang aktif seperti `FLB_HAVE_HTTP_SERVER`, `FLB_HAVE_TLS`, `FLB_HAVE_OPENSSL`, `FLB_HAVE_SQLDB`, dan `FLB_HAVE_METRICS`.

![Pengujian endpoint kesehatan Fluent Bit](bab-6-pmb/assets-pmb/prak-12.png)

Halaman masuk portal diakses melalui peramban pada alamat berikut:

```text
http://127.0.0.1:8080/login
```

Tampilan formulir login "Portal Pendaftaran Mahasiswa Baru" pada *DevSecOps Laboratory* memuat kolom nama pengguna dan kata sandi dengan akun sintetis `student` / `StudentLab!2026`.

![Halaman login Portal Pendaftaran Mahasiswa Baru](bab-6-pmb/assets-pmb/prak-13.png)

## 6.5 Pengujian Skenario Alur Normal dan Gangguan Timeout

### 6.5.1 Skenario Alur Normal

Alur normal diharapkan berjalan dari `login_success` menuju `registration_submitted`, `verification_started`, dan `verification_completed` hingga mencapai status `VERIFIED`. Pengujian otomatis dijalankan melalui perintah:

```bash
./scripts/demo-normal.sh
```

Keluaran menampilkan `[PASS] Portal PMB siap`, `Request ID: REQ-41ad32a9802546fa8f5b64b8c2833d35`, baris basis data berstatus `VERIFIED` pada `attempt` `1` tanpa `failure_code`, dan ditutup dengan `[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.`.

![Pengujian otomatis skenario alur normal](bab-6-pmb/assets-pmb/prak-14.png)

Pengujian manual juga dilakukan dengan memastikan mode normal (`./scripts/set-incident.sh none`), masuk ke portal, mengisi data sintetis pada formulir pendaftaran (Langkah 2), dan mengirim pendaftaran. Panel *Kontrak Log* di sisi kanan menampilkan field yang dicatat (`request_id`, `user_ref`, `status`, `program`, `event`, waktu, serta `retry` dan kode kegagalan *worker*) dan menegaskan bahwa nama, email, password, cookie, serta token tidak ditulis ke log aplikasi.

![Formulir pendaftaran manual mode normal](bab-6-pmb/assets-pmb/prak-15.png)

Pada halaman *Status verifikasi* (Langkah 3) dengan mode insiden `none`, dua pendaftaran (`D3 Teknik Informatika` dan `Sarjana Terapan Teknik Informatika`) tercatat berstatus `VERIFIED` pada percobaan pertama tanpa kode kegagalan beserta masing-masing `request_id`.

![Halaman status verifikasi mode normal](bab-6-pmb/assets-pmb/prak-16.png)

### 6.5.2 Skenario Gangguan Timeout

Skenario gangguan *timeout* diharapkan memicu `verification_retry` sebanyak tiga kali hingga `dependency_timeout` dan menghasilkan status `FAILED` dengan kode `VERIFY-TIMEOUT`. Pengujian otomatis dijalankan menggunakan:

```bash
./scripts/demo-incident.sh
```

Keluaran menampilkan `Request ID: REQ-e24b7aa6b7d84742994c67e5abe795cd`, status `FAILED`, `attempt` `3`, `failure_code` `VERIFY-TIMEOUT`, serta pesan `[PASS] Demo insiden selesai. Status yang diharapkan: FAILED / VERIFY-TIMEOUT.`.

![Pengujian otomatis skenario gangguan timeout](bab-6-pmb/assets-pmb/prak-17.png)

Untuk pengujian manual, mode insiden diaktifkan dengan `./scripts/set-incident.sh timeout`, pendaftaran baru dikirim melalui peramban, lalu mode dikembalikan ke `./scripts/set-incident.sh none` dan transaksi baru dibuat untuk membuktikan pemulihan (*recovery*).

```bash
./scripts/set-incident.sh timeout
```

![Formulir pendaftaran manual mode timeout](bab-6-pmb/assets-pmb/prak-18.png)

Halaman *Status verifikasi* pada mode `timeout` memperlihatkan dua pendaftaran berstatus `FAILED` dengan 3 percobaan dan kode `VERIFY-TIMEOUT` (`REQ-4c6b0936...` dan `REQ-e24b7aa6...`) serta dua pendaftaran sebelumnya berstatus `VERIFIED` pada percobaan pertama.

![Halaman status verifikasi dengan kegagalan timeout](bab-6-pmb/assets-pmb/prak-19.png)

## 6.6 Penelusuran Request ID dan Analisis Insiden pada Log Terpusat

Setiap respons aplikasi menyertakan header `X-Request-ID` yang disimpan pada data transaksi maupun log event. Daftar transaksi pada tabel `registrations` di `app-db` diperiksa menggunakan perintah:

```bash
set -a; source .env; set +a
docker compose exec -T app-db \
  psql -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" \
  -c 'SELECT public_id, status, attempt, failure_code, request_id FROM registrations ORDER BY submitted_at DESC;'
```

Keluaran menampilkan empat baris transaksi terbaru yang memudahkan korelasi antara status aplikasi dan catatan log.

![Daftar transaksi dan request ID pada app-db](bab-6-pmb/assets-pmb/prak-20.png)

Salah satu `request_id` (`REQ-4c6b0936a7864aa3a70e49ffe3cd4c15`) disalin ke variabel `investigated_request_id` pada berkas `queries/incident-analysis.sql`:

```bash
nano queries/incident-analysis.sql
```

![Penyesuaian request ID pada queries/incident-analysis.sql](bab-6-pmb/assets-pmb/prak-21.png)

Kueri analisis insiden kemudian dijalankan terhadap basis data log terpusat pada layanan `log-db`:

```bash
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  --file=/dev/stdin < queries/incident-analysis.sql
```

Hasilnya menampilkan ringkasan *severity* pada `verification-worker` (`3` `WARN` dan `1` `ERROR`) serta lini masa tujuh event berurutan (`registration_submitted`, `http_request`, `verification_started`, tiga `verification_retry` pada attempt `1` hingga `3` berstatus `WARN`, dan `dependency_timeout` berstatus `ERROR` dengan `error_code` `VERIFY-TIMEOUT`).

![Hasil kueri rekonstruksi lini masa insiden](bab-6-pmb/assets-pmb/prak-22.png)

## 6.7 Pengujian Pipeline Log, Redaction, Buffering, dan Pengumpulan Bukti

### 6.7.1 Verifikasi Pipeline dan Unit Test Redaction / Request ID

Pemeriksaan menyeluruh terhadap kesehatan layanan, transaksi, log, dan pemeriksaan secret dilakukan melalui skrip:

```bash
./scripts/verify.sh
```

Keluaran menunjukkan keenam kontainer berjalan normal (termasuk `registration-api` yang kini berstatus `healthy`), `[PASS] Fluent Bit siap`, `[PASS] Portal PMB siap`, 7 pendaftaran, 1292 record log tersimpan, serta `[PASS] Service sehat, transaksi tersedia, log tersimpan, dan pemeriksaan secret bersih.`.

![Hasil verifikasi pipeline keseluruhan](bab-6-pmb/assets-pmb/prak-23.png)

Pengujian unit terkait mekanisme *redaction* dan validasi `request_id` dijalankan di dalam kontainer sementara `registration-api`:

```bash
docker compose run --rm --no-deps registration-api \
  python -m unittest discover -s tests -v
```

Ketiga pengujian pada `test_common.CommonTests` lulus (`Ran 3 tests ... OK`), menandakan field sensitif disamarkan dan `request_id` dikelola sesuai aturan.

![Hasil unit test redaction dan request ID](bab-6-pmb/assets-pmb/prak-24.png)

### 6.7.2 Pengujian Buffering Database Log

Ketahanan pengiriman log saat basis data log tidak tersedia diuji dengan mencatat jumlah record awal pada `logs.fluentbit` (`1667` record), menghentikan `log-db`, menjalankan transaksi baru melalui portal, memeriksa retry pada log Fluent Bit, lalu menyalakan kembali `log-db`.

```bash
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c "SELECT COUNT(*) AS total_records FROM logs.fluentbit;"
```

![Jumlah record awal sebelum log-db dihentikan](bab-6-pmb/assets-pmb/prak-25.png)

Layanan `log-db` dihentikan sementara menggunakan perintah:

```bash
docker compose stop log-db
```

![Menghentikan layanan log-db untuk uji buffering](bab-6-pmb/assets-pmb/prak-26.png)

Transaksi baru dikirim melalui portal saat `log-db` dihentikan dan tercatat pada alur pendaftaran.

![Transaksi baru saat log-db tidak aktif](bab-6-pmb/assets-pmb/prak-27.png)

Setelah memeriksa proses retry pengiriman log melalui `docker compose logs --tail 100 fluent-bit`, layanan `log-db` dijalankan kembali menggunakan perintah:

```bash
docker compose start log-db
```

![Menjalankan kembali layanan log-db](bab-6-pmb/assets-pmb/prak-28.png)

Pemeriksaan ulang jumlah record pada `logs.fluentbit` menunjukkan kenaikan menjadi `1817` record, yang membuktikan log yang di-buffer berhasil diteruskan kembali setelah basis data log aktif.

```bash
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c "SELECT COUNT(*) AS total_records FROM logs.fluentbit;"
```

![Jumlah record terbaru setelah log-db aktif kembali](bab-6-pmb/assets-pmb/prak-29.png)

### 6.7.3 Pengumpulan Bukti (`Evidence`)

Bukti hasil pengujian dikumpulkan ke direktori `reports/` melalui skrip:

```bash
./scripts/collect-evidence.sh
```

Keluaran menampilkan `[PASS] Evidence dibuat di direktori reports/. File .env tidak disertakan.` sehingga kredensial tetap aman.

![Eksekusi pengumpulan bukti praktikum](bab-6-pmb/assets-pmb/prak-30.png)

Isi direktori `reports/` diperiksa dengan `ls -a` dan memuat lima berkas bukti: `compose-ps.txt`, `config-sha256.txt`, `fluent-bit-metrics.json`, `incident-analysis.txt`, dan `registration-status.txt`.

![Daftar berkas bukti pada direktori reports](bab-6-pmb/assets-pmb/prak-31.png)

## 6.8 Pembersihan Layanan

Setelah seluruh pengujian selesai, kontainer dan jaringan yang tidak terpakai dibersihkan menggunakan perintah:

```bash
docker compose down --remove-orphans
```

Apabila diperlukan penghapusan menyeluruh termasuk volume persisten pada proyek Compose, dapat digunakan perintah:

```bash
docker compose down --volumes --remove-orphan
```

## 6.9 Kesimpulan

Berdasarkan implementasi dan pengujian pada Bab 6, arsitektur aplikasi PMB berbasis DevSecOps dengan pemisahan basis data aplikasi dan basis data log serta pengumpulan log terpusat melalui Fluent Bit telah berjalan sesuai kriteria pengujian berikut:

- `[PASS]` Login sintetis berhasil dan kegagalan dicatat tanpa mencantumkan password maupun cookie pada log.
- `[PASS]` Record pendaftaran terbentuk dengan `request_id` yang dapat dikorelasikan antara transaksi dan event log.
- `[PASS]` Pada skenario alur normal, status pendaftaran berhasil menjadi `VERIFIED`.
- `[PASS]` Pada skenario gangguan *timeout*, mekanisme *retry* berjalan tiga kali dan menghasilkan status `FAILED` dengan kode `VERIFY-TIMEOUT`.
- `[PASS]` Ketiga layanan aplikasi (`auth-service`, `registration-api`, dan `verification-worker`) mengirimkan log terstruktur ke tabel `logs.fluentbit`.
- `[PASS]` Transaksi baru kembali berhasil diproses hingga `VERIFIED` setelah mode insiden dikembalikan ke `none`.
- `[PASS]` Kueri pemeriksaan data sensitif menghasilkan nol temuan sehingga tidak ada kebocoran kredensial pada log.
