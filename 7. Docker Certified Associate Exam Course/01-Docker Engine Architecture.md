
# Docker Engine Architecture

> **Course:** Docker Certified Associate Exam Course  
> **Category:** Docker & Containerization  
> **Level:** Beginner – Intermediate  
> **Topic:** Docker Engine Architecture  
> **Learning Material:** Documentation & Video Transcript  
> **Environment:** Linux / Ubuntu / KodeKloud Playground  
> **Tools:** Docker, Docker CLI, Docker Daemon, containerd, runC  
> **Estimated Study Time:** 60–90 minutes  
> **Status:** In Progress

---

## 1. Overview

Pada lesson ini, kita akan mempelajari arsitektur Docker Engine, komponen-komponen yang membentuk Docker, serta bagaimana Docker bekerja ketika kita menjalankan sebuah container.

Docker Engine merupakan platform yang digunakan untuk membangun, mengirimkan, dan menjalankan container.

Kita akan mempelajari tiga komponen utama Docker Engine, yaitu Docker Daemon, REST API, dan Docker CLI.

Selanjutnya, kita akan memahami perkembangan teknologi container dari LXC menuju Libcontainer, pembentukan Open Container Initiative (OCI), serta perubahan arsitektur Docker menjadi lebih modular dengan menggunakan runC, containerd, dan containerd-shim.

Kita juga akan mempelajari empat Docker Objects, Docker Registry, container creation flow, dan cara memverifikasi instalasi Docker.

## 2. Docker Engine Components

Docker Engine memiliki tiga komponen utama yang bekerja sama untuk mengelola container.

### 2.1 Docker Daemon (dockerd)

Docker Daemon merupakan background service yang bertanggung jawab untuk membuat dan mengelola Docker Objects pada host.

Tanggung jawab Docker Daemon:

- Mengelola Docker Images.
- Membuat dan mengelola Containers.
- Mengelola Networks.
- Mengelola Volumes.

Docker Daemon berjalan di background dan menerima request dari Docker Client melalui REST API.

Contoh:

```bash
sudo systemctl status docker
```

### 2.2 REST API

REST API merupakan sekumpulan HTTP endpoints yang menyediakan interface untuk berkomunikasi dengan Docker Daemon.

REST API memungkinkan Docker Client dan automation tools mengirimkan request untuk mengelola Docker.

Fungsinya:

- Menerima request dari client.
- Meneruskan operasi pengelolaan Docker kepada daemon.
- Menyediakan interface untuk automation dan integrasi.

### 2.3 Docker CLI

Docker CLI merupakan command-line interface yang digunakan untuk berinteraksi dengan Docker Engine.

Contoh perintah:

```bash
docker ps
docker images
docker run nginx
docker stop nginx
```

Docker CLI mengirimkan request melalui REST API kepada Docker Daemon.

### 2.4 Hubungan Ketiga Komponen

Alur komunikasi Docker Engine:

```text
User
  |
  v
Docker CLI
  |
  v
REST API
  |
  v
Docker Daemon (dockerd)
  |
  v
Docker Objects
```

**Poin penting:**

- Docker CLI digunakan oleh user untuk menjalankan perintah.
- REST API menjadi interface komunikasi.
- Docker Daemon memproses request dan mengelola Docker Objects.

## 3. Evolution of Docker: LXC to Libcontainer

Ketika Docker pertama kali diluncurkan ke publik pada tahun 2013, Docker menggunakan teknologi Linux Containers (LXC).

### 3.1 Linux Containers (LXC)

LXC merupakan teknologi yang digunakan untuk membuat lingkungan proses terisolasi pada Linux.

LXC memanfaatkan fitur Linux Kernel, yaitu:

**Namespaces**

Namespaces digunakan untuk mengisolasi resource sehingga proses di dalam container memiliki lingkungan tersendiri.

**Control Groups (cgroups)**

cgroups digunakan untuk mengontrol dan membatasi penggunaan resource seperti:

- CPU
- Memory
- Block I/O

### 3.2 Libcontainer

Pada Docker versi 0.9, Docker memperkenalkan Libcontainer.

