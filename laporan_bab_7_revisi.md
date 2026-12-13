# BAB 7 — Implementasi Pemantauan Sumber Daya Sistem dan Kontainer Menggunakan Prometheus, cAdvisor, Node Exporter, dan Grafana

## 7.1 Persiapan Struktur Direktori Praktikum

Tahap awal praktikum dimulai dengan menyiapkan hierarki direktori kerja yang terstruktur di dalam `~/docker-lab-github/bab-7`. Pemisahan direktori ini menerapkan prinsip pemisahan tanggung jawab (*separation of concerns*) antara konfigurasi mesin pengumpul metrik, definisi aturan evaluasi, skenario pengujian unit, konfigurasi penyediaan otomatis (*provisioning*) Grafana, skrip otomatisasi validasi, serta berkas laporan.

Perintah `mkdir -p` dengan ekspansi kurung kurawal (*brace expansion*) dijalankan untuk membentuk seluruh struktur direktori secara sekaligus, diikuti perintah `cd` untuk masuk ke dalam direktori `bab-7` dan `la -a` guna memverifikasi bahwa seluruh folder (`grafana`, `prometheus`, `reports`, dan `scripts`) telah berhasil dibuat dengan hak akses yang sesuai.

```
mkdir -p bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd bab-7
la -a

```

Adapun fungsi dari masing-masing direktori yang terbentuk adalah sebagai berikut:

* `prometheus/rules`: menyimpan berkas definisi aturan pra-komputasi metrik (*recording rules*) dan aturan deteksi peringatan (*alerting rules*).

* `prometheus/tests`: menyimpan berkas skenario pengujian unit (*unit testing*) berbasis simulasi deret waktu untuk memvalidasi logika peringatan sebelum diterapkan ke lingkungan aktif.

* `grafana/provisioning/datasources`: menyimpan berkas konfigurasi otomatis sumber data (*data sources*) yang akan dimuat saat kontainer Grafana pertama kali dijalankan.

* `grafana/provisioning/dashboards`: menyimpan konfigurasi penyedia (*provider*) yang menunjuk lokasi berkas definisi dasbor JSON.

* `grafana/dashboards`: menyimpan definisi panel dan tata letak dasbor Grafana dalam format JSON (*Dashboard as Code*).

* `scripts`: menyimpan skrip shell otomatisasi untuk pengujian kesehatan layanan (*health check*) serta integrasi lintas-layanan ke basis data log Bab 6.

* `reports`: direktori kerja khusus untuk menyimpan hasil ekspor atau laporan praktikum.

## 7.2 Konfigurasi Variabel Lingkungan dan Perlindungan Berkas Sensitif

Untuk mencegah kebocoran informasi kredensial pada repositori kode sumber (Git), seluruh parameter sensitif dipisahkan ke dalam berkas variabel lingkungan. Langkah pertama adalah membuat berkas templat `.env.example` menggunakan editor `nano` sebagai acuan struktur variabel tanpa mengekspos kata sandi produksi yang sebenarnya.

```
nano .env.example

```

Berkas `.env.example` mendefinisikan lima parameter konfigurasi utama:

* `GRAFANA_ADMIN_USER=admin` dan `GRAFANA_ADMIN_PASSWORD=grafanaadmin123`: kredensial akun administrator utama yang digunakan untuk masuk ke antarmuka web Grafana dan mengelola konfigurasi dasbor.

* `GRAFANA_DB_USER=grafana_reader` dan `GRAFANA_DB_PASSWORD=grafanareaderpass123`: kredensial pengguna basis data khusus dengan hak akses baca-saja (*read-only*) yang menerapkan prinsip hak akses paling minimal (*Principle of Least Privilege*) ketika Grafana melakukan kueri log ke PostgreSQL.

* `POSTGRES_DB=logdb`: nama basis data PostgreSQL target yang menampung catatan log terpusat dari praktikum Bab 6.

Selanjutnya, berkas konfigurasi aktif `.env` dibuat dengan menyalin templat `.env.example` menggunakan perintah `cp`, diikuti pengaturan izin berkas `chmod 600 .env` agar hanya pemilik berkas (`reusz`) yang memiliki izin baca dan tulis (`-rw-------`), sementara pengguna lain di sistem tidak dapat membacanya. Selain itu, berkas `.gitignore` dikonfigurasi untuk mengecualikan berkas `.env`, seluruh isi direktori `reports/*` (kecuali berkas penanda `.gitkeep`), serta berkas log sementara `*.log` agar tidak ikut terunggah ke repositori GitHub.

