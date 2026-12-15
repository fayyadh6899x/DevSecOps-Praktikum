# BAB 5 — Administrasi Basis Data PostgreSQL, pgAdmin, Persistensi Volume, dan Otomatisasi Backup/Restore

## 5.1 Persiapan Struktur Direktori Praktikum

Tahap awal praktikum dimulai dengan menyiapkan struktur direktori kerja di dalam `~/docker-lab-github/bab-5`. Menggunakan perintah `mkdir`, dibuat empat direktori utama yaitu `init` untuk menyimpan skrip inisialisasi skema SQL otomatis, `backup` untuk menyimpan hasil pencadangan basis data beserta berkas *checksum*, `pgadmin` untuk konfigurasi koneksi server otomatis, serta `scripts` untuk skrip otomatisasi *backup* dan *restore*.

```bash
mkdir bab-5/{init,backup,pgadmin,scripts}
cd bab-5
la -a
```

![Struktur direktori kerja bab-5](assets/bab-5-/assets/prak-1.png)

## 5.2 Konfigurasi Variabel Lingkungan dan Perlindungan Berkas Sensitif

Untuk memisahkan kredensial basis data dan akun antarmuka web dari berkas konfigurasi utama, dibuat templat `.env.example` yang mendefinisikan nama basis data (`labdb`), pengguna (`labuser`), kata sandi (`labpass123`), serta kredensial awal pgAdmin.

```bash
nano .env.example
```

**Source Code `.env.example`:**

```env
POSTGRES_DB=labdb
POSTGRES_USER=labuser
POSTGRES_PASSWORD=labpass123
PGADMIN_DEFAULT_EMAIL=admin@example.local
PGADMIN_DEFAULT_PASSWORD=admin123
```

![Konfigurasi .env.example](assets/bab-5-/assets/prak-2.png)

Berkas templat tersebut kemudian disalin menjadi `.env` dan diperketat hak aksesnya menggunakan `chmod 600` agar hanya dapat dibaca dan diubah oleh pemiliknya. Selanjutnya, dibuat berkas `.gitignore` untuk mencegah pelacakan berkas `.env` serta seluruh hasil *backup* (`*.dump`, `*.sha256`, `*.log`) ke repositori Git.

```bash
cp .env.example .env
chmod 600 .env
nano .gitignore
```

**Source Code `.gitignore`:**

```gitignore
.env
backup/*.dump
backup/*.sha256
backup/*.log
```

![Konfigurasi .gitignore](assets/bab-5-/assets/prak-3.png)

## 5.3 Konfigurasi Orkestrasi Layanan (`compose.yaml`)

Berkas `compose.yaml` mengorkestrasi layanan basis data dan alat pengelolaannya di dalam jaringan *bridge* internal bernama `data-net`:

* **`postgres-db` (`postgres:16-alpine`)**: dipetakan pada antarmuka lokal `127.0.0.1:5432:5432`, menggunakan penyimpanan persisten volume `pg-data`, memuat skrip inisialisasi dari `./init` secara *read-only* (`:ro`), serta dilengkapi mekanisme *healthcheck* menggunakan `pg_isready`.
* **`pgadmin` (`dpage/pgadmin4:latest`)**: dipetakan pada antarmuka lokal `127.0.0.1:5050:80`, menyimpan konfigurasi pengguna pada volume `pgadmin-data`, memuat daftar server otomatis dari `./pgadmin/servers.json`, dan diatur agar aktif setelah layanan `postgres-db` berstatus `healthy`.

```bash
nano compose.yaml
```

**Source Code `compose.yaml`:**

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks:
      - data-net
    healthcheck:
      test:
        - CMD-SHELL
        - "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 10s
    restart: unless-stopped
  pgadmin:
    image: dpage/pgadmin4:latest
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD}
    ports:
      - "127.0.0.1:5050:80"
    volumes:
      - pgadmin-data:/var/lib/pgadmin
      - ./pgadmin/servers.json:/pgadmin4/servers.json:ro
    networks:
      - data-net
    depends_on:
      postgres-db:
        condition: service_healthy
    restart: unless-stopped
