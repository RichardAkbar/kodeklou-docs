
# HANDS-ON LAB — MONITOR STORAGE PERFORMANCE

## 1. Lab Information

- Course: Linux Foundation Certified System Administrator (LFCS)
- Category: Storage Management
- Topic: Monitor Storage Performance
- Level: Beginner – Intermediate
- Environment: KodeKloud Linux Playground / Ubuntu Linux
- Tools: sysstat, iostat, pidstat, dd, ps, dmsetup, lsblk
- Estimated Duration: 60–90 menit
- Lab Type: Individual Hands-on Practice
- Status: Ready to Start

---

## 2. Project Overview

### Scenario

Kamu bekerja sebagai Linux System Administrator pada sebuah server Linux.

Tim aplikasi melaporkan bahwa server mengalami penurunan performa. Setelah pemeriksaan awal, ditemukan indikasi bahwa storage mengalami aktivitas read/write yang cukup tinggi.

Tugasmu adalah melakukan investigasi menggunakan Linux monitoring utilities.

Kamu harus mampu:

1. Memeriksa kondisi awal server.
2. Menginstal dan memverifikasi sysstat.
3. Mengamati aktivitas storage menggunakan iostat.
4. Membuat simulasi aktivitas write menggunakan dd.
5. Mengidentifikasi proses penyebab aktivitas I/O menggunakan pidstat.
6. Memeriksa detail proses berdasarkan PID.
7. Menelusuri Device Mapper menggunakan dmsetup.
8. Memahami hubungan logical volume dengan physical disk.
9. Menghentikan proses simulasi dengan aman.
10. Membersihkan file pengujian.

### Architecture / Investigation Flow

Linux Server
    |
    v
Storage Device
    |
    +---- iostat
    |       |
    |       +---- TPS
    |       +---- Read Throughput
    |       +---- Write Throughput
    |
    +---- pidstat
    |       |
    |       +---- PID
    |       +---- Process I/O
    |
    +---- dmsetup
    |       |
    |       +---- Device Mapper
    |
    +---- lsblk
            |
            +---- Disk
            +---- Partition
            +---- Logical Volume

---

## 3. Lab Safety Rules

Sebelum memulai, pahami aturan berikut:

1. Semua file simulasi dibuat di direktori home user.
2. Tidak ada physical disk yang akan diformat.
3. Tidak ada partition yang akan diubah.
4. Jangan menghentikan proses sistem atau database.
5. Hanya hentikan proses `dd` yang dibuat untuk lab ini.
6. Jangan menggunakan `kill -9` kecuali proses simulasi benar-benar tidak dapat dihentikan dengan normal.
7. Contoh output hanya merupakan ilustrasi. Gunakan hasil aktual dari terminal kamu.

---

## 4. Prerequisites

Pastikan kamu memiliki:

- Akses ke Linux terminal.
- Hak akses sudo.
- Koneksi package repository jika sysstat belum terinstal.
- Ruang kosong yang cukup di home directory.

---

# TASK 01 — Environment Inspection

## Objective

Memeriksa kondisi awal server sebelum melakukan monitoring storage.

## Step 1 — Periksa identitas user

```bash
whoami
hostname
```

## Step 2 — Periksa sistem operasi

```bash
cat /etc/os-release
uname -r
```

## Step 3 — Periksa hak akses sudo

```bash
sudo -l
```

## Step 4 — Periksa direktori kerja

```bash
pwd
df -hT .
```

## Step 5 — Periksa storage device

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

## Expected Result

Kamu berhasil mengidentifikasi:
- Username.
- Hostname.
- Linux distribution.
- Kernel version.
- Hak akses sudo.
- Filesystem pada direktori kerja.
- Storage device yang tersedia.

## Verification

Pastikan kamu memahami direktori home dan filesystem tempat file simulasi akan dibuat.

## Checkpoint

Jangan lanjut sebelum hasil pemeriksaan awal berhasil diperoleh.

---

# TASK 02 — Install and Verify sysstat

## Objective

Menginstal package sysstat yang menyediakan iostat dan pidstat.

## Step 1 — Periksa apakah tools sudah tersedia

```bash
command -v iostat
command -v pidstat
```

Jika belum tersedia, lanjutkan instalasi.

