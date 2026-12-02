
# LFCS — Create and Configure File Systems

## 1. Informasi Materi

| Detail | Keterangan |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Linux Storage Management |
| Topic | Create and Configure File Systems |
| Level | Beginner – Intermediate |
| Environment | Linux / Ubuntu / Red Hat |
| Tools | mkfs, mkfs.xfs, mkfs.ext4, xfs_admin, tune2fs, fdisk, cfdisk |
| Status | Theory |

---

## 2. Overview

Filesystem merupakan struktur yang digunakan sistem operasi untuk mengatur dan menyimpan file serta direktori pada storage partition.

Sebelum partisi dapat digunakan untuk menyimpan file dan direktori, kita perlu membuat filesystem di dalam partisi tersebut.

Materi ini membahas dua filesystem populer:

1. **XFS** — secara default digunakan oleh Red Hat operating systems dalam konteks materi.
2. **ext4** — secara default umum digunakan oleh Ubuntu.

Pilihan default tersebut dapat berubah mengikuti perkembangan versi sistem operasi.

[Dokumentasi] [Transcript]

---

## 3. Understanding Filesystem

Filesystem bertanggung jawab mengatur bagaimana data disimpan dan diakses pada sebuah partisi.

Contoh sederhana:

```text
Physical Disk
     |
     +-- Partition 1
     |      |
     |      +-- XFS Filesystem
     |
     +-- Partition 2
            |
            +-- ext4 Filesystem
```

Dalam contoh tersebut:
- Partition 1 menggunakan XFS.
- Partition 2 menggunakan ext4.

Partisi harus memiliki filesystem sebelum dapat digunakan untuk menyimpan file dan direktori seperti filesystem Linux pada umumnya.

**Penting:** Membuat filesystem pada partisi dapat menghapus atau menimpa struktur data yang sebelumnya ada. Selalu pastikan target partisi benar dan tidak berisi data penting.

[Dokumentasi] [Transcript]

---

## 4. Creating an XFS File System

### 4.1 Understanding mkfs

`mkfs` merupakan singkatan dari **make filesystem**.

Command ini digunakan untuk membuat filesystem pada sebuah device atau partisi.

Untuk membuat XFS:

```bash
sudo mkfs.xfs /dev/sdb1
```

Keterangan:
- `mkfs`: utility untuk membuat filesystem.
- `.xfs`: jenis filesystem yang akan dibuat.
- `/dev/sdb1`: partisi target.

`/dev/sdb1` adalah contoh dari materi, bukan nama device yang harus digunakan pada semua sistem.

### 4.2 Creating ext4

Untuk membuat filesystem ext4, gunakan:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Perbedaan utamanya adalah suffix filesystem:

| Command | Filesystem |
|---|---|
| `mkfs.xfs` | XFS |
| `mkfs.ext4` | ext4 |

### 4.3 Inspecting Available Options

Untuk melihat opsi konfigurasi XFS:

```bash
man mkfs.xfs
```

Manual page menyediakan berbagai parameter yang dapat digunakan untuk menyesuaikan filesystem.

Contoh parameter yang dibahas:
- Label filesystem.
- Inode size.
- Log device.

[Dokumentasi] [Transcript]

---

## 5. Configuring XFS Filesystem

### 5.1 Set Filesystem Label

Filesystem label adalah nama atau identitas yang diberikan kepada filesystem agar lebih mudah dikenali.

Untuk membuat XFS dengan label `BackupVolume`:

```bash
sudo mkfs.xfs -L "BackupVolume" /dev/sdb1
```

Keterangan:
- `-L`: menentukan filesystem label.
- `BackupVolume`: label yang akan diberikan.
- `/dev/sdb1`: target partisi.

Menurut materi, label XFS memiliki batas panjang maksimal 12 karakter.

Contoh label:
- `BackupVolume`
- `FirstFS`
- `DataVolume`

### 5.2 Configure Inode Size

Inode menyimpan metadata tentang file, misalnya informasi atribut dan waktu pembuatan file.

