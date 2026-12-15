# BAB 7 — Implementasi Pemantauan Sumber Daya Sistem dan Kontainer Menggunakan Prometheus, cAdvisor, Node Exporter, dan Grafana

## 7.1 Persiapan Struktur Direktori Praktikum

Tahap awal praktikum dilakukan dengan menyiapkan hierarki direktori kerja untuk memisahkan berkas konfigurasi mesin pemantau (*monitoring engine*), aturan perekaman dan peringatan (*recording & alerting rules*), skenario pengujian unit aturan, penyediaan otomatis (*provisioning*) sumber data dan dasbor Grafana, skrip otomatisasi validasi, serta direktori penyimpanan laporan.

Perintah `mkdir -p` dengan ekspansi kurung kurawal (*brace expansion*) digunakan untuk membentuk seluruh subdirektori di dalam `~/docker-lab-github/bab-7` secara sekaligus, diikuti perintah `cd` untuk masuk ke direktori kerja dan `la -a` untuk memverifikasi struktur yang terbentuk.

```bash
mkdir -p bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd bab-7
la -a
```

![Struktur direktori kerja Bab 7](assets/bab-7/assets/prak-1.png)

## 7.2 Konfigurasi Variabel Lingkungan dan Perlindungan Berkas Sensitif

Untuk menjaga keamanan kredensial dan memisahkan parameter konfigurasi dari kode infrastruktur, dibuat berkas templat `.env.example` menggunakan editor `nano`.

```bash
nano .env.example
```

![Isi berkas .env.example](assets/bab-7/assets/prak-2.png)

Berkas `.env.example` mendefinisikan lima variabel lingkungan utama, yaitu akun administrator Grafana (`GRAFANA_ADMIN_USER=admin` dan `GRAFANA_ADMIN_PASSWORD=grafanaadmin123`), akun akses baca-saja (*read-only*) untuk integrasi basis data log (`GRAFANA_DB_USER=grafana_reader` dan `GRAFANA_DB_PASSWORD=grafanareaderpass123`), serta nama basis data PostgreSQL (`POSTGRES_DB=labdb`).

Selanjutnya, berkas konfigurasi aktif `.env` disalin dari templat dan dibatasi izin aksesnya menggunakan `chmod 600` agar hanya pemilik berkas yang dapat membaca maupun mengubah isinya. Untuk mencegah berkas kredensial `.env`, isi direktori `reports/*` (kecuali `.gitkeep`), dan berkas log `*.log` ikut terunggah ke repositori Git, aturan pengecualian ditambahkan ke dalam berkas `.gitignore`.

```bash
cp .env.example .env
chmod 600 .env
nano .gitignore
```

![Isi berkas .gitignore](assets/bab-7/assets/prak-3.png)

## 7.3 Konfigurasi Arsitektur Layanan Docker Compose

Arsitektur layanan pemantauan dirancang di dalam berkas `compose.yaml` dan divalidasi daftar layanannya menggunakan perintah `docker compose config --services`.

```bash
nano compose.yaml
docker compose config --services
```

![Daftar layanan utama pada compose.yaml](assets/bab-7/assets/prak-4.png)

Konfigurasi layanan pada `compose.yaml` mencakup empat komponen inti serta satu layanan profil pengujian beban:

* **node-exporter** (`prom/node-exporter:v1.12.1`): agen pengumpul metrik perangkat keras dan sistem operasi host (CPU, memori, sistem berkas, dan jaringan) yang mengekspos titik akhir metrik pada port `9100`.
* **cadvisor** (`ghcr.io/google/cadvisor:v0.60.5`): agen pemantau (*Container Advisor*) yang mengumpulkan metrik penggunaan sumber daya secara spesifik untuk setiap kontainer Docker yang berjalan pada host melalui port `8080`.
* **prometheus** (`prom/prometheus:v3.14.0`): server basis data deret waktu (*time-series database*) yang bertugas melakukan penarikan metrik (*scraping*) secara berkala dari target yang terdaftar, mengevaluasi aturan perekaman maupun peringatan, dan menyajikan antarmuka kueri PromQL pada port lokal `127.0.0.1:9090`.
* **grafana** (`grafana/grafana:13.1.4`): platform visualisasi dan observabilitas yang membaca konfigurasi *provisioning* secara otomatis, menggunakan volume persisten `grafana-data`, serta melayani antarmuka web pada port lokal `127.0.0.1:3000`.
* **load-generator** (profil `load`): kontainer opsional untuk membangkitkan beban komputasi sintetis dengan batas alokasi `0.5` core CPU guna menguji respons metrik dan pemicuan *alert*.

