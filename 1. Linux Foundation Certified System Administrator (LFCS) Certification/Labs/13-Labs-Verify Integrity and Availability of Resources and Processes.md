
# LFCS Hands-on Lab
# Verify Integrity and Availability of Resources and Processes

## 1. Lab Information

| Detail | Description |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Module | Verify Integrity and Availability of Resources and Processes |
| Category | Linux System Administration |
| Level | Beginner – Intermediate |
| Environment | Ubuntu Linux / KodeKloud Playground |
| Estimated Duration | 90–120 minutes |
| Lab Type | Hands-on, Troubleshooting, Verification |
| Main Focus | Resource Monitoring, Filesystem Integrity, Service Availability |

---

## 2. Lab Scenario

Kamu bekerja sebagai Junior Linux System Administrator di sebuah perusahaan yang menjalankan aplikasi pada Linux server.

Tim aplikasi melaporkan bahwa server terkadang lambat dan beberapa scheduled tasks tidak berjalan sesuai jadwal.

Sebagai administrator, kamu diminta melakukan pemeriksaan kesehatan server.

Tugasmu adalah:

1. Memeriksa kapasitas disk.
2. Mengidentifikasi penggunaan direktori.
3. Memeriksa RAM dan Swap.
4. Menganalisis CPU load average.
5. Mengidentifikasi informasi CPU dan hardware.
6. Memeriksa filesystem dan mount points.
7. Memahami prosedur pemeriksaan filesystem integrity.
8. Memastikan service penting berjalan.
9. Melakukan simulasi service failure.
10. Melakukan troubleshooting menggunakan systemctl dan journalctl.

**Important:** Lab ini berfokus pada pemeriksaan dan troubleshooting yang aman. Kita tidak akan melakukan filesystem repair pada partisi sistem yang sedang digunakan.

---

## 3. Lab Objectives

Setelah menyelesaikan lab, kamu harus mampu:

- Menggunakan `df` untuk memeriksa disk capacity.
- Menggunakan `du` untuk mengidentifikasi penggunaan direktori.
- Membaca output `free -h`.
- Menganalisis `load average`.
- Menggunakan `lscpu` dan `lspci`.
- Mengidentifikasi filesystem dan mount points.
- Memahami penggunaan `xfs_repair` dan `fsck.ext4`.
- Memeriksa systemd dependencies.
- Mengidentifikasi service inactive.
- Menjalankan kembali service yang dihentikan.
- Menggunakan `journalctl` untuk troubleshooting.

---

## 4. Lab Architecture

```text
                  Linux Server
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Disk Usage    Memory       CPU Load
          |            |            |
       df -h        free -h       uptime
       du -sh                     lscpu
          |
          v
   Filesystem Inspection
          |
    +-----+------+
    |            |
    v            v
   XFS          ext4
    |            |
xfs_repair   fsck.ext4
          |
          v
   Service Availability
          |
    +-----+------+
    |            |
    v            v
 systemctl    journalctl
    |
    v
 Service Recovery
```

---

## 5. Prerequisites

Sebelum memulai, pastikan:

- Memiliki akses terminal Linux.
- Memiliki akun dengan akses sudo.
- Menggunakan Ubuntu atau Linux environment yang mendukung systemd.
- Memiliki koneksi terminal yang stabil.

Periksa apakah command tersedia:

```bash
which df
which du
which free
which uptime
which systemctl
which journalctl
```

Jika environment menggunakan systemd, kita dapat melanjutkan pemeriksaan service.

**Catatan:** Beberapa KodeKloud Playground memiliki keterbatasan terhadap systemd, service, hardware information, atau privilege. Jika suatu command tidak tersedia, jangan langsung menganggap sistem rusak.

---

# TASK 1 — Initial Server Inspection

## Objective

Mengidentifikasi kondisi awal Linux server sebelum melakukan health check.

## Step 1 — Periksa user

```bash
whoami
```

## Step 2 — Periksa hostname

```bash
hostname
```

## Step 3 — Periksa waktu sistem

```bash
date
```

## Step 4 — Periksa operating system

```bash
cat /etc/os-release
```

## Step 5 — Periksa kernel

```bash
uname -r
```

## Verification

Pastikan kamu mendapatkan informasi:

- Current user.
- Hostname.
- System date.
- Linux distribution.
- Kernel version.

## Expected Output

Contoh:

```text
root
kodekloud
Wed Dec  2 10:00:00 UTC 2026
PRETTY_NAME="Ubuntu 24.04 LTS"
6.x.x
```

Output aktual dapat berbeda.

## Checkpoint

- [ ] User berhasil diidentifikasi.
- [ ] Hostname berhasil diperiksa.
- [ ] OS berhasil diidentifikasi.
- [ ] Kernel version berhasil diperiksa.

---

# TASK 2 — Inspect Disk Capacity with df

## Objective

Memeriksa kapasitas filesystem dan mengidentifikasi disk yang memiliki penggunaan tinggi.

## Step 1 — Periksa disk usage

```bash
df
```

Amati output dalam satuan blocks.

## Step 2 — Gunakan human-readable format

```bash
df -h
```

## Step 3 — Periksa filesystem tertentu

```bash
df -h /
```

## Step 4 — Periksa inode usage

```bash
df -i
```

Perintah ini merupakan pemeriksaan tambahan untuk melihat penggunaan inode.

## Verification

Identifikasi:

- Filesystem.
- Total size.
- Used space.
- Available space.
- Use percentage.
- Mount point.

## Expected Output

