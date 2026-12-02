
# LFCS — Verify Integrity and Availability of Resources and Processes

## 1. Informasi Materi

| Detail | Keterangan |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Topic | Verify Integrity and Availability of Resources and Processes |
| Category | Linux System Administration |
| Level | Beginner – Intermediate |
| Focus | Resource Monitoring, Filesystem Integrity, Service Availability |

---

## 2. TL;DR

Sebagai Linux System Administrator, kita harus memastikan bahwa resource server dan service penting selalu tersedia dan bekerja dengan baik.

Ada lima area utama yang diperiksa:

1. **Disk Space** — memantau kapasitas penyimpanan.
2. **Memory (RAM)** — memeriksa penggunaan dan ketersediaan RAM.
3. **CPU Load** — memantau beban kerja processor.
4. **Filesystem Integrity** — memeriksa filesystem dari kemungkinan kerusakan.
5. **Process and Service Availability** — memastikan service penting berjalan.

Tools utama:

| Area | Command |
|---|---|
| Disk usage | `df`, `du` |
| Memory | `free` |
| CPU load | `uptime`, `lscpu` |
| Hardware information | `lspci` |
| XFS integrity | `xfs_repair` |
| ext4 integrity | `fsck.ext4` |
| Service dependencies | `systemctl list-dependencies` |
| Service status | `systemctl status` |
| Service logs | `journalctl` |

---

## 3. Learning Objectives

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Memeriksa kapasitas disk dan penggunaan direktori.
- Mengidentifikasi penggunaan RAM dan memory yang tersedia.
- Membaca CPU load average.
- Memahami pemeriksaan filesystem XFS dan ext4.
- Memastikan service penting berjalan.
- Mengidentifikasi service yang inactive.
- Melakukan troubleshooting menggunakan systemctl dan journalctl.

---

# 4. Core Concepts

## 4.1 Monitoring Disk Space

### A. Menggunakan df

**[Documentation]**

`df` merupakan singkatan dari Disk Free. Command ini digunakan untuk melihat kapasitas disk, jumlah yang telah digunakan, dan ruang yang masih tersedia.

Secara default, output ditampilkan dalam satuan 1-kilobyte blocks sehingga kurang mudah dibaca.

Command:

```bash
df
```

Untuk menampilkan ukuran dalam format yang lebih mudah dibaca:

```bash
df -h
```

Contoh output:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        9.8G  3.9G  5.4G  43% /
/dev/vda2        1.8G  251M  1.4G  16% /boot
tmpfs            2.0G  0.0G  2.0G   0% /dev/shm
```

Keterangan:

| Column | Fungsi |
|---|---|
| Filesystem | Nama filesystem atau perangkat |
| Size | Total kapasitas |
| Used | Kapasitas yang digunakan |
| Avail | Kapasitas yang tersedia |
| Use% | Persentase penggunaan |
| Mounted on | Lokasi filesystem dipasang |

### B. Memahami tmpfs

**[Documentation]**

Filesystem dengan nama `tmpfs` merupakan virtual filesystem yang berada di memory, bukan penyimpanan disk fisik.

Contoh:

```text
tmpfs  2.0G  0.0G  2.0G  0% /dev/shm
```

Dalam contoh materi, filesystem yang perlu diperhatikan sebagai penyimpanan sebenarnya adalah root filesystem (`/`) dan `/boot`.

### C. Menggunakan du

**[Documentation]**

`du` merupakan singkatan dari Disk Usage. Command ini digunakan untuk melihat penggunaan disk oleh direktori dan subdirektorinya.

Contoh:

```bash
du /usr/
```

Untuk menampilkan total penggunaan direktori saja:

```bash
du -sh /usr/
```

Keterangan:

- `-s` — summarize, hanya menampilkan total penggunaan direktori.
- `-h` — human-readable, menampilkan ukuran yang mudah dibaca.

Perbedaan penting:

| Command | Fungsi |
|---|---|
| `df -h` | Memeriksa penggunaan filesystem |
| `du -sh /directory` | Memeriksa total penggunaan direktori |

**Contoh penggunaan di dunia kerja:**

Ketika server mengalami masalah karena kapasitas disk hampir penuh:

```bash
df -h
du -sh /var/log/
du -sh /var/lib/
```

Dengan begitu, administrator dapat mengetahui filesystem yang penuh dan direktori yang menggunakan banyak ruang.

---

## 4.2 Monitoring Memory dengan free

**[Documentation]**

RAM merupakan resource penting yang digunakan oleh aplikasi dan proses Linux.

Command:

```bash
free
```

Untuk menampilkan ukuran yang lebih mudah dibaca:

```bash
free -h
```

Contoh output:

```text
               total   used   free  shared  buff/cache  available