Libcontainer merupakan library yang ditulis menggunakan bahasa pemrograman Go.

Tujuannya adalah mengurangi ketergantungan Docker terhadap LXC dengan berinteraksi langsung dengan fitur Linux Kernel.

Libcontainer dapat menggunakan:

- Namespaces
- cgroups

Dengan demikian, Libcontainer menggantikan LXC sebagai default execution environment Docker pada periode tersebut.

### 3.3 Perbandingan LXC dan Libcontainer

| LXC | Libcontainer |
|---|---|
| Teknologi container yang digunakan Docker pada awalnya | Library yang diperkenalkan Docker |
| Memanfaatkan fitur Linux Kernel | Berinteraksi langsung dengan fitur Linux Kernel |
| Digunakan pada arsitektur awal Docker | Mengurangi ketergantungan Docker terhadap LXC |

## 4. Open Container Initiative (OCI)

Sebelum tahun 2015, belum terdapat standar industri yang menyatukan format container image dan container runtime.

Docker, CoreOS, dan pemimpin industri lainnya kemudian membentuk Open Container Initiative (OCI) pada tahun 2015.

Tujuan OCI adalah menciptakan standar terbuka untuk container formats dan container runtimes.

OCI memiliki dua spesifikasi utama.

### 4.1 Runtime Specification

Runtime Specification mendefinisikan lifecycle operations sebuah container.

Contohnya:

| Operation | Fungsi |
|---|---|
| create | Membuat container |
| start | Menjalankan container |
| delete | Menghapus container |

### 4.2 Image Specification

Image Specification menentukan bagaimana container image diformat dan didistribusikan.

Spesifikasi ini membantu memastikan format image dapat digunakan oleh berbagai implementasi container yang mengikuti standar OCI.

### 4.3 Perbedaan Runtime dan Image Specification

| Runtime Specification | Image Specification |
|---|---|
| Mengatur lifecycle container | Mengatur format image |
| Fokus pada proses eksekusi | Fokus pada struktur dan distribusi image |

**Poin penting:** OCI merupakan organisasi pembuat standar terbuka, bukan Docker Engine atau container runtime.

Referensi: https://opencontainers.org/

## 5. Docker Modular Architecture

Sebelum Docker Engine versi 1.11, Docker Daemon memiliki arsitektur monolithic.

Artinya, Docker Daemon menangani banyak fungsi sekaligus, seperti:

- Menjalankan container.
- Mengelola container.
- Mengelola network.
- Mengelola volume.
- Mengelola image.
- Melakukan push dan pull image.

Setelah OCI terbentuk, Docker Engine versi 1.11 mengalami perubahan arsitektur menjadi lebih modular.

Beberapa fungsi dipisahkan menjadi komponen independen.

### 5.1 runC

runC merupakan OCI-compliant container runtime yang bertanggung jawab menjalankan container pada level rendah.

Fungsinya:

- Membuat container.
- Menjalankan container.
- Menghapus container.
- Menggunakan fitur Linux Kernel untuk mengisolasi proses.

runC dapat menjalankan container tanpa harus menginstal Docker Engine, tetapi tidak menyediakan seluruh fitur pengelolaan Docker.

### 5.2 containerd

containerd merupakan daemon yang bertanggung jawab mengelola container dan runC.

Tanggung jawabnya:

- Mengelola lifecycle container.
- Mengelola image transfer.
- Mengelola image storage.
- Mengelola instance runC.

### 5.3 containerd-shim

containerd-shim merupakan komponen yang membantu container tetap berjalan secara independen ketika containerd mengalami restart.

Komponen ini membantu menjaga proses container agar tidak harus berhenti hanya karena containerd mengalami gangguan atau restart.

### 5.4 Perbedaan Komponen

| Component | Responsibility |
|---|---|
| Docker Daemon | Mengelola Docker Engine dan Docker Objects |
| containerd | Mengelola lifecycle container dan image |
| containerd-shim | Membantu container tetap berjalan secara independen dari containerd |
| runC | Menjalankan container pada level rendah |

