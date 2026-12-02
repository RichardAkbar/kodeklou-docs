# Lab: Docker Image Registry and Operations

> **Course:** Docker Certified Associate Exam Course
> **Kategori:** Docker Images dan Registry
> **Tingkat:** Pemula
> **Topik:** Image Registry dan Operasi Docker Images
> **Lingkungan:** Linux Terminal / Ubuntu / KodeKloud Playground
> **Alat:** Docker Engine, Docker CLI, Docker Hub
> **Estimasi Durasi:** 90–120 menit
> **Status:** Belum Dimulai

---

## 1. Gambaran Umum Lab

Pada lab ini, kita akan mempraktikkan berbagai operasi Docker Images menggunakan Docker CLI dan Docker Hub.

Praktik mencakup pencarian Image, pengunduhan Image, pemberian Tag, pemeriksaan penggunaan penyimpanan, pengunggahan Image ke Docker Hub, pemeriksaan metadata Image, serta pemindahan Image menggunakan berkas TAR.

Kita juga akan mempelajari perbedaan antara menyimpan Docker Image dan mengekspor sistem berkas Container.

## 2. Skenario

Kamu adalah seorang Junior DevOps Engineer yang bertanggung jawab mengelola Docker Images untuk kebutuhan tim pengembangan aplikasi.

Tim membutuhkan Image HTTPD dan Alpine yang dapat digunakan dalam lingkungan pengembangan. Selain itu, tim ingin menyimpan salah satu Image ke Docker Hub agar dapat digunakan oleh anggota tim lainnya.

Kamu mendapatkan tugas untuk:

1. Memeriksa Docker Hub dan kategori Image.
2. Melihat Image yang tersedia secara lokal.
3. Mencari dan mengunduh Image HTTPD.
4. Mengunduh Image dengan Tag tertentu.
5. Membuat Tag tambahan.
6. Memeriksa penggunaan ruang penyimpanan Docker.
7. Mengunggah Image ke Docker Hub.
8. Menghapus Tag Image lokal.
9. Memeriksa riwayat dan metadata Image.
10. Menyimpan serta memuat kembali Image menggunakan TAR.
11. Mengekspor sistem berkas Container dan mengimpornya sebagai Image.

## 3. Tujuan Lab

Setelah menyelesaikan praktik ini, kamu diharapkan mampu:

- Menjelajahi Repository pada Docker Hub.
- Mencari Image menggunakan Docker CLI.
- Mengunduh Image dengan Tag tertentu.
- Memberikan Tag tambahan pada Image.
- Memahami penggunaan Image ID yang sama.
- Memeriksa penggunaan penyimpanan Docker.
- Melakukan autentikasi ke Docker Hub.
- Mengunggah Image menggunakan `docker push`.
- Menghapus Tag Image lokal.
- Memeriksa riwayat dan metadata Image.
- Menggunakan `docker image save` dan `docker image load`.
- Menggunakan `docker export` dan `docker image import`.
- Memahami perbedaan Image Save dan Container Export.

## 4. Persiapan Lingkungan

Pastikan tersedia:

- Linux Terminal.
- Docker Engine.
- Docker Daemon yang berjalan.
- Koneksi internet.
- Akun Docker Hub untuk Task Push.

Periksa Docker:

```bash
docker --version
```

Periksa Docker Engine:

```bash
docker info
```

Periksa akun Docker Hub:

https://hub.docker.com/

Catat username Docker Hub milik sendiri. Username tersebut akan digunakan pada Task Push.

**Catatan:** Jangan menuliskan password atau Access Token Docker Hub dalam dokumentasi maupun mengirimkannya melalui chat.

## 5. Arsitektur Lab

```mermaid
flowchart TD
    A[DevOps Engineer] --> B[Docker CLI]
    B --> C[Docker Hub]
    C --> D[Pull Image]
    D --> E[Local Docker Host]
    E --> F[Image Tag]
    F --> G[Docker Push]
    G --> C
    E --> H[Image Inspect]
    E --> I[Image History]
    E --> J[Image Save]
    J --> K[File TAR]
    K --> L[Image Load]
    E --> M[Container Export]
    M --> N[File TAR]
    N --> O[Image Import]
```

**Penjelasan:**

- Docker Hub digunakan sebagai tempat penyimpanan dan distribusi Image.
- Docker CLI digunakan untuk mengelola Image.
- Docker Host menyimpan Image secara lokal.
- Image dapat diberikan Tag dan diunggah ke Registry.
- Image dapat disimpan ke berkas TAR menggunakan `docker image save`.
- Sistem berkas Container dapat diekspor menggunakan `docker export`.

