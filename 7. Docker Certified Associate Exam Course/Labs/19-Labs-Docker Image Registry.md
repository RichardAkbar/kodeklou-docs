# Lab: Docker Image Registry

> **Course:** Docker Certified Associate Exam Course
> **Kategori:** Docker Images dan Registry
> **Tingkat:** Pemula
> **Topik:** Docker Image Registry
> **Lingkungan:** Linux Terminal / Ubuntu / KodeKloud Playground
> **Alat:** Docker, Docker Hub
> **Estimasi Durasi:** 60–90 menit
> **Status:** Belum Dimulai

---

## 1. Gambaran Umum Lab

Pada lab ini, kita akan mempraktikkan penggunaan Docker Image Registry menggunakan Docker CLI dan Docker Hub.

Kita akan melakukan pencarian Image, memahami kategori Image, memeriksa Image Tags, melihat daftar Image lokal, mengunduh Image dari Docker Hub, serta memverifikasi Image yang berhasil diunduh.

Lab ini berfokus pada proses pengelolaan Docker Images sebelum digunakan untuk menjalankan Container.

## 2. Skenario

Kamu adalah seorang Junior DevOps Engineer yang bertanggung jawab menyiapkan Docker Images untuk kebutuhan lingkungan pengembangan aplikasi.

Tim pengembang membutuhkan beberapa Image, termasuk Ubuntu dan HTTPD, yang harus tersedia secara lokal agar dapat digunakan ketika Container dijalankan.

Sebagai bagian dari pekerjaan tersebut, kamu diminta untuk:

1. Memeriksa Docker Environment.
2. Melihat daftar Image yang tersedia secara lokal.
3. Mencari Image melalui Docker Hub menggunakan Docker CLI.
4. Menyaring hasil pencarian berdasarkan Stars dan Official Status.
5. Memahami penggunaan Image Tags.
6. Mengunduh Image tanpa menjalankan Container.
7. Memverifikasi Image yang berhasil diunduh.

## 3. Tujuan Lab

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Memahami fungsi Docker Image Registry.
- Menggunakan Docker Hub untuk mencari Image.
- Membedakan Official Images dan kategori Image lainnya.
- Melakukan pencarian menggunakan `docker search`.
- Menggunakan opsi `--limit` dan `--filter`.
- Memahami penggunaan Image Tags.
- Melihat Image lokal menggunakan `docker image ls`.
- Mengunduh Image menggunakan `docker image pull`.
- Memverifikasi Image yang berhasil diunduh.

## 4. Persiapan Lingkungan

Pastikan beberapa persyaratan berikut sudah tersedia:

- Linux Terminal.
- Docker Engine sudah terpasang.
- Docker Daemon berjalan.
- Akses untuk menjalankan Docker Commands.
- Koneksi internet untuk mengakses Docker Hub.

Periksa versi Docker:

```bash
docker --version
```

Periksa informasi Docker Engine:

```bash
docker info
```

Pastikan kedua perintah dapat dijalankan tanpa kesalahan.

## 5. Arsitektur Lab

```mermaid
flowchart TD
    A[DevOps Engineer] --> B[Docker CLI]
    B --> C[Mencari Image]
    C --> D[Docker Hub Registry]
    D --> E[Memilih Image]
    E --> F[Docker Image Pull]
    F --> G[Docker Host]
    G --> H[Image Lokal]
    H --> I[Verifikasi Image]
    H --> J[Membuat Container]
```

**Penjelasan Arsitektur:**

- DevOps Engineer menjalankan perintah melalui Docker CLI.
- Docker CLI digunakan untuk mencari Image.
- Docker Hub menyediakan Image yang dibutuhkan.
- Docker mengunduh Image menggunakan perintah `docker image pull`.
- Image yang berhasil diunduh tersedia secara lokal pada Docker Host.
- Image lokal dapat digunakan untuk membuat Container.

---

## 6. Tahapan Praktik

### Task 1 — Memeriksa Docker Environment

**Tujuan:**

Memastikan Docker Engine sudah terpasang dan dapat digunakan.

**Langkah-langkah:**

1. Periksa versi Docker.
2. Periksa informasi Docker Engine.
3. Pastikan Docker Daemon berjalan.

**Perintah:**

```bash
docker --version
```

```bash
docker info
```

**Verifikasi:**

Pastikan kedua perintah berhasil dijalankan.

**Contoh Hasil:**

```text
Docker version XX.X.X
```

Pada perintah `docker info`, informasi Docker Engine akan ditampilkan.

**Bukti Dokumentasi:**

Ambil tangkapan layar terminal yang memperlihatkan hasil pemeriksaan versi Docker dan informasi Docker Engine.

