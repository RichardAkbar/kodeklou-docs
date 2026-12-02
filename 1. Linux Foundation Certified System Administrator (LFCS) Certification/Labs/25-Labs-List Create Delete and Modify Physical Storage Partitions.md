
# Lab: List, Create, Delete and Modify Physical Storage Partitions

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Storage Management  
> **Level:** Beginner  
> **Topic:** List, Create, Delete and Modify Physical Storage Partitions  
> **Environment:** Linux / Ubuntu / KodeKloud Playground  
> **Tools:** lsblk, fdisk, cfdisk, Linux Block Devices  
> **Estimated Duration:** 90–120 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan pengelolaan physical storage partitions pada Linux.

Kita akan menggunakan disk tambahan khusus lab untuk melakukan beberapa aktivitas:

1. Memeriksa block devices.
2. Mengidentifikasi disk dan partition.
3. Memeriksa partition table menggunakan fdisk.
4. Membuat GPT partition table.
5. Membuat partition baru menggunakan cfdisk.
6. Mengubah ukuran partition.
7. Mengubah partition type.
8. Menghapus partition.
9. Mengurutkan partition.
10. Menyimpan perubahan partition table.
11. Memverifikasi hasil menggunakan lsblk.

Lab ini berfokus pada partition table. Kita tidak akan membuat filesystem atau melakukan mount karena hal tersebut merupakan materi lanjutan.

## 2. Scenario

Kamu bekerja sebagai Linux System Administrator.

Perusahaan menambahkan sebuah virtual disk berkapasitas 10 GiB pada Ubuntu server.

Disk tersebut akan dipersiapkan untuk kebutuhan storage baru dengan pembagian:

| Partition | Size | Purpose |
|---|---:|---|
| Partition 1 | 8 GiB | Linux filesystem |
| Partition 2 | 2 GiB | Linux swap |

Tugas kamu adalah memeriksa disk tambahan tersebut, membuat partition, mengubah konfigurasi partition, dan memverifikasi hasilnya.

## 3. Lab Architecture

```text
              UBUNTU LINUX SERVER
                      |
             +--------+--------+
             |                 |
             v                 v
        SYSTEM DISK        LAB DISK
          /dev/sda          /dev/sdb
             |                 |
             |                 |
        Existing OS       GPT Partition
                               |
                       +-------+-------+
                       |               |
                       v               v
                   /dev/sdb1       /dev/sdb2
                     8 GiB           2 GiB
                  Linux FS         Linux Swap
```

**Catatan:** Nama `/dev/sdb` hanya contoh. Disk target yang sebenarnya harus ditentukan dari output environment kamu.

## 4. Lab Objectives

Setelah menyelesaikan lab, kamu diharapkan mampu:

- Mengidentifikasi block devices menggunakan lsblk.
- Memeriksa partition table menggunakan fdisk.
- Memahami disk naming convention.
- Memeriksa sector size dan partition layout.
- Membuat GPT partition table.
- Membuat partition menggunakan cfdisk.
- Mengubah ukuran partition.
- Mengubah partition type.
- Menghapus partition.
- Menggunakan fitur Sort.
- Menyimpan perubahan menggunakan Write.
- Memverifikasi hasil menggunakan lsblk.

## 5. Prerequisites

Pastikan:

- Linux Ubuntu dapat diakses.
- Kamu memiliki sudo privileges.
- Tools `lsblk`, `fdisk`, dan `cfdisk` tersedia.
- Terdapat disk tambahan yang khusus digunakan untuk lab.
- Disk tambahan tidak berisi data penting.

Periksa ketersediaan tools:

```bash
command -v lsblk
command -v fdisk
command -v cfdisk
```

**Critical Storage Safety**

Jangan melakukan operasi partitioning pada:

- Disk yang berisi root filesystem `/`.
- Disk yang digunakan untuk boot.
- Disk yang berisi data penting.
- Disk yang sedang digunakan oleh service production.

Jangan menebak nama disk berdasarkan contoh dokumentasi.

Jika tidak tersedia disk tambahan, hentikan praktik pembuatan partition. Kita dapat mempelajari tampilan dan command terlebih dahulu tanpa mengubah disk sistem.

---

## 6. Task 1 — Inspect Linux Storage Environment

### Objective

