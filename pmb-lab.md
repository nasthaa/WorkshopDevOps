<a id="pmb-lab"></a>

# PMB Lab: Aplikasi PMB dengan Centralized Logging dan Investigasi Insiden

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

## Arsitektur Laboratorium dan Prasyarat Lingkungan

```mermaid
flowchart TD
    U["Browser mahasiswa"] --> R["Registration API"]
    R --> A["Auth Service"]
    R --> D["Application DB"]
    W["Verification Worker"] --> D
    A -. "stdout" .-> F["Fluent Bit"]
    R -. "stdout" .-> F
    W -. "stdout" .-> F
    F --> L["Log DB / JSONB"]
```

| Service | Fungsi | Akses host |
|---|---|---|
| `registration-api` | UI, sesi, validasi, dan pendaftaran | `127.0.0.1:8080` |
| `auth-service` | Autentikasi internal akun lab | Tidak dipublikasikan |
| `verification-worker` | Verifikasi asinkron dan simulasi retry | Tidak dipublikasikan |
| `app-db` | Data transaksi pendaftaran | Tidak dipublikasikan |
| `fluent-bit` | Collector, buffer, dan routing log | `127.0.0.1:24224`, `127.0.0.1:2020` |
| `log-db` | Penyimpanan log `tag`, `time`, dan `data JSONB` | Tidak dipublikasikan |

Docker Engine (bukan container aplikasi) menjalankan logging driver, sehingga `fluentd-address` menunjuk `127.0.0.1:24224` pada host, bukan nama service Compose. Prasyarat sumber daya: sedikitnya 2 GB RAM kosong dan 3 GB storage.

Struktur yang akan dibuat setelah paket diekstrak dan `setup.sh` dijalankan:

```text
pmb-devsecops-lab/
├── .env.example
├── .env                      # dibuat oleh setup.sh
├── .gitignore
├── MANIFEST.sha256
├── Makefile
├── README.md
├── VERSION
├── compose.yaml
├── app/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── auth_service.py
│   ├── common.py
│   ├── registration_api.py
│   ├── requirements.txt
│   ├── worker.py
│   ├── static/style.css
│   ├── templates/            # base, login, register, status, error
│   └── tests/test_common.py
├── docs/
│   ├── SCENARIO.md
│   └── SOURCES.md
├── fluent-bit/
│   └── fluent-bit.conf
├── init-app/
│   └── 01-init-app.sh
├── init-log/
│   └── 01-init-log.sh
├── queries/
│   └── incident-analysis.sql
├── reports/                  # dibuat oleh collect-evidence.sh
└── scripts/
    ├── collect-evidence.sh
    ├── demo-incident.sh
    ├── demo-normal.sh
    ├── lib.sh
    ├── set-incident.sh
    ├── setup.sh
    ├── validate.sh
    └── verify.sh
```

## Langkah Praktikum Eksploratif

### 1. Menyiapkan WSL 2 dan Docker

> **Tujuan:** memastikan distribusi Linux berjalan sebagai WSL 2 dan Docker dapat dipakai dari distribusi tersebut.

Dari PowerShell Windows, periksa bahwa distribusi memakai WSL versi 2:

```powershell
wsl -l -v
```

Kolom `VERSION` harus bernilai `2`. Selanjutnya, di terminal WSL (Ubuntu), pasang alat yang dipakai skrip paket:

```bash
sudo apt update
sudo apt install -y unzip curl make python3 python3-yaml
```

Periksa Docker:

```bash
docker version
docker compose version
docker run --rm hello-world
```

<!-- Pada Docker Desktop, buka **Settings → Resources → WSL Integration**, lalu aktifkan integrasi untuk distribusi yang dipakai. Jika Docker Engine dipasang langsung di dalam WSL, pastikan daemon aktif dengan `sudo service docker start` dan akun berada pada grup `docker`. -->

![praktikum 1](assets/pmb-lab/praktikum-01.png)

### 2. Memindahkan Paket dari Windows ke Filesystem WSL

> **Tujuan:** mengekstrak zip yang berada di Windows ke `~/docker-lab` pada filesystem WSL.

Drive Windows tampil di WSL sebagai `/mnt/c`. Cari folder pengguna Windows dan lokasi zip:

```bash
cd /mnt/c
win_home="$(wslpath "$(cmd.exe /c 'echo %USERPROFILE%' 2>/dev/null | tr -d '\r')")"
echo "$win_home"
ls "$win_home/Downloads" | grep PMB_DevSecOps
unzip -q "$win_home/Downloads/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707.zip" -d ~/docker-lab
cd ~/docker-lab/pmb-devsecops-lab
pwd
```

