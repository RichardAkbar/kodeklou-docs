
# LFCS Theory: Manage and Configure LVM Storage

## 1. Informasi Lesson

| Komponen | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Storage Management |
| Topic | Manage and Configure LVM Storage |
| Level | Beginner – Intermediate |
| Environment | Ubuntu Linux |
| Tools | LVM2, PV, VG, LV, PE, ext4 |
| Main Commands | pvcreate, vgcreate, lvcreate, lvresize |
| Status | Theory |

---

## 2. Overview

LVM (Logical Volume Manager) adalah teknologi Linux untuk mengelola storage secara lebih fleksibel dibandingkan traditional disk partitioning.

Dengan partitioning biasa, ukuran partisi memiliki keterbatasan berdasarkan layout disk fisik.

Contohnya:

Sebuah disk memiliki tiga bagian:
- Partition 1 di awal disk.
- Partition 2 di tengah disk.
- Free space di akhir disk.

Jika ingin memperbesar Partition 2, prosesnya relatif mudah karena free space berada di sebelahnya.

Namun, jika ingin memperbesar Partition 1, akan sulit karena tidak ada free space yang berdekatan.

LVM mengatasi keterbatasan tersebut dengan mengabstraksikan physical storage menjadi logical storage.

LVM dapat menggunakan free space yang tersedia pada Physical Volume untuk memperbesar Logical Volume tanpa harus bergantung pada posisi fisik ruang kosong seperti pada traditional partitioning.

[Dokumentasi] [Transcript]

---

## 3. How LVM Works

LVM menggunakan beberapa lapisan untuk mengelola storage.

Empat konsep utama yang harus dipahami:

1. PV — Physical Volume
2. VG — Volume Group
3. LV — Logical Volume
4. PE — Physical Extent

### LVM Architecture

```text
             PHYSICAL STORAGE
          +---------------------+
          |                     |
          |  /dev/sdc           |
          |  /dev/sdd           |
          |  /dev/sde           |
          |                     |
          +----------+----------+
                     |
                     v
          +---------------------+
          |  PHYSICAL VOLUME    |
          |                     |
          |  PV: /dev/sdc       |
          |  PV: /dev/sdd       |
          |  PV: /dev/sde       |
          +----------+----------+
                     |
                     v
          +---------------------+
          |    VOLUME GROUP     |
          |                     |
          |    my_volume       |
          |                     |
          |   Combined Storage  |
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
          /data1           /data2
```

Alur sederhananya:

- Physical disk atau partition dijadikan PV.
- Satu atau lebih PV digabung menjadi VG.
- VG menyediakan storage pool.
- LV dibuat dari kapasitas yang tersedia dalam VG.
- Filesystem dibuat di atas LV agar dapat digunakan untuk menyimpan file.

[Dokumentasi] [Transcript]

---

## 4. LVM Components

### 4.1 PV — Physical Volume

Physical Volume adalah perangkat storage fisik yang dikelola oleh LVM.

PV dapat berupa:
- Hard disk.
- SSD.
- Virtual disk.
- Disk partition.

Contoh:

```text
/dev/sdc
/dev/sdd
/dev/sde
```

Untuk melihat disk dan partition yang dapat diperiksa oleh LVM:

```bash
sudo lvmdiskscan
```

Untuk membuat PV:

```bash
sudo pvcreate /dev/sdc /dev/sdd
```

Untuk melihat PV:

```bash
sudo pvs
```

Contoh output:

```text
PV         VG         Fmt  Attr PSize  PFree
/dev/sda3  ubuntu-vg  lvm2 a-   43.00g 21.50g
/dev/sdc              lvm2      5.00g   5.00g
/dev/sdd              lvm2      5.00g   5.00g
```

Penjelasan:

| Column | Fungsi |
|---|---|
| PV | Physical device |
| VG | Volume Group tempat PV digunakan |
| Fmt | LVM metadata format |
| Attr | Status attribute |
| PSize | Total ukuran PV |
| PFree | Kapasitas PV yang belum dialokasikan |

PFree menunjukkan kapasitas yang masih tersedia dan belum dialokasikan ke logical volume.

[Dokumentasi] [Transcript]

### 4.2 VG — Volume Group

Volume Group adalah kumpulan satu atau lebih Physical Volume.

Bayangkan dua disk:
- `/dev/sdc` berukuran 5 GB.
- `/dev/sdd` berukuran 5 GB.

Setelah keduanya dijadikan PV dan digabung ke dalam satu VG, LVM mengelolanya sebagai satu storage pool dengan kapasitas sekitar 10 GB.

Membuat VG:

```bash
sudo vgcreate my_volume /dev/sdc /dev/sdd
```

Melihat VG:

```bash
sudo vgs
```

Untuk informasi lebih detail:

```bash
sudo vgdisplay
```

Contoh output:

```text
VG         #PV  #LV  #SN  Attr    VSize  VFree
my_volume    2    0    0   wz--n   9.99g  9.99g
```

Penjelasan:

| Column | Fungsi |
|---|---|
| VG | Nama Volume Group |
| #PV | Jumlah Physical Volume |
| #LV | Jumlah Logical Volume |
| VSize | Total ukuran VG |
| VFree | Kapasitas VG yang belum digunakan |

#### Extending a Volume Group

Jika kapasitas storage tidak cukup, kita dapat menambahkan disk baru ke VG.

Langkah pertama, jadikan disk baru sebagai PV:

```bash
sudo pvcreate /dev/sde
```

Langkah kedua, tambahkan PV ke VG:

```bash
sudo vgextend my_volume /dev/sde
```

Periksa:

```bash
sudo vgs
sudo pvs
```

#### Removing a PV from VG

Jika PV tidak lagi dibutuhkan dan tidak berisi data LV yang masih digunakan:

```bash
sudo vgreduce my_volume /dev/sde
```

Jika PV sudah tidak digunakan oleh LVM:

```bash
sudo pvremove /dev/sde
```

Penting:
Jangan menjalankan `vgreduce` atau `pvremove` sebelum memastikan tidak ada data yang masih bergantung pada PV tersebut.

[Dokumentasi] [Transcript]

### 4.3 LV — Logical Volume

Logical Volume merupakan storage virtual yang dibuat dari kapasitas VG.

LV mirip dengan partition biasa, tetapi lebih fleksibel karena dapat diperbesar atau diperkecil sesuai kondisi dan dukungan filesystem.

Membuat LV berukuran 2 GB:

```bash
sudo lvcreate --size 2G --name partition1 my_volume
```

Membuat LV kedua berukuran 6 GB:

```bash
sudo lvcreate --size 6G --name partition2 my_volume
```

Melihat LV:

```bash
sudo lvs
```

Untuk informasi detail:

```bash
sudo lvdisplay
```

Contoh output:

```text
LV          VG         Attr       LSize
partition1  my_volume  -wi-a----- 2.00g
partition2  my_volume  -wi-a----- 6.00g
```

Contoh perhitungan:

| Komponen | Ukuran |
|---|---:|
| /dev/sdc | 5 GB |
| /dev/sdd | 5 GB |
| Total VG | 10 GB |
| partition1 | 2 GB |
| partition2 | 6 GB |
| Sisa VG | 2 GB |

Perlu diingat bahwa kapasitas yang terlihat dapat sedikit berbeda karena metadata dan overhead LVM.

[Dokumentasi] [Transcript]

### 4.4 PE — Physical Extent

Physical Extent adalah unit alokasi terkecil yang digunakan LVM untuk mengelola storage pada Physical Volume.

Data dalam Logical Volume dialokasikan dalam bentuk Physical Extents.

Contoh sederhana:

Misalnya terdapat dua PV:
- PV 1 memiliki beberapa PE.
- PV 2 memiliki beberapa PE.

Satu LV dapat menggunakan PE dari kedua PV tersebut.

Dengan demikian, LV tidak harus menggunakan ruang fisik yang bersebelahan pada disk.

LVM menggabungkan pemetaan tersebut sehingga sistem operasi melihat LV sebagai satu block device yang berkelanjutan.

[Dokumentasi] [Transcript]

---

## 5. Resizing Logical Volumes

Salah satu keunggulan LVM adalah kemampuan mengubah ukuran Logical Volume.

### 5.1 Extending LV with Available VG Space

Misalnya:

- VG memiliki kapasitas sekitar 10 GB.
- partition1 menggunakan 2 GB.
- partition2 menggunakan 6 GB.
- Tersisa sekitar 2 GB.

Kita dapat memperbesar partition1 agar menggunakan seluruh free space yang tersedia.

Command:

```bash
sudo lvresize --extents 100%VG my_volume/partition1
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| `lvresize` | Mengubah ukuran Logical Volume |
| `--extents` | Menentukan ukuran berdasarkan extent |
| `100%VG` | Menggunakan seluruh free space yang tersedia dalam VG |
| `my_volume/partition1` | Target Logical Volume |

Contoh hasil:

```text
Size of logical volume my_volume/partition1
changed from 2.00 GiB to 3.99 GiB.

