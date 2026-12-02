# Inspecting a Container

> **Course:** Docker Certified Associate Exam Course
> **Category:** Docker Fundamentals and Container Management
> **Level:** Beginner
> **Topic:** Inspecting a Container
> **Learning Focus:** Container Inspection, Resource Monitoring, Process Inspection, Logs, Docker Events
> **Source:** KodeKloud Documentation and Video Transcript
> **Status:** Theory

---

## 1. Overview

Pada lesson ini, kita akan mempelajari cara melakukan inspection terhadap Docker Container menggunakan built-in Docker commands.

Sebelumnya, kita sudah belajar membuat, menjalankan, dan berinteraksi dengan container. Namun, dalam lingkungan production, seorang DevOps Engineer tidak cukup hanya mengetahui apakah container sedang berjalan atau berhenti.

Kita juga perlu mengetahui:

- Bagaimana konfigurasi container?
- Berapa banyak CPU dan memory yang digunakan?
- Process apa yang sedang berjalan di dalam container?
- Apa yang ditulis oleh aplikasi ke logs?
- Event apa saja yang terjadi pada Docker Engine?

Docker menyediakan beberapa command untuk membantu proses inspection dan troubleshooting tersebut.

### Topik yang Dipelajari

| No. | Topic | Docker Command |
|---|---|---|
| 1 | List Running Containers | `docker container ls` |
| 2 | Inspect Container Details | `docker container inspect` |
| 3 | Monitor Resource Usage | `docker container stats` |
| 4 | List Container Processes | `docker container top` |
| 5 | Fetch Container Logs | `docker container logs` |
| 6 | Stream Docker Events | `docker system events` |

---

## 2. List Running Containers

[Documentation]

Sebelum melakukan inspection lebih lanjut, kita perlu mengetahui container apa saja yang berjalan pada Docker Host.

Docker menyediakan command:

```bash
docker container ls
```

Command ini menampilkan informasi dasar container, seperti:

- Container ID
- Image
- Command
- Created
- Status
- Ports
- Names

### Menampilkan Seluruh Container

Untuk melihat container yang sedang berjalan maupun yang sudah berhenti:

```bash
docker container ls -a
```

### Menggunakan Filter

Dokumentasi juga memperkenalkan opsi `--filter` untuk memfilter container berdasarkan status, nama, label, dan informasi lainnya.

Contoh:

```bash
docker container ls --filter status=running
```

Menampilkan container dengan nama tertentu:

```bash
docker container ls --filter name=webapp
```

### Perbandingan Command

| Command | Description |
|---|---|
| `docker container ls` | Menampilkan container yang berjalan |
| `docker container ls -a` | Menampilkan seluruh container |
| `docker container ls --filter` | Memfilter container berdasarkan kriteria |

### Contoh Output

```text
CONTAINER ID   IMAGE   COMMAND       CREATED        STATUS       PORTS   NAMES
59aa5eacd88c   httpd   "httpd..."    2 minutes ago  Up ...               webapp
```

[Transcript]

Instructor menjelaskan bahwa `docker container ls` merupakan command yang sudah sering digunakan pada lesson sebelumnya.

Command tersebut memberikan informasi dasar mengenai container. Namun, jika kita membutuhkan informasi yang lebih detail, kita perlu menggunakan command inspection lainnya.

---

## 3. Inspect Container Details

[Documentation]

Untuk mendapatkan informasi detail mengenai sebuah container, Docker menyediakan:

```bash
docker container inspect <container_name_or_ID>
```

Command ini menghasilkan informasi dalam format JSON.

Informasi yang tersedia mencakup:

- Container ID
- Waktu container dibuat
- Entrypoint command
- Arguments
- Container state
- Network configuration
- Volume configuration
- Bind mounts
- Runtime configuration

### Contoh Command

```bash
docker container inspect webapp
```

Kita juga dapat menggunakan Container ID:

```bash
docker container inspect 59aa5eacd88c
```

### Contoh Output JSON

Output berikut merupakan contoh yang disederhanakan dari dokumentasi:

```json
[
  {
    "Id": "59aa5eacd88c42970754cd6005ce315944a2efcd32288df998b29267ae54c152",
    "Created": "2020-01-14T13:23:01.225868339Z",
    "Path": "/bin/bash",
    "Args": [],
    "State": {
      "Status": "running",
      "Running": true,
      "Paused": false,
      "Restarting": false,
      "IPAddress": "172.17.0.5",
      "IPPrefixLen": 16,
      "MacAddress": "02:42:ac:11:00:05"
    }
  }
]
```

