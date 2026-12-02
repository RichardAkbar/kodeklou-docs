# Lesson 5 — Stopping and Removing a Container

> **Course:** Docker Certified Associate Exam Course  
> **Topic:** Stopping and Removing a Container  
> **Level:** Beginner – Intermediate  
> **Environment:** Linux / Docker Playground

---

## 1. Overview

[Documentation]

Dalam Docker, container memiliki lifecycle yang perlu dikelola. Selain menjalankan container, kita juga perlu memahami cara:

- Pause container sementara.
- Resume container yang sedang di-pause.
- Stop container secara graceful.
- Kill container secara forceful.
- Remove container yang sudah tidak diperlukan.
- Membersihkan beberapa container sekaligus.
- Menghapus container secara otomatis setelah proses selesai.

[Transcript]

Sebelum mempelajari Docker commands, materi ini mengingatkan kembali konsep Linux Signals karena Docker menggunakan mekanisme tersebut untuk mengontrol proses di dalam container.

---

## 2. Linux Signals Refresher

[Documentation]

Linux Signals merupakan mekanisme untuk mengirimkan pemberitahuan atau instruksi kepada suatu process.

Beberapa signals penting:

| Signal | Fungsi | Penjelasan |
|---|---|---|
| `SIGSTOP` | Pause | Menghentikan sementara proses. Tidak dapat ditangkap atau diabaikan oleh process. |
| `SIGCONT` | Resume | Melanjutkan proses yang sebelumnya di-pause. |
| `SIGTERM` | Graceful Shutdown | Meminta proses berhenti dan memberikan kesempatan melakukan cleanup. |
| `SIGKILL` | Forceful Kill | Menghentikan proses secara langsung. Tidak dapat ditangkap atau diabaikan. |

### 2.1 Pause Process dengan SIGSTOP

Contoh menghentikan sementara Apache HTTPD process:

```bash
kill -SIGSTOP 11663
```

Jika tidak mengetahui PID process, gunakan `pgrep`:

```bash
kill -SIGSTOP $(pgrep httpd)
```

### 2.2 Resume Process dengan SIGCONT

Untuk melanjutkan process:

```bash
kill -SIGCONT $(pgrep httpd)
```

Process akan melanjutkan aktivitasnya dari kondisi sebelumnya.

### 2.3 Graceful Shutdown dengan SIGTERM

```bash
kill -SIGTERM $(pgrep httpd)
```

`SIGTERM` meminta process berhenti secara normal.

Process mendapatkan kesempatan untuk:

- Menyelesaikan pekerjaan yang sedang berjalan.
- Menutup koneksi.
- Menyimpan data.
- Melakukan cleanup sebelum berhenti.

### 2.4 Forceful Termination dengan SIGKILL

Jika process tidak merespons `SIGTERM`, kita dapat menggunakan:

```bash
kill -SIGKILL $(pgrep httpd)
```

Alternatif menggunakan nomor signal:

```bash
kill -9 $(pgrep httpd)
```

> [!WARNING]
> Gunakan `SIGKILL` hanya ketika process tidak dapat dihentikan secara graceful. Process tidak mendapatkan kesempatan untuk melakukan cleanup.

---

## 3. Docker Container Equivalents

[Documentation]

Docker menyediakan commands untuk melakukan pengelolaan container dengan mekanisme yang berkaitan dengan Linux Signals.

| Action | Linux Signal / Mechanism | Docker Command |
|---|---|---|
| Pause | SIGSTOP-like behavior | `docker pause` |
| Resume | SIGCONT-like behavior | `docker unpause` |
| Stop | SIGTERM → SIGKILL | `docker stop` |
| Kill | SIGKILL secara default | `docker kill` |
| Remove | - | `docker rm` |

> [!NOTE]
> `docker pause` dan `docker unpause` tidak sekadar mengirimkan `SIGSTOP` dan `SIGCONT`. Docker menggunakan Linux freezer cgroup agar proses di dalam container dapat dihentikan sementara dan dilanjutkan tanpa bergantung pada signal handling aplikasi.

---

## 4. Running an HTTPD Container

[Documentation]

Sebelum mempraktikkan pause dan stop, jalankan container menggunakan image HTTPD.

```bash
docker run --name web httpd
```

Penjelasan:

- `docker run`: Membuat dan menjalankan container.
- `--name web`: Memberikan nama `web` kepada container.
- `httpd`: Image Apache HTTP Server.

Container akan berjalan dalam foreground.

Untuk praktik selanjutnya, gunakan terminal lain jika diperlukan.

---

## 5. Pause and Resume Container

### 5.1 Pause Container

[Documentation]

Untuk menghentikan sementara seluruh proses dalam container:

```bash
docker pause web
```

Container berada dalam kondisi paused.