```
cp .env.example .env
chmod 600 .env
nano .gitignore

```

## 7.3 Konfigurasi Arsitektur Layanan Docker Compose

Arsitektur layanan pemantauan didefinisikan secara deklaratif di dalam berkas `compose.yaml`. Setelah penyusunan berkas selesai, perintah `docker compose config --services` dijalankan untuk memvalidasi struktur sintaks YAML serta memastikan seluruh layanan utama terdaftar dengan benar.

```
nano compose.yaml
docker compose config --services

```

Arsitektur pada `compose.yaml` mengorkestrasi empat layanan inti dan satu layanan pengujian beban opsional yang saling berkomunikasi melalui jaringan internal Docker:

1. **node-exporter** (`prom/node-exporter:v1.12.1`): agen pengumpul metrik perangkat keras dan sistem operasi pada mesin host (utilisasi CPU per mode, kapasitas dan penggunaan memori RAM, ruang penyimpanan sistem berkas, serta statistik antarmuka jaringan) yang mengekspos titik akhir HTTP `/metrics` pada port `9100`.

2. **cadvisor** (`ghcr.io/google/cadvisor:v0.60.5`): agen pemantau (*Container Advisor*) yang membaca informasi *cgroups* dan *namespace* kernel Linux untuk menyajikan metrik konsumsi CPU, memori *working set*, I/O disk, dan jaringan dari setiap kontainer Docker yang berjalan pada host melalui port `8080`.

3. **prometheus** (`prom/prometheus:v3.14.0`): komponen inti mesin pemantau dan basis data deret waktu (*Time-Series Database* / TSDB). Layanan ini secara periodik menarik (*scrape*) metrik dari target yang dikonfigurasi, mengevaluasi ekspresi PromQL pada berkas aturan, menyimpan riwayat data metrik, serta menyediakan antarmuka web kueri dan API pada antarmuka lokal `127.0.0.1:9090`.

4. **grafana** (`grafana/grafana:13.1.4`): platform visualisasi dan observabilitas yang membaca konfigurasi *provisioning* secara otomatis saat startup, menyimpan status dan metadata internal pada volume persisten `grafana-data`, serta melayani antarmuka pengguna melalui port lokal `127.0.0.1:3000`.

5. **load-generator** (profil `load`): kontainer utilitas berbasis profil opsional yang tidak ikut menyala pada perintah `docker compose up -d` standar. Layanan ini dikonfigurasi dengan batasan sumber daya `0.5` core CPU untuk membangkitkan beban komputasi terkendali saat pengujian pemicuan *alert*.

## 7.4 Konfigurasi Target Scraping dan Aturan Prometheus

### 7.4.1 Konfigurasi Utama Prometheus (`prometheus.yml`)

Perilaku penarikan metrik, pemberian label global, pemuatan berkas aturan, dan pendaftaran target didefinisikan di dalam berkas `prometheus/prometheus.yml`.

```
nano prometheus/prometheus.yml

```

Konfigurasi pada berkas tersebut terbagi menjadi tiga blok utama:

* **`global`**: menetapkan `scrape_interval: 15s` (frekuensi penarikan metrik setiap 15 detik), `scrape_timeout: 10s` (batas waktu tunggu respons setiap target), dan `evaluation_interval: 15s` (frekuensi evaluasi *recording* dan *alerting rules*). Selain itu, ditambahkan `external_labels` (`environment: lab` dan `chapter: "7"`) sebagai identitas global setiap deret waktu yang dikirim ke sistem eksternal.

* **`rule_files`**: menginstruksikan Prometheus untuk memuat dua berkas aturan di dalam direktori kontainer, yakni `/etc/prometheus/rules/recording-rules.yml` dan `/etc/prometheus/rules/alert-rules.yml`.