### 5.5 Arsitektur Docker Engine

```text
Docker CLI
    |
    v
REST API
    |
    v
Docker Daemon
    |
    v
containerd
    |
    v
containerd-shim
    |
    v
runC
    |
    v
Linux Kernel
    |
    +-- Namespaces
    |
    +-- cgroups
```

**Poin penting:**

containerd bertugas mengelola lifecycle container, sedangkan runC bertugas menjalankan container pada level rendah.

## 6. Core Docker Objects

Docker Engine mengelola empat jenis resource utama.

### 6.1 Images

Docker Image merupakan template read-only yang digunakan untuk membuat container.

Image terdiri dari filesystem layers dan metadata.

Contoh:

```bash
docker pull nginx
docker images
```

### 6.2 Containers

Container merupakan instance dari Docker Image yang memiliki writable layer dan menjalankan proses aplikasi.

Contoh:

```bash
docker run -d --name web1 nginx
docker ps
```

Satu image dapat digunakan untuk membuat beberapa container.

### 6.3 Networks

Docker Network merupakan virtual network yang memungkinkan container berkomunikasi dengan container lain maupun jaringan eksternal.

Contoh:

```bash
docker network ls
```

### 6.4 Volumes

Docker Volume merupakan persistent storage yang tidak bergantung pada lifecycle container.

Volume digunakan untuk menyimpan data agar tetap tersedia meskipun container dihapus atau dibuat ulang.

Contoh:

```bash
docker volume create app-data
docker volume ls
```

### 6.5 Perbandingan Docker Objects

| Object | Fungsi |
|---|---|
| Images | Template untuk membuat container |
| Containers | Instance image yang menjalankan proses |
| Networks | Mengatur komunikasi antar-container |
| Volumes | Menyimpan data secara persisten |

## 7. Docker Registry

Docker Registry merupakan layanan yang digunakan untuk menyimpan dan mendistribusikan Docker Images.

Jenis registry yang dibahas dalam materi:

### 7.1 Docker Hub

Docker Hub merupakan default public registry yang digunakan Docker untuk menyimpan dan mengambil image.

Contoh:

```bash
docker pull nginx
```

### 7.2 Private Registry

Private Registry merupakan registry yang dikelola secara pribadi.

Biasanya digunakan organisasi untuk menyimpan dan mendistribusikan image internal.

### 7.3 Docker Trusted Registry (DTR)

Docker Trusted Registry merupakan produk enterprise on-premises yang disebutkan dalam materi.

### 7.4 Registry Workflow

```text
Developer
    |
    v
Build Docker Image
    |
    v
Docker Image
    |
    v
Docker Registry
    |
    v
Pull Image
    |
    v
Docker Host
    |
    v
Create Container
```

## 8. Container Creation Flow

Ketika user menjalankan perintah:

```bash
docker container run -it ubuntu
```

Docker akan melakukan beberapa tahapan untuk membuat dan menjalankan container.

### 8.1 CLI to API

Docker CLI menerjemahkan perintah user menjadi REST API request.

### 8.2 Daemon Processing

Docker Daemon menerima request dan memeriksa apakah image tersedia secara lokal.

Jika image belum tersedia, Docker akan mencoba mengambil image dari registry.

### 8.3 containerd

containerd mengelola proses container dan menyiapkan kebutuhan eksekusi container.

Dalam alur yang dijelaskan dokumentasi, image disiapkan menjadi OCI bundle untuk digunakan runtime.

### 8.4 containerd-shim

containerd-shim membantu proses handoff kepada runC dan memantau lifecycle container.

### 8.5 runC

runC menggunakan Linux Kernel features seperti namespaces dan cgroups untuk membuat dan menjalankan container yang terisolasi.

### 8.6 Complete Flow

```text
User
 |
 v
Docker CLI
 |
 v
REST API
 |
 v
Docker Daemon
 |
 |-- Check Local Image
 |
 |-- Pull Image if Not Available
 |
 v
containerd
 |
 v
containerd-shim
 |
 v
runC
 |
 v
Linux Kernel
 |
 |-- Namespaces
 |
 |-- cgroups
 |
 v
Running Container
```