---

## 6. Tahapan Praktik

### Task 1 — Menjelajahi Docker Hub

**Tujuan:**

Memahami tampilan Repository dan kategori Image pada Docker Hub.

**Langkah-langkah:**

1. Buka browser.
2. Kunjungi Docker Hub.
3. Cari Image `httpd`.
4. Buka Repository HTTPD.
5. Periksa informasi yang tersedia.

**Alamat:**

https://hub.docker.com/

**Hal yang harus diperiksa:**

- Kategori Image.
- Supported Tags.
- Dockerfile.
- Arsitektur yang didukung.
- Informasi pembaruan Image.

**Verifikasi:**

Pastikan kamu dapat menemukan Repository HTTPD dan melihat daftar Supported Tags.

**Bukti Dokumentasi:**

Ambil tangkapan layar halaman Repository HTTPD yang memperlihatkan nama Image dan Supported Tags.

---

### Task 2 — Melihat Image Lokal

**Tujuan:**

Mengetahui Image yang sudah tersedia pada Docker Host.

**Langkah-langkah:**

1. Buka terminal.
2. Jalankan perintah untuk melihat Image lokal.
3. Identifikasi Repository, Tag, Image ID, dan Size.

**Perintah:**

```bash
docker image ls
```

Alternatif:

```bash
docker image list
```

**Verifikasi:**

Pastikan daftar Image berhasil ditampilkan.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil `docker image ls`.

---

### Task 3 — Mencari dan Mengunduh Image HTTPD

**Tujuan:**

Mencari Image melalui Docker CLI dan mengunduhnya dari Docker Hub.

**Langkah-langkah:**

1. Cari Image HTTPD.
2. Batasi hasil pencarian.
3. Gunakan filter Stars.
4. Cari Official Images.
5. Unduh Image HTTPD.

**Perintah pencarian:**

```bash
docker search httpd
```

Batasi hasil:

```bash
docker search --limit 2 httpd
```

Filter Stars:

```bash
docker search --filter stars=10 httpd
```

Filter Official Images:

```bash
docker search --filter stars=10 --filter is-official=true httpd
```

Unduh Image:

```bash
docker image pull httpd
```

**Verifikasi:**

```bash
docker image ls
```

Pastikan Image HTTPD tersedia secara lokal.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil pencarian dan proses pengunduhan HTTPD.

---

### Task 4 — Mengunduh Image dengan Tag Alpine

**Tujuan:**

Mengunduh variasi Image HTTPD menggunakan Tag tertentu.

**Langkah-langkah:**

1. Unduh Image HTTPD dengan Tag `alpine`.
2. Tunggu proses pengunduhan selesai.
3. Periksa daftar Image lokal.
4. Bandingkan Tag HTTPD yang tersedia.

**Perintah:**

```bash
docker pull httpd:alpine
```

Periksa Image:

```bash
docker image ls
```

**Verifikasi:**

Pastikan Image HTTPD dengan Tag `alpine` tersedia.

Contoh hasil:

```text
REPOSITORY   TAG       IMAGE ID       SIZE
httpd        latest    xxxxxxxxxxxx   ...
httpd        alpine    xxxxxxxxxxxx   ...
```

Hasil aktual dapat berbeda.

**Bukti Dokumentasi:**

Ambil tangkapan layar daftar Image yang memperlihatkan HTTPD dengan Tag `latest` dan `alpine`.

---

### Task 5 — Memberikan Tag Baru pada Image

**Tujuan:**

Memahami cara membuat Tag tambahan yang mengarah ke Image yang sama.

**Langkah-langkah:**

1. Gunakan Image `httpd:alpine`.
2. Berikan Tag baru bernama `kodekloudv1`.
3. Periksa daftar Image.
4. Bandingkan Image ID kedua Tag.

**Perintah:**

```bash
docker image tag httpd:alpine httpd:kodekloudv1
```

Periksa hasilnya:

```bash
docker image ls
```

**Verifikasi:**

Pastikan kedua Tag memiliki Image ID yang sama:

```text
httpd   alpine        IMAGE_ID_SAMA
httpd   kodekloudv1   IMAGE_ID_SAMA
```

**Hal yang perlu dipahami:**

Memberikan Tag baru tidak berarti membuat salinan Image secara terpisah.

Kedua Tag hanya menjadi referensi terhadap Image yang sama.

