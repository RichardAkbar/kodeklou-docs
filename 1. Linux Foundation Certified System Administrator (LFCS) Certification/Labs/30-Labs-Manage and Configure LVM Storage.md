
# LFCS Hands-on Lab: Manage and Configure LVM Storage

## 1. Informasi Lab

| Komponen | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Storage Management |
| Topic | Manage and Configure LVM Storage |
| Level | Beginner – Intermediate |
| Environment | KodeKloud Linux Playground |
| OS | Ubuntu Linux |
| Tools | LVM2, PV, VG, LV, ext4 |
| Duration | 120–150 menit |
| Status | Not Started |

---

## 2. Overview

Lab ini berfokus pada implementasi Logical Volume Manager (LVM) pada Linux.

Kita akan menggunakan beberapa dedicated virtual disks untuk membangun storage pool dan Logical Volume.

### Architecture

```text
              PHYSICAL DISKS
          +---------------------+
          |                     |
          | /dev/sdc  (5 GB)    |
          | /dev/sdd  (5 GB)    |
          | /dev/sde  (5 GB)    |
          +----------+----------+
                     |
                     v
          +---------------------+
          | PHYSICAL VOLUMES    |
          |                     |
          | PV: /dev/sdc        |
          | PV: /dev/sdd        |
          | PV: /dev/sde        |
          +----------+----------+
                     |
                     v
          +---------------------+
          | VOLUME GROUP        |
          |                     |
          | my_volume           |
          |                     |
          | Total: ~15 GB       |
          +----------+----------+
                     |
             +-------+-------+
             |               |
             v               v
       +-----------+   +-----------+
       |    LV     |   |    LV     |
       | partition1|   | partition2|
       |    2 GB   |   |    6 GB   |
       +-----------+   +-----------+
             |               |
             v               v
          Filesystem      Filesystem
             |               |
             v               v
          /mnt/lvm1        /mnt/lvm2
```

Catatan: Ukuran dan nama disk pada diagram hanya contoh. Gunakan hasil pemeriksaan environment aktual.

---

## 3. Lab Scenario

Tim Infrastructure memiliki beberapa virtual disks yang akan digunakan untuk membangun storage menggunakan LVM.

Kebutuhan tim:

1. Menggabungkan beberapa disk menjadi satu Volume Group.
2. Membuat dua Logical Volume.
3. Membuat filesystem ext4.
4. Melakukan mount filesystem.
5. Menambah kapasitas Volume Group.
6. Memperbesar Logical Volume.
7. Memperbesar filesystem bersamaan dengan Logical Volume.
8. Memverifikasi seluruh konfigurasi.

---

## 4. Prerequisites

- Linux machine dengan akses sudo.
- Package LVM2.
- Minimal dua dedicated virtual disks untuk praktik dasar.
- Disk tambahan untuk latihan `vgextend`.
- Ruang storage yang cukup.

Instal LVM jika belum tersedia:

```bash
sudo apt update
sudo apt install lvm2 -y
```

### Lab Variables

Nama resource yang akan digunakan:

| Resource | Name |
|---|---|
| Volume Group | `my_volume` |
| Logical Volume 1 | `partition1` |
| Logical Volume 2 | `partition2` |
| Mount point 1 | `/mnt/lvm1` |
| Mount point 2 | `/mnt/lvm2` |

Nama physical disk akan ditentukan setelah Task 1.

---

# 5. LAB TASKS

## TASK 1 — Environment and Disk Inspection

**Objective:**

Memeriksa Linux environment dan mengidentifikasi disk yang tersedia untuk LVM.

### Steps

Periksa user dan sistem operasi:

```bash
whoami
hostname
cat /etc/os-release
uname -r
sudo -l
```

Periksa seluruh block devices:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Periksa disk dan partition yang dapat dideteksi LVM:

```bash
sudo lvmdiskscan
```

Periksa Physical Volume yang sudah ada:

```bash
sudo pvs
```

Periksa Volume Group:

```bash
sudo vgs
```

Periksa Logical Volume:

```bash
sudo lvs
```

Periksa filesystem:

```bash
df -hT
```

### Verification

Identifikasi:
- Disk sistem.
- Disk yang digunakan untuk root filesystem.
- Disk yang sudah memiliki partition.
- Disk yang sudah digunakan LVM.
- Disk kosong khusus lab.

