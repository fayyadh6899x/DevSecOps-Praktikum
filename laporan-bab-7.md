# BAB 7 — Observabilitas dan Pemantauan Resource Menggunakan Prometheus, Grafana, Node Exporter, dan cAdvisor

## 7.1 Inisialisasi Struktur Direktori Proyek

Tahap pertama praktikum adalah membangun hierarki direktori kerja yang terstruktur di dalam `~/docker-lab-github/bab-7` menggunakan ekspansi kurung kurawal (*brace expansion*) pada perintah `mkdir -p`. Struktur ini memisahkan berkas konfigurasi dan artefak secara modular ke dalam empat komponen utama:

* **`prometheus/`**: berisi konfigurasi utama Prometheus, subdirektori `rules/` untuk aturan perekaman (*recording rules*) serta peringatan (*alerting rules*), dan subdirektori `tests/` untuk pengujian unit aturan PromQL.
* **`grafana/`**: menyimpan berkas deklaratif *provisioning* otomatis (`provisioning/datasources` dan `provisioning/dashboards`) serta definisi dasbor JSON (`dashboards/`).
* **`scripts/`**: menampung skrip otomasi Bash untuk verifikasi kesehatan *stack* dan integrasi basis data lintas bab.
* **`reports/`**: direktori keluaran laporan pemeriksaan yang diabaikan oleh sistem kontrol versi Git.

```bash
mkdir -p bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd bab-7
la -a
```

![Inisialisasi struktur direktori bab-7](assets/bab-7/assets/prak-1.png)

## 7.2 Konfigurasi Manajemen Kredensial (`.env`) dan `.gitignore`

Untuk menerapkan praktik keamanan DevSecOps dalam pengelolaan rahasia (*secrets management*), kredensial tidak ditulis secara *hardcoded* di dalam berkas orkestrasi. Dibuat berkas templat `.env.example` yang mendefinisikan kredensial administrator Grafana (`GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`) serta kredensial akun khusus pembaca log PostgreSQL (`GRAFANA_DB_USER`, `GRAFANA_DB_PASSWORD`, `POSTGRES_DB`).

```bash
nano .env.example
```

```env
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=grafanaadmin123
GRAFANA_DB_USER=grafana_reader
GRAFANA_DB_PASSWORD=grafanareaderpass123
POSTGRES_DB=labdb
```

![Pembuatan berkas templat .env.example](assets/bab-7/assets/prak-2.png)

Berkas templat tersebut kemudian disalin menjadi `.env` dan dibatasi izin aksesnya menjadi `600` (`rw-------`) melalui `chmod 600 .env` sehingga hanya pemilik berkas yang dapat membaca maupun mengubahnya. Selain itu, berkas `.gitignore` dikonfigurasi untuk mencegah kebocoran berkas sensitif `.env`, isi direktori `reports/*` (kecuali `.gitkeep`), dan berkas log `*.log` ke dalam repositori Git.

```bash
cp .env.example .env
chmod 600 .env
nano .gitignore
```

```gitignore
.env
reports/*
!reports/.gitkeep
*.log
```

![Konfigurasi berkas .gitignore untuk keamanan repositori](assets/bab-7/assets/prak-3.png)

## 7.3 Orkestrasi Stack Pemantauan (`compose.yaml`)

Arsitektur pemantauan didefinisikan secara deklaratif di dalam `compose.yaml` dengan lima layanan (*services*) yang saling terhubung melalui jaringan internal terisolasi `bab7-monitoring-net` (*bridge driver*):

1. **`prometheus` (`prom/prometheus:v3.14.0`)**: mesin basis data deret waktu (*Time-Series Database* / TSDB) dengan retensi penyimpanan data selama 7 hari (`--storage.tsdb.retention.time=7d`). Port `9090` hanya diikat ke antarmuka *loopback* (`127.0.0.1:9090:9090`) demi keamanan, serta menerapkan *hardening* `no-new-privileges:true`.
2. **`grafana` (`grafana/grafana:13.1.4`)**: platform visualisasi metrik dan log pada `127.0.0.1:3000:3000`. Pendaftaran pengguna mandiri (`GF_USERS_ALLOW_SIGN_UP`) dan akses anonim (`GF_AUTH_ANONYMOUS_ENABLED`) dinonaktifkan. Konfigurasi *datasource* dan dasbor dipasang secara *read-only* (`:ro`) melalui mekanisme *provisioning*.
3. **`node-exporter` (`prom/node-exporter:v1.12.1`)**: agen pengumpul metrik perangkat keras dan sistem operasi *host* (CPU, memori, disk, jaringan). Kontainer ini berjalan dalam mode `read_only: true`, menggunakan namespace PID *host* (`pid: host`), dan me-*mount* sistem berkas akar *host* secara *read-only* (`/:/host:ro,rslave`) dengan mengecualikan sistem berkas virtual/kontainer sementara.
4. **`cadvisor` (`ghcr.io/google/cadvisor:v0.60.5`)**: *Container Advisor* yang menganalisis dan mengekspor penggunaan sumber daya serta karakteristik kinerja setiap kontainer Docker yang berjalan pada *host*.
5. **`load-generator` (`alpine:3.20`)**: layanan simulasi beban CPU tinggi (*infinite loop*) yang dibatasi maksimal `0.50` core CPU dan `64m` memori. Layanan ini ditempatkan di bawah profil `load` (`profiles: ["load"]`) sehingga tidak ikut menyala secara baku saat `docker compose up -d` dijalankan.

