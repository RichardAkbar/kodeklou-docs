
# LFCS Hands-on Lab — Create and Configure File Systems

## 1. Informasi Lab

| Detail | Keterangan |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Linux Storage Management |
| Topic | Create and Configure File Systems |
| Level | Beginner – Intermediate |
| Environment | KodeKloud Linux Playground |
| Tools | mkfs, mkfs.xfs, mkfs.ext4, xfs_admin, tune2fs, lsblk, fdisk |
| Estimasi Durasi | 90–120 menit |
| Jumlah Task | 14 |
| Status | Not Started |

---

## 2. Lab Scenario

Kamu berperan sebagai Linux System Administrator yang mendapatkan tugas menyiapkan dua storage partition untuk kebutuhan server.

Kebutuhan:

- Partition pertama menggunakan XFS dengan label `FirstFS`.
- Partition kedua menggunakan ext4 dengan label `SecondFS`.
- Memeriksa konfigurasi filesystem.
- Memahami inode dan filesystem metadata.
- Melakukan verifikasi hasil konfigurasi.

### Target akhir

```text
Dedicated Storage
       |
       +-- Partition 1
       |      |
       |      +-- XFS
       |      +-- Label: FirstFS
       |
       +-- Partition 2
              |
              +-- ext4
              +-- Label: SecondFS
```

**Penting:** Nama `/dev/sdb1` dan `/dev/sdb2` pada materi KodeKloud hanya contoh. Kita akan menggunakan nama partisi berdasarkan hasil pemeriksaan environment aktual.

---

## 3. Safety Rules

Sebelum mulai:

1. Jangan melakukan formatting pada root partition (`/`).
2. Jangan melakukan formatting pada boot partition.
3. Jangan melakukan formatting pada partisi yang sedang digunakan.
4. Jangan menggunakan `-f` sebelum memastikan target boleh dihapus.
5. Jangan mengasumsikan `/dev/sdb1` dan `/dev/sdb2` tersedia.
6. Jangan mengubah filesystem yang berisi data penting.
7. Jika tidak tersedia dua partisi khusus, lakukan inspection saja dan hentikan proses formatting.

`mkfs.xfs` dan `mkfs.ext4` membuat filesystem baru pada target. Operasi ini berpotensi menghancurkan data sebelumnya.

---

# TASK 1 — Inspect Linux Environment

## Objective

Memeriksa sistem operasi dan akses administratif.

## Steps

Jalankan:

```bash
whoami
hostname
cat /etc/os-release
uname -r
sudo -l
```

Periksa tools yang tersedia:

```bash
command -v lsblk
command -v fdisk
command -v mkfs.xfs
command -v mkfs.ext4
command -v xfs_admin
command -v tune2fs
```

## Expected Output

Informasi yang perlu diketahui:
- Username.
- Hostname.
- Distribusi Linux.
- Kernel version.
- Hak akses sudo.
- Ketersediaan filesystem utilities.

## Verification

Pastikan kamu memiliki akses administratif dan mengetahui tools yang tersedia.

## Checkpoint

Kirim output Task 1 untuk diperiksa sebelum melanjutkan.

---

# TASK 2 — Inspect Available Storage Devices

## Objective

Mengidentifikasi disk dan partisi yang tersedia.

## Steps

### 1. Tampilkan block devices

```bash
lsblk
```

### 2. Tampilkan filesystem dan UUID

```bash
lsblk -f
```

### 3. Periksa partition table

```bash
sudo fdisk -l
```

### 4. Periksa mounted filesystems

```bash
findmnt
```

### 5. Periksa kapasitas storage

```bash
df -hT
```

## Expected Output

Contoh ilustratif:

```text
NAME   FSTYPE SIZE MOUNTPOINTS
sda           20G
├─sda1        1M
├─sda2 ext4   2G /boot
└─sda3 ext4  18G /

sdb           10G
├─sdb1        4G
└─sdb2        4G
```

Output aktual dapat berbeda.

## Verification

Identifikasi:

- System disk.
- Root partition.
- Boot partition.
- Additional disk.
- Partisi yang sedang digunakan.
- Partisi yang belum memiliki filesystem.

## Checkpoint

**Jangan menjalankan `mkfs` dahulu.**

