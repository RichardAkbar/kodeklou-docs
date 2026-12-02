
# Lab: Docker Engine Architecture — Inspect Docker Engine and Container Runtime

> **Course:** Docker Certified Associate Exam Course
> **Category:** Docker & Containerization
> **Level:** Beginner – Intermediate
> **Topic:** Docker Engine Architecture
> **Environment:** Ubuntu Linux / KodeKloud Playground
> **Tools:** Docker, Docker CLI, Linux, containerd, runC
> **Estimated Duration:** 90–120 minutes
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan konsep Docker Engine Architecture menggunakan Linux environment.

Kita akan berperan sebagai Junior DevOps Engineer yang bertugas melakukan pemeriksaan terhadap Docker Engine pada sebuah Linux server.

Praktik ini bertujuan untuk memahami bagaimana Docker bekerja di balik perintah yang kita jalankan melalui Docker CLI, bagaimana Docker Daemon mengelola container, serta bagaimana container runtime menjalankan container.

Aktivitas yang akan dilakukan:

- Memverifikasi instalasi Docker.
- Memeriksa Docker Client dan Docker Server.
- Memeriksa status Docker Daemon.
- Mengidentifikasi containerd dan runC.
- Memeriksa Docker Images.
- Membuat dan menjalankan container.
- Memeriksa Docker Networks dan Volumes.
- Memahami container lifecycle.
- Melakukan troubleshooting Docker Engine.
- Melakukan negative testing untuk memahami kondisi kegagalan.

## 2. Scenario

Kamu bekerja sebagai Junior DevOps Engineer di sebuah perusahaan yang menggunakan Docker untuk menjalankan aplikasi internal.

Tim Senior DevOps meminta kamu melakukan initial inspection terhadap sebuah Ubuntu server sebelum digunakan sebagai application server.

Sebelum server digunakan, kamu harus memastikan bahwa Docker Engine terinstal dengan benar, Docker Daemon dapat diakses, dan container runtime mampu menjalankan container.

Kamu juga diminta melakukan pemeriksaan terhadap Docker Objects serta mendokumentasikan hasil pengujian untuk diberikan kepada tim Senior DevOps.

Sebagai bagian dari pekerjaan tersebut, kamu harus menyelesaikan seluruh task secara berurutan dan memastikan setiap hasil pengujian sesuai dengan expected output.

## 3. Prerequisites

Sebelum memulai lab, pastikan environment memenuhi persyaratan berikut.

### 3.1 Environment Requirements

| Component | Requirement |
|---|---|
| Operating System | Ubuntu Linux |
| Docker Engine | Installed |
| Docker CLI | Installed |
| User Access | Sudo privileges atau akses Docker |
| Network | Internet access untuk pull image |
| Terminal | Linux Terminal |

### 3.2 Verify Linux Environment

Periksa sistem operasi:

```bash
cat /etc/os-release
```

Periksa hostname:

```bash
hostname
```

Periksa user:

```bash
whoami
```

Periksa hak akses sudo:

```bash
sudo -v
```

### 3.3 Verify Docker Availability

Jalankan:

```bash
docker --version
```

Kemudian:

```bash
docker version
```

Jika Docker belum terinstal, lakukan instalasi menggunakan dokumentasi resmi Docker sebelum melanjutkan lab.

Referensi instalasi:

https://docs.docker.com/engine/install/ubuntu/

**Expected Output:**

Informasi versi Docker CLI ditampilkan.

Perintah `docker version` menampilkan informasi Client dan Server jika Docker Daemon dapat diakses.

---

## 4. Lab Architecture

### 4.1 Architecture Overview

Dalam lab ini, kita akan memeriksa bagaimana komponen Docker Engine bekerja ketika user menjalankan container.

```text
                 Ubuntu Linux Server
                         |
                         v
                    Docker CLI
                         |
                         v
                     REST API
                         |
                         v
                 Docker Daemon
                    (dockerd)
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
                    /          \
             Namespaces       cgroups
                    \          /
                         |
                         v
                  Running Container
```

