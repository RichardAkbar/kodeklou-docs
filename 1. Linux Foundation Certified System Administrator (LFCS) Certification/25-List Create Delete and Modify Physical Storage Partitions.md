
# Theory: List, Create, Delete and Modify Physical Storage Partitions

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Storage Management  
> **Level:** Beginner  
> **Topic:** List, Create, Delete and Modify Physical Storage Partitions  
> **Environment:** Linux / Ubuntu / KodeKloud Playground  
> **Tools:** lsblk, fdisk, cfdisk, Linux Block Devices  
> **Estimated Duration:** 60–90 minutes  
> **Status:** Not Started

---

## 1. Learning Overview

Pada materi ini, kita akan mempelajari cara mengelola physical storage partitions pada Linux.

Partitioning adalah proses membagi satu physical storage device menjadi beberapa bagian yang disebut partitions.

Sebagai contoh, sebuah SSD berkapasitas 2 TB dapat dibagi menjadi dua partition:

- 1 TB untuk Windows dengan filesystem NTFS.
- 1 TB untuk Ubuntu dengan filesystem EXT4.

Dengan partitioning, setiap sistem operasi dapat menggunakan bagian storage yang berbeda.

Pada Linux, kita dapat memeriksa dan mengelola partition menggunakan beberapa utilities, seperti:

- `lsblk`
- `fdisk`
- `cfdisk`

Kita juga akan mempelajari partition table, perbedaan GPT dan MBR, disk sectors, serta proses membuat, menghapus, mengubah ukuran, dan mengubah partition type.

## 2. Learning Objectives

Setelah menyelesaikan materi ini, diharapkan mampu:

1. Memahami konsep physical storage dan partitioning.
2. Memahami block devices pada Linux.
3. Mengidentifikasi disk dan partition menggunakan `lsblk`.
4. Memahami penamaan disk dan partition di Linux.
5. Memeriksa partition table menggunakan `fdisk`.
6. Memahami disk sectors dan sector size.
7. Memahami konsep partition table.
8. Menjelaskan perbedaan GPT dan MBR.
9. Menggunakan `cfdisk` untuk mengelola partition.
10. Membuat partition baru.
11. Mengubah ukuran partition.
12. Menghapus partition.
13. Mengubah partition type.
14. Memahami proses menyimpan perubahan partition table.
15. Memverifikasi hasil perubahan menggunakan `lsblk`.

## 3. Understanding Disk Partitioning

### 3.1 What is Partitioning?

Partitioning adalah proses membagi satu physical storage device menjadi beberapa logical sections.

Setiap partition dapat digunakan untuk kebutuhan yang berbeda.

Contoh:

Sebuah SSD berkapasitas 2 TB akan digunakan untuk Windows dan Ubuntu.

```text
             2 TB SSD
                 |
        +--------+--------+
        |                 |
        v                 v
     1 TB              1 TB
   Partition 1       Partition 2
        |                 |
        v                 v
     Windows            Ubuntu
      NTFS                EXT4
```

Keuntungan partitioning:

- Memisahkan storage berdasarkan kebutuhan.
- Memungkinkan beberapa sistem operasi menggunakan satu disk.
- Memisahkan data dan sistem operasi.
- Mengatur penggunaan storage dengan lebih terstruktur.

### 3.2 Partition and Filesystem

Partition dan filesystem merupakan dua konsep yang berbeda.

| Component | Function |
|---|---|
| Disk | Physical atau virtual storage device |
| Partition | Bagian dari sebuah disk |
| Filesystem | Struktur untuk menyimpan dan mengelola file |
| Mount Point | Lokasi filesystem diakses dalam Linux |

Contoh:

- `/dev/sda1` adalah partition.
- EXT4 adalah filesystem.
- `/mnt/data` dapat digunakan sebagai mount point.

Memiliki partition tidak otomatis berarti partition tersebut sudah memiliki filesystem atau sudah di-mount.

## 4. Understanding Linux Block Devices

### 4.1 What are Block Devices?

Block Device adalah perangkat yang menyimpan atau membaca data dalam bentuk blok.

Contoh block devices:

- Hard Disk Drive (HDD).
- Solid State Drive (SSD).
- Virtual Disk.
- USB Storage.
- NVMe Storage.

Linux menampilkan perangkat storage melalui direktori:

```bash
/dev
```

Contoh:

```text
/dev/sda
/dev/sda1
/dev/sda2
/dev/sdb
/dev/sdb1
```

Penjelasan:

| Device | Meaning |
|---|---|
| `/dev/sda` | Disk pertama |
| `/dev/sda1` | Partition pertama pada disk pertama |
| `/dev/sda2` | Partition kedua pada disk pertama |
| `/dev/sdb` | Disk kedua |
| `/dev/sdb1` | Partition pertama pada disk kedua |

Linux menggunakan device files untuk merepresentasikan perangkat storage.

### 4.2 Disk Naming Convention

Pada sistem yang menggunakan nama perangkat SCSI/SATA, penamaan umumnya seperti berikut:

```text
sda
 ├── sda1
 ├── sda2
 └── sda3

sdb
 ├── sdb1
 ├── sdb2
 └── sdb3

sdc
 └── sdc1
```

Penjelasan:

- `sda` menunjukkan disk pertama.
- `sdb` menunjukkan disk kedua.
- `sdc` menunjukkan disk ketiga.
- Angka di belakang nama disk menunjukkan nomor partition.

Pada physical machine, nama perangkat dapat menggunakan format `sda`, `sdb`, dan seterusnya.

Pada virtual machine, nama perangkat dapat berbeda.

Untuk NVMe storage, nama perangkat biasanya menggunakan format seperti:

```text
/dev/nvme0n1
/dev/nvme0n1p1
/dev/nvme0n1p2
```

## 5. List Block Devices Using lsblk

### 5.1 What is lsblk?

`lsblk` adalah command Linux yang digunakan untuk menampilkan informasi block devices dan partition.

Command:

```bash
lsblk
```

Contoh output:

```text
NAME                  MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda                     8:0    0    45G  0 disk
├─sda1                  8:1    0     1M  0 part /boot
├─sda2                  8:2    0     2G  0 part
├─sda3                  8:3    0    43G  0 part
└─ubuntu--vg-ubuntu--lv 252:0  0  21.5G  0 lvm  /
sr0                    11:0    1  1024M  0 rom
```

### 5.2 Understanding lsblk Output

| Column | Meaning |
|---|---|
| NAME | Nama block device |
| MAJ:MIN | Major dan minor device number |
| RM | Removable device |
| SIZE | Kapasitas perangkat |
| RO | Read-only status |
| TYPE | Jenis perangkat |
| MOUNTPOINTS | Lokasi mount |

### 5.3 Understanding TYPE

Pada output `lsblk`, perhatikan kolom TYPE.

Beberapa jenis yang umum:

| TYPE | Meaning |
|---|---|
| disk | Disk device |
| part | Partition |
| lvm | Logical Volume Manager device |
| rom | Read-only memory device |

Tidak semua entry pada output `lsblk` merupakan partition.

Contohnya:

```text
sda       disk
├─sda1    part
├─sda2    part
└─sda3    part
```

`sda` merupakan disk, sedangkan `sda1`, `sda2`, dan `sda3` merupakan partition.

LVM entry dikelola melalui Logical Volume Manager dan merupakan topik yang berbeda.

## 6. Inspect Partition Using fdisk

### 6.1 What is fdisk?

`fdisk` merupakan utility Linux untuk mengelola partition table.

Utility ini dapat digunakan untuk:

- Menampilkan partition table.
- Membuat partition.
- Menghapus partition.
- Mengubah partition configuration.

Untuk menampilkan partition table pada `/dev/sda`:

```bash
sudo fdisk --list /dev/sda
```

### 6.2 Understanding fdisk Output

Contoh output:

```text
Disk /dev/sda: 45 GiB, 48318382808 bytes, 94371840 sectors
Disk model: VBOX HARDDISK

Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes

Disklabel type: gpt

Device         Start      End       Sectors     Size Type
/dev/sda1      2048       4095      2048        1M   BIOS boot
/dev/sda2      4096       419839    419304      2G   Linux filesystem
/dev/sda3      4198400    9436791   90171392    43G  Linux filesystem
```

