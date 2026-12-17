<a id="bab-08"></a>

# Bab 8: Hardening Container, Secrets, Trivy, dan Private Registry

<img src="assets/logo-pens.png" width="120" align="left" hspace="8">

<pre>
    Nama  : Nur Aini Agusthina
    
    Kelas : 3 S.Tr. Teknik Informatika B
    
    NRP   : 3124600050
</pre>
<div clear="left"/>
        
**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.  

<br>

Topik utama: hardening container, secrets, Trivy, private registry.

## Tujuan Pembelajaran dan Kompetensi Utama

- Mengidentifikasi attack surface umum Docker: root container, exposed socket, hardcoded secret, image rentan, dan resource abuse.
- Menerapkan non-root user, read-only filesystem, drop capabilities, dan resource limits.
- Memindai image dengan Trivy untuk menemukan CVE dan misconfiguration.
- Membangun private registry untuk push/pull image internal.
- Memahami posisi Docker Bench for Security sebagai audit baseline host.

> **Perbaikan keamanan terhadap draf awal.** Registry tidak dijalankan menggunakan HTTP anonim. Lab ini menggunakan TLS, autentikasi `htpasswd` bcrypt, dan port loopback. Trivy memindai arsip image sehingga container scanner tidak memerlukan mount `/var/run/docker.sock`.
> 
> **Revisi November 2026.** (1) Network aplikasi dan registry tidak lagi `internal: true`, karena Docker tidak memasang port publish untuk container yang hanya terhubung ke network internal. (2) Secret dan aset registry dilindungi oleh direktori `0700`, sedangkan filenya `0444` dan di-bind-mount satu per satu, sehingga proses non-root dan proses tanpa capability DAC tetap dapat membacanya. (3) Health check membaca secret, bukan hanya memeriksa keberadaan file. (4) Push ke `localhost` tidak lagi dianggap bukti validasi TLS. (5) Negative test read-only, seccomp, swap, identitas image, dan pencarian nilai secret diperketat.

| Kotak | Nama file | Fungsi |
|---:|---|---|
| 1 | `.env.example` | Template identitas dan credential sintetis registry |
| 2 | `.gitignore` | Mencegah secret, private key, dan laporan lokal masuk Git |
| 3 | `.dockerignore` | Mengecilkan build context dan mencegah data sensitif masuk image |
| 4 | `app/requirements.txt` | Dependency Python yang dipin |
| 5 | `app/app.py` | Aplikasi Flask untuk pengujian hardening dan secret mount |
| 6 | `app/Dockerfile` | Multi-stage build dan user non-root |
| 7 | `secrets/app_secret.txt.example` | Contoh format secret tanpa nilai aktif |
| 8 | `compose.yaml` | Hardening runtime aplikasi dan registry TLS |
| 9 | `scripts/generate-registry-assets.sh` | Membuat sertifikat serta akun registry bcrypt |
| 10 | `scripts/scan-image.sh` | Scan image, konfigurasi, secret, SBOM, dan security gate |
| 11 | `scripts/push-registry.sh` | Push hanya setelah gate lulus dan verifikasi registry |
| 12 | `scripts/verify-hardening.sh` | Negative test terhadap identity, filesystem, capability, secret, dan registry |

## Arsitektur Laboratorium dan Prasyarat Lingkungan

```mermaid
flowchart TD
    S["Source + Dockerfile"] -->|"build"| I["pens-web:1.0"]
    I -->|"save archive"| T["Trivy gate"]
    T -->|"PASS"| R["Registry TLS + auth"]
    I -->|"Compose hardening"| A["App non-root"]
    F["Secret file"] -->|"/run/secrets"| A
```

Image hanya dipromosikan ke registry apabila security gate menyatakan `PASS`. Hasil scan lengkap tetap harus ditriase karena severity scanner tidak otomatis sama dengan risiko aktual aplikasi.

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

![arsitektur](assets/bab-08/arsitektur.png)

Direktori `secrets/` dan `registry/` bermode `0700` sehingga akun lain di host tidak dapat menelusuri isinya. Mode file di dalamnya diatur pada Kotak Script 7 dan 9.

Struktur akhir:

```text
bab-8/
├── .env.example
├── .env
├── .gitignore
├── .dockerignore
├── compose.yaml
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── secrets/
│   ├── app_secret.txt.example
│   └── app_secret.txt
├── registry/
│   ├── auth/htpasswd
│   └── certs/
│       ├── domain.crt
│       └── domain.key
├── scripts/
│   ├── generate-registry-assets.sh
│   ├── scan-image.sh
│   ├── push-registry.sh
│   └── verify-hardening.sh
└── reports/
```

## Langkah Praktikum Eksploratif

### 1. File `.env.example`

> **Nama file:** `.env.example`  
> **Lokasi:** `~/docker-lab/bab-8/.env.example`  
> **Buka editor:** `nano .env.example`

```dotenv
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
```

Aktifkan konfigurasi lokal:

```bash
cp .env.example .env
chmod 600 .env
```

Credential tersebut hanya untuk laptop lab. `.env` bukan secret manager dan nilainya tidak boleh digunakan pada lingkungan nyata.

![praktikum 1](assets/bab-08/praktikum-01a.png)

![praktikum 1](assets/bab-08/praktikum-01b.png)