Memeriksa environment Linux dan memastikan tools storage management tersedia.

### Steps

Periksa user:

```bash
whoami
```

Periksa hostname:

```bash
hostname
```

Periksa versi OS:

```bash
cat /etc/os-release
```

Periksa privilege:

```bash
sudo -l
```

Periksa tools:

```bash
command -v lsblk
command -v fdisk
command -v cfdisk
```

Periksa versi utilities:

```bash
lsblk --version
fdisk --version
cfdisk --version
```

### Expected Output

Contoh:

```text
/usr/bin/lsblk
/usr/sbin/fdisk
/usr/sbin/cfdisk
```

Path dapat berbeda tergantung distribusi Linux.

### Verification

Pastikan:

- Linux berjalan normal.
- lsblk tersedia.
- fdisk tersedia.
- cfdisk tersedia.
- Kamu mempunyai permission yang diperlukan.

### Checkpoint

Kirim output Task 1 untuk diperiksa sebelum melanjutkan.

---

## 7. Task 2 — List Block Devices Using lsblk

### Objective

Mengidentifikasi seluruh disk dan partition yang terdeteksi oleh Linux.

### Steps

Jalankan:

```bash
lsblk
```

Untuk menampilkan informasi lebih lengkap:

```bash
lsblk -o NAME,MAJ:MIN,RM,SIZE,RO,TYPE,MOUNTPOINTS
```

Periksa informasi filesystem:

```bash
lsblk -f
```

### Understanding Output

Contoh:

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   45G  0 disk
├─sda1   8:1    0    1M  0 part
├─sda2   8:2    0    2G  0 part /boot
└─sda3   8:3    0   43G  0 part
sdb      8:16   0   10G  0 disk
```

Pada contoh tersebut:

- `/dev/sda` adalah disk sistem.
- `/dev/sda1`, `/dev/sda2`, dan `/dev/sda3` adalah partition.
- `/dev/sdb` adalah disk tambahan yang belum memiliki partition.

### Verification

Identifikasi:

1. Disk yang digunakan sistem.
2. Disk tambahan.
3. Kapasitas setiap disk.
4. Partition yang sudah ada.
5. Mount point setiap partition.

### Checkpoint

Jangan memilih disk target sebelum output `lsblk` diperiksa.

---

## 8. Task 3 — Inspect Partition Table Using fdisk

### Objective

Memeriksa detail partition table dan memahami struktur disk.

### Steps

Tampilkan seluruh disk:

```bash
sudo fdisk --list
```

Jika disk tambahan sudah teridentifikasi, misalnya `/dev/sdb`, periksa secara khusus:

```bash
sudo fdisk --list /dev/sdb
```

Perhatikan informasi:

- Disk size.
- Disk model.
- Sector size.
- Disklabel type.
- Device.
- Start.
- End.
- Sectors.
- Partition type.

### Expected Output

Contoh untuk disk kosong:

```text
Disk /dev/sdb: 10 GiB
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
Disklabel type: gpt
```

Disk kosong mungkin belum menampilkan partition entries.

### Verification

Catat:

| Information | Result |
|---|---|
| Disk name | Sesuai output aktual |
| Disk size | Sesuai output aktual |
| Sector size | Sesuai output aktual |
| Partition table | GPT / MBR / belum tersedia |
| Existing partitions | Sesuai output aktual |

### Checkpoint

Pastikan disk yang akan digunakan memang disk tambahan dan bukan disk sistem.

---

## 9. Task 4 — Understand Disk Sectors

### Objective

Memahami hubungan antara sector size, starting sector, dan partition offset.

### Steps

Dari output fdisk, perhatikan:

```text
Sector size: 512 bytes
Starting sector: 2048
```

Hitung offset:

```text
512 × 2048 = 1,048,576 bytes
```

Konversi:

```text
1,048,576 bytes = 1 MiB
```

### Calculation

Gunakan rumus:

```text
Partition Start Offset =
Starting Sector × Sector Size
```

Jika sector size 4096 bytes:

```text
4096 × 2048 = 8,388,608 bytes
```

### Verification

Pastikan kamu memahami:

- Apa itu sector.
- Apa itu sector size.
- Apa arti starting sector.
- Mengapa partition pertama sering dimulai pada sector 2048.

### Checkpoint

Catat hasil perhitungan berdasarkan sector size aktual pada disk kamu.

---

## 10. Task 5 — Inspect cfdisk Interface

### Objective

Mengenal antarmuka interaktif cfdisk sebelum melakukan perubahan partition table.

### Steps

Gunakan disk tambahan yang sudah diverifikasi.

Contoh jika disk tambahan adalah `/dev/sdb`:

```bash
sudo cfdisk /dev/sdb
```

Jika muncul pilihan label, perhatikan pilihan:

- gpt
- dos
- sgi
- sun

Pilih GPT hanya jika disk memang disk kosong khusus lab dan kamu siap membuat partition table baru.

Jika belum yakin, tekan Quit dan jangan menyimpan perubahan.

### Understanding Interface

Menu yang umum tersedia:

| Menu | Function |
|---|---|
| New | Membuat partition |
| Delete | Menghapus partition |
| Resize | Mengubah ukuran partition |
| Type | Mengubah partition type |
| Sort | Mengurutkan partition |
| Write | Menyimpan perubahan |
| Quit | Keluar dari cfdisk |

### Verification

Pastikan kamu memahami navigasi:

- Up/Down untuk memilih partition atau free space.
- Left/Right untuk berpindah menu.
- Enter untuk memilih menu.

### Checkpoint

Jika disk target belum dikonfirmasi aman, cukup keluar menggunakan Quit.

---

## 11. Task 6 — Create GPT Partition Table

### Objective

Membuat GPT partition table pada disk tambahan khusus lab.

### Important

Task ini hanya dilakukan setelah disk target dikonfirmasi sebagai disk kosong yang aman digunakan.

Jika disk sudah mempunyai partition table atau berisi data, jangan membuat label baru tanpa memastikan data dan konfigurasi sebelumnya memang boleh dihapus.

### Steps

Buka cfdisk:

```bash
sudo cfdisk /dev/sdb
```

Ganti `/dev/sdb` dengan disk lab yang sudah diverifikasi.

Jika disk kosong dan cfdisk meminta label:

1. Pilih GPT.
2. Tekan Enter.
3. Periksa kapasitas disk.
4. Pastikan seluruh kapasitas ditampilkan sebagai free space.

### Expected Result

```text
Disk: /dev/sdb
Label: gpt