Logical volume successfully resized.
```

Catatan:
`100%VG` pada contoh ini menggunakan seluruh ruang VG yang masih tersedia untuk LV tersebut, bukan mengambil kapasitas yang sudah digunakan LV lain.

[Dokumentasi] [Transcript]

### 5.2 Resize LV to a Specific Size

Jika ingin mengubah ukuran LV menjadi 2 GB:

```bash
sudo lvresize --size 2G my_volume/partition1
```

Namun, mengecilkan LV yang sudah memiliki data berisiko menyebabkan kehilangan data.

Sebelum melakukan shrink:
- Pastikan backup tersedia.
- Periksa ukuran filesystem.
- Pastikan filesystem mendukung shrink.
- Lakukan prosedur shrink filesystem terlebih dahulu jika diperlukan.

Penting:
Jangan menganggap `lvresize --size` aman untuk mengecilkan LV yang berisi filesystem.

[Dokumentasi] [Transcript]

---

## 6. Handling Filesystems on Logical Volumes

Logical Volume yang baru dibuat belum otomatis memiliki filesystem.

Agar dapat menyimpan file dan directory, kita perlu membuat filesystem.

### 6.1 LV Device Path

Path Logical Volume biasanya berbentuk:

```text
/dev/<volume_group>/<logical_volume>
```

Contoh:

```text
/dev/my_volume/partition1
/dev/my_volume/partition2
```

Untuk melihat informasi LV:

```bash
sudo lvdisplay
```

### 6.2 Create ext4 Filesystem

Membuat filesystem ext4 pada LV:

```bash
sudo mkfs.ext4 /dev/my_volume/partition1
```

Setelah filesystem dibuat, LV dapat digunakan sebagai filesystem melalui mount point.

Contoh:

```bash
sudo mkdir -p /mnt/lvm-data
sudo mount /dev/my_volume/partition1 /mnt/lvm-data
```

Periksa:

```bash
df -hT
```

Penting:
`mkfs.ext4` akan membuat filesystem baru dan dapat menghancurkan data yang sebelumnya ada pada target device. Pastikan target benar-benar LV lab yang kosong.

[Dokumentasi] [Transcript]

---

## 7. Resize LV and Filesystem Together

Ada perbedaan penting antara memperbesar Logical Volume dan memperbesar filesystem.

Misalnya LV awal berukuran 2 GB dan filesystem ext4 juga menggunakan kapasitas sekitar 2 GB.

Jika kita hanya menjalankan:

```bash
sudo lvresize --size 3G my_volume/partition1
```

Maka:
- Logical Volume menjadi 3 GB.
- Filesystem belum otomatis diperbesar.
- Filesystem masih menggunakan ukuran sebelumnya sampai dilakukan filesystem resize.

Untuk memperbesar LV sekaligus filesystem:

```bash
sudo lvresize --resizefs --size 3G my_volume/partition1
```

Penjelasan:

| Option | Fungsi |
|---|---|
| `--size 3G` | Menentukan ukuran LV |
| `--resizefs` | Meminta LVM menyesuaikan filesystem |
| `my_volume/partition1` | Target LV |

Contoh proses output:

```text
Size of logical volume changed from 2.00 GiB to 3.00 GiB.
Logical volume successfully resized.

Resizing the filesystem on /dev/mapper/my_volume-partition1.
The filesystem is now 3.00 GiB.
```

Keuntungan:
Kita tidak perlu melakukan resize LV dan filesystem secara terpisah jika menggunakan opsi yang sesuai.

### Important Filesystem Consideration

Banyak filesystem, termasuk ext4, mendukung online expansion dalam kondisi yang sesuai.

Namun, shrink tidak selalu didukung dengan cara yang sama.

Karena itu:
- Expansion biasanya lebih sederhana.
- Shrink harus dilakukan dengan sangat hati-hati.
- Backup wajib dilakukan sebelum operasi shrink.
- Jangan mengecilkan LV terlebih dahulu jika filesystem masih menggunakan kapasitas yang lebih besar.

[Dokumentasi] [Transcript]

---

## 8. Important LVM Commands Cheat Sheet

### Physical Volume

| Command | Fungsi |
|---|---|
| `sudo lvmdiskscan` | Scan disk dan partition |
| `sudo pvcreate /dev/sdc` | Membuat PV |
| `sudo pvs` | Melihat daftar PV |
| `sudo pvdisplay` | Detail PV |
| `sudo pvremove /dev/sdc` | Menghapus metadata PV |

### Volume Group

| Command | Fungsi |
|---|---|
| `sudo vgcreate my_volume /dev/sdc` | Membuat VG |
| `sudo vgs` | Melihat VG |
| `sudo vgdisplay` | Detail VG |
| `sudo vgextend my_volume /dev/sde` | Menambah PV ke VG |
| `sudo vgreduce my_volume /dev/sde` | Mengeluarkan PV dari VG |

### Logical Volume

| Command | Fungsi |
|---|---|
| `sudo lvcreate -L 2G -n partition1 my_volume` | Membuat LV |
| `sudo lvs` | Melihat daftar LV |
| `sudo lvdisplay` | Detail LV |
| `sudo lvresize -L 3G my_volume/partition1` | Resize LV |
| `sudo lvresize -r -L 3G my_volume/partition1` | Resize LV dan filesystem |

### Filesystem

| Command | Fungsi |
|---|---|
| `sudo mkfs.ext4 /dev/my_volume/partition1` | Membuat ext4 |
| `sudo mount /dev/my_volume/partition1 /mnt/lvm-data` | Mount LV |
| `df -hT` | Memeriksa ukuran filesystem |
| `lsblk -f` | Melihat block device dan filesystem |

---

## 9. LVM Workflow

Urutan umum implementasi LVM:

```text
Identify Storage
      |
      v