### Memahami JSON Fields

| JSON Field | Description |
|---|---|
| `Id` | Unique Container ID |
| `Created` | Timestamp ketika container dibuat |
| `Path` | Entrypoint command yang dijalankan |
| `Args` | Arguments yang diberikan kepada entrypoint |
| `State` | Informasi status dan kondisi runtime container |

### Memahami State

Pada bagian `State`, kita dapat menemukan informasi seperti:

- `Status`: Status container saat ini.
- `Running`: Apakah container sedang berjalan.
- `Paused`: Apakah container sedang dalam kondisi paused.
- `Restarting`: Apakah container sedang restart.

### Mengambil Informasi Tertentu

[Tambahan]

Karena output `inspect` berbentuk JSON, kita dapat menggunakan Go template melalui opsi `--format` untuk mengambil field tertentu.

Contoh mengambil status container:

```bash
docker container inspect --format '{{.State.Status}}' webapp
```

Contoh output:

```text
running
```

Mengambil IP Address:

```bash
docker container inspect --format '{{.NetworkSettings.IPAddress}}' webapp
```

Mengambil container name:

```bash
docker container inspect --format '{{.Name}}' webapp
```

### Workflow

```text
Docker Container
       |
       v
docker container inspect
       |
       v
  JSON Metadata
       |
       +------------------+
       |                  |
       v                  v
 Container State     Network Settings
       |                  |
       v                  v
 Runtime Status       IP Address
```

[Transcript]

Instructor menjelaskan bahwa `docker container inspect` digunakan ketika kita membutuhkan informasi lebih detail daripada yang disediakan oleh `docker container ls`.

Informasi tersebut dapat berupa state, bind mounts, configuration data, dan network settings.

---

## 4. Monitor Resource Usage

[Documentation]

Ketika terdapat banyak container yang berjalan, mengidentifikasi container yang menggunakan resource terlalu besar bisa menjadi tantangan.

Docker menyediakan built-in command:

```bash
docker container stats
```

Command ini menampilkan penggunaan resource secara real-time untuk container yang berjalan.

### Resource yang Ditampilkan

| Metric | Description |
|---|---|
| CPU % | Persentase penggunaan CPU |
| MEM USAGE / LIMIT | Memory yang digunakan dibandingkan limit |
| MEM % | Persentase penggunaan memory |
| NET I/O | Network input dan output |
| BLOCK I/O | Block storage input dan output |

### Contoh Command

```bash
docker container stats
```

### Contoh Output

```text
CONTAINER ID   NAME    CPU %     MEM USAGE / LIMIT   MEM %   NET I/O      BLOCK I/O
59aa5eacd88c   webapp  50.00%    400KiB / 989.4MiB   0.04%   656B / 0B    0B / 0B
```

### Memahami Output

| Metric | Example | Explanation |
|---|---|---|
| CPU % | 50.00% | Penggunaan CPU container |
| MEM USAGE | 400KiB | Memory yang sedang digunakan |
| MEM LIMIT | 989.4MiB | Batas memory yang ditampilkan |
| MEM % | 0.04% | Persentase memory usage |
| NET I/O | 656B / 0B | Network received dan transmitted |
| BLOCK I/O | 0B / 0B | Block storage read dan write |

> [!NOTE]
> `docker container stats` berjalan secara terus-menerus dan memperbarui informasi resource secara real-time.

Untuk menghentikan tampilan metrics, tekan:

```text
Ctrl + C
```

### Monitoring Satu Container

[Tambahan]

Jika ingin memonitor satu container tertentu:

```bash
docker container stats webapp
```

### Workflow

```text
Running Containers
        |
        v
docker container stats
        |
        v
Resource Monitoring
        |
        +------------------+
        |                  |
        v                  v
    CPU Usage          Memory Usage
        |                  |
        v                  v
     NET I/O             BLOCK I/O
        |
        v
 Identify High Resource Usage
```

[Transcript]

Instructor menjelaskan bahwa ketika terdapat ratusan container, melakukan pemeriksaan satu per satu secara manual akan tidak efisien.

Docker menyediakan `docker container stats` untuk menampilkan penggunaan CPU, memory, network, dan disk I/O.

Dalam contoh video, salah satu container menggunakan sekitar 50% CPU.

Karena itu, instructor melanjutkan pemeriksaan untuk mencari process yang menyebabkan penggunaan CPU tinggi.