Contoh:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G  8.0G   11G  43% /
```

Angka aktual akan mengikuti environment.

## Analysis Questions

1. Filesystem mana yang digunakan sebagai root filesystem?
2. Berapa kapasitas total filesystem tersebut?
3. Berapa persentase penggunaan disk?
4. Apakah ada filesystem yang mendekati kapasitas penuh?

## Checkpoint

- [ ] Memahami output `df`.
- [ ] Berhasil menggunakan `df -h`.
- [ ] Berhasil memeriksa root filesystem.
- [ ] Memahami perbedaan disk usage dan inode usage.

---

# TASK 3 — Analyze Directory Usage with du

## Objective

Mengidentifikasi direktori yang menggunakan kapasitas disk paling besar.

## Step 1 — Periksa penggunaan direktori /var

```bash
sudo du -sh /var
```

## Step 2 — Periksa penggunaan direktori /var/log

```bash
sudo du -sh /var/log
```

## Step 3 — Periksa penggunaan direktori /var/cache

```bash
sudo du -sh /var/cache
```

## Step 4 — Lihat penggunaan direktori tingkat pertama

```bash
sudo du -h --max-depth=1 /var
```

Jika opsi tersebut tidak didukung, gunakan:

```bash
sudo du -h -d 1 /var
```

## Verification

Bandingkan ukuran direktori:

- `/var`
- `/var/log`
- `/var/cache`

Tentukan direktori yang menggunakan ruang paling besar.

## Expected Output

Contoh:

```text
120M    /var/log
350M    /var/cache
800M    /var
```

Output aktual berbeda pada setiap server.

## Analysis Questions

1. Apa perbedaan `df -h` dan `du -sh`?
2. Mengapa direktori `/var/log` perlu diperiksa?
3. Apakah direktori terbesar selalu berarti terjadi masalah?

## Checkpoint

- [ ] Berhasil menggunakan `du -sh`.
- [ ] Berhasil memeriksa subdirektori.
- [ ] Memahami perbedaan `df` dan `du`.

---

# TASK 4 — Inspect Memory and Swap

## Objective

Memeriksa penggunaan RAM dan Swap pada Linux server.

## Step 1 — Periksa memory

```bash
free
```

## Step 2 — Gunakan human-readable format

```bash
free -h
```

## Step 3 — Periksa memory dalam satuan MB

```bash
free -m
```

## Step 4 — Periksa Swap

Perhatikan bagian Swap pada output:

```bash
free -h
```

## Verification

Identifikasi:

- Total memory.
- Used memory.
- Free memory.
- Shared memory.
- Buff/cache.
- Available memory.
- Swap usage.

## Expected Output

Contoh:

```text
               total   used   free  shared  buff/cache  available