### Expected Output

Contoh:

```text
NAME    SIZE TYPE FSTYPE MOUNTPOINTS
sda      45G disk
├─sda1    1M part
├─sda2    2G part ext4   /boot
└─sda3   43G part LVM2_member
sdb       5G disk
sdc       5G disk
sdd       5G disk
```

Contoh tersebut hanya ilustrasi.

### Safety Check

Jangan memilih disk hanya berdasarkan nama `/dev/sdb`, `/dev/sdc`, atau `/dev/sdd`.

Pastikan disk:
- Bukan bagian dari root filesystem.
- Tidak memiliki mount point penting.
- Tidak sedang digunakan oleh aplikasi.
- Memang disediakan khusus untuk lab.

### Checkpoint

Catat daftar disk yang aman digunakan.

Jangan lanjut sebelum disk target teridentifikasi.

---

## TASK 2 — Install and Verify LVM2

**Objective:**

Memastikan LVM utilities tersedia.

### Steps

```bash
sudo apt update
sudo apt install lvm2 -y
```

Periksa versi:

```bash
lvm version
```

Periksa command:

```bash
command -v pvcreate
command -v vgcreate
command -v lvcreate
command -v lvresize
```

### Verification

Semua command utama tersedia.

### Checkpoint

Pastikan package LVM2 sudah terinstal.

---

## TASK 3 — Create Physical Volumes

**Objective:**

Mengubah dedicated disk menjadi Physical Volume.

### Steps

Gunakan hanya disk yang telah diverifikasi pada Task 1.

Contoh jika disk lab yang tersedia adalah `/dev/sdb` dan `/dev/sdc`:

```bash
sudo pvcreate /dev/sdb /dev/sdc
```

Jangan menjalankan contoh tersebut sebelum memastikan kedua device memang disk kosong khusus lab.

### Verification

```bash
sudo pvs
```

Untuk detail:

```bash
sudo pvdisplay
```

### Expected Output

Contoh:

```text
PV       VG  Fmt  Attr  PSize  PFree
/dev/sdb     lvm2 a--    5.00g  5.00g
/dev/sdc     lvm2 a--    5.00g  5.00g
```

### Checkpoint

Pastikan kedua disk sudah dikenali sebagai PV.

---

## TASK 4 — Create Volume Group

**Objective:**

Menggabungkan Physical Volumes menjadi satu Volume Group.

### Steps

Buat VG:

```bash
sudo vgcreate my_volume <PV1> <PV2>
```

Ganti `<PV1>` dan `<PV2>` dengan device yang sudah berhasil dibuat sebagai PV.

### Verification

```bash
sudo vgs
```

Detail:

```bash
sudo vgdisplay my_volume
```

Periksa PV:

```bash
sudo pvs
```

### Expected Output

Contoh:

```text
VG         #PV  #LV  VSize  VFree
my_volume    2    0  9.99g  9.99g
```

### Checkpoint

Pastikan:
- VG bernama `my_volume` tersedia.
- VG menggunakan dua PV.
- Free space tersedia.

---

## TASK 5 — Create First Logical Volume

**Objective:**

Membuat Logical Volume pertama dengan ukuran 2 GB.

### Steps

```bash
sudo lvcreate --size 2G --name partition1 my_volume
```

### Verification

```bash
sudo lvs
```

Detail:

```bash
sudo lvdisplay /dev/my_volume/partition1
```

Periksa device:

```bash
ls -l /dev/my_volume/
```

### Expected Output

```text
LV          VG         LSize
partition1  my_volume  2.00g
```

### Checkpoint

Pastikan `partition1` berhasil dibuat dengan ukuran sekitar 2 GB.

---

## TASK 6 — Create Second Logical Volume

**Objective:**

Membuat Logical Volume kedua dengan ukuran 6 GB.

### Steps

```bash
sudo lvcreate --size 6G --name partition2 my_volume
```

### Verification

```bash
sudo lvs
sudo vgs
```

### Expected Output

```text
LV          VG         LSize
partition1  my_volume  2.00g
partition2  my_volume  6.00g
```

VG sekitar 10 GB akan memiliki sisa free space sekitar 2 GB.

