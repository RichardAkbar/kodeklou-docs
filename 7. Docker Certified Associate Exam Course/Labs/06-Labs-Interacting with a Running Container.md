# Interacting with a Running Container

> **Course:** Docker Certified Associate Exam Course
> **Category:** Docker Fundamentals and Container Management
> **Topic:** Interacting with a Running Container
> **Level:** Beginner
> **Learning Focus:** Container Detach, Exec, Interactive Shell, Attach
> **Source:** KodeKloud Documentation and Video Transcript

---

## 1. Overview

Pada lesson ini, kita akan mempelajari cara berinteraksi dengan Docker Container yang sedang berjalan.

Sebelumnya, kita sudah mempelajari bahwa container dapat berhenti ketika proses utamanya selesai. Contohnya, ketika menjalankan Ubuntu menggunakan interactive mode lalu mengetik `exit`, container akan berhenti.

Namun, dalam praktik sehari-hari, kita sering perlu meninggalkan terminal tanpa menghentikan container, menjalankan command di dalam container yang sedang berjalan, atau membuka shell baru untuk melakukan troubleshooting.

Docker menyediakan beberapa command untuk kebutuhan tersebut:

- `exit`
- `Ctrl + P` kemudian `Ctrl + Q`
- `docker exec`
- `docker exec -it`
- `docker attach`

## 2. Core Concepts

### 2.1 Exiting a Container

[Documentation]

Ketika menjalankan container menggunakan interactive mode:

```bash
docker run -it ubuntu
```

Kita akan masuk ke shell Ubuntu.

Jika mengetik:

```bash
exit
```

Shell akan berakhir dan container juga akan berhenti.

Hal ini terjadi karena shell merupakan main process container.

[Transcript]

Pada video dijelaskan bahwa ketika kita keluar dari shell menggunakan `exit`, container akan berada dalam status `Exited`.

### Container Lifecycle

```text
docker run -it ubuntu
          |
          v
   Ubuntu Container
          |
          v
    Interactive Shell
          |
          v
         exit
          |
          v
   Container Stopped
```

### Verifikasi

```bash
docker container ls -l
```

Contoh output:

```text
CONTAINER ID   IMAGE   COMMAND       STATUS
6caba272c8f5   ubuntu  "/bin/bash"   Exited (0)
```

**Hal penting:**

`exit` tidak hanya keluar dari terminal container. Jika shell tersebut merupakan proses utama, container juga akan berhenti.

---

### 2.2 Detaching Without Stopping

[Documentation]

Bagaimana jika kita ingin keluar dari terminal container tetapi tetap membuat container berjalan?

Docker menyediakan escape sequence:

```text
Ctrl + P
Ctrl + Q
```

Urutannya:
1. Tekan `Ctrl + P`.
2. Lepaskan tombol.
3. Tekan `Ctrl + Q`.

Perintah tersebut akan melepaskan terminal dari container tanpa menghentikan container.

[Transcript]

Dalam video dijelaskan bahwa proses ini disebut escape sequence.

Setelah melakukan detach, kita kembali ke host terminal, sedangkan container tetap berjalan di background.

### Workflow

```text
docker run -it ubuntu
          |
          v
   Ubuntu Container
          |
          v
    Interactive Shell
          |
          v
   Ctrl + P, Ctrl + Q
          |
          v
     Host Terminal

Container tetap berjalan
```

### Contoh Praktik

Jalankan container:

```bash
docker run -it ubuntu
```

Di dalam container, tekan:

```text
Ctrl + P
Ctrl + Q
```

Periksa container dari host:

```bash
docker container ls
```

Contoh output:

```text
CONTAINER ID   IMAGE   COMMAND       STATUS
b71f15d33b60   ubuntu  "/bin/bash"   Up 3 seconds
```

**Hal penting:**

| Action | Result |
|---|---|
| `exit` | Shell berhenti dan container berhenti jika shell adalah main process |
| `Ctrl + P`, `Ctrl + Q` | Terminal detach, container tetap berjalan |

---

### 2.3 Executing a One-off Command

[Documentation]

Docker menyediakan command `docker exec` untuk menjalankan command di dalam container yang sedang berjalan.

Command ini berguna ketika kita hanya ingin menjalankan satu perintah tanpa harus membuka interactive shell baru.

### Syntax

```bash
docker exec CONTAINER COMMAND
```

Keterangan:

| Component | Description |
|---|---|
| `docker exec` | Menjalankan command di container |
| `CONTAINER` | Container ID atau container name |
| `COMMAND` | Command yang ingin dijalankan |

[Transcript]

Pada video, instructor menggunakan `docker container exec` untuk menjalankan command `hostname` pada Ubuntu container yang sebelumnya sudah di-detach.

### Contoh

```bash
docker exec b71f15d33b60 hostname
```

Contoh output:

```text
b71f15d33b60
```

Hostname tersebut merupakan hostname container.

### Workflow

```text
Ubuntu Container Running
          |
          v
      docker exec
          |
          v
    Execute hostname
          |
          v
    Display Hostname
```

**Hal penting:**

`docker exec` digunakan untuk menjalankan proses tambahan di dalam container yang sedang berjalan.

Command tersebut tidak menggantikan main process container.

---

### 2.4 Opening an Interactive Shell

[Documentation]

Jika kita ingin melakukan troubleshooting atau memeriksa environment container, kita dapat membuka shell baru menggunakan `docker exec -it`.

### Syntax

```bash
docker exec -it CONTAINER /bin/bash
```

Keterangan:

| Component | Description |
|---|---|
| `docker exec` | Menjalankan proses baru di container |
| `-i` | Keep STDIN open |
| `-t` | Allocate a pseudo-TTY |
| `CONTAINER` | Container ID atau name |
| `/bin/bash` | Shell yang dijalankan |

[Transcript]

Instructor menjelaskan bahwa command ini berguna ketika kita perlu masuk kembali ke container yang sedang berjalan untuk memeriksa konfigurasi, file, atau kondisi aplikasi.

Contohnya, ketika aplikasi web mengalami masalah, engineer dapat masuk ke container untuk melakukan inspeksi.

### Contoh Praktik

```bash
docker exec -it b71f15d33b60 /bin/bash
```

Setelah masuk ke container, jalankan:

```bash
ps -ef
```

Command tersebut menampilkan daftar proses.

Contoh output:

```text
UID   PID  PPID  C STIME TTY    TIME CMD
root    1     0  0 12:00 pts/0  00:00:00 /bin/bash
root   10     1  0 12:01 pts/0  00:00:00 ps -ef
```

Periksa terminal:

```bash
tty
```

Contoh output:

```text
/dev/pts/0
```

Keluar dari shell tambahan:

```bash
exit
```

### Workflow

```text
Running Container
        |
        v
docker exec -it
        |
        v
Start New Shell
        |
        v
Troubleshooting
        |
        v
Inspect Processes
Inspect Files
Inspect Configuration
        |
        v
      exit
        |
        v
Original Container Still Running
```

**Hal penting:**

Ketika menggunakan `docker exec -it`, kita membuat shell baru di dalam container.

Keluar dari shell tambahan tidak menghentikan main process container.

---

### 2.5 Attaching to a Running Container

[Documentation]

Selain menggunakan `docker exec`, kita juga dapat menghubungkan terminal kembali ke proses utama container menggunakan `docker attach`.

### Syntax

```bash
docker attach CONTAINER
```

Command ini menghubungkan terminal ke main process container, yaitu proses dengan PID 1.

[Transcript]

Dalam video dijelaskan bahwa `docker container attach` merupakan alternatif untuk terhubung kembali ke container yang sebelumnya sudah di-detach.

### Contoh

```bash
docker attach b71f15d33b60
```

Kita akan kembali terhubung dengan shell utama container.

### Perbedaan Exec dan Attach

| Aspect | docker exec | docker attach |
|---|---|---|
| Purpose | Menjalankan proses baru | Menghubungkan terminal ke proses utama |
| Process | Membuat proses tambahan | Menggunakan proses utama yang sudah berjalan |
| Interactive shell | Bisa menggunakan `-it` | Terhubung ke proses utama |
| Effect of exiting | Shell tambahan berakhir | Dapat menghentikan container jika PID 1 adalah shell |
| Use case | Troubleshooting | Reconnect ke proses utama |

> [!WARNING]
> Ketika menggunakan `docker attach`, jangan sembarangan mengetik `exit`. Jika proses utama adalah shell, keluar dari shell tersebut akan menghentikan container.

Untuk meninggalkan container tanpa menghentikannya, gunakan:

```text
Ctrl + P
Ctrl + Q
```

---