Kita harus mengetahui partisi mana yang benar-benar disediakan untuk latihan.

---

# TASK 3 — Inspect Filesystem Utilities and Manuals

## Objective

Memahami tools yang digunakan untuk membuat dan mengelola filesystem.

## Steps

### 1. Periksa mkfs.xfs

```bash
mkfs.xfs
```

Command tanpa device akan menampilkan usage dan opsi yang tersedia. Output error karena device tidak diberikan merupakan hal yang wajar pada tahap ini.

### 2. Periksa mkfs.ext4

```bash
mkfs.ext4
```

### 3. Buka manual XFS

```bash
man mkfs.xfs
```

Cari opsi label:

```text
/-L
```

Keluar dari manual:

```text
q
```

### 4. Buka manual ext4

```bash
man mkfs.ext4
```

Perhatikan opsi konfigurasi inode dan filesystem.

### 5. Periksa manual tune2fs

```bash
man tune2fs
```

### 6. Periksa manual xfs_admin

```bash
man xfs_admin
```

## Expected Output

Kamu dapat melihat:
- Opsi pembuatan filesystem.
- Opsi pengaturan label.
- Opsi inode.
- Opsi administrasi filesystem.

## Checkpoint

Pastikan kamu memahami perbedaan fungsi `mkfs.xfs`, `mkfs.ext4`, `xfs_admin`, dan `tune2fs`.

---

# TASK 4 — Prepare Dedicated Partitions

## Objective

Memastikan dua partisi khusus tersedia untuk latihan.

## Steps

Gunakan hasil Task 2.

Kita membutuhkan:

| Target | Filesystem | Label |
|---|---|---|
| Partisi pertama | XFS | FirstFS |
| Partisi kedua | ext4 | SecondFS |

Periksa calon partisi:

```bash
lsblk -f
```

Periksa mount status:

```bash
findmnt
```

Periksa informasi partisi:

```bash
sudo fdisk -l
```

## Verification Checklist

Sebelum formatting, pastikan kedua target:

- [ ] Berada pada disk khusus untuk lab.
- [ ] Bukan root atau boot partition.
- [ ] Tidak sedang mounted.
- [ ] Tidak sedang digunakan sebagai swap.
- [ ] Tidak berisi data yang perlu dipertahankan.
- [ ] Memiliki kapasitas yang cukup.

## Checkpoint

Jika tidak tersedia dua partisi khusus yang aman, berhenti di sini. Jangan mencoba memformat partisi sistem.

Kirim output `lsblk -f` dan `fdisk -l` agar target dapat diidentifikasi terlebih dahulu.

---

# TASK 5 — Create XFS Filesystem

## Objective

Membuat XFS filesystem pada partisi khusus pertama.

## Steps

Gunakan nama partisi yang sudah diverifikasi.

Contoh berikut hanya placeholder:

```bash
sudo mkfs.xfs /dev/DEVICE_XFS
```

Ganti `/dev/DEVICE_XFS` dengan partisi khusus yang telah dipastikan aman.

## Expected Output

Output biasanya menampilkan informasi seperti:

```text
meta-data=...
data=...
naming=...
log=...
realtime=...
```

Detail output tergantung ukuran partisi dan versi utility.

## Verification

```bash
lsblk -f
```

Periksa tipe filesystem pada target.

Jika tersedia:

```bash
sudo blkid /dev/DEVICE_XFS
```

## Checkpoint

Pastikan filesystem pada partisi pertama teridentifikasi sebagai XFS.

---

# TASK 6 — Create XFS Filesystem with Custom Label

## Objective

Membuat XFS filesystem dengan label `FirstFS`.

## Steps

Pada partisi khusus pertama, jalankan:

```bash
sudo mkfs.xfs -L "FirstFS" /dev/DEVICE_XFS
```

Perintah ini membuat filesystem XFS sekaligus memberikan label.

**Catatan:** Task ini merupakan alternatif dari Task 5 jika kamu ingin membuat filesystem dengan label sejak awal. Jangan menjalankan keduanya secara berurutan pada partisi yang sama tanpa alasan karena keduanya membuat ulang filesystem.

## Expected Output

Output menunjukkan proses pembuatan filesystem XFS.

## Verification

```bash
sudo xfs_admin -l /dev/DEVICE_XFS
```