Hasil `pwd` harus diawali `/home/<nama-pengguna>/`, bukan `/mnt/c/`. Folder tersebut juga dapat dibuka dari Windows Explorer melalui `\\wsl$\<nama-distribusi>\home\<nama-pengguna>\docker-lab`, atau dengan `explorer.exe .` dari dalam folder proyek.

![praktikum 2](assets/pmb-lab/praktikum-02.png)

### 3. Memeriksa Integritas Paket dan Struktur Proyek

> **Tujuan:** memastikan seluruh berkas utuh dan skrip memiliki izin eksekusi.

```bash
sha256sum -c MANIFEST.sha256
ls -l scripts/
```

Seluruh baris pada `sha256sum` harus berakhir `OK`, dan skrip pada `scripts/` harus menampilkan bit `x` (misalnya `-rwxr-xr-x`).

![praktikum 3](assets/pmb-lab/praktikum-03.png)

### 4. Membuat `.env` dengan `setup.sh`

> **Tujuan:** membuat konfigurasi lokal dengan credential database dan session secret acak.

```bash
./scripts/setup.sh
ls -l .env
```

Keluaran yang diharapkan mencakup:

```text
[PASS] .env dibuat dengan credential acak.
[INFO] Login laboratorium: student / StudentLab!2026
```

Berkas `.env` harus berizin `-rw-------`. Jangan memasukkan `.env` ke repository atau laporan. Jika `.env` sudah ada, `setup.sh` mempertahankannya. Jangan menghapus `.env` selagi volume database masih ada, karena password baru tidak akan cocok dengan password yang sudah tersimpan di volume (lihat Troubleshooting).

![praktikum 4](assets/pmb-lab/praktikum-04.png)

### 5. Validasi Statis dengan `validate.sh`

> **Tujuan:** memeriksa sintaks skrip, struktur Compose, unit test, dan `docker compose config` sebelum menjalankan container.

```bash
./scripts/validate.sh
```

Keluaran yang diharapkan:

```text
[PASS] YAML Compose dapat diparse dan enam service ditemukan
Ran 3 tests in ...s
OK
[PASS] docker compose config
[PASS] Validasi statis selesai.
```

![praktikum 5](assets/pmb-lab/praktikum-05.png)

### 6. Membangun dan Menjalankan Stack

> **Tujuan:** membangun image aplikasi dan menjalankan enam service.

```bash
docker compose up -d --build
docker compose ps
```

Build pertama mengunduh image `python:3.12-slim`, `postgres:16-alpine`, dan `fluent/fluent-bit:4.2.8` sehingga memerlukan koneksi internet dan beberapa menit. Setelah beberapa saat, `app-db`, `log-db`, `auth-service`, dan `registration-api` harus berstatus `healthy`, sedangkan `fluent-bit` dan `verification-worker` berstatus `Up`.

Pintasan setara: `make up`.

![praktikum 6](assets/pmb-lab/praktikum-06.png)

### 7. Memeriksa Kesehatan Service dan Membuka Portal

```bash
curl -fsS http://127.0.0.1:8080/healthz
curl -fsS http://127.0.0.1:2020/api/v1/health
```

Endpoint pertama mengembalikan JSON dengan `"status":"ok"`, sedangkan endpoint kedua menandakan Fluent Bit sehat. Buka `http://127.0.0.1:8080` pada browser Windows. WSL 2 meneruskan `localhost` ke Windows, sehingga portal dapat diakses langsung. Login dengan akun sintetis:

```text
Username : student
Password : StudentLab!2026
```

Jika `curl` ditolak padahal container berstatus `Up`, lihat baris **curl ke port 8080 atau 2020 ditolak** pada Troubleshooting.

![praktikum 7](assets/pmb-lab/praktikum-07a.png)  

![praktikum 7](assets/pmb-lab/praktikum-07b.png)  

### 8. Skenario 1: Alur Normal

> **Tujuan:** membuktikan alur login, pendaftaran, dan verifikasi berjalan normal serta menghasilkan baseline event.

```bash
./scripts/demo-normal.sh
```

Skrip mengaktifkan mode `none`, mengirim satu pendaftaran melalui `curl` (login, ambil token CSRF, kirim formulir), lalu menampilkan baris transaksi. Alur event yang diharapkan:

```text
login_success
  → registration_submitted
  → verification_started
  → verification_completed
  → status VERIFIED
```