---

### Task 2 — Melihat Image Lokal

**Tujuan:**

Mengetahui Docker Images yang sudah tersedia secara lokal.

**Langkah-langkah:**

1. Jalankan perintah untuk menampilkan Image lokal.
2. Perhatikan nama Repository.
3. Identifikasi Tag, Image ID, dan ukuran Image.

**Perintah:**

```bash
docker image ls
```

**Verifikasi:**

Pastikan Docker menampilkan daftar Image lokal.

**Contoh Hasil:**

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
ubuntu       latest    xxxxxxxxxxxx   2 weeks ago   78MB
```

Jika belum ada Image, daftar dapat terlihat kosong.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil `docker image ls`.

---

### Task 3 — Mencari Image di Docker Hub

**Tujuan:**

Mencari Image HTTPD menggunakan Docker CLI.

**Langkah-langkah:**

1. Jalankan pencarian Image HTTPD.
2. Perhatikan hasil pencarian.
3. Identifikasi informasi Image yang ditampilkan.

**Perintah:**

```bash
docker search httpd
```

**Verifikasi:**

Perhatikan informasi hasil pencarian seperti nama Image, deskripsi, jumlah Stars, dan status Official.

**Contoh Hasil:**

```text
NAME        DESCRIPTION              STARS
httpd       The Apache HTTP Server   ...
```

Hasil aktual dapat berbeda.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil pencarian `docker search httpd`.

---

### Task 4 — Membatasi Hasil Pencarian

**Tujuan:**

Memahami penggunaan opsi `--limit` untuk membatasi jumlah hasil pencarian.

**Langkah-langkah:**

1. Jalankan pencarian HTTPD.
2. Batasi hasil pencarian menjadi dua.
3. Bandingkan hasilnya dengan Task 3.

**Perintah:**

```bash
docker search httpd --limit 2
```

**Verifikasi:**

Pastikan Docker menampilkan maksimal dua hasil pencarian.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil pencarian dengan opsi `--limit`.

---

### Task 5 — Menyaring Image Berdasarkan Stars

**Tujuan:**

Mencari Image berdasarkan jumlah Stars.

**Langkah-langkah:**

1. Jalankan pencarian HTTPD.
2. Tambahkan penyaringan minimal 10 Stars.
3. Periksa hasil pencarian.

**Perintah:**

```bash
docker search httpd --filter stars=10
```

**Verifikasi:**

Perhatikan jumlah Stars pada hasil pencarian.

Hasil yang ditampilkan harus memenuhi batas minimal yang ditentukan.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil pencarian dengan penyaringan Stars.

---

### Task 6 — Mencari Official Images

**Tujuan:**

Menampilkan Official Images menggunakan Docker CLI.

**Langkah-langkah:**

1. Jalankan pencarian HTTPD.
2. Tambahkan penyaringan `is-official=true`.
3. Periksa hasil pencarian.

**Perintah:**

```bash
docker search httpd --filter is-official=true
```

**Verifikasi:**

Perhatikan kolom `OFFICIAL` pada hasil pencarian.

**Tantangan Tambahan:**

Gabungkan penyaringan Stars dan Official Status.

```bash
docker search httpd \
  --filter stars=10 \
  --filter is-official=true