```bash
nano compose.yaml
```

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.14.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=7d
      - --web.console.libraries=/usr/share/prometheus/console_libraries
      - --web.console.templates=/usr/share/prometheus/consoles
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    networks:
      - monitoring-net
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
  grafana:
    image: grafana/grafana:13.1.4
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_AUTH_ANONYMOUS_ENABLED: "false"
      GRAFANA_DB_USER: ${GRAFANA_DB_USER}
      GRAFANA_DB_PASSWORD: ${GRAFANA_DB_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks:
      - monitoring-net
    depends_on:
      - prometheus
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
  node-exporter:
    image: prom/node-exporter:v1.12.1
    command:
      - --path.rootfs=/host
      - --collector.filesystem.mount-points-exclude=^/(dev|proc|sys|var/lib/docker/.+|var/lib/containers/storage/.+)($|/)
    pid: host
    volumes:
      - /:/host:ro,rslave
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
    networks:
      - monitoring-net
    restart: unless-stopped
  load-generator:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - while :; do :; done
    cpus: 0.50
    mem_limit: 64m
    profiles:
      - load
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true
volumes:
  prom-data:
  grafana-data:
networks:
  monitoring-net:
    name: bab7-monitoring-net
    driver: bridge
```

Pengujian menggunakan `docker compose config --services` memvalidasi sintaksis YAML dan mengonfirmasi empat layanan inti yang aktif secara baku (`cadvisor`, `prometheus`, `grafana`, dan `node-exporter`).

```bash
docker compose config --services
```

![Validasi daftar layanan baku pada compose.yaml](assets/bab-7/assets/prak-4.png)

## 7.4 Konfigurasi Prometheus, Recording Rules, Alerting Rules, dan Unit Test

### 7.4.1 Konfigurasi Utama Prometheus (`prometheus/prometheus.yml`)

Berkas `prometheus.yml` mengatur interval pengambilan data (*scrape interval*) dan evaluasi aturan setiap `15s` dengan batas waktu tunggu `10s`. Setiap metrik yang dikumpulkan secara otomatis diberi label eksternal `environment: lab` dan `chapter: "7"`. Prometheus dikonfigurasi untuk memuat dua berkas aturan dari `/etc/prometheus/rules/` dan melakukan *scraping* terhadap tiga target utama melalui resolusi DNS internal Docker: `prometheus:9090`, `node-exporter:9100`, dan `cadvisor:8080`.

```bash
nano prometheus/prometheus.yml
```

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
  external_labels:
    environment: lab
    chapter: "7"
rule_files:
  - /etc/prometheus/rules/recording-rules.yml
  - /etc/prometheus/rules/alert-rules.yml
scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090
  - job_name: node-exporter
    static_configs:
      - targets:
          - node-exporter:9100
  - job_name: cadvisor
    static_configs:
      - targets:
          - cadvisor:8080
```

![Konfigurasi scrape dan rule_files pada prometheus.yml](assets/bab-7/assets/prak-5.png)

### 7.4.2 Konfigurasi Recording Rules (`prometheus/rules/recording-rules.yml`)

*Recording rules* digunakan untuk menghitung ekspresi PromQL yang kompleks secara berkala di latar belakang dan menyimpan hasilnya sebagai deret waktu baru. Teknik ini mempercepat waktu muat dasbor Grafana dan menyederhanakan penulisan aturan peringatan:

* **`instance:node_cpu_utilisation:ratio_rate5m`**: menghitung rasio pemakaian CPU *host* dengan mengurangkan rata-rata waktu *idle* selama 5 menit dari angka $1$ ($1 - \text{idle}$).
* **`instance:node_memory_utilisation:ratio`**: menghitung rasio penggunaan memori *host* berdasarkan proporsi `MemAvailable` terhadap `MemTotal`.
* **`instance:node_filesystem_avail:ratio`**: menghitung rasio ruang penyimpanan yang masih tersedia pada sistem berkas fisik (mengecualikan `tmpfs`, `overlay`, `squashfs`, dan `nsfs`).
* **`container:cpu_usage_cores:rate1m`**: menjumlahkan laju konsumsi CPU per kontainer dalam satuan *cores* selama jendela waktu 1 menit.
* **`container:memory_working_set_bytes:sum`**: menjumlahkan ukuran memori aktif (*working set*) per kontainer dalam satuan *bytes*.

```bash
nano prometheus/rules/recording-rules.yml
```

```yaml
groups:
  - name: bab7-resource-recording
    interval: 15s
    rules:
      - record: instance:node_cpu_utilisation:ratio_rate5m
        expr: |
          1 - avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          )
      - record: instance:node_memory_utilisation:ratio
        expr: |
          1 - (
            node_memory_MemAvailable_bytes
            /
            node_memory_MemTotal_bytes
          )
      - record: instance:node_filesystem_avail:ratio
        expr: |
          node_filesystem_avail_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }
          /
          node_filesystem_size_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }
      - record: container:cpu_usage_cores:rate1m
        expr: |
          sum by (name) (
            rate(container_cpu_usage_seconds_total{name!=""}[1m])
          )
      - record: container:memory_working_set_bytes:sum
        expr: |
          sum by (name) (
            container_memory_working_set_bytes{name!=""}
          )
```

![Definisi PromQL pada recording-rules.yml](assets/bab-7/assets/prak-6.png)

### 7.4.3 Konfigurasi Alerting Rules (`prometheus/rules/alert-rules.yml`)

*Alerting rules* mengevaluasi kondisi ambang batas (*threshold*) kesehatan sistem secara otomatis:

* **`TargetDown`**: aktif jika metrik `up == 0` bertahan selama `1m` (*severity*: `warning`).
* **`HostHighCPU`**: aktif jika utilisasi CPU *host* melebihi `0.90` (90%) selama `5m`.
* **`HostLowAvailableMemory`**: aktif jika utilisasi memori *host* melebihi `0.90` (90%) selama `5m`.
* **`ContainerHighCPU`**: aktif jika sebuah kontainer mengonsumsi lebih dari `0.30` *core* CPU rata-rata selama `1m` (*severity*: `info`).
* **`PrometheusRuleEvaluationFailure`**: mendeteksi kegagalan internal evaluasi aturan PromQL dalam jendela 5 menit terakhir.

```bash
nano prometheus/rules/alert-rules.yml
```

```yaml
groups:
  - name: bab7-resource-alerts
    interval: 15s
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: warning
          category: availability
        annotations:
          summary: "Target {{ $labels.instance }} tidak dapat discrape"
          description: "Job {{ $labels.job }} gagal discrape selama sedikitnya satu menit."
      - alert: HostHighCPU
        expr: instance:node_cpu_utilisation:ratio_rate5m > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Utilisasi CPU host melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."
      - alert: HostLowAvailableMemory
        expr: instance:node_memory_utilisation:ratio > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Memori host yang digunakan melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."
      - alert: ContainerHighCPU
        expr: container:cpu_usage_cores:rate1m > 0.30
        for: 1m
        labels:
          severity: info
          category: saturation
        annotations:
          summary: "Container {{ $labels.name }} memakai CPU tinggi"
          description: "Rata-rata satu menit adalah {{ $value }} core CPU."
      - alert: PrometheusRuleEvaluationFailure
        expr: increase(prometheus_rule_evaluation_failures_total[5m]) > 0
        for: 1m
        labels:
          severity: warning
          category: monitoring
        annotations:
          summary: "Evaluasi rule Prometheus mengalami kegagalan"
          description: "Periksa status rule, ekspresi PromQL, dan log Prometheus."
```

![Definisi ambang batas peringatan pada alert-rules.yml](assets/bab-7/assets/prak-7.png)

### 7.4.4 Pengujian Unit Aturan (`prometheus/tests/rules.test.yml`)

Untuk menjamin logika *alerting* bekerja sesuai rancangan sebelum diterapkan ke lingkungan produksi, dibuat skenario pengujian unit pada `rules.test.yml`. Skenario ini menyuntikkan deret waktu sintetis `up{job="node-exporter",instance="node-exporter:9100"}` bernilai `'1 0 0 0'` dengan interval `1m`, lalu memverifikasi bahwa pada menit ke-2 (`eval_time: 2m`) peringatan `TargetDown` berstatus *firing* beserta label dan anotasi yang akurat.

```bash
nano prometheus/tests/rules.test.yml
```

```yaml
rule_files:
  - /etc/prometheus/rules/alert-rules.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node-exporter",instance="node-exporter:9100"}'
        values: '1 0 0 0'
    alert_rule_test:
      - eval_time: 2m
        alertname: TargetDown
        exp_alerts:
          - exp_labels:
              job: node-exporter
              instance: node-exporter:9100
              severity: warning
              category: availability
            exp_annotations:
              summary: "Target node-exporter:9100 tidak dapat discrape"
              description: "Job node-exporter gagal discrape selama sedikitnya satu menit."
```

![Konfigurasi unit test aturan Prometheus pada rules.test.yml](assets/bab-7/assets/prak-8.png)

## 7.5 Provisioning Otomatis Datasource dan Dasbor Grafana

### 7.5.1 Konfigurasi Datasource (`grafana/provisioning/datasources/datasources.yml`)

Melalui mekanisme *Infrastructure as Code* (IaC) pada Grafana, dua sumber data didaftarkan secara otomatis saat kontainer mulai berjalan:

1. **`Prometheus Bab 7` (`uid: prometheus-bab7`)**: sumber data utama (`isDefault: true`) yang mengarah ke `http://prometheus:9090` menggunakan metode HTTP `POST` dan interval waktu `15s`.
2. **`PostgreSQL Logs Bab 6` (`uid: postgres-logs-bab6`)**: sumber data relasional yang terhubung ke `postgres-db:5432` menggunakan kredensial terbatas `${GRAFANA_DB_USER}` dan `${GRAFANA_DB_PASSWORD}` yang disuntikkan dari variabel lingkungan.

```bash
nano grafana/provisioning/datasources/datasources.yml
```

```yaml
apiVersion: 1
deleteDatasources:
  - name: Prometheus Bab 7
    orgId: 1
  - name: PostgreSQL Logs Bab 6
    orgId: 1
datasources:
  - name: Prometheus Bab 7
    uid: prometheus-bab7
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      httpMethod: POST
      timeInterval: 15s
  - name: PostgreSQL Logs Bab 6
    uid: postgres-logs-bab6
    type: postgres
    access: proxy
    url: postgres-db:5432
    user: ${GRAFANA_DB_USER}
    editable: false
    secureJsonData:
      password: ${GRAFANA_DB_PASSWORD}
    jsonData:
      database: ${POSTGRES_DB}
      sslmode: disable
      postgresVersion: 1600
      timescaledb: false
```

![Konfigurasi provisioning datasources.yml pada Grafana](assets/bab-7/assets/prak-11.png)

### 7.5.2 Konfigurasi Provider dan Definisi Dasbor (`provider.yml` & `bab-7-overview.json`)

Berkas `provider.yml` menginstruksikan Grafana untuk memindai direktori `/var/lib/grafana/dashboards` setiap `30` detik dan memuat semua berkas JSON ke dalam folder `DevSecOps Lab` dengan `allowUiUpdates: false` agar konfigurasi tetap konsisten dengan kode sumber.

```bash
nano grafana/provisioning/dashboards/provider.yml
```

```yaml
apiVersion: 1
providers:
  - name: DevSecOps Lab
    orgId: 1
    folder: DevSecOps Lab
    type: file
    disableDeletion: false
    allowUiUpdates: false
    updateIntervalSeconds: 30
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: false
```

![Konfigurasi dashboard provider pada Grafana](assets/bab-7/assets/prak-9.png)

Selanjutnya dibuat definisi dasbor **`Bab 7 — Resource Monitoring`** (`grafana/dashboards/bab-7-overview.json`) yang memuat 5 panel visualisasi:

1. **Jumlah Target Up** (*Stat*): menampilkan `sum(up)` dengan indikator hijau apabila $\ge 3$ target aktif.
2. **Utilisasi CPU Host** (*Time series*): menampilkan grafik persentase `instance:node_cpu_utilisation:ratio_rate5m * 100`.
3. **Utilisasi Memori Host** (*Time series*): menampilkan grafik persentase `instance:node_memory_utilisation:ratio * 100`.
4. **Top 5 CPU Container** (*Time series*): menampilkan 5 kontainer dengan konsumsi CPU tertinggi (`topk(5, container:cpu_usage_cores:rate1m)`).
5. **Top 5 Memori Container** (*Time series*): menampilkan 5 kontainer dengan penggunaan memori *working set* terbesar (`topk(5, container:memory_working_set_bytes:sum)`).

```bash
nano grafana/dashboards/bab-7-overview.json
```

```json
{
  "annotations": {
    "list": []
  },
  "editable": false,
  "graphTooltip": 1,
  "id": null,
  "links": [],
  "panels": [
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "red",
                "value": null
              },
              {
                "color": "green",
                "value": 3
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 5,
        "w": 6,
        "x": 0,
        "y": 0
      },
      "id": 1,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "auto",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "targets": [
        {
          "expr": "sum(up)",
          "legendFormat": "target up",
          "refId": "A"
        }
      ],
      "title": "Jumlah Target Up",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "max": 100,
          "min": 0,
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 8,
        "w": 9,
        "x": 6,
        "y": 0
      },
      "id": 2,
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "instance:node_cpu_utilisation:ratio_rate5m * 100",
          "legendFormat": "{{instance}}",
          "refId": "A"
        }
      ],
      "title": "Utilisasi CPU Host",
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "max": 100,
          "min": 0,
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 8,
        "w": 9,
        "x": 15,
        "y": 0
      },
      "id": 3,
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "instance:node_memory_utilisation:ratio * 100",
          "legendFormat": "{{instance}}",
          "refId": "A"
        }
      ],
      "title": "Utilisasi Memori Host",
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "min": 0,
          "unit": "cores"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 9,
        "w": 12,
        "x": 0,
        "y": 8
      },
      "id": 4,
      "options": {
        "legend": {
          "displayMode": "table",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "topk(5, container:cpu_usage_cores:rate1m)",
          "legendFormat": "{{name}}",
          "refId": "A"
        }
      ],
      "title": "Top 5 CPU Container",
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "min": 0,
          "unit": "bytes"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 9,
        "w": 12,
        "x": 12,
        "y": 8
      },
      "id": 5,
      "options": {
        "legend": {
          "displayMode": "table",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "topk(5, container:memory_working_set_bytes:sum)",
          "legendFormat": "{{name}}",
          "refId": "A"
        }
      ],
      "title": "Top 5 Memori Container",
      "type": "timeseries"
    }
  ],
  "refresh": "15s",
  "schemaVersion": 42,
  "tags": [
    "devsecops",
    "bab-7",
    "monitoring"
  ],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-30m",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "browser",
  "title": "Bab 7 — Resource Monitoring",
  "uid": "bab7-resource-monitoring",
  "version": 1
}
```

## 7.6 Pembuatan Skrip Otomasi Verifikasi dan Integrasi Lintas Bab

### 7.6.1 Skrip Verifikasi Stack (`scripts/verify-stack.sh`)

Skrip `verify-stack.sh` mengotomatiskan pengujian kesehatan end-to-end dengan memeriksa:

* Kesiapan endpoint HTTP Prometheus (`/-/ready`) dan Grafana (`/api/health`).
* Jumlah target aktif pada API `/api/v1/targets` (minimal 3 target berstatus `up` dan `0` berstatus `down`).
* Eksekusi kueri API PromQL untuk memastikan metrik utama dan *recording rules* menghasilkan status `"success"`.
* Validasi sintaksis konfigurasi dan berkas aturan menggunakan utilitas internal `promtool`.

```bash
nano scripts/verify-stack.sh
```

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "$0")/.."
wait_http() {
    local name="$1"
    local url="$2"
    for attempt in {1..30}; do
        if curl -fsS "$url" >/dev/null; then
            echo "[PASS] $name siap: $url"
            return 0
        fi
        sleep 2
    done
    echo "[FAIL] $name tidak siap: $url" >&2
    return 1
}
wait_http "Prometheus" "http://127.0.0.1:9090/-/ready"
wait_http "Grafana" "http://127.0.0.1:3000/api/health"
targets="$(curl -fsS http://127.0.0.1:9090/api/v1/targets)"
up_count="$(grep -o '"health":"up"' <<<"$targets" | wc -l | tr -d ' ' || true)"
down_count="$(grep -o '"health":"down"' <<<"$targets" | wc -l | tr -d ' ' || true)"
if (( up_count >= 3 && down_count == 0 )); then
    echo "[PASS] Sedikitnya tiga target berstatus up."