### Checkpoint

Pastikan kedua LV tersedia dan free space VG sesuai perhitungan.

---

## TASK 7 — Create ext4 Filesystem

**Objective:**

Membuat filesystem ext4 pada kedua Logical Volume.

### Steps

Periksa device terlebih dahulu:

```bash
lsblk -f
sudo lvs -o lv_name,vg_name,lv_size,lv_path
```

Pastikan kedua LV merupakan target lab yang baru dibuat dan belum memiliki data.

Buat filesystem:

```bash
sudo mkfs.ext4 /dev/my_volume/partition1
sudo mkfs.ext4 /dev/my_volume/partition2
```

### Verification

```bash
lsblk -f
sudo blkid /dev/my_volume/partition1
sudo blkid /dev/my_volume/partition2
```

### Expected Output

Filesystem type:

```text
ext4
```

### Checkpoint

Pastikan kedua LV memiliki filesystem ext4.

---

## TASK 8 — Mount Logical Volumes

**Objective:**

Menggunakan Logical Volume sebagai filesystem.

### Steps

Buat mount point:

```bash
sudo mkdir -p /mnt/lvm1
sudo mkdir -p /mnt/lvm2
```

Mount LV pertama:

```bash
sudo mount /dev/my_volume/partition1 /mnt/lvm1
```

Mount LV kedua:

```bash
sudo mount /dev/my_volume/partition2 /mnt/lvm2
```

### Verification

```bash
findmnt /mnt/lvm1
findmnt /mnt/lvm2
```

Periksa kapasitas:

```bash
df -hT
```

### Expected Output

```text
Filesystem                         Type  Size
/dev/mapper/my_volume-partition1   ext4  2G
/dev/mapper/my_volume-partition2   ext4  6G
```

### Checkpoint

Pastikan kedua filesystem berhasil di-mount.

---

## TASK 9 — Read and Write Testing

**Objective:**

Memastikan Logical Volume dapat digunakan untuk menyimpan data.

### Steps

Buat file pada LV pertama:

```bash
echo "LVM partition1 test" | sudo tee /mnt/lvm1/test.txt
```

Buat file pada LV kedua:

```bash
echo "LVM partition2 test" | sudo tee /mnt/lvm2/test.txt
```

Periksa:

```bash
cat /mnt/lvm1/test.txt
cat /mnt/lvm2/test.txt
```

### Verification

```bash
ls -l /mnt/lvm1
ls -l /mnt/lvm2
df -hT
```

### Checkpoint

Pastikan kedua LV dapat digunakan untuk membaca dan menulis data.

---

## TASK 10 — Extend Volume Group

**Objective:**

Menambahkan disk baru ke Volume Group.

### Prerequisites

Harus tersedia satu dedicated disk tambahan yang belum digunakan.

### Steps

Buat PV pada disk tambahan:

```bash
sudo pvcreate <NEW_DISK>
```

Tambahkan PV ke VG:

```bash
sudo vgextend my_volume <NEW_DISK>
```

### Verification

```bash
sudo pvs
sudo vgs
sudo vgdisplay my_volume
```

### Expected Output

Jumlah PV dalam VG bertambah satu dan total kapasitas VG meningkat.

### Checkpoint

Pastikan disk tambahan sudah menjadi anggota `my_volume`.

---

## TASK 11 — Extend Logical Volume Using Free VG Space

**Objective:**

Memperbesar LV menggunakan free space yang tersedia pada VG.

### Steps

Periksa kapasitas:

```bash
sudo vgs
sudo lvs
```

Gunakan free space yang tersedia:

```bash
sudo lvresize --extents 100%VG my_volume/partition1
```

### Verification

```bash
sudo lvs
sudo vgs
```

### Expected Output

Ukuran `partition1` bertambah.

### Important

Pada tahap ini perintah hanya mengubah ukuran LV.

Filesystem belum tentu ikut membesar.

Jangan menganggap kapasitas baru sudah tersedia bagi aplikasi sebelum filesystem diperiksa.

### Checkpoint

Catat ukuran LV sebelum dan sesudah resize.

---

## TASK 12 — Resize Logical Volume and Filesystem Together

**Objective:**

Memperbesar LV dan filesystem secara bersamaan.

### Steps

Periksa kapasitas:

```bash
sudo lvs
df -hT
```

Jika free space VG masih tersedia, lakukan resize dengan ukuran target yang sesuai.

Contoh:

```bash
sudo lvresize --resizefs --size 3G my_volume/partition1
```

Catatan:
Gunakan ukuran yang valid berdasarkan kondisi LV aktual. Jika LV sudah lebih besar dari 3 GB, jangan menjalankan perintah tersebut karena akan melakukan shrink.

### Verification

```bash
sudo lvs
df -hT
```

### Expected Output

Ukuran Logical Volume dan filesystem ext4 sama-sama berubah sesuai target.

### Checkpoint

Pastikan kapasitas baru terlihat melalui `df -hT`.

---

## TASK 13 — Inspect LVM Metadata

**Objective:**

Memahami hubungan PV, VG, dan LV melalui perintah inspeksi.

### Steps

Periksa seluruh PV:

```bash
sudo pvs
sudo pvdisplay
```

Periksa seluruh VG:

```bash
sudo vgs
sudo vgdisplay
```

Periksa seluruh LV:

```bash
sudo lvs
sudo lvdisplay
```

Periksa block device:

```bash
lsblk -f
```

### Verification

Pastikan kamu dapat mengidentifikasi:
- PV yang menjadi anggota VG.
- Total kapasitas VG.
- Free space VG.
- LV yang dibuat.
- Filesystem pada setiap LV.
- Mount point setiap filesystem.

### Checkpoint

Buat catatan sederhana hubungan PV → VG → LV → Filesystem.

---

## TASK 14 — Negative Testing and Troubleshooting

**Objective:**

Memahami error dan kondisi yang mungkin terjadi pada LVM.

### Test 1: Inspect Invalid VG

```bash
sudo vgs invalid_volume
```

Expected:
VG tidak ditemukan.

### Test 2: Inspect Invalid LV

```bash
sudo lvdisplay /dev/my_volume/invalid_lv
```

Expected:
LV tidak ditemukan.

### Test 3: Check Insufficient Space

Periksa kapasitas:

```bash
sudo vgs
```

Jika free space tidak cukup, pembuatan LV baru dengan ukuran melebihi kapasitas tersedia akan gagal.

Jangan sengaja menghabiskan seluruh storage sistem untuk menguji kondisi ini.

### Test 4: Filesystem and LV Size Comparison

Bandingkan:

```bash
sudo lvs
df -hT
```

Pahami mengapa ukuran LV dan filesystem dapat berbeda jika hanya LV yang diperbesar.

### Troubleshooting Reference

| Problem | Possible Cause |
|---|---|
| pvcreate gagal | Disk sudah digunakan atau permission |
| vgcreate gagal | PV tidak tersedia atau sudah menjadi anggota VG |
| lvcreate gagal | Free space tidak mencukupi |
| mount gagal | Filesystem belum dibuat atau device salah |
| df tidak menunjukkan ukuran baru | Filesystem belum diperbesar |
| vgreduce gagal | PV masih digunakan oleh LV |

---

## TASK 15 — Cleanup and Restore

**Objective:**

Membersihkan resource lab setelah seluruh hasil dicatat.

### Important

Pastikan tidak ada data penting pada LV lab.

Pastikan tidak ada aplikasi yang menggunakan mount point.

### Steps

Unmount filesystem:

```bash
sudo umount /mnt/lvm1
sudo umount /mnt/lvm2
```

Verifikasi:

```bash
findmnt /mnt/lvm1
findmnt /mnt/lvm2
```

Hapus Logical Volume lab:

```bash
sudo lvremove /dev/my_volume/partition1
sudo lvremove /dev/my_volume/partition2
```

Hapus Volume Group:

```bash
sudo vgremove my_volume
```

Hapus PV metadata hanya pada disk lab yang sudah diverifikasi:

```bash
sudo pvremove <PV1> <PV2> <PV3>
```

Hapus mount point jika sudah kosong:

```bash
sudo rmdir /mnt/lvm1 /mnt/lvm2
```

### Verification

```bash
sudo pvs
sudo vgs
sudo lvs
lsblk -f
```

Pastikan tidak ada resource lab yang tertinggal.

