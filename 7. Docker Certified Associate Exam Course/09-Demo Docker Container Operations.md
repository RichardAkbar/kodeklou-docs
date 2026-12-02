# Demo — Docker Container Operations

> **Course:** Docker Certified Associate Exam Course  
> **Topic:** Demo Docker Container Operations  
> **Level:** Beginner – Intermediate  
> **Focus:** Container Lifecycle, Interaction, Inspection, Monitoring, and Cleanup

---

## 1. Overview

Materi ini memperlihatkan penggunaan Docker CLI untuk mengelola container dalam berbagai kondisi.

Kita akan mempelajari:

1. Creating and starting containers.
2. Listing containers.
3. Running containers interactively.
4. Detaching from containers.
5. Executing commands inside running containers.
6. Attaching to container processes.
7. Stopping and removing containers.
8. Naming and renaming containers.
9. Inspecting container details.
10. Monitoring resource usage and logs.

Tujuan utamanya adalah memahami bagaimana perintah Docker digunakan dalam workflow pengelolaan container.

---

## 2. Creating and Starting a Container

[Documentation]

Docker menyediakan dua command berbeda untuk membuat dan menjalankan container:

- `docker container create`: Membuat container tanpa menjalankannya.
- `docker container start`: Menjalankan container yang sudah dibuat.

### 2.1 Create a Container

Contoh membuat container menggunakan image HTTPD:

```bash
docker container create httpd
```

Jika image `httpd` belum tersedia secara lokal, Docker akan mengunduhnya dari Docker Hub.

Command ini menghasilkan container ID.

Namun, container belum berjalan.

### 2.2 List Running Containers

```bash
docker container ls
```

Command tersebut hanya menampilkan container yang sedang berjalan.

Karena container baru saja dibuat dan belum dijalankan, container tidak muncul dalam daftar ini.

### 2.3 List All Containers

```bash
docker container ls -a
```

Opsi `-a` menampilkan seluruh container, termasuk container yang belum berjalan.

Container yang baru dibuat akan memiliki status:

```text
Created
```

### 2.4 Start the Container

Jalankan container menggunakan container ID:

```bash
docker container start <container_id>
```

Contoh:

```bash
docker container start d52fad69ea76
```

Periksa kembali:

```bash
docker container ls
```

Container sekarang akan muncul dengan status `Up`.

### 2.5 Understanding docker container ls Output

| Field | Description |
|---|---|
| CONTAINER ID | Short container ID, biasanya 12 karakter |
| IMAGE | Image yang digunakan |
| COMMAND | Command yang dijalankan ketika container dimulai |
| CREATED | Waktu container dibuat |
| STATUS | Kondisi container dan uptime |
| PORTS | Port yang digunakan atau dipublikasikan |
| NAMES | Nama container |

---

## 3. Container Listing Options

[Documentation]

Docker menyediakan beberapa opsi untuk memfilter informasi container.

| Command | Fungsi |
|---|---|
| `docker container ls` | Menampilkan running containers |
| `docker container ls -a` | Menampilkan semua containers |
| `docker container ls -l` | Menampilkan container yang terakhir dibuat |
| `docker container ls -q` | Menampilkan ID running containers saja |
| `docker container ls -aq` | Menampilkan ID seluruh containers |

### 3.1 Display Running Container IDs

```bash
docker container ls -q
```

Output berupa container ID saja.

### 3.2 Display All Container IDs

```bash
docker container ls -aq
```

Opsi `-aq` menampilkan ID container dalam semua status, termasuk `Created`, `Running`, dan `Exited`.

[Transcript]

Dalam demonstrasi, instruktur memperlihatkan bahwa `-q` hanya menampilkan container yang berjalan, sedangkan `-aq` mencakup container yang berjalan maupun berhenti.

---

## 4. Running Containers Interactively

[Documentation]

Command `docker container run` menggabungkan proses create dan start.

Contoh:

```bash
docker container run -it ubuntu
```

Penjelasan:

| Option | Fungsi |
|---|---|
| `-i` | Interactive, menjaga STDIN tetap terbuka |
| `-t` | Mengalokasikan pseudo-terminal |
| `ubuntu` | Image yang digunakan |

Jika image Ubuntu belum tersedia, Docker akan melakukan pull terlebih dahulu.

Setelah container berjalan, kita akan mendapatkan shell prompt di dalam container.