## 7.4 Konfigurasi Target Scraping dan Aturan Prometheus

### 7.4.1 Konfigurasi Utama Prometheus (`prometheus.yml`)

Pengaturan interval penarikan data, label eksternal, lokasi berkas aturan, dan daftar target pemantauan didefinisikan pada berkas `prometheus/prometheus.yml`.

```bash
nano prometheus/prometheus.yml
```

![Isi berkas prometheus/prometheus.yml](assets/bab-7/assets/prak-5.png)

Pada blok `global`, ditetapkan `scrape_interval: 15s`, `scrape_timeout: 10s`, dan `evaluation_interval: 15s`, disertai label global `environment: lab` dan `chapter: "7"`. Blok `rule_files` memuat dua berkas aturan di `/etc/prometheus/rules/`, sedangkan blok `scrape_configs` mendaftarkan tiga pekerjaan (*jobs*) pemantauan:

1. `prometheus` pada target `prometheus:9090` untuk memantau kesehatan internal server Prometheus.
2. `node-exporter` pada target `node-exporter:9100` untuk mengumpulkan metrik tingkat host.
3. `cadvisor` pada target `cadvisor:8080` untuk mengumpulkan metrik tingkat kontainer.

### 7.4.2 Konfigurasi Recording Rules (`recording-rules.yml`)

Untuk mempercepat eksekusi kueri dasbor yang kompleks, dibuat lima aturan pra-komputasi metrik (*recording rules*) di dalam grup `bab7-resource-recording` pada berkas `prometheus/rules/recording-rules.yml` dengan interval evaluasi `15s`.

```bash
nano prometheus/rules/recording-rules.yml
```

![Isi berkas prometheus/rules/recording-rules.yml](assets/bab-7/assets/prak-6.png)

Kelima metrik turunan yang dihasilkan meliputi:

* `instance:node_cpu_utilisation:ratio_rate5m`: menghitung rasio utilisasi CPU host rata-rata selama 5 menit dari komplemen mode `idle` (`1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))`).
* `instance:node_memory_utilisation:ratio`: menghitung rasio pemakaian memori host berdasarkan selisih `node_memory_MemAvailable_bytes` terhadap `node_memory_MemTotal_bytes`.
* `instance:node_filesystem_avail:ratio`: menghitung rasio ruang penyimpanan tersedia pada sistem berkas fisik dengan mengecualikan sistem berkas virtual (`fstype!~"tmpfs|overlay|squashfs|nsfs"`).
* `container:cpu_usage_cores:rate1m`: menghitung konsumsi inti CPU per detik untuk setiap kontainer aktif selama jendela 1 menit (`sum by (name) (rate(container_cpu_usage_seconds_total{name!=""}[1m]))`).
* `container:memory_working_set_bytes:sum`: menjumlahkan ukuran memori aktif (*working set*) untuk setiap kontainer yang memiliki nama (`name!=""`).

### 7.4.3 Konfigurasi Alerting Rules (`alert-rules.yml`)

Aturan deteksi anomali dan ambang batas peringatan didefinisikan di dalam grup `bab7-resource-alerts` pada berkas `prometheus/rules/alert-rules.yml`.

```bash
nano prometheus/rules/alert-rules.yml
```

![Isi berkas prometheus/rules/alert-rules.yml](assets/bab-7/assets/prak-7.png)

Lima aturan peringatan yang dikonfigurasi terdiri atas:

* **TargetDown**: aktif (`severity: warning`, `category: availability`) apabila metrik `up == 0` bertahan selama `1m`, menandakan target gagal di-*scrape*.
* **HostHighCPU**: aktif (`severity: warning`, `category: saturation`) apabila `instance:node_cpu_utilisation:ratio_rate5m > 0.90` selama `5m`.
* **HostLowAvailableMemory**: aktif (`severity: warning`, `category: saturation`) apabila `instance:node_memory_utilisation:ratio > 0.90` selama `5m`.
* **ContainerHighCPU**: aktif (`severity: info`, `category: saturation`) apabila rata-rata pemakaian CPU kontainer `container:cpu_usage_cores:rate1m > 0.30` selama `1m`.
* **PrometheusRuleEvaluationFailure**: aktif (`severity: warning`, `category: monitoring`) apabila terjadi kegagalan evaluasi aturan (`increase(prometheus_rule_evaluation_failures_total[5m]) > 0`) selama `1m`.