Informasi penting:

| Field | Meaning |
|---|---|
| Disk | Nama dan kapasitas disk |
| Disk model | Model storage device |
| Units | Satuan sektor |
| Sector size | Ukuran setiap sector |
| Disklabel type | Jenis partition table |
| Device | Nama partition |
| Start | Sector awal partition |
| End | Sector akhir partition |
| Sectors | Jumlah sector |
| Size | Kapasitas partition |
| Type | Jenis partition |

### 6.3 Why sudo Is Required

Perintah berikut menggunakan sudo:

```bash
sudo fdisk --list /dev/sda
```

Hal ini karena akses terhadap device files seperti `/dev/sda` dan `/dev/sda1` membutuhkan permission yang sesuai.

Root user memiliki hak akses untuk membaca dan mengubah perangkat tersebut.

## 7. Understanding Disk Sectors

### 7.1 What is a Sector?

Disk storage dibagi menjadi unit-unit kecil yang disebut sectors.

Partition table menggunakan informasi sector untuk menentukan lokasi awal dan akhir setiap partition.

Contoh:

```text
Sector Size: 512 bytes
Partition Start: 2048
```

Untuk menghitung posisi awal partition:

```text
512 bytes × 2048 sectors
= 1,048,576 bytes
= 1 MiB
```

Artinya partition dimulai pada offset sekitar 1 MiB dari awal disk.

### 7.2 Why Does Partition Start at Sector 2048?

Pada contoh materi, sector 0 sampai 2047 tidak digunakan oleh partition pertama.

Ruang tersebut memberikan area awal yang dapat digunakan untuk kebutuhan khusus seperti bootloader.

Ini merupakan praktik alignment yang umum pada disk modern.

### 7.3 Sector Size Variations

Ukuran sector tidak selalu 512 bytes.

Beberapa storage device menggunakan sector size 4096 bytes.

Karena itu, perhitungan offset harus menggunakan sector size yang ditampilkan oleh sistem.

Rumus:

```text
Partition Start Offset =
Starting Sector × Sector Size
```

## 8. Understanding Partition Tables

### 8.1 What is a Partition Table?

Partition table adalah struktur metadata pada disk yang mencatat informasi mengenai partition.

Informasi tersebut digunakan sistem operasi untuk mengetahui:

- Posisi awal partition.
- Posisi akhir partition.
- Ukuran partition.
- Partition type.

Partition table membantu sistem operasi mengenali bagaimana sebuah disk dibagi.

### 8.2 MBR — Master Boot Record

MBR adalah format partition table yang lebih lama.

MBR menyimpan informasi partition pada bagian awal disk.

MBR sering disebut juga DOS partition table pada beberapa utilities Linux.

### 8.3 GPT — GUID Partition Table

GPT merupakan format partition table modern.

Keunggulan GPT berdasarkan materi:

- Lebih tahan terhadap kerusakan partition table.
- Mendukung lebih banyak primary partitions.
- Mendukung kapasitas disk dan ukuran partition yang lebih besar.

### 8.4 GPT vs MBR

| Aspect | GPT | MBR |
|---|---|---|
| Full Name | GUID Partition Table | Master Boot Record |
| Generation | Modern | Older |
| Partition Support | Lebih banyak partition | Umumnya maksimal 4 primary partitions |
| Disk Size | Mendukung disk berkapasitas besar | Memiliki keterbatasan ukuran sekitar 2 TiB pada sektor 512-byte |
| Usage | Sistem modern | Sistem lama atau kebutuhan kompatibilitas |

**Recommendation:**

Pada kebanyakan sistem modern, GPT merupakan pilihan yang direkomendasikan.

MBR dapat digunakan ketika bekerja dengan hardware atau sistem lama yang membutuhkan kompatibilitas MBR.

Pada `cfdisk`, pilihan DOS digunakan untuk membuat MBR partition table.

## 9. Partition Management Using cfdisk

### 9.1 What is cfdisk?

`cfdisk` adalah utility Linux untuk membuat dan mengelola partition menggunakan antarmuka interaktif berbasis terminal.

