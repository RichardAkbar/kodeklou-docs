# Lab: Interacting with a Running Container

> **Course:** Docker Certified Associate Exam Course  
> **Category:** Docker Fundamentals and Container Management  
> **Level:** Beginner  
> **Topic:** Interacting with a Running Container  
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground  
> **Tools:** Docker Engine, Docker CLI  
> **Estimated Duration:** 60–90 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan cara berinteraksi dengan Docker Container yang sedang berjalan.

Fokus utama lab adalah memahami bagaimana cara meninggalkan container tanpa menghentikannya, menjalankan command di dalam container, membuka interactive shell baru, serta menghubungkan terminal kembali ke main process container.

Kita akan menggunakan Ubuntu Container sebagai environment troubleshooting dan HTTPD Container sebagai contoh aplikasi yang berjalan di background.

### Learning Objectives

Setelah menyelesaikan lab ini, kita diharapkan mampu:

- Memahami perbedaan `exit` dan detach.
- Melakukan detach menggunakan `Ctrl + P` kemudian `Ctrl + Q`.
- Memastikan container tetap berjalan setelah detach.
- Menjalankan one-off command menggunakan `docker exec`.
- Membuka interactive shell menggunakan `docker exec -it`.
- Memeriksa process di dalam container.
- Memahami perbedaan `docker exec` dan `docker attach`.
- Melakukan troubleshooting tanpa menghentikan main process container.

---

## 2. Scenario

Kamu berperan sebagai Junior DevOps Engineer yang bertugas melakukan troubleshooting terhadap aplikasi yang berjalan menggunakan Docker Container.

Tim development melaporkan bahwa aplikasi mengalami masalah dan membutuhkan pemeriksaan langsung terhadap environment container.

Namun, aplikasi sedang berjalan dan tidak boleh dihentikan hanya karena engineer perlu melakukan inspeksi.

Sebagai DevOps Engineer, kamu harus mampu:

1. Menjalankan container Ubuntu.
2. Meninggalkan terminal tanpa menghentikan container.
3. Menjalankan command di dalam container yang sedang berjalan.
4. Membuka shell baru untuk melakukan troubleshooting.
5. Memeriksa process dan terminal di dalam container.
6. Menghubungkan kembali terminal ke main process.
7. Memastikan container tetap berjalan setelah troubleshooting.

---

## 3. Prerequisites

Sebelum memulai lab, pastikan environment sudah memenuhi kebutuhan berikut.

| Requirement | Description |
|---|---|
| Docker Engine | Docker sudah terinstal dan berjalan |
| Docker CLI | Digunakan untuk mengelola container |
| Linux Terminal | Ubuntu atau KodeKloud Playground |
| Internet Connection | Untuk download Docker Image |
| Basic Docker Knowledge | Memahami container, image, dan container lifecycle |

### Verify Docker Installation

Periksa versi Docker:

```bash
docker --version
```

Periksa Docker Client dan Server:

```bash
docker version
```

Periksa informasi Docker Engine:

```bash
docker info
```

### Verify Docker Service

Pada Linux dengan systemd:

```bash
sudo systemctl status docker
```

### Expected Output

Contoh:

```text
Docker version XX.XX.X
```

Pada bagian Docker Server, pastikan informasi Engine tersedia.

> [!NOTE]
> Lab ini menggunakan Docker CLI dengan asumsi Docker Engine sudah tersedia. Versi Docker dapat berbeda sesuai environment.

---

## 4. Lab Architecture

### Architecture Diagram

```mermaid
flowchart TD
    A[Host Terminal] --> B[Docker CLI]
    B --> C[Docker Engine]
    C --> D[Ubuntu Container]
    C --> E[HTTPD Container]

    D --> F[Main Process: Bash]
    F --> G[Detach: Ctrl-P Ctrl-Q]
    G --> H[Container Running in Background]

    H --> I[docker exec]
    I --> J[New Interactive Shell]
    J --> K[Process Inspection]
    K --> L[Exit Additional Shell]

    H --> M[docker attach]
    M --> F
```