* **`scrape_configs`**: mendefinisikan tiga pekerjaan (*jobs*) pemantauan menggunakan resolusi DNS internal Docker:
  * `prometheus` (`targets: ['prometheus:9090']`): memantau kesehatan dan performa internal server Prometheus itu sendiri (*self-monitoring*).
  * `node-exporter` (`targets: ['node-exporter:9100']`): mengumpulkan metrik kesehatan perangkat keras dan kernel host.
  * `cadvisor` (`targets: ['cadvisor:8080']`): mengumpulkan metrik konsumsi sumber daya seluruh kontainer Docker yang aktif.

### 7.4.2 Konfigurasi Recording Rules (`recording-rules.yml`)

*Recording rules* digunakan untuk melakukan pra-komputasi ekspresi PromQL yang kompleks secara berkala dan menyimpan hasilnya sebagai deret waktu baru. Pendekatan ini mempercepat waktu muat dasbor Grafana dan mengurangi beban komputasi berulang saat kueri dijalankan secara bersamaan. Konfigurasi ini ditulis pada `prometheus/rules/recording-rules.yml` di dalam grup `bab7-resource-recording` dengan interval `15s`.

```
nano prometheus/rules/recording-rules.yml

```

Lima aturan perekaman yang dikonfigurasi memiliki rincian perhitungan sebagai berikut:

1. **`instance:node_cpu_utilisation:ratio_rate5m`**:
   Menghitung rasio pemakaian CPU host rata-rata selama jendela waktu 5 menit (`[5m]`) berdasarkan laju perubahan (`rate`) penghitung waktu CPU dalam mode `idle`. Nilai komplemen (`1 - avg by (instance) (...)`) menghasilkan rasio CPU yang aktif digunakan dalam rentang `0.0` hingga `1.0`.

2. **`instance:node_memory_utilisation:ratio`**:
   Menghitung rasio memori RAM yang terpakai pada host menggunakan formula $1 - \frac{\text{MemAvailable}}{\text{MemTotal}}$, yang secara akurat memperhitungkan memori *cache* dan *buffer* yang masih dapat diklaim kembali oleh sistem operasi.

3. **`instance:node_filesystem_avail:ratio`**:
   Menghitung rasio sisa kapasitas penyimpanan yang tersedia (`node_filesystem_avail_bytes / node_filesystem_size_bytes`) khusus untuk partisi penyimpanan fisik dengan mengecualikan tipe sistem berkas virtual maupun sementara melalui ekspresi regex `fstype!~"tmpfs|overlay|squashfs|nsfs"`.

4. **`container:cpu_usage_cores:rate1m`**:
   Menghitung rata-rata konsumsi inti (*core*) CPU per detik untuk setiap kontainer yang memiliki nama (`name!=""`) dalam jendela waktu 1 menit (`[1m]`) menggunakan fungsi `sum by (name) (rate(container_cpu_usage_seconds_total{name!=""}[1m]))`.

5. **`container:memory_working_set_bytes:sum`**:
   Menjumlahkan ukuran memori aktif (*working set*) dalam satuan byte untuk masing-masing kontainer (`sum by (name) (container_memory_working_set_bytes{name!=""})`), yang menjadi indikator utama apakah sebuah kontainer mendekati batas *Out-Of-Memory* (OOM).

### 7.4.3 Konfigurasi Alerting Rules (`alert-rules.yml`)

Aturan peringatan (*alerting rules*) bertugas mengevaluasi kondisi ambang batas anomali secara berkelanjutan dan mengubah status peringatan dari `inactive` menjadi `pending` (saat kondisi terpenuhi tetapi belum melewati durasi `for`) hingga `firing` (saat kondisi bertahan melewati durasi `for`). Definisi aturan disimpan di dalam `prometheus/rules/alert-rules.yml` pada grup `bab7-resource-alerts`.

```
nano prometheus/rules/alert-rules.yml

```

Lima aturan peringatan yang didefinisikan meliputi:

1. **`TargetDown`** (`severity: warning`, `category: availability`):
   Memantau ekspresi `up == 0` selama `for: 1m`. Apabila salah satu target *scrape* tidak merespons selama minimal satu menit berturut-turut, peringatan akan aktif dengan menyertakan informasi dinamis `{{ $labels.instance }}` dan `{{ $labels.job }}` pada bagian anotasi.