### 4.2 Target Configuration

| Component | Expected Condition |
|---|---|
| Docker CLI | Available |
| Docker Daemon | Active |
| containerd | Available |
| runC | Available |
| Docker Image | Ubuntu |
| Docker Container | Successfully created |
| Docker Network | Available |
| Docker Volume | Successfully created |

### 4.3 Lab Workflow

```text
Verify Docker Installation
          |
          v
Inspect Docker Daemon
          |
          v
Inspect Container Runtime
          |
          v
Inspect Docker Objects
          |
          v
Pull Docker Image
          |
          v
Create and Run Container
          |
          v
Inspect Container Lifecycle
          |
          v
Inspect Network and Volume
          |
          v
Negative Testing
          |
          v
Troubleshooting
          |
          v
Cleanup
```

---

## 5. Lab Tasks

## Task 1 — Verify Docker Installation

**Objective:**

Memastikan Docker CLI dan Docker Engine sudah terinstal serta dapat digunakan.

**Steps:**

1. Buka Linux Terminal.
2. Periksa versi Docker CLI.
3. Periksa informasi Docker Client dan Server.
4. Catat versi Docker yang digunakan.

**Commands:**

Periksa versi Docker:

```bash
docker --version
```

Periksa informasi Client dan Server:

```bash
docker version
```

**Verification:**

Pastikan output menampilkan informasi Docker Client dan Docker Server.

Perhatikan bagian:

- Client Version.
- API Version.
- Server Version.
- containerd Version.
- runc Version.

**Expected Output:**

Contoh:

```text
Docker version XX.XX.X
```

Contoh informasi `docker version`:

```text
Client:
 Version:           XX.XX.X
 API version:       XX.XX

Server:
 Engine:
  Version:          XX.XX.X
```

Versi aktual bergantung pada instalasi environment.

**Hint:**

Jika muncul error:

```text
Cannot connect to the Docker daemon
```

Kemungkinan Docker Daemon tidak berjalan atau Docker Client tidak dapat mengakses daemon.

Jangan langsung melakukan instalasi ulang. Lanjutkan pemeriksaan pada Task 2.

<details>
<summary>Solution / Reference</summary>

```bash
docker --version
docker version
```

Jika kedua perintah berhasil menampilkan informasi Docker Client dan Server, Docker dapat diakses dengan baik.

</details>

---

## Task 2 — Inspect Docker Daemon

**Objective:**

Memeriksa Docker Daemon (`dockerd`) sebagai background service yang bertanggung jawab mengelola Docker Objects.

**Steps:**

1. Periksa status Docker Service.
2. Identifikasi apakah service sedang aktif.
3. Periksa proses Docker Daemon.
4. Periksa informasi sistem Docker.

**Commands:**

Periksa status service:

```bash
sudo systemctl status docker
```

Periksa proses Docker Daemon:

```bash
ps aux | grep '[d]ockerd'
```

Periksa informasi Docker Engine:

```bash
docker info
```

**Verification:**

Pastikan Docker Service memiliki status:

```text
Active: active (running)
```

Pastikan proses `dockerd` terlihat pada hasil pemeriksaan.

Pada `docker info`, perhatikan:

- Server Version.
- Containers.
- Running Containers.
- Images.
- Storage Driver.

**Expected Output:**

Contoh status service:

```text
docker.service - Docker Application Container Engine
     Loaded: loaded
     Active: active (running)
```

Contoh proses:

```text
root    1234    1    ...    dockerd
```

PID dan detail output dapat berbeda.

**Hint:**

Jika Docker Service tidak aktif, periksa log sebelum melakukan perubahan:

```bash
sudo journalctl -u docker -n 50 --no-pager
```

<details>
<summary>Solution / Reference</summary>

