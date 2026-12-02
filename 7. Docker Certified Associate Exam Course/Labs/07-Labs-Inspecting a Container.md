# Lab: Inspecting a Container

> **Course:** Docker Certified Associate Exam Course  
> **Category:** Docker Fundamentals and Container Management  
> **Level:** Beginner  
> **Topic:** Inspecting a Container  
> **Environment:** Linux / Ubuntu / KodeKloud Playground  
> **Tools:** Docker Engine, Docker CLI  
> **Estimated Duration:** 60–90 minutes  
> **Number of Tasks:** 8  
> **Status:** Not Started

---

## 1. Tujuan

Pada lab ini, kita akan mempraktikkan penggunaan Docker inspection commands untuk memeriksa kondisi container dan melakukan troubleshooting.

Setelah menyelesaikan lab, kita diharapkan mampu:

- Melihat daftar container yang berjalan.
- Memeriksa metadata container menggunakan `docker container inspect`.
- Mengambil informasi tertentu dari JSON output.
- Memonitor CPU, memory, network I/O, dan block I/O.
- Mengidentifikasi process di dalam container.
- Mengambil dan mengikuti container logs.
- Memantau Docker Engine events.
- Melakukan troubleshooting berdasarkan hasil inspection.

---

## 2. Skenario

Kamu berperan sebagai Junior DevOps Engineer di sebuah perusahaan yang menjalankan aplikasi internal menggunakan Docker.

Tim monitoring melaporkan bahwa aplikasi bernama `webapp` menunjukkan aktivitas resource yang tidak biasa.

Sebagai engineer yang bertanggung jawab, kamu diminta melakukan investigation tanpa langsung menghentikan container.

Tugasmu:

1. Mengidentifikasi container yang berjalan.
2. Memeriksa konfigurasi dan runtime state.
3. Memonitor penggunaan resource.
4. Mengidentifikasi process yang berjalan di dalam container.
5. Memeriksa application logs.
6. Memantau logs secara real-time.
7. Mengamati Docker events.
8. Membuat kesimpulan berdasarkan hasil investigation.

---

## 3. Prasyarat

| Requirement | Description |
|---|---|
| Docker Engine | Terinstal dan berjalan |
| Docker CLI | Digunakan untuk inspection |
| Linux Terminal | Ubuntu atau KodeKloud Playground |
| Internet | Untuk mengunduh Ubuntu Image |
| Basic Docker Knowledge | Memahami container dan lifecycle |

### Verifikasi Docker

```bash
docker --version
docker version
docker info
```

Periksa Docker service:

```bash
sudo systemctl status docker
```

> [!NOTE]
> Lab ini menggunakan asumsi Linux dengan Docker Engine. Jika menggunakan Docker Desktop Windows, gunakan terminal PowerShell atau terminal yang terhubung ke Docker Engine.

---

## 4. Arsitektur

### Lab Architecture

```mermaid
flowchart TD
    A[DevOps Engineer] --> B[Docker CLI]
    B --> C[Docker Engine]
    C --> D[webapp Container]
    D --> E[Main Process]
    E --> F[CPU Usage]
    E --> G[Application Logs]
    B --> H[Container Inspect]
    B --> I[Container Stats]
    B --> J[Container Top]
    B --> K[Container Logs]
    B --> L[Docker Events]
```

### Target Configuration

| Component | Configuration |
|---|---|
| Container Name | webapp |
| Image | ubuntu |
| Main Process | Bash |
| Logging | stdout |
| Resource Monitoring | Docker Stats |
| Process Inspection | Docker Top |
| Metadata Inspection | Docker Inspect |
| Event Monitoring | Docker System Events |

### Investigation Workflow

```text
Application Issue Reported
          |
          v
Container Listing
          |
          v
Inspect Container
          |
          v
Monitor Resource Usage
          |
          v
Identify Processes
          |
          v
Inspect Application Logs
          |
          v
Monitor Docker Events
          |
          v
Investigation Summary
```

---

## 5. Task 1 — List Running Containers

### Objective

Mengidentifikasi container yang sedang berjalan dan memahami informasi dasar yang ditampilkan oleh Docker CLI.

### Steps

1. Periksa seluruh container pada Docker Host.
2. Identifikasi container yang sedang berjalan.
3. Periksa container berdasarkan nama.
4. Bandingkan output container running dan seluruh container.

### Commands

Menampilkan container yang berjalan:

```bash
docker container ls
```

Menampilkan seluruh container:

```bash
docker container ls -a
```

Filter berdasarkan status:

```bash
docker container ls --filter status=running
```

Filter berdasarkan nama:

```bash
docker container ls --filter name=webapp
```

### Verification

Pastikan kamu memahami informasi berikut:

- Container ID
- Image
- Command
- Created
- Status
- Ports
- Names

### Expected Output

Contoh:

```text
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
```

Jika belum ada container yang berjalan, output dapat kosong.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan:

```bash
docker container ls
```

Untuk melihat container yang sudah berhenti:

```bash
docker container ls -a
```

</details>

---

## 6. Task 2 — Create the Webapp Container

### Objective

Membuat container simulasi aplikasi web yang menghasilkan logs dan menjalankan process secara terus-menerus.

Container ini akan digunakan pada task berikutnya untuk latihan inspection.

### Steps

1. Buat container menggunakan Ubuntu Image.
2. Berikan nama `webapp`.
3. Jalankan container dalam detached mode.
4. Buat process utama yang menghasilkan application logs.
5. Pastikan container tetap berjalan.

### Commands

Buat container:

```bash
docker container run -d \
  --name webapp \
  ubuntu \
  bash -c 'echo "Webapp application started"; while true; do echo "Webapp heartbeat: $(date -u +%Y-%m-%dT%H:%M:%SZ)"; sleep 5; done'
```

Periksa container:

```bash
docker container ls
```

Periksa logs:

```bash
docker container logs webapp
```

### Verification

Pastikan:

- Container bernama `webapp` berhasil dibuat.
- Image yang digunakan adalah Ubuntu.
- Status container adalah `Up`.
- Application logs mulai muncul.

### Expected Output

Contoh:

```text
CONTAINER ID   IMAGE   STATUS       NAMES
xxxxxxxxxxxx   ubuntu  Up ...       webapp
```

Contoh logs:

```text
Webapp application started
Webapp heartbeat: 2026-12-02T10:00:00Z
Webapp heartbeat: 2026-12-02T10:00:05Z
```

> [!NOTE]
> Timestamp dan Container ID akan berbeda sesuai waktu eksekusi.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan detached mode dan berikan nama container:

```bash
docker container run -d --name webapp ubuntu bash -c 'echo "Webapp application started"; while true; do echo "Webapp heartbeat: $(date -u +%Y-%m-%dT%H:%M:%SZ)"; sleep 5; done'
```

Process `while true` menjaga main process tetap berjalan.

</details>

---

## 7. Task 3 — Inspect Container Details

### Objective

Memeriksa metadata dan runtime configuration container menggunakan `docker container inspect`.

### Steps

1. Periksa detail container `webapp`.
2. Identifikasi Container ID.
3. Periksa waktu container dibuat.
4. Periksa entrypoint atau command.
5. Periksa runtime state.
6. Ambil status container menggunakan `--format`.
7. Ambil IP Address container.

### Commands

Inspect seluruh informasi:

```bash
docker container inspect webapp
```

Mengambil Container ID:

```bash
docker container inspect --format '{{.Id}}' webapp
```

Mengambil container status:

```bash
docker container inspect --format '{{.State.Status}}' webapp
```

Mengambil waktu container dibuat:

```bash
docker container inspect --format '{{.Created}}' webapp
```

Mengambil IP Address:

```bash
docker container inspect --format '{{.NetworkSettings.IPAddress}}' webapp
```

Mengambil command yang dijalankan:

```bash
docker container inspect --format '{{.Path}}' webapp
```

### Verification

Pastikan kamu dapat menemukan:

- Container ID
- Created timestamp
- Container status
- Running state
- Network information
- Main command

### Expected Output

Contoh status:

```text
running
```

Contoh command:

```text
bash
```

Contoh IP Address:

```text
172.17.0.2
```

> [!NOTE]
> IP Address merupakan contoh. Nilai sebenarnya bergantung pada konfigurasi Docker Network.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan format Go template untuk mengambil field tertentu:

```bash
docker container inspect --format '{{.State.Status}}' webapp
```

Untuk melihat keseluruhan metadata:

```bash
docker container inspect webapp
```

</details>

---

## 8. Task 4 — Monitor Container Resource Usage

### Objective

Memonitor penggunaan CPU, memory, network I/O, dan block I/O pada container.

### Steps

1. Jalankan Docker Stats.
2. Identifikasi container `webapp`.
3. Amati CPU usage.
4. Amati memory usage.
5. Perhatikan network dan block I/O.
6. Hentikan monitoring menggunakan `Ctrl + C`.

### Commands

Monitor seluruh container:

```bash
docker container stats
```

Monitor container tertentu:

```bash
docker container stats webapp
```

### Verification

Pastikan output menampilkan informasi:

- CPU %
- MEM USAGE / LIMIT
- MEM %
- NET I/O
- BLOCK I/O

### Expected Output

Contoh:

```text
CONTAINER ID   NAME    CPU %   MEM USAGE / LIMIT   MEM %   NET I/O   BLOCK I/O
xxxxxxxxxxxx   webapp  0.00%   10MiB / 1GiB        1.00%   0B / 0B   0B / 0B
```

> [!NOTE]
> Angka resource usage hanya contoh. Hasil aktual bergantung pada host, container runtime, dan aktivitas process.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan:

```bash
docker container stats webapp
```

Untuk menghentikan tampilan metrics tanpa menghentikan container:

```text
Ctrl + C
```

</details>

---

## 9. Task 5 — Identify Processes Inside the Container

### Objective

Mengidentifikasi process yang sedang berjalan di dalam container menggunakan `docker container top`.

### Steps

1. Periksa process container `webapp`.
2. Identifikasi PID.
3. Identifikasi PPID.
4. Perhatikan command yang sedang dijalankan.
5. Hubungkan process tersebut dengan command ketika container dibuat.

### Commands

```bash
docker container top webapp
```

### Verification

Pastikan output menampilkan process utama container.

Identifikasi:

- UID
- PID
- PPID
- STIME
- TTY
- TIME
- CMD

### Expected Output

Contoh:

```text
UID     PID     PPID    C   STIME   TTY   TIME       CMD
root    12345   12300   0   10:00   ?     00:00:00   bash -c ...
```

> [!NOTE]
> PID dan PPID pada output merupakan contoh. Nilai aktual ditentukan oleh Docker Host.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Gunakan:

```bash
docker container top webapp
```

Perhatikan kolom CMD untuk mengetahui command yang dijalankan oleh process.

</details>

---

## 10. Task 6 — Fetch and Stream Container Logs

### Objective

Mengambil application logs dan memonitor output container secara real-time.

### Steps

1. Ambil seluruh logs container.
2. Batasi output menjadi lima baris terakhir.
3. Ambil logs sejak lima menit terakhir.
4. Jalankan live log streaming.
5. Amati heartbeat yang dihasilkan aplikasi.
6. Hentikan streaming dengan `Ctrl + C`.

### Commands

Mengambil seluruh logs:

```bash
docker container logs webapp
```

Mengambil lima baris terakhir:

```bash
docker container logs --tail 5 webapp
```

Mengambil logs sejak lima menit terakhir:

```bash
docker container logs --since 5m webapp
```

Mengikuti logs secara real-time:

```bash
docker container logs -f webapp
```

Menggabungkan filter:

```bash
docker container logs --since 5m --tail 5 webapp
```

### Verification

Pastikan:

- Application startup message muncul.
- Heartbeat logs muncul secara berkala.
- `--tail` membatasi jumlah baris.
- `--since` membatasi periode waktu.
- `-f` menampilkan logs baru secara langsung.

### Expected Output

Contoh:

```text
Webapp application started
Webapp heartbeat: 2026-12-02T10:00:00Z
Webapp heartbeat: 2026-12-02T10:00:05Z
Webapp heartbeat: 2026-12-02T10:00:10Z
```

### Hint / Solution

<details>
<summary>Show Hint</summary>

Untuk melihat logs secara langsung:

```bash
docker container logs -f webapp
```

Untuk keluar dari log streaming:

```text
Ctrl + C
```

Perintah tersebut tidak menghentikan container.

</details>

---

## 11. Task 7 — Monitor Docker Events

### Objective

Mengamati event yang terjadi pada Docker Engine selama aktivitas container.

### Steps

1. Buka terminal pertama.
2. Jalankan Docker Events.
3. Buka terminal kedua.
4. Lakukan aktivitas terhadap container.
5. Amati event yang muncul pada terminal pertama.

### Commands

Pada terminal pertama:

```bash
docker system events --since 60m
```

Pada terminal kedua, lakukan aktivitas berikut:

```bash
docker container restart webapp
```

Kemudian:

```bash
docker container stop webapp
```

Jalankan kembali:

```bash
docker container start webapp
```

### Verification

Pastikan Docker Events menampilkan aktivitas container yang dilakukan.

Perhatikan:

- Timestamp
- Resource type
- Event action
- Container attributes

### Expected Output

Contoh:

```text
2026-12-02T10:00:00Z container restart ... (name=webapp)
2026-12-02T10:00:05Z container stop ... (name=webapp)
2026-12-02T10:00:10Z container start ... (name=webapp)
```