Mem:           3.6Gi  1.0Gi  1.5Gi   15Mi      1.1Gi       2.4Gi
Swap:          2.0Gi     0B  2.0Gi
```

## Analysis Questions

1. Mengapa kolom `available` lebih berguna daripada hanya melihat `free`?
2. Apa fungsi buff/cache?
3. Apa yang terjadi jika aplikasi membutuhkan memory yang sebelumnya digunakan sebagai cache?
4. Apakah penggunaan Swap selalu berarti server mengalami masalah?

## Checkpoint

- [ ] Berhasil menjalankan `free -h`.
- [ ] Memahami available memory.
- [ ] Memahami Swap.
- [ ] Dapat membaca output memory.

---

# TASK 5 — Analyze CPU Load Average

## Objective

Memeriksa beban sistem menggunakan uptime.

## Step 1 — Periksa uptime

```bash
uptime
```

## Step 2 — Periksa informasi CPU

```bash
lscpu
```

## Step 3 — Periksa jumlah CPU

```bash
nproc
```

## Step 4 — Periksa hardware PCI

```bash
lspci
```

Jika command tidak tersedia, catat hasilnya dan jangan menginstal paket tanpa kebutuhan.

## Verification

Identifikasi:

- CPU architecture.
- CPU model.
- CPU cores.
- Number of processing units.
- Load average 1, 5, dan 15 menit.

## Expected Output

Contoh:

```text
Architecture:        x86_64
CPU(s):              2
```

Contoh uptime:

```text
load average: 0.05, 0.05, 0.01
```

## Analysis Questions

1. Apa arti angka pertama pada load average?
2. Apa arti angka kedua?
3. Apa arti angka ketiga?
4. Jika server mempunyai 4 CPU cores dan load average terus-menerus berada di angka 8, apa yang perlu diinvestigasi?
5. Mengapa load average tidak sama dengan persentase CPU utilization?

## Checkpoint

- [ ] Berhasil menjalankan `uptime`.
- [ ] Berhasil menjalankan `lscpu`.
- [ ] Mengetahui jumlah CPU.
- [ ] Memahami load average.

---

# TASK 6 — Inspect Filesystem and Mount Points

## Objective

Mengidentifikasi jenis filesystem dan perangkat penyimpanan yang digunakan server.

## Step 1 — Periksa block devices

```bash
lsblk
```

## Step 2 — Periksa filesystem types

```bash
lsblk -f
```

## Step 3 — Periksa mounted filesystems

```bash
findmnt
```

## Step 4 — Periksa filesystem root

```bash
findmnt /
```

## Step 5 — Periksa filesystem information

```bash
df -Th
```

## Verification

Identifikasi:

- Nama block device.
- Partition.
- Filesystem type.
- Mount point.
- Ukuran filesystem.

## Expected Output

Contoh:

```text
NAME   FSTYPE  SIZE MOUNTPOINTS
vda            20G
├─vda1 ext4     1G /boot
└─vda2 ext4    19G /
```

Output aktual dapat berbeda.

## Important Safety Note

Pada task ini kita hanya melakukan inspeksi.

Jangan menjalankan:

```bash
sudo umount /
```

Jangan menjalankan filesystem repair pada root filesystem atau partisi yang sedang digunakan.

## Checkpoint

- [ ] Berhasil menjalankan `lsblk`.
- [ ] Mengetahui filesystem type.
- [ ] Berhasil menjalankan `findmnt`.
- [ ] Memahami mount point.

---

# TASK 7 — Understand Filesystem Integrity Checks

## Objective

Memahami utility pemeriksaan filesystem XFS dan ext4 serta prosedur aman sebelum melakukan repair.

## Step 1 — Periksa utility XFS

```bash
which xfs_repair
```

## Step 2 — Periksa utility ext4

```bash
which fsck.ext4
```

## Step 3 — Periksa manual XFS

```bash
man xfs_repair
```

Keluar dari manual menggunakan:

```text
q
```

## Step 4 — Periksa manual fsck

```bash
man fsck.ext4
```

Jika manual tidak tersedia, gunakan:

```bash
fsck.ext4 -h
```

## Step 5 — Identifikasi filesystem

```bash
lsblk -f
findmnt
```

## Important Concepts

### XFS

Utility:

```bash
xfs_repair
```

Contoh dari materi:

```bash
sudo xfs_repair -v /dev/vdb1
```

### ext4

Utility:

```bash
fsck.ext4
```

Contoh dari materi:

```bash
sudo fsck.ext4 -v -f -p /dev/vdb2
```

Option:

| Option | Fungsi |
|---|---|
| -v | Verbose |
| -f | Force filesystem check |
| -p | Preen mode |

**JANGAN MENJALANKAN CONTOH COMMAND REPAIR DI ATAS PADA PERANGKAT AKTUAL LAB.**

Nama `/dev/vdb1` dan `/dev/vdb2` hanya contoh dari materi, bukan jaminan perangkat tersebut tersedia atau aman diperiksa.

Filesystem harus dipastikan unmounted sebelum pemeriksaan sesuai prosedur utility dan filesystem yang digunakan.

## Verification

Kamu harus dapat menjelaskan:

1. Perbedaan XFS dan ext4.
2. Fungsi `xfs_repair`.
3. Fungsi `fsck.ext4`.
4. Fungsi option `-p`.
5. Mengapa filesystem perlu di-unmount sebelum pemeriksaan.

## Checkpoint

- [ ] Memahami utility XFS.
- [ ] Memahami utility ext4.
- [ ] Mengetahui option fsck.
- [ ] Memahami prosedur keselamatan filesystem.

---

# TASK 8 — Inspect Systemd Dependencies

## Objective

Melihat hubungan dependency antar-systemd units dan memeriksa service penting.

## Step 1 — Periksa systemd dependencies

```bash
systemctl list-dependencies
```

## Step 2 — Periksa service SSH

```bash
systemctl status ssh.service
```

Jika tidak ditemukan, coba:

```bash
systemctl status sshd.service
```

## Step 3 — Periksa cron

```bash
systemctl status cron.service
```

Jika menggunakan distribusi yang berbeda, nama service mungkin berbeda.

## Step 4 — Periksa atd

```bash
systemctl status atd.service
```

## Verification

Catat status setiap service:

| Service | Status |
|---|---|
| SSH | Active / Inactive / Not Found |
| Cron | Active / Inactive / Not Found |
| At | Active / Inactive / Not Found |

## Expected Output

Contoh:

```text
Active: active (running)
```

atau:

```text
Active: inactive (dead)
```

Tidak semua service harus tersedia di setiap environment.

## Analysis Questions

1. Apa fungsi systemd?
2. Apa yang ditampilkan `systemctl list-dependencies`?
3. Mengapa SSH penting untuk remote administration?
4. Apa dampaknya jika cron tidak berjalan?
5. Apa dampaknya jika atd tidak berjalan?

## Checkpoint

- [ ] Berhasil menjalankan systemctl list-dependencies.
- [ ] Memeriksa SSH.
- [ ] Memeriksa cron.
- [ ] Memeriksa atd.

---

# TASK 9 — Simulate Service Failure

## Objective

Melakukan simulasi service failure dengan menghentikan `atd.service`, kemudian mengidentifikasi masalah tersebut.

**Prerequisite:** Jalankan task ini hanya jika `atd.service` tersedia dan sedang aktif. Jangan lakukan jika service tersebut tidak tersedia atau environment tidak mengizinkan pengelolaan service.

## Step 1 — Pastikan kondisi awal

```bash
systemctl status atd.service
```

Pastikan service awalnya aktif.

## Step 2 — Simpan informasi status awal

```bash
systemctl is-active atd.service
systemctl is-enabled atd.service
```

## Step 3 — Hentikan service

```bash
sudo systemctl stop atd.service
```

## Step 4 — Periksa kembali status

```bash
systemctl status atd.service
```

## Step 5 — Periksa active state

```bash
systemctl is-active atd.service
```

## Expected Output

Contoh:

```text
inactive
```

## Step 6 — Periksa dependency

```bash
systemctl list-dependencies
```

Perhatikan status `atd.service`.

## Analysis

Kondisi ini menunjukkan bahwa service yang sebelumnya aktif sekarang tidak berjalan.

Dampaknya, scheduled jobs yang menggunakan atd tidak dapat dieksekusi selama daemon berhenti.

## Checkpoint

- [ ] Kondisi awal service sudah diperiksa.
- [ ] Service berhasil dihentikan.
- [ ] Status inactive berhasil diidentifikasi.
- [ ] Dampak service failure dipahami.

---

# TASK 10 — Troubleshoot and Recover Service

## Objective

Mengidentifikasi status service dan mengembalikan service ke kondisi aktif.

## Step 1 — Periksa status

```bash
systemctl status atd.service
```

## Step 2 — Periksa service logs

```bash
sudo journalctl -u atd.service
```

## Step 3 — Tampilkan log terbaru

```bash
sudo journalctl -u atd.service -n 20
```

## Step 4 — Jalankan kembali service

```bash
sudo systemctl start atd.service
```

## Step 5 — Verifikasi status

```bash
systemctl status atd.service
```

## Step 6 — Verifikasi active state

```bash
systemctl is-active atd.service
```

## Expected Output

```text
active
```

## Step 7 — Periksa kembali logs

```bash
sudo journalctl -u atd.service -n 20
```

## Verification

Pastikan:

- Service berhasil dijalankan.
- Status berubah menjadi active.
- Tidak terdapat error baru yang belum ditangani.

## Checkpoint

- [ ] Berhasil memeriksa status service.
- [ ] Berhasil membaca journal logs.
- [ ] Berhasil menjalankan service.
- [ ] Status service kembali active.

---

# TASK 11 — Negative Testing and Troubleshooting

## Objective

Memahami bagaimana Linux merespons pemeriksaan service yang tidak tersedia.

## Step 1 — Periksa service yang tidak ada

```bash
systemctl status nonexistent-lab.service
```

## Expected Result

Command akan menampilkan bahwa unit tidak ditemukan.

## Step 2 — Periksa log service tersebut

```bash
journalctl -u nonexistent-lab.service
```

Perhatikan hasilnya.

## Step 3 — Periksa status command

```bash
systemctl is-active nonexistent-lab.service
```

## Analysis Questions

1. Mengapa service tersebut tidak dapat ditemukan?
2. Apakah service yang tidak ditemukan sama dengan service inactive?
3. Apa perbedaan `inactive`, `failed`, dan `not found`?
4. Apa yang harus diperiksa sebelum menjalankan service?

## Checkpoint

- [ ] Berhasil melakukan negative test.
- [ ] Memahami perbedaan service inactive dan not found.
- [ ] Memahami pentingnya memeriksa unit name.

---

# TASK 12 — Final Server Health Check

## Objective

Melakukan pemeriksaan ulang terhadap resource dan service server.

Jalankan seluruh command berikut:

```bash
echo "===== DISK USAGE ====="
df -h