Berbeda dengan `fdisk` yang berorientasi command-line, `cfdisk` menyediakan tampilan menu yang memudahkan pengguna memilih partition dan operasi yang ingin dilakukan.

### 9.2 Open cfdisk

Misalnya terdapat disk tambahan bernama `/dev/sdb`.

Jalankan:

```bash
sudo cfdisk /dev/sdb
```

`cfdisk` akan menampilkan partition table dari disk tersebut.

Jika disk belum mempunyai partition table yang dikenali, utility dapat meminta pengguna memilih jenis label.

Pilihan yang umum:

- gpt
- dos
- sgi
- sun

Untuk sistem modern, GPT umumnya menjadi pilihan utama.

**Important:** Pastikan nama disk benar sebelum membuka cfdisk. Jangan memilih disk sistem yang sedang digunakan.

## 10. Create New Partitions Using cfdisk

### 10.1 Scenario: 10 GiB Disk

Misalkan tersedia disk tambahan dengan kapasitas 10 GiB.

Kebutuhan partition:

| Partition | Size | Purpose |
|---|---:|---|
| Partition 1 | 8 GiB | Operating System |
| Partition 2 | 2 GiB | Swap |

### 10.2 Steps to Create Partition

1. Jalankan `sudo cfdisk /dev/sdb`.
2. Pilih GPT jika diminta memilih partition table.
3. Pilih free space.
4. Pilih menu New.
5. Masukkan ukuran `8G`.
6. Pilih sisa free space.
7. Pilih New kembali.
8. Gunakan sisa kapasitas sebesar `2G`.

Contoh hasil:

```text
Disk: /dev/sdb
Size: 10 GiB
Label: gpt

Device       Start       End          Size  Type
/dev/sdb1    2048        ...          8G    Linux filesystem
/dev/sdb2    ...         ...          2G    Linux filesystem
```

Catatan: Nomor sector pada output dapat berbeda tergantung ukuran disk dan partition layout.

## 11. Resize Partitions Using cfdisk

### 11.1 What is Partition Resizing?

Resize adalah proses mengubah ukuran partition.

Misalnya sebuah partition awalnya memiliki ukuran 8 GiB, kemudian ingin diperkecil menjadi 4 GiB.

Langkah pada cfdisk:

1. Pilih partition yang ingin diubah.
2. Pilih menu Resize.
3. Masukkan ukuran baru, misalnya `4G`.
4. Konfirmasi perubahan dalam tampilan cfdisk.
5. Periksa kembali free space yang tersedia.

Contoh:

```text
Before:

Disk: 10 GiB

Partition 1: 8 GiB
Partition 2: 2 GiB
```

Setelah Partition 1 diperkecil:

```text
After:

Disk: 10 GiB

Partition 1: 4 GiB
Free Space: 4 GiB
Partition 2: 2 GiB
```

Free space yang tersedia dapat digunakan untuk membuat partition baru.

**Important:**

Mengubah ukuran partition bukan berarti filesystem di dalamnya otomatis aman untuk di-resize.

Operasi resize filesystem harus mempertimbangkan jenis filesystem, kondisi mount, backup, serta urutan operasi yang benar.

Jangan melakukan resize pada partition sistem atau partition yang berisi data penting tanpa memahami risiko dan prosedur filesystem yang digunakan.

## 12. Understanding Partition Numbering and Sorting

### 12.1 Partition Numbering

Nomor partition tidak selalu mengikuti posisi fisiknya pada disk.

Dalam contoh materi, partition diberi nomor berdasarkan urutan pembuatannya.

Misalnya:

```text
/dev/sdb1
/dev/sdb2
/dev/sdb3
```

Partition yang dibuat belakangan dapat berada pada posisi fisik yang lebih awal atau lebih akhir daripada partition lainnya.

### 12.2 Sort Partitions

cfdisk menyediakan opsi Sort untuk mengurutkan partition berdasarkan posisi fisiknya pada disk.

Langkah:

1. Navigasikan ke tombol Sort.
2. Tekan Enter.
3. Periksa kembali urutan partition.

Sorting membantu menampilkan partition dalam urutan yang lebih alami berdasarkan posisi storage.