**Bukti Dokumentasi:**

Ambil tangkapan layar daftar Image yang memperlihatkan kedua Tag dan Image ID yang sama.

---

### Task 6 — Memeriksa Penggunaan Penyimpanan Docker

**Tujuan:**

Memeriksa penggunaan ruang penyimpanan oleh Image, Container, dan Volume.

**Langkah-langkah:**

1. Jalankan perintah pemeriksaan penyimpanan.
2. Perhatikan informasi penggunaan ruang.
3. Identifikasi penggunaan penyimpanan Image dan Container.

**Perintah:**

```bash
docker system df
```

**Verifikasi:**

Pastikan Docker menampilkan informasi penggunaan penyimpanan.

Informasi dapat mencakup:

- Images.
- Containers.
- Local Volumes.
- Build Cache.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil `docker system df`.

---

### Task 7 — Mengunggah Image ke Docker Hub

**Tujuan:**

Mengunggah Image HTTPD dengan Tag khusus ke akun Docker Hub.

**Prasyarat:**

- Memiliki akun Docker Hub.
- Image `httpd:kodekloudv1` tersedia secara lokal.
- Mengetahui username Docker Hub.

**Langkah 1 — Masuk ke Docker Hub**

```bash
docker login
```

Ikuti petunjuk autentikasi yang ditampilkan.

Jangan membagikan password atau Access Token.

**Langkah 2 — Memberikan Tag dengan Username**

Ganti `<username>` dengan username Docker Hub milik sendiri.

```bash
docker tag httpd:kodekloudv1 <username>/httpd:kodekloudv1
```

Contoh format:

```bash
docker tag httpd:kodekloudv1 username/httpd:kodekloudv1
```

**Langkah 3 — Mengunggah Image**

```bash
docker push <username>/httpd:kodekloudv1
```

**Langkah 4 — Memverifikasi Hasil**

```bash
docker image ls
```

Kemudian buka Docker Hub dan periksa Repository milik sendiri.

**Verifikasi:**

Pastikan Image berhasil diunggah dan muncul pada Repository Docker Hub.

**Bukti Dokumentasi:**

Ambil tangkapan layar:

1. Proses Docker Login yang berhasil tanpa memperlihatkan credential.
2. Proses Docker Push.
3. Repository Image pada Docker Hub.

---

### Task 8 — Menguji Kesalahan Docker Push

**Tujuan:**

Memahami alasan Docker Push dapat gagal ketika nama Repository tidak sesuai.

**Langkah-langkah:**

1. Pastikan Image `httpd:kodekloudv1` tersedia.
2. Jalankan Push tanpa namespace username.
3. Perhatikan pesan kesalahan.

**Perintah:**

```bash
docker push httpd:kodekloudv1
```

**Verifikasi:**

Pada skenario materi, perintah tersebut menghasilkan kesalahan akses karena nama Repository tidak menggunakan namespace akun Docker Hub.

Contoh pesan:

```text
requested access to the resource is denied
```

**Hal yang perlu dipahami:**

Format Repository untuk akun Docker Hub:

```text
username/imagename:tag
```

Setelah pengujian, pastikan Image yang benar sudah berhasil diunggah pada Task 7.

**Bukti Dokumentasi:**

Ambil tangkapan layar pesan kesalahan Docker Push.

---

### Task 9 — Menghapus Tag Image Lokal

**Tujuan:**

Memahami cara menghapus Tag Image dari Docker Host.

**Peringatan:**

Task ini menghapus Tag yang dibuat khusus untuk lab. Pastikan Image tersebut tidak digunakan untuk pekerjaan lain.

**Langkah-langkah:**

1. Periksa daftar Image.
2. Hapus Tag `httpd:kodekloudv1`.
3. Hapus Tag `httpd:alpine`.
4. Hapus Tag Repository milik sendiri jika sudah tidak dibutuhkan.
5. Periksa kembali daftar Image.

**Perintah:**

```bash
docker image rm httpd:kodekloudv1
```

Kemudian:

```bash
docker image rm httpd:alpine
```

Jika ingin menghapus Tag yang sudah diunggah:

```bash
docker image rm <username>/httpd:kodekloudv1
```

Periksa hasil:

```bash
docker image ls
```

**Verifikasi:**

Pastikan Tag yang dihapus sudah tidak muncul.

**Catatan:**

Menghapus Tag lokal tidak otomatis menghapus Repository yang sudah diunggah ke Docker Hub.