echo "===== DIRECTORY USAGE ====="
sudo du -sh /var/log

echo "===== MEMORY ====="
free -h

echo "===== CPU LOAD ====="
uptime

echo "===== CPU INFORMATION ====="
lscpu

echo "===== BLOCK DEVICES ====="
lsblk -f

echo "===== MOUNT POINTS ====="
findmnt

echo "===== SSH STATUS ====="
systemctl is-active ssh.service

echo "===== CRON STATUS ====="
systemctl is-active cron.service

echo "===== ATD STATUS ====="
systemctl is-active atd.service
```

Jika nama service berbeda atau tidak tersedia, catat hasilnya. Jangan menganggap semua service wajib ada pada setiap distribusi.

## Verification

Pastikan kamu telah:

- Memeriksa kapasitas disk.
- Memeriksa penggunaan direktori.
- Memeriksa RAM.
- Memeriksa CPU load.
- Memeriksa block devices.
- Memeriksa filesystem.
- Memeriksa service penting.
- Memulihkan service yang sebelumnya dihentikan.

---

# 6. Troubleshooting Cheat Sheet

| Problem | Command |
|---|---|
| Disk hampir penuh | `df -h` |
| Direktori terlalu besar | `du -sh /directory` |
| Memory pressure | `free -h` |
| CPU load tinggi | `uptime` |
| Informasi CPU | `lscpu` |
| Hardware PCI | `lspci` |
| Block devices | `lsblk -f` |
| Mounted filesystems | `findmnt` |
| XFS integrity | `xfs_repair` |
| ext4 integrity | `fsck.ext4` |
| Service inactive | `systemctl status SERVICE` |
| Service logs | `journalctl -u SERVICE` |
| Menjalankan service | `systemctl start SERVICE` |
| Memeriksa active state | `systemctl is-active SERVICE` |

---

# 7. Production Relevance

Dalam pekerjaan nyata, pemeriksaan resource dan service dilakukan untuk menjaga availability server.

| Production Situation | Administrator Action |
|---|---|
| Disk hampir penuh | Periksa filesystem dan direktori |
| RAM hampir habis | Periksa available memory |
| Server lambat | Analisis load average |
| Filesystem error | Identifikasi filesystem dan lakukan maintenance terencana |
| SSH tidak aktif | Periksa SSH service dan logs |
| Cron jobs tidak berjalan | Periksa cron service |
| At jobs tidak berjalan | Periksa atd service |
| Service gagal berjalan | Analisis systemctl dan journalctl |

## Recommended Operational Workflow

```text
Detect
  |
  v
Inspect Resource
  |
  v
Identify Problem
  |
  v
Analyze Logs
  |
  v
Determine Root Cause
  |
  v
Apply Safe Fix
  |
  v
Verify Recovery
  |
  v
Document Result
```

---

# 8. Screenshot Documentation Guide

Simpan screenshot di folder:

```text
screenshots/
```

Gunakan nama file berikut:

| No | Filename | Screenshot Content |
|---|---|---|
| 01 | `01-initial-server-info.png` | whoami, hostname, OS, kernel |
| 02 | `02-disk-usage.png` | Output df -h |
| 03 | `03-directory-usage.png` | Output du -sh |
| 04 | `04-memory-usage.png` | Output free -h |
| 05 | `05-cpu-load.png` | Output uptime dan lscpu |
| 06 | `06-filesystem-inspection.png` | Output lsblk -f dan findmnt |
| 07 | `07-systemd-dependencies.png` | Output systemctl list-dependencies |
| 08 | `08-service-failure.png` | atd inactive |
| 09 | `09-service-recovery.png` | atd active |
| 10 | `10-final-health-check.png` | Hasil final health check |

**Screenshot tips:**

- Pastikan command dan output terlihat.
- Jangan memotong bagian penting dari terminal.
- Gunakan terminal yang cukup lebar.
- Jangan menampilkan password, token, atau credential.
- Gunakan screenshot hasil praktik aktual, bukan contoh dokumentasi.

---

# 9. Cleanup

Jika `atd.service` sebelumnya aktif dan kamu menghentikannya selama lab, pastikan service kembali aktif.

```bash
sudo systemctl start atd.service
```

Verifikasi:

```bash
systemctl is-active atd.service
```

Jika kamu tidak mengubah service lain, tidak perlu melakukan perubahan tambahan.

Tidak ada file sistem atau partisi yang perlu dihapus pada lab ini.

---

# 10. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan seluruh task.

1. Apa perbedaan fungsi df dan du?
2. Mengapa available memory lebih relevan dibanding free memory?
3. Bagaimana cara membaca load average?
4. Bagaimana jumlah CPU cores memengaruhi interpretasi load average?
5. Apa perbedaan xfs_repair dan fsck.ext4?
6. Mengapa filesystem perlu di-unmount sebelum pemeriksaan?
7. Apa fungsi systemctl list-dependencies?
8. Bagaimana cara mengidentifikasi service inactive?
9. Apa perbedaan systemctl status dan journalctl?
10. Bagaimana alur troubleshooting service failure?

---

# 11. Lab Completion Checklist

## Resource Monitoring

- [ ] Task 1 — Initial Server Inspection
- [ ] Task 2 — Inspect Disk Capacity
- [ ] Task 3 — Analyze Directory Usage
- [ ] Task 4 — Inspect Memory and Swap
- [ ] Task 5 — Analyze CPU Load Average

## Filesystem

- [ ] Task 6 — Inspect Filesystem and Mount Points
- [ ] Task 7 — Understand Filesystem Integrity Checks

## Service Management

- [ ] Task 8 — Inspect Systemd Dependencies
- [ ] Task 9 — Simulate Service Failure
- [ ] Task 10 — Troubleshoot and Recover Service
- [ ] Task 11 — Negative Testing

## Final Verification

- [ ] Task 12 — Final Server Health Check
- [ ] Screenshot documentation completed
- [ ] Reflection questions answered
- [ ] Cleanup completed

---

# 12. Lab Status

**Status:** Not Started

**Next Action:** Execute Task 1.

**Important:** Setiap task harus diverifikasi berdasarkan output terminal aktual. Jangan melanjutkan ke task berikutnya sebelum hasil task sebelumnya diperiksa.

GitHub README akan dibuat setelah seluruh praktik selesai dan hasil aktual sudah dikumpulkan.

# LFCS Hands-on Lab
# Verify Integrity and Availability of Resources and Processes

## 1. Lab Information

| Detail | Description |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Module | Verify Integrity and Availability of Resources and Processes |
| Category | Linux System Administration |
| Level | Beginner – Intermediate |
| Environment | Ubuntu Linux / KodeKloud Playground |
| Estimated Duration | 90–120 minutes |
| Lab Type | Hands-on, Troubleshooting, Verification |
| Main Focus | Resource Monitoring, Filesystem Integrity, Service Availability |

---

## 2. Lab Scenario

Kamu bekerja sebagai Junior Linux System Administrator di sebuah perusahaan yang menjalankan aplikasi pada Linux server.

Tim aplikasi melaporkan bahwa server terkadang lambat dan beberapa scheduled tasks tidak berjalan sesuai jadwal.

Sebagai administrator, kamu diminta melakukan pemeriksaan kesehatan server.

Tugasmu adalah:

1. Memeriksa kapasitas disk.
2. Mengidentifikasi penggunaan direktori.
3. Memeriksa RAM dan Swap.
4. Menganalisis CPU load average.
5. Mengidentifikasi informasi CPU dan hardware.
6. Memeriksa filesystem dan mount points.
7. Memahami prosedur pemeriksaan filesystem integrity.
8. Memastikan service penting berjalan.
9. Melakukan simulasi service failure.
10. Melakukan troubleshooting menggunakan systemctl dan journalctl.

**Important:** Lab ini berfokus pada pemeriksaan dan troubleshooting yang aman. Kita tidak akan melakukan filesystem repair pada partisi sistem yang sedang digunakan.

---

## 3. Lab Objectives

Setelah menyelesaikan lab, kamu harus mampu:

- Menggunakan `df` untuk memeriksa disk capacity.
- Menggunakan `du` untuk mengidentifikasi penggunaan direktori.
- Membaca output `free -h`.
- Menganalisis `load average`.
- Menggunakan `lscpu` dan `lspci`.
- Mengidentifikasi filesystem dan mount points.
- Memahami penggunaan `xfs_repair` dan `fsck.ext4`.
- Memeriksa systemd dependencies.
- Mengidentifikasi service inactive.
- Menjalankan kembali service yang dihentikan.
- Menggunakan `journalctl` untuk troubleshooting.

---

## 4. Lab Architecture

```text
                  Linux Server
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Disk Usage    Memory       CPU Load
          |            |            |
       df -h        free -h       uptime
       du -sh                     lscpu
          |
          v
   Filesystem Inspection
          |
    +-----+------+
    |            |
    v            v
   XFS          ext4
    |            |