```bash
sudo systemctl status docker
ps aux | grep '[d]ockerd'
docker info
```

Jika service memang berhenti dan tidak ada indikasi masalah konfigurasi, jalankan:

```bash
sudo systemctl start docker
```

Kemudian verifikasi kembali:

```bash
sudo systemctl status docker
```

</details>

---

## Task 3 — Inspect Docker Container Runtime

**Objective:**

Mengidentifikasi komponen container runtime yang digunakan Docker, khususnya containerd dan runC.

**Steps:**

1. Periksa informasi runtime melalui Docker.
2. Periksa versi containerd.
3. Periksa versi runC.
4. Periksa apakah containerd berjalan sebagai service.
5. Amati proses runtime yang tersedia.

**Commands:**

Periksa informasi Docker:

```bash
docker info
```

Cari informasi containerd:

```bash
containerd --version
```

Periksa runC:

```bash
runc --version
```

Periksa status containerd:

```bash
sudo systemctl status containerd
```

Periksa proses container runtime:

```bash
ps aux | grep -E '[c]ontainerd|[r]unc'
```

**Verification:**

Pastikan informasi versi containerd dan runC dapat ditemukan jika binary tersedia pada environment.

Perhatikan bahwa keberadaan binary, service, dan proses dapat berbeda berdasarkan instalasi Docker.

**Expected Output:**

Contoh:

```text
containerd github.com/containerd/containerd ...
```

Contoh:

```text
runc version ...
```

Status containerd dapat menampilkan:

```text
Active: active (running)
```

**Hint:**

Jika command `containerd` atau `runc` tidak ditemukan, jangan langsung menyimpulkan Docker rusak.

Periksa terlebih dahulu:

```bash
docker version
docker info
```

Pada beberapa instalasi, komponen runtime dapat dikelola melalui paket atau lokasi binary yang berbeda.

<details>
<summary>Solution / Reference</summary>

```bash
docker info
containerd --version
runc --version
sudo systemctl status containerd
ps aux | grep -E '[c]ontainerd|[r]unc'
```

Gunakan hasil yang tersedia pada environment sebagai bukti pemeriksaan.

</details>

---

## Task 4 — Inspect Docker Objects

**Objective:**

Memahami empat Docker Objects utama, yaitu Images, Containers, Networks, dan Volumes.

**Steps:**

1. Periksa Docker Images.
2. Periksa seluruh Containers.
3. Periksa Docker Networks.
4. Periksa Docker Volumes.
5. Catat resource yang tersedia sebelum membuat container.

**Commands:**

Periksa images:

```bash
docker images
```

Periksa containers:

```bash
docker ps -a
```

Periksa networks:

```bash
docker network ls
```

Periksa volumes:

```bash
docker volume ls
```

**Verification:**

Pastikan setiap perintah menampilkan daftar resource Docker yang sesuai.

Perhatikan:

| Object | Informasi yang Diperiksa |
|---|---|
| Images | Repository, Tag, Image ID |
| Containers | Container ID, Image, Status |
| Networks | Network ID, Name, Driver |
| Volumes | Volume Name, Driver |

**Expected Output:**

Contoh hasil `docker network ls`:

```text
NETWORK ID     NAME      DRIVER    SCOPE
xxxxxxxxxxxx   bridge    bridge    local
xxxxxxxxxxxx   host      host      local
xxxxxxxxxxxx   none      null      local
```

Resource dapat berbeda pada setiap environment.

**Hint:**

Gunakan:

```bash
docker ps -a
```

Bukan hanya `docker ps`, karena `docker ps` secara default hanya menampilkan container yang sedang berjalan.

<details>
<summary>Solution / Reference</summary>

```bash
docker images
docker ps -a
docker network ls
docker volume ls
```

Keempat command tersebut digunakan untuk menginspeksi empat jenis Docker Objects.

</details>

---

## Task 5 — Pull Docker Image from Registry

**Objective:**