else
    echo "[FAIL] Target up=$up_count, down=$down_count." >&2
    exit 1
fi
for expression in \
    'up' \
    'instance:node_cpu_utilisation:ratio_rate5m' \
    'instance:node_memory_utilisation:ratio' \
    'container_memory_working_set_bytes'; do
    response="$(
        curl -fsS --get \
            --data-urlencode "query=$expression" \
            http://127.0.0.1:9090/api/v1/query
    )"
    if [[ "$response" == *'"status":"success"'* ]]; then
        echo "[PASS] PromQL valid: $expression"
    else
        echo "[FAIL] PromQL gagal: $expression" >&2
        exit 1
    fi
done
docker compose exec -T prometheus \
    promtool check config /etc/prometheus/prometheus.yml
docker compose exec -T prometheus \
    promtool check rules \
    /etc/prometheus/rules/recording-rules.yml \
    /etc/prometheus/rules/alert-rules.yml
echo "[PASS] Verifikasi dasar stack selesai."
```

### 7.6.2 Skrip Integrasi PostgreSQL Bab 6 (`scripts/connect-bab6.sh`)

Untuk menghubungkan Grafana dengan basis data log terpusat pada Bab 6 (studi kasus sistem PMB) tanpa memberikan hak akses superuser kepada dasbor (*Principle of Least Privilege*), skrip `connect-bab6.sh` melakukan dua tugas utama:

1. Menghubungkan kontainer `postgres-db` dari proyek Bab 6 ke jaringan `bab7-monitoring-net` dengan alias jaringan `postgres-db`.
2. Mengeksekusi perintah SQL di PostgreSQL untuk membuat peran `grafana_reader` yang hanya memiliki hak akses `CONNECT` pada basis data, `USAGE` pada skema `logs`, serta hak baca (`SELECT`) pada seluruh tabel log yang sudah ada maupun yang akan dibuat di masa depan (`ALTER DEFAULT PRIVILEGES`).

```bash
nano scripts/connect-bab6.sh
```

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "$0")/.."
bab6_dir="${BAB6_DIR:-../bab-6}"
if [[ ! -f .env || ! -f "$bab6_dir/.env" ]]; then
    echo "[FAIL] File .env Bab 7 atau Bab 6 tidak ditemukan." >&2
    exit 1
fi
set -a
source .env
set +a
reader_user="$GRAFANA_DB_USER"
reader_password="$GRAFANA_DB_PASSWORD"
set -a
source "$bab6_dir/.env"
set +a
db_container="$(
    docker compose --project-directory "$bab6_dir" ps -q postgres-db
)"
if [[ -z "$db_container" ]]; then
    echo "[FAIL] Container PostgreSQL Bab 6 tidak berjalan." >&2
    exit 1
fi
if ! docker network inspect bab7-monitoring-net >/dev/null 2>&1; then
    echo "[FAIL] Network Bab 7 belum tersedia. Jalankan stack Bab 7 dahulu." >&2
    exit 1
fi
if ! docker inspect "$db_container" \
    --format '{{json .NetworkSettings.Networks}}' \
    | grep -q 'bab7-monitoring-net'; then
    docker network connect \
        --alias postgres-db \
        bab7-monitoring-net \
        "$db_container"
fi
docker compose --project-directory "$bab6_dir" exec -T postgres-db \
    psql \
    --set=ON_ERROR_STOP=1 \
    --username "$POSTGRES_USER" \
    --dbname "$POSTGRES_DB" \
    --set=reader_user="$reader_user" \
    --set=reader_password="$reader_password" <<'SQL'
SELECT format(
    'CREATE ROLE %I LOGIN PASSWORD %L',
    :'reader_user',
    :'reader_password'
)
WHERE NOT EXISTS (
    SELECT 1 FROM pg_roles WHERE rolname = :'reader_user'
)
\gexec
SELECT format(
    'ALTER ROLE %I PASSWORD %L',
    :'reader_user',
    :'reader_password'
)
\gexec
SELECT format(
    'GRANT CONNECT ON DATABASE %I TO %I',
    current_database(),
    :'reader_user'
)
\gexec
SELECT format('GRANT USAGE ON SCHEMA logs TO %I', :'reader_user')
\gexec
SELECT format(
    'GRANT SELECT ON ALL TABLES IN SCHEMA logs TO %I',
    :'reader_user'
)
\gexec
SELECT format(
    'ALTER DEFAULT PRIVILEGES IN SCHEMA logs GRANT SELECT ON TABLES TO %I',
    :'reader_user'
)
\gexec
SQL
docker compose restart grafana
echo "[PASS] PostgreSQL Bab 6 terhubung dengan role read-only."
```