Free space
```

### Verification

Keluar dengan Quit jika belum membuat partition.

Periksa:

```bash
sudo fdisk --list /dev/sdb
```

Pastikan partition table menggunakan GPT.

---

## 12. Task 7 — Create First Partition

### Objective

Membuat partition pertama dengan ukuran 8 GiB.

### Scenario

Disk tambahan memiliki kapasitas 10 GiB.

Target:

```text
/dev/sdb1 = 8 GiB
Type = Linux filesystem
```

### Steps

Buka:

```bash
sudo cfdisk /dev/sdb
```

Lakukan:

1. Pilih free space.
2. Pilih New.
3. Masukkan ukuran `8G`.
4. Tekan Enter.
5. Periksa hasil partition.

### Expected Result

Contoh:

```text
Device       Size  Type
/dev/sdb1     8G   Linux filesystem
Free space    2G
```

### Verification

Periksa layout di cfdisk.

**Penting:** Perubahan belum diterapkan sampai kamu memilih Write dan mengonfirmasi.

Jika disk target dan hasilnya belum diperiksa, pilih Quit untuk membatalkan perubahan.

---

## 13. Task 8 — Create Second Partition

### Objective

Menggunakan sisa free space untuk membuat partition kedua.

### Scenario

```text
Disk Size: 10 GiB