2. **`HostHighCPU`** (`severity: warning`, `category: saturation`):
   Memanfaatkan metrik hasil *recording rule* `instance:node_cpu_utilisation:ratio_rate5m > 0.90` dengan durasi `for: 5m`. Peringatan aktif jika beban rata-rata CPU host melampaui `90%` selama 5 menit, dilengkapi format tampilan persentase menggunakan fungsi template `humanizePercentage`.

3. **`HostLowAvailableMemory`** (`severity: warning`, `category: saturation`):
   Memantau kondisi `instance:node_memory_utilisation:ratio > 0.90` selama `for: 5m` untuk mendeteksi saturasi memori RAM host di atas `90%`.

4. **`ContainerHighCPU`** (`severity: info`, `category: saturation`):
   Memantau metrik `container:cpu_usage_cores:rate1m > 0.30` selama `for: 1m`. Peringatan berlevel informasi ini akan aktif apabila terdapat kontainer yang mengonsumsi rata-rata lebih dari `0.30` core CPU selama satu menit penuh.

5. **`PrometheusRuleEvaluationFailure`** (`severity: warning`, `category: monitoring`):
   Berfungsi sebagai mekanisme pemantauan mandiri (*meta-monitoring*) dengan memeriksa `increase(prometheus_rule_evaluation_failures_total[5m]) > 0` selama `for: 1m` guna mendeteksi apabila terdapat ekspresi PromQL pada aturan yang gagal dievaluasi oleh mesin Prometheus.

### 7.4.4 Konfigurasi Pengujian Unit Aturan (`rules.test.yml`)

Sebelum aturan peringatan diterapkan pada sistem aktif, kebenaran logika ekspresi dan durasi tunda (`for`) divalidasi secara deterministik menggunakan fitur pengujian unit bawaan Prometheus di dalam berkas `prometheus/tests/rules.test.yml`.

```
nano prometheus/tests/rules.test.yml

```

Pada berkas pengujian tersebut, dimuat berkas `/etc/prometheus/rules/alert-rules.yml` dengan `evaluation_interval: 1m`. Bagian `tests` menyimulasikan deret waktu masukan `up{job="node-exporter",instance="node-exporter:9100"}` dengan rangkaian nilai `'1 0 0 0'` pada interval `1m` (menit ke-0 bernilai `1`, sedangkan menit ke-1, ke-2, dan ke-3 bernilai `0`). Pada titik evaluasi `eval_time: 2m`, skenario menguji bahwa peringatan `TargetDown` harus sudah berstatus aktif (*firing*) dengan label (`job`, `instance`, `severity: warning`, `category: availability`) serta teks `summary` dan `description` yang persis sesuai dengan definisi aturan.

## 7.5 Konfigurasi Provisioning Otomatis Grafana

### 7.5.1 Provisioning Sumber Data (`datasources.yml`)

Untuk menerapkan praktik *Infrastructure as Code* (IaC) pada lapisan visualisasi, pendaftaran sumber data Grafana diotomatisasi melalui berkas `grafana/provisioning/datasources/datasources.yml` sehingga tidak memerlukan konfigurasi manual melalui antarmuka web setelah kontainer dibuat ulang.

```
nano grafana/provisioning/datasources/datasources.yml

```

Berkas konfigurasi ini terlebih dahulu membersihkan entri lama melalui blok `deleteDatasources` untuk mencegah konflik UID, lalu mendaftarkan dua sumber data utama pada blok `datasources`:

1. **Prometheus Bab 7** (`uid: prometheus-bab7`):
   Dikonfigurasi dengan `type: prometheus`, `access: proxy` (permintaan diteruskan melalui backend server Grafana), `url: http://prometheus:9090`, dan ditetapkan sebagai sumber data utama (`isDefault: true`). Parameter `editable: false` mencegah perubahan tidak terstruktur melalui antarmuka web, sementara `httpMethod: POST` dan `timeInterval: 15s` diselaraskan dengan interval *scrape* Prometheus.