Periksa status:

```bash
docker ps
```

### 5.2 Resume Container

[Documentation]

Untuk melanjutkan container:

```bash
docker unpause web
```

Container akan melanjutkan aktivitasnya.

### 5.3 Perbedaan Pause dan Stop

| Pause | Stop |
|---|---|
| Menghentikan sementara proses container | Menghentikan proses utama container |
| Container tetap berada dalam status paused | Container menjadi exited |
| Dapat dilanjutkan dengan `docker unpause` | Dapat dijalankan kembali dengan `docker start` |
| Menggunakan freezer cgroup | Menggunakan SIGTERM lalu SIGKILL jika diperlukan |

---

## 6. Stop Container

[Documentation]

Untuk menghentikan container:

```bash
docker stop web
```

Ketika command dijalankan, Docker melakukan proses berikut:

1. Mengirimkan `SIGTERM` ke main process container.
2. Memberikan waktu kepada process untuk melakukan graceful shutdown.
3. Secara default, Docker menunggu selama 10 detik.
4. Jika process masih berjalan setelah grace period, Docker mengirimkan `SIGKILL`.
5. Container berhenti dan masuk ke status `Exited`.

### 6.1 Stop dengan Timeout

[Tambahan]

Kita juga dapat mengatur waktu tunggu sebelum Docker mengirimkan `SIGKILL`:

```bash
docker stop --time 20 web
```

Artinya Docker memberikan waktu hingga 20 detik kepada process untuk berhenti secara graceful.

### 6.2 Start Container Kembali

[Tambahan]

Container yang sudah berhenti masih dapat dijalankan kembali:

```bash
docker start web
```

Periksa status:

```bash
docker ps -a
```

---

## 7. Sending Custom Signals

[Documentation]

Selain menggunakan `docker stop`, kita dapat mengirimkan signal tertentu secara langsung kepada main process container.

### 7.1 Menggunakan Nama Signal

```bash
docker kill --signal=SIGKILL web
```

### 7.2 Menggunakan Nomor Signal

```bash
docker kill --signal=9 web
```

Keduanya mengirimkan `SIGKILL` kepada main process container.

### 7.3 Perbedaan docker stop dan docker kill

| Command | Perilaku |
|---|---|
| `docker stop web` | Mengirimkan SIGTERM terlebih dahulu, kemudian SIGKILL jika melewati grace period |
| `docker kill web` | Mengirimkan SIGKILL secara default |
| `docker kill --signal=SIGTERM web` | Mengirimkan SIGTERM secara spesifik |

> [!IMPORTANT]
> Walaupun namanya `docker kill`, command tersebut dapat digunakan untuk mengirimkan signal lain melalui opsi `--signal`. Tanpa menentukan signal, Docker menggunakan SIGKILL.

---

## 8. Removing a Container

[Documentation]

Untuk menghapus container yang sudah berhenti:

```bash
docker rm web
```

Docker menghapus container beserta metadata dan writable layer miliknya.

### 8.1 Mengapa Container Harus Dihentikan?

Container yang masih berjalan tidak dapat dihapus menggunakan `docker rm` biasa.

Contoh:

```bash
docker rm web
```

Jika container masih berjalan, Docker memberikan error:

```text
Error response from daemon:
You cannot remove a running container.
Stop the container before attempting removal or use --force
```

Oleh karena itu, lakukan dua langkah:

```bash
docker stop web
docker rm web
```

### 8.2 Perbedaan Stop dan Remove

| Stop | Remove |
|---|---|
| Menghentikan container | Menghapus container |
| Container masih tersimpan | Container dihapus dari Docker |
| Dapat dijalankan kembali | Tidak dapat dijalankan kembali menggunakan ID container yang sudah dihapus |
| Mengubah status menjadi exited | Menghapus metadata dan writable layer container |

> [!NOTE]
> Menghapus container tidak otomatis menghapus Docker image yang digunakan. Image dapat tetap digunakan untuk membuat container baru.

---

## 9. Batch Stopping and Removing Containers

[Documentation]

Ketika mengelola banyak container, kita dapat menggunakan command substitution untuk menjalankan operasi secara sekaligus.

### 9.1 Melihat Container ID yang Berjalan

```bash
docker ps -q
```

Opsi `-q` hanya menampilkan container ID.

### 9.2 Stop Semua Running Containers

```bash
docker stop $(docker ps -q)
```

Penjelasan:

- `docker ps`: Menampilkan container yang sedang berjalan.
- `-q`: Hanya menampilkan container ID.
- `$(...)`: Menggunakan hasil command sebagai argumen command lainnya.
- `docker stop`: Menghentikan container berdasarkan ID yang diterima.

### 9.3 Melihat Semua Container ID

```bash
docker ps -aq
```