Memahami bagaimana Docker mengambil image dari Docker Registry.

**Scenario:**

Tim Development meminta kamu menyiapkan Ubuntu Image untuk menjalankan pengujian aplikasi.

Image belum tentu tersedia secara lokal sehingga kamu harus mengambilnya dari registry.

**Steps:**

1. Periksa apakah image Ubuntu sudah tersedia.
2. Download image Ubuntu dari Docker Hub.
3. Periksa kembali daftar images.
4. Identifikasi repository dan tag image.

**Commands:**

Periksa image lokal:

```bash
docker images
```

Download Ubuntu Image:

```bash
docker pull ubuntu:22.04
```

Periksa kembali:

```bash
docker images
```

**Verification:**

Pastikan image `ubuntu` dengan tag `22.04` tersedia secara lokal.

**Expected Output:**

Contoh:

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
ubuntu       22.04     xxxxxxxxxxxx   ...           ...
```

Image ID dan ukuran dapat berbeda.

**Hint:**

Format image yang digunakan:

```text
repository:tag
```

Contoh:

```text
ubuntu:22.04
```

<details>
<summary>Solution / Reference</summary>

```bash
docker pull ubuntu:22.04
docker images
```

Docker akan mengambil image dari registry apabila image belum tersedia secara lokal.

</details>

---

## Task 6 — Create and Run Docker Container

**Objective:**

Membuat dan menjalankan container berdasarkan Ubuntu Image.

**Scenario:**

Kamu diminta membuat container sementara untuk melakukan pengujian pada Ubuntu environment.

**Steps:**

1. Gunakan Ubuntu Image yang sudah di-download.
2. Buat container dengan nama `architecture-lab`.
3. Jalankan container dalam interactive mode.
4. Periksa sistem operasi dari dalam container.
5. Keluar dari container.

**Commands:**

Jalankan container:

```bash
docker run -it --name architecture-lab ubuntu:22.04
```

Setelah masuk ke dalam container, jalankan:

```bash
cat /etc/os-release
```

Periksa hostname:

```bash
hostname
```

Periksa proses:

```bash
ps -ef
```

Keluar dari container:

```bash
exit
```

**Verification:**

Setelah keluar, periksa container:

```bash
docker ps -a
```

Pastikan container `architecture-lab` terdaftar.

**Expected Output:**

Di dalam container, informasi sistem operasi menunjukkan Ubuntu 22.04.

Setelah keluar:

```text
CONTAINER ID   IMAGE          COMMAND       STATUS
xxxxxxxxxxxx   ubuntu:22.04   "/bin/bash"   Exited
```

Container berstatus `Exited` karena shell interaktif telah dihentikan.

**Hint:**

Perhatikan perbedaan:

```bash
docker ps
```

dan:

```bash
docker ps -a
```

Container yang sudah berhenti tidak akan terlihat pada `docker ps`.

<details>
<summary>Solution / Reference</summary>

```bash
docker run -it --name architecture-lab ubuntu:22.04
```

Di dalam container:

```bash
cat /etc/os-release
hostname
ps -ef
exit
```

Kemudian:

```bash
docker ps -a
```

</details>

---

## Task 7 — Inspect Container Lifecycle

**Objective:**

Memahami lifecycle container menggunakan Docker CLI.

**Steps:**

1. Periksa status container.
2. Jalankan kembali container yang sudah berhenti.
3. Periksa container yang sedang berjalan.
4. Hentikan container.
5. Periksa kembali statusnya.

**Commands:**

Periksa semua container:

```bash
docker ps -a
```

Jalankan kembali container:

```bash
docker start architecture-lab
```

Periksa container aktif:

```bash
docker ps
```

Hentikan container:

```bash
docker stop architecture-lab
```

Periksa kembali:

```bash
docker ps -a
```

**Verification:**

Pastikan lifecycle container dapat diamati:

```text
Created
   |
   v
