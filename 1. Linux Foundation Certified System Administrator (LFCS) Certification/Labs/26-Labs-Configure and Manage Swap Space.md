
# LFCS Hands-on Lab — Configure and Manage Swap Space

## 1. Informasi Lab

| Detail | Keterangan |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Linux Storage Management |
| Topic | Configure and Manage Swap Space |
| Level | Beginner – Intermediate |
| Environment | KodeKloud Linux Playground / Ubuntu |
| Tools | swapon, swapoff, mkswap, dd, chmod, lsblk, free |
| Estimasi Durasi | 60–90 menit |
| Jumlah Task | 12 |
| Status | Not Started |

---

## 2. Lab Overview

Pada lab ini, kamu berperan sebagai Linux System Administrator yang bertugas menyiapkan swap space pada sebuah Linux server.

Server membutuhkan tambahan swap untuk membantu menangani kondisi ketika penggunaan RAM meningkat.

Kamu akan melakukan:

1. Memeriksa kondisi memory dan swap.
2. Mengidentifikasi block devices dan partisi.
3. Membuat swap file.
4. Mengatur permission swap file.
5. Menginisialisasi swap file.
6. Mengaktifkan dan memverifikasi swap.
7. Melakukan negative testing.
8. Menonaktifkan dan membersihkan swap file.
9. Mempraktikkan swap partition jika tersedia partisi khusus yang aman.

### Target akhir

Membuat swap file berukuran 512 MB dengan nama:

```text
/swap-lfcs-lab
```

Kemudian mengaktifkan, memverifikasi, menonaktifkan, dan membersihkannya.

**Catatan:** Ukuran 512 MB adalah ukuran latihan yang dipilih untuk lab ini, bukan ketentuan dari dokumentasi KodeKloud.

---

## 3. Architecture

```text
             Linux Server
                  |
          +-------+-------+
          |               |
       Physical RAM     Disk Storage
          |               |
          |          +----+-----+
          |          |          |
          |      Root Disk   Swap File
          |                     |
          |               /swap-lfcs-lab
          |                  512 MB
          |                     |
          +---- Memory Management
```

---

## 4. Safety Rules

Sebelum menjalankan lab, pahami aturan berikut:

1. Jangan menjalankan `mkswap` pada partisi yang berisi data penting.
2. Jangan menjalankan `dd` menggunakan output file yang sudah ada tanpa memeriksanya.
3. Jangan menggunakan `/dev/sda`, `/dev/vda`, atau nama disk lain berdasarkan asumsi.
4. Jangan menonaktifkan swap bawaan sistem.
5. Jangan menghapus `/swap` jika file tersebut sudah digunakan sistem.
6. Gunakan nama file khusus lab: `/swap-lfcs-lab`.
7. Pastikan kapasitas disk mencukupi sebelum membuat swap file.
8. Jangan melakukan reboot selama latihan ini.

Swap file pada lab ini bersifat sementara. Kita tidak mengubah `/etc/fstab`.

---

# TASK 1 — Inspect Linux Environment

## Objective

Memeriksa environment Linux sebelum melakukan konfigurasi swap.

## Steps

Jalankan:

```bash
whoami
hostname
cat /etc/os-release
sudo -l
```

Periksa versi kernel:

```bash
uname -r
```

## Expected Output

Output akan menunjukkan:
- Username yang sedang digunakan.
- Hostname server.
- Distribusi Linux.
- Hak akses sudo.
- Versi kernel.

Contoh:

```text
root
ubuntu-server
Ubuntu 24.04 LTS
```

Output aktual dapat berbeda sesuai playground.

## Verification

Pastikan:
- Kamu mengetahui user yang sedang digunakan.
- Kamu mengetahui distribusi Linux.
- Kamu memiliki akses yang diperlukan untuk menjalankan command administratif.

## Checkpoint

Jangan lanjut jika kamu belum memiliki akses yang diperlukan.

---

# TASK 2 — Inspect Current Memory and Swap

## Objective