> [!NOTE]
> Event aktual dan timestamp akan berbeda. Docker Events hanya menampilkan aktivitas yang benar-benar terjadi.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Jalankan monitoring:

```bash
docker system events
```

Kemudian lakukan restart terhadap container dari terminal kedua:

```bash
docker container restart webapp
```

Gunakan `Ctrl + C` untuk menghentikan event streaming.

</details>

---

## 12. Task 8 — Negative Test: Inspect a Non-Existent Container

### Objective

Memahami error yang muncul ketika melakukan inspection terhadap container yang tidak tersedia.

### Steps

1. Jalankan command inspect.
2. Gunakan nama container yang tidak pernah dibuat.
3. Amati pesan error.
4. Identifikasi penyebab kegagalan.

### Commands

```bash
docker container inspect invalid-webapp
```

### Verification

Pastikan Docker memberikan pesan error karena container tidak ditemukan.

### Expected Output

Contoh:

```text
Error: No such object: invalid-webapp
```

Pesan aktual dapat berbeda sesuai versi Docker.

### Hint / Solution

<details>
<summary>Show Hint</summary>

Periksa nama container:

```bash
docker container ls -a
```

Gunakan nama yang tersedia:

```bash
docker container inspect webapp
```

</details>

---

## 13. Challenge Tambahan

Setelah menyelesaikan seluruh task, coba tantangan berikut tanpa melihat hint.

### Challenge 1 — Inspect Selected Fields

Ambil informasi berikut dari container `webapp`:

- Container ID
- Status
- IP Address
- Created timestamp

Gunakan `docker container inspect --format`.

### Challenge 2 — Resource Investigation

Jalankan:

```bash
docker container stats
```

Identifikasi container yang menggunakan resource paling besar.

### Challenge 3 — Process Investigation

Jalankan:

```bash
docker container top webapp
```

Jelaskan perbedaan PID dan PPID.

### Challenge 4 — Log Analysis

Ambil lima baris logs terakhir dari container.

Kemudian jalankan live streaming.

### Challenge 5 — Event Investigation

Monitor Docker Events dan lakukan restart container.

Identifikasi event yang dihasilkan.

### Challenge 6 — Investigation Report

Buat laporan singkat yang mencakup:

1. Nama container.
2. Container ID.
3. Status.
4. IP Address.
5. Resource usage.
6. Process yang berjalan.
7. Ringkasan application logs.
8. Docker events yang ditemukan.

---

## 14. Cleanup

> [!WARNING]
> Perintah cleanup akan menghentikan dan menghapus container `webapp`. Pastikan seluruh task, challenge, dan screenshot sudah selesai sebelum menjalankan perintah berikut.

### Step 1 — Check Container

```bash
docker container ls -a
```

### Step 2 — Stop Container

```bash
docker container stop webapp
```

### Step 3 — Remove Container

```bash
docker container rm webapp
```

### Step 4 — Verify Cleanup

```bash
docker container ls -a
```

Pastikan container `webapp` sudah tidak tersedia.

> [!NOTE]
> Cleanup ini hanya menghapus container yang dibuat dalam lab. Image Ubuntu tetap tersedia secara lokal.

---

## 15. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Container tidak ditemukan | Nama container salah | Periksa `docker container ls -a` |
| Inspect gagal | Container tidak tersedia | Periksa nama atau Container ID |
| Stats tidak menampilkan container | Container berhenti | Periksa status container |
| CPU usage tidak terlihat tinggi | Process tidak menggunakan banyak CPU | Periksa aktivitas aplikasi |
| Top tidak menampilkan process yang diharapkan | Process sudah berhenti atau command berbeda | Periksa runtime state dan command |
| Logs kosong | Aplikasi tidak menulis ke stdout/stderr | Periksa logging behavior aplikasi |
| Logs terlalu banyak | Output aplikasi terus bertambah | Gunakan `--tail` atau `--since` |
| Events tidak muncul | Belum ada aktivitas pada periode tersebut | Lakukan aktivitas container |
| Docker CLI gagal terhubung | Docker Daemon tidak tersedia | Periksa Docker service |

---

## 16. Industry Relevance

Dalam lingkungan production, container inspection merupakan bagian penting dari operational troubleshooting.

Seorang DevOps Engineer atau Site Reliability Engineer harus mampu mengumpulkan informasi sebelum mengambil tindakan terhadap aplikasi.

### Real-World Troubleshooting Workflow

