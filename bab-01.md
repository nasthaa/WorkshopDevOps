<a id="bab-01"></a>

# Bab 1: Fondasi Teoretis dan Kerangka Kerja DevSecOps  

<div>
    <table style="border: none !important; border-collapse: collapse;">
        <tr style="border: none !important; background-color: transparent !important;">
              <td align="center" style="border: none !important; padding-right: 20px;">
                    <img src="assets/logo-pens.png" width="120">
              </td>
              <td width="80" style="border: none !important; vertical-align: middle;">
                    Nama <br><br>
                    Kelas <br><br>
                    NRP
              </td>
              <td style="border: none !important; vertical-align: middle;">
                    : Nur Aini Agusthina <br><br>
                    : 3 S.Tr. Teknik Informatika B <br><br>
                    : 3124600050
              </td>
        </tr>
    </table>
        
**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.
</div>

Topik utama: evolusi DevOps menuju DevSecOps, tanggung jawab bersama, shift-left dan shift-right, manajemen risiko, secure software development framework, software supply chain, security gate, bukti jaminan, serta pengukuran kematangan.

## Tujuan Pembelajaran dan Kompetensi Utama

- Menjelaskan DevSecOps sebagai sistem sosio-teknis, bukan sekadar penambahan alat pemindai ke pipeline.
- Memetakan praktik DevSecOps ke kelompok praktik NIST SSDF, panduan OWASP, dan jaminan rantai pasok SLSA.
- Membedakan shift-left, shift-right, security gate, waiver berbasis risiko, serta evidence yang dapat diaudit.
- Menyusun baseline laboratorium dan kriteria keberhasilan eksperimen yang aman, legal, dan dapat direplikasi.

## Langkah Praktikum Eksploratif

### Menetapkan Baseline Laboratorium

Praktikum ini membuat direktori kerja tunggal dan merekam versi komponen. Rekaman versi diperlukan karena hasil scan dan perilaku tool dapat berubah. Jalankan pada host Linux/VM yang memang disiapkan untuk laboratorium.

```bash
mkdir -p ~/bab-1/{app,policy,reports,sbom,keys}
cd ~/bab-1
docker version
docker compose version
git --version
openssl version
curl --version
docker info --format '{{json .SecurityOptions}}'
```

![praktikum](assets/bab-01/praktikum.png)

> Rangkaian perintah ini berfungsi untuk membangun lingkungan kerja yang terstruktur sekaligus mencatat *baseline* teknis sistem. Dokumentasi versi dan kapabilitas keamanan *host* di awal sangat krusial agar seluruh hasil pengujian dan pemindaian kerentanan di tahap berikutnya bersifat konsisten, akurat, serta dapat direproduksi kembali.
> * `mkdir -p ~/bab-1/{app,policy,reports,sbom,keys}`: Membuat struktur folder kerja terpusat untuk memisahkan kode aplikasi, aturan kebijakan, hasil laporan scan, inventaris komponen (SBOM), dan kunci kriptografi.
> * `cd ~/bab-1`: Berpindah masuk ke direktori utama laboratorium agar seluruh aktivitas selanjutnya terisolasi di satu ruang kerja.
> * `docker version`: Memastikan Docker Engine terpasang dan akun pengguna memiliki izin akses ke Docker daemon tanpa error.
> * `docker compose version`: Memverifikasi bahwa fitur orkestrasi multi-container menggunakan plugin versi 2 (`v2`) yang aktif dan didukung.
> * `git --version`: Memastikan sistem kontrol versi tersedia untuk melacak perubahan kode dan konfigurasi.
> * `openssl version`: Memastikan utilitas kriptografi tersedia untuk kebutuhan pembuatan sertifikat, *hashing*, atau penandatanganan digital (*signing*).
? * `curl --version`: Memastikan alat transfer data via baris perintah siap digunakan untuk mengunduh dependensi atau menguji endpoint API.
> * `docker info --format '{{json .SecurityOptions}}'`: Mengecek mekanisme keamanan bawaan yang didukung oleh kernel host dan daemon Docker (seperti AppArmor, SELinux, atau seccomp) dalam format JSON.  

## Verifikasi dan Skenario Pengujian

- [x] Docker daemon dapat diakses oleh akun praktikum dan docker compose menggunakan plugin.
![verifikasi 1](assets/bab-01/verifikasi-01.png)
- [x] Direktori reports, sbom, dan keys tidak dipublikasikan sebagai web root.
![verifikasi 2](assets/bab-01/verifikasi-02.png)
- [x] SecurityOptions menampilkan mekanisme host yang tersedia; hasil berbeda antardistribusi harus dicatat.
![verifikasi 3](assets/bab-01/verifikasi-03.png)
- [x] Pembaca menulis satu paragraf threat statement: aset, aktor ancaman, jalur serangan, dan dampak.
![verifikasi 4](assets/bab-01/verifikasi-04.png)

## Evaluasi dan Latihan Mandiri

1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?
> * Karena DevSecOps bukan sekadar penambahan scanner pada pipeline, melainkan sebuah sistem sosio-teknis di mana  hasil delivery dibentuk oleh interaksi manusia, proses, arsitektur, alat, dan kebijakan, sehingga tool yang baik tidak dapat mengompensasi tujuan yang saling bertentangan. Selain itu, secara kerangka kerja, DevSecOps merupakan pendekatan pengembangan dan pengoperasian perangkat lunak yang mengintegrasikan keamanan ke dalam keputusan, alur kerja, otomasi, dan tanggung jawab sepanjang siklus hidup sistem.
2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?
> * Evidence yang membedakannya adalah evidence as product atau artefak keluaran keamanan yang dapat digunakan oleh mesin (machine-readable) dan manusia (human-readable), bukan sekadar screenshot yang  tidak cukup sebagai sumber kebenaran karena sulit diproses ulang dan dapat kehilangan konteks.
3. Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan?
> * Prinsip shared responsibility mendistribusikan keputusan keamanan kepada pihak yang memiliki konteks teknis paling kuat, di mana yang dibagi adalah akuntabilitas terhadap hasil, bukan duplikasi tugas. 

## Kesimpulan

DevSecOps adalah mekanisme pengelolaan risiko dan evidence pada sistem delivery. Otomasi, budaya, tata kelola, dan teknik keamanan harus berkembang bersama. Baseline yang dicatat pada bab ini menjadi acuan untuk seluruh eksperimen berikutnya.