xfs_repair   fsck.ext4
          |
          v
   Service Availability
          |
    +-----+------+
    |            |
    v            v
 systemctl    journalctl
    |
    v
 Service Recovery
```

---

## 5. Prerequisites

Sebelum memulai, pastikan:

- Memiliki akses terminal Linux.
- Memiliki akun dengan akses sudo.
- Menggunakan Ubuntu atau Linux environment yang mendukung systemd.
- Memiliki koneksi terminal yang stabil.

Periksa apakah command tersedia:

```bash
which df
which du
which free
which uptime
which systemctl
which journalctl
```

Jika environment menggunakan systemd, kita dapat melanjutkan pemeriksaan service.

**Catatan:** Beberapa KodeKloud Playground memiliki keterbatasan terhadap systemd, service, hardware information, atau privilege. Jika suatu command tidak tersedia, jangan langsung menganggap sistem rusak.

---

# TASK 1 — Initial Server Inspection

## Objective

Mengidentifikasi kondisi awal Linux server sebelum melakukan health check.

## Step 1 — Periksa user

```bash
whoami
```

## Step 2 — Periksa hostname

```bash
hostname
```

## Step 3 — Periksa waktu sistem

```bash
date
```

## Step 4 — Periksa operating system

```bash
cat /etc/os-release
```

## Step 5 — Periksa kernel

```bash
uname -r
```

## Verification

Pastikan kamu mendapatkan informasi:

- Current user.
- Hostname.
- System date.
- Linux distribution.
- Kernel version.

## Expected Output

Contoh:

```text
root
kodekloud
Wed Dec  2 10:00:00 UTC 2026
PRETTY_NAME="Ubuntu 24.04 LTS"
6.x.x
```

Output aktual dapat berbeda.

## Checkpoint

- [ ] User berhasil diidentifikasi.
- [ ] Hostname berhasil diperiksa.
- [ ] OS berhasil diidentifikasi.
- [ ] Kernel version berhasil diperiksa.

---

# TASK 2 — Inspect Disk Capacity with df

## Objective

Memeriksa kapasitas filesystem dan mengidentifikasi disk yang memiliki penggunaan tinggi.

## Step 1 — Periksa disk usage

```bash
df
```

Amati output dalam satuan blocks.

## Step 2 — Gunakan human-readable format

```bash
df -h
```

## Step 3 — Periksa filesystem tertentu

```bash
df -h /
```

## Step 4 — Periksa inode usage

```bash
df -i
```

Perintah ini merupakan pemeriksaan tambahan untuk melihat penggunaan inode.

## Verification

Identifikasi:

- Filesystem.
- Total size.
- Used space.
- Available space.
- Use percentage.
- Mount point.

## Expected Output

Contoh:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G  8.0G   11G  43% /
```

Angka aktual akan mengikuti environment.

## Analysis Questions

1. Filesystem mana yang digunakan sebagai root filesystem?
2. Berapa kapasitas total filesystem tersebut?
3. Berapa persentase penggunaan disk?
4. Apakah ada filesystem yang mendekati kapasitas penuh?

## Checkpoint

- [ ] Memahami output `df`.
- [ ] Berhasil menggunakan `df -h`.
- [ ] Berhasil memeriksa root filesystem.
- [ ] Memahami perbedaan disk usage dan inode usage.

---

# TASK 3 — Analyze Directory Usage with du

## Objective

Mengidentifikasi direktori yang menggunakan kapasitas disk paling besar.

## Step 1 — Periksa penggunaan direktori /var

```bash
sudo du -sh /var
```

## Step 2 — Periksa penggunaan direktori /var/log

```bash
sudo du -sh /var/log
```

## Step 3 — Periksa penggunaan direktori /var/cache