---

## 5. List Processes Inside a Container

[Documentation]

Setelah menemukan container yang menggunakan resource tinggi, langkah berikutnya adalah mengidentifikasi process yang berjalan di dalam container.

Docker menyediakan command:

```bash
docker container top <container_name>
```

Command ini menampilkan daftar process yang berjalan di dalam container.

Informasi yang ditampilkan mencakup:

- UID
- PID
- PPID
- CPU usage information
- STIME
- TTY
- TIME
- CMD

### Contoh Command

```bash
docker container top webapp
```

### Contoh Output

```text
UID     PID    PPID  C STIME TTY TIME     CMD
root    17001  16985 0 13:23 ?   00:00:00 stress
```

### Memahami Output

| Field | Description |
|---|---|
| UID | User ID yang menjalankan process |
| PID | Process ID |
| PPID | Parent Process ID |
| C | CPU utilization information |
| STIME | Process start time |
| TTY | Terminal associated with process |
| TIME | CPU time consumed |
| CMD | Command atau nama process |

### Memahami PID

Salah satu hal penting dari materi ini adalah PID yang ditampilkan oleh Docker merupakan process ID pada Docker Host.

Artinya, process yang berjalan di dalam container juga memiliki representasi process pada host kernel.

Contohnya:

```text
PID: 17001
CMD: stress
```

Process `stress` tersebut merupakan process yang berjalan di dalam container dan memiliki PID 17001 pada host.

[Transcript]

Instructor menjelaskan bahwa setelah menemukan container dengan penggunaan CPU sekitar 50%, kita dapat menggunakan `docker container top` untuk mencari process yang menyebabkan penggunaan resource tersebut.

Dalam contoh video, ditemukan process bernama `stress`.

Process tersebut memiliki PID 17001 pada Docker Host.

### Workflow Troubleshooting

```text
docker container stats
          |
          v
Identify High CPU Usage
          |
          v
docker container top
          |
          v
Identify Running Process
          |
          v
Analyze Process
```

---

## 6. Fetch and Stream Container Logs

[Documentation]

Container Logs digunakan untuk melihat output yang dihasilkan oleh aplikasi atau process di dalam container.

Docker menyediakan command:

```bash
docker container logs <container_name_or_ID>
```

Command tersebut menampilkan logs yang ditulis oleh container ke standard output dan standard error.

### Mengambil Logs

```bash
docker container logs webapp
```

### Mengikuti Logs Secara Real-Time

Jika kita ingin melihat logs yang dihasilkan secara langsung ketika aplikasi berjalan, gunakan flag `-f`.

```bash
docker container logs -f webapp
```

Flag:

- `-f`: Follow logs.

Untuk menghentikan streaming logs:

```text
Ctrl + C
```

### Membatasi Output Logs

[Documentation]

Jika container menghasilkan logs dalam jumlah besar, kita dapat membatasi output agar terminal tidak dipenuhi terlalu banyak informasi.

Dokumentasi menyebutkan opsi:

- `--since`
- `--tail`

Contoh:

Mengambil 20 baris terakhir:

```bash
docker container logs --tail 20 webapp
```

Mengambil logs sejak 10 menit terakhir:

```bash
docker container logs --since 10m webapp
```

Menggabungkan kedua opsi:

```bash
docker container logs --since 10m --tail 20 webapp
```

### Perbandingan Command

| Command | Function |
|---|---|
| `docker container logs webapp` | Menampilkan logs |
| `docker container logs -f webapp` | Mengikuti logs secara real-time |
| `docker container logs --tail 20 webapp` | Menampilkan 20 baris terakhir |
| `docker container logs --since 10m webapp` | Menampilkan logs sejak 10 menit terakhir |

### Workflow

```text
Application Process
        |
        v
Write to stdout / stderr
        |
        v
Docker Container Logs
        |
        v
docker container logs
        |
        v
Inspect Application Output
```

[Transcript]

Instructor menjelaskan bahwa setelah menemukan process yang menyebabkan penggunaan CPU tinggi, kita dapat memeriksa output yang dihasilkan process tersebut menggunakan `docker container logs`.

Flag `-f` digunakan untuk mengikuti logs secara langsung ketika aplikasi menghasilkan output baru.

### Production Relevance

Logs sangat penting untuk troubleshooting aplikasi.

Contohnya:

- Memeriksa error aplikasi.
- Melihat aktivitas aplikasi.
- Mengidentifikasi kegagalan startup.
- Memeriksa output process.
- Mengamati perubahan kondisi aplikasi.

