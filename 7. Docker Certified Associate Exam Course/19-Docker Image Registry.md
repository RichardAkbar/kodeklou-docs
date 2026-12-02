# Theory: Docker Image Registry

> **Course:** Docker Certified Associate Exam Course
> **Kategori:** Docker Images dan Registry
> **Tingkat:** Pemula
> **Topik:** Docker Image Registry
> **Lingkungan Belajar:** Linux Terminal / Ubuntu / KodeKloud Playground
> **Alat:** Docker, Docker Hub
> **Estimasi Waktu Belajar:** 30–45 menit
> **Status:** Belum Dimulai

---

## 1. Gambaran Umum

Docker Image Registry merupakan tempat penyimpanan terpusat yang digunakan untuk menyimpan dan mendistribusikan Docker Images.

Selama mempelajari Docker, kita telah menjalankan berbagai Container menggunakan Image. Namun, dari mana Image tersebut berasal dan bagaimana cara mendapatkannya?

Docker menggunakan layanan yang disebut **Image Registry** untuk menyimpan dan mendistribusikan Image.

Secara bawaan, Docker menggunakan **Docker Hub** sebagai Registry publik. Pengguna dapat mengunduh Image yang tersedia, membuat Image sendiri, kemudian mengunggahnya ke Registry.

Pada materi ini, kita akan mempelajari:
- Pengertian dan fungsi Image Registry.
- Jenis-jenis Image Registry.
- Kategori Image di Docker Hub.
- Cara mencari Image melalui Docker Hub dan Docker CLI.
- Penggunaan Image Tags.
- Cara melihat Image yang tersedia secara lokal.
- Cara mengunduh Image tanpa menjalankan Container.

## 2. Pengertian Docker Image Registry

Image Registry adalah tempat penyimpanan terpusat yang digunakan untuk menyimpan dan mendistribusikan Docker Images.

Registry memungkinkan pengguna mengambil Image yang sudah tersedia atau mengunggah Image yang dibuat sendiri.

Docker menggunakan Docker Hub sebagai Registry publik bawaan.

### Fungsi Image Registry

- Menyimpan Docker Images.
- Menyediakan Image untuk digunakan oleh Docker Host.
- Memungkinkan pengguna mengunggah Image buatan sendiri.
- Mendukung penyimpanan Image publik dan privat.
- Memudahkan distribusi Image antarlingkungan.

### Alur Kerja Dasar

1. Pengembang membuat Docker Image.
2. Image diunggah ke Image Registry.
3. Pengguna mengambil Image menggunakan perintah `docker pull`.
4. Image tersedia secara lokal pada Docker Host.
5. Image dapat digunakan untuk membuat Container.

## 3. Jenis-Jenis Docker Image Registry

Selain Docker Hub, organisasi dapat menggunakan Registry privat atau layanan Registry yang disediakan oleh penyedia layanan Cloud.

### 3.1 Docker Hub

Docker Hub merupakan Registry publik yang digunakan Docker secara bawaan.

Pengguna dapat:
- Mencari berbagai Docker Images.
- Mengunduh Image.
- Mengunggah Image buatan sendiri.
- Menyimpan Image sebagai publik atau privat.

Alamat: https://hub.docker.com/

### 3.2 Docker Trusted Registry

Docker Trusted Registry merupakan layanan Registry privat untuk lingkungan organisasi atau pusat data internal (*on-premises*).

Layanan ini disebutkan dalam materi sebagai salah satu pilihan untuk menyediakan Registry internal organisasi.

### 3.3 Google Container Registry

Google Container Registry merupakan layanan Registry dari Google Cloud.

Alamat: https://cloud.google.com/container-registry

### 3.4 Amazon Elastic Container Registry (ECR)

Amazon Elastic Container Registry merupakan layanan Registry dari Amazon Web Services (AWS).

Alamat: https://aws.amazon.com/ecr/

### 3.5 Azure Container Registry (ACR)

Azure Container Registry merupakan layanan Registry dari Microsoft Azure.

Alamat: https://azure.microsoft.com/services/container-registry/

### Perbandingan Image Registry

| Registry | Penyedia | Keterangan |
|---|---|---|
| Docker Hub | Docker | Registry publik |
| Docker Trusted Registry | Docker | Registry privat untuk lingkungan internal |
| Google Container Registry | Google Cloud | Layanan Registry terkelola |
| Amazon ECR | AWS | Layanan Registry terkelola |
| Azure Container Registry | Microsoft Azure | Layanan Registry terkelola |