2. **PostgreSQL Logs Bab 6** (`uid: postgres-logs-bab6`):
   Dikonfigurasi dengan `type: postgres` dan `url: postgres-db:5432` untuk membaca data log terpusat pada basis data `${POSTGRES_DB}` (`logdb`). Autentikasi memanfaatkan injeksi variabel lingkungan `${GRAFANA_DB_USER}` dan `${GRAFANA_DB_PASSWORD}` (pada blok `secureJsonData`), serta mengatur `sslmode: disable`, `postgresVersion: 1600` (PostgreSQL 16), dan `timescaledb: false`.

### 7.5.2 Provisioning Penyedia Dasbor (`provider.yml` dan `bab-7-overview.json`)

Konfigurasi pemuatan dasbor otomatis didefinisikan pada berkas `grafana/provisioning/dashboards/provider.yml`, sedangkan struktur visualisasi panel dasbor disimpan pada berkas `grafana/dashboards/bab-7-overview.json`.

```
nano grafana/provisioning/dashboards/provider.yml

```

Berkas `provider.yml` mendefinisikan penyedia bernama `DevSecOps Lab` bertipe `file` yang menempatkan dasbor ke dalam folder `DevSecOps Lab` di antarmuka Grafana. Grafana dikonfigurasi untuk memindai direktori `/var/lib/grafana/dashboards` setiap `30` detik (`updateIntervalSeconds: 30`) dengan opsi `allowUiUpdates: false` agar definisi dasbor JSON di repositori selalu menjadi satu-satunya sumber kebenaran (*Single Source of Truth*).

```
nano grafana/dashboards/bab-7-overview.json

```

## 7.6 Pembuatan Skrip Otomatisasi Validasi dan Integrasi Log

Untuk menjamin keandalan operasional serta memfasilitasi korelasi data observabilitas dengan studi kasus aplikasi Penerimaan Mahasiswa Baru (PMB) pada Bab 6, disusun dua skrip otomatisasi di dalam direktori `scripts/`:

* **`scripts/verify-stack.sh`**: skrip pengujian menyeluruh pasca-aktivasi yang memvalidasi kesiapan API Prometheus (`http://127.0.0.1:9090/-/ready`) dan Grafana (`http://127.0.0.1:3000/api/health`), memastikan minimal tiga target pemantauan berstatus `up`, menguji eksekusi kueri PromQL dasar maupun hasil *recording rules*, serta menjalankan validasi sintaks `promtool`.

* **`scripts/connect-bab6.sh`**: skrip integrasi lintas-layanan yang menghubungkan kontainer Grafana Bab 7 dengan jaringan dan kontainer basis data PostgreSQL Bab 6 (`logdb`). Skrip ini mengeksekusi perintah SQL untuk membuat *role* database khusus `grafana_reader` dengan hak akses terbatas hanya untuk membaca (`CONNECT` pada `logdb`, `USAGE` pada skema `logs`, serta `SELECT` pada seluruh tabel di skema `logs`) tanpa memberikan hak administratif atau modifikasi data.

```
nano scripts/verify-stack.sh
nano scripts/connect-bab6.sh

```

## 7.7 Validasi Sintaks dan Pengujian Unit Sebelum Aktivasi

Sebelum menjalankan layanan di latar belakang, dilakukan rangkaian validasi statis dan pengujian unit untuk memastikan tidak ada kesalahan sintaks maupun logika pada seluruh berkas konfigurasi:

```
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh
bash -n scripts/verify-stack.sh
bash -n scripts/connect-bab6.sh
docker compose config --quiet
python3 -m json.tool \
  grafana/dashboards/bab-7-overview.json \
  >/dev/null

```

Perintah `chmod +x` memberikan izin eksekusi pada kedua skrip shell, diikuti pemeriksaan sintaks tanpa eksekusi (`bash -n`), validasi skema `docker compose config --quiet`, serta pemastian validitas format JSON pada `bab-7-overview.json` menggunakan modul `json.tool` milik Python.

Selanjutnya, validasi sintaks berkas konfigurasi Prometheus beserta seluruh aturan di dalamnya dijalankan menggunakan utilitas `promtool` melalui kontainer sementara (`--rm --no-deps`):

```
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  check config /etc/prometheus/prometheus.yml

```

Keluaran pada terminal menampilkan pesan `SUCCESS: 2 rule files found`, `SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax`, serta mengonfirmasi bahwa masing-masing berkas `recording-rules.yml` dan `alert-rules.yml` memuat `5 rules found` yang valid.

