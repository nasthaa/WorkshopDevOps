<a id="bab-02"></a>

# Bab 2: Konsep Container dan Instalasi Docker

Topik utama: containerization, Docker Engine, Docker CLI, Docker Desktop, Dockerfile, image layer.

## Tujuan Pembelajaran dan Kompetensi Utama

**Setelah menyelesaikan bab ini, pembaca diharapkan mampu:**

1. Menjelaskan perbedaan virtual machine dan container dari sisi isolasi, ukuran, startup time, dan overhead.

2. Mengidentifikasi komponen Docker: client, daemon, registry, image, container, network, dan volume.

3. Menginstal Docker Engine pada Ubuntu serta Docker Desktop pada Windows berbasis WSL2.

4. Menjalankan container pertama, melakukan inspeksi image, melihat log, dan membangun image custom sederhana.

## Arsitektur Laboratorium dan Prasyarat Lingkungan

Gunakan satu direktori kerja per bab agar file konfigurasi, volume bind mount, dan laporan mudah dipisahkan. Jalankan perintah cleanup setelah praktikum selesai, terutama jika port yang sama digunakan pada bab berikutnya.

```bash
mkdir -p ~/docker-lab/bab-2
cd ~/docker-lab/bab-2
```

![arsitektur](assets/bab-2/arsitektur.png)

## Langkah Praktikum Eksploratif

### 1. Instalasi Docker Engine Ubuntu

Jalankan langkah berikut secara berurutan, lalu verifikasi hasil sebelum melanjutkan ke sub-langkah berikutnya.

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg |   sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" |   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
newgrp docker
docker version
docker run hello-world
```

![praktikum 1](assets/bab-2/praktikum-01a.png)

> Saat menjalankan perintah `curl ... | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`, muncul prompt `File '/etc/apt/keyrings/docker.gpg' exists. Overwrite? (y/N)`. Prompt ini muncul karena file kunci GPG Docker sudah ada di sistem, yang mengindikasikan bahwa langkah penambahan repositori Docker pernah dilakukan sebelumnya. Setelah menjawab N, gpg meminta nama file baru, sehingga proses saya batalkan dengan `Ctrl+C` dan muncul pesan `gpg: signal Interrupt caught ... exiting`. Pesan ini hanya akibat pembatalan manual, bukan error.  
> Untuk mendiagnosis apakah Docker memang sudah terpasang, saya menjalankan `docker pull nginx:1.26` tanpa `sudo`. Perintah berhasil dan image terunduh, sehingga terbukti Docker Engine sudah terpasang, daemon aktif, dan user saya sudah punya akses ke daemon. Karena itu langkah instalasi (unduh kunci GPG, tambah repositori, apt install, usermod) saya lewati dan praktikum dilanjutkan dari `docker version` dan `docker run hello-world`.

![praktikum 1](assets/bab-2/praktikum-01b.png)

![praktikum 1](assets/bab-2/praktikum-01c.png)

### 2. Container Nginx dan Ubuntu interaktif

Jalankan langkah berikut secara berurutan, lalu verifikasi hasil sebelum melanjutkan ke sub-langkah berikutnya.

```bash
docker pull nginx:1.26
docker run -d --name web-public -p 8080:80 nginx:1.26
docker ps
docker logs --tail 20 web-public
curl http://localhost:8080
docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash
cat /etc/os-release
exit
docker rm -f web-public ubuntu-test
```
> `docker pull nginx:1.26` tidak perlu diulang, karena sudah berhasil tadi.

![praktikum 2](assets/bab-2/praktikum-02a.png)

![praktikum 2](assets/bab-2/praktikum-02b.png)
 
![praktikum 2](assets/bab-2/praktikum-02c.png)

> Error terjadi karena sudah ada container bernama `ubuntu-test` di mesin, kemungkinan sisa dari percobaan praktikum sebelumnya. Nama container harus unik, jadi Docker menolak membuat yang baru. Untuk memastikannya jalankan perintah `docker ps -a --filter name=ubuntu-test`.

![praktikum 2](assets/bab-2/praktikum-02d.png)

### 3. Dockerfile custom web statis

Jalankan langkah berikut secara berurutan, lalu verifikasi hasil sebelum melanjutkan ke sub-langkah berikutnya.

```dockerfile
mkdir -p ~/docker-lab/custom-web && cd ~/docker-lab/custom-web
cat > index.html << 'EOF'
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan.</p>
EOF
cat > Dockerfile << 'EOF'
FROM nginx:1.26-alpine
LABEL maintainer="admin@pens.ac.id"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF
docker build -t pens-web:1.0 .
docker run -d --name pens-app -p 9090:80 pens-web:1.0
curl http://localhost:9090
```

![praktikum 3](assets/bab-2/praktikum-03a.png)

> Saat menjalankan `docker run -d --name pens-app -p 9090:80 pens-web:1.0`, muncul error `Bind for 127.0.0.1:9090 failed: port is already allocated`. Artinya port `9090` di host bentrok karena sudah dipakai oleh proses lain.  
> Container `pens-app` yang gagal saya hapus dengan `docker rm -f pens-app` lalu dijalankan ulang, tetapi port `9090` masih bentrok. Karena itu port host diganti menjadi `9091` dengan perintah `docker run -d --name pens-app -p 9091:80 pens-web:1.0`. Container berhasil berjalan dan `curl http://localhost:9091` menampilkan halaman "Docker Lab PENS". 
> 
> **Risiko dan rekomendasi:**  
> Port host dipakai bersama oleh semua container, sehingga publikasi port yang tidak terkoordinasi mudah menimbulkan bentrok. Pada lingkungan production-like, port sebaiknya dialokasikan dan didokumentasikan, atau service internal tidak dipublikasikan ke host dan diakses lewat network Docker atau reverse proxy.