### 7.4.4 Konfigurasi Pengujian Unit Aturan (`rules.test.yml`)

Untuk memverifikasi logika pemicuan *alert* secara deterministik tanpa menunggu kondisi gangguan nyata pada server, disusun berkas pengujian unit `prometheus/tests/rules.test.yml`.

```bash
nano prometheus/tests/rules.test.yml
```

![Isi berkas prometheus/tests/rules.test.yml](assets/bab-7/assets/prak-8.png)

Berkas pengujian menyimulasikan deret waktu masukan `up{job="node-exporter",instance="node-exporter:9100"}` dengan nilai `'1 0 0 0'` pada interval `1m`, lalu memverifikasi bahwa pada waktu evaluasi `eval_time: 2m`, peringatan `TargetDown` berstatus aktif (*firing*) lengkap dengan label (`severity: warning`, `category: availability`) dan anotasi yang diharapkan.

## 7.5 Konfigurasi Provisioning Otomatis Grafana

### 7.5.1 Provisioning Sumber Data (`datasources.yml`)

Agar Grafana langsung terhubung ke sumber data metrik dan log saat pertama kali dijalankan tanpa konfigurasi manual melalui antarmuka web, dibuat berkas `grafana/provisioning/datasources/datasources.yml`.

```bash
nano grafana/provisioning/datasources/datasources.yml
```

![Isi berkas grafana/provisioning/datasources/datasources.yml](assets/bab-7/assets/prak-11.png)

Konfigurasi mendefinisikan dua sumber data utama (serta mekanisme pembersihan duplikasi melalui `deleteDatasources`):

1. **Prometheus Bab 7** (`uid: prometheus-bab7`): bertipe `prometheus` sebagai sumber data bawaan (`isDefault: true`) yang mengarah ke `http://prometheus:9090` dengan metode HTTP `POST` dan interval `15s`.
2. **PostgreSQL Logs Bab 6** (`uid: postgres-logs-bab6`): bertipe `postgres` yang mengarah ke `postgres-db:5432` untuk membaca basis data `${POSTGRES_DB}` menggunakan kredensial baca-saja `${GRAFANA_DB_USER}` dan `${GRAFANA_DB_PASSWORD}` dengan `sslmode: disable` dan versi PostgreSQL `1600`.

### 7.5.2 Provisioning Penyedia Dasbor (`provider.yml` dan `bab-7-overview.json`)

Konfigurasi pemuatan dasbor secara otomatis didefinisikan pada berkas `grafana/provisioning/dashboards/provider.yml`, sedangkan definisi panel visualisasi disimpan dalam format JSON pada `grafana/dashboards/bab-7-overview.json`.

```bash
nano grafana/provisioning/dashboards/provider.yml
```

![Isi berkas grafana/provisioning/dashboards/provider.yml](assets/bab-7/assets/prak-9.png)

Berkas `provider.yml` mendaftarkan penyedia bertipe `file` bernama `DevSecOps Lab` yang memindai direktori `/var/lib/grafana/dashboards` setiap `30` detik (`updateIntervalSeconds: 30`) dengan mode `allowUiUpdates: false` agar definisi dasbor tetap konsisten sesuai kode (*Dashboard as Code*).

```bash
nano grafana/dashboards/bab-7-overview.json
```

## 7.6 Pembuatan Skrip Otomatisasi Validasi dan Integrasi Log

Untuk mempermudah pemeriksaan kesehatan sistem serta integrasi lintas-layanan dengan studi kasus aplikasi Penerimaan Mahasiswa Baru (PMB) pada Bab 6, disusun dua skrip otomatisasi di dalam direktori `scripts/`:

* **`scripts/verify-stack.sh`**: memeriksa kesiapan titik akhir HTTP Prometheus (`/-/ready`) dan Grafana (`/api/health`), memastikan minimal tiga target berstatus `up`, menguji eksekusi kueri PromQL dasar serta *recording rules*, dan menjalankan validasi sintaks `promtool`.
* **`scripts/connect-bab6.sh`**: menghubungkan wadah Grafana Bab 7 dengan jaringan basis data PostgreSQL Bab 6 (studi kasus PMB) serta membuat peran khusus `grafana_reader` berhak akses *read-only* (`SELECT` pada skema `logs`) agar dasbor tidak memiliki hak administrator atas basis data.