Create Physical Volume
      |
      v
Create Volume Group
      |
      v
Create Logical Volume
      |
      v
Create Filesystem
      |
      v
Mount Logical Volume
      |
      v
Use Storage
      |
      v
Resize LV / Filesystem
```

Contoh command workflow:

```bash
# 1. Create PV
sudo pvcreate /dev/sdc /dev/sdd

# 2. Create VG
sudo vgcreate my_volume /dev/sdc /dev/sdd

# 3. Create LV
sudo lvcreate -L 2G -n partition1 my_volume

# 4. Create filesystem
sudo mkfs.ext4 /dev/my_volume/partition1

# 5. Create mount point
sudo mkdir -p /mnt/lvm-data

# 6. Mount
sudo mount /dev/my_volume/partition1 /mnt/lvm-data

# 7. Verify
sudo pvs
sudo vgs
sudo lvs
df -hT
```

Perintah di atas adalah contoh workflow, bukan perintah yang harus langsung dijalankan pada server production.

---

## 10. Production Relevance

LVM banyak digunakan dalam Linux Infrastructure Administration karena memudahkan pengelolaan kapasitas storage.

Contoh penggunaan:

1. Memperbesar storage server tanpa harus mengubah seluruh layout partition.
2. Menggabungkan beberapa disk menjadi satu storage pool.
3. Membuat logical storage untuk aplikasi.
4. Mengalokasikan storage untuk database.
5. Memperluas kapasitas filesystem ketika kebutuhan aplikasi meningkat.

Hal yang perlu diperhatikan dalam production:

- Selalu identifikasi disk sebelum menjalankan pvcreate.
- Jangan menggunakan disk sistem secara sembarangan.
- Backup data sebelum resize.
- Periksa free space VG sebelum membuat LV.
- Pastikan filesystem dan LV memiliki ukuran yang sesuai.
- Jangan shrink filesystem secara sembarangan.
- Pastikan mount configuration tetap konsisten setelah reboot.

---

## 11. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman:

1. Apa itu LVM?
2. Mengapa LVM lebih fleksibel daripada traditional partitioning?
3. Apa perbedaan PV, VG, LV, dan PE?
4. Apa fungsi `pvcreate`?
5. Apa fungsi `vgcreate`?
6. Apa fungsi `vgextend`?
7. Apa perbedaan `vgreduce` dan `pvremove`?
8. Apa fungsi `lvcreate`?
9. Bagaimana cara melihat informasi Logical Volume?
10. Apa fungsi `100%VG`?
11. Apa risiko mengecilkan Logical Volume yang sudah berisi data?
12. Mengapa LV membutuhkan filesystem?
13. Apa perbedaan `lvresize` biasa dan `lvresize --resizefs`?
14. Mengapa filesystem harus diperbesar setelah LV diperbesar?

---

## 12. Lesson Summary

Setelah menyelesaikan materi ini, kita memahami:

- Konsep dan manfaat LVM.
- Perbedaan traditional partitioning dengan LVM.
- PV (Physical Volume).
- VG (Volume Group).
- LV (Logical Volume).
- PE (Physical Extent).
- Membuat dan mengelola PV.
- Membuat dan memperbesar VG.
- Membuat Logical Volume.
- Memperbesar dan mengecilkan LV.
- Membuat filesystem pada LV.
- Menyesuaikan ukuran LV dan filesystem.

**Status: Theory Completed — Menunggu konfirmasi selesai belajar.**