**Poin penting:** Perintah docker run melibatkan beberapa komponen internal Docker, bukan hanya Docker CLI dan Docker Daemon.

## 9. Verifying Docker Installation

Setelah Docker diinstal pada Ubuntu atau CentOS, kita dapat memverifikasi instalasi menggunakan beberapa perintah.

### 9.1 Memeriksa Docker Version

```bash
docker version
```

Perintah ini menampilkan informasi Docker Client dan Docker Server.

Contoh informasi yang ditampilkan:

```text
Client: Docker Engine - Community
 Version:           19.03.5
 API version:       1.40

Server: Docker Engine - Community
 Engine:
  Version:          19.03.5
  API version:      1.40
 containerd:
  Version:          1.2.10
 runc:
  Version:          1.0.0-rc8+dev
```

### 9.2 Memeriksa Docker CLI Version

```bash
docker --version
```

Perintah ini menampilkan versi Docker CLI.

Contoh:

```text
Docker version 19.03.5, build 633a0ea
```

### 9.3 Memeriksa Docker System Information

```bash
docker system info
```

Perintah ini menampilkan informasi sistem Docker.

Informasi yang dapat diperiksa:

- Containers
- Running Containers
- Images
- Server Version
- Storage Driver

Contoh:

```text
Server:
 Containers: 0
 Running: 0
 Images: 0
 Server Version: 19.03.5
 Storage Driver: overlay2
```

Catatan: Versi 19.03.5 pada dokumentasi merupakan sample output lama, bukan rekomendasi versi Docker yang harus digunakan sekarang.

## 10. Important Commands Cheat Sheet

| Command | Description |
|---|---|
| `docker version` | Memeriksa versi Client dan Server |
| `docker --version` | Memeriksa versi Docker CLI |
| `docker info` | Menampilkan informasi Docker Engine |
| `docker ps` | Melihat container yang sedang berjalan |
| `docker ps -a` | Melihat seluruh container |
| `docker images` | Melihat Docker Images |
| `docker pull nginx` | Mengunduh image dari registry |
| `docker run nginx` | Membuat dan menjalankan container |
| `docker network ls` | Melihat Docker Networks |
| `docker volume ls` | Melihat Docker Volumes |

## 11. Troubleshooting

### 11.1 Cannot Connect to Docker Daemon

Kemungkinan penyebab:

- Docker Daemon tidak berjalan.
- Docker Socket tidak dapat diakses.
- User tidak memiliki permission.

Pemeriksaan:

```bash
sudo systemctl status docker
```

Menjalankan Docker Service:

```bash
sudo systemctl start docker
```

### 11.2 Docker Image Not Found Locally

Docker mungkin belum memiliki image yang diminta secara lokal.

Solusi:

```bash
docker pull ubuntu
```

### 11.3 Container Exited

Container dapat berhenti karena proses utama di dalam container telah selesai atau mengalami error.

Pemeriksaan:

```bash
docker ps -a
docker logs nama-container
```

## 12. Production Application

Pemahaman Docker Engine Architecture sangat penting dalam pekerjaan DevOps dan System Administration.

Contoh penerapannya:

1. Memahami komunikasi antara Docker CLI dan Docker Daemon.
2. Melakukan troubleshooting ketika Docker Daemon tidak berjalan.
3. Memeriksa container runtime ketika container gagal dibuat.
4. Memahami bagaimana Docker mengambil image dari registry.
5. Memahami perbedaan image, container, network, dan volume.
6. Mengetahui bagaimana container tetap berjalan ketika containerd mengalami restart.

Dalam production environment, pemahaman ini membantu engineer mengidentifikasi sumber masalah dengan lebih cepat.

## 13. Important Terms (Glossary)

