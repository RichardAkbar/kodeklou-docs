# Lab: Basic Container Operations

> **Course:** Docker Certified Associate Exam Course  
> **Category:** Docker Fundamentals and Container Management  
> **Level:** Beginner  
> **Topic:** Basic Container Operations  
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground  
> **Tools:** Docker Engine, Docker CLI  
> **Estimated Duration:** 60–90 minutes  
> **Status:** Not Started

---

## 1. Tujuan

Pada lab ini, kita akan mempraktikkan dasar-dasar pengelolaan Docker Container menggunakan Docker CLI.

Setelah menyelesaikan lab, kita diharapkan mampu:

- Memahami struktur perintah Docker CLI.
- Membuat dan menjalankan container.
- Melihat daftar container.
- Memahami container lifecycle.
- Menggunakan interactive mode.
- Memberikan nama pada container.
- Menjalankan container dalam detached mode.
- Melakukan troubleshooting dasar.

## 2. Skenario

Kamu berperan sebagai Junior DevOps Engineer di sebuah perusahaan yang sedang mengembangkan aplikasi berbasis container.

Tim membutuhkan beberapa container untuk menjalankan aplikasi web dan melakukan pengujian menggunakan Ubuntu.

Tugasmu adalah membuat, menjalankan, memeriksa, dan mengelola container menggunakan Docker CLI.

## 3. Prasyarat

| Requirement | Description |
|---|---|
| Docker Engine | Terinstal dan berjalan |
| Docker CLI | Untuk mengelola container |
| Linux Terminal | Ubuntu atau KodeKloud Playground |
| Internet | Untuk mengunduh Docker Image |

### Verifikasi Docker

```bash
docker --version
docker version
docker info
```

**Expected Output (contoh):**

```text
Client:
 Version: ...

Server:
 Engine:
  Version: ...
```

> [!NOTE]
> Versi Docker dapat berbeda tergantung environment yang digunakan.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A[Docker CLI] --> B[Docker Engine]
    B --> C[Docker Daemon]
    C --> D[Ubuntu Container]
    C --> E[HTTPD Container]
    D --> F[Interactive Shell]
    E --> G[Web Server Process]
```

### Target Configuration

| Container Name | Image | Purpose |
|---|---|---|
| ubuntu-test | ubuntu | Container lifecycle |
| ubuntu-interactive | ubuntu | Interactive shell |
| webapp | ubuntu | Container naming |
| web-server | httpd | Detached mode |

---

## 5. Task 1 — Verify Docker Environment

### Tujuan

Memastikan Docker Engine berjalan dan Docker CLI dapat berkomunikasi dengan Docker Daemon.

### Langkah

1. Buka Linux Terminal.
2. Periksa versi Docker.
3. Periksa informasi Docker Engine.
4. Pastikan Docker Client dan Server tersedia.

### Commands

```bash
docker --version
docker version
docker info
```

### Verifikasi

Pastikan informasi Docker Client dan Server berhasil ditampilkan.

### Expected Output (contoh)

```text
Docker version XX.XX.X

Client:
 Version: ...

Server:
 Engine:
  Version: ...