Mem:           3.6Gi  1.0Gi  1.5Gi   15Mi      1.1Gi       2.4Gi
Swap:          2.0Gi     0B  2.0Gi
```

### Memahami kolom free dan available

Ini merupakan konsep penting.

| Column | Penjelasan |
|---|---|
| total | Total memory |
| used | Memory yang sedang digunakan |
| free | Memory yang benar-benar tidak digunakan |
| shared | Memory yang digunakan bersama |
| buff/cache | Memory untuk buffer dan cache |
| available | Perkiraan memory yang masih dapat digunakan aplikasi |

**[Transcript]**

Jangan hanya melihat kolom `free` untuk menentukan apakah RAM server hampir habis.

Kolom `available` lebih berguna untuk memperkirakan berapa banyak memory yang masih dapat digunakan aplikasi.

Mengapa?

Linux menggunakan sebagian RAM untuk caching agar akses file lebih cepat. Memory cache tersebut dapat dilepaskan ketika aplikasi membutuhkan memory.

Contoh:

Jika sebuah file berukuran 1 GB dibaca, Linux dapat menyimpan datanya sementara di RAM. Ketika aplikasi membutuhkan memory, sebagian cache tersebut dapat dilepaskan.

**Praktik monitoring:**

```bash
free -h
```

Perhatikan:

- Total RAM.
- Memory yang digunakan.
- Available memory.
- Penggunaan Swap.

---

## 4.3 Monitoring CPU Load dengan uptime

**[Documentation]**

Command `uptime` menampilkan informasi waktu sistem aktif, jumlah user yang login, dan load average.

Command:

```bash
uptime
```

Contoh:

```text
17:24:55 up 32 min, 1 user, load average: 0.05, 0.05, 0.01
```

Tiga angka setelah `load average` menunjukkan rata-rata system load selama:

| Angka | Periode |
|---|---|
| Pertama | 1 menit |
| Kedua | 5 menit |
| Ketiga | 15 menit |

### Memahami Load Average

**[Transcript]**

Load average sebesar `1.0` pada periode satu menit menunjukkan rata-rata beban setara dengan satu CPU core yang sepenuhnya sibuk atau satu unit pekerjaan yang membutuhkan waktu CPU.

Pada sistem multi-core, jumlah core perlu diperhitungkan ketika membaca load average.

Contoh:

Misalnya server mempunyai 8 CPU cores.

Jika load average menunjukkan:

```text
6.0, 2.0, 1.0
```

Artinya:

- Dalam 1 menit terakhir, rata-rata load setara dengan 6 core.
- Dalam 5 menit terakhir, rata-rata load setara dengan 2 core.
- Dalam 15 menit terakhir, rata-rata load setara dengan 1 core.

Ini dapat menunjukkan bahwa beban meningkat baru-baru ini.

Jika load average terus-menerus lebih tinggi daripada jumlah CPU cores, beberapa proses mungkin harus menunggu waktu CPU.

Kondisi tersebut dapat menjadi indikasi bahwa server membutuhkan optimasi atau peningkatan kapasitas.

### Memeriksa CPU dan Hardware

Untuk melihat detail CPU:

```bash
lscpu
```

Untuk melihat informasi perangkat PCI:

```bash
lspci
```

**Catatan:** Load average bukan persentase CPU utilization secara langsung. Gunakan konteks jumlah CPU cores ketika menganalisis nilainya.

---

## 4.4 Filesystem Integrity

Filesystem menyimpan dan mengatur data pada perangkat penyimpanan.

Filesystem dapat mengalami error atau kerusakan sehingga perlu dilakukan pemeriksaan.

**[Documentation]**

Sebelum melakukan filesystem check, pastikan filesystem dalam keadaan unmounted.

Jenis filesystem yang dibahas:

| Operating System Family | Filesystem yang umum digunakan dalam materi |
|---|---|
| Red Hat family | XFS |
| Ubuntu family | ext4 |

Pilihan filesystem dapat berbeda tergantung konfigurasi sistem.

### A. Memeriksa XFS dengan xfs_repair

Command:

```bash
sudo xfs_repair -v /dev/vdb1
```

Keterangan:

- `xfs_repair` — utility untuk memeriksa dan memperbaiki filesystem XFS.
- `-v` — verbose, menampilkan informasi proses secara lebih detail.
- `/dev/vdb1` — contoh perangkat atau partisi yang diperiksa.

Nama perangkat dapat berbeda, misalnya:

```text
/dev/vda2
/dev/sdc3
/dev/vdb1
```

Contoh tahapan output XFS repair:

1. Memeriksa superblock.
2. Memeriksa internal log.
3. Memeriksa allocation groups.
4. Memeriksa duplicate blocks.
5. Membangun kembali metadata tertentu.
6. Memeriksa konektivitas inode.
7. Menyelesaikan pemeriksaan.

### B. Memeriksa ext4 dengan fsck.ext4

Command:

```bash
sudo fsck.ext4 -v -f -p /dev/vdb2
```

Keterangan:

| Option | Fungsi |
|---|---|
| `-v` | Menampilkan proses secara detail |
| `-f` | Memaksa pemeriksaan meskipun filesystem dianggap sehat |
| `-p` | Preen mode, memperbaiki masalah sederhana secara otomatis |

**[Transcript]**

Option `-p` membantu mengurangi kebutuhan administrator untuk menjawab banyak pertanyaan perbaikan secara manual.

Namun, apabila ditemukan masalah serius, utility masih dapat meminta keputusan administrator.

### Hal penting

Jangan menjalankan filesystem repair secara sembarangan pada filesystem yang sedang digunakan atau masih mounted.

Dalam production, identifikasi perangkat dan mount point terlebih dahulu. Pastikan ada backup dan maintenance plan sebelum melakukan perbaikan.

---

## 4.5 Memverifikasi Processes dan Services

Linux menggunakan systemd untuk mengelola banyak service dan system units.

Service yang penting harus dipastikan berjalan sesuai kebutuhan sistem.

### A. Melihat Dependency Tree

Command:

```bash
systemctl list-dependencies
```

Command ini menampilkan hubungan dependency antar-systemd units dalam bentuk tree.

Contoh:

```text
default.target
└─ multi-user.target
   ├─ ssh.service
   ├─ cron.service
   └─ atd.service