### 2. File `.gitignore`

> **Nama file:** `.gitignore`  
> **Lokasi:** `~/docker-lab/bab-8/.gitignore`  
> **Buka editor:** `nano .gitignore`

```gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

Private key TLS, password hash, secret aktif, arsip image, dan laporan scanner dapat memuat informasi sensitif sehingga tidak dimasukkan ke repository.

![praktikum 2](assets/bab-08/praktikum-02.png)

### 3. File `.dockerignore`

> **Nama file:** `.dockerignore`  
> **Lokasi:** `~/docker-lab/bab-8/.dockerignore`  
> **Buka editor:** `nano .dockerignore`

```dockerignore
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
```

Karena build context pada Compose menggunakan root Bab 8, Dockerfile akan menyalin berkas aplikasi secara eksplisit dari `app/`. `.dockerignore` menjadi lapisan pencegahan tambahan agar secret tidak ikut terkirim ke builder.

![praktikum 3](assets/bab-08/praktikum-03.png)

### 4. File `app/requirements.txt`

> **Nama file:** `requirements.txt`  
> **Lokasi:** `~/docker-lab/bab-8/app/requirements.txt`  
> **Buka editor:** `nano app/requirements.txt`

```text
Flask==3.1.3
gunicorn==26.2.0
```

Versi dipin agar build lebih dapat direproduksi. Untuk pipeline produksi, gunakan lock file beserta hash paket dan proses pembaruan dependency terjadwal.

![praktikum 4](assets/bab-08/praktikum-04.png)

### 5. File `app/app.py`

> **Nama file:** `app.py`  
> **Lokasi:** `~/docker-lab/bab-8/app/app.py`  
> **Buka editor:** `nano app/app.py`

```python
import os
from pathlib import Path

from flask import Flask, jsonify

app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")
MIN_SECRET_BYTES = 32

def secret_ready() -> bool:
    """Secret siap bila dapat dibaca UID aplikasi dan cukup panjang."""
    try:
        return len(SECRET_PATH.read_bytes().strip()) >= MIN_SECRET_BYTES
    except OSError:
        return False

@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_ready=secret_ready(),
    )

@app.get("/health")
def health():
    if not secret_ready():
        return jsonify(status="degraded", reason="secret_unavailable"), 503
    return jsonify(status="ok"), 200
```

Aplikasi membaca secret untuk memastikan nilainya benar-benar tersedia bagi UID aplikasi, tetapi tidak pernah mengembalikan atau mencatat nilainya. Pemeriksaan `is_file()` saja tidak cukup: file dapat ada di `/run/secrets` tetapi tidak dapat dibaca karena mode file di host. Logging secret, hash secret, atau sebagian token tetap dapat memperluas informasi yang tersedia bagi penyerang.

![praktikum 5](assets/bab-08/praktikum-05.png)

### 6. File `app/Dockerfile`

> **Nama file:** `Dockerfile`  
> **Lokasi:** `~/docker-lab/bab-8/app/Dockerfile`  
> **Buka editor:** `nano app/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.11.18-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

COPY app/requirements.txt ./requirements.txt

RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt

FROM python:3.11.18-slim AS runtime

ARG APP_UID=10001
ARG APP_GID=10001

ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN groupadd --gid "${APP_GID}" appgroup \
    && useradd \
        --uid "${APP_UID}" \
        --gid "${APP_GID}" \
        --no-create-home \
        --shell /usr/sbin/nologin \
        appuser

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

Multi-stage build memisahkan tahap pemasangan dependency dari runtime. User numerik mengurangi ambiguitas pemetaan akun, tetapi base image dan dependency tetap harus dipindai serta diperbarui.

Tag versi patch, misalnya `3.11.18-slim`, berhenti dibangun ulang setelah rilis patch berikutnya. Sebelum kelas, verifikasi rilis patch Python 3.11 terbaru, catat digest base image, dan perbarui kedua baris `FROM` bila perlu. Tanpa langkah ini, security gate dapat berstatus `BLOCKED` karena paket OS pada image lama, dan `docker compose build --pull` tidak mengubah hasilnya.

![praktikum 6](assets/bab-08/praktikum-06.png)

### 7. File `secrets/app_secret.txt.example`

> **Nama file:** `app_secret.txt.example`  
> **Lokasi:** `~/docker-lab/bab-8/secrets/app_secret.txt.example`  
> **Buka editor:** `nano secrets/app_secret.txt.example`

```text
GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB
```