## 13. Delete Partitions Using cfdisk

### 13.1 What is Partition Deletion?

Delete adalah proses menghapus entri partition dari partition table.

Contohnya, sebuah disk memiliki tiga partition dan administrator ingin menghapus partition ketiga.

### 13.2 Steps to Delete

1. Pilih partition yang ingin dihapus.
2. Pilih menu Delete.
3. Periksa kembali partition layout.
4. Pastikan partition yang dipilih memang benar.

Setelah partition dihapus, ruangnya akan ditampilkan sebagai free space.

**Important:**

Menghapus partition dapat membuat data pada partition tersebut tidak dapat diakses melalui konfigurasi normal.

Jangan menghapus partition yang berisi data penting, root filesystem, boot partition, atau swap aktif tanpa memahami konsekuensinya.

## 14. Change Partition Type

### 14.1 What is Partition Type?

Partition type menunjukkan kategori penggunaan sebuah partition pada partition table.

Contohnya:

- Linux filesystem.
- Linux swap.
- EFI System.

### 14.2 Linux Filesystem

Secara default, partition yang dibuat menggunakan cfdisk biasanya memiliki type Linux filesystem.

Type ini digunakan untuk partition yang akan menyimpan data atau filesystem Linux.

### 14.3 Linux Swap

Swap digunakan sebagai ruang penyimpanan yang dapat dimanfaatkan Linux sebagai bagian dari mekanisme virtual memory.

Dalam contoh materi, partition 2 GiB diubah menjadi Linux swap.

Langkah:

1. Pilih partition yang ingin diubah.
2. Pilih menu Type.
3. Pilih Linux swap.
4. Periksa hasil perubahan.

### 14.4 EFI System

EFI System partition digunakan pada sistem yang menggunakan UEFI boot.

Partition ini dapat menyimpan file bootloader yang dibutuhkan untuk proses booting.

### 14.5 Common Partition Types

| Partition Type | Purpose |
|---|---|
| Linux filesystem | Menyimpan data dan filesystem Linux |
| Linux swap | Digunakan sebagai swap space |
| EFI System | Menyimpan file boot untuk sistem UEFI |

## 15. Commit Partition Changes

### 15.1 Understanding Pending Changes

Salah satu hal penting dalam cfdisk adalah perubahan yang dilakukan tidak langsung diterapkan ke disk.

cfdisk terlebih dahulu menampilkan rencana perubahan partition table.

Perubahan baru diterapkan setelah pengguna melakukan commit.

### 15.2 Review Changes

Sebelum menyimpan perubahan:

1. Periksa seluruh partition.
2. Periksa ukuran setiap partition.
3. Periksa partition type.
4. Pastikan tidak ada partition yang salah diubah.

Jika terdapat perubahan yang tidak diinginkan, gunakan Quit untuk keluar tanpa menyimpan perubahan yang direncanakan.

### 15.3 Write Changes

Jika seluruh konfigurasi sudah benar:

1. Pilih Write.
2. Konfirmasi dengan mengetik `Yes`.
3. Tunggu hingga partition table berhasil diperbarui.
4. Pilih Quit untuk keluar.

Contoh pesan:

```text
The partition table has been altered.
```

### 15.4 Verify Changes

Setelah keluar dari cfdisk, gunakan:

```bash
lsblk
```

Perintah ini digunakan untuk memastikan partition layout sudah sesuai dengan perubahan yang disimpan.

**Important:** Write merupakan langkah yang benar-benar menerapkan perubahan partition table. Periksa target disk dan seluruh perubahan sebelum melakukan konfirmasi.

## 16. Important Commands Reference

| Purpose | Command |
|---|---|
| List Block Devices | `lsblk` |
| Inspect Disk Partition Table | `sudo fdisk --list /dev/sda` |
| Open Interactive Partition Tool | `sudo cfdisk /dev/sdb` |
| List Device Files | `ls /dev/` |
| Inspect Specific Disk | `ls /dev/sda` |
| Inspect Specific Partition | `ls /dev/sda1` |

Ganti `/dev/sda` atau `/dev/sdb` sesuai nama disk yang benar pada environment.