### 4.1 Inspect Processes Inside Container

Jalankan:

```bash
ps -ef
```

Contoh output:

```text
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 06:47 pts/0    00:00:00 /bin/bash
root         9     1  0 06:48 pts/0    00:00:00 ps -ef
```

Pada contoh tersebut:

- `/bin/bash` merupakan process utama dengan PID 1.
- `ps -ef` merupakan process tambahan untuk menampilkan daftar process.

### 4.2 Exit from Interactive Container

Untuk keluar:

```bash
exit
```

[Transcript]

Ketika kita menjalankan `exit`, shell yang menjadi main process container berhenti.

Akibatnya, container juga berhenti dan berubah menjadi status `Exited`.

Periksa dari Docker host:

```bash
docker container ls -a
```

---

## 5. Detaching Without Stopping

[Documentation]

Terkadang kita ingin keluar dari terminal container tanpa menghentikan container tersebut.

Docker menyediakan detach sequence:

```text
Ctrl + P
Ctrl + Q
```

### 5.1 Start an Interactive Container

```bash
docker container run -it ubuntu
```

Kita sekarang berada di dalam container.

### 5.2 Detach from Container

Tekan:

```text
Ctrl + P
Ctrl + Q
```

Kita akan kembali ke terminal Docker host.

### 5.3 Verify Container Status

```bash
docker container ls
```

Container tetap berjalan.

### 5.4 Exit vs Detach

| Exit | Detach |
|---|---|
| Menghentikan shell utama jika shell merupakan PID 1 | Melepaskan terminal dari container |
| Container dapat menjadi `Exited` | Container tetap `Running` |
| Menggunakan command `exit` | Menggunakan `Ctrl + P`, kemudian `Ctrl + Q` |

> [!IMPORTANT]
> Perhatikan perbedaan ini ketika mengelola interactive containers. Jangan menggunakan `exit` jika tujuanmu hanya ingin kembali ke Docker host tanpa menghentikan main process.

---

## 6. Executing Commands in Running Containers

[Documentation]

`docker container exec` digunakan untuk menjalankan command tambahan di dalam container yang sedang berjalan.

Berbeda dengan `attach`, `exec` membuat process baru di dalam container.

### 6.1 Execute a One-Off Command

```bash
docker container exec <container_id> hostname
```

Contoh:

```bash
docker container exec 9fe83b47dc1f hostname
```

Command tersebut menjalankan `hostname` di dalam container.

### 6.2 Execute an Interactive Shell

```bash
docker container exec -it <container_id> /bin/bash
```

Kita akan mendapatkan shell baru di dalam container.

Kemudian jalankan:

```bash
ps -ef
```

Sekarang terdapat process utama dan process shell tambahan.

### 6.3 Exit from the Exec Shell

```bash
exit
```

[Transcript]

Keluar dari shell tambahan yang dibuat melalui `exec` tidak menghentikan main process container.

Container tetap berjalan selama main process-nya masih aktif.

### 6.4 Using Partial Container IDs

Docker juga mendukung penggunaan sebagian container ID selama ID tersebut unik.

Contoh:

```bash
docker container exec -it 65 /bin/bash
```

Tidak perlu selalu mengetik seluruh container ID.

> [!NOTE]
> Partial ID hanya dapat digunakan jika karakter yang diberikan cukup untuk mengidentifikasi satu container secara unik.

---

## 7. Attaching to a Container

[Documentation]

`docker container attach` digunakan untuk menghubungkan terminal ke main process container yang sedang berjalan.

Contoh:

```bash
docker container attach <container_id>
```

### 7.1 Difference Between Attach and Exec

| Attach | Exec |
|---|---|
| Terhubung ke main process yang sudah ada | Membuat process baru |
| Menggunakan process utama container | Menggunakan process tambahan |
| Tidak membuat shell baru secara otomatis | Dapat membuat shell baru |
| `exit` dapat menghentikan main process | `exit` hanya menghentikan process exec |

### 7.2 Important Behavior

[Transcript]

Dalam demonstrasi, instruktur menggunakan `attach` untuk masuk kembali ke container yang sudah berjalan.

Ketika menjalankan:

```bash
exit
```

Container berhenti karena kita keluar dari main process.

> [!WARNING]
> Berhati-hatilah menggunakan `attach`. Jika kamu melakukan `exit` pada shell yang merupakan main process container, container akan berhenti.