Untuk menggunakan inode size sebesar 512 bytes:

```bash
sudo mkfs.xfs -i size=512 /dev/sdb1
```

Keterangan:
- `-i`: opsi konfigurasi inode.
- `size=512`: ukuran inode 512 bytes.

### 5.3 Combine Multiple Options

Beberapa opsi dapat digabung dalam satu command.

Contoh:

```bash
sudo mkfs.xfs -f -i size=512 -L "BackupVolume" /dev/sdb1
```

Keterangan:

| Option | Fungsi |
|---|---|
| `-f` | Force overwrite filesystem yang sudah ada |
| `-i size=512` | Mengatur inode size |
| `-L` | Mengatur filesystem label |

**Peringatan:** Opsi `-f` memaksa pembuatan filesystem dan dapat menimpa filesystem yang sudah ada. Jangan menggunakannya tanpa memastikan target benar-benar boleh dihapus.

[Dokumentasi] [Transcript]

---

## 6. Handling Existing XFS Filesystems

Ketika filesystem sudah ada, `mkfs.xfs` dapat menampilkan peringatan.

Contoh:

```text
mkfs.xfs: /dev/sdb1 appears to contain an existing filesystem (xfs).
mkfs.xfs: Use the -f option to force overwrite.
```

Peringatan ini membantu mencegah administrator secara tidak sengaja menimpa filesystem yang sudah ada.

Jika memang ingin mengganti filesystem, administrator harus memastikan data lama tidak lagi dibutuhkan sebelum menggunakan `-f`.

**Production practice:** Jangan menganggap warning sebagai sesuatu yang harus langsung dilewati. Periksa dahulu device, mount status, dan kepemilikan data.

[Dokumentasi] [Transcript]

---

## 7. XFS Administrative Utilities

XFS memiliki beberapa administrative utilities untuk mengelola filesystem.

Salah satunya adalah `xfs_admin`.

### 7.1 Display Current XFS Label

```bash
sudo xfs_admin -l /dev/sdb1
```

Opsi:
- `-l` lowercase: menampilkan label saat ini.

### 7.2 Change XFS Label

```bash
sudo xfs_admin -L "FirstFS" /dev/sdb1
```

Opsi:
- `-L` uppercase: mengubah label.

Perhatikan perbedaan huruf besar dan kecil:

| Option | Fungsi |
|---|---|
| `-l` | Display label |
| `-L` | Change label |

[Dokumentasi] [Transcript]

---

## 8. Creating and Configuring ext4 Filesystem

ext4 merupakan filesystem yang umum digunakan pada Ubuntu.

Untuk mempelajari opsi konfigurasi:

```bash
man mkfs.ext4
```

Manual tersebut menampilkan informasi dari program `mke2fs`.

### 8.1 Understanding mkfs.ext4 and mke2fs

Dalam materi, dijelaskan bahwa:
- `mkfs.ext4` menggunakan program `mke2fs`.
- Keduanya mengarah ke program yang sama untuk pembuatan ext filesystem.

Nama `mke2fs` merupakan nama asli utility yang menangani pembuatan filesystem ext sejak versi ext2.

### 8.2 Create ext4 Filesystem

Untuk membuat ext4 dengan pengaturan default:

```bash
sudo mkfs.ext4 /dev/sdb2
```

Contoh output:

```text
mke2fs 1.47.0
Creating filesystem with 1048576 4k blocks and 262144 inodes
Filesystem UUID: 6e7208b3-74f9-4e65-933a-c3e05fcfe53c
Superblock backups stored on blocks:
  32768, 98304, 163840, 229376
Allocating group tables: done
Writing inode tables: done
Creating journal: done
Writing superblocks and filesystem accounting information: done
```

Output menunjukkan proses pembuatan filesystem, termasuk:
- Block allocation.
- Inode tables.
- Journal.
- Superblock.

UUID yang dihasilkan akan berbeda pada setiap filesystem.

[Dokumentasi] [Transcript]