```

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil pencarian Official Images dan hasil gabungan penyaringan.

---

### Task 7 — Memahami Image Tags

**Tujuan:**

Memahami penggunaan Tag bawaan dan Tag yang ditentukan secara eksplisit.

**Langkah-langkah:**

1. Unduh Image Ubuntu tanpa menentukan Tag.
2. Unduh Image Ubuntu menggunakan Tag `latest`.
3. Bandingkan kedua perintah.
4. Periksa Image yang tersedia secara lokal.

**Perintah:**

```bash
docker pull ubuntu
```

Kemudian:

```bash
docker pull ubuntu:latest
```

**Verifikasi:**

```bash
docker image ls
```

Pastikan Image Ubuntu tersedia secara lokal.

**Hal yang Perlu Diamati:**

- Kedua perintah menggunakan Tag yang sama.
- Jika Tag tidak ditentukan, Docker menggunakan `latest`.
- Tag `latest` ditentukan oleh pemelihara Image.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil `docker image ls` yang memperlihatkan Repository dan Tag Ubuntu.

---

### Task 8 — Mengunduh Image Tanpa Menjalankan Container

**Tujuan:**

Mengunduh Image HTTPD tanpa membuat atau menjalankan Container.

**Skenario:**

Tim pengembang membutuhkan Image HTTPD agar tersedia secara lokal sebelum digunakan untuk menjalankan aplikasi web.

**Langkah-langkah:**

1. Jalankan perintah untuk mengunduh Image HTTPD.
2. Tunggu proses pengunduhan selesai.
3. Periksa status hasil pengunduhan.

**Perintah:**

```bash
docker image pull httpd
```

**Verifikasi:**

Pastikan proses pengunduhan berhasil.

**Contoh Hasil:**

```text
Using default tag: latest
latest: Pulling from library/httpd
...
Status: Downloaded newer image for httpd:latest
docker.io/library/httpd:latest
```

Hasil aktual dapat berbeda.

**Bukti Dokumentasi:**

Ambil tangkapan layar terminal yang memperlihatkan proses pengunduhan hingga selesai.

---

### Task 9 — Memverifikasi Image yang Diunduh

**Tujuan:**

Memastikan Image Ubuntu dan HTTPD sudah tersedia secara lokal.

**Langkah-langkah:**

1. Tampilkan seluruh Image lokal.
2. Cari Repository Ubuntu.
3. Cari Repository HTTPD.
4. Periksa Tag dan Image ID.

**Perintah:**

```bash
docker image ls
```

Periksa informasi HTTPD:

```bash
docker image inspect httpd
```

**Verifikasi:**

Pastikan kedua Image tersedia pada Docker Host.

**Contoh Hasil:**

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
ubuntu       latest    xxxxxxxxxxxx   ...           ...
httpd        latest    xxxxxxxxxxxx   ...           ...
```

**Bukti Dokumentasi:**

Ambil tangkapan layar daftar Image lokal yang memperlihatkan Ubuntu dan HTTPD.

---

### Task 10 — Pengujian Negatif: Mengunduh Image yang Tidak Valid

**Tujuan:**

Memahami respons Docker ketika Image yang diminta tidak tersedia atau tidak dapat ditemukan.

**Langkah-langkah:**

1. Jalankan perintah pull menggunakan nama Image yang sengaja dibuat tidak valid.
2. Amati pesan kesalahan.
3. Identifikasi penyebab kegagalan.

**Perintah:**

```bash
docker image pull invalid-image-lab-xyz
```

**Verifikasi:**

Perintah seharusnya gagal karena Image dengan nama tersebut tidak tersedia pada Registry yang diakses.

**Contoh Hasil:**

```text
Error response from daemon:
pull access denied ...
```

Pesan kesalahan aktual dapat berbeda.

**Hal yang Perlu Dipahami:**

Kegagalan pull tidak selalu berarti Image tidak tersedia.

Penyebab lainnya dapat berupa:

- Nama Repository salah.
- Tag Image tidak tersedia.
- Repository bersifat privat.
- Pengguna tidak memiliki akses.
- Terjadi masalah koneksi ke Registry.

**Bukti Dokumentasi:**

Ambil tangkapan layar pesan kesalahan dari pengujian negatif.

---

## 7. Tantangan Tambahan

### Tantangan — Menyiapkan Image untuk Lingkungan Pengembangan

**Skenario:**

Tim pengembang membutuhkan dua Image untuk lingkungan pengembangan:

- Ubuntu untuk kebutuhan lingkungan Linux.
- HTTPD untuk kebutuhan server web.

**Tugas:**

1. Pastikan Image Ubuntu tersedia secara lokal.
2. Pastikan Image HTTPD tersedia secara lokal.
3. Periksa Tag masing-masing Image.
4. Periksa Image ID.
5. Tampilkan seluruh Image lokal.

**Perintah:**

```bash
docker image pull ubuntu
docker image pull httpd
docker image ls
```

**Hasil yang Diharapkan:**

Docker Host memiliki Image Ubuntu dan HTTPD secara lokal.

---

## 8. Pemecahan Masalah

| Permasalahan | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Docker Daemon tidak berjalan | Layanan Docker belum aktif | Periksa status Docker |
| Pencarian gagal | Masalah koneksi internet | Periksa koneksi jaringan |
| Pull gagal | Nama Image atau Tag salah | Periksa Repository dan Tag |
| Access denied | Repository privat atau akses tidak tersedia | Periksa autentikasi dan izin akses |
| Image tidak muncul | Image belum berhasil diunduh | Jalankan kembali perintah pull |

**Perintah Pemeriksaan:**

```bash
docker --version
```

```bash
docker info
```

```bash
docker image ls
```

```bash
docker search httpd
```

```bash
docker image inspect httpd
```

---

## 9. Pembersihan Lingkungan

Pada lab ini, Image Ubuntu dan HTTPD tidak perlu dihapus setelah praktik selesai karena keduanya dapat digunakan kembali pada latihan berikutnya.