### Target Configuration

| Container Name | Image | Purpose |
|---|---|---|
| ubuntu-interaction | ubuntu | Detach and reattach |
| ubuntu-exec | ubuntu | One-off command and interactive shell |
| web-troubleshooting | httpd | Simulated application troubleshooting |

### Expected Container State

| Container | Main Process | Expected State |
|---|---|---|
| ubuntu-interaction | Bash | Running |
| ubuntu-exec | Bash | Running |
| web-troubleshooting | HTTPD | Running |

---

## 5. Task 1 — Start an Interactive Container

### Objective

Membuat Ubuntu Container menggunakan interactive mode dan memahami hubungan antara main process dengan container lifecycle.

### Steps

1. Jalankan Ubuntu Container.
2. Masuk ke interactive shell.
3. Periksa hostname container.
4. Periksa user yang digunakan.
5. Periksa status container dari terminal lain.

### Commands

Jalankan container:

```bash
docker container run -it --name ubuntu-interaction ubuntu
```

Di dalam container:

```bash
hostname
```

Periksa user:

```bash
whoami
```

Buka terminal kedua pada host dan jalankan:

```bash
docker container ls
```

### Verification

Pastikan:

- Berhasil masuk ke Ubuntu shell.
- Hostname container berhasil ditampilkan.
- User yang digunakan adalah root.
- Container muncul dalam daftar container yang berjalan.

### Expected Output

Contoh:

```text
root@xxxxxxxxxxxx:/#
```

Output `whoami`:

```text
root
```

Output `docker container ls`:

```text
CONTAINER ID   IMAGE   STATUS       NAMES
xxxxxxxxxxxx   ubuntu  Up ...       ubuntu-interaction
```

> [!NOTE]
> Biarkan terminal pertama tetap berada di dalam Ubuntu Container. Jangan mengetik `exit` dahulu karena task berikutnya akan menggunakan container yang sama.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan interactive mode:

```bash
docker container run -it --name ubuntu-interaction ubuntu
```

Flag:

- `-i`: Keep STDIN open.
- `-t`: Allocate a pseudo-TTY.

</details>

---

## 6. Task 2 — Exit an Interactive Container

### Objective

Memahami dampak penggunaan `exit` terhadap main process dan container lifecycle.

### Steps

1. Gunakan Ubuntu Container dari Task 1.
2. Ketik `exit` pada shell.
3. Periksa status container dari host.
4. Amati perubahan status container.

### Commands

Di dalam Ubuntu Container:

```bash
exit
```

Setelah kembali ke host:

```bash
docker container ls -a
```

### Verification

Pastikan container `ubuntu-interaction` tidak lagi berada dalam status `Up`.

Periksa statusnya.

### Expected Output

Contoh:

```text
CONTAINER ID   IMAGE   STATUS        NAMES
xxxxxxxxxxxx   ubuntu  Exited (0)    ubuntu-interaction
```

### Important Concept

Ketika kita mengetik `exit`, shell Bash sebagai main process akan berakhir.

Karena main process sudah selesai, container juga berhenti.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Periksa seluruh container menggunakan:

```bash
docker container ls -a
```

Jangan hanya menggunakan:

```bash
docker container ls
```

Karena command tersebut hanya menampilkan container yang sedang berjalan.

</details>

---

## 7. Task 3 — Detach Without Stopping the Container

### Objective

Menjalankan Ubuntu Container dan meninggalkan terminal tanpa menghentikan container menggunakan escape sequence.

### Steps

1. Jalankan kembali Ubuntu Container dengan nama berbeda.
2. Masuk ke interactive shell.
3. Lakukan detach menggunakan `Ctrl + P` kemudian `Ctrl + Q`.
4. Pastikan terminal kembali ke host.
5. Periksa apakah container masih berjalan.