## 17. Troubleshooting

| Problem | Possible Cause |
|---|---|
| Disk tidak muncul di lsblk | Disk belum terpasang atau belum terdeteksi |
| Permission denied | Command membutuhkan privilege root |
| cfdisk tidak menemukan partition table | Disk belum memiliki partition table yang dikenali |
| Salah memilih disk | Device name tidak diperiksa sebelum operasi |
| Partition tidak muncul setelah perubahan | Perubahan belum di-Write atau kernel belum memperbarui informasi |
| Ukuran partition tidak sesuai | Perhitungan free space atau input size salah |
| Partition number tidak sesuai urutan fisik | Partition dibuat dalam urutan yang berbeda |
| Data tidak dapat diakses setelah perubahan | Partition atau filesystem mungkin mengalami perubahan yang tidak sesuai |

Useful troubleshooting commands:

```bash
lsblk
```

```bash
sudo fdisk --list
```

```bash
ls -l /dev/
```

## 18. Production Relevance

Manajemen physical storage merupakan keterampilan penting dalam administrasi Linux.

### DevOps Engineer

- Memeriksa disk yang digunakan oleh server.
- Memahami storage layout sebelum deployment.
- Menyiapkan disk tambahan untuk aplikasi dan data.

### Cloud Engineer

- Memahami block storage.
- Memeriksa disk yang terpasang pada virtual machine.
- Memahami hubungan virtual disk dan partition.

### System Administrator

- Mengelola partition.
- Menyiapkan storage untuk filesystem.
- Memisahkan storage berdasarkan kebutuhan sistem.

### Site Reliability Engineer (SRE)

- Memeriksa kapasitas storage.
- Memahami struktur disk ketika troubleshooting.
- Mengidentifikasi masalah pada storage layout.

### Real-World Use Cases

- Menambahkan disk pada Linux server.
- Membagi disk untuk kebutuhan sistem dan data.
- Menyiapkan partition untuk swap.
- Menyiapkan EFI System partition.
- Mengelola storage pada virtual machine.

## 19. Knowledge Check

Sebelum melanjutkan ke Lab, pastikan kamu mampu menjawab pertanyaan berikut:

1. Apa yang dimaksud dengan partitioning?
2. Apa perbedaan disk dan partition?
3. Apa fungsi command `lsblk`?
4. Apa arti TYPE `disk`, `part`, dan `lvm`?
5. Bagaimana membaca nama `/dev/sdb3`?
6. Apa fungsi `fdisk --list`?
7. Apa yang dimaksud dengan sector?
8. Bagaimana menghitung offset partition berdasarkan sector size?
9. Apa perbedaan GPT dan MBR?
10. Apa fungsi `cfdisk`?
11. Bagaimana membuat partition baru menggunakan cfdisk?
12. Bagaimana melakukan resize partition?
13. Apa fungsi menu Delete?
14. Apa perbedaan Linux filesystem, Linux swap, dan EFI System?
15. Mengapa perubahan pada cfdisk harus di-Write?
16. Bagaimana memverifikasi partition setelah perubahan disimpan?

## 20. Theory Completion Checklist

- [ ] Memahami konsep disk partitioning.
- [ ] Memahami Linux block devices.
- [ ] Memahami disk naming convention.
- [ ] Memahami penggunaan lsblk.
- [ ] Memahami penggunaan fdisk.
- [ ] Memahami disk sectors.
- [ ] Memahami partition table.
- [ ] Memahami perbedaan GPT dan MBR.
- [ ] Memahami penggunaan cfdisk.
- [ ] Memahami pembuatan partition.
- [ ] Memahami resize partition.
- [ ] Memahami penghapusan partition.
- [ ] Memahami partition numbering dan sorting.
- [ ] Memahami partition types.
- [ ] Memahami proses Write dan Quit.
- [ ] Memahami verifikasi partition menggunakan lsblk.
- [ ] Menyelesaikan Knowledge Check.

---

**Theory Status:** Not Started

**Next Step:** Setelah menyelesaikan teori, lanjutkan ke Hands-on Lab: List, Create, Delete and Modify Physical Storage Partitions.