## 7.7 Validasi Pra-Deployment dan Unit Testing Promtool

Sebelum menyalakan seluruh layanan, dilakukan pengujian statis terhadap seluruh berkas konfigurasi:

* Pemberian izin eksekusi (`chmod +x`) dan pemeriksaan sintaksis skrip Bash (`bash -n`).
* Validasi sintaksis Compose (`docker compose config --quiet`) dan struktur JSON dasbor (`python3 -m json.tool`).
* Validasi konfigurasi Prometheus beserta 5 aturan pada `recording-rules.yml` dan 5 aturan pada `alert-rules.yml` menggunakan `promtool check config`.

```bash
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh
bash -n scripts/verify-stack.sh
bash -n scripts/connect-bab6.sh
docker compose config --quiet
python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null

docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  check config /etc/prometheus/prometheus.yml
```

![Validasi sintaksis konfigurasi dan rules Prometheus menggunakan promtool](assets/bab-7/assets/prak-10.png)

Selanjutnya dijalankan pengujian unit aturan peringatan menggunakan `promtool test rules /etc/prometheus/tests/rules.test.yml`, yang mengembalikan status `SUCCESS` dan membuktikan bahwa logika deteksi `TargetDown` berjalan akurat.

```bash
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  test rules /etc/prometheus/tests/rules.test.yml
```