Penghapusan Repository pada Docker Hub dilakukan melalui pengaturan Repository di situs Docker Hub.

**Bukti Dokumentasi:**

Ambil tangkapan layar sebelum dan sesudah penghapusan Tag.

---

### Task 10 — Memeriksa Riwayat Image

**Tujuan:**

Melihat riwayat lapisan yang membentuk Docker Image.

**Langkah-langkah:**

1. Pastikan Image Ubuntu tersedia.
2. Jalankan perintah untuk melihat riwayat Image.
3. Periksa informasi lapisan yang ditampilkan.

**Perintah:**

```bash
docker image history ubuntu
```

**Verifikasi:**

Pastikan Docker menampilkan riwayat Image Ubuntu.

Informasi dapat mencakup:

- Lapisan Image.
- Perintah pembentuk lapisan.
- Ukuran lapisan.
- Informasi waktu pembuatan.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil `docker image history ubuntu`.

---

### Task 11 — Memeriksa Metadata Image

**Tujuan:**

Melihat informasi detail Docker Image dalam format JSON.

**Langkah-langkah:**

1. Pastikan Image HTTPD tersedia.
2. Jalankan perintah inspect.
3. Periksa informasi metadata yang ditampilkan.

**Perintah:**

```bash
docker image inspect httpd
```

Untuk menampilkan informasi tertentu, gunakan:

```bash
docker image inspect --format '{{.Id}}' httpd
```

**Verifikasi:**

Pastikan Docker menampilkan metadata Image.

Informasi yang dapat diperiksa mencakup:

- Image ID.
- Repository Tags.
- Konfigurasi Image.
- Metadata Image.
- Informasi lapisan Image.

**Bukti Dokumentasi:**

Ambil tangkapan layar hasil pemeriksaan metadata Image.

---

### Task 12 — Menyimpan Image ke Berkas TAR

**Tujuan:**

Menyimpan Docker Image ke dalam berkas TAR agar dapat dipindahkan ke Docker Host lain.

**Langkah-langkah:**

1. Unduh Image Alpine jika belum tersedia.
2. Simpan Image Alpine ke berkas TAR.
3. Periksa apakah berkas berhasil dibuat.

**Perintah:**

Unduh Image:

```bash
docker pull alpine:latest
```

Simpan Image:

```bash
docker image save alpine:latest -o alpine-latest.tar
```

Periksa berkas:

```bash
ls -lh alpine-latest.tar
```

**Verifikasi:**

Pastikan berkas `alpine-latest.tar` berhasil dibuat dan memiliki ukuran lebih dari nol.

**Bukti Dokumentasi:**

Ambil tangkapan layar proses penyimpanan dan hasil pemeriksaan berkas TAR.

---

### Task 13 — Menghapus dan Memuat Kembali Image

**Tujuan:**

Memahami proses pemulihan Docker Image dari berkas TAR.

**Peringatan:**

Pastikan Image Alpine sudah berhasil disimpan pada Task 12 sebelum menghapus Image lokal.

**Langkah-langkah:**

1. Hapus Image Alpine lokal.
2. Pastikan Image tidak lagi muncul.
3. Muat kembali Image dari berkas TAR.
4. Periksa hasil pemulihan.

**Perintah:**

Hapus Image:

```bash
docker image rm alpine:latest
```

Periksa:

```bash
docker image ls
```

Muat kembali Image:

```bash
docker image load -i alpine-latest.tar
```

Verifikasi:

```bash
docker image ls
```

**Verifikasi:**

Pastikan Image Alpine kembali tersedia secara lokal.

**Bukti Dokumentasi:**

Ambil tangkapan layar sebelum penghapusan, proses pemuatan kembali, dan hasil akhir.

---

### Task 14 — Mengekspor Sistem Berkas Container

**Tujuan:**

Mengekspor sistem berkas Container menjadi berkas TAR.

**Langkah-langkah:**

1. Jalankan Container Alpine.
2. Ekspor sistem berkas Container.
3. Periksa berkas TAR yang dihasilkan.

**Perintah:**

Jalankan Container:

```bash
docker container run -itd --name test alpine
```

Periksa Container:

```bash
docker container ls
```

Ekspor sistem berkas:

```bash
docker export test > test-container.tar
```

Periksa berkas:

```bash
ls -lh test-container.tar
```

**Verifikasi:**

Pastikan berkas `test-container.tar` berhasil dibuat.

**Bukti Dokumentasi:**