## Step 2 — Update package repository

```bash
sudo apt update
```

## Step 3 — Install sysstat

```bash
sudo apt install sysstat -y
```

## Step 4 — Verifikasi instalasi

```bash
iostat
pidstat
```

## Step 5 — Periksa versi package

```bash
dpkg -l sysstat
```

## Expected Result

- Package sysstat terinstal.
- Command iostat dapat dijalankan.
- Command pidstat dapat dijalankan.

## Verification

```bash
which iostat
which pidstat
```

## Checkpoint

Pastikan kedua tools tersedia sebelum melanjutkan.

---

# TASK 03 — Monitor Storage with iostat

## Objective

Memahami statistik penggunaan storage device.

## Step 1 — Jalankan iostat

```bash
iostat
```

## Step 2 — Identifikasi bagian CPU

Perhatikan:
- %user
- %system
- %iowait
- %idle

## Step 3 — Identifikasi bagian Device

Perhatikan:
- Device
- tps
- kB_read/s
- kB_wrtn/s
- kB_read
- kB_wrtn

## Step 4 — Tampilkan statistik device saja

```bash
iostat -d
```

## Step 5 — Tampilkan human-readable output

```bash
iostat -h
```

## Step 6 — Periksa seluruh partition

```bash
iostat -p ALL
```

## Step 7 — Periksa manual command

```bash
man iostat
```

Keluar dari manual dengan menekan `q`.

## Expected Result

Kamu berhasil membaca statistik storage dan memahami perbedaan:
- TPS.
- Read throughput.
- Write throughput.
- Total data read.
- Total data written.

## Verification

Jalankan:

```bash
iostat -d
```

Identifikasi minimal satu device yang ditampilkan.

## Checkpoint

Catat nama device dan nilai TPS yang muncul pada terminal kamu.

---

# TASK 04 — Real-Time Storage Monitoring

## Objective

Memantau perubahan aktivitas storage setiap satu detik.

## Step 1 — Jalankan monitoring

```bash
iostat 1
```

## Step 2 — Amati perubahan output

Perhatikan:
- TPS.
- kB_read/s.
- kB_wrtn/s.

## Step 3 — Hentikan monitoring

Tekan:

```text
Ctrl + C
```

## Step 4 — Jalankan monitoring dengan interval lima detik

```bash
iostat 5
```

Hentikan kembali menggunakan Ctrl+C.

## Expected Result

Output iostat diperbarui secara berkala.

Kamu dapat membedakan laporan pertama dengan laporan setelah interval pengamatan.

## Checkpoint

Pastikan kamu memahami bahwa laporan pertama dapat merepresentasikan rata-rata sejak boot, sedangkan laporan selanjutnya menunjukkan aktivitas selama interval pengamatan.

---

# TASK 05 — Create Storage Load Simulation

## Objective

Membuat aktivitas write menggunakan dd agar dapat diamati melalui iostat dan pidstat.

## Safety

File simulasi hanya dibuat di home directory.

Jangan mengubah output file menjadi disk atau partition seperti `/dev/sda`, `/dev/sdb`, atau `/dev/vda`.

## Step 1 — Pastikan lokasi kerja

```bash
cd "$HOME"
pwd
```

## Step 2 — Pastikan nama file belum digunakan

```bash
ls -l "$HOME/lfcs-io-lab.bin"
```

Jika file sudah ada, jangan menimpanya. Pilih nama file pengujian lain.

## Step 3 — Buat simulasi write

Jika nama file belum digunakan, jalankan:

```bash
dd if=/dev/zero of="$HOME/lfcs-io-lab.bin" bs=1 count=100000 oflag=dsync status=progress &
```

## Step 4 — Simpan PID proses

Jalankan segera setelah perintah dd:

```bash
DD_PID=$!
echo "$DD_PID" > "$HOME/lfcs-dd.pid"
echo "DD PID: $DD_PID"
```

## Step 5 — Periksa proses

```bash
ps -p "$DD_PID" -o pid,stat,cmd
```

## Step 6 — Periksa file simulasi

```bash
ls -lh "$HOME/lfcs-io-lab.bin"
```

## Expected Result