Jangan menyalin nilai contoh sebagai secret aktif. Buat nilai acak:

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
```

Compose tanpa Swarm memasang secret berbasis file sebagai bind mount. Atribut `uid`, `gid`, dan `mode` pada service tidak diterapkan untuk sumber berupa file, sehingga mode file di host terbawa apa adanya ke `/run/secrets`. Mode `0600` milik akun host membuat UID 10001 di container tidak dapat membaca secret. Karena itu, file dibuat `0444` agar terbaca di container, sedangkan perlindungan terhadap akun lain di host diberikan oleh direktori induk `secrets/` bermode `0700`. Pendekatan ini sesuai untuk laptop lab satu pengguna; akun root host tetap dapat membaca secret.

![praktikum 7](assets/bab-08/praktikum-07.png)

### 8. File `compose.yaml`

> **Nama file:** `compose.yaml`  
> **Lokasi:** `~/docker-lab/bab-8/compose.yaml`  
> **Buka editor:** `nano compose.yaml`  
> **Petunjuk:** gunakan spasi, bukan tab.

```yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    image: ${APP_IMAGE}
    user: "10001:10001"
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 100
    cpus: 0.50
    mem_limit: 256m
    memswap_limit: 256m
    secrets:
      - app_secret
    ports:
      - "127.0.0.1:8088:8080"
    networks:
      - app-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  registry:
    image: registry:3.1.1
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: DevSecOps Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "false"
      OTEL_TRACES_EXPORTER: none
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./registry/certs/domain.crt:/certs/domain.crt:ro
      - ./registry/certs/domain.key:/certs/domain.key:ro
      - ./registry/auth/htpasswd:/auth/htpasswd:ro
    networks:
      - registry-net
    restart: unless-stopped

  trivy:
    image: aquasec/trivy:0.74.0
    profiles:
      - tools
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - .:/workspace:ro
      - trivy-cache:/root/.cache
    security_opt:
      - no-new-privileges:true

secrets:
  app_secret:
    file: ./secrets/app_secret.txt

volumes:
  registry-data:
  trivy-cache:

networks:
  # Jangan memakai internal: true di sini. Docker tidak memasang port publish
  # untuk container yang hanya terhubung ke network internal.
  app-net: {}
  registry-net: {}
```

`cap_drop: ALL`, filesystem read-only, `no-new-privileges`, batas PID, CPU, memory, dan swap memperkecil blast radius. Kontrol tersebut harus diuji terhadap fungsi aplikasi; hardening yang membuat fungsi sah gagal bukan konfigurasi yang selesai.

Aplikasi dan registry tetap berada pada network terpisah sehingga keduanya tidak dapat saling menjangkau. Karena network tidak internal, keduanya memiliki akses jaringan keluar; port publish tetap hanya diikat ke `127.0.0.1`. Pembatasan egress memerlukan kontrol host atau platform dan dicatat sebagai residual risk.

Aset registry dipasang per file, bukan per direktori. Proses registry berjalan tanpa capability `DAC_OVERRIDE` sehingga tidak dapat menelusuri direktori host bermode `0700` milik akun lain; bind mount per file tidak memerlukan penelusuran tersebut. Konsekuensinya, penggantian file saat rotasi baru terlihat setelah container registry dibuat ulang.

![praktikum 8](assets/bab-08/praktikum-08.png)

### 9. File `scripts/generate-registry-assets.sh`

> **Nama file:** `generate-registry-assets.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/generate-registry-assets.sh`  
> **Buka editor:** `nano scripts/generate-registry-assets.sh`  
> **Tujuan:** membuat sertifikat self-signed dengan SAN `localhost` dan akun registry menggunakan bcrypt.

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

: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

command -v openssl >/dev/null || {
    echo "[FAIL] OpenSSL tidak tersedia." >&2
    exit 1
}

mkdir -p registry/certs registry/auth
umask 077

if [[ -e registry/certs/domain.key || -e registry/auth/htpasswd ]]; then
    echo "[FAIL] Aset registry sudah ada; rotasi harus dilakukan secara sadar." >&2
    exit 1
fi

openssl req \
    -newkey rsa:3072 \
    -nodes \
    -sha256 \
    -x509 \
    -days 365 \
    -keyout registry/certs/domain.key \
    -out registry/certs/domain.crt \
    -subj "/CN=localhost/O=DevSecOps Lab" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" \
    -addext "extendedKeyUsage=serverAuth"

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker run --rm -i \
        --entrypoint htpasswd \
        httpd:2.4-alpine \
        -Bni "$REGISTRY_USER" \
    > registry/auth/htpasswd

grep -qF "${REGISTRY_USER}:\$2y\$" registry/auth/htpasswd || {
    echo "[FAIL] htpasswd tidak berisi hash bcrypt untuk $REGISTRY_USER." >&2
    exit 1
}

# Direktori 0700 menutup akses akun lain di host. File 0444 diperlukan karena
# registry berjalan tanpa capability DAC dan tidak dapat membaca file 0600
# milik akun host.
chmod 700 registry registry/certs registry/auth
chmod 644 registry/certs/domain.crt
chmod 444 registry/certs/domain.key registry/auth/htpasswd

echo "[PASS] Sertifikat dan htpasswd berhasil dibuat."
echo "[INFO] Sertifikat berlaku 365 hari untuk localhost."
```

Sertifikat self-signed hanya untuk pembelajaran. Produksi harus memakai nama DNS nyata, CA yang dipercaya, prosedur rotasi, dan perlindungan private key yang sesuai.

![praktikum 9](assets/bab-08/praktikum-09.png)

### 10. File `scripts/scan-image.sh`

> **Nama file:** `scan-image.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/scan-image.sh`  
> **Buka editor:** `nano scripts/scan-image.sh`  
> **Tujuan:** menghasilkan laporan lengkap, SBOM CycloneDX, scan konfigurasi, serta gate untuk temuan HIGH/CRITICAL yang sudah memiliki perbaikan.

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

: "${APP_IMAGE:?APP_IMAGE belum diatur}"

mkdir -p reports
archive_name="pens-web-1.0.tar"