Expected:

```text
label = "FirstFS"
```

Periksa juga:

```bash
lsblk -f
```

## Checkpoint

Pastikan:
- FSTYPE adalah `xfs`.
- LABEL adalah `FirstFS`.

---

# TASK 7 — Understand XFS Inode Size

## Objective

Memahami konfigurasi inode size pada XFS.

## Steps

Baca kembali opsi:

```bash
man mkfs.xfs
```

Cari:

```text
/-i
```

Perhatikan opsi inode size.

Contoh command dari materi:

```bash
sudo mkfs.xfs -i size=512 /dev/DEVICE_XFS
```

**Jangan menjalankan command tersebut pada filesystem yang baru saja dibuat jika kamu ingin mempertahankan hasil Task 6.** Command ini akan membuat ulang filesystem.

Untuk lab, cukup pahami bahwa:
- `-i` digunakan untuk mengatur inode.
- `size=512` menentukan inode size sebesar 512 bytes.

## Verification

Kamu harus dapat menjelaskan fungsi opsi `-i size=512`.

## Checkpoint

Task ini merupakan latihan pemahaman konfigurasi. Tidak perlu melakukan reformat.

---

# TASK 8 — Inspect XFS Label with xfs_admin

## Objective

Memeriksa label XFS menggunakan administrative utility.

## Steps

### 1. Display label

```bash
sudo xfs_admin -l /dev/DEVICE_XFS
```

### 2. Ubah label jika diperlukan

```bash
sudo xfs_admin -L "FirstFS" /dev/DEVICE_XFS
```

Gunakan target XFS yang sudah diverifikasi dan pastikan filesystem tidak sedang digunakan atau mounted.

### 3. Periksa kembali

```bash
sudo xfs_admin -l /dev/DEVICE_XFS
```

## Expected Output

```text
label = "FirstFS"
```

## Verification

```bash
lsblk -f
```

## Checkpoint

Pastikan label XFS sesuai target.

---

# TASK 9 — Create ext4 Filesystem

## Objective

Membuat ext4 filesystem pada partisi khusus kedua.

## Steps

Gunakan target ext4 yang sudah diverifikasi.

Contoh placeholder:

```bash
sudo mkfs.ext4 /dev/DEVICE_EXT4
```

## Expected Output

Contoh:

```text
Creating filesystem with ... blocks and ... inodes
Filesystem UUID: ...
Allocating group tables: done
Writing inode tables: done
Creating journal: done
Writing superblocks and filesystem accounting information: done
```

UUID akan berbeda pada setiap sistem.

## Verification

```bash
lsblk -f
```

Periksa menggunakan:

```bash
sudo blkid /dev/DEVICE_EXT4
```

## Checkpoint

Pastikan filesystem kedua teridentifikasi sebagai ext4.

---

# TASK 10 — Configure ext4 Inode Count

## Objective

Memahami konfigurasi jumlah inode pada ext4.

## Steps

Baca manual:

```bash
man mkfs.ext4
```

Cari opsi:

```text
/-N
```

Contoh command dari materi:

```bash
sudo mkfs.ext4 -N 500000 /dev/DEVICE_EXT4
```

Keterangan:
- `-N`: menentukan jumlah inode.
- `500000`: jumlah inode yang diminta.

**Jangan menjalankan command tersebut pada partisi yang sudah diformat pada Task 9 jika kamu ingin mempertahankan filesystem dan label.**

Command tersebut membuat ulang filesystem.

## Understanding Inodes

Setiap file dan direktori menggunakan inode.

Periksa penggunaan inode pada filesystem yang mounted:

```bash
df -i
```

Contoh informasi:

```text
Filesystem     Inodes  IUsed  IFree IUse%
/dev/sda3     1000000  50000 950000    5%
```

Angka di atas hanya contoh.

## Checkpoint

Pastikan kamu memahami mengapa inode dapat habis meskipun disk masih memiliki ruang kosong.

---

# TASK 11 — Configure ext4 Label Using tune2fs

## Objective

Mengelola label filesystem ext4 menggunakan `tune2fs`.

## Steps

### 1. Periksa filesystem properties

```bash
sudo tune2fs -l /dev/DEVICE_EXT4
```