```bash
sudo du -sh /var/cache
```

## Step 4 — Lihat penggunaan direktori tingkat pertama

```bash
sudo du -h --max-depth=1 /var
```

Jika opsi tersebut tidak didukung, gunakan:

```bash
sudo du -h -d 1 /var
```

## Verification

Bandingkan ukuran direktori:

- `/var`
- `/var/log`
- `/var/cache`

Tentukan direktori yang menggunakan ruang paling besar.

## Expected Output

Contoh:

```text
120M    /var/log
350M    /var/cache
800M    /var
```

Output aktual berbeda pada setiap server.

## Analysis Questions

1. Apa perbedaan `df -h` dan `du -sh`?
2. Mengapa direktori `/var/log` perlu diperiksa?
3. Apakah direktori terbesar selalu berarti terjadi masalah?

## Checkpoint

- [ ] Berhasil menggunakan `du -sh`.
- [ ] Berhasil memeriksa subdirektori.
- [ ] Memahami perbedaan `df` dan `du`.

---

# TASK 4 — Inspect Memory and Swap

## Objective

Memeriksa penggunaan RAM dan Swap pada Linux server.

## Step 1 — Periksa memory

```bash
free
```

## Step 2 — Gunakan human-readable format

```bash
free -h
```

## Step 3 — Periksa memory dalam satuan MB

```bash
free -m
```

## Step 4 — Periksa Swap

Perhatikan bagian Swap pada output:

```bash
free -h
```

## Verification

Identifikasi:

- Total memory.
- Used memory.
- Free memory.
- Shared memory.
- Buff/cache.
- Available memory.
- Swap usage.

## Expected Output

Contoh:

```text
               total   used   free  shared  buff/cache  available
Mem:           3.6Gi  1.0Gi  1.5Gi   15Mi      1.1Gi       2.4Gi
Swap:          2.0Gi     0B  2.0Gi
```

## Analysis Questions

1. Mengapa kolom `available` lebih berguna daripada hanya melihat `free`?
2. Apa fungsi buff/cache?
3. Apa yang terjadi jika aplikasi membutuhkan memory yang sebelumnya digunakan sebagai cache?
4. Apakah penggunaan Swap selalu berarti server mengalami masalah?

## Checkpoint

- [ ] Berhasil menjalankan `free -h`.
- [ ] Memahami available memory.
- [ ] Memahami Swap.
- [ ] Dapat membaca output memory.

---

# TASK 5 — Analyze CPU Load Average

## Objective

Memeriksa beban sistem menggunakan uptime.

## Step 1 — Periksa uptime

```bash
uptime
```

## Step 2 — Periksa informasi CPU

```bash
lscpu
```

## Step 3 — Periksa jumlah CPU

```bash
nproc
```

## Step 4 — Periksa hardware PCI

```bash
lspci
```

Jika command tidak tersedia, catat hasilnya dan jangan menginstal paket tanpa kebutuhan.

## Verification

Identifikasi:

- CPU architecture.
- CPU model.
- CPU cores.
- Number of processing units.
- Load average 1, 5, dan 15 menit.

## Expected Output

Contoh:

```text
Architecture:        x86_64
CPU(s):              2
```

Contoh uptime:

```text
load average: 0.05, 0.05, 0.01
```

## Analysis Questions

1. Apa arti angka pertama pada load average?
2. Apa arti angka kedua?
3. Apa arti angka ketiga?
4. Jika server mempunyai 4 CPU cores dan load average terus-menerus berada di angka 8, apa yang perlu diinvestigasi?
5. Mengapa load average tidak sama dengan persentase CPU utilization?

## Checkpoint

- [ ] Berhasil menjalankan `uptime`.
- [ ] Berhasil menjalankan `lscpu`.
- [ ] Mengetahui jumlah CPU.
- [ ] Memahami load average.

---

# TASK 6 — Inspect Filesystem and Mount Points

## Objective

Mengidentifikasi jenis filesystem dan perangkat penyimpanan yang digunakan server.

## Step 1 — Periksa block devices

```bash
lsblk
```

## Step 2 — Periksa filesystem types

```bash
lsblk -f
```

## Step 3 — Periksa mounted filesystems

```bash
findmnt
```

## Step 4 — Periksa filesystem root

```bash
findmnt /
```

## Step 5 — Periksa filesystem information

```bash
df -Th
```

## Verification

Identifikasi:

- Nama block device.
- Partition.
- Filesystem type.
- Mount point.
- Ukuran filesystem.

## Expected Output

Contoh:

```text
NAME   FSTYPE  SIZE MOUNTPOINTS
vda            20G
├─vda1 ext4     1G /boot
└─vda2 ext4    19G /
```

Output aktual dapat berbeda.

## Important Safety Note

Pada task ini kita hanya melakukan inspeksi.

Jangan menjalankan:

```bash
sudo umount /
```

Jangan menjalankan filesystem repair pada root filesystem atau partisi yang sedang digunakan.

## Checkpoint

- [ ] Berhasil menjalankan `lsblk`.
- [ ] Mengetahui filesystem type.
- [ ] Berhasil menjalankan `findmnt`.
- [ ] Memahami mount point.

---

# TASK 7 — Understand Filesystem Integrity Checks

## Objective

Memahami utility pemeriksaan filesystem XFS dan ext4 serta prosedur aman sebelum melakukan repair.

## Step 1 — Periksa utility XFS

```bash
which xfs_repair
```

## Step 2 — Periksa utility ext4

```bash
which fsck.ext4
```

## Step 3 — Periksa manual XFS

```bash
man xfs_repair
```

Keluar dari manual menggunakan:

```text
q
```

## Step 4 — Periksa manual fsck

```bash
man fsck.ext4
```

Jika manual tidak tersedia, gunakan:

```bash
fsck.ext4 -h
```

## Step 5 — Identifikasi filesystem

```bash
lsblk -f
findmnt
```

## Important Concepts

### XFS

Utility:

```bash
xfs_repair
```

Contoh dari materi:

```bash
sudo xfs_repair -v /dev/vdb1
```

### ext4

Utility:

```bash
fsck.ext4
```

Contoh dari materi:

```bash
sudo fsck.ext4 -v -f -p /dev/vdb2
```

Option:

| Option | Fungsi |
|---|---|
| -v | Verbose |
| -f | Force filesystem check |
| -p | Preen mode |