### Commands

Jalankan container:

```bash
docker container run -it --name ubuntu-detach ubuntu
```

Di dalam container, tekan:

```text
Ctrl + P
Ctrl + Q
```

Setelah kembali ke host, periksa container:

```bash
docker container ls
```

### Verification

Pastikan:

- Terminal kembali ke host.
- Container tidak berhenti.
- Container `ubuntu-detach` masih memiliki status `Up`.

### Expected Output

Contoh:

```text
CONTAINER ID   IMAGE   STATUS       NAMES
xxxxxxxxxxxx   ubuntu  Up ...       ubuntu-detach
```

### Important Concept

Detach berbeda dengan exit.

| Action | Result |
|---|---|
| `exit` | Mengakhiri shell dan menghentikan container jika shell adalah main process |
| `Ctrl + P`, `Ctrl + Q` | Melepaskan terminal tanpa menghentikan container |

### Hint / Solution

<details>
<summary>Show Hint</summary>

Urutan detach:

1. Tekan `Ctrl + P`.
2. Lepaskan tombol.
3. Tekan `Ctrl + Q`.

Jangan menekan kedua kombinasi secara bersamaan.

</details>

---

## 8. Task 4 — Execute a One-off Command

### Objective

Menjalankan satu command di dalam container yang sedang berjalan tanpa membuka interactive shell baru.

### Steps

1. Pastikan container `ubuntu-detach` masih berjalan.
2. Identifikasi Container ID atau nama container.
3. Jalankan command `hostname` menggunakan `docker exec`.
4. Jalankan command `whoami`.
5. Periksa hasilnya.

### Commands

Periksa container:

```bash
docker container ls
```

Jalankan hostname:

```bash
docker container exec ubuntu-detach hostname
```

Jalankan whoami:

```bash
docker container exec ubuntu-detach whoami
```

Periksa OS:

```bash
docker container exec ubuntu-detach cat /etc/os-release
```

### Verification

Pastikan seluruh command berhasil dijalankan.

Perhatikan bahwa kita tidak perlu membuka shell baru untuk menjalankan command tersebut.

### Expected Output

Contoh hostname:

```text
xxxxxxxxxxxx
```

Contoh whoami:

```text
root
```

Contoh informasi OS:

```text
PRETTY_NAME="Ubuntu ..."
```

### Important Concept

Syntax:

```bash
docker container exec CONTAINER COMMAND
```

Keterangan:

| Component | Function |
|---|---|
| `docker container exec` | Menjalankan proses tambahan |
| `CONTAINER` | Nama atau Container ID |
| `COMMAND` | Command yang ingin dijalankan |

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan:

```bash
docker container exec ubuntu-detach hostname
```

Pastikan container sedang berjalan sebelum menjalankan `exec`.

</details>

---

## 9. Task 5 — Open an Interactive Shell Using Docker Exec

### Objective

Membuka interactive shell baru di dalam container yang sedang berjalan untuk melakukan troubleshooting.

### Steps

1. Pastikan `ubuntu-detach` masih berjalan.
2. Gunakan `docker exec -it`.
3. Masuk ke `/bin/bash`.
4. Periksa hostname dan user.
5. Periksa process yang berjalan.
6. Periksa terminal menggunakan `tty`.
7. Keluar dari shell tambahan.
8. Pastikan container utama tetap berjalan.

### Commands

Buka interactive shell:

```bash
docker container exec -it ubuntu-detach /bin/bash
```

Periksa hostname:

```bash
hostname
```

Periksa user:

```bash
whoami
```

Periksa process:

```bash
ps -ef
```

Periksa terminal:

```bash
tty
```

Keluar dari shell tambahan:

```bash
exit
```

Periksa container dari host:

```bash
docker container ls
```

### Verification

Pastikan:

- Berhasil masuk ke shell baru.
- Perintah Linux berhasil dijalankan.
- Output `ps -ef` menampilkan process.
- Command `tty` menampilkan terminal.
- Setelah `exit`, container utama tetap berjalan.

### Expected Output

Contoh prompt:

```text
root@xxxxxxxxxxxx:/#
```

Contoh `whoami`:

```text
root
```

Contoh `tty`:

```text
/dev/pts/0
```

Contoh process:

```text
UID   PID  PPID  C STIME TTY    TIME CMD
root    1     0  0 12:00 pts/0  00:00:00 /bin/bash
root   10     1  0 12:01 pts/1  00:00:00 /bin/bash
root   20    10  0 12:02 pts/1  00:00:00 ps -ef
```

> [!NOTE]
> Output process, PID, dan TTY dapat berbeda sesuai kondisi container.

### Important Concept

`docker exec -it` membuat proses shell tambahan di dalam container.

Ketika shell tambahan selesai, main process container tidak otomatis berhenti.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan:

```bash
docker container exec -it ubuntu-detach /bin/bash
```

Keluar dari shell tambahan:

```bash
exit
```

Kemudian verifikasi:

```bash
docker container ls
```

</details>

---

## 10. Task 6 — Attach to the Main Process

### Objective

Memahami cara menghubungkan kembali terminal ke main process container menggunakan `docker attach`.

### Steps

1. Pastikan `ubuntu-detach` masih berjalan.
2. Gunakan `docker attach`.
3. Perhatikan bahwa terminal terhubung kembali ke main shell.
4. Jangan mengetik `exit`.
5. Lakukan detach kembali menggunakan escape sequence.
6. Periksa status container.

### Commands

Hubungkan terminal:

```bash
docker container attach ubuntu-detach
```

Setelah terhubung, gunakan:

```text
Ctrl + P
Ctrl + Q
```

Periksa status:

```bash
docker container ls
```

### Verification

Pastikan:

- Terminal berhasil terhubung ke container.
- Container tetap berjalan setelah detach.
- Container masih memiliki status `Up`.

### Expected Output

Contoh:

```text
root@xxxxxxxxxxxx:/#
```

Setelah detach dan kembali ke host:

```text
CONTAINER ID   IMAGE   STATUS       NAMES
xxxxxxxxxxxx   ubuntu  Up ...       ubuntu-detach
```

### Important Concept

Perbedaan `exec` dan `attach`:

| Aspect | docker exec | docker attach |
|---|---|---|
| Purpose | Menjalankan proses tambahan | Menghubungkan terminal ke main process |
| Process | Proses baru | Proses utama yang sudah berjalan |
| Interactive Shell | Dapat membuka shell baru | Terhubung ke proses utama |
| Exit Behavior | Mengakhiri proses tambahan | Dapat menghentikan container jika PID 1 berakhir |
| Use Case | Troubleshooting | Reconnect ke main process |

> [!WARNING]
> Jangan mengetik `exit` ketika terhubung ke main shell menggunakan `docker attach`, karena jika shell tersebut merupakan PID 1, container akan berhenti.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan:

```bash
docker container attach ubuntu-detach
```

Untuk meninggalkan container tanpa menghentikannya:

```text
Ctrl + P
Ctrl + Q
```

</details>

---

## 11. Task 7 — Troubleshoot a Running HTTPD Container

### Objective

Mempraktikkan skenario troubleshooting sederhana pada aplikasi web yang berjalan di dalam container.

### Scenario

Tim development melaporkan bahwa aplikasi web yang berjalan menggunakan HTTPD Container membutuhkan pemeriksaan environment.

Sebagai DevOps Engineer, kamu harus masuk ke container untuk memeriksa process, hostname, dan informasi sistem tanpa menghentikan web server.

### Steps

1. Jalankan HTTPD Container dalam detached mode.
2. Periksa status container.
3. Periksa hostname menggunakan `docker exec`.
4. Buka interactive shell.
5. Periksa process.
6. Keluar dari shell tambahan.
7. Pastikan HTTPD masih berjalan.