volumes:
  pg-data:
  pgadmin-data:
networks:
  data-net:
    driver: bridge
```

![Konfigurasi compose.yaml](assets/bab-5-/assets/prak-4.png)

## 5.4 Skrip Inisialisasi SQL dan Konfigurasi Server pgAdmin

### 5.4.1 Skrip Inisialisasi Skema dan Data Awal (`init/01-schema.sql`)

Berkas `init/01-schema.sql` dieksekusi secara otomatis oleh kontainer PostgreSQL saat pertama kali volume data diinisialisasi. Skrip ini mendefinisikan tabel `students`, menyisipkan dua baris data mahasiswa awal dengan klausa `ON CONFLICT (nrp) DO NOTHING`, serta menambahkan indeks `idx_students_name` pada kolom `name`.

```bash
nano init/01-schema.sql
```

**Source Code `init/01-schema.sql`:**

```sql
CREATE TABLE IF NOT EXISTS students (
    id BIGSERIAL PRIMARY KEY,
    nrp VARCHAR(20) UNIQUE NOT NULL,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO students (nrp, name)
VALUES
    ('31230001', 'Mahasiswa Satu'),
    ('31230002', 'Mahasiswa Dua')
ON CONFLICT (nrp) DO NOTHING;
CREATE INDEX IF NOT EXISTS idx_students_name
    ON students (name);
```

![Skrip inisialisasi init/01-schema.sql](assets/bab-5-/assets/prak-5.png)

### 5.4.2 Konfigurasi Server Otomatis pgAdmin (`pgadmin/servers.json`)

Berkas `pgadmin/servers.json` digunakan agar antarmuka web pgAdmin langsung mendaftarkan koneksi menuju host internal `postgres-db` pada port `5432` tanpa konfigurasi manual melalui UI.

```bash
nano pgadmin/servers.json
```

**Source Code `pgadmin/servers.json`:**

```json
{
  "Servers": {
    "1": {
      "Name": "PostgreSQL Bab 5",
      "Group": "Laboratorium DevSecOps",
      "Host": "postgres-db",
      "Port": 5432,
      "MaintenanceDB": "labdb",
      "Username": "labuser",
      "SSLMode": "prefer"
    }
  }
}
```

![Konfigurasi pgadmin/servers.json](assets/bab-5-/assets/prak-6.png)

## 5.5 Pembuatan Skrip Otomatisasi Backup dan Restore

### 5.5.1 Skrip Pencadangan Otomatis (`scripts/backup.sh`)

Skrip `scripts/backup.sh` memuat kredensial dari `.env`, mengekspor isi basis data `labdb` dari kontainer `postgres-db` menggunakan `pg_dump` berformat *custom* (`.dump`) dengan penamaan berbasis waktu UTC, memastikan berkas tidak kosong (`test -s`), serta menghasilkan berkas sidik jari integritas `.sha256`.

```bash
nano scripts/backup.sh
```

**Source Code `scripts/backup.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "$0")/.."
if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi
set -a
source .env
set +a
mkdir -p backup
timestamp="$(date -u +%Y%m%dT%H%M%SZ)"
dump_file="backup/${POSTGRES_DB}-${timestamp}.dump"
checksum_file="${dump_file}.sha256"
docker compose exec -T postgres-db \
    pg_dump \
    --username "$POSTGRES_USER" \
    --dbname "$POSTGRES_DB" \
    --format custom \
    --no-owner \
    --no-privileges \
    > "$dump_file"