Opsi `-a` mencakup container yang sedang berjalan maupun yang sudah berhenti.

### 9.4 Remove Semua Containers

```bash
docker rm $(docker ps -aq)
```

Command tersebut menghapus semua container yang ditemukan, baik running maupun stopped.

> [!WARNING]
> Jangan menjalankan batch removal secara sembarangan. Pastikan container yang akan dihapus memang tidak diperlukan. Command ini dapat menghapus container milik aplikasi atau workload lain pada Docker host yang sama.

---

## 10. Pruning Stopped Containers

[Documentation]

Docker menyediakan command khusus untuk menghapus seluruh container yang sudah berhenti.

```bash
docker container prune
```

Docker akan meminta konfirmasi sebelum menghapus container.

Contoh output:

```text
WARNING! This will remove all stopped containers.
Are you sure you want to continue? [y/N]
```

Masukkan:

```text
y
```

Docker kemudian menghapus stopped containers dan melaporkan jumlah disk space yang berhasil dibebaskan.

### 10.1 Perbedaan docker rm dan docker container prune

| Command | Fungsi |
|---|---|
| `docker rm web` | Menghapus container tertentu |
| `docker rm $(docker ps -aq)` | Menghapus seluruh container yang ditemukan |
| `docker container prune` | Menghapus seluruh stopped containers |

> [!WARNING]
> `docker container prune` menghapus semua stopped containers. Penghapusan ini tidak dapat di-undo.

---

## 11. Automatic Cleanup with --rm

[Documentation]

Untuk container yang hanya digunakan menjalankan satu pekerjaan, kita dapat menggunakan opsi `--rm`.

Container akan otomatis dihapus setelah proses utamanya selesai.

Contoh:

```bash
docker run --rm ubuntu expr 4 + 5
```

Expected output:

```text
9
```

Penjelasan:

1. Docker membuat container dari image Ubuntu.
2. Container menjalankan command `expr 4 + 5`.
3. Command menghasilkan output `9`.
4. Main process selesai.
5. Container otomatis dihapus.

### 11.1 Use Cases

Opsi `--rm` cocok untuk:

- One-off commands.
- Temporary testing.
- CI/CD jobs.
- Build atau utility tasks yang tidak membutuhkan container permanen.

Contoh lainnya:

```bash
docker run --rm ubuntu uname -a
```

> [!NOTE]
> `--rm` menghapus container setelah proses selesai, bukan menghapus image yang digunakan.

---

## 12. Container Lifecycle Workflow

[Tambahan]

Berikut gambaran sederhana lifecycle container berdasarkan materi:

```mermaid
flowchart TD
    A["Create and Run Container"] --> B["Running"]
    B --> C["Pause"]
    C --> D["Paused"]
    D --> E["Unpause"]
    E --> B
    B --> F["Stop"]
    F --> G["Exited"]
    G --> H["Start"]
    H --> B
    G --> I["Remove"]
    I --> J["Deleted"]
```

### Ringkasan Lifecycle Commands

| Lifecycle Action | Docker Command |
|---|---|
| Create and run | `docker run` |
| Pause | `docker pause` |
| Resume | `docker unpause` |
| Stop | `docker stop` |
| Force kill | `docker kill` |
| Start again | `docker start` |
| Remove | `docker rm` |
| Remove stopped containers | `docker container prune` |
| Automatic removal | `docker run --rm` |

---

## 13. Practical Commands Cheat Sheet

| Kebutuhan | Command |
|---|---|
| Pause container | `docker pause web` |
| Resume container | `docker unpause web` |
| Stop container | `docker stop web` |
| Stop dengan timeout | `docker stop -t 20 web` |
| Kill container | `docker kill web` |
| Kirim signal tertentu | `docker kill --signal=SIGTERM web` |
| Start kembali | `docker start web` |
| Remove container | `docker rm web` |
| List running container IDs | `docker ps -q` |
| List all container IDs | `docker ps -aq` |
| Stop all running containers | `docker stop $(docker ps -q)` |
| Remove all containers | `docker rm $(docker ps -aq)` |
| Remove stopped containers | `docker container prune` |
| Auto-remove container | `docker run --rm ubuntu expr 4 + 5` |

---

## 14. Production Relevance

[Tambahan]

Pemahaman container lifecycle penting dalam pekerjaan Cloud, DevOps, dan SRE.

### 14.1 Graceful Shutdown

Saat melakukan deployment atau maintenance, aplikasi perlu dihentikan dengan aman.

Contohnya:

```bash
docker stop web
```

Graceful shutdown membantu aplikasi menyelesaikan pekerjaan yang sedang berjalan sebelum dihentikan.

### 14.2 Resource Management

Container yang sudah tidak digunakan sebaiknya dibersihkan untuk menghindari penumpukan metadata dan writable layers.