Periksa Container yang tersedia:

```bash
docker container ls -a
```

**Peringatan:**

Jangan menghapus Image atau Container secara sembarangan pada lingkungan bersama seperti KodeKloud Playground.

Penghapusan Image dapat memengaruhi pekerjaan lain yang menggunakan Image tersebut.

---

## 10. Penerapan dalam Lingkungan Production

Dalam lingkungan Production, Docker Image Registry digunakan sebagai pusat distribusi Image untuk berbagai lingkungan.

Contoh alur kerja:

1. Pengembang membuat aplikasi.
2. Docker Image dibuat menggunakan Dockerfile.
3. Image diunggah ke Registry.
4. Pipeline CI/CD mengambil Image dari Registry.
5. Image digunakan untuk Deployment aplikasi.

Registry yang umum digunakan:

- Docker Hub.
- Amazon Elastic Container Registry (ECR).
- Google Container Registry.
- Azure Container Registry (ACR).

Hal yang perlu diperhatikan:

- Gunakan Image dari penerbit tepercaya.
- Periksa Tag sebelum melakukan Deployment.
- Hindari ketergantungan pada Tag `latest` untuk Deployment Production.
- Gunakan Private Registry jika Image hanya boleh diakses secara internal.
- Pastikan Image sesuai dengan kebutuhan aplikasi.

---

## 11. Dokumentasi Tangkapan Layar

Gunakan tangkapan layar berikut sebagai bukti implementasi lab untuk dokumentasi GitHub.

| No. | Nama Tangkapan Layar | Bukti yang Ditampilkan |
|---|---|---|
| 1 | Docker Version | Docker Engine berhasil diperiksa |
| 2 | Local Images | Daftar Image lokal |
| 3 | Docker Search | Hasil pencarian HTTPD |
| 4 | Search Limit | Hasil pencarian dengan batas |
| 5 | Stars Filter | Hasil penyaringan Stars |
| 6 | Official Images | Hasil penyaringan Official |
| 7 | Image Tags | Daftar Ubuntu beserta Tag |
| 8 | Docker Pull | Proses pengunduhan HTTPD |
| 9 | Image Verification | Ubuntu dan HTTPD tersedia secara lokal |
| 10 | Negative Test | Bukti kesalahan pengunduhan Image tidak valid |

### Panduan Pengambilan Tangkapan Layar

- Gunakan terminal Linux yang memperlihatkan perintah dan hasilnya.
- Pastikan tulisan dapat dibaca.
- Jangan memotong bagian penting dari hasil perintah.
- Hindari menampilkan Password, Token, atau Credential.
- Beri nama file secara berurutan.

### Struktur Folder Tangkapan Layar

```text
screenshots/
├── 01-docker-version.png
├── 02-local-images.png
├── 03-docker-search.png
├── 04-search-limit.png
├── 05-stars-filter.png
├── 06-official-images.png
├── 07-image-tags.png
├── 08-docker-pull.png
├── 09-image-verification.png
└── 10-negative-test.png
```

---

## 12. Daftar Penyelesaian

- [ ] Docker Engine berhasil diperiksa.
- [ ] Berhasil melihat Image lokal.
- [ ] Berhasil mencari Image HTTPD.
- [ ] Berhasil membatasi hasil pencarian.
- [ ] Berhasil menggunakan penyaringan Stars.
- [ ] Berhasil mencari Official Images.
- [ ] Memahami penggunaan Image Tags.
- [ ] Berhasil mengunduh Image Ubuntu.
- [ ] Berhasil mengunduh Image HTTPD.
- [ ] Berhasil memverifikasi Image lokal.
- [ ] Berhasil menjalankan pengujian negatif.
- [ ] Seluruh tangkapan layar dokumentasi sudah diambil.

## 13. Refleksi Lab

Setelah menyelesaikan praktik, jawablah pertanyaan berikut:

1. Apa fungsi Docker Image Registry?
2. Mengapa Docker Hub menjadi Registry bawaan Docker?
3. Apa perbedaan Official Images dan User Images?
4. Mengapa Tag `latest` perlu diperhatikan dalam lingkungan Production?
5. Apa perbedaan `docker search` dan `docker image ls`?
6. Mengapa kita menggunakan `docker image pull` sebelum menjalankan Container?

## 14. Referensi

- Docker Hub: https://hub.docker.com/
- Docker Documentation: https://docs.docker.com/
- Amazon ECR: https://aws.amazon.com/ecr/
- Google Container Registry: https://cloud.google.com/container-registry
- Azure Container Registry: https://azure.microsoft.com/services/container-registry/
- KodeKloud — Docker Certified Associate Exam Course