Running
   |
   v
Exited
```

Status aktual akan bergantung pada operasi yang dilakukan.

**Expected Output:**

Setelah `docker start`:

```text
architecture-lab
```

Setelah `docker stop`:

```text
architecture-lab
```

Periksa status akhir menggunakan:

```bash
docker ps -a
```

Container seharusnya berstatus `Exited`.

**Hint:**

Perintah `docker start` menjalankan kembali container yang sudah ada.

Perintah tersebut tidak membuat container baru.

<details>
<summary>Solution / Reference</summary>

```bash
docker start architecture-lab
docker ps
docker stop architecture-lab
docker ps -a
```

</details>

---

## Task 8 — Inspect Docker Network

**Objective:**

Memahami fungsi Docker Network dalam komunikasi antar-container.

**Scenario:**

Tim Development meminta kamu membuat network khusus untuk environment pengujian aplikasi.

**Steps:**

1. Periksa network yang tersedia.
2. Buat network baru.
3. Periksa network yang sudah dibuat.
4. Hubungkan container ke network.
5. Periksa detail network.

**Commands:**

Periksa network:

```bash
docker network ls
```

Buat network:

```bash
docker network create app-network
```

Periksa kembali:

```bash
docker network ls
```

Hubungkan container:

```bash
docker network connect app-network architecture-lab
```

Periksa detail network:

```bash
docker network inspect app-network
```

**Verification:**

Pastikan network `app-network` tersedia.

Periksa bagian `Containers` pada hasil inspect untuk mengetahui apakah container sudah terhubung.

**Expected Output:**

```text
NETWORK ID     NAME          DRIVER    SCOPE
xxxxxxxxxxxx   app-network   bridge    local
```

**Hint:**

Docker menyediakan beberapa network driver, salah satunya `bridge`, yang umum digunakan untuk komunikasi container pada satu Docker host.

<details>
<summary>Solution / Reference</summary>

```bash
docker network create app-network
docker network connect app-network architecture-lab
docker network inspect app-network
```

</details>

---

## Task 9 — Inspect Docker Volume

**Objective:**

Memahami persistent storage menggunakan Docker Volume.

**Scenario:**

Aplikasi membutuhkan penyimpanan data yang tidak hilang ketika container dihapus.

Kamu diminta membuat volume bernama `app-data`.

**Steps:**

1. Periksa volume yang tersedia.
2. Buat volume baru.
3. Periksa volume.
4. Jalankan container dengan volume tersebut.
5. Buat file pengujian di dalam volume.
6. Hapus container dan buat container baru menggunakan volume yang sama.
7. Pastikan file tetap tersedia.

**Commands:**

Periksa volume:

```bash
docker volume ls
```

Buat volume:

```bash
docker volume create app-data
```

Periksa detail:

```bash
docker volume inspect app-data
```

Jalankan container:

```bash
docker run -it --name volume-test \
  -v app-data:/data ubuntu:22.04
```

Di dalam container:

```bash
echo "Docker Volume Persistence Test" > /data/test.txt
cat /data/test.txt
```

Keluar:

```bash
exit
```

Hapus container:

```bash
docker rm volume-test
```

Buat container baru menggunakan volume yang sama:

```bash
docker run --rm \
  -v app-data:/data \
  ubuntu:22.04 \
  cat /data/test.txt
```

**Verification:**

Pastikan file tetap dapat dibaca meskipun container pertama sudah dihapus.

**Expected Output:**

```text
Docker Volume Persistence Test
```

**Hint:**

Volume memiliki lifecycle yang terpisah dari container.

Menghapus container tidak otomatis menghapus named volume yang digunakan.

<details>
<summary>Solution / Reference</summary>

```bash
docker volume create app-data

docker run -it --name volume-test \
  -v app-data:/data ubuntu:22.04
