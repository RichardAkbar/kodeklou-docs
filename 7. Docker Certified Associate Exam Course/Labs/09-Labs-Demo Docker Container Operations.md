# Lab: Docker Container Operations

> **Course:** Docker Certified Associate Exam Course  
> **Lesson:** Demo Docker Container Operations  
> **Level:** Beginner – Intermediate  
> **Environment:** KodeKloud Docker Playground / Linux  
> **Estimated Duration:** 75–100 minutes  
> **Focus:** Container Lifecycle, Interaction, Inspection, Monitoring, and Cleanup

---

## 1. Tujuan Lab

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Membuat container tanpa langsung menjalankannya.
- Menjalankan container menggunakan `start` dan `run`.
- Memahami perbedaan running, created, dan exited.
- Menggunakan interactive dan detached mode.
- Melakukan detach tanpa menghentikan container.
- Menjalankan command menggunakan `exec`.
- Memahami risiko penggunaan `attach`.
- Mengganti nama container.
- Memeriksa metadata menggunakan `inspect`.
- Memantau resource dan process menggunakan `stats` dan `top`.
- Mengambil log container untuk troubleshooting.
- Menghentikan dan menghapus container dengan benar.

---

## 2. Skenario Lab

Kamu berperan sebagai Junior DevOps Engineer yang bertanggung jawab mengelola Docker host untuk lingkungan testing.

Tim development meminta kamu melakukan beberapa pekerjaan:

1. Membuat container HTTPD tanpa menjalankannya terlebih dahulu.
2. Menjalankan container dan memeriksa statusnya.
3. Menjalankan Ubuntu secara interactive.
4. Melakukan detach tanpa menghentikan container.
5. Melakukan troubleshooting menggunakan `exec`.
6. Mengelola nama container.
7. Memeriksa metadata dan resource usage.
8. Mengambil log aplikasi.
9. Menghentikan dan menghapus container yang sudah tidak diperlukan.

### Target Akhir

Seluruh container yang dibuat untuk lab berhasil dikelola dan dibersihkan.

---

## 3. Prasyarat

Pastikan Docker Engine sudah berjalan.

Periksa versi Docker:

```bash
docker version
```

Periksa informasi Docker:

```bash
docker info
```

Periksa container yang tersedia:

```bash
docker container ls -a
```

> [!WARNING]
> Gunakan nama container khusus untuk lab ini. Jangan menghapus atau menghentikan container milik workload lain. Beberapa task menggunakan detached container dan interactive terminal.

---

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Docker Host"] --> B["HTTPD Container"]
    A --> C["Ubuntu Container"]
    A --> D["Web Monitoring Container"]
    B --> E["Create / Start / Stop"]
    C --> F["Interactive / Detach / Exec"]
    D --> G["Inspect / Stats / Top / Logs"]
    E --> H["Cleanup"]
    F --> H
    G --> H