# Identitas image yang dipindai; push-registry.sh menolak image dengan ID lain.
docker image inspect "$APP_IMAGE" --format '{{.Id}}' > reports/scanned-image-id.txt
docker image save --output "reports/$archive_name" "$APP_IMAGE"

run_trivy() {
    docker compose --profile tools run --rm --no-deps trivy "$@"
}

run_trivy --version > reports/trivy-version.txt

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln,secret \
    --image-config-scanners misconfig,secret \
    --format json \
    > reports/trivy-image.json

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --format cyclonedx \
    > reports/pens-web-1.0.cdx.json

# Trivy memeriksa Dockerfile, tetapi tidak memiliki pemeriksaan bawaan untuk
# Docker Compose. Konfigurasi Compose diuji melalui verify-hardening.sh.
run_trivy config \
    --severity MEDIUM,HIGH,CRITICAL \
    /workspace/app \
    > reports/trivy-config.txt

run_trivy fs \
    --scanners secret \
    /workspace/app \
    > reports/trivy-secret.txt

set +e
run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln \
    --severity HIGH,CRITICAL \
    --ignore-unfixed \
    --exit-code 1 \
    > reports/trivy-gate.txt
gate_status=$?
set -e

if [[ "$gate_status" -eq 0 ]]; then
    printf 'PASS\n' > reports/gate-status.txt
    echo "[PASS] Security gate lulus."
else
    printf 'BLOCKED\n' > reports/gate-status.txt
    echo "[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi." >&2
    echo "[INFO] Tinjau reports/trivy-gate.txt dan perbarui image." >&2
    exit 1
fi

sha256sum \
    reports/scanned-image-id.txt \
    reports/trivy-version.txt \
    reports/trivy-image.json \
    reports/pens-web-1.0.cdx.json \
    reports/trivy-config.txt \
    reports/trivy-secret.txt \
    reports/trivy-gate.txt \
    > reports/SHA256SUMS

echo "[PASS] Laporan, SBOM, dan checksum berhasil dibuat."
```

`--ignore-unfixed` hanya digunakan pada keputusan gate agar lab tidak berhenti pada temuan yang belum mempunyai perbaikan. Temuan tanpa perbaikan tetap tercatat pada `trivy-image.json` dan tetap membutuhkan triage, mitigasi, atau penerimaan risiko yang terdokumentasi.

Image yang dibangun lokal belum memiliki `RepoDigests` sebelum di-push. Karena itu, identitas image yang dipindai dicatat sebagai image ID (`.Id`). Registry digest baru tersedia setelah push dan dicatat oleh `push-registry.sh`.

Trivy sendiri juga merupakan dependency rantai pasok. Pada Maret 2026, image `aquasec/trivy` versi 0.69.4, 0.69.5, dan 0.69.6 serta tag `latest` pada periode tertentu diketahui memuat malware. Gunakan versi yang dipin, catat digest image scanner setelah diverifikasi, dan jangan memasang Docker socket ke container scanner.

![praktikum 10](assets/bab-08/praktikum-10.png)

### 11. File `scripts/push-registry.sh`

> **Nama file:** `push-registry.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/push-registry.sh`  
> **Buka editor:** `nano scripts/push-registry.sh`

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

: "${APP_IMAGE:?APP_IMAGE belum diatur}"
: "${REGISTRY_HOST:?REGISTRY_HOST belum diatur}"
: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

if [[ ! -f reports/gate-status.txt ]] \
    || [[ "$(< reports/gate-status.txt)" != "PASS" ]]; then
    echo "[BLOCKED] Image belum lulus security gate." >&2
    exit 1
fi

scanned_id="$(< reports/scanned-image-id.txt)"
current_id="$(docker image inspect "$APP_IMAGE" --format '{{.Id}}')"
if [[ "$current_id" != "$scanned_id" ]]; then
    echo "[BLOCKED] Image berubah sejak dipindai. Jalankan ulang scan-image.sh." >&2
    exit 1
fi

# Password dikirim melalui stdin agar tidak terlihat pada daftar proses.
registry_get() {
    printf 'user = "%s:%s"\n' "$REGISTRY_USER" "$REGISTRY_PASSWORD" \
        | curl --config - \
            --fail --silent --show-error \
            --cacert registry/certs/domain.crt \
            "https://$REGISTRY_HOST$1"
}

# Credential login dihapus walaupun script berhenti di tengah jalan.
trap 'docker logout "$REGISTRY_HOST" >/dev/null 2>&1 || true' EXIT

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker login "$REGISTRY_HOST" \
        --username "$REGISTRY_USER" \
        --password-stdin

remote_image="$REGISTRY_HOST/pens-web:1.0"

docker tag "$APP_IMAGE" "$remote_image"
docker push "$remote_image"

# Hapus tag registry lokal agar pull benar-benar mengambil manifest dari registry.
docker image rm "$remote_image" >/dev/null
docker pull "$remote_image"

pulled_id="$(docker image inspect "$remote_image" --format '{{.Id}}')"
if [[ "$pulled_id" != "$scanned_id" ]]; then
    echo "[FAIL] Image hasil pull berbeda dari image yang dipindai." >&2
    exit 1
fi

registry_get /v2/_catalog | tee reports/registry-catalog.json
registry_get /v2/pens-web/tags/list | tee reports/registry-tags.json

docker image inspect "$remote_image" \
    --format '{{json .RepoDigests}}' \
    | tee reports/registry-digests.json

echo "[PASS] Push, pull, identitas image, katalog, tag, dan digest telah diverifikasi."
```