- Proses dd mulai berjalan di background.
- PID proses dapat diketahui.
- File simulasi dibuat di home directory.
- Aktivitas write mulai terjadi.

Catatan: proses dapat selesai sebelum kamu sempat menjalankan monitoring. Jika itu terjadi, kita dapat mengulang simulasi dengan pengaturan yang aman.

## Checkpoint

Pastikan kamu mengetahui PID proses dd.

---

# TASK 06 — Observe Storage Load with iostat

## Objective

Mengamati perubahan aktivitas storage ketika proses dd melakukan write.

## Step 1 — Jalankan monitoring

```bash
iostat 1
```

## Step 2 — Amati device yang mengalami write activity

Perhatikan kolom:
- tps
- kB_wrtn/s
- kB_wrtn

## Step 3 — Hentikan monitoring

Tekan Ctrl+C.

## Step 4 — Jalankan statistik device saja

```bash
iostat -d 1
```

Tekan Ctrl+C setelah mendapatkan beberapa laporan.

## Expected Result

Ketika proses dd masih aktif, device yang digunakan untuk menyimpan file dapat menunjukkan aktivitas write.

## Verification

Bandingkan aktivitas storage saat proses dd berjalan dengan kondisi sebelumnya.

## Checkpoint

Catat:
- Nama device.
- Nilai TPS.
- Nilai kB_wrtn/s.
- Apakah aktivitas write mengalami peningkatan?

---

# TASK 07 — Identify I/O Process with pidstat

## Objective

Mengidentifikasi proses yang menyebabkan aktivitas write tinggi.

## Step 1 — Tampilkan statistik I/O per proses

```bash
pidstat -d
```

## Step 2 — Cari proses dd

Perhatikan kolom:
- PID.
- kB_rd/s.
- kB_wr/s.
- Command.

## Step 3 — Jalankan monitoring setiap satu detik

```bash
pidstat -d 1
```

Tekan Ctrl+C setelah memperoleh beberapa laporan.

## Step 4 — Tampilkan human-readable output

```bash
pidstat -d --human
```

## Expected Result

Kamu dapat menemukan proses dd dan melihat aktivitas read/write berdasarkan PID.

Contoh ilustrasi:

```text
UID    PID    kB_rd/s   kB_wr/s   Command
1000   1411   0.04      75.50     dd
```

Angka di atas hanya contoh, bukan hasil aktual lab.

## Verification

Bandingkan PID dd dengan PID yang kamu simpan pada Task 05.

## Checkpoint

Pastikan proses penyebab aktivitas write berhasil diidentifikasi.

---

# TASK 08 — Investigate Process Details

## Objective

Memeriksa command lengkap dan status proses berdasarkan PID.

## Step 1 — Baca PID yang disimpan

```bash
cat "$HOME/lfcs-dd.pid"
```

## Step 2 — Simpan PID ke variable

```bash
DD_PID=$(cat "$HOME/lfcs-dd.pid")
```

## Step 3 — Periksa detail proses

```bash
ps -p "$DD_PID" -o pid,ppid,user,stat,%cpu,%mem,etime,cmd
```

## Step 4 — Periksa proses menggunakan ps

```bash
ps -ef | grep '[d]d if=/dev/zero'
```

## Expected Result

Kamu dapat mengetahui:
- PID.
- Parent PID.
- User pemilik proses.
- Status proses.
- Command yang dijalankan.

## Checkpoint

Pastikan kamu dapat membedakan proses dd milik lab dengan proses sistem lainnya.

---

# TASK 09 — Investigate Device Mapper and LVM

## Objective

Memahami hubungan Device Mapper dengan Logical Volume dan physical disk.

## Step 1 — Periksa block device

```bash
lsblk
```

## Step 2 — Periksa struktur storage secara lebih detail