![Hasil eksekusi unit test aturan Prometheus](assets/bab-7/assets/prak-12.png)

## 7.8 Deployment Stack Monitoring dan Verifikasi Antarmuka Web

Setelah seluruh validasi lulus, keempat *image* layanan diunduh melalui `docker compose pull` dan dijalankan di latar belakang menggunakan `docker compose up -d`.

```bash
docker compose pull
```

![Pengunduhan image layanan monitoring melalui docker compose pull](assets/bab-7/assets/prak-13.png)

```bash
docker compose up -d
```

![Menjalankan seluruh container stack monitoring](assets/bab-7/assets/prak-14.png)

Eksekusi skrip `./scripts/verify-stack.sh` mengonfirmasi bahwa Prometheus dan Grafana telah siap menerima koneksi, ketiga target *scrape* berstatus `up`, seluruh kueri PromQL valid, dan pemeriksaan ulang `promtool` berhasil tanpa galat.

```bash
docker compose ps
./scripts/verify-stack.sh
```

![Hasil eksekusi skrip otomatis verify-stack.sh](assets/bab-7/assets/prak-15.png)

Pengujian akses melalui peramban memastikan bahwa antarmuka web **Prometheus** (`http://127.0.0.1:9090`) dapat dibuka dengan normal.

![Tampilan antarmuka web Prometheus pada port 9090](assets/bab-7/assets/prak-16.png)