Catat `Request ID` pada keluaran. Status akhir harus `VERIFIED` dengan `attempt` bernilai `1`. Pintasan setara: `make normal`.
 
Skrip ini sudah mengirim satu pendaftaran atas nama `Mahasiswa NORMAL` (email berawalan `NORMAL.`), sehingga halaman **Status** portal langsung memuat satu entri. Hal ini normal; setiap eksekusi skrip menambah satu entri.
 
Alternatif manual: jalankan `./scripts/set-incident.sh none`, login di browser, isi data sintetis, kirim formulir, lalu buka halaman **Status** sampai berubah menjadi `VERIFIED`.

![praktikum 8](assets/pmb-lab/praktikum-08a.png)  

![praktikum 8](assets/pmb-lab/praktikum-08b.png)  

![praktikum 8](assets/pmb-lab/praktikum-08b.png)  

### 9. Skenario 2: Timeout Dependency

> **Tujuan:** menyuntikkan kegagalan terkontrol pada worker dan mengamati retry serta kode kegagalan.

```bash
./scripts/demo-incident.sh
```

Alur event yang diharapkan:

```text
login_success
  → registration_submitted
  → verification_started
  → verification_retry × 3
  → dependency_timeout
  → status FAILED / VERIFY-TIMEOUT
```

Status akhir harus `FAILED` dengan `attempt` bernilai `3` dan `failure_code` bernilai `VERIFY-TIMEOUT`. Catat `Request ID` insiden ini. Pintasan setara: `make incident`.
 
Skrip ini sudah mengirim satu pendaftaran atas nama `Mahasiswa INCIDENT` (email berawalan `INCIDENT.`), sehingga halaman **Status** portal langsung memuat satu entri berstatus `FAILED`. Hal ini normal.
 
Skrip ini membiarkan sistem tetap pada mode `timeout`, sehingga pendaftaran manual berikutnya juga gagal sampai mode dikembalikan. Kembalikan ke mode normal dan buktikan recovery dengan transaksi baru:

```bash
./scripts/set-incident.sh none
./scripts/demo-normal.sh
```

Pendaftaran yang sudah `FAILED` sengaja tidak diproses ulang secara otomatis, sehingga transaksi baru diperlukan untuk membuktikan recovery.

![praktikum 9](assets/pmb-lab/praktikum-09a.png)  

![praktikum 9](assets/pmb-lab/praktikum-09b.png)  

![praktikum 9](assets/pmb-lab/praktikum-09c.png)  

![praktikum 9](assets/pmb-lab/praktikum-09d.png)  

![praktikum 9](assets/pmb-lab/praktikum-09e.png)  

### 10. Menelusuri Request ID dengan SQL

> **Tujuan:** merekonstruksi kronologi satu transaksi lintas service menggunakan centralized log.

Muat variabel dan tampilkan transaksi beserta request ID-nya:

```bash
set -a; source .env; set +a

docker compose exec -T app-db \
  psql -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" \
  -c 'SELECT public_id, status, attempt, failure_code, request_id FROM registrations ORDER BY submitted_at DESC;'
```

Salin salah satu `request_id` (misalnya milik transaksi `FAILED`), lalu tulis ke `queries/incident-analysis.sql`. Baris `\set investigated_request_id` harus berisi nilai aktual. Dapat dilakukan dengan `nano queries/incident-analysis.sql`, atau dengan perintah berikut:

```bash
REQ_ID="REQ-isi-dengan-nilai-aktual"
sed -i "s|^\\\\set investigated_request_id .*|\\\\set investigated_request_id '${REQ_ID}'|" queries/incident-analysis.sql
grep -n 'investigated_request_id' queries/incident-analysis.sql
```

Jalankan seluruh query analisis:

```bash
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  --file=/dev/stdin < queries/incident-analysis.sql
```

Pada keluaran query nomor 4, kronologi untuk request ID insiden harus memuat `verification_started`, tiga `verification_retry`, dan `dependency_timeout`. Mengubah `incident-analysis.sql` membuat checksum berkas tersebut berbeda dari `MANIFEST.sha256`; ini wajar dan perlu dicatat pada laporan.

![praktikum 10](assets/pmb-lab/praktikum-10.png)

### 11. Memeriksa Log Terpusat dan Metrics Fluent Bit

```bash
docker compose logs --tail 20 fluent-bit
curl -fsS http://127.0.0.1:2020/api/v1/metrics
```