| Term | Description |
|---|---|
| Docker Engine | Platform untuk membangun dan menjalankan container |
| Docker Daemon | Background service pengelola Docker |
| REST API | Interface komunikasi antara client dan daemon |
| Docker CLI | Command-line interface Docker |
| LXC | Linux Containers |
| Libcontainer | Library Go untuk berinteraksi dengan Linux Kernel |
| OCI | Open Container Initiative |
| Runtime Specification | Standar lifecycle container |
| Image Specification | Standar format container image |
| runC | OCI-compliant container runtime |
| containerd | Daemon pengelola container |
| containerd-shim | Komponen yang membantu container berjalan secara independen dari containerd |
| Namespaces | Mekanisme isolasi resource Linux |
| cgroups | Mekanisme pengontrol resource Linux |
| Registry | Tempat penyimpanan dan distribusi image |
| Image | Template read-only untuk membuat container |
| Container | Instance dari image |
| Volume | Persistent storage Docker |

## 14. Knowledge Check

Jawablah pertanyaan berikut untuk menguji pemahaman materi.

1. Apa tiga komponen utama Docker Engine dan apa fungsi masing-masing?
2. Mengapa Docker memperkenalkan Libcontainer untuk mengurangi ketergantungan terhadap LXC?
3. Apa perbedaan Runtime Specification dan Image Specification pada OCI?
4. Apa perbedaan tanggung jawab containerd dan runC?
5. Apa fungsi containerd-shim?
6. Sebutkan empat Docker Objects beserta fungsinya.
7. Apa perbedaan Docker Image dan Docker Container?
8. Apa fungsi Docker Registry?
9. Jelaskan alur proses ketika menjalankan perintah docker run ubuntu.
10. Apa perbedaan docker version dengan docker --version?

## 15. Technical Interview Questions

Berikut beberapa pertanyaan yang dapat digunakan untuk persiapan interview DevOps Engineer.

1. Explain the architecture of Docker Engine and how its components communicate with each other.
2. What is the difference between Docker Daemon, containerd, containerd-shim, and runC?
3. What happens internally when you execute the docker run command?

## 16. Mini Practice

Lakukan pemeriksaan dasar Docker Engine menggunakan Linux Terminal.

### Task 1 — Verify Docker Installation

```bash
docker version
```

### Task 2 — Check Docker CLI

```bash
docker --version
```

### Task 3 — Inspect Docker Engine

```bash
docker info
```

### Task 4 — Inspect Docker Objects

```bash
docker images
docker ps -a
docker network ls
docker volume ls
```

### Task 5 — Run a Test Container

```bash
docker run -it ubuntu
```

Di dalam container, jalankan:

```bash
cat /etc/os-release
```

Keluar dari container:

```bash
exit
```

Periksa kembali container:

```bash
docker ps -a
```

## 17. Learning Summary

Setelah mempelajari lesson ini, hal-hal utama yang harus dipahami adalah:

- Docker Engine memiliki tiga komponen utama: Docker Daemon, REST API, dan Docker CLI.
- Docker awalnya menggunakan LXC sebelum memperkenalkan Libcontainer.
- OCI dibentuk pada tahun 2015 untuk membuat standar container.
- OCI memiliki Runtime Specification dan Image Specification.
- Docker Engine versi 1.11 mengalami perubahan menjadi arsitektur modular.
- runC bertanggung jawab menjalankan container pada level rendah.
- containerd mengelola lifecycle container.
- containerd-shim membantu container tetap berjalan secara independen dari containerd.
- Docker memiliki empat objek utama: Images, Containers, Networks, dan Volumes.
- Registry digunakan untuk menyimpan dan mendistribusikan Docker Images.
- Linux namespaces dan cgroups menjadi bagian penting dari isolasi container.

## 18. References

- Docker Official Documentation: https://docs.docker.com/
- Open Container Initiative: https://opencontainers.org/
- Docker Hub: https://hub.docker.com/
- Linux Containers: https://linuxcontainers.org/
- runC GitHub Repository: https://github.com/opencontainers/runc
- containerd Documentation: https://containerd.io/
- KodeKloud Lesson: https://learn.kodekloud.com/user/courses/docker-certified-associate-exam-course/module/871494af-49f8-42e9-95e9-cb0df80c2b21/lesson/a5f2fdd6-86ad-44d2-a4e0-e9c164f4ae3a