Memeriksa penggunaan RAM dan swap sebelum membuat swap baru.

## Steps

### 1. Periksa memory

```bash
free -h
```

### 2. Periksa swap aktif

```bash
swapon --show
```

### 3. Periksa informasi memory

```bash
cat /proc/meminfo | grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree'
```

### 4. Catat kondisi awal

Perhatikan:
- Total RAM.
- Available RAM.
- Total swap.
- Swap yang sedang digunakan.

## Expected Output

Contoh:

```text
               total        used        free
Mem:           3.8Gi       1.2Gi       1.5Gi
Swap:             0B          0B          0B
```

Jika sistem sudah memiliki swap aktif, jangan menganggapnya sebagai kesalahan. Catat kondisi awal dan jangan menonaktifkan swap bawaan tersebut.

## Verification

```bash
swapon --show
free -h
```

## Checkpoint

Pastikan kamu mengetahui swap yang sudah aktif sebelum membuat swap baru.

---

# TASK 3 — Inspect Disk Capacity and Existing Swap File

## Objective

Memastikan kapasitas disk mencukupi dan nama file target belum digunakan.

## Steps

### 1. Periksa block devices

```bash
lsblk
```

### 2. Periksa kapasitas filesystem

```bash
df -h /
```

### 3. Periksa apakah file target sudah ada

```bash
if [ -e /swap-lfcs-lab ]; then
    echo "WARNING: File already exists"
else
    echo "OK: Swap file target does not exist"
fi
```

### 4. Periksa apakah file target sedang digunakan sebagai swap

```bash
swapon --show
```

## Expected Output

Jika file belum ada:

```text
OK: Swap file target does not exist
```

Filesystem root harus memiliki ruang kosong yang cukup untuk membuat file 512 MB.

## Verification

Pastikan:
- Kapasitas disk mencukupi.
- `/swap-lfcs-lab` belum ada.
- File tersebut tidak sedang digunakan sebagai swap.

## Checkpoint

Jika file sudah ada, berhenti dan jangan menimpanya. Periksa terlebih dahulu apakah file tersebut merupakan milik latihan sebelumnya atau digunakan oleh sistem.

---

# TASK 4 — Create a 512 MB Swap File

## Objective

Membuat file berukuran 512 MB menggunakan `dd`.

## Steps

Jalankan:

```bash
sudo dd if=/dev/zero of=/swap-lfcs-lab bs=1M count=512 status=progress
```

## Penjelasan Command

| Parameter | Fungsi |
|---|---|
| `dd` | Menyalin data |
| `if=/dev/zero` | Menggunakan binary zero sebagai input |
| `of=/swap-lfcs-lab` | Menentukan lokasi output |
| `bs=1M` | Ukuran block 1 MB |
| `count=512` | Menulis 512 block |
| `status=progress` | Menampilkan progress |

Perhitungan:

```text
1 MB × 512 = 512 MB
```

## Expected Output

Contoh:

```text
536870912 bytes copied
512+0 records in
512+0 records out
536870912 bytes copied
```

## Verification

Periksa ukuran file:

```bash
ls -lh /swap-lfcs-lab
```

Periksa tipe file:

```bash
file /swap-lfcs-lab
```

## Checkpoint

Pastikan file berhasil dibuat dan ukurannya sekitar 512 MB.

---

# TASK 5 — Configure Swap File Permissions

## Objective

Mengamankan swap file agar hanya root yang memiliki akses read dan write.

## Steps

### 1. Periksa permission awal

```bash
ls -l /swap-lfcs-lab
```

### 2. Atur permission

```bash
sudo chmod 600 /swap-lfcs-lab
```

### 3. Verifikasi permission

```bash
ls -l /swap-lfcs-lab
```

## Expected Output

```text
-rw------- 1 root root ... /swap-lfcs-lab
```

Arti permission:

```text
600

Owner: Read + Write
Group: No Permission
Others: No Permission
```

## Verification

```bash
stat -c '%a %U %G %n' /swap-lfcs-lab
```