Periksa distribusi log per tag pada `log-db`:

```bash
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SELECT tag, count(*) AS total FROM logs.fluentbit GROUP BY tag ORDER BY tag;'
```

Harus muncul tiga tag berawalan `pmb.`, satu untuk tiap service, misalnya `pmb.pmb-lab-registration-api-1`. Jika salah satu service tidak muncul, service tersebut tidak mengirim log.

Pemeriksaan ringkas terhadap view:

```bash
docker compose exec -T log-db \
  psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'TABLE logs.recent_logs;'
```

![praktikum 11](assets/pmb-lab/praktikum-11.png)

### 12. Menguji Buffering dan Pemulihan `log-db`

> **Tujuan:** membuktikan Fluent Bit menahan event saat backend log mati, lalu mengirimkannya setelah backend pulih.

```bash
count_logs() {
  docker compose exec -T log-db \
    psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
    --tuples-only --no-align \
    --command 'SELECT count(*) FROM logs.fluentbit;'
}

before="$(count_logs)"; echo "Jumlah awal: $before"

docker compose stop log-db
./scripts/demo-normal.sh
docker compose logs --tail 100 fluent-bit

docker compose start log-db
sleep 30
docker compose ps log-db

after="$(count_logs)"; echo "Jumlah sesudah: $after"
```

Transaksi tetap berhasil meskipun `log-db` mati, karena portal hanya bergantung pada `app-db`. Selama `log-db` berhenti, log Fluent Bit harus menampilkan kegagalan flush dan jadwal retry. Jika jumlah belum naik, ulangi `count_logs` setelah beberapa puluh detik karena retry memakai backoff.

Pengujian ini membuktikan pemulihan pada skala lab, bukan jaminan *exactly-once*. Retry dapat menghasilkan duplikasi, sedangkan buffer penuh, batas retry yang habis, disk gagal, atau penghapusan volume tetap dapat menyebabkan kehilangan event. Periksa `dropped_records` pada `curl -fsS http://127.0.0.1:2020/api/v1/metrics` untuk melihat apakah ada chunk yang dibuang.

![praktikum 12](assets/pmb-lab/praktikum-12a.png)  

![praktikum 12](assets/pmb-lab/praktikum-12b.png)  

![praktikum 12](assets/pmb-lab/praktikum-12c.png)  

### 13. Menjalankan Unit Test dan Verifikasi Secret

Unit test redaction dan request ID dijalankan di dalam container:

```bash
docker compose run --rm --no-deps registration-api \
  python -m unittest discover -s tests -v
```

Pintasan setara: `make test`. Tiga test harus lulus (`OK`). Kemudian jalankan verifikasi umum:

```bash
./scripts/verify.sh
```

Skrip memeriksa kesehatan Fluent Bit dan portal, jumlah transaksi dan log (masing-masing minimal satu), serta mencari kata kunci secret (`password`, `authorization`, `bearer`, `cookie`, `session_secret`, `api_key`) pada log. Hasil yang diharapkan:

```text
[PASS] Service sehat, transaksi tersedia, log tersimpan, dan pemeriksaan secret bersih.
```

Jika muncul `[FAIL] Belum ada transaksi`, jalankan `./scripts/demo-normal.sh` dan `./scripts/demo-incident.sh` terlebih dahulu.

![praktikum 13](assets/pmb-lab/praktikum-13.png)

### 14. Mengumpulkan Evidence

```bash
./scripts/collect-evidence.sh
ls -l reports/
```

Artefak dibuat pada `reports/`: `compose-ps.txt` (status container), `fluent-bit-metrics.json` (metrik internal), `registration-status.txt` (status transaksi tanpa nama dan email), `incident-analysis.txt` (hasil query investigasi), dan `config-sha256.txt` (checksum konfigurasi). File `.env` tidak disertakan. Untuk mengambil hasilnya di Windows, jalankan `explorer.exe reports`.

![praktikum 14](assets/pmb-lab/praktikum-14.png)

### 15. Cleanup

Menghentikan service tanpa menghapus data:

```bash
docker compose down --remove-orphans
```

Menghapus seluruh container dan volume lab, termasuk database transaksi, tabel log, dan backlog Fluent Bit:

```bash
docker compose down --volumes --remove-orphans
```

Perintah kedua bersifat destruktif terhadap data praktikum. Gunakan hanya setelah evidence yang diperlukan telah disimpan. Pintasan: `make down` dan `make clean`.

![praktikum 15](assets/pmb-lab/praktikum-15.png)