Demikian pula antarmuka web **Grafana** (`http://127.0.0.1:3000`) menampilkan halaman autentikasi dan dapat dimasuki menggunakan kredensial administrator dari `.env`.

![Tampilan halaman login Grafana pada port 3000](assets/bab-7/assets/prak-17.png)

## 7.9 Eksplorasi Query PromQL Dasar

Pada antarmuka Expression Browser Prometheus, dilakukan pengujian terhadap lima ekspresi PromQL untuk memverifikasi akurasi pengumpulan metrik dan evaluasi *recording rules*:

1. **`up`**: memverifikasi status ketersediaan seluruh target *scrape* (`cadvisor:8080`, `node-exporter:9100`, dan `prometheus:9090`) yang semuanya bernilai `1` (aktif).

![Grafik status ketersediaan target pada query up](assets/bab-7/assets/prak-18.png)

2. **`instance:node_cpu_utilisation:ratio_rate5m * 100`**: menampilkan persentase pemakaian CPU mesin *host* secara *real-time*.

![Grafik persentase utilisasi CPU host](assets/bab-7/assets/prak-19.png)

3. **`instance:node_memory_utilisation:ratio * 100`**: menampilkan persentase penggunaan memori fisik mesin *host*.

![Grafik persentase utilisasi memori host](assets/bab-7/assets/prak-20.png)