```

---

## 5. Task 1 — Create a Container

### Objective

Membuat container dari image HTTPD tanpa langsung menjalankannya.

### Steps

**Step 1 — Create container**

```bash
docker container create --name web-create-lab httpd
```

**Step 2 — List running containers**

```bash
docker container ls
```

**Step 3 — List all containers**

```bash
docker container ls -a
```

**Step 4 — Periksa container ID**

```bash
docker container ls -a --filter name=web-create-lab
```

### Verification

Pastikan container `web-create-lab` muncul dengan status `Created`.

### Expected Result

- Container berhasil dibuat.
- Container belum berjalan.
- Container tidak muncul pada `docker container ls` biasa.
- Container muncul pada `docker container ls -a`.

<details>
<summary>Hint / Solution</summary>

Gunakan:

```bash
docker container create --name web-create-lab httpd
docker container ls -a
```

`create` hanya membuat container. Untuk menjalankannya, gunakan `start`.

</details>

---

## 6. Task 2 — Start and Inspect Container Status

### Objective

Menjalankan container yang sudah dibuat menggunakan container ID atau nama.

### Steps

**Step 1 — Start container**

```bash
docker container start web-create-lab
```

**Step 2 — Verify running container**

```bash
docker container ls
```

**Step 3 — Periksa semua container**

```bash
docker container ls -a
```

**Step 4 — Periksa status secara spesifik**

```bash
docker container inspect --format '{{.State.Status}}' web-create-lab
```

Expected output:

```text
running
```

### Verification

Pastikan status container berubah dari `Created` menjadi `Running`.

<details>
<summary>Hint / Solution</summary>

```bash
docker container start web-create-lab
docker container inspect --format '{{.State.Status}}' web-create-lab
```

</details>

---

## 7. Task 3 — Explore Container Listing Options

### Objective

Memahami opsi yang tersedia pada `docker container ls`.

### Steps

Jalankan command berikut satu per satu:

**Running containers**

```bash
docker container ls
```

**All containers**

```bash
docker container ls -a
```

**Latest created container**

```bash
docker container ls -l
```

**Running container IDs**

```bash
docker container ls -q
```

**All container IDs**

```bash
docker container ls -aq
```

### Verification

Jelaskan perbedaan hasil dari lima command tersebut.

### Expected Result

| Command | Expected Result |
|---|---|
| `ls` | Running containers |
| `ls -a` | Semua containers |
| `ls -l` | Container terakhir dibuat |
| `ls -q` | ID running containers |
| `ls -aq` | ID seluruh containers |

<details>
<summary>Hint / Solution</summary>

Perhatikan perbedaan opsi:

- `-a`: All containers.
- `-l`: Latest container.
- `-q`: Quiet output, hanya ID.

</details>

---

## 8. Task 4 — Interactive Container

### Objective

Menjalankan Ubuntu container dalam interactive mode dan memahami hubungan main process dengan container lifecycle.

### Steps

**Step 1 — Run Ubuntu interactively**

```bash
docker container run -it --name ubuntu-interactive-lab ubuntu
```

Jika image Ubuntu belum tersedia, Docker akan melakukan pull.

**Step 2 — Periksa hostname**

Di dalam container:

```bash
hostname
```

**Step 3 — Periksa process**

```bash
ps -ef
```

**Step 4 — Exit**

```bash
exit
```

**Step 5 — Periksa status dari Docker host**

```bash
docker container ls -a
```

### Verification

Pastikan container `ubuntu-interactive-lab` berubah menjadi `Exited`.

### Expected Result

- Ubuntu berjalan dalam interactive mode.
- Shell menjadi main process container.
- Setelah menjalankan `exit`, container berhenti.

<details>
<summary>Hint / Solution</summary>

Gunakan:

```bash
docker container run -it --name ubuntu-interactive-lab ubuntu
```

Untuk keluar:

```bash
exit
```

Container berhenti karena main process shell telah selesai.

</details>

---

## 9. Task 5 — Detach Without Stopping

### Objective

Menjalankan Ubuntu container dan meninggalkan terminal tanpa menghentikan container.

### Steps

**Step 1 — Run container**

```bash
docker container run -it --name ubuntu-detach-lab ubuntu
```

**Step 2 — Detach**

Tekan tombol berikut secara berurutan:

```text
Ctrl + P
Ctrl + Q
```

Jangan mengetik `exit`.

**Step 3 — Verify container**

```bash
docker container ls
```

**Step 4 — Periksa status**

```bash
docker container inspect --format '{{.State.Status}}' ubuntu-detach-lab
```

Expected output:

```text
running
```

### Verification

Pastikan container masih berjalan setelah terminal dilepaskan.

> [!NOTE]
> Jika terminal atau platform tidak meneruskan kombinasi Ctrl+P, Ctrl+Q dengan benar, jangan menggantinya dengan `exit`. Gunakan terminal baru untuk memeriksa status container.

<details>
<summary>Hint / Solution</summary>

Detach sequence:

```text
Ctrl + P
Ctrl + Q
```

Perbedaan:

- `exit`: Menghentikan shell utama.
- Detach sequence: Melepaskan terminal tanpa menghentikan main process.

</details>

---

## 10. Task 6 — Execute Commands Inside Container

### Objective

Menggunakan `docker exec` untuk menjalankan command tambahan pada container yang sedang berjalan.

### Steps

**Step 1 — Execute hostname**

```bash
docker container exec ubuntu-detach-lab hostname
```

**Step 2 — Execute Ubuntu release information**

```bash
docker container exec ubuntu-detach-lab cat /etc/os-release
```

**Step 3 — Open interactive shell**

```bash
docker container exec -it ubuntu-detach-lab /bin/bash
```

**Step 4 — Inspect processes**

```bash
ps -ef
```

**Step 5 — Exit from exec shell**

```bash
exit
```

**Step 6 — Verify container**

Pada Docker host:

```bash
docker container ls
```

### Verification

Pastikan container `ubuntu-detach-lab` tetap berjalan setelah keluar dari shell tambahan.

### Expected Result

- Command `hostname` berhasil dijalankan.
- Informasi Ubuntu berhasil ditampilkan.
- Shell tambahan berhasil dibuka.
- Container tetap running setelah shell tambahan ditutup.

<details>
<summary>Hint / Solution</summary>

Gunakan:

```bash
docker container exec -it ubuntu-detach-lab /bin/bash
```

`exec` membuat process baru. Keluar dari process tersebut tidak menghentikan main process container.

</details>

---

## 11. Task 7 — Rename a Container

### Objective

Mengubah nama container yang sudah dibuat.

### Steps

**Step 1 — Periksa nama container**

```bash
docker container ls -a
```

**Step 2 — Rename container**

```bash
docker container rename ubuntu-detach-lab ubuntu-admin-lab
```

**Step 3 — Verify**

```bash
docker container ls -a
```

**Step 4 — Execute command menggunakan nama baru**

```bash
docker container exec ubuntu-admin-lab hostname
```

### Verification

Pastikan nama container berubah menjadi `ubuntu-admin-lab` dan container tetap dapat diakses.

<details>
<summary>Hint / Solution</summary>

```bash
docker container rename ubuntu-detach-lab ubuntu-admin-lab
```

Rename tidak membuat container baru dan tidak menghentikan container.

</details>

---

## 12. Task 8 — Inspect Container Metadata

### Objective

Memahami cara mendapatkan metadata lengkap container menggunakan `inspect`.

### Steps

**Step 1 — Inspect container**

```bash
docker container inspect ubuntu-admin-lab
```

**Step 2 — Get container ID**

```bash
docker container inspect --format '{{.Id}}' ubuntu-admin-lab
```

**Step 3 — Get container status**

```bash
docker container inspect --format '{{.State.Status}}' ubuntu-admin-lab
```

**Step 4 — Get main process PID**

```bash
docker container inspect --format '{{.State.Pid}}' ubuntu-admin-lab
```

**Step 5 — Get container name**

```bash
docker container inspect --format '{{.Name}}' ubuntu-admin-lab
```

### Verification

Catat hasil dari:

- Container ID.
- Status.
- Main process PID.
- Container name.

### Expected Result

Command menghasilkan informasi sesuai metadata container yang sedang berjalan.

<details>
<summary>Hint / Solution</summary>

Gunakan Go template:

```bash
docker container inspect --format '{{.State.Status}}' ubuntu-admin-lab
```

Untuk mendapatkan seluruh metadata:

```bash
docker container inspect ubuntu-admin-lab
```

</details>

---

## 13. Task 9 — Monitor Resource Usage

### Objective

Memantau penggunaan CPU, memory, network I/O, dan block I/O.

### Steps

**Step 1 — Display all container stats**

```bash
docker container stats
```

**Step 2 — Monitor a specific container**

Buka terminal lain jika tersedia, kemudian jalankan:

```bash
docker container stats ubuntu-admin-lab
```

**Step 3 — Stop stats monitoring**

Tekan:

```text
Ctrl + C
```

### Verification

Identifikasi informasi berikut pada output:

- CPU %
- MEM USAGE / LIMIT
- MEM %
- NET I/O
- BLOCK I/O
- PIDS

### Expected Result

Docker menampilkan statistik penggunaan resource secara real-time.

> [!NOTE]
> Angka CPU dan memory dapat berbeda tergantung workload dan kondisi Docker host.

<details>
<summary>Hint / Solution</summary>

Gunakan:

```bash
docker container stats ubuntu-admin-lab
```

Command ini menampilkan statistik untuk container tertentu.

</details>

---

## 14. Task 10 — Monitor Processes with Top

### Objective

Melihat daftar process yang berjalan di dalam container.

### Steps

**Step 1 — Display processes**

```bash
docker container top ubuntu-admin-lab
```

**Step 2 — Compare with process list inside container**

```bash
docker container exec ubuntu-admin-lab ps -ef
```

**Step 3 — Analyze the output**

Identifikasi:

- PID.
- PPID.
- User.
- Command.

### Verification

Pastikan kamu memahami bahwa PID yang terlihat dari dalam container dapat berbeda dengan PID pada host karena PID namespace.

<details>
<summary>Hint / Solution</summary>

```bash
docker container top ubuntu-admin-lab
```

Untuk memeriksa process dari dalam container:

```bash
docker container exec ubuntu-admin-lab ps -ef
```

</details>

---

## 15. Task 11 — Container Logs Monitoring

### Objective

Membuat container aplikasi yang menghasilkan log secara berkala dan memantaunya menggunakan Docker logs.

### Steps

**Step 1 — Create logging container**

```bash
docker container run -d \
  --name log-lab \
  alpine \
  sh -c 'while true; do echo "Application heartbeat: $(date -u +%Y-%m-%dT%H:%M:%SZ)"; sleep 5; done'