---

## 9. Understanding Inodes in ext4

Inode merupakan struktur data yang digunakan filesystem ext untuk menyimpan metadata file dan direktori.

Setiap file dan direktori menggunakan inode.

### 9.1 Why Inodes Matter

Bayangkan sebuah filesystem memiliki:
- Ruang disk yang masih tersedia.
- Jumlah inode yang sudah habis.

Dalam kondisi tersebut, sistem dapat gagal membuat file baru meskipun kapasitas disk masih tersedia.

Penyebabnya adalah setiap file atau direktori membutuhkan inode.

### 9.2 Configure Number of Inodes

Untuk menentukan jumlah inode secara spesifik:

```bash
sudo mkfs.ext4 -N 500000 /dev/sdb2
```

Keterangan:
- `-N`: menentukan jumlah inode.
- `500000`: jumlah inode yang diminta.

Konfigurasi ini berguna pada filesystem yang diperkirakan akan menyimpan banyak file kecil.

**Catatan:** Jumlah inode perlu direncanakan sesuai kebutuhan workload. Jangan mengubah filesystem produksi hanya berdasarkan contoh angka dari materi.

[Dokumentasi] [Transcript]

---

## 10. Managing ext4 Filesystem Properties

Utility yang digunakan untuk mengelola properti ext4 adalah `tune2fs`.

### 10.1 Display Current Properties

```bash
sudo tune2fs -l /dev/sdb2
```

Opsi:
- `-l` lowercase: menampilkan informasi dan properti filesystem.

Informasi yang dapat diperiksa mencakup konfigurasi filesystem seperti:
- Filesystem state.
- UUID.
- Block count.
- Inode count.
- Filesystem features.

### 10.2 Change Filesystem Label

Materi menjelaskan bahwa `tune2fs` dapat digunakan untuk mengubah properti ext4, termasuk label.

Contoh label yang digunakan dalam demonstrasi adalah:

```text
SecondFS
```

Dokumentasi tidak mencantumkan command lengkap untuk mengubah label tersebut. Detail opsi dapat diperiksa melalui manual:

```bash
man tune2fs
```

Dalam praktik, perhatikan perbedaan opsi untuk menampilkan dan mengubah label.

[Dokumentasi] [Transcript]

---

## 11. Verify Filesystem Types and Labels

Setelah filesystem dibuat dan label dikonfigurasi, kita perlu melakukan verifikasi.

Materi menggunakan `cfdisk` untuk memeriksa device `/dev/sdb`.

Tujuan pemeriksaan:
- Memastikan filesystem XFS sudah dibuat.
- Memastikan filesystem ext4 sudah dibuat.
- Memastikan label sesuai konfigurasi.

Contoh hasil demonstrasi:

| Partition | Filesystem | Label |
|---|---|---|
| `/dev/sdb1` | XFS | FirstFS |
| `/dev/sdb2` | ext4 | SecondFS |

Kombinasi ini merupakan contoh demonstrasi materi.

Jangan mengasumsikan bahwa partisi pada sistem latihan memiliki nama atau konfigurasi yang sama.

[Dokumentasi] [Transcript]

---

## 12. Important Commands Summary

| Command | Fungsi |
|---|---|
| `mkfs.xfs /dev/sdb1` | Membuat XFS filesystem |
| `mkfs.ext4 /dev/sdb2` | Membuat ext4 filesystem |
| `man mkfs.xfs` | Membaca opsi konfigurasi XFS |
| `man mkfs.ext4` | Membaca opsi konfigurasi ext4 |
| `mkfs.xfs -L "BackupVolume" /dev/sdb1` | Membuat XFS dengan label |
| `mkfs.xfs -i size=512 /dev/sdb1` | Mengatur inode size XFS |
| `mkfs.xfs -f ...` | Memaksa overwrite filesystem XFS |
| `xfs_admin -l /dev/sdb1` | Menampilkan label XFS |
| `xfs_admin -L "FirstFS" /dev/sdb1` | Mengubah label XFS |
| `mkfs.ext4 -N 500000 /dev/sdb2` | Menentukan jumlah inode ext4 |
| `tune2fs -l /dev/sdb2` | Menampilkan properti ext4 |
| `cfdisk /dev/sdb` | Memeriksa partisi dan informasi filesystem melalui interface cfdisk |

