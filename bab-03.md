<a id="bab-03"></a>

# Bab 3: Docker Network, Volume, Bind Mount, tmpfs, dan Compose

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

Topik utama: bridge network, volume, bind mount, tmpfs, Compose.

## Tujuan Pembelajaran dan Kompetensi Utama

- Membuat user-defined bridge network dan membuktikan name resolution antar container.
- Membedakan volume, bind mount, dan tmpfs dari sisi persistensi, portabilitas, dan keamanan.
- Menulis file Compose untuk aplikasi multi-container yang memiliki service, network, volume, dan healthcheck.
- Mengelola lifecycle aplikasi dengan docker compose up, ps, logs, stop, start, down, dan down -v.

## Arsitektur Laboratorium dan Prasyarat Lingkungan

Pada Linux atau Ubuntu WSL di Windows:

```bash
mkdir -p ~/docker-lab/bab-3/app
mkdir -p ~/docker-lab/bab-3/html
cd ~/docker-lab/bab-3
```

![arsitektur](assets/bab-03/arsitektur.png)

Struktur akhirnya:

```text
bab-3/
├── compose.yaml
├── nginx.conf
├── html/
│   └── index.html
└── app/
    ├── Dockerfile
    ├── requirements.txt
    └── app.py
```

## Langkah Praktikum Eksploratif

### 1. Menulis `compose.yaml`

Buka editor Nano:

```bash
nano compose.yaml
```

Pada Windows dengan Visual Studio Code dan WSL, dapat menggunakan:

```bash
code compose.yaml
```

Tuliskan isi berikut. Gunakan spasi, bukan tab.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - frontend
    depends_on:
      - app

  app:
    build:
      context: ./app
    environment:
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: labdb
      DB_USER: labuser
      DB_PASS: labpass123
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: labdb
      POSTGRES_USER: labuser
      POSTGRES_PASSWORD: labpass123
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U labuser -d labdb
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pg-data:

networks:
  frontend:
  backend:
```

Pemetaan port menggunakan:

```yaml
- "127.0.0.1:8080:80"
```

Konfigurasi tersebut membatasi akses Nginx hanya dari laptop lokal. Bentuk pada buku, `"8080:80"`, dapat membuka layanan pada seluruh interface jaringan host.

![praktikum 1](assets/bab-03/praktikum-01.png)

### 2. Membuat Aplikasi Flask

Buat `app/requirements.txt`:

```bash
nano app/requirements.txt
```

Isi:

```text
Flask==3.1.2
psycopg[binary]==3.2.9
gunicorn==23.0.0
```

![praktikum 2](assets/bab-03/praktikum-02a.png)

Buat `app/app.py`:

```bash
nano app/app.py
```

Isi:

```python
import os

import psycopg
from flask import Flask, jsonify

app = Flask(__name__)


def database_connection():
    return psycopg.connect(
        host=os.environ["DB_HOST"],
        port=os.getenv("DB_PORT", "5432"),
        dbname=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASS"],
    )


@app.get("/")
def index():
    try:
        with database_connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT version();")
                database_version = cursor.fetchone()[0]

        return jsonify(
            status="ok",
            message="Nginx, Flask, dan PostgreSQL berhasil terhubung",
            database=database_version,
        )
    except Exception as error:
        return jsonify(
            status="error",
            message="Koneksi database gagal",
            detail=str(error),
        ), 500


@app.get("/health")
def health():
    try:
        with database_connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT 1;")
                cursor.fetchone()

        return jsonify(status="healthy"), 200
    except Exception:
        return jsonify(status="unhealthy"), 503