Expected:

```text
600 root root /swap-lfcs-lab
```

## Checkpoint

Pastikan permission bernilai `600` dan owner adalah root.

---

# TASK 6 — Initialize Swap File

## Objective

Menginisialisasi file agar dikenali sebagai swap space.

## Steps

Jalankan:

```bash
sudo mkswap /swap-lfcs-lab
```

## Expected Output

Contoh:

```text
Setting up swapspace version 1, size = 512 MiB
no label, UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

UUID yang muncul akan berbeda pada setiap sistem.

## Verification

Periksa informasi swap signature:

```bash
sudo file /swap-lfcs-lab
```

Periksa kembali ukuran dan permission:

```bash
ls -lh /swap-lfcs-lab
ls -l /swap-lfcs-lab
```

## Checkpoint

Pastikan `mkswap` berhasil tanpa error.

---

# TASK 7 — Activate Swap File

## Objective

Mengaktifkan swap file yang sudah diinisialisasi.

## Steps

Jalankan:

```bash
sudo swapon --verbose /swap-lfcs-lab
```

## Expected Output

Contoh:

```text
swapon: /swap-lfcs-lab: found signature [pagesize=4096, signature=swap]
swapon /swap-lfcs-lab
```

## Verification

### 1. Periksa swap aktif

```bash
swapon --show
```

### 2. Periksa memory

```bash
free -h
```

### 3. Periksa informasi kernel

```bash
cat /proc/swaps
```

## Expected Result

Swap file `/swap-lfcs-lab` harus muncul pada daftar swap aktif dengan kapasitas sekitar 512 MB.

Jika sistem sebelumnya sudah memiliki swap, keduanya dapat muncul secara bersamaan.

## Checkpoint

Pastikan swap file berhasil diaktifkan.

---

# TASK 8 — Negative Test: Invalid Swap File Permission

## Objective

Memahami pentingnya permission swap file.

Task ini merupakan simulasi pengujian. Kita tidak akan mengubah permission swap file aktif.

## Steps

### 1. Periksa permission

```bash
stat -c '%a %n' /swap-lfcs-lab
```

Expected:

```text
600 /swap-lfcs-lab
```

### 2. Pahami kondisi yang tidak aman

Permission berikut tidak sesuai untuk swap file:

```text
644
```

Artinya:
- Owner dapat membaca dan menulis.
- Group dapat membaca.
- Others dapat membaca.

Swap file dapat menyimpan informasi memory aplikasi. Karena itu, akses file harus dibatasi.

### 3. Pastikan permission tetap aman

```bash
sudo chmod 600 /swap-lfcs-lab
```

Verifikasi:

```bash
stat -c '%a %U %G %n' /swap-lfcs-lab
```

## Expected Result

```text
600 root root /swap-lfcs-lab
```

## Checkpoint

Kamu harus memahami alasan permission `600` digunakan.

---

# TASK 9 — Understand Multiple Swap Areas

## Objective

Memahami bahwa Linux dapat menggunakan beberapa swap area sekaligus.

## Steps

Periksa swap aktif:

```bash
swapon --show
```

Periksa memory:

```bash
free -h
```

Perhatikan kolom:
- NAME
- TYPE
- SIZE
- USED
- PRIO

Jika sistem memiliki swap bawaan, swap tersebut dapat muncul bersama `/swap-lfcs-lab`.

## Expected Result

Contoh:

```text
NAME              TYPE SIZE USED PRIO
/swap-lfcs-lab    file 512M   0B   -2
```

Output aktual bergantung pada kondisi sistem.

## Verification

```bash
cat /proc/swaps
```

## Checkpoint

Pastikan kamu dapat membedakan swap file dan swap partition dari kolom TYPE.

---

# TASK 10 — Disable Swap File

## Objective

Menonaktifkan swap file tanpa mengganggu swap lain yang digunakan sistem.

## Steps

### 1. Periksa swap aktif

```bash
swapon --show
```

### 2. Nonaktifkan hanya swap file lab

```bash
sudo swapoff /swap-lfcs-lab
```

### 3. Verifikasi

```bash
swapon --show
```

```bash
free -h
```

## Expected Result

`/swap-lfcs-lab` tidak lagi muncul pada daftar swap aktif.

Swap bawaan sistem, jika ada, harus tetap aktif.

## Checkpoint

Pastikan hanya swap file lab yang dinonaktifkan.

---

# TASK 11 — Cleanup Swap File

## Objective

Membersihkan file latihan setelah swap dinonaktifkan.

## Steps

### 1. Pastikan swap file sudah tidak aktif

```bash
swapon --show
```

Pastikan `/swap-lfcs-lab` tidak muncul.

### 2. Pastikan file masih ada

```bash
ls -lh /swap-lfcs-lab
```

### 3. Hapus file latihan

```bash
sudo rm /swap-lfcs-lab
```

### 4. Verifikasi

```bash
if [ -e /swap-lfcs-lab ]; then
    echo "File still exists"