## 4. Kategori Image pada Docker Hub

Docker Hub menyediakan tiga kategori Image utama.

### 4.1 Official Images

Official Images merupakan Image yang dipelihara oleh Docker.

Contoh:
- Ubuntu
- NGINX
- Node
- Mongo

Image ini mencakup berbagai kebutuhan, seperti sistem operasi, server web, dan basis data.

### 4.2 Verified Images

Verified Images merupakan Image yang dipelihara oleh penerbit pihak ketiga atau penyedia layanan tepercaya.

Contoh:
- Oracle
- Splunk
- Datadog
- Dynatrace

### 4.3 User Images

User Images merupakan Image yang diunggah oleh pengguna individu atau komunitas.

Image tersebut dapat berupa aplikasi khusus maupun berbagai proyek yang dibagikan oleh pengguna.

### Perbandingan Kategori Image

| Kategori | Pemelihara | Contoh |
|---|---|---|
| Official Images | Docker | ubuntu, nginx, node, mongo |
| Verified Images | Penyedia layanan tepercaya | oracle, splunk, datadog |
| User Images | Pengguna individu atau komunitas | Aplikasi khusus |

## 5. Mencari Image pada Docker Hub

Docker menyediakan dua cara untuk mencari Image, yaitu melalui situs Docker Hub dan Docker CLI.

### 5.1 Mencari Image melalui Situs Docker Hub

Pengguna dapat membuka Docker Hub dan mencari Image berdasarkan nama aplikasi.

Alamat:

https://hub.docker.com/

Contoh pencarian:

`Ubuntu`

Docker Hub akan menampilkan berbagai hasil pencarian yang sesuai, termasuk informasi:
- Nama Image.
- Jumlah unduhan.
- Jumlah Stars.
- Tag yang tersedia.
- Deskripsi Image.

### 5.2 Mencari Image melalui Docker CLI

Docker menyediakan perintah `docker search` untuk mencari Image melalui terminal.

Format perintah:

```bash
docker search <nama-image>
```

Contoh:

```bash
docker search httpd
```

Secara bawaan, Docker menampilkan hingga 25 hasil pencarian.

### 5.3 Membatasi Hasil Pencarian

Untuk membatasi jumlah hasil pencarian, gunakan opsi `--limit`.

```bash
docker search httpd --limit 2
```

Keterangan:
- `httpd`: Image yang ingin dicari.
- `--limit 2`: Membatasi hasil pencarian maksimal menjadi dua.

Berdasarkan materi, jumlah maksimal hasil pencarian yang dapat ditampilkan adalah 100.

### 5.4 Menyaring Hasil Pencarian

Docker menyediakan fitur penyaringan untuk mempersempit hasil pencarian.

**Menyaring berdasarkan jumlah Stars:**

```bash
docker search httpd --filter stars=10
```

Perintah tersebut menampilkan Image yang memiliki minimal 10 Stars.

Stars digunakan sebagai salah satu indikator popularitas Image.

**Menampilkan Official Images:**

```bash
docker search httpd --filter is-official=true
```

Perintah tersebut digunakan untuk mencari Official Images.

**Menggabungkan beberapa penyaringan:**

```bash
docker search httpd \
  --filter stars=10 \
  --filter is-official=true
```

Docker memungkinkan penggunaan beberapa penyaringan dalam satu perintah.

## 6. Memahami Image Tags

Docker Image dapat memiliki beberapa Tags.

Tag digunakan untuk mengidentifikasi versi atau variasi Image tertentu.

Format:

```bash
<nama-image>:<tag>
```

Contoh:

```bash
ubuntu:latest
ubuntu:bionic
ubuntu:trusty
```

### 6.1 Tag Bawaan: latest

Jika Image diunduh atau dijalankan tanpa menentukan Tag, Docker secara bawaan menggunakan Tag `latest`.

Contoh:

```bash
docker pull ubuntu
```

Perintah tersebut setara dengan:

```bash
docker pull ubuntu:latest
```

Begitu juga:

```bash
docker run ubuntu
```

Setara dengan:

```bash
docker run ubuntu:latest
```

### 6.2 Apa Arti latest?

Tag `latest` merupakan Tag yang ditentukan oleh pemelihara Image.