## 3. Docker Commands Cheat Sheet

| Command | Function |
|---|---|
| `docker run -it ubuntu` | Menjalankan Ubuntu secara interaktif |
| `exit` | Keluar dari shell dan dapat menghentikan container |
| `Ctrl + P`, `Ctrl + Q` | Detach tanpa menghentikan container |
| `docker container ls` | Melihat container yang berjalan |
| `docker container ls -a` | Melihat seluruh container |
| `docker exec CONTAINER COMMAND` | Menjalankan satu command |
| `docker exec -it CONTAINER /bin/bash` | Membuka interactive shell baru |
| `docker attach CONTAINER` | Menghubungkan terminal ke main process |

### Perbedaan Syntax

Docker mendukung bentuk command berikut:

```bash
docker exec -it <container> /bin/bash
```

Bentuk grouped command:

```bash
docker container exec -it <container> /bin/bash
```

Keduanya digunakan untuk menjalankan command di dalam container.

---

## 4. Complete Workflow

Berikut alur praktik berdasarkan materi lesson.

```text
1. Create Interactive Container
          |
          v
docker run -it ubuntu
          |
          v
2. Detach from Container
          |
          v
Ctrl + P, Ctrl + Q
          |
          v
3. Verify Container
          |
          v
docker container ls
          |
          v
4. Execute One-off Command
          |
          v
docker exec <container> hostname
          |
          v
5. Open Interactive Shell
          |
          v
docker exec -it <container> /bin/bash
          |
          v
6. Inspect Container
          |
          v
ps -ef
tty
          |
          v
7. Exit Additional Shell
          |
          v
exit
          |
          v
8. Attach to Main Process
          |
          v
docker attach <container>
          |
          v
9. Detach Safely
          |
          v
Ctrl + P, Ctrl + Q
```

---

## 5. Production Relevance

Dalam lingkungan production, engineer sering perlu melakukan inspeksi terhadap container yang sedang menjalankan aplikasi.

Contoh skenario:

Sebuah aplikasi web berjalan di dalam Docker Container. Tim monitoring melaporkan bahwa aplikasi mengalami masalah.

Sebagai DevOps Engineer, kita perlu:

1. Memastikan container masih berjalan.
2. Masuk ke container untuk memeriksa environment.
3. Memeriksa proses yang sedang berjalan.
4. Memeriksa file konfigurasi.
5. Keluar dari shell tanpa menghentikan aplikasi.

### Contoh Penggunaan

Melihat container:

```bash
docker container ls
```

Memeriksa hostname:

```bash
docker exec <container> hostname
```

Masuk ke container:

```bash
docker exec -it <container> /bin/bash
```

Memeriksa proses:

```bash
ps -ef
```

Keluar dari shell tambahan:

```bash
exit
```

[Tambahan]

Dalam production, `docker exec` sebaiknya digunakan secara terkontrol untuk troubleshooting. Perubahan manual di dalam container dapat menyebabkan perbedaan antara kondisi runtime dan konfigurasi yang tersimpan di source code atau image.

Untuk perubahan permanen, engineer biasanya memperbaiki Dockerfile, konfigurasi aplikasi, atau deployment definition, kemudian membangun dan menjalankan ulang container sesuai workflow deployment.

---

## 6. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Container berhenti setelah mengetik `exit` | Shell merupakan main process | Gunakan detach sequence jika ingin container tetap berjalan |
| Container tidak muncul di `docker container ls` | Container sudah berhenti | Gunakan `docker container ls -a` |
| `docker exec` gagal | Container tidak sedang berjalan | Periksa status container |
| Tidak bisa membuka `/bin/bash` | Image tidak menyediakan Bash | Periksa shell yang tersedia di image |
| Container berhenti setelah attach dan exit | Main process telah berakhir | Gunakan `Ctrl + P`, `Ctrl + Q` untuk detach |
| Tidak dapat masuk ke container | Salah Container ID atau nama | Periksa `docker container ls` |

> [!NOTE]
> Dokumentasi lesson menggunakan Ubuntu, sehingga `/bin/bash` tersedia pada contoh yang diberikan. Tidak semua Docker Image menyediakan Bash.

---

## 7. Important Concepts to Remember