### Commands

Jalankan HTTPD:

```bash
docker container run -d --name web-troubleshooting httpd
```

Periksa container:

```bash
docker container ls
```

Periksa hostname:

```bash
docker container exec web-troubleshooting hostname
```

Buka shell:

```bash
docker container exec -it web-troubleshooting /bin/sh
```

Di dalam container:

```sh
ps
```

Keluar:

```sh
exit
```

Periksa kembali:

```bash
docker container ls
```

### Verification

Pastikan:

- HTTPD Container berhasil berjalan.
- Hostname berhasil diperiksa.
- Shell berhasil dibuka.
- Process dapat diperiksa.
- Container tetap berjalan setelah shell tambahan ditutup.

### Expected Output

Contoh:

```text
CONTAINER ID   IMAGE   STATUS       NAMES
xxxxxxxxxxxx   httpd   Up ...       web-troubleshooting
```

Contoh process:

```text
PID   USER     TIME  COMMAND
1     root     ...   httpd-foreground
```

> [!NOTE]
> Image HTTPD dapat menyediakan `/bin/sh` tanpa harus menyediakan Bash. Karena itu, task ini menggunakan `/bin/sh`.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Jalankan HTTPD:

```bash
docker container run -d --name web-troubleshooting httpd
```

Buka shell:

```bash
docker container exec -it web-troubleshooting /bin/sh
```

Periksa process:

```sh
ps
```

Keluar:

```sh
exit
```

</details>

---

## 12. Task 8 — Negative Test: Execute Command on a Stopped Container

### Objective

Memahami error yang muncul ketika menjalankan `docker exec` pada container yang tidak sedang berjalan.

### Steps

1. Hentikan container `ubuntu-detach`.
2. Pastikan statusnya berubah menjadi `Exited`.
3. Coba menjalankan command menggunakan `docker exec`.
4. Amati pesan error.
5. Identifikasi penyebab kegagalan.

### Commands

Hentikan container:

```bash
docker container stop ubuntu-detach
```

Periksa status:

```bash
docker container ls -a
```

Coba menjalankan command:

```bash
docker container exec ubuntu-detach hostname
```

### Verification

Pastikan Docker menolak command `exec` karena container tidak sedang berjalan.

### Expected Output

Contoh pesan error:

```text
Error response from daemon:
container is not running
```

Pesan aktual dapat berbeda sesuai versi Docker.

### Important Concept

`docker exec` hanya dapat digunakan pada container yang sedang berjalan.

Jika container berhenti, jalankan kembali container sebelum menggunakan `exec`.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Periksa status container:

```bash
docker container ls -a
```

Jalankan kembali:

```bash
docker container start ubuntu-detach
```

Kemudian coba:

```bash
docker container exec ubuntu-detach hostname
```

</details>

---

## 13. Challenge Tambahan

Setelah menyelesaikan seluruh task, coba tantangan berikut tanpa melihat hint.

### Challenge 1 — Detach and Reattach

1. Jalankan Ubuntu Container menggunakan interactive mode.
2. Lakukan detach.
3. Pastikan container tetap berjalan.
4. Attach kembali ke container.
5. Lakukan detach sekali lagi.

### Challenge 2 — Multiple Exec Commands

Gunakan `docker exec` untuk memeriksa:

```bash
hostname
```

```bash
whoami
```

```bash
cat /etc/os-release
```

### Challenge 3 — Interactive Troubleshooting

Masuk ke container menggunakan `docker exec -it`.

Kemudian periksa:

- Hostname.
- User.
- Process.
- Terminal.

### Challenge 4 — Compare Exec and Attach

Buat tabel perbandingan berdasarkan hasil praktikmu sendiri.

Jelaskan perbedaan perilaku kedua command tersebut ketika digunakan untuk mengakses container.