```

### Hint / Solusi

<details>
<summary>Show Hint</summary>

Jika Docker Daemon tidak berjalan, periksa status service:

```bash
sudo systemctl status docker
```

Jika diperlukan:

```bash
sudo systemctl start docker
```

</details>

---

## 6. Task 2 — Create a Container

### Tujuan

Membuat container Ubuntu tanpa langsung menjalankannya menggunakan `docker container create`.

### Langkah

1. Buat container dari image Ubuntu.
2. Perhatikan Container ID.
3. Periksa daftar seluruh container.
4. Identifikasi status container.

### Commands

```bash
docker container create --name ubuntu-test ubuntu
```

Periksa container:

```bash
docker container ls -a
```

### Verifikasi

Pastikan container berhasil dibuat dengan nama `ubuntu-test` dan status `Created`.

### Expected Output (contoh)

```text
CONTAINER ID   IMAGE    STATUS     NAMES
xxxxxxxxxxxx   ubuntu   Created    ubuntu-test
```

### Hint / Solusi

<details>
<summary>Show Hint</summary>

Perintah `docker container create` hanya membuat container. Container belum menjalankan proses utamanya.

</details>

---

## 7. Task 3 — List Docker Containers

### Tujuan

Memahami cara menampilkan container berdasarkan status dan kebutuhan informasi.

### Langkah

Jalankan perintah berikut dan bandingkan hasilnya.

### Commands

Container yang sedang berjalan:

```bash
docker container ls
```

Seluruh container:

```bash
docker container ls -a
```

Container terakhir dibuat:

```bash
docker container ls -l
```

Container ID yang berjalan:

```bash
docker container ls -q
```

Seluruh Container ID:

```bash
docker container ls -aq
```

### Verifikasi

| Command | Function |
|---|---|
| `docker container ls` | Menampilkan container yang berjalan |
| `docker container ls -a` | Menampilkan seluruh container |
| `docker container ls -l` | Menampilkan container terakhir dibuat |
| `docker container ls -q` | Menampilkan ID container yang berjalan |
| `docker container ls -aq` | Menampilkan ID seluruh container |

### Expected Output (contoh)

```text
CONTAINER ID
xxxxxxxxxxxx
```

### Hint / Solusi

<details>
<summary>Show Hint</summary>

- `-a` menampilkan seluruh container.
- `-q` menampilkan Container ID saja.

</details>

---

## 8. Task 4 — Start an Existing Container

### Tujuan

Menjalankan container yang sebelumnya dibuat menggunakan `docker container create`.

### Langkah

1. Identifikasi container `ubuntu-test`.
2. Jalankan container menggunakan perintah `start`.
3. Periksa status container.
4. Amati perubahan lifecycle container.

### Commands

```bash
docker container start ubuntu-test
```

Periksa status:

```bash
docker container ls -a
```

### Verifikasi

Perhatikan perubahan status container setelah dijalankan.

Container Ubuntu dapat langsung berhenti kembali karena proses utamanya selesai.

### Expected Output (contoh)

```text
CONTAINER ID   IMAGE    STATUS
xxxxxxxxxxxx   ubuntu   Exited (0)
```

### Hint / Solusi

<details>
<summary>Show Hint</summary>

`docker container start` menjalankan container yang sudah dibuat.

Container hanya akan tetap berjalan selama proses utamanya masih aktif.

</details>

---

## 9. Task 5 — Create and Start Container Using Run

### Tujuan

Memahami penggunaan `docker container run` untuk membuat sekaligus menjalankan container.

### Langkah

1. Jalankan container menggunakan image HTTPD.
2. Amati proses yang berjalan.
3. Buka terminal kedua.
4. Periksa status container.

### Commands

```bash
docker container run httpd
```

Pada terminal kedua:

```bash
docker container ls
```

### Verifikasi

Pastikan container HTTPD berhasil berjalan.

### Expected Output (contoh)

```text
CONTAINER ID   IMAGE   STATUS
xxxxxxxxxxxx   httpd   Up ...
```

### Perbedaan Command

| Command | Function |
|---|---|
| `docker container create` | Membuat container |
| `docker container start` | Menjalankan container yang sudah dibuat |
| `docker container run` | Membuat dan menjalankan container |

### Hint / Solusi

<details>
<summary>Show Hint</summary>

`docker container run` menggabungkan proses create dan start.

Jika image belum tersedia secara lokal, Docker akan mencoba mengunduh image dari registry.

</details>

---

## 10. Task 6 — Understand Ephemeral Containers

### Tujuan

Memahami mengapa container Ubuntu dapat langsung berhenti setelah dijalankan.

### Langkah

Jalankan container Ubuntu:

```bash
docker container run ubuntu
```

Periksa seluruh container:

```bash
docker container ls -a
```

Amati status container.

### Verifikasi

Pastikan container Ubuntu berhenti setelah proses utamanya selesai.

### Expected Output (contoh)

```text
CONTAINER ID   IMAGE    STATUS
xxxxxxxxxxxx   ubuntu   Exited (0)
```

### Konsep Penting

Container hanya berjalan selama proses utamanya masih aktif.

Ketika proses utama selesai, container akan berhenti.

Image Ubuntu menyediakan shell, tetapi shell dapat langsung selesai jika tidak tersedia interactive terminal.

### Hint / Solusi

<details>
<summary>Show Hint</summary>

Untuk menjalankan container dengan interactive shell:

```bash
docker container run -it ubuntu
```

Flag:

- `-i`: Keep STDIN open.
- `-t`: Allocate a pseudo-TTY.

</details>

---

## 11. Task 7 — Run Interactive Container

### Tujuan

Menjalankan Ubuntu container menggunakan interactive mode dan mengakses shell di dalam container.

### Langkah

1. Jalankan Ubuntu menggunakan flag `-it`.
2. Periksa hostname container.
3. Jalankan beberapa Linux commands.
4. Keluar dari container.
5. Periksa kembali status container.

### Commands

Jalankan container:

```bash
docker container run -it --name ubuntu-interactive ubuntu
```

Di dalam container:

```bash
hostname
whoami
cat /etc/os-release
```

Keluar dari container:

```bash
exit
```

Periksa status:

```bash
docker container ls -a
```

### Verifikasi

Pastikan:

- Berhasil masuk ke Ubuntu shell.
- Perintah Linux dapat dijalankan.
- Hostname menunjukkan identitas container.
- Container berhenti setelah shell utama selesai.

### Expected Output (contoh)

```text
root@xxxxxxxxxxxx:/#
```

### Hint / Solusi

<details>
<summary>Show Hint</summary>

Gunakan kombinasi `-it`:

```bash
docker container run -it ubuntu
```

Flag tersebut harus ditulis sebelum nama image.

</details>

---

## 12. Task 8 — Name and Rename a Container

### Tujuan

Membuat container dengan nama tertentu dan memahami cara mengganti nama container.

### Langkah

1. Buat container Ubuntu dengan nama `webapp`.
2. Jalankan dalam detached mode.
3. Periksa nama container.
4. Ubah nama menjadi `webapp-production`.

### Commands

Buat container:

```bash
docker container run -itd --name webapp ubuntu
```

Periksa:

```bash
docker container ls -a
```

Ubah nama:

```bash
docker container rename webapp webapp-production
```

Periksa kembali:

```bash
docker container ls -a
```

### Verifikasi

Pastikan nama container berubah menjadi `webapp-production`.

### Expected Output (contoh)

```text
CONTAINER ID   IMAGE    STATUS    NAMES
xxxxxxxxxxxx   ubuntu   Up ...    webapp-production
```

### Hint / Solusi

<details>
<summary>Show Hint</summary>

Gunakan `--name` ketika membuat container:

```bash
docker container run -itd --name webapp ubuntu
```

Gunakan `rename` untuk mengganti nama:

```bash
docker container rename webapp webapp-production
```

</details>

---

## 13. Task 9 — Run Container in Detached Mode

### Tujuan

Menjalankan container di background menggunakan detached mode.

### Langkah

1. Jalankan HTTPD menggunakan flag `-d`.
2. Berikan nama `web-server`.
3. Periksa status container.
4. Hubungkan terminal ke proses utama menggunakan `attach`.

### Commands

Jalankan container:

```bash
docker container run -d --name web-server httpd
```

Periksa:

```bash
docker container ls
```

Hubungkan terminal:

```bash
docker container attach web-server
```

### Verifikasi

Pastikan:

- Container berjalan di background.
- Container memiliki nama `web-server`.
- Status container menunjukkan `Up`.

### Expected Output (contoh)

```text
CONTAINER ID   IMAGE   STATUS    NAMES
xxxxxxxxxxxx   httpd   Up ...    web-server
```

### Konsep Penting

Detached mode memungkinkan container berjalan di background sehingga terminal dapat digunakan untuk pekerjaan lain.

Perintah `attach` menghubungkan terminal ke proses utama container.

> [!WARNING]
> Jangan sembarangan mengirim input atau sinyal melalui terminal yang di-attach karena dapat memengaruhi proses utama container.

### Hint / Solusi

<details>
<summary>Show Hint</summary>

```bash
docker container run -d --name web-server httpd
docker container attach web-server
```

</details>

---

## 14. Task 10 — Negative Test: Invalid Image

### Tujuan

Memahami bagaimana Docker merespons ketika image yang diminta tidak tersedia.

### Langkah

1. Jalankan container menggunakan nama image yang tidak valid.
2. Amati pesan error.
3. Identifikasi penyebab kegagalan.

### Commands

```bash
docker container run invalid-image-for-testing
```

### Verifikasi

Pastikan Docker menampilkan pesan bahwa image tidak ditemukan atau proses pull gagal.

### Expected Output (contoh)

```text
Unable to find image 'invalid-image-for-testing:latest' locally
```

Pesan berikutnya dapat menunjukkan kegagalan pencarian image pada registry.

### Hint / Solusi

<details>
<summary>Show Hint</summary>

Periksa kembali nama image yang digunakan.

Contoh image valid:

```bash
ubuntu
httpd
```

</details>

---

## 15. Challenge Tambahan

Setelah menyelesaikan seluruh task, coba tantangan berikut tanpa melihat hint.

### Challenge 1 — Multiple Containers

Buat tiga container Ubuntu dengan nama berbeda:

- `dev-container`
- `staging-container`
- `production-container`

Periksa seluruh container.

### Challenge 2 — Container ID

Tampilkan hanya Container ID dari seluruh container.

### Challenge 3 — Interactive Shell

Jalankan Ubuntu dalam interactive mode dan periksa hostname serta versi sistem operasi.

### Challenge 4 — Detached Web Server

Jalankan HTTPD dalam detached mode dengan nama `production-web`.

### Challenge 5 — Command Comparison

Jelaskan perbedaan:

```bash
docker container create ubuntu
```

dan:

```bash
docker container run ubuntu
```

---

## 16. Cleanup

> [!WARNING]
> Perintah cleanup dapat menghapus container. Pastikan seluruh praktik dan screenshot sudah selesai sebelum menjalankan perintah berikut.

### Step 1 — Identify Containers

Periksa seluruh container:

```bash
docker container ls -a
```

### Step 2 — Remove Lab Containers

Hapus container yang dibuat selama lab:

```bash
docker container rm -f ubuntu-test ubuntu-interactive webapp-production web-server production-web
```

> [!NOTE]
> Jika ada nama container yang tidak ditemukan karena task belum dilakukan, hapus container berdasarkan nama yang memang tersedia.

Untuk container lainnya:

```bash
docker container rm -f <container_id>
```

### Step 3 — Verify Cleanup

```bash
docker container ls -a
```

Pastikan container yang dibuat selama lab sudah tidak tersedia.

---

## 17. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Docker daemon unavailable | Docker Engine tidak berjalan | Periksa service Docker |
| Container langsung berhenti | Main process selesai | Gunakan interactive mode |
| Container tidak muncul di `docker container ls` | Container sudah berhenti | Gunakan `docker container ls -a` |
| Container name already in use | Nama sudah digunakan | Gunakan nama lain atau rename |
| Image not found | Nama image salah atau tidak tersedia | Periksa nama image |
| Container ID tidak dikenali | ID tidak lengkap atau ambigu | Gunakan ID lengkap |
| Tidak dapat mengakses Docker Daemon | Permission atau service bermasalah | Periksa akses dan status Docker |

---

## 18. Industry Relevance

Dalam lingkungan production, seorang DevOps Engineer perlu memahami container lifecycle untuk mengelola aplikasi secara efektif.

| Knowledge | Real-World Application |
|---|---|
| Container Creation | Membuat container untuk aplikasi |
| Container Listing | Memeriksa workload yang berjalan |
| Interactive Mode | Debugging dan troubleshooting |
| Container Naming | Mempermudah identifikasi service |
| Detached Mode | Menjalankan aplikasi di background |
| Container Lifecycle | Memahami proses start dan exit |

Contohnya, ketika aplikasi web mengalami gangguan, engineer perlu memeriksa apakah container masih berjalan, apakah proses utamanya berhenti, dan apakah container menggunakan konfigurasi yang benar.

Pemahaman ini menjadi fondasi sebelum mempelajari Docker Networking, Volumes, Docker Compose, dan Container Troubleshooting.

---

## 19. Refleksi

Jawab pertanyaan berikut berdasarkan praktik yang sudah dilakukan.

1. Apa perbedaan `docker container create` dan `docker container run`?
2. Mengapa container Ubuntu dapat langsung berhenti setelah dijalankan?
3. Apa fungsi flag `-i` dan `-t`?
4. Mengapa container perlu diberikan nama?
5. Apa perbedaan attached mode dan detached mode?
6. Apa fungsi `docker container attach`?
7. Mengapa container hanya berjalan selama proses utamanya masih aktif?
8. Apa yang terjadi ketika Docker tidak menemukan image yang diminta?

---

## 20. Screenshot Documentation

Ambil screenshot berikut sebagai bukti praktik untuk dokumentasi GitHub.

| No. | Screenshot | Content |
|---|---|---|
| 1 | Docker Version | Output `docker version` |
| 2 | Docker Info | Informasi Docker Engine |
| 3 | Container Created | Container dengan status Created |
| 4 | Container Listing | Output `docker container ls -a` |
| 5 | Container Started | Hasil menjalankan container |
| 6 | Ephemeral Container | Ubuntu container dengan status Exited |
| 7 | Interactive Shell | Terminal Ubuntu di dalam container |
| 8 | Named Container | Container dengan nama webapp-production |
| 9 | Detached Container | HTTPD container dengan status Up |
| 10 | Negative Test | Error ketika menggunakan invalid image |

### Recommended Directory Structure

```text
basic-container-operations/
├── README.md
└── screenshots/
    ├── 01-docker-version.png
    ├── 02-docker-info.png
    ├── 03-container-created.png
    ├── 04-container-listing.png
    ├── 05-container-started.png
    ├── 06-ephemeral-container.png
    ├── 07-interactive-shell.png
    ├── 08-named-container.png
    ├── 09-detached-container.png
    └── 10-negative-test.png
```

---

## 21. Checklist Penyelesaian

- [ ] Docker Engine berhasil diverifikasi.
- [ ] Berhasil membuat container.
- [ ] Memahami cara melihat daftar container.
- [ ] Berhasil menjalankan existing container.
- [ ] Memahami perbedaan `create` dan `run`.
- [ ] Memahami ephemeral container.
- [ ] Berhasil menggunakan interactive mode.
- [ ] Berhasil memberikan nama container.
- [ ] Berhasil menggunakan detached mode.
- [ ] Berhasil melakukan negative test.
- [ ] Berhasil melakukan cleanup.
- [ ] Mengambil screenshot dokumentasi.
- [ ] Menjawab pertanyaan refleksi.

---

## 22. Referensi

- Docker CLI Documentation: https://docs.docker.com/reference/cli/docker/
- Docker Container Commands: https://docs.docker.com/reference/cli/docker/container/
- Docker Documentation: https://docs.docker.com/

---

**Lab Status:** Not Started

**Next Step:** Complete Task 1 — Verify Docker Environment.