```bash
nano scripts/verify-stack.sh
nano scripts/connect-bab6.sh
```

## 7.7 Validasi Sintaks dan Pengujian Unit Sebelum Aktivasi

Sebelum seluruh layanan dijalankan, dilakukan rangkaian pemeriksaan sintaks terhadap skrip shell, berkas Docker Compose, struktur JSON dasbor, konfigurasi Prometheus, serta pengujian unit aturan menggunakan `promtool`.

```bash
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh
bash -n scripts/verify-stack.sh
bash -n scripts/connect-bab6.sh
docker compose config --quiet
python3 -m json.tool \
  grafana/dashboards/bab-7-overview.json \
  >/dev/null
```

Validasi sintaks konfigurasi dan berkas aturan Prometheus dijalankan melalui kontainer sementara menggunakan entrypoint `/bin/promtool`:

```bash
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  check config /etc/prometheus/prometheus.yml
```

![Hasil validasi konfigurasi dan aturan menggunakan promtool check config](assets/bab-7/assets/prak-10.png)

Keluaran terminal menampilkan status `SUCCESS` untuk berkas utama `prometheus.yml`, `5 rules found` pada `recording-rules.yml`, dan `5 rules found` pada `alert-rules.yml`. Selanjutnya dijalankan pengujian unit terhadap skenario simulasi pada `rules.test.yml`:

```bash
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  test rules /etc/prometheus/tests/rules.test.yml
```

![Hasil pengujian unit aturan menggunakan promtool test rules](assets/bab-7/assets/prak-12.png)

Hasil `SUCCESS` mengonfirmasi bahwa ekspresi aturan dan logika waktu tunda (`for: 1m`) pada peringatan `TargetDown` bekerja sesuai spesifikasi.

## 7.8 Pengunduhan Image dan Aktivasi Stack Pemantauan

Setelah seluruh berkas tervalidasi, seluruh image kontainer yang dibutuhkan diunduh terlebih dahulu menggunakan `docker compose pull`, kemudian dijalankan di latar belakang dengan `docker compose up -d`.

```bash
docker compose pull
```

![Proses pengunduhan image Docker untuk stack monitoring](assets/bab-7/assets/prak-13.png)

```bash
docker compose up -d
docker compose ps
```

![Aktivasi layanan node-exporter, prometheus, cadvisor, dan grafana](assets/bab-7/assets/prak-14.png)

Keluaran menunjukkan keempat layanan (`pmb-lab-node-exporter-1`, `pmb-lab-prometheus-1`, `pmb-lab-cadvisor-1`, dan `pmb-lab-grafana-1`) beserta volume `pmb-lab_grafana-data` berhasil dibuat dan berstatus `Started`. Pemeriksaan otomatis menyeluruh kemudian dieksekusi menggunakan skrip `./scripts/verify-stack.sh`.

```bash
./scripts/verify-stack.sh
```

![Hasil verifikasi kesehatan stack pemantauan melalui verify-stack.sh](assets/bab-7/assets/prak-15.png)

Seluruh pemeriksaan menghasilkan status `[PASS]`, membuktikan bahwa titik akhir HTTP Prometheus dan Grafana aktif, ketiga target *scrape* berstatus `up`, dan seluruh kueri PromQL mengembalikan data metrik yang valid.

## 7.9 Eksplorasi Antarmuka Web dan Kueri PromQL Dasar

Antarmuka web Prometheus diakses melalui alamat `http://127.0.0.1:9090` (menggunakan penerusan port lokal), sedangkan antarmuka Grafana diakses melalui `http://127.0.0.1:3000`.

![Halaman utama antarmuka kueri Prometheus](assets/bab-7/assets/prak-16.png)

![Halaman masuk antarmuka web Grafana](assets/bab-7/assets/prak-17.png)

Pada halaman kueri Prometheus, dilakukan pengujian lima ekspresi PromQL untuk memverifikasi ketersediaan metrik dasar maupun metrik hasil *recording rules*:

1. **`up`**: memverifikasi status ketersediaan seluruh target pemantauan (`cadvisor:8080`, `node-exporter:9100`, dan `prometheus:9090`) yang semuanya bernilai `1`.

![Grafik hasil kueri PromQL up](assets/bab-7/assets/prak-18.png)