Pengujian dilanjutkan dengan menjalankan skenario pengujian unit `rules.test.yml` menggunakan perintah `promtool test rules`:

```
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  test rules /etc/prometheus/tests/rules.test.yml

```

Keluaran `SUCCESS` membuktikan bahwa aturan `TargetDown` berhasil dipicu tepat pada menit evaluasi ke-2 (`eval_time: 2m`) dengan seluruh label dan anotasi yang diharapkan.

## 7.8 Pengunduhan Image dan Aktivasi Stack Pemantauan

Setelah seluruh konfigurasi tervalidasi, seluruh image kontainer yang ditentukan di dalam `compose.yaml` diunduh terlebih dahulu menggunakan perintah `docker compose pull` untuk memastikan versi image yang digunakan konsisten (`node-exporter:v1.12.1`, `prometheus:v3.14.0`, `cadvisor:v0.60.5`, dan `grafana:13.1.4`).

```
docker compose pull

```

Selanjutnya, seluruh layanan inti dijalankan di latar belakang menggunakan `docker compose up -d`, diikuti pemeriksaan status operasional kontainer melalui `docker compose ps`.

```
docker compose up -d
docker compose ps

```

Keluaran terminal mengonfirmasi terbentuknya volume persisten `pmb-lab_grafana-data` serta aktivasi keempat kontainer (`pmb-lab-node-exporter-1`, `pmb-lab-prometheus-1`, `pmb-lab-cadvisor-1`, dan `pmb-lab-grafana-1`) dengan status `Started`. Untuk memverifikasi kesehatan fungsional seluruh pipeline pemantauan, dijalankan skrip `./scripts/verify-stack.sh`.

```
./scripts/verify-stack.sh

```

Seluruh baris pemeriksaan menghasilkan status `[PASS]`, yang menandakan titik akhir kesehatan Prometheus dan Grafana merespons normal, minimal tiga target berhasil di-*scrape* dengan status `up`, serta seluruh kueri PromQL mengembalikan nilai metrik yang valid.

## 7.9 Eksplorasi Antarmuka Web dan Kueri PromQL Dasar

Antarmuka web Prometheus diakses melalui peramban pada alamat `http://127.0.0.1:9090`, sedangkan antarmuka web Grafana diakses melalui `http://127.0.0.1:3000` dengan masuk menggunakan kredensial `GRAFANA_ADMIN_USER` dan `GRAFANA_ADMIN_PASSWORD` yang tersimpan pada berkas `.env`.

Pada halaman **Query** di antarmuka web Prometheus, dijalankan lima ekspresi PromQL untuk memverifikasi akurasi data metrik yang dikumpulkan secara waktu nyata:

1. **`up`**:
   Menampilkan status ketersediaan seluruh target yang dipantau (`cadvisor:8080`, `node-exporter:9100`, dan `prometheus:9090`). Ketiga deret waktu berada pada garis konstan bernilai `1.00`, menandakan proses *scraping* berjalan lancar tanpa kegagalan koneksi.

2. **`instance:node_cpu_utilisation:ratio_rate5m * 100`**:
   Mengalikan rasio utilisasi CPU hasil *recording rule* dengan `100` untuk memperoleh persentase pemakaian CPU host. Grafik menunjukkan beban dasar CPU host berada stabil di kisaran `3,35%` hingga `3,50%` sebelum mengalami peningkatan aktivitas hingga menyentuh puncak sekitar `6,13%`.

3. **`instance:node_memory_utilisation:ratio * 100`**:
   Menampilkan persentase pemakaian memori RAM pada mesin host (`node-exporter:9100`) yang berfluktuasi di rentang `69%` hingga `74,4%`, kemudian turun ke kisaran `61%–64%` setelah sistem melepaskan alokasi memori sementara.

4. **`topk(5, container:cpu_usage_cores:rate1m)`**:
   Menyaring lima kontainer dengan konsumsi inti CPU tertinggi pada host. Terlihat bahwa kontainer pemantauan `pmb-lab-cadvisor-1` mengonsumsi sekitar `0,050–0,065` core, diikuti layanan aplikasi studi kasus PMB (`pmb-lab-auth-service-1` di kisaran `0,035–0,045` core dan `pmb-lab-app-db-1` di kisaran `0,013` core) serta `pmb-lab-grafana-1` di sekitar `0,010` core.