| Step | Command | Purpose |
|---|---|---|
| 1 | `docker container ls` | Identifikasi container |
| 2 | `docker container inspect` | Periksa konfigurasi |
| 3 | `docker container stats` | Identifikasi resource bottleneck |
| 4 | `docker container top` | Identifikasi process |
| 5 | `docker container logs` | Analisis application logs |
| 6 | `docker system events` | Observasi aktivitas Docker |

### Contoh Situasi Industri

Tim monitoring melaporkan bahwa aplikasi mengalami CPU usage tinggi.

Engineer tidak langsung melakukan restart.

Engineer melakukan:

1. Identifikasi container yang bermasalah.
2. Memeriksa konfigurasi dan state.
3. Menganalisis penggunaan resource.
4. Mengidentifikasi process yang aktif.
5. Memeriksa application logs.
6. Mengamati Docker events.
7. Menyusun kesimpulan dan rekomendasi tindakan.

> [!NOTE]
> Dalam production, hasil inspection perlu dikombinasikan dengan monitoring dan logging platform seperti Prometheus, Grafana, dan centralized logging.

---

## 17. Reflection

Jawab pertanyaan berikut berdasarkan praktik yang sudah dilakukan.

1. Apa perbedaan `docker container ls` dan `docker container inspect`?
2. Informasi apa saja yang tersedia pada output `docker container inspect`?
3. Apa fungsi `docker container stats`?
4. Bagaimana cara mengidentifikasi process yang menggunakan resource tinggi?
5. Apa perbedaan `docker container logs` dan `docker container logs -f`?
6. Mengapa application logs penting dalam troubleshooting?
7. Apa fungsi `docker system events`?
8. Mengapa engineer sebaiknya melakukan inspection sebelum restart container?

---

## 18. Screenshot Documentation

Ambil screenshot berikut sebagai bukti praktik untuk dokumentasi GitHub.

| No. | Screenshot | Content |
|---|---|---|
| 1 | Container Listing | Output `docker container ls` |
| 2 | Webapp Container | Container `webapp` berstatus Up |
| 3 | Container Inspect | JSON metadata |
| 4 | Inspect Selected Fields | Status dan IP Address |
| 5 | Container Stats | CPU dan memory usage |
| 6 | Container Top | Daftar process |
| 7 | Container Logs | Application logs |
| 8 | Live Logs | Output logs secara real-time |
| 9 | Docker Events | Event container start/restart/stop |
| 10 | Negative Test | Error inspect invalid container |

### Screenshot Guidelines

- Pastikan command terlihat.
- Pastikan output tidak terpotong.
- Gunakan terminal dengan ukuran yang cukup.
- Jangan menampilkan informasi sensitif.
- Ambil screenshot setelah verification berhasil.

### Recommended Directory Structure

```text
inspecting-a-container/
├── README.md
└── screenshots/
    ├── 01-container-listing.png
    ├── 02-webapp-container.png
    ├── 03-container-inspect.png
    ├── 04-inspect-selected-fields.png
    ├── 05-container-stats.png
    ├── 06-container-top.png
    ├── 07-container-logs.png
    ├── 08-live-logs.png
    ├── 09-docker-events.png
    └── 10-negative-test.png
```

---

## 19. Checklist Penyelesaian

- [ ] Docker Engine berhasil diverifikasi.
- [ ] Berhasil melihat daftar container.
- [ ] Berhasil membuat container `webapp`.
- [ ] Berhasil melakukan container inspection.
- [ ] Berhasil mengambil field tertentu dari JSON.
- [ ] Berhasil memonitor resource usage.
- [ ] Berhasil mengidentifikasi process menggunakan `docker container top`.
- [ ] Berhasil mengambil application logs.
- [ ] Berhasil melakukan live log streaming.
- [ ] Berhasil memonitor Docker events.
- [ ] Berhasil melakukan negative test.
- [ ] Berhasil melakukan cleanup.
- [ ] Mengambil screenshot dokumentasi.
- [ ] Menyelesaikan pertanyaan refleksi.

---

## 20. References

### Docker Official Documentation

- Docker Container List: https://docs.docker.com/reference/cli/docker/container/ls/
- Docker Container Inspect: https://docs.docker.com/reference/cli/docker/inspect/
- Docker Container Stats: https://docs.docker.com/reference/cli/docker/container/stats/
- Docker Container Top: https://docs.docker.com/reference/cli/docker/container/top/
- Docker Container Logs: https://docs.docker.com/reference/cli/docker/container/logs/
- Docker System Events: https://docs.docker.com/reference/cli/docker/system/events/

### KodeKloud

- Course: Docker Certified Associate Exam Course
- Lesson: Inspecting a Container

---

**Lab Status:** Not Started

**Next Step:** Complete Task 1 — List Running Containers.