Artinya, pemelihara memiliki kendali untuk menentukan Image atau versi yang ditunjuk oleh Tag tersebut.

Berdasarkan video pembelajaran ketika direkam, Tag `latest` pada Ubuntu merujuk pada Ubuntu 20.04.

**Hal penting yang perlu dipahami:**

- `latest` tidak selalu berarti versi terbaru berdasarkan waktu rilis.
- Tag `latest` dapat berubah sesuai keputusan pemelihara Image.
- Satu versi Image dapat memiliki beberapa nama Tag.
- Pengguna dapat menentukan Tag tertentu ketika melakukan pengunduhan.

### 6.3 Menggunakan Tag Versi Tertentu

Contoh penggunaan Tag Ubuntu:

```bash
docker pull ubuntu:bionic
```

Keterangan:
- `bionic` merupakan Tag untuk Ubuntu 18.04.
- `trusty` merupakan Tag untuk Ubuntu 14.04.

Dengan menentukan Tag, pengguna dapat memilih Image berdasarkan Tag yang tersedia.

## 7. Melihat Daftar Image Lokal

Untuk melihat seluruh Docker Images yang tersedia pada Docker Host, gunakan perintah:

```bash
docker image ls
```

Perintah tersebut menampilkan daftar Image lokal.

### Contoh Hasil

```text
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
ubuntu       latest    549b9b86cb8d   4 weeks ago     64.2MB
```

### Penjelasan Kolom

| Kolom | Keterangan |
|---|---|
| REPOSITORY | Nama Repository atau Image |
| TAG | Tag Image |
| IMAGE ID | Identitas Image |
| CREATED | Informasi waktu Image dibuat |
| SIZE | Ukuran Image |

Perintah ini berguna untuk mengetahui Image apa saja yang sudah tersedia secara lokal pada Docker Host.

## 8. Mengunduh Image Tanpa Menjalankan Container

Ketika menjalankan Container menggunakan Image yang belum tersedia secara lokal, Docker akan mengunduh Image terlebih dahulu.

Namun, terkadang kita hanya ingin mengunduh Image tanpa menjalankan Container.

Untuk kebutuhan tersebut, gunakan:

```bash
docker image pull httpd
```

Perintah tersebut akan mengunduh Image HTTPD dari Docker Hub tanpa membuat atau menjalankan Container.

### Contoh Hasil

```text
Using default tag: latest
latest: Pulling from library/httpd
8ec398bc0356: Pull complete
354e6904d655: Pull complete
27298e4c749a: Pull complete
10e27104ba69: Pull complete
36412f6b2f6e: Pull complete

Digest: sha256:...
Status: Downloaded newer image for httpd:latest

docker.io/library/httpd:latest
```

Setelah proses pengunduhan selesai, Image dapat diperiksa menggunakan:

```bash
docker image ls
```

Image HTTPD akan muncul pada daftar Image lokal.

### Perbedaan Pull dan Run

| Perintah | Fungsi |
|---|---|
| `docker pull httpd` | Mengunduh Image saja |
| `docker image pull httpd` | Mengunduh Image saja |
| `docker run httpd` | Membuat dan menjalankan Container menggunakan Image |
| `docker image ls` | Menampilkan daftar Image lokal |

## 9. Alur Kerja Docker Image Registry

Berikut gambaran sederhana proses pencarian dan pengunduhan Image.

```text
        Pengembang
            |
            v
        Docker CLI
            |
            v
       Mencari Image
            |
            v
        Docker Hub
            |
            v
      Memilih Image
            |
            v
      Mengunduh Image
            |
            v
       Docker Host
            |
            v
       Image Lokal
            |
            v
    Membuat Container
```

### Penjelasan Alur

1. Pengembang menggunakan Docker CLI.
2. Docker CLI digunakan untuk mencari Image.
3. Image ditemukan melalui Docker Hub.
4. Pengembang menentukan Image yang dibutuhkan.
5. Docker mengunduh Image menggunakan `docker pull`.
6. Image tersedia secara lokal pada Docker Host.
7. Image dapat digunakan untuk membuat Container.

## 10. Perintah Docker yang Penting