**JANGAN MENJALANKAN CONTOH COMMAND REPAIR DI ATAS PADA PERANGKAT AKTUAL LAB.**

Nama `/dev/vdb1` dan `/dev/vdb2` hanya contoh dari materi, bukan jaminan perangkat tersebut tersedia atau aman diperiksa.

Filesystem harus dipastikan unmounted sebelum pemeriksaan sesuai prosedur utility dan filesystem yang digunakan.

## Verification

Kamu harus dapat menjelaskan:

1. Perbedaan XFS dan ext4.
2. Fungsi `xfs_repair`.
3. Fungsi `fsck.ext4`.
4. Fungsi option `-p`.
5. Mengapa filesystem perlu di-unmount sebelum pemeriksaan.

## Checkpoint

- [ ] Memahami utility XFS.
- [ ] Memahami utility ext4.
- [ ] Mengetahui option fsck.
- [ ] Memahami prosedur keselamatan filesystem.

---

# TASK 8 — Inspect Systemd Dependencies

## Objective

Melihat hubungan dependency antar-systemd units dan memeriksa service penting.

## Step 1 — Periksa systemd dependencies

```bash
systemctl list-dependencies
```

## Step 2 — Periksa service SSH

```bash
systemctl status ssh.service
```

Jika tidak ditemukan, coba:

```bash
systemctl status sshd.service
```

## Step 3 — Periksa cron

```bash
systemctl status cron.service
```

Jika menggunakan distribusi yang berbeda, nama service mungkin berbeda.

## Step 4 — Periksa atd

```bash
systemctl status atd.service
```

## Verification

Catat status setiap service:

| Service | Status |
|---|---|
| SSH | Active / Inactive / Not Found |
| Cron | Active / Inactive / Not Found |
| At | Active / Inactive / Not Found |

## Expected Output

Contoh:

```text
Active: active (running)
```

atau:

```text
Active: inactive (dead)
```

Tidak semua service harus tersedia di setiap environment.

## Analysis Questions

1. Apa fungsi systemd?
2. Apa yang ditampilkan `systemctl list-dependencies`?
3. Mengapa SSH penting untuk remote administration?
4. Apa dampaknya jika cron tidak berjalan?
5. Apa dampaknya jika atd tidak berjalan?

## Checkpoint

- [ ] Berhasil menjalankan systemctl list-dependencies.
- [ ] Memeriksa SSH.
- [ ] Memeriksa cron.
- [ ] Memeriksa atd.

---

# TASK 9 — Simulate Service Failure

## Objective

Melakukan simulasi service failure dengan menghentikan `atd.service`, kemudian mengidentifikasi masalah tersebut.

**Prerequisite:** Jalankan task ini hanya jika `atd.service` tersedia dan sedang aktif. Jangan lakukan jika service tersebut tidak tersedia atau environment tidak mengizinkan pengelolaan service.

## Step 1 — Pastikan kondisi awal

```bash
systemctl status atd.service
```

Pastikan service awalnya aktif.

## Step 2 — Simpan informasi status awal

```bash
systemctl is-active atd.service
systemctl is-enabled atd.service
```

## Step 3 — Hentikan service

```bash
sudo systemctl stop atd.service
```

## Step 4 — Periksa kembali status

```bash
systemctl status atd.service
```

## Step 5 — Periksa active state

```bash
systemctl is-active atd.service
```

## Expected Output

Contoh:

```text
inactive
```

## Step 6 — Periksa dependency

```bash
systemctl list-dependencies
```

Perhatikan status `atd.service`.

## Analysis

Kondisi ini menunjukkan bahwa service yang sebelumnya aktif sekarang tidak berjalan.

Dampaknya, scheduled jobs yang menggunakan atd tidak dapat dieksekusi selama daemon berhenti.

## Checkpoint

- [ ] Kondisi awal service sudah diperiksa.
- [ ] Service berhasil dihentikan.
- [ ] Status inactive berhasil diidentifikasi.
- [ ] Dampak service failure dipahami.

---

# TASK 10 — Troubleshoot and Recover Service

## Objective

Mengidentifikasi status service dan mengembalikan service ke kondisi aktif.

## Step 1 — Periksa status

```bash
systemctl status atd.service
```

## Step 2 — Periksa service logs

```bash
sudo journalctl -u atd.service
```

## Step 3 — Tampilkan log terbaru

```bash
sudo journalctl -u atd.service -n 20
```

## Step 4 — Jalankan kembali service

```bash
sudo systemctl start atd.service
```

## Step 5 — Verifikasi status

```bash
systemctl status atd.service
```

## Step 6 — Verifikasi active state

```bash
systemctl is-active atd.service
```

## Expected Output

```text
active
```

## Step 7 — Periksa kembali logs

```bash
sudo journalctl -u atd.service -n 20
```

## Verification

Pastikan:

- Service berhasil dijalankan.
- Status berubah menjadi active.
- Tidak terdapat error baru yang belum ditangani.

## Checkpoint

- [ ] Berhasil memeriksa status service.
- [ ] Berhasil membaca journal logs.
- [ ] Berhasil menjalankan service.
- [ ] Status service kembali active.

---

# TASK 11 — Negative Testing and Troubleshooting

## Objective

Memahami bagaimana Linux merespons pemeriksaan service yang tidak tersedia.

## Step 1 — Periksa service yang tidak ada

```bash
systemctl status nonexistent-lab.service
```

## Expected Result

Command akan menampilkan bahwa unit tidak ditemukan.

## Step 2 — Periksa log service tersebut

```bash
journalctl -u nonexistent-lab.service
```

Perhatikan hasilnya.

## Step 3 — Periksa status command

```bash
systemctl is-active nonexistent-lab.service
```

## Analysis Questions

1. Mengapa service tersebut tidak dapat ditemukan?
2. Apakah service yang tidak ditemukan sama dengan service inactive?
3. Apa perbedaan `inactive`, `failed`, dan `not found`?
4. Apa yang harus diperiksa sebelum menjalankan service?

## Checkpoint

- [ ] Berhasil melakukan negative test.
- [ ] Memahami perbedaan service inactive dan not found.
- [ ] Memahami pentingnya memeriksa unit name.

---

# TASK 12 — Final Server Health Check

## Objective

Melakukan pemeriksaan ulang terhadap resource dan service server.

Jalankan seluruh command berikut:

```bash
echo "===== DISK USAGE ====="
df -h

echo "===== DIRECTORY USAGE ====="
sudo du -sh /var/log

echo "===== MEMORY ====="
free -h

echo "===== CPU LOAD ====="
uptime

echo "===== CPU INFORMATION ====="
lscpu

echo "===== BLOCK DEVICES ====="
lsblk -f

echo "===== MOUNT POINTS ====="
findmnt

echo "===== SSH STATUS ====="
systemctl is-active ssh.service

echo "===== CRON STATUS ====="
systemctl is-active cron.service

echo "===== ATD STATUS ====="
systemctl is-active atd.service
```

Jika nama service berbeda atau tidak tersedia, catat hasilnya. Jangan menganggap semua service wajib ada pada setiap distribusi.

## Verification

Pastikan kamu telah:

- Memeriksa kapasitas disk.
- Memeriksa penggunaan direktori.
- Memeriksa RAM.
- Memeriksa CPU load.
- Memeriksa block devices.
- Memeriksa filesystem.
- Memeriksa service penting.
- Memulihkan service yang sebelumnya dihentikan.

---

# 6. Troubleshooting Cheat Sheet

| Problem | Command |
|---|---|
| Disk hampir penuh | `df -h` |
| Direktori terlalu besar | `du -sh /directory` |
| Memory pressure | `free -h` |
| CPU load tinggi | `uptime` |
| Informasi CPU | `lscpu` |
| Hardware PCI | `lspci` |
| Block devices | `lsblk -f` |
| Mounted filesystems | `findmnt` |
| XFS integrity | `xfs_repair` |
| ext4 integrity | `fsck.ext4` |
| Service inactive | `systemctl status SERVICE` |
| Service logs | `journalctl -u SERVICE` |
| Menjalankan service | `systemctl start SERVICE` |
| Memeriksa active state | `systemctl is-active SERVICE` |

---

# 7. Production Relevance

Dalam pekerjaan nyata, pemeriksaan resource dan service dilakukan untuk menjaga availability server.

| Production Situation | Administrator Action |
|---|---|
| Disk hampir penuh | Periksa filesystem dan direktori |
| RAM hampir habis | Periksa available memory |
| Server lambat | Analisis load average |
| Filesystem error | Identifikasi filesystem dan lakukan maintenance terencana |
| SSH tidak aktif | Periksa SSH service dan logs |
| Cron jobs tidak berjalan | Periksa cron service |
| At jobs tidak berjalan | Periksa atd service |
| Service gagal berjalan | Analisis systemctl dan journalctl |

## Recommended Operational Workflow

```text
Detect
  |
  v
Inspect Resource
  |
  v
Identify Problem
  |
  v
Analyze Logs
  |
  v
Determine Root Cause
  |
  v
Apply Safe Fix
  |
  v
Verify Recovery
  |
  v
Document Result
```

---

# 8. Screenshot Documentation Guide

Simpan screenshot di folder:

```text
screenshots/
```

Gunakan nama file berikut:

| No | Filename | Screenshot Content |
|---|---|---|
| 01 | `01-initial-server-info.png` | whoami, hostname, OS, kernel |
| 02 | `02-disk-usage.png` | Output df -h |
| 03 | `03-directory-usage.png` | Output du -sh |
| 04 | `04-memory-usage.png` | Output free -h |
| 05 | `05-cpu-load.png` | Output uptime dan lscpu |
| 06 | `06-filesystem-inspection.png` | Output lsblk -f dan findmnt |
| 07 | `07-systemd-dependencies.png` | Output systemctl list-dependencies |
| 08 | `08-service-failure.png` | atd inactive |
| 09 | `09-service-recovery.png` | atd active |
| 10 | `10-final-health-check.png` | Hasil final health check |

**Screenshot tips:**

- Pastikan command dan output terlihat.
- Jangan memotong bagian penting dari terminal.
- Gunakan terminal yang cukup lebar.
- Jangan menampilkan password, token, atau credential.
- Gunakan screenshot hasil praktik aktual, bukan contoh dokumentasi.

---

# 9. Cleanup

Jika `atd.service` sebelumnya aktif dan kamu menghentikannya selama lab, pastikan service kembali aktif.

```bash
sudo systemctl start atd.service
```

Verifikasi:

```bash
systemctl is-active atd.service
```

Jika kamu tidak mengubah service lain, tidak perlu melakukan perubahan tambahan.

Tidak ada file sistem atau partisi yang perlu dihapus pada lab ini.

---

# 10. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan seluruh task.

1. Apa perbedaan fungsi df dan du?
2. Mengapa available memory lebih relevan dibanding free memory?
3. Bagaimana cara membaca load average?
4. Bagaimana jumlah CPU cores memengaruhi interpretasi load average?
5. Apa perbedaan xfs_repair dan fsck.ext4?
6. Mengapa filesystem perlu di-unmount sebelum pemeriksaan?
7. Apa fungsi systemctl list-dependencies?
8. Bagaimana cara mengidentifikasi service inactive?
9. Apa perbedaan systemctl status dan journalctl?
10. Bagaimana alur troubleshooting service failure?

---

# 11. Lab Completion Checklist

## Resource Monitoring

- [ ] Task 1 — Initial Server Inspection
- [ ] Task 2 — Inspect Disk Capacity
- [ ] Task 3 — Analyze Directory Usage
- [ ] Task 4 — Inspect Memory and Swap
- [ ] Task 5 — Analyze CPU Load Average

## Filesystem

- [ ] Task 6 — Inspect Filesystem and Mount Points
- [ ] Task 7 — Understand Filesystem Integrity Checks

## Service Management

- [ ] Task 8 — Inspect Systemd Dependencies
- [ ] Task 9 — Simulate Service Failure
- [ ] Task 10 — Troubleshoot and Recover Service
- [ ] Task 11 — Negative Testing

## Final Verification

- [ ] Task 12 — Final Server Health Check
- [ ] Screenshot documentation completed
- [ ] Reflection questions answered
- [ ] Cleanup completed

---

# 12. Lab Status

**Status:** Not Started

**Next Action:** Execute Task 1.

**Important:** Setiap task harus diverifikasi berdasarkan output terminal aktual. Jangan melanjutkan ke task berikutnya sebelum hasil task sebelumnya diperiksa.

GitHub README akan dibuat setelah seluruh praktik selesai dan hasil aktual sudah dikumpulkan.