Ambil tangkapan layar Container yang berjalan dan proses ekspor sistem berkas.

---

### Task 15 — Mengimpor Sistem Berkas sebagai Image Baru

**Tujuan:**

Membuat Docker Image baru dari berkas hasil ekspor Container.

**Langkah-langkah:**

1. Pastikan `test-container.tar` tersedia.
2. Impor berkas TAR sebagai Image baru.
3. Periksa daftar Image lokal.

**Perintah:**

```bash
docker image import test-container.tar test-image:latest
```

Verifikasi:

```bash
docker image ls
```

**Verifikasi:**

Pastikan Image `test-image` dengan Tag `latest` muncul pada daftar Image lokal.

**Bukti Dokumentasi:**

Ambil tangkapan layar proses impor dan hasil `docker image ls`.

---

## 7. Tantangan Tambahan

### Tantangan — Memindahkan Image ke Docker Host Lain

**Skenario:**

Tim membutuhkan Image Alpine pada Docker Host yang tidak memiliki koneksi internet.

**Tugas:**

1. Pastikan Image Alpine tersedia.
2. Simpan Image menjadi berkas TAR.
3. Siapkan berkas untuk dipindahkan.
4. Muat berkas TAR pada Docker Host tujuan.
5. Verifikasi Image yang berhasil dimuat.

**Perintah utama:**

```bash
docker image save alpine:latest -o alpine-transfer.tar
```

Pada Docker Host tujuan:

```bash
docker image load -i alpine-transfer.tar
```

Verifikasi:

```bash
docker image ls
```

**Hasil yang Diharapkan:**

Image Alpine tersedia pada Docker Host tujuan tanpa perlu mengunduhnya langsung dari Docker Hub.

---

## 8. Pemecahan Masalah

| Permasalahan | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Docker Login gagal | Credential atau autentikasi bermasalah | Periksa akun dan metode autentikasi |
| Docker Push ditolak | Nama Repository tidak menggunakan namespace yang sesuai | Gunakan format `username/imagename:tag` |
| Image tidak ditemukan | Image belum diunduh atau Tag salah | Periksa `docker image ls` |
| Image gagal dihapus | Image masih digunakan Container atau memiliki referensi lain | Periksa Container dan Tag yang mengarah ke Image |
| Berkas TAR tidak ditemukan | Berkas belum dibuat atau lokasi salah | Periksa direktori dengan `ls -lh` |
| Image gagal dimuat | Berkas TAR tidak valid atau tidak tersedia | Periksa berkas hasil Save |
| Export gagal | Container tidak ditemukan | Periksa `docker container ls -a` |
| Import gagal | Berkas TAR tidak tersedia | Periksa nama dan lokasi berkas |

Perintah pemeriksaan:

```bash
docker image ls
```

```bash
docker container ls -a
```

```bash
docker system df
```

```bash
ls -lh
```

---

## 9. Pembersihan Lingkungan

Setelah seluruh praktik selesai, periksa resource yang dibuat:

```bash
docker container ls -a
```

Hapus Container lab jika sudah tidak digunakan:

```bash
docker container rm -f test
```

Periksa kembali:

```bash
docker container ls -a
```

Jika berkas TAR tidak diperlukan lagi:

```bash
rm -f alpine-latest.tar test-container.tar
```

**Peringatan:**

Jangan menjalankan `docker image prune -a` atau menghapus seluruh Image pada Playground bersama.

Pastikan hanya menghapus resource yang dibuat khusus untuk lab ini.

Repository yang sudah diunggah ke Docker Hub dapat dipertahankan sebagai hasil portofolio. Jika ingin menghapusnya, lakukan melalui pengaturan Repository Docker Hub setelah memastikan tidak lagi dibutuhkan.

---

## 10. Penerapan dalam Lingkungan Production

Operasi Docker Images memiliki peran penting dalam pengelolaan aplikasi.

Contoh penerapan:

- **Distribusi Image:** Docker Hub digunakan untuk membagikan Image kepada tim.
- **Pengelolaan Versi:** Image Tags digunakan untuk membedakan versi aplikasi.
- **Pemantauan Penyimpanan:** `docker system df` membantu memeriksa penggunaan ruang penyimpanan.
- **Pemeriksaan Image:** `docker image inspect` dan `docker image history` membantu memeriksa konfigurasi serta riwayat Image.
- **Pemindahan Image:** `docker image save` dan `docker image load` dapat digunakan untuk memindahkan Image secara offline.
- **Pengelolaan Container:** `docker export` dan `docker image import` dapat digunakan untuk mengekspor dan mengimpor sistem berkas Container.