Catatan:
Cleanup hanya dilakukan jika seluruh resource memang dibuat khusus untuk lab. Jangan menghapus PV, VG, atau LV milik sistem operasi.

---

# 6. Production Relevance

LVM banyak digunakan pada lingkungan Linux server untuk:

1. Mengelola kapasitas storage secara fleksibel.
2. Menambah kapasitas storage ketika kebutuhan aplikasi meningkat.
3. Membuat logical storage untuk aplikasi dan database.
4. Menggabungkan beberapa physical disks menjadi storage pool.
5. Melakukan expansion tanpa harus mengubah layout partition tradisional.

Hal yang harus diperhatikan:
- Selalu identifikasi disk sebelum `pvcreate`.
- Periksa free space VG sebelum resize.
- Backup data sebelum perubahan storage.
- Perhatikan perbedaan resize LV dan filesystem.
- Jangan melakukan shrink tanpa prosedur yang benar.
- Jangan menghapus PV yang masih digunakan.

---

# 7. Screenshot Documentation Guide

Ambil screenshot dari hasil terminal aktual.

| No. | Screenshot | Bagian yang Harus Terlihat | Filename |
|---|---|---|---|
| 1 | Environment Inspection | OS, hostname, lsblk | `01-environment.png` |
| 2 | Disk Inspection | lvmdiskscan dan disk lab | `02-disk-inspection.png` |
| 3 | LVM Installation | Package lvm2 dan versi | `03-lvm-installation.png` |
| 4 | Physical Volumes | Output pvs | `04-physical-volumes.png` |
| 5 | Volume Group | Output vgs | `05-volume-group.png` |
| 6 | Logical Volumes | Output lvs | `06-logical-volumes.png` |
| 7 | Filesystem | lsblk -f dan ext4 | `07-filesystem.png` |
| 8 | Mount | findmnt dan df -hT | `08-lvm-mount.png` |
| 9 | Read Write | File test.txt | `09-read-write-test.png` |
| 10 | VG Extension | Output vgextend dan vgs | `10-vg-extension.png` |
| 11 | LV Resize | Output lvresize dan lvs | `11-lv-resize.png` |
| 12 | Filesystem Resize | Output df -hT | `12-filesystem-resize.png` |
| 13 | Metadata | pvs, vgs, lvs | `13-lvm-metadata.png` |
| 14 | Cleanup | Hasil inspeksi setelah cleanup | `14-cleanup.png` |

Jangan menggunakan expected output sebagai screenshot dokumentasi.

---

# 8. Knowledge Check

Jawab pertanyaan berikut setelah praktik:

1. Apa perbedaan PV, VG, LV, dan PE?
2. Mengapa beberapa PV dapat digabung ke dalam satu VG?
3. Apa fungsi `pvcreate`?
4. Apa fungsi `vgcreate`?
5. Apa fungsi `vgextend`?
6. Apa perbedaan `vgreduce` dan `pvremove`?
7. Apa fungsi `lvcreate`?
8. Apa fungsi `100%VG`?
9. Mengapa filesystem perlu dibuat pada LV?
10. Apa perbedaan `lvresize` dan `lvresize --resizefs`?
11. Mengapa shrink LV berisiko?
12. Bagaimana memeriksa free space VG?

---

# 9. Completion Checklist

- [ ] Environment diperiksa.
- [ ] Disk lab diidentifikasi.
- [ ] LVM2 terinstal.
- [ ] PV berhasil dibuat.
- [ ] VG berhasil dibuat.
- [ ] LV pertama berhasil dibuat.
- [ ] LV kedua berhasil dibuat.
- [ ] Filesystem ext4 berhasil dibuat.
- [ ] Kedua LV berhasil di-mount.
- [ ] Read/write test berhasil.
- [ ] VG berhasil diperbesar.
- [ ] LV berhasil di-resize.
- [ ] Filesystem berhasil di-resize.
- [ ] Metadata LVM diperiksa.
- [ ] Negative testing dilakukan.
- [ ] Cleanup selesai.
- [ ] Screenshot tersedia.

---

## 10. Lab Status

Status: NOT STARTED

Lab selesai setelah seluruh task berhasil diverifikasi menggunakan output aktual dari terminal.

README GitHub dibuat setelah praktik selesai berdasarkan konfigurasi dan hasil aktual.