```

Di dalam container:

```bash
echo "Docker Volume Persistence Test" > /data/test.txt
cat /data/test.txt
exit
```

Kemudian:

```bash
docker rm volume-test

docker run --rm \
  -v app-data:/data \
  ubuntu:22.04 \
  cat /data/test.txt
```

</details>

---

## Task 10 — Negative Testing: Run a Non-Existing Image

**Objective:**

Memahami bagaimana Docker menangani permintaan image yang tidak tersedia.

**Scenario:**

Seorang developer salah mengetik nama image ketika menjalankan aplikasi.

Kamu diminta menguji bagaimana Docker menangani kondisi tersebut.

**Steps:**

1. Jalankan container menggunakan nama image yang tidak valid.
2. Amati pesan error.
3. Identifikasi penyebab kegagalan.
4. Bandingkan dengan penggunaan image yang benar.

**Commands:**

Jalankan:

```bash
docker run --name invalid-test \
  image-that-does-not-exist:999
```

**Verification:**

Perhatikan pesan error yang ditampilkan Docker.

Periksa apakah image tersedia:

```bash
docker images
```

**Expected Output:**

Docker dapat menampilkan pesan seperti:

```text
Unable to find image 'image-that-does-not-exist:999' locally
```

Kemudian Docker akan mencoba mengakses registry dan kemungkinan gagal karena image atau tag tidak tersedia.

**Hint:**

Docker akan mencari image secara lokal terlebih dahulu.

Jika image tidak tersedia, Docker mencoba mengambilnya dari registry sesuai nama image yang diberikan.

<details>
<summary>Solution / Reference</summary>

Gunakan image yang valid:

```bash
docker pull ubuntu:22.04
```

Kemudian:

```bash
docker run --rm ubuntu:22.04 echo "Container is running"
```

</details>

---

## Task 11 — Troubleshoot Docker Daemon Connection

**Objective:**

Memahami langkah pemeriksaan ketika Docker CLI tidak dapat berkomunikasi dengan Docker Daemon.

**Scenario:**

Seorang engineer melaporkan bahwa perintah Docker gagal dijalankan karena Docker Daemon tidak dapat diakses.

Kamu diminta melakukan diagnosis tanpa langsung menginstal ulang Docker.

**Steps:**

1. Periksa koneksi Docker Client dan Server.
2. Periksa status Docker Service.
3. Periksa log Docker Service.
4. Identifikasi kemungkinan penyebab.
5. Jika service memang berhenti dan aman untuk dijalankan, aktifkan kembali service.

**Commands:**

Periksa koneksi:

```bash
docker version
```

Periksa status:

```bash
sudo systemctl status docker
```

Periksa log:

```bash
sudo journalctl -u docker -n 50 --no-pager
```

Jika Docker Service berhenti:

```bash
sudo systemctl start docker
```

Periksa kembali:

```bash
sudo systemctl status docker
docker version
```

**Verification:**

Pastikan Docker Client dapat mengakses Docker Server.

**Expected Output:**

```text
Active: active (running)
```

Informasi Client dan Server juga dapat ditampilkan oleh:

```bash
docker version
```

**Hint:**

Jangan menghapus Docker Socket atau mengubah permission secara sembarangan.

Lakukan pemeriksaan status service dan log terlebih dahulu.

<details>
<summary>Solution / Reference</summary>

```bash
sudo systemctl status docker
sudo journalctl -u docker -n 50 --no-pager
sudo systemctl start docker
docker version
```

Jika service gagal dijalankan, analisis pesan error pada journal sebelum melakukan perubahan konfigurasi.

</details>

---

## 6. Screenshot Documentation

Ambil screenshot berikut untuk dokumentasi GitHub.

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Docker Installation | Output `docker --version` dan `docker version` |
| 2 | Docker Daemon | Status `docker.service` dengan Active running |
| 3 | Container Runtime | Informasi versi containerd dan runC jika tersedia |
| 4 | Docker Objects | Output images, containers, networks, dan volumes |
| 5 | Docker Registry | Proses pull Ubuntu Image |
| 6 | Container Execution | Terminal ketika berada di dalam Ubuntu container |
| 7 | Container Lifecycle | Output `docker ps` dan `docker ps -a` |
| 8 | Docker Network | Network `app-network` dan hasil inspect |
| 9 | Docker Volume | Bukti file tetap tersedia setelah container dihapus |
| 10 | Negative Testing | Pesan error ketika menggunakan image yang tidak valid |
| 11 | Troubleshooting | Bukti pemeriksaan status Docker Daemon |

### Screenshot Guidelines

- Pastikan command dan output terlihat jelas.
- Jangan memotong bagian penting terminal.
- Hindari menampilkan password, token, atau credential.
- Gunakan nama file yang terstruktur.
- Simpan screenshot di folder `screenshots/`.

Contoh struktur:

```text
docker-engine-architecture/
│
├── README.md
│
└── screenshots/
    ├── 01-docker-version.png
    ├── 02-docker-daemon.png
    ├── 03-container-runtime.png
    ├── 04-docker-objects.png
    ├── 05-docker-pull.png
    ├── 06-container-execution.png
    ├── 07-container-lifecycle.png
    ├── 08-docker-network.png
    ├── 09-docker-volume.png
    ├── 10-negative-testing.png
    └── 11-troubleshooting.png
