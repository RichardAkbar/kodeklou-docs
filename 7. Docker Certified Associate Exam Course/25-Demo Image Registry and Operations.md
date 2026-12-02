# Theory: Demo Image Registry and Operations

> **Course:** Docker Certified Associate Exam Course
> **Kategori:** Docker Images dan Registry
> **Tingkat:** Pemula
> **Topik:** Image Registry dan Operasi Docker Images
> **Lingkungan Belajar:** Linux Terminal / Ubuntu / KodeKloud Playground
> **Alat:** Docker, Docker Hub, Docker CLI
> **Estimasi Waktu Belajar:** 45–60 menit
> **Status:** Belum Dimulai

---

## 1. Gambaran Umum

Pada materi ini, kita akan mempelajari berbagai operasi Docker Images menggunakan Docker Hub dan Docker CLI.

Docker Hub merupakan tempat untuk mencari dan mendapatkan Docker Images. Selain mengunduh Image, kita juga dapat memberikan Tag, mengunggah Image, memeriksa informasi Image, menyimpan Image ke dalam berkas, serta menghapus Image yang tidak diperlukan.

Materi ini membahas beberapa operasi penting:

- Menjelajahi Docker Hub.
- Melihat daftar Image lokal.
- Mengunduh Image dari Docker Hub.
- Mencari Image melalui Docker CLI.
- Mengunduh Image dengan Tag tertentu.
- Memberikan Tag baru pada Image.
- Memeriksa penggunaan ruang penyimpanan.
- Mengunggah Image ke Docker Hub.
- Menghapus Image lokal dan Repository Docker Hub.
- Memeriksa riwayat dan informasi Image.
- Menyimpan dan memuat kembali Image.
- Mengekspor dan mengimpor sistem berkas Container.

## 2. Menjelajahi Docker Hub

Docker Hub merupakan layanan Registry yang menyediakan berbagai Docker Images untuk digunakan oleh pengguna.

Untuk mengakses Docker Hub, buka:

https://hub.docker.com/

Jika belum memiliki akun Docker Hub, pengguna disarankan membuat akun terlebih dahulu karena akun tersebut diperlukan untuk mengunggah Image.

### 2.1 Kategori Image pada Docker Hub

Docker Hub menyediakan tiga kategori Image.

| Kategori | Penjelasan | Contoh |
|---|---|---|
| Official Images | Image yang dipelihara oleh Docker dan memiliki tanda Official | `httpd` |
| Verified Publisher Images | Image yang disediakan oleh mitra ekosistem dan memiliki tanda Verified | `puppet/puppet-agent` |
| Community atau User Images | Image yang diunggah oleh pengguna | `yogeshraheja/wordpress` |

**Official Images**

Official Images merupakan Image yang dipelihara oleh Docker. Image ini memiliki tanda Official pada halaman Docker Hub.

**Verified Publisher Images**

Verified Publisher Images merupakan Image yang disediakan oleh penerbit pihak ketiga yang telah diverifikasi.

Contoh pada materi adalah:

```text
puppet/puppet-agent
```

**Community atau User Images**

Community Images merupakan Image yang diunggah oleh pengguna.

Nama Image biasanya menggunakan format:

```text
username/imagename
```

Contoh:

```text
yogeshraheja/wordpress
```

### 2.2 Memeriksa Informasi Repository

Sebagai contoh, cari Image Apache HTTP Server dengan nama `httpd` pada Docker Hub.

Setelah membuka Repository `httpd`, kita dapat menemukan beberapa informasi penting:

- Supported Tags.
- Dockerfile.
- Arsitektur yang didukung.
- Riwayat pembaruan Image.
- Informasi bantuan dan dokumentasi.

Bagian **Supported Tags** sangat penting karena memperlihatkan versi atau variasi Image yang tersedia.

Docker Hub juga menyediakan tautan Dockerfile untuk melihat bagaimana Image tersebut dibuat.

## 3. Melihat dan Mengunduh Image Lokal

Docker menyediakan perintah untuk melihat Image yang tersedia pada Docker Host.