> [!NOTE]
> `docker container logs` menampilkan output yang tersedia melalui logging mechanism container. Tidak semua aplikasi otomatis menulis seluruh application logs ke stdout atau stderr.

---

## 7. Stream Docker Events

[Documentation]

Docker Engine mencatat event yang terjadi pada resource Docker.

Event tersebut dapat berkaitan dengan:

- Container
- Network
- Volume
- Resource lifecycle

Untuk melihat event Docker, gunakan:

```bash
docker system events --since 60m
```

Command tersebut digunakan untuk mengambil event sejak 60 menit terakhir.

### Contoh Output

```text
2020-01-14T18:30:30Z network connect ... (container=68649c8b..., name=bridge)

2020-01-14T18:30:30Z container start ... (image=ubuntu, name=casethree)
```

### Memahami Output

| Component | Description |
|---|---|
| Timestamp | Waktu ketika event terjadi |
| Event Type | Jenis resource yang mengalami perubahan |
| Action | Aktivitas yang dilakukan |
| Attributes | Informasi tambahan tentang resource |

### Contoh Event

Beberapa aktivitas yang dapat menghasilkan Docker events:

- Container dibuat.
- Container dijalankan.
- Container dihentikan.
- Container dihapus.
- Network dihubungkan.
- Network diputuskan.

### Monitoring Events Secara Real-Time

[Tambahan]

Untuk melihat event yang terus masuk:

```bash
docker system events
```

Untuk mengambil event dalam periode tertentu:

```bash
docker system events --since 60m
```

Hentikan streaming dengan:

```text
Ctrl + C
```

### Workflow

```text
Docker Engine
      |
      v
Resource Activity
      |
      v
Docker Events
      |
      v
docker system events
      |
      v
Event Monitoring
```

[Transcript]

Instructor menjelaskan bahwa perubahan pada container dan network dicatat sebagai Docker events.

Contohnya, ketika sebuah container bernama `webapp` dijalankan, aktivitas tersebut dapat terlihat melalui Docker events.

Dengan command ini, kita dapat mengamati perubahan resource pada Docker Engine.

---

## 8. Complete Container Inspection Workflow

Bagian ini menggabungkan seluruh command yang dipelajari menjadi satu alur troubleshooting.

### Scenario

Sebuah aplikasi web berjalan di dalam container bernama `webapp`.

Tim monitoring menemukan bahwa penggunaan CPU container meningkat secara tidak normal.

Sebagai DevOps Engineer, kita harus mengidentifikasi penyebabnya.

### Step 1 — List Containers

```bash
docker container ls
```

Tujuan:

Mengidentifikasi container yang sedang berjalan.

### Step 2 — Inspect Container Details

```bash
docker container inspect webapp
```

Tujuan:

Memeriksa konfigurasi, state, network, dan informasi container lainnya.

### Step 3 — Monitor Resource Usage

```bash
docker container stats
```

Tujuan:

Mengidentifikasi container yang menggunakan CPU atau memory tinggi.

### Step 4 — Identify Processes

```bash
docker container top webapp
```

Tujuan:

Menemukan process yang berjalan di dalam container.

### Step 5 — Inspect Application Logs

```bash
docker container logs webapp
```

Tujuan:

Memeriksa output aplikasi dan mencari indikasi error.

### Step 6 — Follow Live Logs

```bash
docker container logs -f webapp
```

Tujuan:

Memantau output aplikasi secara langsung.

### Step 7 — Monitor Docker Events

```bash
docker system events --since 60m
```

Tujuan:

Memeriksa aktivitas dan perubahan resource Docker.

### Complete Workflow Diagram

```mermaid
flowchart TD
    A[Application Issue Reported] --> B[docker container ls]
    B --> C[docker container inspect]
    C --> D[docker container stats]
    D --> E{High Resource Usage?}
    E -->|Yes| F[docker container top]
    E -->|No| G[docker container logs]
    F --> G
    G --> H[docker container logs -f]
    H --> I[docker system events]
    I --> J[Analyze Findings]
```

---

## 9. Command Cheat Sheet