```

**Step 2 — View existing logs**

```bash
docker container logs log-lab
```

**Step 3 — Follow logs**

```bash
docker container logs -f log-lab
```

Tunggu beberapa detik untuk melihat log baru.

Hentikan tampilan dengan:

```text
Ctrl + C
```

**Step 4 — Display the latest logs**

```bash
docker container logs --tail 5 log-lab
```

### Verification

Pastikan log `Application heartbeat` muncul secara berkala.

### Expected Result

Contoh format output:

```text
Application heartbeat: 2026-12-02T10:00:00Z
Application heartbeat: 2026-12-02T10:00:05Z
Application heartbeat: 2026-12-02T10:00:10Z
```

Timestamp di atas hanya ilustrasi. Output aktual mengikuti waktu eksekusi.

<details>
<summary>Hint / Solution</summary>

Untuk melihat log:

```bash
docker container logs log-lab
```

Untuk mengikuti log secara real-time:

```bash
docker container logs -f log-lab
```

Untuk lima baris terakhir:

```bash
docker container logs --tail 5 log-lab
```

</details>

---

## 16. Task 12 — Attach to Main Process

### Objective

Memahami perbedaan `attach` dengan `exec`.

### Steps

**Step 1 — Create an interactive container**

```bash
docker container run -itd --name attach-lab ubuntu
```

Container akan berjalan dalam detached mode dengan Bash sebagai main process.

**Step 2 — Attach to the main process**

```bash
docker container attach attach-lab
```

**Step 3 — Periksa process**

```bash
ps -ef
```

**Step 4 — Detach safely**

Tekan:

```text
Ctrl + P
Ctrl + Q
```

Jangan mengetik `exit` pada sesi attach.

**Step 5 — Verify**

```bash
docker container ls
```

### Verification

Pastikan container tetap running setelah detach.

> [!WARNING]
> `attach` menghubungkan terminal ke main process. Jika kamu mengetik `exit`, main process Bash dapat berhenti sehingga container ikut berhenti.

<details>
<summary>Hint / Solution</summary>

Perbedaan utama:

```bash
docker container attach attach-lab
```

Menghubungkan terminal ke main process.

```bash
docker container exec -it attach-lab /bin/bash
```

Membuat shell process baru.

</details>

---

## 17. Task 13 — Stop and Remove Containers

### Objective

Menghentikan dan menghapus seluruh container yang dibuat untuk lab.

### Steps

**Step 1 — List all lab containers**

```bash
docker container ls -a
```

**Step 2 — Stop running lab containers**

```bash
docker container stop web-create-lab ubuntu-admin-lab log-lab attach-lab
```

Jika ada container yang sudah berhenti, Docker mungkin memberi informasi bahwa container tersebut tidak sedang berjalan.

**Step 3 — Verify status**

```bash
docker container ls -a
```

**Step 4 — Remove lab containers**

```bash
docker container rm web-create-lab ubuntu-interactive-lab ubuntu-admin-lab log-lab attach-lab
```

**Step 5 — Final verification**

```bash
docker container ls -a
```

### Verification

Pastikan seluruh container yang dibuat dalam lab sudah tidak muncul.

<details>
<summary>Hint / Solution</summary>

Stop dan remove container secara terpisah:

```bash
docker container stop <container_name>
docker container rm <container_name>
```

Jika container sudah berhenti, kamu cukup menjalankan `docker container rm`.

</details>

---

## 18. Additional Challenge

### Challenge 1 — Container Lifecycle

Buat container HTTPD bernama `challenge-web`.

Lakukan:

1. Create container.
2. Start container.
3. Inspect status.
4. Stop container.
5. Start kembali.
6. Remove container.

### Challenge 2 — Troubleshooting Workflow

Buat container bernama `troubleshoot-lab` menggunakan Alpine.

Jalankan process yang menghasilkan log secara berkala.

Gunakan command berikut untuk melakukan troubleshooting:

```bash
docker container inspect troubleshoot-lab
docker container stats troubleshoot-lab
docker container top troubleshoot-lab
docker container logs troubleshoot-lab
```

Jelaskan informasi apa yang kamu peroleh dari masing-masing command.

### Challenge 3 — Exec vs Attach

Buat Ubuntu container dalam detached mode.

Bandingkan:

```bash
docker container exec -it <container_name> /bin/bash
```

dengan:

```bash
docker container attach <container_name>
```

Jelaskan perbedaan process yang digunakan dan dampaknya ketika keluar menggunakan `exit`.

---

## 19. Cleanup Lab

Periksa semua container:

```bash
docker container ls -a
```

Pastikan container berikut sudah dihapus:

- `web-create-lab`
- `ubuntu-interactive-lab`
- `ubuntu-admin-lab`
- `log-lab`
- `attach-lab`

> [!WARNING]
> Jangan menjalankan batch removal untuk seluruh Docker host jika terdapat container lain di luar lab yang masih dibutuhkan.

---

## 20. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Container tidak muncul | Container belum running | Gunakan `docker container ls -a` |
| Container name already in use | Nama sudah digunakan | Periksa container lama |
| `exec` gagal | Container tidak running | Start container terlebih dahulu |
| `attach` gagal | Container sudah berhenti | Periksa status container |
| Container berhenti setelah exit | Shell merupakan main process | Gunakan detach sequence jika ingin tetap running |
| Logs kosong | Aplikasi belum menghasilkan output | Periksa command dan logging process |
| Tidak dapat remove container | Container masih running | Stop terlebih dahulu |
| Container stats tidak tersedia | Container tidak berjalan | Periksa status container |

---

## 21. Production Relevance

Kemampuan dalam lab ini dapat diterapkan pada pekerjaan DevOps dan SRE.

### Application Troubleshooting

```bash
docker container logs web
docker container top web
docker container stats web
docker container inspect web
```

### Execute Without Restarting

```bash
docker container exec -it web /bin/sh
```

### Graceful Container Management

```bash
docker container stop web
docker container start web
```

### Resource Monitoring

```bash
docker container stats
```

Prinsip penting:

1. Periksa status sebelum mengambil tindakan.
2. Gunakan `exec` untuk troubleshooting tanpa mengganti main process.
3. Gunakan `inspect` untuk memeriksa konfigurasi dan metadata.
4. Gunakan `stats` dan `top` untuk memeriksa resource dan process.
5. Gunakan `logs` untuk menganalisis aktivitas aplikasi.
6. Lakukan cleanup secara terencana.

---

## 22. Screenshot Documentation

Ambil screenshot berikut untuk dokumentasi GitHub:

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Docker Environment | Output `docker version` |
| 2 | Create Container | Command create dan status Created |
| 3 | Start Container | Container dengan status Up |
| 4 | Container Listing | Perbedaan `ls`, `ls -a`, dan `ls -q` |
| 5 | Interactive Container | Shell Ubuntu dan output `ps -ef` |
| 6 | Detach Container | Container tetap Up setelah detach |
| 7 | Exec Container | Output hostname dan shell tambahan |
| 8 | Rename Container | Nama container sebelum dan sesudah rename |
| 9 | Inspect Container | Metadata container |
| 10 | Resource Monitoring | Output `docker container stats` |
| 11 | Process Monitoring | Output `docker container top` |
| 12 | Container Logs | Output heartbeat dan logs -f |
| 13 | Cleanup | Daftar container setelah cleanup |

> [!TIP]
> Screenshot harus menampilkan command dan hasil verifikasi. Pastikan nama container dan output terminal terbaca dengan jelas.

---

## 23. Completion Checklist

- [ ] Berhasil membuat container menggunakan `create`.
- [ ] Berhasil menjalankan container menggunakan `start`.
- [ ] Memahami opsi `docker container ls`.
- [ ] Berhasil menjalankan interactive container.
- [ ] Berhasil melakukan detach.
- [ ] Berhasil menggunakan `exec`.
- [ ] Memahami penggunaan `attach`.
- [ ] Berhasil melakukan rename.
- [ ] Berhasil menggunakan `inspect`.
- [ ] Berhasil menggunakan `stats`.
- [ ] Berhasil menggunakan `top`.
- [ ] Berhasil mengambil container logs.
- [ ] Berhasil melakukan stop dan remove.
- [ ] Menyelesaikan additional challenge.
- [ ] Melakukan cleanup.
- [ ] Mengambil screenshot dokumentasi.

---

## 24. Reflection

Jawab pertanyaan berikut setelah menyelesaikan seluruh task:

1. Apa perbedaan `create`, `start`, dan `run`?
2. Mengapa `docker container ls` tidak menampilkan stopped containers?
3. Apa perbedaan detach sequence dengan `exit`?
4. Mengapa `exec` lebih sesuai untuk troubleshooting dibandingkan `attach`?
5. Informasi apa yang dapat diperoleh dari `inspect`, `stats`, dan `top`?
6. Bagaimana kamu melakukan troubleshooting ketika aplikasi dalam container tidak menghasilkan log?

---

## 25. References

- KodeKloud — Demo Docker Container Operations
- [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)
- [Docker Container Commands](https://docs.docker.com/reference/cli/docker/container/)
- [Docker Logging](https://docs.docker.com/engine/logging/)