test -s "$dump_file"
sha256sum "$dump_file" > "$checksum_file"
echo "[PASS] Backup: $dump_file"
echo "[PASS] Checksum: $checksum_file"
```

![Skrip scripts/backup.sh](assets/bab-5-/assets/prak-7.png)

### 5.5.2 Skrip Pengujian Pemulihan (`scripts/restore-test.sh`)

Skrip `scripts/restore-test.sh` memvalidasi integritas berkas `.dump` menggunakan `sha256sum --check`, membuat ulang basis data uji sementara `labdb_restore_test`, memulihkan objek dan data menggunakan `pg_restore`, serta memverifikasi jumlah rekaman pada tabel `students`.

```bash
nano scripts/restore-test.sh
```

**Source Code `scripts/restore-test.sh`:**

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$(dirname "$0")/.."
if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi
set -a
source .env
set +a
dump_file="${1:-}"
restore_database="${POSTGRES_DB}_restore_test"
if [[ -z "$dump_file" || ! -s "$dump_file" ]]; then
    echo "Penggunaan: $0 backup/nama-file.dump" >&2
    exit 1
fi
if [[ -f "${dump_file}.sha256" ]]; then
    sha256sum --check "${dump_file}.sha256"
fi
docker compose exec -T postgres-db \
    dropdb --username "$POSTGRES_USER" --if-exists "$restore_database"
docker compose exec -T postgres-db \
    createdb --username "$POSTGRES_USER" "$restore_database"
docker compose exec -T postgres-db \
    pg_restore \
    --username "$POSTGRES_USER" \
    --dbname "$restore_database" \
    --no-owner \
    --no-privileges \
    < "$dump_file"
docker compose exec -T postgres-db \
    psql \
    --username "$POSTGRES_USER" \
    --dbname "$restore_database" \
    --command "SELECT COUNT(*) AS total_students FROM students;"
echo "[PASS] Restore berhasil ke database: $restore_database"
```

![Skrip scripts/restore-test.sh](assets/bab-5-/assets/prak-8.png)

Setelah kedua skrip selesai dibuat, diberikan izin eksekusi menggunakan `chmod +x` dan diverifikasi kelengkapan seluruh struktur berkas proyek dengan perintah `find`.

```bash
chmod +x scripts/backup.sh scripts/restore-test.sh
find . -maxdepth 3 -type f | sort
```

![Verifikasi struktur berkas proyek](assets/bab-5-/assets/prak-9.png)

## 5.6 Validasi Konfigurasi, Aktivasi Layanan, dan Pengujian pgAdmin

Validasi struktur `compose.yaml` dijalankan menggunakan `docker compose config --services` yang mengonfirmasi kedua layanan (`postgres-db` dan `pgadmin`) terdefinisi dengan benar.

```bash
docker compose config --services
```

![Validasi layanan Docker Compose](assets/bab-5-/assets/prak-10.png)

Selanjutnya, layanan dijalankan di latar belakang dengan `docker compose up -d` dan diperiksa status kesehatannya melalui `docker compose ps`. Kontainer `bab-5-postgres-db-1` aktif dengan status `healthy` pada port `127.0.0.1:5432`, sedangkan `bab-5-pgadmin-1` aktif pada port `127.0.0.1:5050`.

```bash
docker compose up -d
docker compose ps
```

![Status layanan Docker Compose](assets/bab-5-/assets/prak-11.png)

Antarmuka web pgAdmin diakses melalui peramban pada alamat `http://localhost:5050` untuk memverifikasi halaman autentikasi serta dasbor utama yang memuat grup server **Laboratorium DevSecOps** dari berkas `servers.json`.

![Halaman login pgAdmin](assets/bab-5-/assets/prak-12.png)

![Dasbor utama pgAdmin](assets/bab-5-/assets/prak-13.png)

## 5.7 Verifikasi Skema Awal dan Pengujian Persistensi Volume

Keberadaan tabel `students` dan dua rekaman awal (`31230001` dan `31230002`) diverifikasi secara langsung menggunakan klien `psql` di dalam kontainer `postgres-db`.

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "\dt"
```

![Verifikasi daftar tabel pada labdb](assets/bab-5-/assets/prak-14.png)

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT id, nrp, name, created_at FROM students ORDER BY id;"
```

![Verifikasi data awal tabel students](assets/bab-5-/assets/prak-15.png)