Perhatikan informasi:
- Filesystem UUID.
- Filesystem state.
- Block count.
- Inode count.
- Filesystem features.

### 2. Ubah label

Command berikut merupakan penerapan tambahan dari opsi `tune2fs`:

```bash
sudo tune2fs -L "SecondFS" /dev/DEVICE_EXT4
```

Gunakan partisi ext4 yang telah dipastikan benar.

### 3. Verifikasi label

```bash
sudo tune2fs -l /dev/DEVICE_EXT4 | grep -E 'Filesystem volume name|Filesystem UUID'
```

## Expected Output

Contoh:

```text
Filesystem volume name: SecondFS
Filesystem UUID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

## Verification

```bash
lsblk -f
```

Pastikan:
- FSTYPE = ext4.
- LABEL = SecondFS.

## Checkpoint

Pastikan label ext4 berhasil diubah.

---

# TASK 12 — Negative Test: Existing Filesystem Warning

## Objective

Memahami perlindungan terhadap accidental filesystem overwrite.

Task ini adalah simulasi pemeriksaan. Kita tidak akan memaksa overwrite filesystem.

## Steps

### 1. Periksa filesystem yang sudah ada

```bash
lsblk -f
```

### 2. Baca warning dari materi

Contoh:

```text
mkfs.xfs: /dev/sdb1 appears to contain an existing filesystem (xfs).
mkfs.xfs: Use the -f option to force overwrite.
```

### 3. Pahami opsi force

```bash
man mkfs.xfs
```

Cari opsi:

```text
/-f
```

### 4. Jangan menjalankan force format

Jangan menjalankan:

```bash
sudo mkfs.xfs -f /dev/DEVICE_XFS
```

Command di atas ditampilkan hanya sebagai contoh risiko, bukan untuk dieksekusi.

## Expected Result

Kamu dapat menjelaskan:
- Mengapa `mkfs` memperingatkan adanya filesystem.
- Mengapa opsi `-f` berbahaya.
- Mengapa target harus diperiksa sebelum formatting.

## Checkpoint

Negative test dianggap selesai jika kamu memahami dan dapat menjelaskan risiko overwrite.

---

# TASK 13 — Final Filesystem Verification

## Objective

Memverifikasi seluruh konfigurasi filesystem.

## Steps

### 1. Periksa block devices

```bash
lsblk -f
```

### 2. Periksa filesystem UUID dan label

```bash
sudo blkid
```

### 3. Periksa XFS label

```bash
sudo xfs_admin -l /dev/DEVICE_XFS
```

### 4. Periksa ext4 properties

```bash
sudo tune2fs -l /dev/DEVICE_EXT4
```

### 5. Periksa penggunaan inode

```bash
df -i
```

## Expected Result

Target konfigurasi:

| Partition | Filesystem | Label |
|---|---|---|
| Dedicated partition 1 | XFS | FirstFS |
| Dedicated partition 2 | ext4 | SecondFS |

Nama device dan UUID harus sesuai hasil aktual environment.

## Checkpoint

Pastikan seluruh hasil verifikasi konsisten.

---

# TASK 14 — Final Audit and Cleanup

## Objective

Memastikan filesystem tetap dalam kondisi aman setelah praktik.

## Steps

### 1. Periksa mounted filesystems

```bash
findmnt
```

### 2. Periksa disk dan partisi

```bash
lsblk -f
```

### 3. Periksa kapasitas filesystem

```bash
df -hT
```

### 4. Periksa inode

```bash
df -i
```

### 5. Periksa UUID

```bash
sudo blkid
```

## Cleanup Rules

Filesystem yang sudah dibuat tidak perlu dihapus hanya untuk menyelesaikan lab.

Jangan melakukan:
- `mkfs` ulang tanpa kebutuhan.
- Menghapus partition table.
- Menghapus partisi.
- Mengubah filesystem sistem.
- Memaksa overwrite menggunakan `-f`.

Jika lab menggunakan partisi khusus, biarkan hasil filesystem tetap tersedia sampai dokumentasi dan verifikasi selesai.

## Final Checkpoint

Pastikan tidak ada perubahan tidak sengaja pada system disk.

---

# 4. Troubleshooting Guide

## Problem 1 — mkfs.xfs command not found

Periksa:

```bash
command -v mkfs.xfs
```

Jika utility tidak tersedia, identifikasi distribusi Linux dan paket yang dibutuhkan sebelum memasang software tambahan.

## Problem 2 — Existing Filesystem Detected

Periksa:

```bash
lsblk -f
```

Jangan langsung menggunakan `-f`. Pastikan target dan status data terlebih dahulu.

## Problem 3 — Device is Busy

Periksa:

```bash
findmnt
```

Periksa juga:

```bash
lsblk -f
```

Jangan melakukan formatting pada partisi yang sedang digunakan.

## Problem 4 — Wrong Filesystem Label

Untuk XFS:

```bash
sudo xfs_admin -l /dev/DEVICE_XFS
```

Untuk ext4:

```bash
sudo tune2fs -l /dev/DEVICE_EXT4
```

## Problem 5 — No Space Left but Disk Has Free Space

Periksa inode:

```bash
df -i
```

Filesystem dapat kehabisan inode meskipun kapasitas storage belum penuh.

---

# 5. Screenshot Documentation Guide

Ambil screenshot berdasarkan hasil aktual.

| Screenshot | Isi | Filename |
|---|---|---|
| 01 | Identitas OS dan user | `01-linux-environment.png` |
| 02 | Output `lsblk -f` dan `fdisk -l` | `02-storage-inspection.png` |
| 03 | Filesystem utilities dan manual | `03-filesystem-tools.png` |
| 04 | Pembuatan XFS | `04-create-xfs.png` |
| 05 | XFS label FirstFS | `05-xfs-label.png` |
| 06 | Pemeriksaan XFS dengan xfs_admin | `06-xfs-admin.png` |
| 07 | Pembuatan ext4 | `07-create-ext4.png` |
| 08 | Pemeriksaan inode | `08-inode-inspection.png` |
| 09 | ext4 label SecondFS | `09-ext4-label.png` |
| 10 | Final verification menggunakan lsblk dan blkid | `10-final-filesystem-verification.png` |

Pastikan screenshot:
- Memperlihatkan command dan output.
- Menggunakan hasil praktik aktual.
- Tidak menampilkan credential.
- Tidak menggunakan expected output sebagai bukti praktik.

---

# 6. Knowledge Check

1. Apa fungsi filesystem pada partisi?
2. Apa perbedaan XFS dan ext4?
3. Apa fungsi `mkfs`?
4. Apa fungsi opsi `-L`?
5. Apa fungsi `-i size=512` pada XFS?
6. Apa risiko menggunakan `mkfs.xfs -f`?
7. Apa fungsi `xfs_admin`?
8. Apa perbedaan `xfs_admin -l` dan `xfs_admin -L`?
9. Apa fungsi inode pada ext4?
10. Mengapa inode bisa habis meskipun disk masih memiliki free space?
11. Apa fungsi opsi `-N` pada `mkfs.ext4`?
12. Apa fungsi `tune2fs`?
13. Bagaimana cara memeriksa filesystem type dan label?

---

# 7. Lab Completion Checklist

- [ ] Task 1 — Inspect Linux Environment
- [ ] Task 2 — Inspect Available Storage Devices
- [ ] Task 3 — Inspect Filesystem Utilities and Manuals
- [ ] Task 4 — Prepare Dedicated Partitions
- [ ] Task 5 — Create XFS Filesystem
- [ ] Task 6 — Create XFS with Custom Label
- [ ] Task 7 — Understand XFS Inode Size
- [ ] Task 8 — Inspect XFS Label with xfs_admin
- [ ] Task 9 — Create ext4 Filesystem
- [ ] Task 10 — Configure ext4 Inode Count
- [ ] Task 11 — Configure ext4 Label
- [ ] Task 12 — Negative Test
- [ ] Task 13 — Final Filesystem Verification
- [ ] Task 14 — Final Audit and Cleanup

## 8. Status

**Lab Status:** Not Started

**Execution Method:**
1. Kerjakan satu task.
2. Kirim output terminal aktual.
3. Saya periksa hasilnya.
4. Jika benar dan aman, kita lanjut ke task berikutnya.

README GitHub belum dibuat. Kita akan membuat dokumentasi portfolio setelah praktik selesai dan hasil aktual sudah diverifikasi.