---

## 8. Stopping and Removing Containers

[Documentation]

Docker menyediakan command untuk menghentikan dan menghapus container.

### 8.1 Stop a Container

```bash
docker container stop <container_id>
```

Container yang berjalan akan dihentikan.

Periksa:

```bash
docker container ls -a
```

Status container akan berubah menjadi `Exited`.

### 8.2 Start a Stopped Container

```bash
docker container start <container_id>
```

Container yang sebelumnya berhenti dapat dijalankan kembali.

### 8.3 Remove a Stopped Container

```bash
docker container rm <container_id>
```

Container yang sudah berhenti akan dihapus.

### 8.4 Prune All Stopped Containers

```bash
docker container prune
```

Command tersebut menghapus seluruh stopped containers.

> [!WARNING]
> `docker container prune` tidak hanya menghapus container yang baru dibuat. Semua stopped containers pada Docker host dapat ikut terhapus.

### 8.5 Batch Stop and Remove

Stop seluruh running containers:

```bash
docker container stop $(docker container ls -q)
```

Remove seluruh containers:

```bash
docker container rm $(docker container ls -aq)
```

Penjelasan:

- `docker container ls -q`: Mengambil ID container yang sedang berjalan.
- `docker container ls -aq`: Mengambil ID seluruh container.
- `$(...)`: Command substitution, yaitu menggunakan hasil command sebagai input command lainnya.

> [!WARNING]
> Batch cleanup dapat memengaruhi workload lain pada Docker host. Selalu periksa daftar container sebelum menjalankannya.

---

## 9. Detached Mode and Naming

[Documentation]

Docker menyediakan opsi `-d` untuk menjalankan container dalam detached mode.

Contoh:

```bash
docker container run -itd --name=kodekloud ubuntu
```

Penjelasan:

- `-i`: Interactive.
- `-t`: Pseudo-terminal.
- `-d`: Detached mode.
- `--name=kodekloud`: Memberikan nama khusus.
- `ubuntu`: Image yang digunakan.

### 9.1 Rename a Container

Container yang sudah dibuat dapat diganti namanya.

```bash
docker container rename kodekloud yogish-codecloud
```

Verifikasi:

```bash
docker container ls -a
```

Nama container sekarang menjadi `yogish-codecloud`.

---

## 10. Inspecting Container Details

[Documentation]

`docker container ls` hanya menampilkan informasi umum.

Untuk mendapatkan informasi lebih lengkap, gunakan:

```bash
docker container inspect <container_id_or_name>
```

Contoh:

```bash
docker container inspect yogish-codecloud
```

Command ini menghasilkan output JSON yang berisi metadata container.

### 10.1 Important Fields

| Field | Description |
|---|---|
| `Id` | Full container ID |
| `Created` | Waktu container dibuat |
| `Path` | Executable utama |
| `Args` | Argument yang digunakan |
| `State.Status` | Status container |
| `State.Running` | Apakah container berjalan |
| `State.Paused` | Apakah container di-pause |
| `State.Restarting` | Apakah container sedang restart |
| `State.OOMKilled` | Apakah container dihentikan karena OOM |
| `State.Pid` | PID process utama pada host |
| `State.ExitCode` | Exit code |
| `Image` | Image ID |
| `Name` | Nama container |
| `Driver` | Storage driver |

### 10.2 Example JSON Structure

```json
{
  "Id": "5c2b2b5fc32f...",
  "Created": "2020-05-04T07:04:13.230760175Z",
  "Path": "/bin/bash",
  "Args": [],
  "State": {
    "Status": "running",
    "Running": true,
    "Paused": false,
    "Restarting": false,
    "OOMKilled": false,
    "Dead": false,
    "Pid": 14776,
    "ExitCode": 0
  },
  "Name": "/yogish-codecloud",
  "Driver": "overlay2"
}
```

[Transcript]

Instruktur menjelaskan bahwa `inspect` berguna untuk mendapatkan informasi detail seperti:

- Full container ID.
- Image yang digunakan.
- Volume.
- Network.
- IP address.
- Container state.

---

## 11. Monitoring Containers

Docker menyediakan beberapa command untuk memantau resource usage, process, dan log.

### 11.1 Resource Usage with Stats

[Documentation]

Gunakan:

```bash
docker container stats
```