| Command | Purpose |
|---|---|
| `docker container ls` | Melihat container yang berjalan |
| `docker container ls -a` | Melihat seluruh container |
| `docker container ls --filter status=running` | Filter container berdasarkan status |
| `docker container inspect <container>` | Melihat detail metadata container |
| `docker container stats` | Monitoring resource secara real-time |
| `docker container stats <container>` | Monitoring satu container |
| `docker container top <container>` | Melihat process di dalam container |
| `docker container logs <container>` | Mengambil container logs |
| `docker container logs -f <container>` | Streaming logs |
| `docker container logs --tail 20 <container>` | Mengambil 20 baris terakhir |
| `docker container logs --since 10m <container>` | Mengambil logs sejak 10 menit terakhir |
| `docker system events --since 60m` | Melihat Docker events sejak 60 menit terakhir |

---

## 10. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Container tidak muncul di `docker container ls` | Container berhenti | Gunakan `docker container ls -a` |
| Inspect tidak menemukan container | Salah Container ID atau nama | Periksa nama dan ID container |
| Stats tidak menampilkan container | Container tidak sedang berjalan | Periksa status container |
| CPU usage tinggi | Ada process yang menggunakan CPU besar | Gunakan `docker container top` |
| Tidak menemukan application logs | Aplikasi tidak menulis ke stdout/stderr | Periksa konfigurasi logging aplikasi |
| Logs terlalu banyak | Output aplikasi sangat besar | Gunakan `--tail` atau `--since` |
| Tidak melihat Docker events | Tidak ada event pada periode yang dipilih | Periksa rentang waktu event |
| Process sulit diidentifikasi | Banyak process berjalan | Periksa output `docker container top` |

---

## 11. Production Relevance

Dalam lingkungan production, seorang DevOps Engineer atau Site Reliability Engineer harus mampu melakukan observability dan troubleshooting terhadap container.

Materi ini menjadi dasar untuk beberapa aktivitas operasional.

| Knowledge | Real-World Application |
|---|---|
| Container Listing | Mengidentifikasi workload yang berjalan |
| Container Inspect | Memeriksa konfigurasi dan runtime state |
| Container Stats | Mengidentifikasi resource bottleneck |
| Container Top | Menemukan process yang bermasalah |
| Container Logs | Menganalisis application errors |
| Docker Events | Mengamati perubahan resource Docker |

### Contoh Situasi Industri

Sebuah aplikasi mengalami peningkatan CPU usage.

Engineer dapat melakukan:

1. Memeriksa container menggunakan `docker container ls`.
2. Mengidentifikasi konfigurasi menggunakan `docker container inspect`.
3. Memantau resource menggunakan `docker container stats`.
4. Mengidentifikasi process menggunakan `docker container top`.
5. Memeriksa output aplikasi menggunakan `docker container logs`.
6. Mengamati perubahan resource melalui `docker system events`.

Dengan workflow tersebut, engineer dapat memperoleh informasi awal tanpa harus langsung menghentikan container.

### Hubungan dengan Observability

Materi ini juga menjadi fondasi sebelum mempelajari platform observability yang lebih kompleks.

Contohnya:

- Prometheus untuk metrics collection.
- Grafana untuk visualization.
- Elasticsearch untuk log storage.
- Kibana untuk log analysis.

> [!NOTE]
> Tools observability tersebut merupakan konteks tambahan dan tidak dibahas secara langsung dalam materi lesson ini.

---

## 12. Important Concepts to Remember

1. `docker container ls` digunakan untuk melihat container yang berjalan.
2. `docker container inspect` memberikan informasi detail dalam format JSON.
3. `docker container stats` digunakan untuk memonitor resource usage.
4. `docker container top` digunakan untuk melihat process di dalam container.
5. `docker container logs` digunakan untuk mengambil application logs.
6. Flag `-f` digunakan untuk mengikuti logs secara real-time.
7. Flag `--tail` dan `--since` membantu membatasi output logs.
8. `docker system events` digunakan untuk mengamati event pada Docker Engine.
9. `docker container stats` berjalan secara kontinu sampai dihentikan.
10. Kombinasi inspection commands membantu proses troubleshooting secara lebih sistematis.

---

## 13. Glossary

| Term | Explanation |
|---|---|
| Inspection | Proses memeriksa informasi dan kondisi container |
| Metadata | Informasi detail mengenai resource |
| JSON | Format data terstruktur |
| CPU Usage | Penggunaan CPU oleh process atau container |
| Memory Usage | Penggunaan memory |
| Network I/O | Aktivitas network input dan output |
| Block I/O | Aktivitas storage read dan write |
| Process | Program yang sedang berjalan |
| PID | Process ID |
| PPID | Parent Process ID |
| Application Logs | Output yang dihasilkan aplikasi |
| Docker Events | Catatan aktivitas resource Docker |
| Troubleshooting | Proses mencari penyebab masalah |
| Observability | Kemampuan memahami kondisi sistem melalui data telemetry |