| Perintah | Fungsi |
|---|---|
| `docker search httpd` | Mencari Image di Docker Hub |
| `docker search httpd --limit 2` | Membatasi hasil pencarian |
| `docker search httpd --filter stars=10` | Menyaring berdasarkan Stars |
| `docker search httpd --filter is-official=true` | Menampilkan Official Images |
| `docker pull ubuntu` | Mengunduh Image Ubuntu |
| `docker pull ubuntu:latest` | Mengunduh Ubuntu dengan Tag latest |
| `docker pull ubuntu:bionic` | Mengunduh Ubuntu dengan Tag bionic |
| `docker image ls` | Menampilkan Image lokal |
| `docker image pull httpd` | Mengunduh Image HTTPD |

## 11. Penerapan dalam Pekerjaan DevOps

Docker Image Registry memiliki peran penting dalam proses pengembangan dan pengiriman aplikasi.

Dalam lingkungan pengembangan aplikasi, Image biasanya disimpan pada Registry agar dapat digunakan oleh berbagai lingkungan.

Contoh penggunaan:
- Pengembang mengunduh Base Image untuk membangun aplikasi.
- Tim DevOps menyimpan Image aplikasi pada Registry.
- Pipeline CI/CD mengambil Image dari Registry.
- Kubernetes menggunakan Image dari Registry untuk menjalankan Workloads.

Contoh Registry berdasarkan penyedia layanan Cloud:

- Docker Hub.
- Amazon ECR.
- Google Container Registry.
- Azure Container Registry.

Pemahaman mengenai Registry membantu DevOps Engineer mengelola penyimpanan dan distribusi Docker Images.

## 12. Pemecahan Masalah

### 12.1 Image Tidak Tersedia Secara Lokal

Periksa Image yang tersedia:

```bash
docker image ls
```

Jika Image belum tersedia, lakukan pengunduhan:

```bash
docker image pull httpd
```

### 12.2 Hasil Pencarian Terlalu Banyak

Batasi hasil pencarian:

```bash
docker search httpd --limit 5
```

### 12.3 Hanya Membutuhkan Official Images

Gunakan penyaringan:

```bash
docker search httpd --filter is-official=true
```

### 12.4 Membutuhkan Versi Image Tertentu

Tentukan Tag secara langsung:

```bash
docker pull ubuntu:bionic
```

## 13. Hal Penting yang Perlu Diingat

- Image Registry adalah tempat penyimpanan dan distribusi Docker Images.
- Docker Hub merupakan Registry publik bawaan Docker.
- Organisasi dapat menggunakan Registry privat.
- Docker Hub memiliki tiga kategori Image: Official, Verified, dan User Images.
- `docker search` digunakan untuk mencari Image.
- `--limit` digunakan untuk membatasi hasil pencarian.
- `--filter` digunakan untuk menyaring hasil pencarian.
- Image dapat memiliki beberapa Tags.
- Jika Tag tidak ditentukan, Docker menggunakan `latest`.
- `docker image ls` digunakan untuk melihat Image lokal.
- `docker image pull` digunakan untuk mengunduh Image tanpa menjalankan Container.

## 14. Uji Pemahaman

Jawablah pertanyaan berikut untuk menguji pemahaman materi.

1. Apa yang dimaksud dengan Docker Image Registry?
2. Apa fungsi Docker Hub?
3. Apa perbedaan Official Images, Verified Images, dan User Images?
4. Apa yang terjadi ketika menjalankan `docker pull ubuntu` tanpa menentukan Tag?
5. Apa fungsi opsi `--limit` pada `docker search`?
6. Apa fungsi penyaringan `is-official=true`?
7. Apa perbedaan `docker image ls` dan `docker image pull`?
8. Mengapa Docker menyediakan perintah `docker image pull`?

## 15. Pertanyaan Wawancara

1. Jelaskan apa yang dimaksud dengan Docker Image Registry dan mengapa layanan tersebut penting.
2. Apa perbedaan Docker Hub dan Private Registry?
3. Apa perbedaan Official Images, Verified Images, dan User Images?
4. Apa yang terjadi ketika mengunduh Image tanpa menentukan Tag?
5. Apa perbedaan perintah `docker search` dan `docker image ls`?

## 16. Referensi

- Docker Hub: https://hub.docker.com/
- Docker Documentation: https://docs.docker.com/
- Docker Trusted Registry: https://docs.docker.com/enterprise/registry/
- Google Container Registry: https://cloud.google.com/container-registry
- Amazon Elastic Container Registry: https://aws.amazon.com/ecr/
- Azure Container Registry: https://azure.microsoft.com/services/container-registry/
- KodeKloud — Docker Certified Associate Exam Course