### Challenge 5 — Production Scenario

Sebuah HTTPD Container berjalan di production.

Kamu diminta memeriksa process di dalam container tanpa menghentikan web server.

Tuliskan command yang digunakan dan jelaskan mengapa command tersebut dipilih.

---

## 14. Cleanup

> [!WARNING]
> Perintah berikut akan menghentikan dan menghapus container yang dibuat selama lab. Pastikan seluruh task, challenge, dan screenshot sudah selesai sebelum menjalankan cleanup.

### Step 1 — Identify Containers

Periksa seluruh container:

```bash
docker container ls -a
```

### Step 2 — Stop Running Containers

```bash
docker container stop ubuntu-interaction ubuntu-detach ubuntu-exec web-troubleshooting
```

> [!NOTE]
> Jika container tertentu tidak ditemukan atau sudah berhenti, lanjutkan dengan container yang memang tersedia.

### Step 3 — Remove Lab Containers

```bash
docker container rm -f ubuntu-interaction ubuntu-detach ubuntu-exec web-troubleshooting
```

### Step 4 — Verify Cleanup

```bash
docker container ls -a
```

Pastikan container yang dibuat selama lab sudah tidak tersedia.

> [!WARNING]
> Jangan menggunakan `docker system prune -a` untuk cleanup lab ini karena perintah tersebut dapat menghapus resource Docker lain yang tidak terkait dengan lab.

---

## 15. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Container berhenti setelah `exit` | Main process adalah shell | Gunakan detach sequence |
| Container tidak muncul di `docker container ls` | Container berhenti | Gunakan `docker container ls -a` |
| Detach tidak berhasil | Urutan escape sequence salah | Tekan `Ctrl + P`, kemudian `Ctrl + Q` |
| `docker exec` gagal | Container tidak berjalan | Periksa status container |
| Tidak bisa membuka `/bin/bash` | Image tidak menyediakan Bash | Coba `/bin/sh` |
| `docker attach` terhubung ke proses utama | Perilaku normal attach | Gunakan detach sequence untuk keluar dengan aman |
| Container berhenti setelah attach dan exit | Main process berakhir | Start kembali container |
| Process tidak terlihat | Command inspection tidak tersedia | Periksa tools yang tersedia di image |
| Container name already in use | Nama sudah digunakan | Gunakan nama berbeda atau hapus container lama |

---

## 16. Industry Relevance

Dalam lingkungan production, DevOps Engineer dan Site Reliability Engineer sering melakukan troubleshooting terhadap aplikasi yang sedang berjalan di container.

Contoh situasi:

Sebuah aplikasi web mengalami gangguan, tetapi container masih berjalan.

Engineer perlu memeriksa:

- Apakah main process masih aktif.
- Apakah environment container sesuai.
- Apakah file konfigurasi tersedia.
- Apakah process tambahan berjalan.
- Apakah aplikasi membutuhkan pemeriksaan lebih lanjut.

### Command yang Umum Digunakan

Memeriksa container:

```bash
docker container ls
```

Menjalankan one-off command:

```bash
docker container exec <container> hostname
```

Membuka shell troubleshooting:

```bash
docker container exec -it <container> /bin/sh
```

Memeriksa process:

```bash
ps
```

Menghubungkan terminal ke main process:

```bash
docker container attach <container>
```

### Real-World Best Practice

1. Gunakan `docker exec` untuk troubleshooting tanpa mengganti main process.
2. Hindari menghentikan container production hanya untuk melakukan inspeksi.
3. Gunakan `Ctrl + P`, `Ctrl + Q` jika perlu meninggalkan interactive container tanpa menghentikannya.
4. Berhati-hati saat menggunakan `docker attach`.
5. Hindari melakukan perubahan permanen secara manual di dalam container.

> [!NOTE]
> Pada production modern, akses ke container biasanya mengikuti kebijakan keamanan, audit, dan pembatasan privilege organisasi.

---