Tanpa credential helper, `docker login` menyimpan credential pada `~/.docker/config.json`; `trap` memastikan credential tersebut dihapus ketika script selesai atau gagal. Format `user = "..."` pada konfigurasi curl tidak mendukung tanda kutip ganda di dalam password, sehingga password lab hanya memakai huruf, angka, dan tanda hubung.

![praktikum 11](assets/bab-08/praktikum-11.png)

### 12. File `scripts/verify-hardening.sh`

> **Nama file:** `verify-hardening.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/verify-hardening.sh`  
> **Buka editor:** `nano scripts/verify-hardening.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

pass_count=0

pass() {
    echo "[PASS] $1"
    pass_count=$((pass_count + 1))
}

fail() {
    echo "[FAIL] $1" >&2
    exit 1
}

uid="$(docker compose exec -T app id -u)"
[[ "$uid" == "10001" ]] \
    && pass "Proses aplikasi berjalan sebagai UID 10001." \
    || fail "UID aplikasi adalah $uid."

# /app/app.py dimiliki UID 10001. Penulisan hanya ditolak bila rootfs read-only,
# sehingga uji ini membedakan read_only dari sekadar permission file.
ro_error="$(docker compose exec -T app sh -c 'touch /app/app.py 2>&1' || true)"
if [[ "$ro_error" == *"Read-only file system"* ]]; then
    pass "Penulisan ke filesystem root ditolak karena rootfs read-only."
else
    fail "Rootfs tidak read-only: ${ro_error:-penulisan berhasil}"
fi

docker compose exec -T app sh -c 'touch /tmp/allowed-write && rm /tmp/allowed-write' \
    && pass "tmpfs /tmp dapat digunakan aplikasi." \
    || fail "tmpfs /tmp tidak dapat digunakan."

cap_eff="$(
    docker compose exec -T app sh -c \
        "awk '/CapEff/ {print \$2}' /proc/1/status"
)"
[[ "$cap_eff" == "0000000000000000" ]] \
    && pass "Seluruh Linux capability efektif telah dihapus." \
    || fail "Capability efektif masih tersedia: $cap_eff"

no_new_privs="$(
    docker compose exec -T app sh -c \
        "awk '/NoNewPrivs/ {print \$2}' /proc/1/status"
)"
[[ "$no_new_privs" == "1" ]] \
    && pass "NoNewPrivs aktif." \
    || fail "NoNewPrivs tidak aktif."

seccomp_mode="$(
    docker compose exec -T app sh -c \
        "awk '/^Seccomp:/ {print \$2}' /proc/1/status"
)"
[[ "$seccomp_mode" == "2" ]] \
    && pass "Profil seccomp aktif (mode filter)." \
    || fail "Seccomp tidak aktif: mode $seccomp_mode."

docker compose exec -T app test -r /run/secrets/app_secret \
    && pass "Secret dapat dibaca UID aplikasi." \
    || fail "Secret tidak dapat dibaca UID aplikasi; periksa mode file di host."

if docker compose exec -T app env | grep -q '^APP_SECRET='; then
    fail "Secret ditemukan sebagai environment variable."
else
    pass "Secret tidak diekspos sebagai APP_SECRET."
fi

docker compose exec -T app test ! -S /var/run/docker.sock \
    && pass "Docker socket tidak tersedia di container aplikasi." \
    || fail "Docker socket terpasang ke container aplikasi."

container_id="$(docker compose ps -q app)"
read -r memory memory_swap nano_cpus pids readonly_root <<<"$(
    docker inspect "$container_id" \
        --format '{{.HostConfig.Memory}} {{.HostConfig.MemorySwap}} {{.HostConfig.NanoCpus}} {{.HostConfig.PidsLimit}} {{.HostConfig.ReadonlyRootfs}}'
)"

if (( memory > 0 && memory_swap == memory && nano_cpus > 0 && pids > 0 )) \
    && [[ "$readonly_root" == "true" ]]; then
    pass "Limit memory, swap, CPU, PID, dan read-only rootfs aktif."
else
    fail "Runtime limit tidak lengkap."
fi

app_ready="false"
for attempt in {1..30}; do
    if curl --fail --silent --show-error \
        http://127.0.0.1:8088/health >/dev/null 2>&1; then
        app_ready="true"
        break
    fi
    sleep 2
done

[[ "$app_ready" == "true" ]] \
    && pass "Health endpoint aplikasi merespons sukses." \
    || fail "Health endpoint aplikasi gagal."

unauth_code=""
for attempt in {1..30}; do
    unauth_code="$(
        curl --silent \
            --output /dev/null \
            --write-out '%{http_code}' \
            --cacert registry/certs/domain.crt \
            https://localhost:5000/v2/ \
            || true
    )"
    [[ "$unauth_code" == "401" ]] && break
    sleep 2
done
[[ "$unauth_code" == "401" ]] \
    && pass "Registry menolak akses anonim dengan HTTP 401." \
    || fail "Registry memberi status anonim $unauth_code."

# Klien tanpa CA lab harus menolak sertifikat self-signed (curl exit 60).
tls_rc=0
curl --silent --output /dev/null https://localhost:5000/v2/ || tls_rc=$?
[[ "$tls_rc" -eq 60 ]] \
    && pass "Klien tanpa CA lab menolak sertifikat registry." \
    || fail "Validasi sertifikat tidak berjalan sesuai harapan (curl exit $tls_rc)."

echo "[PASS] Total kontrol terverifikasi: $pass_count"
```

