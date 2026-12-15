<a id="bab-05"></a>

# Bab 5: PostgreSQL, pgAdmin, Volume, Backup, dan Restore

<div>
    <table>
        <tr>
            <td align="center" width="120">
                <img src="assets/logo-pens.png" width="120">
            </td>
            <td width="80">
                Nama <br><br>
                Kelas <br><br>
                NRP
            </td>
            <td width="200">
                : Nur Aini Agusthina <br><br>
                : 3 S.Tr. Teknik Informatika B <br><br>
                : 3124600050
            </td>
        </tr>
    </table>

**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.
</div>

Topik utama: PostgreSQL, pgAdmin, init script, volume, backup restore.

## Tujuan Pembelajaran dan Kompetensi Utama

- Menjalankan PostgreSQL dengan konfigurasi berbasis environment variable dan volume persisten.
- Menginisialisasi database menggunakan file SQL pada docker-entrypoint-initdb.d.
- Mengakses database melalui psql dan pgAdmin4.
- Melakukan backup dan restore menggunakan pg_dump dan pg_restore.
- Menerapkan healthcheck pada service PostgreSQL.

| Kotak | Nama file | Fungsi |
|---:|---|---|
| 1 | `.env.example` | Template konfigurasi laboratorium |
| 2 | `.gitignore` | Mencegah credential dan dump masuk repository |
| 3 | `compose.yaml` | PostgreSQL, pgAdmin, volume, healthcheck, dan network |
| 4 | `init/01-schema.sql` | Membuat tabel dan data awal |
| 5 | `pgadmin/servers.json` | Mendaftarkan server PostgreSQL pada pgAdmin |
| 6 | `scripts/backup.sh` | Membuat logical backup dan checksum |
| 7 | `scripts/restore-test.sh` | Menguji restore pada database terpisah |

## Arsitektur Laboratorium dan Prasyarat Lingkungan

```bash
mkdir -p ~/docker-lab/bab-5/{init,backup,pgadmin,scripts}
cd ~/docker-lab/bab-5
```

![arsitektur](assets/bab-05/arsitektur.png)

Struktur yang akan dibuat:

```text
bab-5/
├── .env.example
├── .env
├── .gitignore
├── compose.yaml
├── init/
│   └── 01-schema.sql
├── pgadmin/
│   └── servers.json
├── scripts/
│   ├── backup.sh
│   └── restore-test.sh
└── backup/
```

## Langkah Praktikum Eksploratif

### 1. File `.env.example`

> **Nama file:** `.env.example`  
> **Lokasi:** `~/docker-lab/bab-5/.env.example`  
> **Buka editor:** `nano .env.example`  
> **Petunjuk:** nilai berikut hanya credential sintetis untuk laptop laboratorium.

```dotenv
POSTGRES_DB=labdb
POSTGRES_USER=labuser
POSTGRES_PASSWORD=labpass123
PGADMIN_DEFAULT_EMAIL=admin@example.local
PGADMIN_DEFAULT_PASSWORD=admin123
```

Salin template menjadi konfigurasi aktif:

```bash
cp .env.example .env
chmod 600 .env
```

File `.env` memudahkan interpolasi Compose, tetapi bukan secret manager. Jangan gunakan nilai laboratorium ini pada sistem produksi.

![praktikum 1](assets/bab-05/praktikum-01a.png)

![praktikum 1](assets/bab-05/praktikum-01b.png)

### 2. File `.gitignore`

> **Nama file:** `.gitignore`  
> **Lokasi:** `~/docker-lab/bab-5/.gitignore`  
> **Buka editor:** `nano .gitignore`  
> **Petunjuk:** file ini mengurangi risiko credential dan dump terkirim ke Git.

```gitignore
.env
backup/*.dump
backup/*.sha256
backup/*.log
```

![praktikum 2](assets/bab-05/praktikum-02.png)

### 3. File `compose.yaml`

> **Nama file:** `compose.yaml`  
> **Lokasi:** `~/docker-lab/bab-5/compose.yaml`  
> **Buka editor:** `nano compose.yaml`  
> **Petunjuk:** gunakan spasi, bukan tab.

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

Port PostgreSQL dan pgAdmin dibatasi ke loopback. Untuk eksperimen yang hanya menggunakan pgAdmin di dalam Compose, published port PostgreSQL dapat dihapus sehingga database sama sekali tidak terbuka ke host.

![praktikum 3](assets/bab-05/praktikum-03.png)

### 4. File `init/01-schema.sql`

> **Nama file:** `01-schema.sql`  
> **Lokasi:** `~/docker-lab/bab-5/init/01-schema.sql`  
> **Buka editor:** `nano init/01-schema.sql`  
> **Petunjuk:** init script hanya dijalankan ketika direktori data PostgreSQL masih kosong.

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

![praktikum 4](assets/bab-05/praktikum-04.png)

### 5. File `pgadmin/servers.json`