5. **`topk(5, container:memory_working_set_bytes:sum)`**:
   Menampilkan lima kontainer dengan konsumsi memori *working set* terbesar pada host, di mana layanan utama berada pada rentang `60 MB` hingga `240 MB`.

## 7.10 Pengujian Beban Komputasi dan Pemicuan Alert

### 7.10.1 Pengujian Beban CPU Kontainer (`ContainerHighCPU`)

Untuk menguji respons metrik cAdvisor dan mekanisme pemicuan peringatan saturasi sumber daya secara langsung, dijalankan layanan simulasi beban `load-generator` menggunakan profil `load` yang dibatasi maksimal `0.5` core CPU.

```
docker compose --profile load up -d load-generator

```

Setelah layanan berjalan, dilakukan pengamatan pada antarmuka Prometheus selama lebih dari dua menit menggunakan kueri `container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}`. Grafik deret waktu memperlihatkan lonjakan konsumsi CPU kontainer `pmb-lab-load-generator-1` dari `0.26` core hingga tertahan tepat di batas alokasi maksimalnya sebesar `0.50` core.

```
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}

```

Karena konsumsi CPU `pmb-lab-load-generator-1` (`0.50` core) melampaui ambang batas `0.30` core pada aturan `ContainerHighCPU` selama lebih dari `1m`, evaluasi kueri `ALERTS{alertname="ContainerHighCPU"}` memperlihatkan transisi status peringatan dari `alertstate="pending"` (garis biru selama satu menit pertama) menjadi `alertstate="firing"` (garis hijau pada menit-menit berikutnya).

```
ALERTS{alertname="ContainerHighCPU"}

```

Setelah bukti grafik diperoleh, kontainer `load-generator` dihentikan dan dihapus agar tidak membebani sumber daya host secara berkepanjangan:

```
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator

```

### 7.10.2 Pengujian Negatif Kegagalan Target (`TargetDown`)

Pengujian negatif (*negative testing*) dilakukan untuk memvalidasi keandalan deteksi kegagalan komponen pemantauan dengan cara menghentikan kontainer `node-exporter` secara sengaja.

```
docker compose stop node-exporter

```

Setelah menunggu lebih dari `75` detik (mencakup jeda deteksi gagal *scrape* selama `15s` ditambah durasi tunda aturan `for: 1m`), eksekusi kueri `up{job="node-exporter"}` menunjukkan garis metrik turun drastis dari `1.00` menjadi `0.00`.

```
up{job="node-exporter"}

```

Bersamaan dengan turunnya nilai metrik `up`, evaluasi kueri `ALERTS{alertname="TargetDown",alertstate="firing"}` mengonfirmasi bahwa peringatan `TargetDown` berstatus aktif (`1.00`) dengan label `instance="node-exporter:9100"`, `job="node-exporter"`, `category="availability"`, dan `severity="warning"`.

```
ALERTS{alertname="TargetDown",alertstate="firing"}

```

Selanjutnya, layanan `node-exporter` dijalankan kembali untuk menguji pemulihan otomatis sistem (*self-recovery*). Dalam satu hingga dua siklus penarikan metrik (`15s–30s`), nilai `up` kembali menjadi `1` dan peringatan `TargetDown` otomatis dinonaktifkan oleh Prometheus.

```
docker compose start node-exporter

```

## 7.11 Verifikasi Dasbor Utama dan Integrasi Log Bab 6 pada Grafana

### 7.11.1 Verifikasi Dasbor Resource Monitoring

Pada antarmuka web Grafana, dibuka dasbor **Dashboards > DevSecOps Lab > Bab 7 — Resource Monitoring** yang dimuat secara otomatis oleh mekanisme *provisioning*. Dasbor menampilkan lima panel observabilitas secara terpadu:

* **Jumlah Target Up**: panel statistik yang menampilkan angka `3`, mengonfirmasi seluruh agen pemantau aktif.

* **Utilisasi CPU Host**: grafik garis persentase beban CPU mesin host secara waktu nyata.

* **Utilisasi Memori Host**: grafik garis persentase penggunaan memori RAM mesin host.