Pemeriksaan pada `/proc/1/status` membaca proses init container karena `init: true`. Proses aplikasi mewarisi user, capability, `NoNewPrivs`, dan seccomp yang sama; nilai `uid` pada response aplikasi menjadi evidence pelengkap.

![praktikum 12](assets/bab-08/praktikum-12.png)

### 13. Izin Eksekusi dan Validasi Statis (Kotak Perintah B)

```bash
chmod +x scripts/*.sh

bash -n scripts/generate-registry-assets.sh
bash -n scripts/scan-image.sh
bash -n scripts/push-registry.sh
bash -n scripts/verify-hardening.sh

python3 -m py_compile app/app.py
docker compose config --quiet
```

Validasi struktur Dockerfile dan Compose dengan Trivy dilakukan kembali setelah image dibangun karena database pemeriksaan Trivy dapat berubah.

![praktikum 13](assets/bab-08/praktikum-13.png)

### 14. Membuat Secret, Sertifikat, dan Akun Registry (Kotak Perintah C)

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
```

Periksa mode akhir:

```bash
stat -c '%a %n' secrets secrets/app_secret.txt \
  registry registry/certs registry/auth \
  registry/certs/domain.crt registry/certs/domain.key registry/auth/htpasswd
```

Hasil yang diharapkan: direktori `700`, `domain.crt` `644`, serta `app_secret.txt`, `domain.key`, dan `htpasswd` `444`.

Periksa SAN dan masa berlaku sertifikat:

```bash
openssl x509 \
  -in registry/certs/domain.crt \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName
```

![praktikum 14](assets/bab-08/praktikum-14a.png)

![praktikum 14](assets/bab-08/praktikum-14b.png)

### 15. Memahami Validasi TLS pada Docker Engine (Kotak Perintah D)

Docker Engine memperlakukan registry pada `127.0.0.0/8` dan `::1/128` sebagai insecure secara default. Untuk registry insecure, Engine tetap mencoba HTTPS tetapi mengabaikan kesalahan sertifikat. Periksa konfigurasi efektif:

```bash
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

Bila keluaran memuat `127.0.0.0/8`, push dan pull ke `localhost:5000` **bukan** bukti bahwa Docker memvalidasi sertifikat registry. Pada lab ini, validasi TLS dibuktikan dengan dua uji klien: `curl --cacert registry/certs/domain.crt` berhasil, dan `curl` tanpa CA lab gagal dengan exit code 60. Kedua uji dijalankan oleh `verify-hardening.sh`. Karena itu, lab ini tidak memerlukan penyalinan CA ke trust store Docker maupun restart daemon.

Untuk registry dengan nama DNS nyata, misalnya `registry.lab.example:5000`, Engine memvalidasi sertifikat. CA ditempatkan pada `/etc/docker/certs.d/<host:port>/ca.crt` untuk Engine native, atau `~/.config/docker/certs.d/<host:port>/ca.crt` untuk Engine rootless. Untuk Docker Desktop, ikuti panduan sertifikat Docker Desktop sesuai sistem operasi. Restart daemon menghentikan atau memengaruhi container lain; lakukan secara terencana.

![praktikum 15](assets/bab-08/praktikum-15.png)

### 16. Build dan Menjalankan Runtime yang Diperkeras (Kotak Perintah E)

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
```

Verifikasi response aplikasi:

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:8088/ \
  | python3 -m json.tool
```

Output harus menunjukkan `uid` dan `gid` bernilai `10001`, serta `secret_ready` bernilai `true`. Bila `secret_ready` bernilai `false`, periksa mode `secrets/app_secret.txt` pada Kotak Perintah C sebelum mengubah konfigurasi lain.

![praktikum 16](assets/bab-08/praktikum-16a.png)

![praktikum 16](assets/bab-08/praktikum-16b.png)

### 17. Menjalankan Negative Test Hardening (Kotak Perintah F)

```bash
./scripts/verify-hardening.sh
```

Periksa konfigurasi runtime efektif sebagai evidence tambahan:

```bash
docker inspect "$(docker compose ps -q app)" \
  --format '{{json .HostConfig}}' \
  > reports/app-hostconfig.json

docker image inspect pens-web:1.0 \
  --format '{{json .Config}}' \
  > reports/app-image-config.json
```

![praktikum 17](assets/bab-08/praktikum-17.png)

### 18. Trivy, SBOM, dan Security Gate (Kotak Perintah G)

#### a. Melakukan pemindaian image

Jalankan script pemindaian menggunakan perintah berikut:

```
./scripts/scan-image.sh
```

![praktikum 18](assets/bab-08/praktikum-18a.png)

Script tersebut menjalankan beberapa pemeriksaan keamanan menggunakan Trivy, meliputi vulnerability scanning, secret scanning, configuration scanning, serta menghasilkan SBOM dalam format CycloneDX.