> **Nama file:** `servers.json`  
> **Lokasi:** `~/docker-lab/bab-5/pgadmin/servers.json`  
> **Buka editor:** `nano pgadmin/servers.json`  
> **Petunjuk:** password tidak ditulis pada file ini; pgAdmin akan memintanya ketika koneksi dibuat.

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

Hostname pgAdmin harus menggunakan `postgres-db`, bukan `localhost`, karena pgAdmin berjalan dalam container berbeda. Di dalam container pgAdmin, `localhost` berarti container pgAdmin itu sendiri.

![praktikum 5](assets/bab-05/praktikum-05.png)

### 6. File `scripts/backup.sh`

> **Nama file:** `backup.sh`  
> **Lokasi:** `~/docker-lab/bab-5/scripts/backup.sh`  
> **Buka editor:** `nano scripts/backup.sh`  
> **Petunjuk:** script menggunakan `docker compose exec`, sehingga tidak bergantung pada nama container dinamis.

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

![praktikum 6](assets/bab-05/praktikum-06.png)

### File `scripts/restore-test.sh`

> **Nama file:** `restore-test.sh`  
> **Lokasi:** `~/docker-lab/bab-5/scripts/restore-test.sh`  
> **Buka editor:** `nano scripts/restore-test.sh`  
> **Petunjuk:** script tidak menimpa `labdb`; restore dilakukan ke database `labdb_restore_test`.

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

![praktikum 7](assets/bab-05/praktikum-07.png)

### 8. Permission dan Validasi File

```bash
cd ~/docker-lab/bab-5
chmod +x scripts/backup.sh scripts/restore-test.sh

find . -maxdepth 3 -type f | sort
docker compose config
docker compose config --services
```

Service yang diharapkan:

```text
postgres-db
pgadmin
```

![praktikum 8](assets/bab-05/praktikum-08a.png)

![praktikum 8](assets/bab-05/praktikum-08b.png)

### 9. Menjalankan Stack

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 100
```

Tunggu sampai PostgreSQL berstatus `healthy`. Akses pgAdmin melalui:

```text
http://localhost:5050
```

Login menggunakan nilai `PGADMIN_DEFAULT_EMAIL` dan `PGADMIN_DEFAULT_PASSWORD` pada `.env`. Server “PostgreSQL Bab 5” akan tersedia; masukkan password PostgreSQL ketika diminta.

![praktikum 9](assets/bab-05/praktikum-09a.png)

> Saat menjalankan `docker compose up -d`, container `postgres-db` gagal start dengan error `ports are not available: exposing port TCP 127.0.0.1:5432`. Artinya port `5432` di host bentrok karena sudah dipakai oleh proses lain. Akibatnya container `pgadmin` ikut tertahan di status  `Created`, karena bergantung pada `postgres-db` yang harus `Healthy` terlebih dahulu.  
> 
> Stack yang gagal dibersihkan dengan `docker compose down` (tanpa `-v`, karena belum ada data). Port host PostgreSQL lalu diganti dari `5432` ke `5433` pada `compose.yaml` (`127.0.0.1:5433:5432`). Port di dalam container tetap `5432`, sehingga pgAdmin tetap terhubung lewat `postgres-db:5432` di network Docker, dan script backup serta restore yang memakai `docker compose exec` tidak terpengaruh. Setelah itu stack berjalan dan `postgres-db` berstatus `Healthy`.
> 
> **Risiko dan rekomendasi:** Port host dipakai bersama oleh semua proses di mesin, sehingga publikasi port yang tidak terkoordinasi mudah menimbulkan bentrok. Selain itu, mempublikasikan port database ke host memperluas permukaan serangan. Pada lingkungan production-like, port database sebaiknya tidak dipublikasikan sama sekali dan hanya diakses lewat network Docker internal, misalnya oleh pgAdmin atau aplikasi di network yang sama.

![praktikum 9](assets/bab-05/praktikum-09b.png)

![praktikum 9](assets/bab-05/praktikum-09c.png)

![praktikum 9](assets/bab-05/praktikum-09d.png)

![praktikum 9](assets/bab-05/praktikum-09e.png)

> Login pgAdmin di `http://localhost:5050` gagal walaupun email dan password sesuai `.env`. Diagnosis log container (`docker compose logs pgadmin`) menunjukkan pgAdmin menolak email `admin@example.local` karena domain `.local` termasuk `special-use or reserved name`, sehingga akun admin tidak pernah dibuat. 
> 
> Perbaikan: Email diganti menjadi `admin@example.com` pada `.env` dan `.env.example`, kemudian volume `bab-5_pgadmin-data` dihapus agar inisialisasi diulang, karena variabel `PGADMIN_DEFAULT_*` hanya berlaku saat inisialisasi pertama. Volume PostgreSQL tidak dihapus sehingga data tetap aman. Login yang masih gagal di browser biasa teratasi dengan jendela incognito, yang mengindikasikan adanya autofill atau cookie lama.

![praktikum 9](assets/bab-05/praktikum-09f.png)