```

---

## 7. Cleanup

Setelah seluruh task selesai, lakukan cleanup terhadap resource yang dibuat selama lab.

**Warning:** Pastikan tidak ada data penting di dalam container atau volume sebelum melakukan penghapusan.

### 7.1 Stop Container

```bash
docker stop architecture-lab
```

### 7.2 Remove Container

```bash
docker rm architecture-lab
```

### 7.3 Remove Network

```bash
docker network rm app-network
```

### 7.4 Remove Volume

Pastikan volume tidak lagi digunakan oleh container.

```bash
docker volume rm app-data
```

### 7.5 Remove Remaining Test Container

Periksa:

```bash
docker ps -a
```

Jika terdapat container pengujian yang masih tersisa, hapus sesuai kebutuhan.

### 7.6 Verify Cleanup

```bash
docker ps -a
docker network ls
docker volume ls
```

Pastikan resource yang dibuat selama lab sudah dibersihkan.

Catatan: Jangan menghapus Docker Images bawaan atau resource lain yang sudah ada sebelum lab jika masih digunakan.

---

## 8. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Cannot connect to Docker Daemon | Docker Service tidak berjalan | Periksa dan jalankan Docker Service |
| Permission denied | User tidak memiliki akses Docker | Periksa permission dan gunakan sudo jika diperlukan |
| Image not found | Image atau tag tidak tersedia | Periksa nama image dan registry |
| Container exited | Proses utama container berhenti | Periksa `docker logs` |
| Network already exists | Network sudah dibuat sebelumnya | Periksa menggunakan `docker network ls` |
| Volume already exists | Volume sudah tersedia | Periksa menggunakan `docker volume ls` |
| Container name already in use | Nama container sudah digunakan | Periksa `docker ps -a` |
| Pull image failed | Masalah konektivitas atau registry | Periksa jaringan dan akses registry |

### Useful Troubleshooting Commands

```bash
docker version
docker info
docker ps -a
docker images
docker logs architecture-lab
docker network ls
docker volume ls
sudo systemctl status docker
sudo journalctl -u docker -n 50 --no-pager
```

---

## 9. Additional Challenges

Setelah menyelesaikan semua task, coba kerjakan tantangan berikut tanpa melihat hint.

### Challenge 1 — Multiple Containers

Buat dua container dari image Ubuntu dengan nama berbeda.

Persyaratan:

- Container pertama bernama `app-01`.
- Container kedua bernama `app-02`.
- Gunakan image yang sama.
- Periksa keduanya menggunakan `docker ps -a`.

### Challenge 2 — Custom Docker Network

Buat network bernama `production-network`.

Persyaratan:

- Gunakan bridge driver.
- Hubungkan kedua container ke network tersebut.
- Periksa hasil menggunakan `docker network inspect`.

### Challenge 3 — Persistent Data

Buat volume bernama `production-data`.

Persyaratan:

- Mount volume ke container.
- Buat file di dalam volume.
- Hapus container.
- Buat container baru menggunakan volume yang sama.
- Buktikan file masih tersedia.

### Challenge 4 — Runtime Inspection

Lakukan pemeriksaan kembali terhadap:

- Docker Daemon.
- containerd.
- runC.
- Docker Client.
- Docker Server.

Tuliskan fungsi masing-masing komponen berdasarkan hasil pembelajaran.

---

## 10. Reflection

Jawab pertanyaan berikut setelah menyelesaikan lab.

1. Apa perbedaan Docker CLI dan Docker Daemon?
2. Mengapa Docker membutuhkan REST API?
3. Apa fungsi containerd dalam Docker Engine?
4. Apa perbedaan containerd dan runC?
5. Mengapa containerd-shim diperlukan?
6. Apa fungsi Linux namespaces dan cgroups?
7. Apa perbedaan Docker Image dan Container?
8. Mengapa Docker Volume diperlukan dalam production environment?
9. Bagaimana Docker menangani image yang belum tersedia secara lokal?
10. Apa langkah pertama yang kamu lakukan ketika Docker Daemon tidak dapat diakses?

---

## 11. Completion Checklist

Gunakan checklist berikut untuk memastikan seluruh aktivitas lab telah diselesaikan.

### Docker Engine Inspection

- [ ] Memeriksa Docker CLI Version.
- [ ] Memeriksa Docker Client dan Server.
- [ ] Memeriksa Docker Daemon.
- [ ] Memeriksa containerd.
- [ ] Memeriksa runC.

### Docker Objects

- [ ] Memeriksa Docker Images.
- [ ] Memeriksa Containers.
- [ ] Memeriksa Networks.
- [ ] Memeriksa Volumes.

### Container Operations

- [ ] Melakukan pull Ubuntu Image.
- [ ] Membuat container.
- [ ] Menjalankan container.
- [ ] Menghentikan container.
- [ ] Menjalankan kembali container.
- [ ] Memeriksa container lifecycle.

### Networking and Storage

- [ ] Membuat Docker Network.
- [ ] Menghubungkan container ke network.
- [ ] Membuat Docker Volume.
- [ ] Menguji persistent storage.

### Troubleshooting and Cleanup

- [ ] Melakukan negative testing.
- [ ] Melakukan troubleshooting Docker Daemon.
- [ ] Menyelesaikan additional challenges.
- [ ] Mengambil seluruh screenshot.
- [ ] Melakukan cleanup.
- [ ] Menjawab reflection questions.

---

## 12. References

### Official Documentation

- Docker Documentation: https://docs.docker.com/
- Docker Engine: https://docs.docker.com/engine/
- Docker CLI Reference: https://docs.docker.com/reference/cli/docker/
- Docker Images: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/
- Docker Containers: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/
- Docker Networks: https://docs.docker.com/engine/network/
- Docker Volumes: https://docs.docker.com/engine/storage/volumes/
- Open Container Initiative: https://opencontainers.org/
- runC Repository: https://github.com/opencontainers/runc
- containerd Documentation: https://containerd.io/

### Course Material

- KodeKloud — Docker Certified Associate Exam Course
- Lesson: Docker Engine Architecture

https://learn.kodekloud.com/user/courses/docker-certified-associate-exam-course/module/871494af-49f8-42e9-95e9-cb0df80c2b21/lesson/a5f2fdd6-86ad-44d2-a4e0-e9c164f4ae3a

---

**End of Lab — Docker Engine Architecture**