```bash
lsblk -o NAME,MAJ:MIN,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

## Step 3 — Periksa apakah terdapat Device Mapper

```bash
ls -l /dev/dm-*
```

Jika tidak ada device yang cocok, jangan menganggap sistem mengalami masalah. Environment dapat memiliki konfigurasi storage yang berbeda.

## Step 4 — Periksa informasi LVM

```bash
sudo lvs
sudo vgs
sudo pvs
```

Jika LVM tidak digunakan, catat bahwa tidak ada konfigurasi LVM yang dapat diperiksa.

## Step 5 — Periksa dmsetup

Jika `/dev/dm-0` tersedia:

```bash
sudo dmsetup info /dev/dm-0
```

Jika tidak tersedia, tampilkan device mapping yang ada:

```bash
sudo dmsetup ls
```

## Expected Result

Kamu memahami:
- Physical disk.
- Partition.
- Logical Volume.
- Device Mapper.
- Hubungan antara device virtual dengan storage fisik.

## Verification

Cocokkan informasi dari dmsetup dengan struktur yang ditampilkan lsblk.

## Checkpoint

Jangan mengasumsikan semua server menggunakan nama `dm-0`. Gunakan device yang benar-benar tersedia di environment kamu.

---

# TASK 10 — Stop Process and Cleanup

## Objective

Menghentikan proses simulasi dan membersihkan file pengujian.

## Step 1 — Periksa proses dd

```bash
DD_PID=$(cat "$HOME/lfcs-dd.pid")
ps -p "$DD_PID" -o pid,stat,cmd
```

## Step 2 — Hentikan hanya proses dd milik lab

Jika proses masih berjalan, kirim SIGTERM:

```bash
kill "$DD_PID"
```

## Step 3 — Verifikasi proses berhenti

```bash
ps -p "$DD_PID"
```

Jika proses sudah selesai secara alami, tidak perlu menghentikannya.

Jangan menggunakan `kill -9` kecuali proses masih berjalan dan memang tidak dapat dihentikan secara normal.

## Step 4 — Hapus file simulasi

Pastikan file tersebut memang dibuat oleh lab ini:

```bash
ls -lh "$HOME/lfcs-io-lab.bin"
```

Jika benar, hapus:

```bash
rm "$HOME/lfcs-io-lab.bin"
rm "$HOME/lfcs-dd.pid"
```

## Step 5 — Verifikasi cleanup

```bash
ls -l "$HOME/lfcs-io-lab.bin" "$HOME/lfcs-dd.pid"
```

Output `No such file or directory` menunjukkan kedua file sudah tidak ditemukan.

## Expected Result

- Proses simulasi selesai.
- File pengujian dihapus.
- Tidak ada perubahan pada disk atau partition sistem.

## Checkpoint

Pastikan environment kembali bersih.

---

# 5. Negative Testing

## Objective

Memahami bagaimana membaca kondisi ketika tidak ada aktivitas write dari proses simulasi.

### Test 1 — Periksa proses dd

```bash
ps -ef | grep '[d]d if=/dev/zero'
```

Expected: tidak ada proses dd simulasi yang berjalan setelah cleanup.

### Test 2 — Periksa file simulasi

```bash
ls -l "$HOME/lfcs-io-lab.bin"
```

Expected: file tidak ditemukan setelah cleanup.

### Test 3 — Jalankan pidstat kembali

```bash
pidstat -d
```

Expected: proses dd simulasi tidak lagi muncul.

Catatan: aktivitas I/O proses lain tetap dapat muncul. Itu normal.

---

# 6. Troubleshooting Guide

## Problem 1 — iostat: command not found

Solusi:

```bash
sudo apt update
sudo apt install sysstat -y
```

## Problem 2 — pidstat: command not found

Solusi:

```bash
sudo apt install sysstat -y
```

## Problem 3 — Tidak melihat aktivitas write

Kemungkinan:
- Proses dd sudah selesai.
- File terlalu kecil.
- Monitoring dilakukan setelah proses selesai.
- Aktivitas storage sedang rendah.

Solusi:
- Periksa PID dengan ps.
- Periksa file simulasi.
- Ulangi simulasi jika diperlukan.
- Jalankan iostat dan pidstat ketika proses masih aktif.

## Problem 4 — /dev/dm-0 tidak ditemukan

Kemungkinan:
- Environment tidak menggunakan LVM.
- Device Mapper memiliki nama berbeda.
- Tidak ada logical volume yang aktif.

Solusi:

```bash
lsblk
sudo dmsetup ls
sudo lvs
```

## Problem 5 — Proses dd tidak ditemukan

Periksa:

```bash
cat "$HOME/lfcs-dd.pid"
ps -p "$(cat "$HOME/lfcs-dd.pid")"
```

Proses mungkin sudah selesai secara alami.

---

# 7. Production Relevance

Setelah menyelesaikan lab, kamu sudah mempraktikkan alur investigasi storage yang relevan dalam pekerjaan Linux System Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

Contoh kasus production:

| Kondisi | Tools | Tujuan |
|---|---|---|
| Disk mengalami write tinggi | iostat | Menemukan device yang sibuk |
| Aplikasi melakukan banyak I/O | pidstat | Mengidentifikasi proses |
| Database mengalami latency | iostat + pidstat | Menginvestigasi aktivitas I/O |
| Logical volume aktif | dmsetup | Memeriksa mapping |
| Struktur disk tidak jelas | lsblk | Menelusuri block device |

Ingat: nilai TPS atau throughput tinggi tidak otomatis berarti disk rusak. Analisis harus mempertimbangkan pola beban kerja, kapasitas storage, latency, dan kebutuhan aplikasi.

---

# 8. Screenshot Documentation Guide

Ambil screenshot dari terminal VS Code atau terminal Linux.

| No. | Screenshot | Bagian yang harus terlihat | Filename |
|---|---|---|---|
| 1 | Environment Inspection | Hostname, OS, lsblk | 01-environment-inspection.png |
| 2 | sysstat Installation | Proses instalasi dan verifikasi iostat/pidstat | 02-sysstat-installation.png |
| 3 | iostat Monitoring | Output statistik storage | 03-iostat-monitoring.png |
| 4 | Real-Time Monitoring | Output iostat dengan interval | 04-iostat-realtime.png |
| 5 | dd Simulation | Command dd, PID, dan file simulasi | 05-dd-simulation.png |
| 6 | Storage Load | Aktivitas write pada iostat | 06-storage-load.png |
| 7 | pidstat Monitoring | PID dan statistik I/O proses dd | 07-pidstat-monitoring.png |
| 8 | Process Investigation | Detail proses melalui ps | 08-process-investigation.png |
| 9 | Device Mapper | Output dmsetup dan lsblk | 09-device-mapper.png |
| 10 | Cleanup | Verifikasi proses dan file sudah dibersihkan | 10-lab-cleanup.png |

Catatan:
Ambil screenshot berdasarkan hasil aktual. Jika environment tidak memiliki LVM atau Device Mapper, dokumentasikan hasil pemeriksaan yang sebenarnya.

---

# 9. Knowledge Check

Jawab pertanyaan berikut setelah menyelesaikan seluruh task.

1. Apa perbedaan iostat dan pidstat?
2. Apa arti TPS?
3. Mengapa iostat tanpa interval menampilkan statistik historis?
4. Apa fungsi iostat 1?
5. Bagaimana cara mengetahui proses yang paling banyak melakukan write?
6. Apa fungsi parameter -d pada pidstat?
7. Apa hubungan dm-0 dengan LVM?
8. Mengapa dm-0 dan physical disk dapat muncul bersamaan?
9. Apa perbedaan SIGTERM dengan SIGKILL?
10. Mengapa proses database tidak boleh langsung dihentikan hanya karena memiliki nilai kB_wr/s tinggi?

---

# 10. Lab Completion Checklist

- [ ] Task 01 — Environment Inspection
- [ ] Task 02 — Install and Verify sysstat
- [ ] Task 03 — Monitor Storage with iostat
- [ ] Task 04 — Real-Time Storage Monitoring
- [ ] Task 05 — Create Storage Load Simulation
- [ ] Task 06 — Observe Storage Load
- [ ] Task 07 — Identify I/O Process with pidstat
- [ ] Task 08 — Investigate Process Details
- [ ] Task 09 — Investigate Device Mapper and LVM
- [ ] Task 10 — Stop Process and Cleanup
- [ ] Negative Testing
- [ ] Screenshot Documentation
- [ ] Knowledge Check

## Final Status

LAB: MONITOR STORAGE PERFORMANCE

Status: NOT STARTED

Target: Complete all tasks and verify actual terminal output.

GitHub README: Belum dibuat. README akan disusun setelah lab selesai berdasarkan hasil praktik dan screenshot aktual.