```
cat reports/gate-status.txt
```

![praktikum 18](assets/bab-08/praktikum-18b.png)

Pada pemindaian pertama, security gate menunjukkan status `BLOCKED` karena ditemukan kerentanan dengan tingkat keparahan HIGH yang masih memiliki versi perbaikan (*fixed version*).

Periksa temuan kerentanan menggunakan perintah:

```
grep -E 'Total:|HIGH|CRITICAL|CVE-' reports/trivy-gate.txt
```

![praktikum 18](assets/bab-08/praktikum-18c.png)

Hasil pemindaian menunjukkan adanya temuan kerentanan pada paket sistem operasi dan dependency Python, yaitu:

| Paket          | Versi awal       | Versi perbaikan      |
| -------------- | ---------------- | -------------------- |
| libc-bin       | 2.41-12+deb13u5  | 2.41-12+deb13u6      |
| OpenSSL        | 3.5.9-1\~deb13u1 | 3.5.10-1\~deb13u1    |
| libzstd1       | 1.5.7+dfsg-1     | 1.5.7+dfsg-1+deb13u1 |
| jaraco.context | 5.3.0            | 6.1.0                |
| wheel          | 0.45.1           | 0.46.2               |

Pada hasil tersebut, ditemukan 9 kerentanan HIGH pada paket sistem operasi dan 4 kerentanan HIGH pada dependency Python. Tidak ditemukan kerentanan CRITICAL.

#### b. Memperbarui paket sistem operasi

Untuk mengatasi kerentanan pada paket sistem operasi, dilakukan pembaruan paket pada tahap runtime di `app/Dockerfile`.

Tambahkan instruksi berikut setelah deklarasi `FROM python:3.11.18-slim AS runtime`:

```
RUN apt-get update \
    && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*
```

![praktikum 18](assets/bab-08/praktikum-18d.png)

Instruksi tersebut digunakan untuk memperbarui paket sistem operasi ke versi terbaru yang tersedia dari repository Debian.

#### c. Memperbarui dependency Python

Setelah pembaruan paket sistem operasi, dilakukan pemindaian ulang. Hasilnya menunjukkan bahwa kerentanan pada paket sistem operasi sudah tidak ditemukan, tetapi masih terdapat kerentanan pada `jaraco.context` dan `wheel`.

Pemeriksaan lebih lanjut menggunakan perintah:

```
docker run --rm --entrypoint python pens-web:1.0 -m pip show jaraco.context wheel
```

![praktikum 18](assets/bab-08/praktikum-18e.png)

Hasil pemeriksaan menunjukkan bahwa kedua paket utama sudah menggunakan versi yang lebih baru. Namun, ditemukan bahwa `setuptools` masih menyertakan salinan dependency lama (*vendored dependencies*) di dalam direktorinya.

Untuk mengidentifikasi versi `setuptools`, digunakan perintah:

```
docker run --rm --entrypoint python pens-web:1.0 -m pip show setuptools
```

![praktikum 18](assets/bab-08/praktikum-18f.png)

Hasil pemeriksaan menunjukkan bahwa `setuptools` masih menggunakan versi 79.0.1.

Oleh karena itu, dilakukan pembaruan `setuptools` pada tahap builder dan runtime di `app/Dockerfile`.

Pada tahap builder, tambahkan instruksi berikut setelah proses instalasi `requirements.txt`:

```
RUN /opt/venv/bin/python -m pip install --no-cache-dir --upgrade "setuptools>=82.0.0"
```

Kemudian, pada tahap runtime, tambahkan:

```
RUN /usr/local/bin/python -m pip install --no-cache-dir --upgrade "setuptools>=82.0.0"
```

![praktikum 18](assets/bab-08/praktikum-18g.png)

Pembaruan dilakukan pada kedua environment karena hasil pemindaian menunjukkan bahwa salinan dependency lama terdapat pada environment aplikasi (`/opt/venv`) dan environment Python bawaan image (`/usr/local`).

#### d. Membangun ulang container image

Setelah perubahan pada `app/Dockerfile` selesai, image dibangun ulang menggunakan perintah:

```
docker compose build --no-cache --pull
```

Proses build berhasil dilakukan dan menghasilkan image baru dengan tag `pens-web:1.0`.

Selanjutnya, dilakukan pemeriksaan versi `setuptools` pada kedua environment.

Environment aplikasi:

```
docker run --rm --entrypoint python pens-web:1.0 -m pip show setuptools
```

Environment Python bawaan:

```
docker run --rm --entrypoint /usr/local/bin/python pens-web:1.0 -m pip show setuptools
```

![praktikum 18](assets/bab-08/praktikum-18h.png)

Hasil pemeriksaan menunjukkan bahwa kedua environment telah menggunakan `setuptools` versi **84.2.1**.

#### e. Melakukan pemindaian ulang

Setelah proses pembaruan selesai, dilakukan pemindaian ulang menggunakan perintah:

```
./scripts/scan-image.sh
```

![praktikum 18](assets/bab-08/praktikum-18i.png)

![praktikum 18](assets/bab-08/praktikum-18j.png)

Hasil pemindaian menunjukkan bahwa kerentanan HIGH yang sebelumnya menyebabkan security gate berstatus `BLOCKED` telah berhasil ditangani.