> ```bash
> docker compose down
> nano .env
> docker volume rm bab-5_pgadmin-data
> docker compose up -d
> sed -i 's/admin@example.local/admin@example.com/' .env.example
> ```

![praktikum 9](assets/bab-05/praktikum-09g.png)

![praktikum 9](assets/bab-05/praktikum-09h.png)

![praktikum 9](assets/bab-05/praktikum-09i.png)

![praktikum 9](assets/bab-05/praktikum-09j.png)

### 10. Menguji Schema dan Data Awal

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "\dt"

docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT id, nrp, name, created_at FROM students ORDER BY id;"
```

Keluaran harus menampilkan tabel `students` dan sedikitnya dua baris data awal.

![praktikum 10](assets/bab-05/praktikum-10.png)

### 11. Menguji Persistensi Volume

Tambahkan satu record:

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "INSERT INTO students(nrp, name) VALUES ('31230003', 'Mahasiswa Tiga') ON CONFLICT DO NOTHING;"
```

Buat ulang container tanpa menghapus volume:

```bash
docker compose down
docker compose up -d
docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"
```

Record `31230003` harus tetap tersedia.

![praktikum 11](assets/bab-05/praktikum-11.png)

### 12. Backup

```bash
./scripts/backup.sh
ls -lh backup/
sha256sum --check backup/*.dump.sha256
```

Jangan menyatakan backup berhasil hanya karena file ada. File harus berukuran lebih dari nol, checksum valid, dan restore harus diuji.

![praktikum 12](assets/bab-05/praktikum-12.png)

### 13. Restore Test

Pilih dump terbaru:

```bash
latest_dump="$(find backup -maxdepth 1 -name '*.dump' -type f | sort | tail -n 1)"
./scripts/restore-test.sh "$latest_dump"
```

Periksa database hasil restore:

```bash
docker compose exec -T postgres-db \
  psql -U labuser -d labdb_restore_test \
  -c "SELECT nrp, name FROM students ORDER BY nrp;"
```

![praktikum 13](assets/bab-05/praktikum-13.png)

### 14. Monitoring Dasar

```bash
docker compose ps
docker compose logs postgres-db --tail 100
docker compose exec -T postgres-db pg_isready -U labuser -d labdb
docker compose exec -T postgres-db psql -U labuser -d labdb -c "SELECT version();"
docker volume ls
docker system df -v
```

![praktikum 14](assets/bab-05/praktikum-14a.png)

![praktikum 14](assets/bab-05/praktikum-14b.png)

### 15. Cleanup Aman

Menghapus container dan network tetapi mempertahankan data:

```bash
cd ~/docker-lab/bab-5
docker compose down
```

Menghapus database hasil restore test:

```bash
docker compose up -d postgres-db
docker compose exec -T postgres-db \
  dropdb -U labuser --if-exists labdb_restore_test
```

Perintah berikut menghapus volume dan seluruh data PostgreSQL serta pgAdmin. Jalankan hanya jika data laboratorium tidak lagi diperlukan:

```bash
docker compose down -v
```

![praktikum 15](assets/bab-05/praktikum-15.png)

## Checklist PASS

- [x] `docker compose config` tidak menghasilkan galat.  
![checklist 1](assets/bab-05/checklist-01.png)
- [x] PostgreSQL berstatus `healthy`.  
![checklist 2](assets/bab-05/checklist-02.png)
- [x] Tabel `students` dan data awal tersedia.  
![checklist 3](assets/bab-05/checklist-03.png)
- [x] pgAdmin dapat terhubung menggunakan hostname `postgres-db`.  
![checklist 4](assets/bab-05/checklist-04.png)
- [x] Data tetap tersedia setelah `docker compose down` dan `up`.  
![checklist 5](assets/bab-05/checklist-05.png)
- [x] Backup dump berukuran lebih dari nol.  
![checklist 6](assets/bab-05/checklist-06.png)
- [x] Checksum backup valid.  
![checklist 7](assets/bab-05/checklist-07.png)
- [x] Restore berhasil pada database `labdb_restore_test`.  
![checklist 8](assets/bab-05/checklist-08.png)
- [x] Jumlah dan isi record hasil restore sesuai database sumber.  
![checklist 9](assets/bab-05/checklist-09.png)
- [x] Credential dan dump tidak masuk repository Git.  
![checklist 10](assets/bab-05/checklist-10.png)
> - `git check-ignore -v` menampilkan 3 baris, yaitu `.env` cocok dengan `.gitignore` baris 1, serta `backup/*.dump` dan `backup/*.sha256` cocok dengan baris 2 dan 3. Nama file dump dan checksum yang muncul membuktikan file backup-mu memang terabaikan.
> - `git status --short` hanya memuat 7 file yang boleh masuk (`.env.example`, `.gitignore`, `compose.yaml`, `init/`, `pgadmin/`, dan dua script). Tidak ada `.env` maupun isi `backup/`.
> - `git ls-files | grep ...` kosong, artinya tidak ada `.env`, `.dump`, atau `.sha256` yang terlacak.