* **Top 5 CPU Container**: grafik perbandingan konsumsi inti CPU dari lima kontainer teratas beserta legenda nama kontainer (`pmb-lab-app-db-1`, `pmb-lab-auth-service-1`, `pmb-lab-cadvisor-1`, dan lainnya).

* **Top 5 Memori Container**: grafik penggunaan memori aktif (*working set*) dalam satuan MiB untuk lima kontainer teratas.

### 7.11.2 Korelasi Data Log PostgreSQL Bab 6

Tahap akhir praktikum mengintegrasikan layanan Grafana pada Bab 7 dengan basis data log terpusat PostgreSQL (`logdb`) dari Bab 6 menggunakan skrip `./scripts/connect-bab6.sh`.

```
./scripts/connect-bab6.sh

```

Keluaran terminal menampilkan keberhasilan eksekusi perintah SQL (`CREATE ROLE`, `ALTER ROLE`, `GRANT`, dan `ALTER DEFAULT PRIVILEGES`) untuk membuat pengguna baca-saja `grafana_reader` pada basis data `logdb`, diikuti proses muat ulang kontainer `pmb-lab-grafana-1` dan konfirmasi `[PASS] PostgreSQL Bab 6 terhubung dengan role read-only`.

Selanjutnya, pada menu **Explore** di antarmuka Grafana, dipilih sumber data **PostgreSQL Logs Bab 6** dan dijalankan kueri SQL untuk mengekstrak kolom waktu (`time`), `tag`, nama kontainer tanpa karakter garis miring awal (`replace(data ->> 'container_name', '/', '')`), sumber aliran (`source`), serta isi pesan log (`log_message`) dari tabel `logs.fluentbit` dengan filter rentang waktu aktif dasbor (`$__timeFilter(time)`):

```
SELECT
    time AS "time",
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE $__timeFilter(time)
ORDER BY time DESC
LIMIT 200;

```

Hasil eksekusi menampilkan tabel berisi 200 catatan log terbaru dari layanan aplikasi PMB (`pmb-lab-registration-api-1` dan `pmb-lab-auth-service-1`) langsung di dalam antarmuka Grafana, sehingga memudahkan korelasi antara lonjakan metrik infrastruktur dan pesan log aplikasi.

## 7.12 Pembersihan Lingkungan Praktikum

Setelah seluruh rangkaian pengujian dan pengambilan bukti selesai dilaksanakan, seluruh kontainer yang berjalan (termasuk layanan pada profil `load`) beserta jaringan internalnya dihentikan menggunakan perintah:

```
docker compose --profile load down --remove-orphans

```

Apabila diperlukan penghapusan lingkungan secara menyeluruh termasuk volume penyimpanan persisten Grafana (`pmb-lab_grafana-data`), dapat dijalankan perintah:

```
docker compose --profile load down --volumes --remove-orphans

```

## 7.13 Kesimpulan

Berdasarkan seluruh tahapan perancangan, implementasi, dan pengujian pada Bab 7, sistem observabilitas infrastruktur dan kontainer berhasil dibangun dengan pencapaian sebagai berikut:

* Kombinasi **Prometheus**, **Node Exporter**, dan **cAdvisor** menyediakan visibilitas metrik secara menyeluruh mulai dari tingkat perangkat keras host hingga konsumsi sumber daya spesifik per kontainer Docker.

* Penerapan *recording rules* mengoptimalkan performa kueri analitik pada dasbor, sedangkan *alerting rules* yang telah teruji secara deterministik melalui `promtool test rules` terbukti akurat dalam mendeteksi kondisi saturasi CPU (`ContainerHighCPU`) maupun kegagalan target pemantauan (`TargetDown`).

* Mekanisme *provisioning* otomatis pada Grafana memungkinkan penyediaan sumber data dan dasbor visualisasi secara konsisten berbasis kode (*Dashboard as Code*).

* Integrasi lintas-bab antara metrik Prometheus (Bab 7) dan basis data log terpusat PostgreSQL `logdb` (Bab 6) menggunakan peran akses *read-only* (`grafana_reader`) mewujudkan platform observabilitas terpadu yang aman untuk menganalisis metrik dan log secara bersamaan.