## 17. Reflection

Jawab pertanyaan berikut berdasarkan praktik yang sudah dilakukan.

1. Apa perbedaan `exit` dan `Ctrl + P`, `Ctrl + Q`?
2. Mengapa container tetap berjalan setelah melakukan detach?
3. Apa fungsi `docker exec`?
4. Apa perbedaan `docker exec` dan `docker attach`?
5. Mengapa `docker exec -it` cocok digunakan untuk troubleshooting?
6. Apa yang terjadi jika kita mengetik `exit` setelah menggunakan `docker attach` ke main shell?
7. Mengapa `docker exec` gagal ketika container berada dalam status `Exited`?
8. Dalam kondisi production, kapan kamu memilih `docker exec` dibandingkan `docker attach`?

---

## 18. Screenshot Documentation

Ambil screenshot berikut sebagai bukti praktik untuk dokumentasi GitHub.

| No. | Screenshot | Content |
|---|---|---|
| 1 | Interactive Container | Ubuntu shell berhasil dijalankan |
| 2 | Container Exited | Container setelah menggunakan `exit` |
| 3 | Detach Container | Container tetap `Up` setelah detach |
| 4 | One-off Command | Hasil `docker exec hostname` |
| 5 | Interactive Exec | Berhasil masuk menggunakan `docker exec -it` |
| 6 | Process Inspection | Output `ps -ef` |
| 7 | Terminal Inspection | Output `tty` |
| 8 | Attach Container | Terminal berhasil terhubung kembali |
| 9 | HTTPD Troubleshooting | HTTPD container tetap berjalan setelah inspeksi |
| 10 | Negative Test | Error `docker exec` pada stopped container |

### Screenshot Guidelines

- Pastikan command dan output terlihat.
- Jangan memotong bagian penting terminal.
- Gunakan nama file yang konsisten.
- Jangan menampilkan informasi sensitif.
- Ambil screenshot setelah verification berhasil.

### Recommended Directory Structure

```text
interacting-with-running-container/
├── README.md
└── screenshots/
    ├── 01-interactive-container.png
    ├── 02-container-exited.png
    ├── 03-detach-container.png
    ├── 04-one-off-command.png
    ├── 05-interactive-exec.png
    ├── 06-process-inspection.png
    ├── 07-terminal-inspection.png
    ├── 08-attach-container.png
    ├── 09-httpd-troubleshooting.png
    └── 10-negative-test.png
```

---

## 19. Completion Checklist

- [ ] Docker Engine berhasil diverifikasi.
- [ ] Berhasil menjalankan Ubuntu Container.
- [ ] Memahami efek `exit`.
- [ ] Berhasil melakukan detach.
- [ ] Memastikan container tetap berjalan setelah detach.
- [ ] Berhasil menjalankan one-off command menggunakan `docker exec`.
- [ ] Berhasil membuka interactive shell menggunakan `docker exec -it`.
- [ ] Berhasil memeriksa process di dalam container.
- [ ] Berhasil memeriksa terminal menggunakan `tty`.
- [ ] Berhasil menggunakan `docker attach`.
- [ ] Memahami perbedaan `exec` dan `attach`.
- [ ] Berhasil melakukan troubleshooting HTTPD Container.
- [ ] Berhasil melakukan negative test.
- [ ] Berhasil melakukan cleanup.
- [ ] Mengambil screenshot dokumentasi.
- [ ] Menjawab pertanyaan refleksi.

---

## 20. References

- Docker Documentation: https://docs.docker.com/
- Docker Exec Reference: https://docs.docker.com/reference/cli/docker/container/exec/
- Docker Attach Reference: https://docs.docker.com/reference/cli/docker/container/attach/
- Docker Container Management: https://docs.docker.com/config/containers/
- KodeKloud: Interacting with a Running Container

---

**Lab Status:** Not Started

**Next Step:** Complete Task 1 — Start an Interactive Container.