![praktikum 3](assets/bab-2/praktikum-03b.png)

![praktikum 3](assets/bab-2/praktikum-03c.png)

## Verifikasi dan Skenario Pengujian

- [x] Docker Engine aktif dan docker version menampilkan Client serta Server.
![verifikasi 1](assets/bab-2/verifikasi-01.png)
- [x] User non-root dapat menjalankan docker ps tanpa sudo.
![verifikasi 2](assets/bab-2/verifikasi-02.png)
- [x] Container Nginx dapat diakses dari browser melalui port host.
![verifikasi 3](assets/bab-2/praktikum-02b.png)
![verifikasi 3](assets/bab-2/praktikum-03c.png)
- [x] Image pens-web:1.0 berhasil dibangun dan dijalankan.
![verifikasi 4](assets/bab-2/verifikasi-04.png)
- [x] Mahasiswa dapat menjelaskan perbedaan EXPOSE dan -p.
> Instruksi `EXPOSE 80` pada Dockerfile merupakan metadata yang mendokumentasikan port aplikasi (instruksi tersebut tidak otomatis membuka port ke luar host). Sedangkan, opsi `-p` adalah perintah deklarasi ports pada Compose untukmembuat pemetaan dari alamat dan port host ke port container, sehingga bisa diakses dari luar.

| Prinsip troubleshooting: Mulai dari status container, baca logs, cek network, cek volume, lalu validasi konfigurasi. Jangan langsung menghapus volume sebelum memahami apakah data masih dibutuhkan. |
| --- |

```bash
docker compose ps
docker compose logs --tail 100
curl -v http://localhost:8080
docker network ls
docker volume ls
docker inspect <container-name>
```

## Troubleshooting dan Analisis Hasil

| Gejala | Penyebab yang mungkin | Tindakan korektif |
| --- | --- | --- |
| Gate berbeda antara lokal dan pipeline | Versi tool, input efektif, atau konfigurasi tidak sama | Pin versi; simpan konfigurasi efektif dan identitas artefak. |
| Service sehat tetapi security gate gagal | Healthcheck hanya memeriksa availability | Tinjau policy, scan, identity, signature, dan evidence secara terpisah. |
| Evidence tidak dapat ditelusuri | Commit, digest, waktu, atau owner tidak dicatat | Gunakan manifest evidence dan metadata yang konsisten. |
| Deployment gagal dipulihkan | Rollback, backup, atau credential rotation belum diuji | Lakukan recovery exercise dan dokumentasikan hasilnya. |

## Evaluasi dan Latihan Mandiri

1. Mengapa penggunaan tag latest tidak dianjurkan untuk deployment yang harus reproducible?

2. Jelaskan peran containerd dan runc dalam arsitektur Docker.

3. Apa konsekuensi keamanan dari memasukkan user ke group docker?

4. Bandingkan layer image nginx:1.26-alpine dan image custom yang Anda buat.

5. Kapan sebaiknya memilih VM daripada container?

## Format Laporan Praktikum

Laporan Bab 2 dikumpulkan dalam PDF maksimum 5 halaman. Isi laporan harus menunjukkan bukti eksekusi, analisis, dan refleksi keamanan/operasional.

Bukti minimum:

- Screenshot docker compose ps atau docker ps yang menunjukkan service berjalan.

- Screenshot hasil curl/browser/API/dashboard sesuai target bab.

- Cuplikan log atau query yang membuktikan sistem bekerja.

Analisis wajib:

- Jelaskan satu masalah yang muncul dan cara Anda mendiagnosisnya.

- Jelaskan risiko keamanan atau operasional yang relevan pada bab ini.

- Berikan rekomendasi perbaikan bila lab ini akan dibawa ke production-like environment.