---

## 13. Troubleshooting

### Problem 1 — Existing Filesystem Detected

Contoh:

```text
appears to contain an existing filesystem
```

Penyebab:
- Partisi sudah memiliki filesystem.

Tindakan:
1. Jangan langsung menggunakan `-f`.
2. Identifikasi partisi.
3. Periksa apakah filesystem sedang digunakan.
4. Pastikan data boleh dihapus sebelum melakukan format ulang.

### Problem 2 — Cannot Create New Files Despite Free Disk Space

Salah satu kemungkinan penyebab pada ext4 adalah inode sudah habis.

Periksa informasi inode melalui:

```bash
df -i
```

Materi menjelaskan bahwa jumlah inode dapat direncanakan menggunakan opsi `-N` saat membuat filesystem.

### Problem 3 — Wrong Filesystem Label

Untuk XFS, periksa label:

```bash
sudo xfs_admin -l /dev/sdb1
```

Untuk ext4, periksa properti:

```bash
sudo tune2fs -l /dev/sdb2
```

---

## 14. Production Relevance

Pemahaman filesystem sangat penting dalam pekerjaan:

### Linux System Administration
- Membuat filesystem pada storage partition.
- Mengelola filesystem properties.
- Memastikan filesystem sesuai kebutuhan server.

### DevOps Engineering
- Menyiapkan storage untuk aplikasi.
- Memahami karakteristik filesystem yang digunakan oleh server.
- Melakukan troubleshooting storage.

### Cloud Engineering
- Mengelola filesystem pada disk atau volume yang terpasang ke virtual machine.
- Menyiapkan volume untuk kebutuhan aplikasi dan data.

### SRE
- Menganalisis masalah kapasitas disk dan inode.
- Memahami metadata filesystem.
- Mengidentifikasi risiko akibat salah konfigurasi storage.

---

## 15. Knowledge Check

1. Apa fungsi filesystem pada sebuah partisi?
2. Apa perbedaan XFS dan ext4 dalam materi ini?
3. Apa fungsi command `mkfs`?
4. Apa perbedaan `mkfs.xfs` dan `mkfs.ext4`?
5. Apa fungsi opsi `-L`?
6. Apa fungsi opsi `-i size=512` pada XFS?
7. Apa risiko menggunakan opsi `-f`?
8. Apa fungsi `xfs_admin`?
9. Apa fungsi `tune2fs`?
10. Apa yang dimaksud dengan inode?
11. Mengapa sistem dapat gagal membuat file meskipun disk masih memiliki free space?
12. Apa fungsi opsi `-N` pada `mkfs.ext4`?

---

## 16. Completion Checklist

- [ ] Memahami konsep filesystem.
- [ ] Memahami perbedaan XFS dan ext4.
- [ ] Memahami fungsi `mkfs`.
- [ ] Memahami cara membuat XFS.
- [ ] Memahami cara membuat ext4.
- [ ] Memahami konfigurasi filesystem label.
- [ ] Memahami inode size pada XFS.
- [ ] Memahami risiko opsi `-f`.
- [ ] Memahami utility `xfs_admin`.
- [ ] Memahami inode pada ext4.
- [ ] Memahami opsi `-N`.
- [ ] Memahami utility `tune2fs`.
- [ ] Memahami cara memverifikasi filesystem dan label.

## 17. Status Pembelajaran

**Current Status:** Theory — Not Started

Setelah selesai mempelajari materi dan menjawab Knowledge Check, beri tahu saya.

Tahap berikutnya adalah Hands-on Lab untuk membuat dan mengonfigurasi XFS serta ext4 secara langsung pada partisi khusus yang aman.