Untuk menguji persistensi data pada Docker Volume (`pg-data`), disisipkan satu baris data baru (`31230003` - `Mahasiswa Tiga`), kemudian seluruh kontainer dan jaringan dihentikan menggunakan `docker compose down` dan diaktifkan kembali menggunakan `docker compose up -d`.

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "INSERT INTO students(nrp, name) VALUES ('31230003', 'Mahasiswa Tiga') ON CONFLICT DO NOTHING;"
```

![Penyisipan data uji persistensi](assets/bab-5-/assets/prak-16.png)

```bash
docker compose down
```

![Penghentian layanan dengan docker compose down](assets/bab-5-/assets/prak-17.png)

```bash
docker compose up -d
```

![Aktivasi ulang layanan dengan docker compose up -d](assets/bab-5-/assets/prak-18.png)

Setelah layanan kembali aktif, kueri `SELECT` dijalankan ulang dan mengonfirmasi bahwa ketiga rekaman mahasiswa tetap tersimpan utuh di dalam volume persisten `pg-data`.

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"
```

![Verifikasi persistensi data setelah siklus down dan up](assets/bab-5-/assets/prak-19.png)

## 5.8 Pengujian Otomatisasi Backup, Restore, dan Monitoring Dasar

Proses pencadangan dijalankan menggunakan `./scripts/backup.sh` dan divalidasi ukuran serta integritas *checksum* SHA-256-nya.

```bash
./scripts/backup.sh
ls -lh backup/
sha256sum --check backup/*.dump.sha256
```

![Eksekusi backup dan verifikasi SHA-256](assets/bab-5-/assets/prak-20.png)

Selanjutnya, dilakukan pengujian pemulihan data menggunakan berkas cadangan terbaru ke basis data uji `labdb_restore_test` melalui `./scripts/restore-test.sh`, lalu diverifikasi isi rekaman hasil pemulihan tersebut.

```bash
latest_dump="$(find backup -maxdepth 1 -name '*.dump' -type f | sort | tail -n 1)"
./scripts/restore-test.sh "$latest_dump"
```

![Eksekusi restore-test.sh](assets/bab-5-/assets/prak-21.png)

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb_restore_test \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"
```

![Verifikasi data hasil restore pada labdb_restore_test](assets/bab-5-/assets/prak-22.png)

Pemantauan dasar operasional basis data dilakukan melalui pemeriksaan status kontainer, log layanan, kesiapan koneksi (`pg_isready`), serta daftar volume Docker yang aktif.

```bash
docker compose ps
docker compose logs postgres-db --tail 100
docker compose exec -T postgres-db pg_isready -U labuser -d labdb
docker volume ls
```

![Monitoring dasar layanan dan volume](assets/bab-5-/assets/prak-23.png)

## 5.9 Ringkasan Hasil Validasi dan Pembersihan Lingkungan

Berdasarkan seluruh tahapan praktikum yang telah dijalankan, berikut adalah ringkasan status validasi Bab 5:

* `[PASS]` `docker compose config` tidak menghasilkan galat.
* `[PASS]` PostgreSQL berstatus `healthy`.
* `[PASS]` Tabel `students` dan data awal tersedia.
* `[PASS]` pgAdmin dapat terhubung menggunakan hostname `postgres-db`.
* `[PASS]` Data tetap tersedia setelah `docker compose down` dan `up`.
* `[PASS]` Backup dump berukuran lebih dari nol.
* `[PASS]` Checksum backup valid.
* `[PASS]` Restore berhasil pada database `labdb_restore_test`.
* `[PASS]` Jumlah dan isi record hasil restore sesuai database sumber.
* `[PASS]` Credential dan dump tidak masuk repository Git.

Setelah praktikum selesai, lingkungan laboratorium dibersihkan menggunakan perintah berikut:

```bash
# Menghentikan kontainer dan jaringan (mempertahankan volume data)
docker compose down

# Menghentikan kontainer sekaligus menghapus seluruh volume data persisten
docker compose down -v
```