### 3.1 Melihat Daftar Image

Gunakan perintah:

```bash
docker image ls
```

Perintah tersebut menampilkan seluruh Image yang tersedia secara lokal.

Contoh hasil:

```text
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
ubuntu       latest    1d622ef86b13   10 days ago    73.9MB
```

Penjelasan kolom:

| Kolom | Penjelasan |
|---|---|
| REPOSITORY | Nama Image |
| TAG | Versi atau penanda Image |
| IMAGE ID | Identitas Image |
| CREATED | Waktu pembuatan Image |
| SIZE | Ukuran Image |

Dalam Video Transcript, perintah berikut juga disebutkan sebagai perintah yang menghasilkan daftar serupa:

```bash
docker image list
```

### 3.2 Mengunduh Image HTTPD

Untuk mengunduh Image HTTPD dari Docker Hub, gunakan:

```bash
docker pull httpd
```

Perintah tersebut akan mengunduh Image HTTPD dengan Tag bawaan `latest` jika Tag tidak ditentukan.

Perintah berikut juga dapat digunakan:

```bash
docker image pull httpd
```

### 3.3 Memverifikasi Image

Setelah proses pengunduhan selesai, periksa kembali daftar Image lokal:

```bash
docker image ls
```

Pastikan Image `httpd` sudah muncul pada daftar.

## 4. Mencari Image Menggunakan Docker CLI

Selain melalui situs Docker Hub, pencarian Image dapat dilakukan langsung melalui terminal.

Gunakan perintah:

```bash
docker search httpd
```

Docker akan menampilkan hasil pencarian Image yang sesuai.

### 4.1 Membatasi Hasil Pencarian

Untuk menampilkan maksimal dua hasil pencarian:

```bash
docker search --limit 2 httpd
```

Opsi `--limit` digunakan untuk membatasi jumlah hasil pencarian.

### 4.2 Menyaring Berdasarkan Stars

Gunakan perintah:

```bash
docker search --filter stars=10 httpd
```

Perintah tersebut menampilkan Image yang memiliki minimal 10 Stars.

### 4.3 Menyaring Official Images

Untuk menampilkan Official Images saja:

```bash
docker search --filter stars=10 --filter is-official=true httpd
```

Perintah tersebut menggabungkan dua penyaringan:

- `stars=10`: Image memiliki minimal 10 Stars.
- `is-official=true`: Image merupakan Official Image.

Dengan menggunakan beberapa penyaringan, hasil pencarian dapat dibuat lebih spesifik.

## 5. Mengunduh Image dengan Tag Tertentu

Docker Images dapat memiliki beberapa Tag yang menunjukkan versi atau variasi Image.

Pada materi ini, kita menggunakan Image HTTPD dengan variasi Alpine.

### 5.1 Mengunduh HTTPD Alpine

Jalankan:

```bash
docker pull httpd:alpine
```

Perintah tersebut mengunduh Image HTTPD dengan Tag `alpine`.

### 5.2 Memeriksa Image

Setelah proses pengunduhan selesai:

```bash
docker image ls
```

