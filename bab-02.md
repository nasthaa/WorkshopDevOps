<a id="bab-02"></a>

# Bab 2: Konsep Container dan Instalasi Docker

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

Topik utama: containerization, Docker Engine, Docker CLI, Docker Desktop, Dockerfile, image layer.

## Tujuan Pembelajaran dan Kompetensi Utama

- Menjelaskan perbedaan virtual machine dan container dari sisi isolasi, ukuran, startup time, dan overhead.
- Mengidentifikasi komponen Docker: client, daemon, registry, image, ontainer, network, dan volume.
- Menginstal Docker Engine pada Ubuntu serta Docker Desktop pada Windows berbasis WSL2.
- Menjalankan container pertama, melakukan inspeksi image, melihat log, dan membangun image custom sederhana.

## Arsitektur Laboratorium dan Prasyarat Lingkungan

Gunakan satu direktori kerja per bab agar file konfigurasi, volume bind mount, dan laporan mudah dipisahkan. Jalankan perintah cleanup setelah praktikum selesai, terutama jika port yang sama digunakan pada bab berikutnya.

```bash
mkdir -p ~/docker-lab/bab-2
cd ~/docker-lab/bab-2
```

![arsitektur](assets/bab-02/arsitektur.png)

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

![praktikum 1](assets/bab-02/praktikum-01a.png)

> Saat menjalankan perintah `curl ... | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`, muncul prompt `File '/etc/apt/keyrings/docker.gpg' exists. Overwrite? (y/N)`. Prompt ini muncul karena file kunci GPG Docker sudah ada di sistem, yang mengindikasikan bahwa langkah penambahan repositori Docker pernah dilakukan sebelumnya. Setelah menjawab N, gpg meminta nama file baru, sehingga proses saya batalkan dengan `Ctrl+C` dan muncul pesan `gpg: signal Interrupt caught ... exiting`. Pesan ini hanya akibat pembatalan manual, bukan error.  
> 
> Untuk mendiagnosis apakah Docker memang sudah terpasang, saya menjalankan `docker pull nginx:1.26` tanpa `sudo`. Perintah berhasil dan image terunduh, sehingga terbukti Docker Engine sudah terpasang, daemon aktif, dan user saya sudah punya akses ke daemon. Karena itu langkah instalasi (unduh kunci GPG, tambah repositori, apt install, usermod) saya lewati dan praktikum dilanjutkan dari `docker version` dan `docker run hello-world`.

![praktikum 1](assets/bab-02/praktikum-01b.png)

![praktikum 1](assets/bab-02/praktikum-01c.png)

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

![praktikum 2](assets/bab-02/praktikum-02a.png)

![praktikum 2](assets/bab-02/praktikum-02b.png)
 
![praktikum 2](assets/bab-02/praktikum-02c.png)

> Error terjadi karena sudah ada container bernama `ubuntu-test` di mesin, kemungkinan sisa dari percobaan praktikum sebelumnya. Nama container harus unik, jadi Docker menolak membuat yang baru. Untuk memastikannya jalankan perintah `docker ps -a --filter name=ubuntu-test`.

![praktikum 2](assets/bab-02/praktikum-02d.png)

### 3. Dockerfile Custom Web Statis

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

![praktikum 3](assets/bab-02/praktikum-03a.png)

> Saat menjalankan `docker run -d --name pens-app -p 9090:80 pens-web:1.0`, muncul error `Bind for 127.0.0.1:9090 failed: port is already allocated`. Artinya port `9090` di host bentrok karena sudah dipakai oleh proses lain.  
> Container `pens-app` yang gagal saya hapus dengan `docker rm -f pens-app` lalu dijalankan ulang, tetapi port `9090` masih bentrok. Karena itu port host diganti menjadi `9091` dengan perintah `docker run -d --name pens-app -p 9091:80 pens-web:1.0`. Container berhasil berjalan dan `curl http://localhost:9091` menampilkan halaman "Docker Lab PENS". 
> 
> **Risiko dan rekomendasi:**  
> Port host dipakai bersama oleh semua container, sehingga publikasi port yang tidak terkoordinasi mudah menimbulkan bentrok. Pada lingkungan production-like, port sebaiknya dialokasikan dan didokumentasikan, atau service internal tidak dipublikasikan ke host dan diakses lewat network Docker atau reverse proxy.