4. **`topk(5, container:cpu_usage_cores:rate1m)`**: menampilkan 5 kontainer teratas berdasarkan laju pemakaian *core* CPU dalam 1 menit terakhir.

![Grafik Top 5 penggunaan CPU per kontainer](assets/bab-7/assets/prak-21.png)

5. **`topk(5, container:memory_working_set_bytes:sum)`**: menampilkan 5 kontainer dengan konsumsi memori *working set* terbesar.

![Grafik Top 5 penggunaan memori per kontainer](assets/bab-7/assets/prak-22.png)

## 7.10 Pengujian Simulasi Beban CPU (`load-generator`) dan Pemicuan Alert

Untuk menguji responsivitas pemantauan saturasi sumber daya dan aturan peringatan `ContainerHighCPU`, layanan `load-generator` dijalankan menggunakan flag `--profile load` dengan batasan maksimal `0.50` core CPU.

```bash
docker compose --profile load up -d load-generator
```

![Menjalankan kontainer simulasi beban load-generator](assets/bab-7/assets/prak-23.png)

Pemantauan ekspresi `container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}` menunjukkan lonjakan konsumsi CPU kontainer `pmb-lab-load-generator-1` hingga menyentuh batas maksimal alokasinya di angka `0.50` *core*.

![Grafik lonjakan penggunaan CPU kontainer load-generator mencapai 0.50 core](assets/bab-7/assets/prak-24.png)