Kita akan melihat Image HTTPD dengan Tag yang berbeda, misalnya:

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
httpd        latest    xxxxxxxxxxxx   ...           ...
httpd        alpine    xxxxxxxxxxxx   ...           ...
```

Hasil aktual dapat berbeda.

## 6. Memberikan Tag Baru pada Image

Docker menyediakan perintah `docker image tag` untuk memberikan nama atau Tag tambahan pada Image yang sudah tersedia secara lokal.

### 6.1 Membuat Tag Baru

Pada materi ini, kita akan memberikan Tag baru pada Image `httpd:alpine`.

Gunakan perintah:

```bash
docker image tag httpd:alpine httpd:kodekloudv1
```

Keterangan:

- `httpd:alpine`: Image sumber.
- `httpd:kodekloudv1`: Nama dan Tag baru.

### 6.2 Memeriksa Hasil Tagging

Jalankan:

```bash
docker image ls
```

Hasilnya akan memperlihatkan dua referensi Tag yang mengarah ke Image yang sama.

Contoh:

```text
REPOSITORY   TAG           IMAGE ID       SIZE
httpd        alpine        abcdef123456   107MB
httpd        kodekloudv1   abcdef123456   107MB
```

### 6.3 Memahami Image ID yang Sama

Kedua Tag tersebut memiliki:

- IMAGE ID yang sama.
- SIZE yang sama.

Hal ini terjadi karena kedua Tag merujuk pada Image dan lapisan penyimpanan yang sama.

Memberikan Tag baru tidak berarti membuat salinan Image secara terpisah.

## 7. Memeriksa Penggunaan Ruang Penyimpanan

Untuk melihat penggunaan ruang penyimpanan Docker, gunakan:

```bash
docker system df
```

Perintah tersebut menampilkan informasi penggunaan ruang penyimpanan oleh:

- Images.
- Containers.
- Local Volumes.
- Build Cache.

### 7.1 Mengapa Menggunakan docker system df?

Pada saat memberikan beberapa Tag pada Image yang sama, perintah `docker image ls` dapat menampilkan ukuran Image pada setiap Tag.

Namun, ukuran yang ditampilkan berulang tidak selalu berarti seluruh ukuran tersebut digunakan secara terpisah pada penyimpanan Docker Host.

Docker dapat menggunakan kembali lapisan Image yang sama.

Perintah:

```bash
docker system df
```

membantu melihat penggunaan ruang penyimpanan secara keseluruhan, termasuk informasi lapisan yang digunakan bersama.

## 8. Mengunggah Image ke Docker Hub

Docker menyediakan perintah `docker push` untuk mengunggah Image lokal ke Docker Hub.

Sebelum mengunggah Image, kita perlu masuk ke akun Docker Hub.

### 8.1 Masuk ke Docker Hub

Gunakan:

```bash
docker login
```

Docker akan meminta informasi autentikasi.

Ikuti petunjuk yang ditampilkan untuk menyelesaikan proses masuk.

### 8.2 Memberikan Nama Repository Sesuai Username

Sebelum melakukan Push, Image harus memiliki nama Repository yang menggunakan namespace atau username Docker Hub.

Format:

```text
username/imagename:tag
```

Contoh:

```bash
docker tag httpd:kodekloudv1 <username>/httpd:kodekloudv1
```

Ganti `<username>` dengan username Docker Hub milik sendiri.

Perintah tersebut membuat Tag baru dengan namespace akun Docker Hub.

### 8.3 Mengunggah Image

Setelah memberikan Tag yang benar, jalankan:

```bash
docker push <username>/httpd:kodekloudv1
```

Docker akan mengunggah Image ke Repository pada Docker Hub.

### 8.4 Memahami Access Denied

Jika menjalankan:

```bash
docker push httpd:kodekloudv1
```

tanpa menggunakan username Docker Hub, proses dapat gagal dengan pesan:

```text
requested access to the resource is denied
```

Hal tersebut terjadi karena nama Image tidak menggunakan namespace akun yang sesuai.

Oleh karena itu, gunakan format:

```text
username/imagename:tag
```

### 8.5 Memverifikasi Hasil Push

Setelah proses Push berhasil, periksa daftar Image lokal:

```bash
docker image ls
```

Contoh:

```text
REPOSITORY                 TAG           IMAGE ID       CREATED        SIZE
<username>/httpd           kodekloudv1   eee6a6a3a3c9   9 days ago     107MB
```

Kemudian buka Docker Hub dan masuk ke bagian Repositories untuk memastikan Image sudah tersedia.

## 9. Menghapus Docker Images

Docker memungkinkan pengguna menghapus Image dari Docker Host maupun menghapus Repository dari Docker Hub.

Kedua tindakan tersebut berbeda.

### 9.1 Menghapus Image Lokal

Untuk menghapus satu Tag:

```bash
docker image rm httpd:kodekloudv1
```

Perintah tersebut menghapus referensi Tag `kodekloudv1` dari Docker Host.

### 9.2 Menghapus Tag Lain yang Mengarah ke Image Sama

Jika Image ID masih digunakan oleh Tag lain, Image tersebut belum sepenuhnya dihapus.

Contoh:

```bash
docker image rm httpd:alpine
```

Kemudian hapus Tag yang sudah diunggah:

```bash
docker image rm <username>/httpd:kodekloudv1
```

Setelah seluruh Tag yang mengarah ke Image tersebut dihapus, Docker dapat menghapus Image beserta lapisan penyimpanannya jika tidak lagi digunakan.

### 9.3 Memverifikasi Penghapusan

Jalankan:

```bash
docker image ls
```

Periksa apakah Image atau Tag yang dihapus sudah tidak muncul.

### 9.4 Menghapus Repository dari Docker Hub

Untuk menghapus Repository pada Docker Hub:

1. Masuk ke akun Docker Hub.
2. Buka Repository yang ingin dihapus.
3. Pilih menu **Settings**.
4. Pilih **Delete Repository**.
5. Masukkan nama Repository untuk mengonfirmasi penghapusan.

**Perhatian:** Menghapus Repository pada Docker Hub berbeda dengan menghapus Image lokal. Penghapusan Repository merupakan tindakan yang memengaruhi Image yang tersimpan pada akun Docker Hub.

## 10. Memeriksa Informasi dan Riwayat Image

Docker menyediakan perintah untuk memeriksa riwayat serta informasi detail Image.

### 10.1 Melihat Riwayat Image

Gunakan:

```bash
docker image history ubuntu
```

Perintah tersebut menampilkan riwayat lapisan Image beserta informasi pembentukannya.

Informasi yang dapat dilihat meliputi:

- Image layer.
- Perintah yang digunakan untuk membentuk lapisan.
- Ukuran lapisan.
- Waktu pembuatan lapisan.

Perintah ini membantu memahami bagaimana Image dibentuk.

### 10.2 Memeriksa Metadata Image

Gunakan:

```bash
docker image inspect httpd
```

Perintah tersebut menampilkan informasi detail mengenai Image dalam format JSON.

Informasi yang ditampilkan dapat mencakup:

- Image ID.
- Repository Tags.
- Metadata Image.
- Konfigurasi Image.
- Informasi lapisan Image.

Perintah `inspect` berguna ketika kita membutuhkan informasi lebih terperinci dibandingkan hasil `docker image ls`.

## 11. Menyimpan dan Memuat Kembali Image

Docker menyediakan perintah `docker image save` dan `docker image load` untuk menyimpan serta memuat kembali Image menggunakan berkas arsip.

Cara ini berguna ketika Image perlu dipindahkan ke Docker Host lain tanpa harus mengunduhnya kembali dari Registry.

### 11.1 Menyimpan Image ke Berkas TAR

Sebagai contoh, simpan Image Alpine dengan Tag `latest`.

```bash
docker image save alpine:latest -o alpine-latest.tar
```

Keterangan:

- `docker image save`: Menyimpan Image.
- `alpine:latest`: Image yang akan disimpan.
- `-o alpine-latest.tar`: Nama berkas keluaran.

Hasilnya adalah berkas arsip:

```text
alpine-latest.tar
```

### 11.2 Menghapus Image Lokal

Setelah Image disimpan, Image lokal dapat dihapus untuk menguji proses pemulihan.

```bash
docker image rm alpine:latest
```

### 11.3 Memuat Kembali Image

Gunakan:

```bash
docker image load -i alpine-latest.tar
```

Perintah tersebut memuat kembali Image dari berkas TAR.

### 11.4 Memverifikasi Image

Jalankan:

```bash
docker image ls
```

Pastikan Image Alpine kembali tersedia secara lokal.

### 11.5 Kegunaan dalam Lingkungan Offline

Metode Save dan Load berguna ketika Image harus dipindahkan ke lingkungan yang tidak memiliki akses internet.

Contohnya:

1. Image diunduh pada Docker Host yang memiliki koneksi internet.
2. Image disimpan ke dalam berkas TAR.
3. Berkas TAR dipindahkan ke Docker Host lain.
4. Image dimuat menggunakan `docker image load`.

Dengan cara tersebut, Image dapat dipindahkan tanpa harus mengunduhnya kembali dari Docker Hub.

## 12. Mengekspor dan Mengimpor Sistem Berkas Container

Selain menyimpan Image, Docker juga menyediakan perintah untuk mengekspor sistem berkas Container dan mengimpornya kembali sebagai Image.

Perintah yang digunakan adalah:

- `docker export`
- `docker image import`

### 12.1 Menjalankan Container Alpine

Buat Container Alpine dalam mode interaktif dan terlepas dari terminal:

```bash
docker container run -itd --name test alpine
```

Keterangan:

- `-i`: Menjaga input tetap terbuka.
- `-t`: Mengalokasikan terminal.
- `-d`: Menjalankan Container di latar belakang.
- `--name test`: Memberikan nama `test`.
- `alpine`: Image yang digunakan.

### 12.2 Mengekspor Sistem Berkas Container

Gunakan:

```bash
docker export test > test-container.tar
```

Perintah tersebut mengekspor sistem berkas Container `test` ke dalam berkas TAR.

### 12.3 Mengimpor Sistem Berkas sebagai Image

Gunakan:

```bash
docker image import test-container.tar test-image:latest
```

Perintah tersebut membuat Image baru dengan nama `test-image` dan Tag `latest`.

### 12.4 Memverifikasi Image

Jalankan:

```bash
docker image ls
```

Pastikan Image baru sudah muncul dalam daftar Image lokal.

## 13. Perbedaan Image Save dan Container Export

Kedua perintah ini memiliki fungsi yang berbeda dan penting untuk dipahami.

| Aspek | Image Save | Container Export |
|---|---|---|
| Perintah | `docker image save` | `docker export` |
| Sumber | Docker Image | Container |
| Hasil | Arsip Image | Arsip sistem berkas Container |
| Pemulihan | `docker image load` | `docker image import` |
| Tujuan | Memindahkan Image | Mengekspor sistem berkas Container |

### Image Save dan Load

Alur:

```text
Docker Image
     |
     v