Partition 1: 8 GiB
Free Space: 2 GiB
```

### Steps

Di dalam cfdisk:

1. Pilih sisa free space.
2. Pilih New.
3. Masukkan ukuran `2G`.
4. Tekan Enter.
5. Periksa partition layout.

### Expected Result

```text
Device       Size  Type
/dev/sdb1     8G   Linux filesystem
/dev/sdb2     2G   Linux filesystem
```

### Verification

Pastikan total ukuran partition sesuai kapasitas disk.

Catatan: Pada tahap ini, partition kedua masih menggunakan default Linux filesystem type. Kita akan mengubahnya menjadi Linux swap pada task berikutnya.

---

## 14. Task 9 — Change Partition Type to Linux Swap

### Objective

Mengubah partition kedua menjadi Linux swap type.

### Steps

Di dalam cfdisk:

1. Pilih `/dev/sdb2`.
2. Pilih Type.
3. Cari Linux swap.
4. Pilih Linux swap.
5. Tekan Enter.
6. Periksa kembali partition type.

### Expected Result

```text
Device       Size  Type
/dev/sdb1     8G   Linux filesystem
/dev/sdb2     2G   Linux swap
```

### Understanding

Linux swap partition merupakan partition yang ditandai untuk penggunaan swap.

Mengubah partition type saja belum menginisialisasi swap space.

Untuk menginisialisasi swap, terdapat perintah lain seperti `mkswap`, tetapi hal tersebut tidak menjadi tujuan task ini.

### Verification

Pastikan partition kedua menampilkan Linux swap sebagai type.

---

## 15. Task 10 — Commit Partition Changes

### Objective

Menyimpan perubahan partition table yang sudah dibuat.

### Steps

Sebelum menyimpan, periksa:

- Disk target benar.
- Partition pertama berukuran 8 GiB.
- Partition kedua berukuran 2 GiB.
- Partition kedua bertipe Linux swap.
- Tidak ada partition sistem yang diubah.

Jika semua sudah benar:

1. Pilih Write.
2. Ketik `Yes` saat diminta konfirmasi.
3. Tunggu hingga perubahan berhasil diterapkan.
4. Pilih Quit.

### Expected Output

Contoh:

```text
The partition table has been altered.
```

### Verification

Jalankan:

```bash
lsblk
```

Periksa partition table:

```bash
sudo fdisk --list /dev/sdb
```

### Expected Layout

```text
sdb
├─sdb1  8G  part
└─sdb2  2G  part
```

Pastikan disk dan partition sesuai hasil yang direncanakan.

---

## 16. Task 11 — Understand Partition Resize

### Objective

Memahami proses mengubah ukuran partition menggunakan cfdisk.

### Scenario

Kita ingin mengubah layout disk menjadi:

```text
Before:

Partition 1: 8 GiB
Partition 2: 2 GiB

After:

Partition 1: 4 GiB
Partition 2: 2 GiB
Free Space: 4 GiB
```

### Important Safety Note

Resize partition table tidak otomatis melakukan resize filesystem.

Task ini hanya boleh dilakukan pada disk lab khusus yang tidak memiliki filesystem atau data yang perlu dipertahankan.

Jangan melakukan resize pada partition sistem atau partition yang sedang digunakan.

### Steps

Buka:

```bash
sudo cfdisk /dev/sdb
```

Lakukan:

1. Pilih partition pertama.
2. Pilih Resize.
3. Masukkan ukuran baru `4G`.
4. Periksa free space.
5. Pastikan partition kedua tetap berada pada posisi yang aman dan tidak tertimpa.

### Expected Layout

```text
Partition 1: 4 GiB
Free Space: 4 GiB
Partition 2: 2 GiB
```

Jika hasil tidak sesuai, gunakan Quit untuk membatalkan perubahan.

### Verification

Jangan commit sebelum hasil perubahan diperiksa.

---

## 17. Task 12 — Create Additional Partition from Free Space

### Objective

Menggunakan free space yang tersedia setelah resize untuk membuat partition tambahan.

### Scenario

Setelah partition pertama diperkecil:

```text
Partition 1: 4 GiB
Free Space: 4 GiB
Partition 2: 2 GiB
```

Kita akan menggunakan free space 4 GiB untuk partition tambahan.

### Steps

Di dalam cfdisk:

1. Pilih free space.
2. Pilih New.
3. Masukkan ukuran `4G`.
4. Tekan Enter.
5. Periksa partition layout.

### Expected Result

```text
Disk: 10 GiB