---

## 14. Knowledge Check

Jawab pertanyaan berikut berdasarkan materi yang sudah dipelajari.

### Question 1

Apa perbedaan informasi yang ditampilkan oleh:

```bash
docker container ls
```

dan:

```bash
docker container inspect <container>
```

### Question 2

Apa fungsi `docker container stats` dan metric apa saja yang ditampilkan?

### Question 3

Jika sebuah container menggunakan CPU sekitar 50%, command apa yang dapat digunakan untuk mengidentifikasi process penyebabnya?

### Question 4

Apa perbedaan antara:

```bash
docker container logs webapp
```

dan:

```bash
docker container logs -f webapp
```

### Question 5

Apa fungsi `docker system events --since 60m` dan jenis aktivitas apa yang dapat diamati melalui command tersebut?

---

## 15. Technical Interview Questions

### Question 1

Sebuah container production mengalami CPU usage tinggi. Jelaskan langkah-langkah yang akan kamu lakukan untuk mengidentifikasi process penyebabnya menggunakan Docker CLI.

### Question 2

Apa perbedaan antara Docker Container Inspect dan Docker Container Stats? Dalam kondisi apa masing-masing command digunakan?

### Question 3

Sebuah aplikasi web mengalami error, tetapi container masih berjalan. Bagaimana kamu menggunakan Docker Logs dan Docker Events untuk membantu proses troubleshooting?

---

## 16. Mini Practice

Coba prediksi hasil dari skenario berikut.

### Scenario A — Inspect Container

```bash
docker container inspect webapp
```

Pertanyaan:

Informasi apa saja yang bisa kamu temukan dari output JSON?

### Scenario B — Resource Monitoring

```bash
docker container stats
```

Pertanyaan:

Jika CPU usage menunjukkan 80%, langkah apa yang akan kamu lakukan selanjutnya?

### Scenario C — Process Inspection

```bash
docker container top webapp
```

Pertanyaan:

Apa fungsi PID dan PPID pada output command tersebut?

### Scenario D — Log Monitoring

```bash
docker container logs -f webapp
```

Pertanyaan:

Bagaimana cara menghentikan streaming logs tanpa menghentikan container?

### Scenario E — Docker Events

```bash
docker system events --since 60m
```

Pertanyaan:

Apa jenis perubahan resource Docker yang dapat terlihat dari command tersebut?

---

## 17. Summary

Pada lesson ini, kita telah mempelajari berbagai command untuk melakukan inspection dan troubleshooting Docker Container.

| Command | Main Function |
|---|---|
| `docker container ls` | Melihat daftar container |
| `docker container inspect` | Memeriksa detail container |
| `docker container stats` | Monitoring resource usage |
| `docker container top` | Memeriksa process |
| `docker container logs` | Melihat application logs |
| `docker system events` | Memantau event Docker |

Konsep terpenting dari lesson ini adalah memahami bagaimana menggunakan Docker CLI untuk mengumpulkan informasi sebelum mengambil tindakan troubleshooting.

Dalam pekerjaan nyata, engineer tidak boleh langsung menghentikan container ketika menemukan masalah. Langkah pertama adalah mengumpulkan informasi, mengidentifikasi penyebab, dan menentukan tindakan berdasarkan hasil inspection.

---

## 18. References

### KodeKloud Documentation

- Inspecting a Container

### Docker Official Documentation

- Docker Inspect: https://docs.docker.com/reference/cli/docker/inspect/
- Docker Stats: https://docs.docker.com/reference/cli/docker/container/stats/
- Docker Top: https://docs.docker.com/reference/cli/docker/container/top/
- Docker Logs: https://docs.docker.com/reference/cli/docker/container/logs/
- Docker Events: https://docs.docker.com/reference/cli/docker/system/events/

### KodeKloud Lesson

- Inspecting a Container: https://learn.kodekloud.com/user/courses/docker-certified-associate-exam-course/module/871494af-49f8-42e9-95e9-cb0df80c2b21/lesson/292ab898-d1dd-4c2f-ae4f-cee3df59bf1c

---

**Learning Status:** Theory Completed / Knowledge Check Pending

**Next Step:** Jawab 5 pertanyaan Knowledge Check sebelum melanjutkan ke lesson berikutnya.