2. **`instance:node_cpu_utilisation:ratio_rate5m * 100`**: menampilkan persentase utilisasi CPU host dari `node-exporter:9100` yang berada di kisaran `3,3%` hingga `6,1%`.

![Grafik utilisasi CPU host dalam persentase](assets/bab-7/assets/prak-19.png)

3. **`instance:node_memory_utilisation:ratio * 100`**: menampilkan persentase pemakaian memori host yang berada di kisaran `61%` hingga `74%`.

![Grafik utilisasi memori host dalam persentase](assets/bab-7/assets/prak-20.png)

4. **`topk(5, container:cpu_usage_cores:rate1m)`**: menampilkan lima kontainer dengan konsumsi inti CPU tertinggi, termasuk layanan studi kasus PMB (`pmb-lab-app-db-1`, `pmb-lab-auth-service-1`) serta komponen pemantauan (`pmb-lab-cadvisor-1`, `pmb-lab-grafana-1`).

![Grafik lima kontainer dengan penggunaan CPU tertinggi](assets/bab-7/assets/prak-21.png)

5. **`topk(5, container:memory_working_set_bytes:sum)`**: menampilkan lima kontainer dengan konsumsi memori *working set* terbesar pada host.

![Grafik lima kontainer dengan penggunaan memori tertinggi](assets/bab-7/assets/prak-22.png)

## 7.10 Pengujian Beban Komputasi dan Pemicuan Alert

### 7.10.1 Pengujian Beban CPU Kontainer (`ContainerHighCPU`)

Untuk menguji deteksi saturasi CPU pada tingkat kontainer, dijalankan layanan `load-generator` menggunakan profil `load` yang dibatasi pada `0.5` core CPU.

```bash
docker compose --profile load up -d load-generator
```

![Aktivasi kontainer load-generator](assets/bab-7/assets/prak-23.png)

Pemantauan dilakukan selama lebih dari dua menit menggunakan kueri `container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}`. Grafik menunjukkan konsumsi CPU `pmb-lab-load-generator-1` melonjak hingga menyentuh batas maksimal alokasinya di angka `0.50` core.

```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
```

![Grafik lonjakan penggunaan CPU kontainer load-generator mencapai 0.5 core](assets/bab-7/assets/prak-24.png)

Karena pemakaian CPU melampaui ambang batas `0.30` core selama lebih dari `1m`, aturan `ContainerHighCPU` bertransisi dari status `pending` menjadi `firing`, sebagaimana terpantau pada kueri `ALERTS{alertname="ContainerHighCPU"}`.

```promql
ALERTS{alertname="ContainerHighCPU"}
```

![Grafik transisi status alert ContainerHighCPU dari pending ke firing](assets/bab-7/assets/prak-25.png)

Setelah bukti pengujian diperoleh, kontainer `load-generator` dihentikan dan dihapus dari sistem:

```bash
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

![Penghentian dan penghapusan kontainer load-generator](assets/bab-7/assets/prak-26.png)

### 7.10.2 Pengujian Negatif Kegagalan Target (`TargetDown`)

Pengujian negatif dilakukan dengan menghentikan layanan `node-exporter` secara sengaja untuk menyimulasikan kegagalan agen pemantau pada host.

```bash
docker compose stop node-exporter
```

![Penghentian layanan node-exporter untuk pengujian negatif](assets/bab-7/assets/prak-29.png)

Setelah menunggu lebih dari `75` detik (melewati satu siklus *scrape* `15s` ditambah durasi tunda aturan `for: 1m`), kueri `up{job="node-exporter"}` menunjukkan penurunan nilai dari `1` menjadi `0`, dan kueri `ALERTS{alertname="TargetDown",alertstate="firing"}` mengonfirmasi bahwa peringatan `TargetDown` berstatus aktif (*firing*).

```promql
up{job="node-exporter"}
```

![Grafik penurunan nilai metrik up menjadi 0 pada node-exporter](assets/bab-7/assets/prak-27.png)

```promql
ALERTS{alertname="TargetDown",alertstate="firing"}
```

![Grafik status firing untuk alert TargetDown](assets/bab-7/assets/prak-28.png)

Selanjutnya layanan `node-exporter` dijalankan kembali untuk memulihkan sistem. Dalam satu hingga dua siklus penarikan metrik berikutnya, nilai `up` kembali ke `1` dan status *alert* otomatis dinonaktifkan.

```bash
docker compose start node-exporter
```

![Pemulihan layanan node-exporter](assets/bab-7/assets/prak-30.png)

## 7.11 Verifikasi Dasbor Utama dan Integrasi Log Bab 6 pada Grafana

### 7.11.1 Verifikasi Dasbor Resource Monitoring

Pada antarmuka web Grafana, dibuka dasbor **DevSecOps Lab > Bab 7 — Resource Monitoring** yang telah dimuat secara otomatis melalui mekanisme *provisioning*. Dasbor menyajikan lima panel pemantauan waktu nyata, yaitu statistik **Jumlah Target Up** (`3`), grafik **Utilisasi CPU Host**, grafik **Utilisasi Memori Host**, grafik **Top 5 CPU Container**, serta grafik **Top 5 Memori Container**.

![Tampilan dasbor utama Bab 7 — Resource Monitoring pada Grafana](assets/bab-7/assets/prak-31.png)

### 7.11.2 Korelasi Data Log PostgreSQL Bab 6

Tahap akhir pengujian mengintegrasikan layanan Grafana Bab 7 dengan basis data log terpusat PostgreSQL dari Bab 6 (studi kasus layanan PMB) menggunakan skrip `./scripts/connect-bab6.sh`.

```bash
./scripts/connect-bab6.sh
```

![Eksekusi skrip connect-bab6.sh untuk membuat peran read-only dan menghubungkan PostgreSQL](assets/bab-7/assets/prak-32.png)

Keluaran skrip mengonfirmasi pembuatan peran basis data `grafana_reader`, pemberian hak akses `SELECT` secara terbatas pada skema `logs`, serta pemuatan ulang kontainer `pmb-lab-grafana-1`.

Selanjutnya, pada menu **Explore** di Grafana, dipilih sumber data **PostgreSQL Logs Bab 6** dan dijalankan kueri SQL untuk mengekstrak catatan log kontainer aplikasi PMB dari tabel `logs.fluentbit` berdasarkan rentang waktu dasbor (`$__timeFilter(time)`):

```sql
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

![Hasil eksplorasi log kontainer PMB dari PostgreSQL melalui Grafana Explore](assets/bab-7/assets/prak-33.png)

Hasil kueri menampilkan riwayat catatan log terstruktur dari layanan `pmb-lab-registration-api-1` dan `pmb-lab-auth-service-1` secara berdampingan di dalam platform observabilitas yang sama dengan metrik Prometheus.

## 7.12 Pembersihan Lingkungan Praktikum

Setelah seluruh rangkaian pengujian dan pengambilan bukti selesai, seluruh kontainer dan jaringan yang terkait dengan profil `load` maupun layanan inti dihentikan menggunakan perintah:

```bash
docker compose --profile load down --remove-orphans
```

Untuk menghapus seluruh sumber daya termasuk volume data persisten Grafana (`pmb-lab_grafana-data`), dijalankan perintah:

```bash
docker compose --profile load down --volumes --remove-orphans
```

## 7.13 Kesimpulan

Berdasarkan rangkaian implementasi dan pengujian pada Bab 7, sistem pemantauan dan observabilitas infrastruktur berbasis kontainer berhasil dibangun dan divalidasi dengan hasil sebagai berikut:

* Arsitektur pemantauan menggunakan **Prometheus**, **Node Exporter**, dan **cAdvisor** mampu mengumpulkan metrik kesehatan perangkat keras host maupun konsumsi sumber daya per kontainer secara berkala dan akurat.
* Penerapan *recording rules* dan *alerting rules* yang telah diverifikasi melalui pengujian unit `promtool test rules` terbukti efektif mendeteksi anomali saturasi CPU (`ContainerHighCPU`) maupun gangguan ketersediaan layanan (`TargetDown`) pada pengujian beban dan pengujian negatif.
* Pendekatan *Infrastructure/Dashboard as Code* melalui fitur *provisioning* Grafana memungkinkan penyediaan otomatis sumber data dan panel visualisasi secara konsisten tanpa konfigurasi manual.
* Integrasi lintas-bab antara metrik Prometheus (Bab 7) dan penyimpanan log terpusat PostgreSQL–Fluent Bit (Bab 6) dengan peran akses *read-only* (`grafana_reader`) memungkinkan proses korelasi metrik dan log dilakukan secara aman dalam satu antarmuka observabilitas terpadu.