1. `exit` dapat menghentikan container apabila shell merupakan main process.
2. `Ctrl + P` kemudian `Ctrl + Q` digunakan untuk detach tanpa menghentikan container.
3. `docker exec` menjalankan proses tambahan di dalam container yang sedang berjalan.
4. `docker exec -it` digunakan untuk membuka interactive shell baru.
5. `docker attach` menghubungkan terminal ke main process container.
6. Keluar dari shell tambahan hasil `docker exec` tidak menghentikan main process container.
7. Keluar dari main shell melalui `attach` dapat menghentikan container.

---

## 8. Glossary

| Term | Explanation |
|---|---|
| Container | Instance dari Docker Image yang menjalankan proses |
| Main Process | Proses utama container, biasanya PID 1 |
| Interactive Mode | Mode interaksi langsung dengan container |
| TTY | Terminal interface |
| Detach | Melepaskan terminal tanpa menghentikan container |
| Attach | Menghubungkan terminal ke proses utama |
| Exec | Menjalankan proses tambahan di dalam container |
| Shell | Command-line interface untuk berinteraksi dengan sistem |
| PID | Process ID |
| Troubleshooting | Proses mencari dan menganalisis penyebab masalah |

---

## 9. Knowledge Check

Jawab pertanyaan berikut berdasarkan materi yang sudah dipelajari.

### Question 1

Apa yang terjadi ketika kita mengetik `exit` di dalam Ubuntu container yang dijalankan menggunakan `docker run -it ubuntu`?

### Question 2

Bagaimana cara keluar dari interactive container tanpa menghentikan container?

### Question 3

Apa perbedaan `docker exec` dan `docker attach`?

### Question 4

Apa fungsi flag `-i` dan `-t` ketika menjalankan `docker exec`?

### Question 5

Mengapa `docker exec -it <container> /bin/bash` lebih aman digunakan untuk troubleshooting dibandingkan keluar dari shell utama menggunakan `docker attach`?

---

## 10. Technical Interview Questions

### Question 1

Jelaskan perbedaan antara Docker Exec dan Docker Attach. Dalam situasi apa kamu menggunakan masing-masing command?

### Question 2

Sebuah container production sedang menjalankan aplikasi web. Kamu ingin memeriksa konfigurasi di dalam container tanpa menghentikan aplikasi. Bagaimana langkah yang akan kamu lakukan?

### Question 3

Apa yang terjadi jika seorang engineer menjalankan `exit` setelah menggunakan `docker attach` ke container yang main process-nya adalah Bash?

---

## 11. Mini Practice

Coba pahami dan prediksi hasil dari skenario berikut.

### Scenario A

```bash
docker run -it ubuntu
```

Kemudian:

```bash
exit
```

Pertanyaan: Apakah container masih berjalan?

### Scenario B

```bash
docker run -it ubuntu
```

Kemudian tekan:

```text
Ctrl + P
Ctrl + Q
```

Pertanyaan: Apakah container masih berjalan?

### Scenario C

```bash
docker exec -it <container> /bin/bash
```

Kemudian:

```bash
exit
```

Pertanyaan: Apakah main process container ikut berhenti?

### Scenario D

```bash
docker attach <container>
```

Kemudian:

```bash
exit
```

Pertanyaan: Apa dampaknya jika shell tersebut merupakan main process?

---

## 12. Summary

Pada lesson ini, kita telah mempelajari cara berinteraksi dengan Docker Container yang sedang berjalan.

Konsep paling penting adalah memahami perbedaan antara keluar dari container, detach dari container, menjalankan proses tambahan, dan menghubungkan kembali terminal ke main process.

| Command / Action | Main Purpose |
|---|---|
| `exit` | Mengakhiri shell |
| `Ctrl + P`, `Ctrl + Q` | Detach tanpa menghentikan container |
| `docker exec` | Menjalankan command tambahan |
| `docker exec -it` | Membuka interactive shell baru |
| `docker attach` | Menghubungkan terminal ke main process |

Pemahaman ini penting untuk melakukan troubleshooting container tanpa mengganggu proses aplikasi yang sedang berjalan.

---

## 13. References

- Docker Documentation: https://docs.docker.com/
- Docker Exec Reference: https://docs.docker.com/engine/reference/commandline/exec/
- Managing Containers: https://docs.docker.com/config/containers/
- KodeKloud Lesson: Interacting with a Running Container

**Learning Status:** Theory Completed / Knowledge Check Pending

**Next Step:** Jawab 5 pertanyaan Knowledge Check sebelum melanjutkan ke lesson berikutnya.