Terminal menampilkan keluaran:

```
[PASS] Security gate lulus.
[PASS] Laporan, SBOM, dan checksum berhasil dibuat.
```

#### f. Memeriksa status gate dan integritas laporan

Untuk memastikan proses pemindaian berhasil, dilakukan pemeriksaan menggunakan perintah berikut:

```
cat reports/gate-status.txt
cat reports/trivy-version.txt
cat reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

![praktikum 18](assets/bab-08/praktikum-18k.png)

Pemeriksaan tersebut digunakan untuk:

1. Memastikan status security gate telah berubah menjadi `PASS`.
2. Mengetahui versi Trivy yang digunakan selama pemindaian.
3. Mengetahui ID image yang telah dipindai.
4. Memastikan integritas file laporan melalui pemeriksaan checksum.

Hasil akhir: PASS

Dengan demikian, proses pemindaian keamanan image menggunakan Trivy berhasil diselesaikan. Kerentanan yang dapat diperbaiki telah ditangani melalui pembaruan paket sistem operasi dan dependency Python. SBOM berhasil dibuat dan checksum laporan berhasil dihasilkan.

### 19. Menguji dan Mengisi Private Registry (Kotak Perintah H)

Sebelum login, buktikan bahwa endpoint anonim ditolak:

```bash
curl --silent \
  --output /dev/null \
  --write-out 'HTTP %{http_code}\n' \
  --cacert registry/certs/domain.crt \
  https://localhost:5000/v2/
```

Hasil yang diharapkan adalah `HTTP 401`. Setelah gate lulus:

```bash
./scripts/push-registry.sh
```

Registry API tetap memakai path `/v2/` karena Distribution Registry 3 mempertahankan kompatibilitas Docker Registry HTTP API V2.

![praktikum 19](assets/bab-08/praktikum-19a.png)

![praktikum 19](assets/bab-08/praktikum-19b.png)

![praktikum 19](assets/bab-08/praktikum-19c.png)

![praktikum 19](assets/bab-08/praktikum-19d.png)

### 20. Membuktikan Secret Tidak Masuk Image (Kotak Perintah I)

Cari nilai secret aktif pada history dan filesystem image. Nilai dibaca dari file dan dikirim melalui stdin sehingga tidak muncul pada argumen perintah:

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt

if grep -qF -f secrets/app_secret.txt reports/docker-history.txt; then
  echo "[FAIL] Nilai secret ditemukan pada history image."
else
  echo "[PASS] Nilai secret tidak ditemukan pada history image."
fi

docker run --rm -i \
  --network none \
  --entrypoint sh \
  pens-web:1.0 \
  -c 'read -r s
      if grep -rqsF -- "$s" /app /opt /etc /usr/local; then
        echo "[FAIL] Nilai secret ditemukan pada filesystem image."; exit 1
      fi
      echo "[PASS] Nilai secret tidak ditemukan pada filesystem image."' \
  < secrets/app_secret.txt
```

PASS membuktikan nilai secret aktif tidak tertanam pada history image maupun direktori aplikasi, dependency, dan konfigurasi. Uji ini tidak mencakup file yang tidak dapat dibaca UID 10001 dan belum membuktikan seluruh riwayat build bebas secret; laporan secret scanner dan audit build context tetap diperlukan.

![praktikum 20](assets/bab-08/praktikum-20.png)

## Catatan Keamanan Windows dan Linux

- Pada Windows, jalankan perintah Bash melalui WSL 2. Docker Desktop menjalankan Linux containers di mesin virtual; bukti limit resource harus ditafsirkan terhadap VM tersebut.
- Lokasi trust store Docker berbeda antara Engine native, Engine rootless, dan Docker Desktop. Menyalin CA hanya ke browser tidak otomatis membuat Docker daemon mempercayainya. Untuk `localhost`, daemon tidak memvalidasi sertifikat sama sekali (Kotak Perintah D).
- Simpan direktori lab pada filesystem WSL, misalnya `~/docker-lab`, bukan `/mnt/c/...`. Pada filesystem Windows, `chmod` dapat tidak berpengaruh sehingga mode `0700` dan `0444` tidak dapat dijamin.
- Keanggotaan grup `docker`, akses Docker Desktop, atau akses ke Docker socket memberi kemampuan administratif yang kuat. Praktikum harus memakai laptop lab atau akun yang sesuai kebijakan institusi.
- Default seccomp Docker sengaja tidak dinonaktifkan. Kustomisasi profil hanya dilakukan setelah kebutuhan syscall diukur dan diuji.

### 21. Cleanup (Kotak Perintah J)

Menghentikan service tanpa menghapus registry:

```bash
docker compose --profile tools down --remove-orphans
```

Menghapus container, network, registry, dan cache Trivy:

```bash
docker compose --profile tools down --volumes --remove-orphans
```

Perintah kedua menghapus artefak pada volume registry. Laporan di direktori `reports/` tetap berada pada host, tetapi dapat memuat informasi keamanan dan harus dilindungi.

Apabila sertifikat lab tidak lagi digunakan, hapus CA dari trust store Docker sesuai platform dan restart Docker secara terencana.

![praktikum 21](assets/bab-08/praktikum-21.png)