Partition 1: 4 GiB
Partition 2: 2 GiB
Partition 3: 4 GiB
```

Nomor partition dapat berbeda berdasarkan urutan pembuatannya.

### Verification

Pastikan:

- Total kapasitas tidak melebihi kapasitas disk.
- Tidak ada overlap.
- Tidak ada partition penting yang berubah.

Jika benar, simpan dengan Write dan konfirmasi.

---

## 18. Task 13 — Understand Partition Sorting

### Objective

Memahami bagaimana cfdisk mengurutkan partition berdasarkan posisi fisik pada disk.

### Steps

Buka:

```bash
sudo cfdisk /dev/sdb
```

Periksa urutan partition.

Jika tersedia urutan yang tidak sesuai posisi fisiknya:

1. Pilih menu Sort.
2. Tekan Enter.
3. Periksa kembali urutan partition.
4. Bandingkan dengan starting sector.

### Understanding

Nomor partition tidak selalu menunjukkan posisi fisiknya.

Partition dapat diberi nomor berdasarkan urutan pembuatan.

Sort membantu mengurutkan tampilan berdasarkan posisi partition pada disk.

### Verification

Periksa:

```bash
sudo fdisk --list /dev/sdb
```

Bandingkan nilai Start dan End setiap partition.

---

## 19. Task 14 — Delete a Partition

### Objective

Menghapus partition yang dibuat khusus untuk latihan.

### Important

Pastikan partition yang akan dihapus benar-benar partition lab.

Jangan menghapus partition yang berisi data penting atau filesystem aktif.

### Steps

Buka:

```bash
sudo cfdisk /dev/sdb
```

Lakukan:

1. Pilih partition tambahan yang dibuat pada Task 12.
2. Pilih Delete.
3. Periksa kembali free space.
4. Pastikan partition lain tetap tersedia.

### Expected Result

Partition tambahan akan berubah menjadi free space.

### Verification

Periksa layout sebelum menyimpan.

Jika sudah benar, pilih Write dan konfirmasi.

Jika salah memilih partition, gunakan Quit sebelum menyimpan.

---

## 20. Task 15 — Final Partition Verification

### Objective

Memastikan partition table sudah sesuai dengan konfigurasi akhir.

### Commands

List block devices:

```bash
lsblk
```

Tampilkan filesystem information:

```bash
lsblk -f
```

Periksa partition table:

```bash
sudo fdisk --list /dev/sdb
```

### Expected Result

Informasi yang ditampilkan harus sesuai dengan perubahan terakhir yang kamu simpan.

Periksa:

- Disk name.
- Disk capacity.
- Partition number.
- Partition size.
- Partition type.
- Starting sector.
- Ending sector.

### Checkpoint

Catat layout akhir disk lab.

---

## 21. Task 16 — Troubleshooting

### Objective

Memahami masalah yang mungkin muncul saat mengelola partition.

### Case 1 — cfdisk Not Found

Periksa:

```bash
command -v cfdisk
```

Jika package tidak tersedia pada Ubuntu:

```bash
sudo apt update
sudo apt install fdisk
```

### Case 2 — Permission Denied

Gunakan privilege yang sesuai:

```bash
sudo cfdisk /dev/sdb
```

### Case 3 — Disk Not Found

Periksa:

```bash
lsblk
```

Pastikan disk benar-benar terdeteksi oleh sistem.

### Case 4 — Wrong Partition Layout

Jangan memilih Write.

Pilih Quit untuk membatalkan perubahan yang belum disimpan.

### Case 5 — Partition Not Visible After Write

Periksa:

```bash
lsblk
```

Kemudian:

```bash
sudo fdisk --list
```

Jika kernel belum memperbarui informasi partition, periksa kondisi disk dan pesan kernel sebelum melakukan tindakan lebih lanjut.

### Troubleshooting Checklist

- [ ] Disk terdeteksi.
- [ ] Disk target benar.
- [ ] Partition table sesuai.
- [ ] Sector size diketahui.
- [ ] Ukuran partition sesuai.
- [ ] Partition type sesuai.
- [ ] Perubahan sudah disimpan.
- [ ] Hasil diverifikasi menggunakan lsblk.

---

## 22. Task 17 — Cleanup and Final Audit

### Objective

Melakukan pemeriksaan akhir dan memastikan konfigurasi storage tetap aman.

### Steps

Periksa seluruh block devices:

```bash
lsblk
```

Periksa partition table:

```bash
sudo fdisk --list
```

Periksa mount points:

```bash
findmnt
```

Pastikan tidak ada partition sistem yang berubah.

### Cleanup Policy

Untuk lab ini, disk khusus lab boleh dibiarkan memiliki partition table hasil praktik.

Jangan menghapus seluruh partition hanya untuk mengembalikan disk menjadi kosong jika tidak ada kebutuhan.

Jika disk akan digunakan kembali, penghapusan partition hanya boleh dilakukan setelah memastikan:

- Disk memang milik lab.
- Tidak ada data yang dibutuhkan.
- Tidak ada filesystem yang sedang digunakan.
- Tidak ada service yang menggunakan disk tersebut.

---

## 23. Troubleshooting Reference

| Problem | Possible Cause | Solution |
|---|---|---|
| Disk tidak muncul | Disk belum terdeteksi | Periksa `lsblk` |
| Permission denied | Tidak menggunakan privilege root | Gunakan sudo |
| Partition table tidak dikenali | Label belum dibuat atau format tidak dikenali | Periksa menggunakan fdisk |
| Partition size salah | Input ukuran atau free space salah | Periksa kembali cfdisk |
| Partition number tidak sesuai | Urutan pembuatan berbeda | Periksa Sort |
| Partition type salah | Salah memilih Type | Ubah melalui cfdisk |
| Perubahan tidak tersimpan | Belum memilih Write | Periksa kembali dan commit jika aman |
| Data tidak dapat diakses | Partition diubah atau dihapus | Hentikan perubahan dan evaluasi kondisi disk |

## 24. Production Relevance

### DevOps Engineer

- Memahami storage layout server.
- Memeriksa disk sebelum deployment.
- Menyiapkan storage untuk aplikasi.

### Cloud Engineer

- Memahami virtual block storage.
- Mengelola disk tambahan pada virtual machine.
- Memahami hubungan disk dan partition.

### System Administrator

- Membuat dan mengelola partition.
- Memeriksa disk dan kapasitas storage.
- Menyiapkan partition untuk kebutuhan sistem.

### Site Reliability Engineer (SRE)

- Memeriksa storage ketika troubleshooting.
- Memahami risiko perubahan partition.
- Menjaga keandalan storage server.

## 25. Screenshot Documentation Guide

Ambil screenshot berdasarkan hasil praktik aktual.

| No. | Filename | What to Capture |
|---|---|---|
| 1 | 01-environment-inspection.png | OS dan tools storage |
| 2 | 02-lsblk-initial.png | Block devices sebelum perubahan |
| 3 | 03-fdisk-initial.png | Partition table awal |
| 4 | 04-cfdisk-interface.png | Tampilan cfdisk |
| 5 | 05-gpt-partition-table.png | GPT partition table |
| 6 | 06-first-partition.png | Partition pertama |
| 7 | 07-second-partition.png | Partition kedua |
| 8 | 08-swap-partition-type.png | Linux swap partition type |
| 9 | 09-partition-resize.png | Hasil resize |
| 10 | 10-partition-sorting.png | Hasil sorting |
| 11 | 11-partition-deletion.png | Hasil penghapusan partition tambahan |
| 12 | 12-final-lsblk.png | Layout akhir |
| 13 | 13-final-fdisk.png | Partition table akhir |

Jangan mengambil screenshot contoh dokumentasi sebagai bukti praktik. Gunakan output terminal dari environment kamu sendiri.

## 26. Lab Completion Checklist

- [ ] Task 1: Inspect Linux Storage Environment
- [ ] Task 2: List Block Devices Using lsblk
- [ ] Task 3: Inspect Partition Table Using fdisk
- [ ] Task 4: Understand Disk Sectors
- [ ] Task 5: Inspect cfdisk Interface
- [ ] Task 6: Create GPT Partition Table
- [ ] Task 7: Create First Partition
- [ ] Task 8: Create Second Partition
- [ ] Task 9: Change Partition Type to Linux Swap
- [ ] Task 10: Commit Partition Changes
- [ ] Task 11: Understand Partition Resize
- [ ] Task 12: Create Additional Partition
- [ ] Task 13: Understand Partition Sorting
- [ ] Task 14: Delete a Partition
- [ ] Task 15: Final Partition Verification
- [ ] Task 16: Troubleshooting
- [ ] Task 17: Cleanup and Final Audit
- [ ] Screenshot Documentation Completed

---

**Lab Status:** Not Started

**Next Step:** Begin Task 1 — Inspect Linux Storage Environment.

**Important:** Praktikkan satu task terlebih dahulu. Kirim output terminal aktual untuk diperiksa sebelum melanjutkan ke task berikutnya.