```

![praktikum 2](assets/bab-03/praktikum-02b.png)

### 3. Membuat Dockerfile Aplikasi

Buat `app/Dockerfile`:

```bash
nano app/Dockerfile
```

Isi:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --system --uid 10001 appuser
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

`USER appuser` memastikan aplikasi tidak berjalan sebagai root.

![praktikum 3](assets/bab-03/praktikum-03.png)

### 4. Membuat Konfigurasi Nginx

Buat `nginx.conf`:

```bash
nano nginx.conf
```

Isi:

```nginx
upstream flask_backend {
    server app:5000;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://flask_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    location = /static.html {
        root /usr/share/nginx/html;
    }
}
```

Nama `app` pada `server app:5000` berasal dari nama service Compose. Docker menyediakan resolusi DNS internal sehingga alamat IP container tidak perlu ditulis manual.

![praktikum 4](assets/bab-03/praktikum-04.png)

### 5. Membuat Halaman Statis Opsional

```bash
nano html/index.html
```

Isi:

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Laboratorium Docker Compose</title>
</head>
<body>
    <h1>Docker Compose Bab 3</h1>
    <p>Bind mount Nginx berhasil digunakan.</p>
</body>
</html>
```

File tersebut dapat diakses melalui:

```text
http://localhost:8080/static.html
```

![praktikum 5](assets/bab-03/praktikum-05.png)

### 6. Memvalidasi Compose

Sebelum menjalankan container, periksa struktur YAML:

```bash
docker compose config
```

PASS ditandai dengan tampilnya konfigurasi akhir tanpa pesan galat. Jika terdapat kesalahan seperti berikut:

```text
yaml: line 12: mapping values are not allowed
```

biasanya penyebabnya adalah:

* penggunaan tab;
* indentasi tidak konsisten;
* tanda titik dua hilang;
* isi konfigurasi ditempatkan pada level yang salah.

![praktikum 6](assets/bab-03/praktikum-06a.png)

Periksa juga service yang akan dibuat:

```bash
docker compose config --services
```

Keluaran yang diharapkan:

```text
web
app
db
```

![praktikum 6](assets/bab-03/praktikum-06b.png)

### 7. Menjalankan Stack

```bash
docker compose up -d --build
```

Periksa status:

```bash
docker compose ps
```

Keluaran konseptualnya:

```text
NAME          SERVICE   STATUS
bab-3-web-1   web       Up
bab-3-app-1   app       Up
bab-3-db-1    db        Up (healthy)
```

Nama container dapat berbeda karena Compose menambahkan nama project.

![praktikum 7](assets/bab-03/praktikum-07.png)

### 8. Menguji Aplikasi

```bash
curl http://localhost:8080/
```

Keluaran yang diharapkan:

```json
{
  "database": "PostgreSQL 16...",
  "message": "Nginx, Flask, dan PostgreSQL berhasil terhubung",
  "status": "ok"
}
```

Uji health endpoint:

```bash
curl -i http://localhost:8080/health
```

Uji halaman statis:

```bash
curl http://localhost:8080/static.html
```

![praktikum 8](assets/bab-03/praktikum-08a.png)

![praktikum 8](assets/bab-03/praktikum-08b.png)

![praktikum 8](assets/bab-03/praktikum-08c.png)

![praktikum 8](assets/bab-03/praktikum-08d.png)

### 9. Memeriksa Log

```bash
docker compose logs --tail 100
```

![praktikum 9](assets/bab-03/praktikum-09a.png)

Untuk mengikuti log secara real-time:

```bash
docker compose logs -f
```

![praktikum 9](assets/bab-03/praktikum-09b.png)

> Perintah `docker compose logs -f` tidak akan berhenti sendiri dan harus dihentikan secara manual menggunakan `Ctrl + C`.

Log service tertentu:

```bash
docker compose logs app
docker compose logs db
docker compose logs web
```

![praktikum 9](assets/bab-03/praktikum-09c.png)

### 10. Menghentikan Lingkungan

Menghapus container dan network, tetapi mempertahankan data PostgreSQL:

```bash
docker compose down
```

Menghapus container, network, sekaligus volume PostgreSQL:

```bash
docker compose down -v
```

Perintah kedua bersifat destruktif karena data pada `pg-data` akan dihapus.

![praktikum 10](assets/bab-03/praktikum-10.png)