Command ini menampilkan statistik penggunaan resource secara real-time.

Informasi yang ditampilkan antara lain:

| Metric | Description |
|---|---|
| CPU % | Persentase penggunaan CPU |
| MEM USAGE | Memory yang digunakan |
| MEM % | Persentase penggunaan memory |
| NET I/O | Network input dan output |
| BLOCK I/O | Block storage input dan output |
| PIDS | Jumlah process atau thread yang dihitung Docker |

Hentikan tampilan statistik dengan:

```text
Ctrl + C
```

### 11.2 Process Monitoring with Top

[Documentation]

Gunakan:

```bash
docker container top <container_name>
```

Contoh:

```bash
docker container top reverent_hopper
```

Command tersebut menampilkan daftar process yang berjalan di dalam container.

[Transcript]

Instruktur menjelaskan bahwa PID yang ditampilkan berkaitan dengan process pada host.

PID yang terlihat dari dalam container dapat berbeda karena adanya Linux PID namespace.

### 11.3 View Container Logs

[Documentation]

Untuk melihat log:

```bash
docker container logs <container_id>
```

Contoh:

```bash
docker container logs d52fad69ea76
```

### 11.4 Follow Logs in Real Time

Gunakan opsi `-f`:

```bash
docker container logs -f d52fad69ea76
```

Command ini akan terus menampilkan log baru selama container menghasilkan output.

Hentikan dengan:

```text
Ctrl + C
```

[Transcript]

Instruktur memperlihatkan bahwa logs dapat digunakan untuk mengidentifikasi masalah aplikasi, sedangkan opsi `-f` berguna untuk memantau aktivitas secara langsung.

---

## 12. Complete Container Operations Workflow

[Tambahan]

Berikut gambaran workflow pengelolaan container berdasarkan demonstrasi:

```mermaid
flowchart TD
    A["docker container create"] --> B["Created"]
    B --> C["docker container start"]
    C --> D["Running"]
    D --> E["exec / attach"]
    E --> D
    D --> F["inspect / stats / top / logs"]
    F --> D
    D --> G["docker container stop"]
    G --> H["Exited"]
    H --> I["docker container start"]
    I --> D
    H --> J["docker container rm"]
    J --> K["Removed"]
```

---

## 13. Important Commands Cheat Sheet

| Kebutuhan | Command |
|---|---|
| Create container | `docker container create httpd` |
| Start container | `docker container start <id>` |
| Create and start | `docker container run httpd` |
| List running | `docker container ls` |
| List all | `docker container ls -a` |
| List latest | `docker container ls -l` |
| List running IDs | `docker container ls -q` |
| List all IDs | `docker container ls -aq` |
| Interactive container | `docker container run -it ubuntu` |
| Detach sequence | `Ctrl + P`, kemudian `Ctrl + Q` |
| Execute command | `docker container exec <id> hostname` |
| Open shell | `docker container exec -it <id> /bin/bash` |
| Attach | `docker container attach <id>` |
| Stop | `docker container stop <id>` |
| Remove | `docker container rm <id>` |
| Prune | `docker container prune` |
| Detached mode | `docker container run -d httpd` |
| Assign name | `docker container run -d --name web httpd` |
| Rename | `docker container rename old new` |
| Inspect | `docker container inspect <id>` |
| Stats | `docker container stats` |
| Process list | `docker container top <id>` |
| Logs | `docker container logs <id>` |
| Follow logs | `docker container logs -f <id>` |

---

## 14. Production Relevance

[Tambahan]

Command dalam demonstrasi ini sering digunakan dalam pekerjaan Cloud dan DevOps.

### 14.1 Application Troubleshooting

Ketika aplikasi mengalami masalah:

```bash
docker container logs web
docker container top web
docker container stats web
docker container inspect web
```

Kombinasi command tersebut membantu engineer memeriksa:

- Error pada aplikasi.
- Process yang sedang berjalan.
- Penggunaan CPU dan memory.
- Status dan konfigurasi container.

### 14.2 Execute Without Restarting

Jika aplikasi masih berjalan tetapi perlu diperiksa:

```bash
docker container exec -it web /bin/sh
```

Engineer dapat melakukan troubleshooting tanpa perlu menghentikan main process container.

### 14.3 Graceful Container Management

Saat melakukan maintenance:

```bash
docker container stop web
```

Kemudian jalankan kembali jika diperlukan:

```bash
docker container start web
```

### 14.4 Resource Monitoring

Gunakan:

```bash
docker container stats
```

Untuk memantau penggunaan resource container pada Docker host.

---

## 15. Common Mistakes

| Mistake | Explanation |
|---|---|
| Menggunakan `docker container ls` untuk mencari stopped container | Gunakan `docker container ls -a` |
| Menggunakan `exit` ketika hanya ingin detach | Gunakan `Ctrl + P`, kemudian `Ctrl + Q` |
| Menggunakan `attach` untuk troubleshooting | Pertimbangkan `exec` agar tidak mengganggu main process |
| Menghapus running container | Stop terlebih dahulu sebelum `rm` |
| Menggunakan batch cleanup tanpa pemeriksaan | Dapat menghapus workload lain |
| Menganggap `inspect` sama dengan `ls` | `inspect` memberikan detail metadata dalam JSON |
| Tidak menggunakan `logs -f` saat memantau aktivitas | Log baru tidak terlihat secara berkelanjutan tanpa follow |

---

## 16. Important Terminology

| Term | Meaning |
|---|---|
| Container ID | Identitas unik container |
| Container Name | Nama yang digunakan untuk mengidentifikasi container |
| Interactive Mode | Mode untuk berinteraksi dengan container |
| Detached Mode | Mode menjalankan container di background |
| Attach | Menghubungkan terminal ke main process |
| Exec | Menjalankan process tambahan dalam container |
| Inspect | Mengambil metadata detail container |
| Stats | Memantau penggunaan resource |
| Top | Menampilkan process dalam container |
| Logs | Output log dari container |
| PID Namespace | Isolasi process ID pada Linux |
| Command Substitution | Menggunakan hasil suatu command sebagai input command lainnya |

---

## 17. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa perbedaan `docker container create` dan `docker container run`?
2. Apa perbedaan `docker container ls` dan `docker container ls -a`?
3. Apa yang terjadi ketika kita menjalankan `exit` pada interactive Ubuntu container yang main process-nya adalah Bash?
4. Mengapa `docker container exec` lebih aman untuk troubleshooting dibandingkan `docker container attach`?
5. Apa perbedaan informasi yang diberikan oleh `docker container inspect`, `stats`, dan `top`?

---

## 18. Interview Questions

1. Explain the difference between Docker exec and attach.
2. How do you troubleshoot a container that is consuming too much CPU or memory?
3. How would you safely stop and remove a container in a production environment?

---

## 19. Mini Practice

Tuliskan command untuk melakukan skenario berikut:

1. Membuat container HTTPD tanpa menjalankannya.
2. Melihat seluruh container yang tersedia.
3. Menjalankan container berdasarkan ID.
4. Membuat Ubuntu container dalam interactive mode.
5. Keluar dari container tanpa menghentikannya.
6. Menjalankan `hostname` di dalam container yang masih berjalan.
7. Membuka shell baru menggunakan `exec`.
8. Mengambil metadata container menggunakan `inspect`.
9. Melihat penggunaan CPU dan memory.
10. Melihat process yang berjalan di container.
11. Mengambil log container secara real-time.
12. Menghentikan dan menghapus container.

---

## 20. Summary

Pada demonstrasi ini, kita mempraktikkan berbagai operasi penting Docker Container.

Poin utama:

- `create` membuat container tanpa menjalankannya.
- `start` menjalankan container yang sudah dibuat.
- `run` menggabungkan create dan start.
- `ls -a` menampilkan semua container.
- `exec` menjalankan process tambahan di dalam container.
- `attach` menghubungkan terminal ke main process.
- `inspect` menampilkan metadata container.
- `stats` memantau penggunaan resource.
- `top` menampilkan process.
- `logs` menampilkan output aplikasi.
- `stop` menghentikan container.
- `rm` menghapus container.

**Key takeaway:** Docker container management bukan hanya menjalankan dan menghentikan container. Seorang DevOps Engineer juga harus mampu berinteraksi, melakukan inspection, monitoring, troubleshooting, dan cleanup secara aman.

---

## 21. References

### Course Material
- KodeKloud — Demo Docker Container Operations

### Official Documentation
- [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)
- [Docker Container Commands](https://docs.docker.com/reference/cli/docker/container/)
- [Docker Logging](https://docs.docker.com/engine/logging/)