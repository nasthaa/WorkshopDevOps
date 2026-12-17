# Workshop DevOps

<img src="assets/logo-pens.png" width="120" align="left" hspace="8">

<pre>
    Nama  : Nur Aini Agusthina
    
    Kelas : 3 S.Tr. Teknik Informatika B
    
    NRP   : 3124600050
</pre>
<div clear="left"/>
        
**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.  

## Deskripsi

Repository ini merupakan dokumentasi kegiatan praktikum Workshop DevOps yang mencakup penerapan konsep dan teknologi DevOps serta DevSecOps. Pembahasan meliputi pengelolaan container, konfigurasi layanan, manajemen basis data, centralized logging, monitoring infrastruktur, keamanan container, hingga implementasi Identity and Access Management (IAM).

Dokumentasi disusun berdasarkan tahapan praktikum pada setiap bab, yang mencakup penjelasan materi, konfigurasi lingkungan, implementasi, penggunaan perintah, serta hasil pengujian.

## Daftar Materi Praktikum

| No. | Materi Praktikum | Dokumentasi |
|:---:|---|---|
| 1 | Fondasi Teoretis dan Kerangka Kerja DevSecOps | [Bab 01](bab-01.md) |
| 2 | Konsep Container dan Instalasi Docker | [Bab 02](bab-02.md) |
| 3 | Docker Network, Volume, Bind Mount, tmpfs, dan Compose | [Bab 03](bab-03.md) |
| 4 | Konfigurasi Nginx, Apache, Flask, dan TLS menggunakan Docker Compose | [Bab 04](bab-04.md) |
| 5 | PostgreSQL, pgAdmin, Volume, Backup, dan Restore | [Bab 05](bab-05.md) |
| 6 | Centralized Logging menggunakan Fluent Bit dan PostgreSQL | [Bab 06](bab-06.md) |
| 7 | Resource Monitoring menggunakan Prometheus, cAdvisor, Node Exporter, dan Grafana | [Bab 07](bab-07.md) |
| 8 | Container Hardening, Secrets Management, Trivy, dan Private Registry | [Bab 08](bab-08.md) |
| 9 | Identity and Access Management (IAM), OIDC, PKCE, dan RBAC menggunakan Keycloak | [Bab 09](bab-09.md) |

## Dokumentasi Tambahan

Selain materi praktikum utama, repository ini juga memuat dokumentasi tambahan sebagai berikut.

| No. | Dokumentasi | Keterangan |
|:---:|---|---|
| 1 | [PMB Lab](pmb-lab.md) | Dokumentasi implementasi dan pengujian sistem PMB Lab. |
| 2 | [Set Proxmox](set-proxmox.md) | Dokumentasi konfigurasi lingkungan virtualisasi menggunakan Proxmox VE. |

## Teknologi dan Perangkat Lunak

Teknologi dan perangkat lunak yang digunakan dalam pelaksanaan praktikum meliputi:

1. **Containerization:** Docker dan Docker Compose.
2. **Web Server:** Nginx dan Apache.
3. **Backend:** Flask.
4. **Database Management:** PostgreSQL dan pgAdmin.
5. **Centralized Logging:** Fluent Bit.
6. **Monitoring:** Prometheus, PromQL, Grafana, cAdvisor, dan Node Exporter.
7. **Container Security:** Trivy dan Docker Bench for Security.
8. **Identity and Access Management:** Keycloak, OAuth 2.0, OpenID Connect, PKCE, dan RBAC.
9. **Virtualization:** Proxmox VE.
10. **Version Control:** Git dan GitHub.

## Struktur Repository

```text
WorkshopDevOps/
├── assets/
│   ├── bab-01/
│   ├── bab-02/
│   ├── bab-03/
│   ├── bab-04/
│   ├── bab-05/
│   ├── bab-06/
│   ├── bab-07/
│   ├── bab-08/
│   ├── bab-09/
│   └── set-proxmox/
├── bab-01.md
├── bab-02.md
├── bab-03.md
├── bab-04.md
├── bab-05.md
├── bab-06.md
├── bab-07.md
├── bab-08.md
├── bab-09.md
├── pmb-lab.md
├── set-proxmox.md
└── README.md
```

Direktori `assets/` digunakan untuk menyimpan dokumentasi pendukung berupa gambar, tangkapan layar, dan diagram yang berkaitan dengan pelaksanaan praktikum pada setiap bab.

## Petunjuk Penggunaan

Untuk memperoleh dokumentasi praktikum, repository dapat diunduh atau disalin menggunakan perintah berikut:

```bash
git clone https://github.com/nasthaa/WorkshopDevOps.git
```

Selanjutnya, masuk ke direktori repository:

```bash
cd WorkshopDevOps
```

Dokumentasi setiap materi dapat diakses melalui berkas Markdown yang tersedia pada direktori utama repository.

## Penutup

Repository ini diharapkan dapat menjadi dokumentasi pelaksanaan praktikum Workshop DevOps sekaligus referensi dalam memahami penerapan konsep DevOps dan DevSecOps melalui implementasi berbagai teknologi dan perangkat lunak pendukung.