Karena pemakaian CPU kontainer tersebut melampaui ambang batas `0.30` *core* selama lebih dari 1 menit, Prometheus secara otomatis memicu peringatan (`ALERTS{alertname="ContainerHighCPU"}`) yang bertransisi dari status `pending` menjadi `firing`.

![Transisi status alert ContainerHighCPU dari pending menjadi firing](assets/bab-7/assets/prak-25.png)

Setelah bukti pengujian diperoleh, kontainer `load-generator` dihentikan dan dihapus agar tidak membebani sistem lebih lanjut.

```bash
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

![Menghentikan dan menghapus kontainer load-generator](assets/bab-7/assets/prak-26.png)

## 7.11 Pengujian Negatif (`TargetDown`) dan Pemulihan Layanan

Pengujian negatif (*negative testing*) dilakukan untuk memvalidasi mekanisme deteksi kegagalan layanan dengan menghentikan kontainer `node-exporter` secara sengaja.

```bash
docker compose stop node-exporter
```

![Menghentikan sementara layanan node-exporter untuk pengujian negatif](assets/bab-7/assets/prak-29.png)

Setelah menunggu sekitar 75 detik (melewati interval *scrape* dan durasi `for: 1m`), kueri `up{job="node-exporter"}` menunjukkan penurunan nilai dari `1` menjadi `0`.

![Penurunan nilai metrik up menjadi 0 pada target node-exporter](assets/bab-7/assets/prak-27.png)

Pada saat yang bersamaan, kueri `ALERTS{alertname="TargetDown",alertstate="firing"}` mengonfirmasi bahwa peringatan `TargetDown` aktif berstatus `firing` dengan tingkat keparahan `warning`.

![Aktivasi alert TargetDown berstatus firing di Prometheus](assets/bab-7/assets/prak-28.png)

Layanan `node-exporter` kemudian dipulihkan kembali menggunakan `docker compose start node-exporter`. Dalam satu hingga dua siklus *scrape* berikutnya, nilai `up` kembali ke `1` dan status peringatan `TargetDown` otomatis padam.

```bash
docker compose start node-exporter
```

![Pemulihan kembali layanan node-exporter](assets/bab-7/assets/prak-30.png)

## 7.12 Verifikasi Dasbor Grafana dan Integrasi Log PostgreSQL Bab 6

### 7.12.1 Verifikasi Dasbor Utama Grafana

Membuka menu **Dashboards → DevSecOps Lab → Bab 7 — Resource Monitoring** pada Grafana memperlihatkan kelima panel visualisasi telah terisi data secara otomatis: status **Jumlah Target Up** bernilai `3` berwarna hijau, grafik **Utilisasi CPU Host** dan **Utilisasi Memori Host** menampilkan tren historis yang akurat, serta panel **Top 5 CPU Container** dan **Top 5 Memori Container** menampilkan rincian pemakaian sumber daya setiap layanan.

![Tampilan lengkap dasbor Bab 7 — Resource Monitoring pada Grafana](assets/bab-7/assets/prak-31.png)

### 7.12.2 Integrasi Terpusat Log PostgreSQL Bab 6

Skrip `./scripts/connect-bab6.sh` dijalankan untuk menghubungkan kontainer `postgres-db` milik studi kasus PMB Bab 6 ke jaringan `bab7-monitoring-net` sekaligus menerapkan peran *read-only* `grafana_reader`.

```bash
./scripts/connect-bab6.sh
```

![Eksekusi skrip integrasi basis data PostgreSQL Bab 6 dengan role read-only](assets/bab-7/assets/prak-32.png)

Melalui fitur **Explore** di Grafana dengan memilih sumber data **`PostgreSQL Logs Bab 6`**, kueri SQL dieksekusi untuk mengekstrak kolom JSONB (`container_name`, `source`, dan `log`) dari tabel `logs.fluentbit`. Hasil kueri berhasil menampilkan catatan log aplikasi (seperti `pmb-lab-registration-api-1` dan `pmb-lab-auth-service-1`) secara terpusat di dalam antarmuka Grafana.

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

![Hasil eksplorasi log kontainer PMB Bab 6 pada Grafana Explore](assets/bab-7/assets/prak-33.png)

## 7.13 Pembersihan Lingkungan Praktikum (Clean Up)

Setelah seluruh rangkaian pengujian dan pengambilan bukti selesai, seluruh kontainer, jaringan, dan volume penyimpanan persisten dapat dihentikan serta dibersihkan menggunakan perintah berikut:

```bash
# Menghentikan dan menghapus kontainer beserta jaringan
docker compose --profile load down --remove-orphans

# Menghentikan dan menghapus kontainer, jaringan, sekaligus volume data persisten
docker compose --profile load down --volumes --remove-orphans
```