docker image save
     |
     v
  File TAR
     |
     v
docker image load
     |
     v
Docker Image
```

### Container Export dan Image Import

Alur:

```text
Docker Container
       |
       v
 docker export
       |
       v
    File TAR
       |
       v
 docker image import
       |
       v
   New Image
```

**Hal penting:**

`docker image save` digunakan untuk menyimpan Image, sedangkan `docker export` digunakan untuk mengekspor sistem berkas Container.

Keduanya bukan perintah yang dapat saling menggantikan.

## 14. Ringkasan Perintah Docker

| Perintah | Fungsi |
|---|---|
| `docker image ls` | Melihat daftar Image lokal |
| `docker image list` | Menampilkan daftar Image lokal |
| `docker pull httpd` | Mengunduh Image HTTPD |
| `docker search httpd` | Mencari Image di Docker Hub |
| `docker pull httpd:alpine` | Mengunduh Image HTTPD dengan Tag Alpine |
| `docker image tag httpd:alpine httpd:kodekloudv1` | Memberikan Tag baru |
| `docker system df` | Melihat penggunaan ruang penyimpanan Docker |
| `docker login` | Masuk ke akun Docker Hub |
| `docker push username/httpd:tag` | Mengunggah Image ke Docker Hub |
| `docker image rm httpd:alpine` | Menghapus Image atau Tag lokal |
| `docker image history ubuntu` | Melihat riwayat Image |
| `docker image inspect httpd` | Melihat informasi detail Image |
| `docker image save alpine:latest -o alpine-latest.tar` | Menyimpan Image ke berkas TAR |
| `docker image load -i alpine-latest.tar` | Memuat Image dari berkas TAR |
| `docker export test > test-container.tar` | Mengekspor sistem berkas Container |
| `docker image import test-container.tar test-image:latest` | Mengimpor berkas TAR sebagai Image |

## 15. Penerapan dalam Pekerjaan DevOps

Operasi Docker Images memiliki peran penting dalam pengembangan aplikasi, CI/CD, dan pengelolaan infrastruktur.

### 15.1 Distribusi Image

Tim DevOps dapat mengunggah Image aplikasi ke Docker Hub agar dapat digunakan oleh tim lain.

### 15.2 Pengelolaan Versi

Image Tag membantu membedakan versi aplikasi.

Contohnya:

```text
application:v1
application:v2
application:production
```

### 15.3 Penghematan Penyimpanan

Perintah `docker system df` membantu memantau penggunaan ruang penyimpanan Docker.

### 15.4 Pemindahan Image

Image dapat disimpan menggunakan `docker image save` dan dipindahkan ke Docker Host lain menggunakan berkas TAR.

### 15.5 Pemeriksaan Image

Perintah `docker image history` dan `docker image inspect` membantu Engineer memahami riwayat serta konfigurasi Image.

### 15.6 Pengelolaan Registry

Docker Hub dapat digunakan sebagai tempat penyimpanan Image yang nantinya diambil oleh lingkungan deployment.

## 16. Hal Penting yang Perlu Diingat

- Docker Hub menyediakan Official, Verified Publisher, dan Community Images.
- `docker image ls` digunakan untuk melihat Image lokal.
- `docker pull` digunakan untuk mengunduh Image.
- `docker image tag` digunakan untuk memberikan Tag tambahan.
- Dua Tag dapat mengarah ke Image ID yang sama.
- `docker system df` digunakan untuk memeriksa penggunaan penyimpanan Docker.
- `docker login` digunakan untuk masuk ke Docker Hub.
- `docker push` digunakan untuk mengunggah Image.
- Nama Image yang akan diunggah harus menggunakan namespace akun Docker Hub.
- `docker image rm` digunakan untuk menghapus Image atau Tag lokal.
- `docker image history` menampilkan riwayat Image.
- `docker image inspect` menampilkan metadata Image.
- `docker image save` dan `docker image load` digunakan untuk menyimpan dan memuat Image.
- `docker export` dan `docker image import` digunakan untuk mengekspor dan mengimpor sistem berkas Container.

## 17. Uji Pemahaman

Jawablah pertanyaan berikut tanpa melihat kembali materi.

1. Apa tiga kategori Image yang tersedia di Docker Hub?
2. Apa fungsi bagian Supported Tags pada halaman Repository Docker Hub?
3. Apa perbedaan `docker pull httpd` dan `docker pull httpd:alpine`?
4. Apa fungsi perintah `docker image tag`?
5. Mengapa dua Tag dapat memiliki Image ID yang sama?
6. Apa fungsi perintah `docker system df`?
7. Mengapa Image harus menggunakan namespace username ketika diunggah ke Docker Hub?
8. Apa perbedaan menghapus Image lokal dan menghapus Repository Docker Hub?
9. Apa fungsi `docker image history` dan `docker image inspect`?
10. Apa perbedaan `docker image save` dan `docker export`?
11. Apa perbedaan `docker image load` dan `docker image import`?
12. Mengapa Save dan Load berguna pada lingkungan tanpa koneksi internet?

## 18. Pertanyaan Wawancara

1. Jelaskan proses mengunggah Docker Image ke Docker Hub.
2. Mengapa sebuah Image dapat memiliki beberapa Tag dengan Image ID yang sama?
3. Apa perbedaan Docker Image Save dan Container Export?
4. Bagaimana cara memindahkan Docker Image ke server yang tidak memiliki koneksi internet?
5. Apa fungsi Docker Image History dan Docker Image Inspect?
6. Mengapa penggunaan namespace username diperlukan ketika melakukan Docker Push?

## 19. Referensi

- Docker Hub: https://hub.docker.com/
- Docker Documentation: https://docs.docker.com/
- Docker CLI Reference: https://docs.docker.com/engine/reference/commandline/cli/
- KodeKloud — Docker Certified Associate Exam Course