else
    echo "Cleanup successful"
fi
```

## Expected Output

```text
Cleanup successful
```

### Final Verification

```bash
swapon --show
free -h
df -h /
```

Pastikan swap bawaan sistem tidak terganggu.

---

# TASK 12 — Optional: Inspect and Configure Swap Partition

## Objective

Memahami workflow konfigurasi swap partition.

**Task ini hanya dilakukan jika tersedia partisi khusus yang kosong dan sudah dipastikan aman.**

Jika tidak tersedia partisi khusus, cukup lakukan tahap inspection dan jangan melakukan perubahan.

## Steps

### 1. Inspect block devices

```bash
lsblk -f
```

### 2. Periksa swap aktif

```bash
swapon --show
```

### 3. Identifikasi partisi khusus

Pastikan partisi:
- Bukan root partition.
- Bukan boot partition.
- Tidak digunakan untuk filesystem penting.
- Memang disediakan khusus untuk latihan swap.

Jangan memilih partisi hanya berdasarkan ukuran atau nama device.

### 4. Initialize partition

Hanya setelah target dipastikan aman:

```bash
sudo mkswap /dev/DEVICE_PARTITION
```

Ganti `/dev/DEVICE_PARTITION` dengan device yang benar-benar telah diidentifikasi.

### 5. Activate partition

```bash
sudo swapon --verbose /dev/DEVICE_PARTITION
```

### 6. Verify

```bash
swapon --show
```

### 7. Disable partition

```bash
sudo swapoff /dev/DEVICE_PARTITION
```

### 8. Verify again

```bash
swapon --show
```

**Peringatan:** `mkswap` menulis metadata pada partisi target. Jangan menjalankan command tersebut pada partisi yang masih menyimpan data penting.

## Checkpoint

Jika tidak memiliki partisi khusus, tandai task ini sebagai `Skipped - No Dedicated Partition`. Itu bukan kegagalan lab.

---

# 5. Troubleshooting Guide

## Problem 1 — dd: Permission denied

Penyebab:
- User tidak memiliki akses untuk membuat file pada lokasi tersebut.

Solusi:

```bash
sudo dd if=/dev/zero of=/swap-lfcs-lab bs=1M count=512 status=progress
```

## Problem 2 — No space left on device

Penyebab:
- Kapasitas filesystem tidak mencukupi.

Pemeriksaan:

```bash
df -h /
```

Jangan mencoba membuat file dengan ukuran lebih besar dari kapasitas yang tersedia.

## Problem 3 — Swap file has insecure permissions

Periksa:

```bash
ls -l /swap-lfcs-lab
```

Solusi:

```bash
sudo chmod 600 /swap-lfcs-lab
```

## Problem 4 — swapon failed

Periksa:

```bash
sudo file /swap-lfcs-lab
```

```bash
ls -lh /swap-lfcs-lab
```

Pastikan file sudah diinisialisasi menggunakan `mkswap`.

## Problem 5 — Device or resource busy

Periksa:

```bash
swapon --show
```

Jangan menghapus file swap sebelum swap tersebut berhasil dinonaktifkan.

---

# 6. Production Relevance

Dalam pekerjaan Linux System Administration, DevOps, Cloud Engineering, dan SRE, swap management berguna untuk:

1. Memahami memory pressure pada Linux server.
2. Memeriksa apakah server menggunakan swap.
3. Menyiapkan swap file sesuai kebutuhan.
4. Mengamankan permission swap file.
5. Memahami perbedaan swap partition dan swap file.
6. Melakukan troubleshooting penggunaan memory.

Swap bukan pengganti RAM. Penggunaan swap yang berlebihan dapat menyebabkan penurunan performa karena storage lebih lambat daripada RAM.

---

# 7. Screenshot Documentation Guide

Ambil screenshot berdasarkan hasil aktual dari playground.

| Screenshot | Isi yang Harus Ditampilkan | Filename |
|---|---|---|
| 01 | Identitas user, hostname, OS | `01-linux-environment.png` |
| 02 | Output `free -h` dan `swapon --show` sebelum konfigurasi | `02-initial-memory-swap.png` |
| 03 | Output `lsblk` dan `df -h /` | `03-storage-inspection.png` |
| 04 | Proses pembuatan swap file menggunakan `dd` | `04-create-swap-file.png` |
| 05 | Permission `600` dari `stat` atau `ls -l` | `05-swap-permissions.png` |
| 06 | Output `mkswap` | `06-initialize-swap.png` |
| 07 | Output `swapon --show` setelah aktivasi | `07-active-swap.png` |
| 08 | Hasil verifikasi permission | `08-permission-verification.png` |
| 09 | Swap file tidak muncul setelah `swapoff` | `09-disable-swap.png` |
| 10 | Cleanup berhasil dan final verification | `10-final-verification.png` |

Tips:
- Gunakan screenshot terminal yang menampilkan command dan hasilnya.
- Jangan memotong bagian penting dari output.
- Pastikan tidak ada credential atau informasi sensitif yang terlihat.
- Jangan membuat screenshot hasil simulasi atau expected output.

---

# 8. Knowledge Check

1. Apa fungsi swap space pada Linux?
2. Apa perbedaan swap partition dan swap file?
3. Apa fungsi `mkswap`?
4. Apa perbedaan `swapon` dan `swapoff`?
5. Apa fungsi `/dev/zero`?
6. Apa arti `bs=1M count=512`?
7. Mengapa swap file harus memiliki permission `600`?
8. Bagaimana cara melihat swap yang sedang aktif?
9. Apakah Linux dapat menggunakan swap partition dan swap file secara bersamaan?
10. Mengapa swap yang diaktifkan secara manual tidak otomatis aktif setelah reboot?

---

# 9. Lab Completion Checklist

- [ ] Task 1 — Inspect Linux Environment
- [ ] Task 2 — Inspect Current Memory and Swap
- [ ] Task 3 — Inspect Disk Capacity and Existing Swap File
- [ ] Task 4 — Create a 512 MB Swap File
- [ ] Task 5 — Configure Swap File Permissions
- [ ] Task 6 — Initialize Swap File
- [ ] Task 7 — Activate Swap File
- [ ] Task 8 — Negative Test: Swap File Permissions
- [ ] Task 9 — Understand Multiple Swap Areas
- [ ] Task 10 — Disable Swap File
- [ ] Task 11 — Cleanup Swap File
- [ ] Task 12 — Optional Swap Partition

## 10. Status

**Lab Status:** Not Started

**Execution Method:**
- Kerjakan satu task terlebih dahulu.
- Kirim output terminal aktual.
- Tunggu review dan verifikasi.
- Setelah dinyatakan benar, lanjut ke task berikutnya.

README GitHub belum dibuat. Dokumentasi portfolio akan disusun setelah seluruh lab selesai berdasarkan hasil praktik dan screenshot aktual.