---

## 11. Dokumentasi Tangkapan Layar

| No. | Nama Tangkapan Layar | Bukti yang Ditampilkan |
|---|---|---|
| 1 | Docker Hub Repository | Halaman HTTPD dan Supported Tags |
| 2 | Local Images | Daftar Image lokal |
| 3 | Docker Search | Hasil pencarian HTTPD |
| 4 | HTTPD Alpine Pull | Proses pengunduhan Tag Alpine |
| 5 | Image Tagging | Dua Tag dengan Image ID sama |
| 6 | Docker System DF | Penggunaan ruang penyimpanan |
| 7 | Docker Login | Autentikasi berhasil tanpa credential |
| 8 | Docker Push | Proses pengunggahan Image |
| 9 | Docker Hub Repository | Image berhasil diunggah |
| 10 | Negative Push Test | Pesan kesalahan akses |
| 11 | Image Removal | Penghapusan Tag lokal |
| 12 | Image History | Riwayat Image Ubuntu |
| 13 | Image Inspect | Metadata HTTPD |
| 14 | Image Save | Berkas TAR berhasil dibuat |
| 15 | Image Load | Image berhasil dimuat kembali |
| 16 | Container Export | Berkas TAR hasil ekspor |
| 17 | Image Import | Image baru berhasil dibuat |

### Struktur Folder

```text
screenshots/
├── 01-docker-hub-repository.png
├── 02-local-images.png
├── 03-docker-search.png
├── 04-httpd-alpine-pull.png
├── 05-image-tagging.png
├── 06-docker-system-df.png
├── 07-docker-login.png
├── 08-docker-push.png
├── 09-docker-hub-uploaded-image.png
├── 10-negative-push-test.png
├── 11-image-removal.png
├── 12-image-history.png
├── 13-image-inspect.png
├── 14-image-save.png
├── 15-image-load.png
├── 16-container-export.png
└── 17-image-import.png
```

**Panduan Tangkapan Layar:**

- Pastikan perintah dan hasilnya terlihat.
- Gunakan tampilan terminal yang mudah dibaca.
- Jangan menampilkan Password, Access Token, atau Credential.
- Ambil tangkapan layar setelah setiap Task berhasil diverifikasi.

---

## 12. Daftar Penyelesaian

- [ ] Berhasil menjelajahi Docker Hub.
- [ ] Berhasil melihat Image lokal.
- [ ] Berhasil mencari Image HTTPD.
- [ ] Berhasil mengunduh Image HTTPD.
- [ ] Berhasil mengunduh HTTPD Alpine.
- [ ] Berhasil memberikan Tag baru.
- [ ] Memahami Image ID yang sama.
- [ ] Berhasil memeriksa penggunaan penyimpanan.
- [ ] Berhasil masuk ke Docker Hub.
- [ ] Berhasil mengunggah Image.
- [ ] Berhasil menjalankan pengujian negatif Docker Push.
- [ ] Berhasil menghapus Tag lokal.
- [ ] Berhasil melihat riwayat Image.
- [ ] Berhasil memeriksa metadata Image.
- [ ] Berhasil menyimpan Image ke TAR.
- [ ] Berhasil memuat kembali Image.
- [ ] Berhasil mengekspor sistem berkas Container.
- [ ] Berhasil mengimpor sistem berkas sebagai Image.
- [ ] Tangkapan layar dokumentasi sudah lengkap.

## 13. Refleksi Lab

Setelah menyelesaikan seluruh praktik, jawablah pertanyaan berikut:

1. Apa perbedaan Official Images, Verified Publisher Images, dan Community Images?
2. Mengapa dua Tag dapat memiliki Image ID yang sama?
3. Apa fungsi `docker system df`?
4. Mengapa Docker Push membutuhkan namespace username?
5. Apa perbedaan penghapusan Tag lokal dan penghapusan Repository Docker Hub?
6. Apa fungsi `docker image history`?
7. Apa perbedaan `docker image save` dan `docker export`?
8. Mengapa Image Save dan Load berguna pada lingkungan tanpa internet?
9. Apa perbedaan `docker image load` dan `docker image import`?

## 14. Referensi

- Docker Hub: https://hub.docker.com/
- Docker Documentation: https://docs.docker.com/
- Docker CLI Reference: https://docs.docker.com/engine/reference/commandline/cli/
- KodeKloud — Docker Certified Associate Exam Course