![praktikum 3](assets/bab-02/praktikum-03b.png)

![praktikum 3](assets/bab-02/praktikum-03c.png)

## Verifikasi dan Skenario Pengujian

- [x] Docker Engine aktif dan docker version menampilkan Client serta Server.
![verifikasi 1](assets/bab-02/verifikasi-01.png)
- [x] User non-root dapat menjalankan docker ps tanpa sudo.
![verifikasi 2](assets/bab-02/verifikasi-02.png)
- [x] Container Nginx dapat diakses dari browser melalui port host.
![verifikasi 3](assets/bab-02/praktikum-02b.png)
![verifikasi 3](assets/bab-02/praktikum-03c.png)
- [x] Image pens-web:1.0 berhasil dibangun dan dijalankan.
![verifikasi 4](assets/bab-02/verifikasi-04.png)
- [x] Mahasiswa dapat menjelaskan perbedaan EXPOSE dan -p.
> - Instruksi `EXPOSE 80` pada Dockerfile merupakan metadata yang mendokumentasikan port aplikasi (instruksi tersebut tidak otomatis membuka port ke luar host). Sedangkan, opsi `-p` adalah perintah deklarasi ports pada Compose untukmembuat pemetaan dari alamat dan port host ke port container, sehingga bisa diakses dari luar.

## Evaluasi dan Latihan Mandiri

1. Mengapa penggunaan tag latest tidak dianjurkan untuk deployment yang harus reproducible?
> - Penggunaan `latest` tidak diajurkan karena tag adalah nama yang dapat dipindahkan untuk menunjuk versi lain sehingga tag memudahkan manusia, tetapi tidak cukup untuk reproduksibilitas yang kuat. Sebagai solusinya, penggunaan base image dengan tag spesifik mengurangi ambiguitas dibanding latest, sementara pinning digest mengikat build pada content tertentu sehingga perubahan dilakukan secara sadar, terversi, dan dapat diverifikasi.
2. Jelaskan peran containerd dan runc dalam arsitektur Docker.
> - `containerd` berfungsi menerima delegasi dari Docker Daemon untuk mengelola keseluruhan lifecycle container, sedangkan `runc` merupakan low-level runtime ang bertugas membuat proses container sesuai dengan OCI Runtime Specification.
3. Apa konsekuensi keamanan dari memasukkan user ke group docker?
> - Konsekuensi keamanannya adalah keanggotaan dalam group docker memberikan kemampuan yang pada praktiknya setara dengan akses root, karena pengguna dapat menjalankan container privileged atau memasang filesystem host dan akses ke socket daemon harus dibatasi.
4. Bandingkan layer image nginx:1.26-alpine dan image custom yang Anda buat.
> - Image `nginx:1.26-alpine` berfungsi sebagai base image dasar yang memuat kumpulan layer filesystem resmi dari sistem operasi Alpine Linux beserta binary dan konfigurasi standar web server Nginx 1.26.
> - Image custom (`pens-web:1.0`) mewarisi seluruh layer read-only milik nginx:1.26-alpine secara utuh (tanpa menyalin ulang isinya), lalu menambahkan satu layer baru di atasnya yang hanya menyimpan perubahan lokal berupa penyalinan file index.html (COPY index.html /usr/share/nginx/html/index.html) serta pembaruan metadata (LABEL, EXPOSE, CMD) sesuai instruksi dalam Dockerfile
5. Kapan sebaiknya memilih VM daripada container?
> - Ketika membutuhkan tingkat isolasi dan boundary keamanan yang lebih kuat, serta ketika membutuhkan Multi-OS dan workload legacy.