```

Dalam output pada materi:

- Lingkaran hijau menunjukkan unit aktif.
- Lingkaran putih menunjukkan unit tidak aktif.

Tidak semua service inactive berarti bermasalah. Beberapa service hanya berjalan sementara saat boot atau ketika dibutuhkan.

Namun, service yang memang harus selalu aktif perlu diperhatikan.

Contoh service penting:

| Service | Fungsi |
|---|---|
| `ssh.service` | Mengelola SSH daemon |
| `cron.service` | Menjalankan scheduled cron jobs |
| `atd.service` | Menjalankan scheduled one-time jobs |

Jika SSH service tidak aktif, administrator mungkin tidak dapat melakukan remote administration melalui SSH.

Jika cron atau atd tidak aktif, scheduled jobs yang dikelola service tersebut tidak dapat berjalan sebagaimana mestinya.

### B. Simulasi Service Bermasalah

**[Documentation]**

Materi memberikan contoh menghentikan daemon `atd` untuk mensimulasikan masalah.

```bash
sudo pkill atd
```

Kemudian periksa dependency:

```bash
systemctl list-dependencies
```

Periksa status service:

```bash
systemctl status atd.service
```

Contoh informasi yang dapat ditemukan:

```text
atd.service - Deferred execution scheduler
Loaded: loaded
Active: inactive (dead)
```

Informasi tersebut menunjukkan bahwa service sedang tidak aktif.

### C. Menjalankan Kembali Service

Jika service memang harus aktif dan penyebab masalah sudah ditangani:

```bash
sudo systemctl start atd.service
```

Kemudian verifikasi:

```bash
systemctl status atd.service
```

### D. Memeriksa Service Logs

Jika informasi pada `systemctl status` belum cukup untuk menemukan penyebab masalah:

```bash
journalctl -u atd.service
```

Command tersebut menampilkan log yang berkaitan dengan service `atd`.

**[Transcript]**

Alur troubleshooting yang dibahas:

1. Periksa dependency service.
2. Periksa status service.
3. Identifikasi apakah service inactive atau failed.
4. Periksa informasi log.
5. Perbaiki penyebab masalah.
6. Jalankan kembali service.
7. Verifikasi status setelah perbaikan.

---

# 5. Operational Workflow

Berikut contoh urutan pemeriksaan resource dan service pada Linux server.

## Step 1 — Periksa Disk

```bash
df -h
du -sh /var/log/
```

Tujuan:
- Mengetahui kapasitas filesystem.
- Menemukan direktori yang menggunakan banyak disk.

## Step 2 — Periksa Memory

```bash
free -h
```

Tujuan:
- Mengetahui total RAM.
- Melihat memory available.
- Memantau Swap.

## Step 3 — Periksa CPU Load

```bash
uptime
lscpu
```

Tujuan:
- Melihat load average.
- Mengetahui jumlah dan detail CPU.

## Step 4 — Periksa Filesystem

Identifikasi filesystem dan perangkat terlebih dahulu.

Pemeriksaan XFS:

```bash
sudo xfs_repair -v /dev/DEVICE
```

Pemeriksaan ext4:

```bash
sudo fsck.ext4 -v -f -p /dev/DEVICE
```

**Penting:** Contoh `/dev/DEVICE` bukan nama perangkat yang dapat langsung digunakan. Ganti dengan perangkat yang benar setelah identifikasi dan pastikan filesystem sudah unmounted.

## Step 5 — Periksa Service

```bash
systemctl list-dependencies
systemctl status ssh.service
systemctl status cron.service
systemctl status atd.service
```

Jika diperlukan, periksa log:

```bash
journalctl -u atd.service
```

---

# 6. Practical DevOps / Cloud / SRE Relevance

Materi ini sangat relevan dalam pekerjaan System Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

| Kondisi Production | Pemeriksaan |
|---|---|
| Server disk hampir penuh | `df -h`, `du -sh` |
| Aplikasi mengalami memory pressure | `free -h` |
| Server mengalami beban tinggi | `uptime`, `lscpu` |
| Filesystem mengalami error | `xfs_repair`, `fsck.ext4` |
| SSH tidak dapat diakses | `systemctl status ssh` |
| Scheduled job tidak berjalan | `systemctl status cron` |
| At job tidak berjalan | `systemctl status atd` |
| Service gagal dijalankan | `systemctl status`, `journalctl` |

### Contoh skenario kerja

**Scenario 1 — Disk Usage Critical**

Aplikasi database tidak dapat menyimpan data karena disk hampir penuh.

Tindakan awal:

```bash
df -h
du -sh /var/log/
```

**Scenario 2 — High System Load**

Server terasa lambat dan aplikasi merespons dengan lambat.

Tindakan awal:

```bash
uptime
lscpu
```

**Scenario 3 — Scheduled Job Tidak Berjalan**

Backup yang dijadwalkan menggunakan `at` tidak dijalankan.

Tindakan awal:

```bash
systemctl status atd.service
journalctl -u atd.service
```

**Scenario 4 — SSH Service Tidak Aktif**

Administrator tidak dapat mengakses server melalui SSH.

Tindakan awal:

```bash
systemctl status ssh.service
journalctl -u ssh.service
```

---

# 7. Troubleshooting Reference

| Masalah | Pemeriksaan | Tindakan Berikutnya |
|---|---|---|
| Disk hampir penuh | `df -h` | Cari direktori besar dengan `du` |
| RAM terlihat banyak digunakan | `free -h` | Periksa kolom `available` |
| CPU load tinggi | `uptime` | Bandingkan load dengan jumlah CPU |
| XFS mengalami masalah | Identifikasi filesystem | Pastikan unmounted sebelum repair |
| ext4 mengalami masalah | Identifikasi filesystem | Pastikan unmounted sebelum fsck |
| Service inactive | `systemctl status` | Periksa penyebab dan log |
| Service gagal berjalan | `journalctl -u SERVICE` | Analisis error sebelum restart |

---

# 8. Important Commands Cheat Sheet

| Command | Kegunaan |
|---|---|
| `df` | Melihat disk usage |
| `df -h` | Disk usage human-readable |
| `du /usr/` | Melihat penggunaan direktori dan subdirektori |
| `du -sh /usr/` | Melihat total penggunaan direktori |
| `free -h` | Melihat RAM dan Swap |
| `uptime` | Melihat uptime dan load average |
| `lscpu` | Melihat informasi CPU |
| `lspci` | Melihat informasi perangkat PCI |
| `xfs_repair -v` | Memeriksa dan memperbaiki XFS |
| `fsck.ext4 -v -f -p` | Memeriksa dan memperbaiki ext4 |
| `systemctl list-dependencies` | Melihat dependency units |
| `systemctl status` | Melihat status service |
| `systemctl start` | Menjalankan service |
| `journalctl -u` | Melihat log service |
| `pkill atd` | Menghentikan proses atd berdasarkan nama |

---

# 9. Important Notes

1. `df -h` digunakan untuk melihat penggunaan filesystem, sedangkan `du -sh` digunakan untuk melihat penggunaan direktori.
2. Kolom `available` pada `free -h` lebih relevan untuk memperkirakan memory yang masih dapat digunakan aplikasi daripada hanya melihat kolom `free`.
3. Load average menunjukkan beban sistem dalam periode 1, 5, dan 15 menit.
4. Load average harus dibaca dengan mempertimbangkan jumlah CPU cores.
5. Filesystem harus dalam keadaan unmounted sebelum filesystem check sesuai prosedur yang dibahas.
6. XFS menggunakan `xfs_repair`, sedangkan ext4 menggunakan `fsck.ext4`.
7. Tidak semua service inactive merupakan masalah. Perhatikan fungsi service tersebut.
8. `systemctl status` dan `journalctl` membantu proses troubleshooting service.

---

# 10. Knowledge Check

Coba jawab pertanyaan berikut tanpa melihat kembali materi.

### Question 1
Command apa yang digunakan untuk melihat kapasitas disk dalam format human-readable?

### Question 2
Apa perbedaan fungsi `df -h` dan `du -sh`?

### Question 3
Pada output `free -h`, kolom mana yang lebih tepat untuk memperkirakan memory yang masih dapat digunakan aplikasi?

### Question 4
Apa arti tiga angka pada load average dari command `uptime`?

### Question 5
Jika server memiliki 8 CPU cores dan load average satu menit menunjukkan 10.0, apa yang perlu diperhatikan?

### Question 6
Apa utility yang digunakan untuk memeriksa filesystem XFS?

### Question 7
Apa fungsi option `-p` pada `fsck.ext4`?

### Question 8
Mengapa filesystem perlu di-unmount sebelum pemeriksaan integritas?

### Question 9
Command apa yang digunakan untuk memeriksa status `atd.service`?

### Question 10
Jika status service tidak memberikan informasi yang cukup, command apa yang dapat digunakan untuk memeriksa log?

---

# 11. Self-Study Checklist

- [ ] Memahami fungsi `df`.
- [ ] Memahami fungsi `du`.
- [ ] Dapat membaca output `df -h`.
- [ ] Memahami kolom `free` dan `available`.
- [ ] Memahami load average.
- [ ] Dapat memeriksa informasi CPU.
- [ ] Memahami perbedaan XFS dan ext4.
- [ ] Memahami fungsi `xfs_repair`.
- [ ] Memahami fungsi `fsck.ext4`.
- [ ] Dapat memeriksa systemd dependencies.
- [ ] Dapat memeriksa status service.
- [ ] Dapat membaca service logs menggunakan `journalctl`.

---

# 12. Planned Hands-on Lab

Setelah menyelesaikan pembelajaran teori, kita akan membuat hands-on lab dengan skenario:

**Linux Server Resource and Service Health Check**

Rencana praktik:

1. Inspect disk usage.
2. Analyze directory disk usage.
3. Inspect RAM and Swap.
4. Analyze CPU load average.
5. Inspect CPU and hardware information.
6. Identify filesystem types and mount points.
7. Understand safe filesystem integrity checks.
8. Inspect systemd dependencies.
9. Simulate an inactive service.
10. Troubleshoot service using systemctl.
11. Investigate service logs using journalctl.
12. Perform negative testing and verification.

Lab akan menggunakan perintah yang aman untuk environment latihan. Pemeriksaan atau perbaikan filesystem yang berisiko tidak akan dilakukan pada perangkat sistem aktif.

---

# 13. Completion Status

**Current Status:** Theory — Ready to Study

**Next Step:** Hands-on Lab

README GitHub belum dibuat. Dokumentasi project akan disusun setelah praktik lab selesai dan hasil verifikasi aktual sudah tersedia.

---

# 14. Source Notes

- [Documentation] KodeKloud — Verify Integrity and Availability of Resources and Processes.
- [Transcript] KodeKloud lesson video transcript.
- [Tambahan] Penjelasan operasional dan contoh troubleshooting untuk menghubungkan materi dengan pekerjaan Linux System Administration, DevOps, Cloud, dan SRE.