Contoh:

```bash
docker container prune
```

Namun, lakukan pemeriksaan terlebih dahulu sebelum menjalankan cleanup.

### 14.3 CI/CD Pipeline

Dalam CI/CD, container sementara dapat dihapus otomatis setelah job selesai.

Contoh:

```bash
docker run --rm ubuntu echo "CI job completed"
```

Hal ini membantu mengurangi container yang tertinggal setelah proses pipeline.

### 14.4 Troubleshooting

Jika aplikasi di dalam container tidak merespons:

1. Periksa status container.
2. Periksa log aplikasi.
3. Tentukan apakah container perlu di-pause, di-stop, atau di-restart.
4. Gunakan graceful shutdown jika memungkinkan.
5. Gunakan force kill hanya jika diperlukan.

---

## 15. Common Mistakes and Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `docker rm` gagal | Container masih berjalan | Jalankan `docker stop` terlebih dahulu |
| Container tidak berhenti dalam waktu normal | Main process tidak merespons SIGTERM | Periksa process dan gunakan force kill jika diperlukan |
| Container tidak ditemukan | Salah nama atau ID | Periksa dengan `docker ps -a` |
| Container tidak muncul di `docker ps` | Container sudah berhenti | Gunakan `docker ps -a` |
| Container otomatis hilang | Container dibuat menggunakan `--rm` | Periksa command yang digunakan saat menjalankan container |
| Tidak ada container untuk di-prune | Semua container masih berjalan atau sudah dihapus | Periksa `docker ps -a` |

---

## 16. Important Terminology

| Term | Meaning |
|---|---|
| Linux Signal | Mekanisme komunikasi untuk mengontrol process |
| SIGSTOP | Signal untuk menghentikan sementara process |
| SIGCONT | Signal untuk melanjutkan process |
| SIGTERM | Permintaan penghentian process secara graceful |
| SIGKILL | Penghentian process secara paksa |
| Graceful Shutdown | Proses penghentian yang memberikan kesempatan untuk cleanup |
| Freezer cgroup | Mekanisme kernel untuk membekukan dan melanjutkan process dalam kelompok |
| Container Pruning | Menghapus stopped containers yang tidak digunakan |
| Command Substitution | Menggunakan hasil suatu command sebagai argumen command lainnya |
| Ephemeral Container | Container sementara yang digunakan untuk pekerjaan tertentu |

---

## 17. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa perbedaan utama antara `SIGTERM` dan `SIGKILL`?
2. Apa perbedaan `docker pause` dengan `docker stop`?
3. Mengapa Docker mengirimkan SIGTERM sebelum SIGKILL ketika menjalankan `docker stop`?
4. Apa perbedaan `docker rm` dengan `docker container prune`?
5. Apa fungsi opsi `--rm` ketika menjalankan container?

---

## 18. Interview Questions

1. Explain the difference between `docker stop` and `docker kill`.
2. What happens internally when you execute `docker stop` on a running container?
3. How would you clean up unused containers on a Docker host without deleting running containers?

---

## 19. Mini Practice

Coba tuliskan command Docker untuk melakukan skenario berikut:

1. Membuat container bernama `nginx-test` menggunakan image `nginx`.
2. Pause container `nginx-test`.
3. Resume container tersebut.
4. Stop container dengan grace period 15 detik.
5. Menghapus container setelah berhenti.
6. Menjalankan Ubuntu untuk menghitung `10 + 20`, lalu menghapus container secara otomatis.

---

## 20. Summary

Pada lesson ini, kita mempelajari cara mengelola lifecycle Docker container.

Poin penting:

- `SIGTERM` digunakan untuk graceful shutdown.
- `SIGKILL` digunakan untuk menghentikan process secara paksa.
- `docker pause` dan `docker unpause` menggunakan freezer cgroup.
- `docker stop` mengirimkan SIGTERM terlebih dahulu dan SIGKILL jika melewati grace period.
- `docker kill` secara default mengirimkan SIGKILL.
- `docker rm` menghapus container yang sudah berhenti.
- `docker container prune` menghapus seluruh stopped containers.
- `--rm` menghapus container secara otomatis setelah proses selesai.

**Key takeaway:** Memahami perbedaan pause, stop, kill, dan remove sangat penting untuk mengelola container secara aman, terutama ketika bekerja dengan aplikasi production.

---

## 21. References

### Course Documentation
- KodeKloud — Stopping and Removing a Container

### Official Documentation
- [Docker CLI Commands](https://docs.docker.com/reference/cli/docker/)
- [Docker Pause](https://docs.docker.com/reference/cli/docker/container/pause/)
- [Linux Signals](https://man7.org/linux/man-pages/man7/signal.7.html)