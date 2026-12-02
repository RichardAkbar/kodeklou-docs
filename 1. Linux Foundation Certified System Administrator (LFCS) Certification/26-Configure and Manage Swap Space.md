
# LFCS — Configure and Manage Swap Space

## 1. Informasi Materi

| Detail | Keterangan |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Linux Storage Management |
| Topic | Configure and Manage Swap Space |
| Level | Beginner – Intermediate |
| Environment | Linux / Ubuntu |
| Tools | swapon, swapoff, mkswap, dd, chmod, lsblk |
| Status | Theory |

---

## 2. Overview

Swap space adalah area pada disk yang digunakan Linux untuk menyimpan sementara data dari RAM ketika kapasitas physical memory mulai terbatas.

Ketika RAM hampir penuh, Linux dapat memindahkan sebagian data yang sedang tidak aktif dari RAM ke swap space. Dengan demikian, RAM dapat menyediakan ruang bagi aplikasi lain.

Linux mendukung dua jenis swap space:

1. **Swap Partition** — partisi disk yang disiapkan khusus sebagai swap.
2. **Swap File** — file biasa yang dikonfigurasi agar dapat digunakan sebagai swap.

Keduanya dapat digunakan secara bersamaan dalam satu sistem Linux.

[Dokumentasi] [Transcript]

---

## 3. Understanding How Swap Works

Bayangkan sebuah komputer memiliki RAM sebesar 4 GB.

Kondisinya:
- Video editor menggunakan 2 GB RAM.
- Audio editor menggunakan 2 GB RAM.
- Tidak ada RAM yang tersisa.
- Terdapat swap partition sebesar 2 GB.

Ketika pengguna membuka Chrome, Linux dapat memindahkan data dari aplikasi yang sedang tidak aktif, misalnya video editor, ke swap space.

Hasilnya:
- Sebagian RAM menjadi tersedia kembali.
- Chrome dapat menggunakan RAM yang sudah dibebaskan.
- Data aplikasi yang dipindahkan tetap tersimpan sementara di swap.

### Alur kerja Swap

1. Linux memonitor penggunaan memory.
2. Sistem mendeteksi tekanan penggunaan RAM.
3. Sebagian data memory yang tidak aktif dapat dipindahkan ke swap.
4. RAM yang tersedia dapat digunakan oleh aplikasi lain.

**Catatan penting:**

Swap bukan pengganti RAM. Disk umumnya lebih lambat daripada physical memory. Penggunaan swap yang tinggi dapat berdampak pada performa sistem.

[Dokumentasi] [Transcript]

---

## 4. Checking Existing Swap Space

Sebelum membuat swap baru, periksa terlebih dahulu apakah sistem sudah menggunakan swap.

### Command

```bash
swapon --show
```

Command tersebut menampilkan swap area yang sedang aktif.

Contoh ketika belum ada swap aktif:

```bash
$ swapon --show
```

Tidak ada output berarti tidak ada swap area yang sedang ditampilkan sebagai aktif.

Contoh ketika swap sudah aktif:

```text
NAME       TYPE      SIZE USED PRIO
/dev/vdb3  partition  2G   0B   -2
```

Keterangan:

| Field | Penjelasan |
|---|---|
| NAME | Lokasi swap |
| TYPE | Jenis swap, partition atau file |
| SIZE | Kapasitas swap |
| USED | Kapasitas swap yang sedang digunakan |
| PRIO | Priority swap |

Command tambahan untuk memeriksa disk dan partisi:

```bash
lsblk
```

`lsblk` membantu mengidentifikasi block devices, termasuk disk dan partisi yang tersedia.

[Dokumentasi] [Transcript]

---

## 5. Configuring a Swap Partition

Swap partition adalah partisi disk yang secara khusus dipersiapkan untuk digunakan sebagai swap space.

Pada materi sebelumnya, contoh sistem sudah memiliki partisi `/dev/vdb3` berukuran 2 GB.

### 5.1 Inspect Available Partitions

```bash
lsblk
```

Contoh output:

```text
NAME                  SIZE TYPE MOUNTPOINTS
vda                    20G disk
├─vda1                  1M part
├─vda2                1.8G part /boot
├─vda3               18.2G part
└─ubuntu--vg-ubuntu--lv 10G lvm  /

vdb                    10G disk
├─vdb1                  4G part
├─vdb2                  4G part
└─vdb3                  2G part
```

Dalam contoh tersebut, `/dev/vdb3` merupakan partisi yang disiapkan untuk swap.

**Penting:** `/dev/vdb3` hanya contoh dari materi. Jangan mengasumsikan nama partisi yang sama tersedia pada sistem Lab kamu.

### 5.2 Initialize Partition Using mkswap

Sebelum digunakan, partisi harus diinisialisasi menggunakan `mkswap`.

```bash
sudo mkswap /dev/vdb3
```

Contoh output:

```text
Setting up swapspace version 1, size = 2 GiB
no label, UUID=a39c80a1-a0c6-4ba2-a4a3-8a2058d8859
```

Penjelasan:

- `mkswap`: membuat signature dan metadata swap pada target.
- `/dev/vdb3`: partisi yang akan dipersiapkan sebagai swap.
- UUID: identitas unik swap area.

Proses ini menyiapkan partisi agar dikenali sebagai swap space.

**Perhatian:** `mkswap` menulis metadata pada target. Pastikan partisi benar-benar ditujukan untuk swap dan tidak berisi data yang perlu dipertahankan.

### 5.3 Activate Swap Partition

Setelah diinisialisasi, aktifkan swap menggunakan:

```bash
sudo swapon --verbose /dev/vdb3
```

Penjelasan:

- `swapon`: mengaktifkan swap area.
- `--verbose`: menampilkan informasi proses aktivasi.
- `/dev/vdb3`: target swap partition.

Contoh output:

```text
swapon: /dev/vdb3: found signature [pagesize=4096, signature=swap]
swapon: /dev/vdb3: pagesize=4096, swapsize=2146414592, devsize=2146418176
swapon /dev/vdb3
```

### 5.4 Verify Active Swap

```bash
swapon --show
```

Contoh output:

```text
NAME       TYPE      SIZE USED PRIO
/dev/vdb3  partition  2G   0B   -2
```

Jika partisi muncul pada output, berarti swap partition sudah aktif.

### 5.5 Disable Swap Partition

Untuk menonaktifkan swap:

```bash
sudo swapoff /dev/vdb3
```

Command ini menghentikan penggunaan swap pada partisi tersebut.

Pastikan target yang diberikan benar sebelum menjalankan `swapoff`.

[Dokumentasi] [Transcript]

---

## 6. Temporary vs Persistent Swap Configuration

Aktivasi swap menggunakan `swapon` bersifat sementara.

Artinya, ketika sistem reboot, konfigurasi aktivasi yang dilakukan secara manual tidak otomatis dipertahankan.

Contoh:

```bash
sudo swapon /dev/vdb3
```

Swap dapat aktif saat ini, tetapi belum tentu aktif kembali setelah reboot.

Menurut materi, konfigurasi otomatis melalui `/etc/fstab` akan dibahas pada lesson lain ketika mempelajari mounting partitions.

Untuk lesson ini, fokusnya adalah membuat, mengaktifkan, memeriksa, dan menonaktifkan swap.

[Dokumentasi] [Transcript]

---

## 7. Creating and Using a Swap File

Selain menggunakan partisi, Linux juga mendukung swap file.

Swap file merupakan file biasa yang disiapkan dan diinisialisasi agar dapat digunakan sebagai swap space.

Banyak instalasi Ubuntu modern menggunakan swap file secara default.

### 7.1 Create a 128 MB Swap File

Gunakan command:

```bash
sudo dd if=/dev/zero of=/swap bs=1M count=128
```

Penjelasan parameter:

| Parameter | Fungsi |
|---|---|
| `dd` | Utility untuk menyalin data |
| `if=/dev/zero` | Input file berupa device yang menghasilkan binary zero |
| `of=/swap` | Output file yang akan dibuat |
| `bs=1M` | Block size sebesar 1 MB |
| `count=128` | Menulis 128 block |

Perhitungan:

```text
1 MB × 128 = 128 MB
```

### 7.2 Create a Larger 2 GB Swap File

Untuk membuat swap file berukuran 2 GB:

```bash
sudo dd if=/dev/zero of=/swap bs=1M count=2048 status=progress
```

Perhitungan:

```text
1 MB × 2048 = 2048 MB = 2 GB
```

Parameter tambahan:

- `status=progress`: menampilkan progress selama proses penulisan data.

Contoh output:

```text
2147483648 bytes copied
2048+0 records in
2048+0 records out
2147483648 bytes copied
```

### 7.3 Set Correct Permissions

Swap file dapat berisi data memory dari aplikasi yang digunakan oleh sistem.

Oleh karena itu, akses file harus dibatasi agar hanya root yang dapat membaca dan menulisnya.

Gunakan:

```bash
sudo chmod 600 /swap
```

Arti permission `600`:

| Permission | Hak Akses |
|---|---|
| Owner | Read dan Write |
| Group | Tidak ada akses |
| Others | Tidak ada akses |

Verifikasi:

```bash
ls -l /swap
```

Contoh:

```text
-rw------- 1 root root ... /swap
```

### 7.4 Initialize Swap File

Setelah file dibuat dan permission diatur, inisialisasi menggunakan:

```bash
sudo mkswap /swap
```

Contoh output:

```text
Setting up swapspace version 1, size = 2 GiB
no label, UUID=cff8e9dc-54fa-4661-a48e-497610b2f07b
```

### 7.5 Activate Swap File

Aktifkan menggunakan:

```bash
sudo swapon --verbose /swap
```

Contoh output:

```text
swapon: /swap: found signature [pagesize=4096, signature=swap]
swapon: /swap: pagesize=4096, swapsize=2147483648, devsize=2147483648
swapon /swap
```

### 7.6 Verify Active Swap Areas

```bash
swapon --show
```

Contoh output:

```text
NAME       TYPE      SIZE USED PRIO
/dev/vdb3  partition  2G   0B   -2
/swap      file       2G   0B   -3
```

Dari output tersebut terlihat bahwa Linux dapat menggunakan beberapa swap area sekaligus.

Pada contoh:
- `/dev/vdb3` merupakan swap partition.
- `/swap` merupakan swap file.

[Dokumentasi] [Transcript]

---

## 8. Important Commands Summary

| Command | Fungsi |
|---|---|
| `swapon --show` | Melihat swap area yang aktif |
| `lsblk` | Melihat block devices dan partisi |
| `mkswap /dev/vdb3` | Menginisialisasi partisi sebagai swap |
| `swapon /dev/vdb3` | Mengaktifkan swap partition |
| `swapoff /dev/vdb3` | Menonaktifkan swap partition |
| `dd if=/dev/zero of=/swap bs=1M count=128` | Membuat file berisi binary zero |
| `chmod 600 /swap` | Membatasi permission swap file |
| `mkswap /swap` | Menginisialisasi file sebagai swap |
| `swapon /swap` | Mengaktifkan swap file |
| `swapoff /swap` | Menonaktifkan swap file |
| `ls -l /swap` | Memeriksa permission file |

---

## 9. Troubleshooting

### Problem 1 — Swap Tidak Muncul

Periksa:

```bash
swapon --show
```

Jika tidak ada output, belum ada swap area yang aktif atau ditampilkan.

Periksa kembali target dan proses aktivasi.

### Problem 2 — Permission Swap File Tidak Aman

Periksa:

```bash
ls -l /swap
```

Atur ulang:

```bash
sudo chmod 600 /swap
```

### Problem 3 — Swap File Belum Diinisialisasi

Inisialisasi:

```bash
sudo mkswap /swap
```

Kemudian aktifkan:

```bash
sudo swapon /swap
```

### Problem 4 — Swap Tidak Aktif Setelah Reboot

Aktivasi menggunakan `swapon` secara manual tidak otomatis bertahan setelah reboot.

Materi ini belum membahas konfigurasi persistent melalui `/etc/fstab`. Pembahasan tersebut akan dilanjutkan pada lesson terkait mounting partitions.

---

## 10. Production Relevance

Swap management merupakan salah satu bagian dari Linux system administration.

Dalam pekerjaan DevOps, Cloud Engineering, SRE, dan Infrastructure Administration, pemahaman swap berguna untuk:

1. **Memory Management** — memahami bagaimana Linux menangani keterbatasan RAM.
2. **System Troubleshooting** — membantu menganalisis kondisi ketika sistem mengalami memory pressure.
3. **Server Administration** — mengelola swap partition atau swap file sesuai kebutuhan.
4. **Performance Investigation** — memahami bahwa penggunaan swap yang tinggi dapat berkaitan dengan penurunan performa.

Dalam lingkungan production, swap tidak boleh dianggap sebagai solusi utama untuk kekurangan RAM. Administrator tetap perlu memantau penggunaan memory dan mencari penyebab tekanan RAM.

---

## 11. Knowledge Check

Jawab pertanyaan berikut sebelum melanjutkan ke Lab.

1. Apa yang dimaksud dengan swap space?
2. Mengapa Linux menggunakan swap ketika RAM mulai penuh?
3. Apa perbedaan swap partition dan swap file?
4. Apa fungsi command `mkswap`?
5. Apa perbedaan `swapon` dan `swapoff`?
6. Apa fungsi `swapon --show`?
7. Apa fungsi `/dev/zero` dalam command `dd`?
8. Apa arti `bs=1M count=2048`?
9. Mengapa swap file menggunakan permission `600`?
10. Mengapa swap yang diaktifkan secara manual tidak otomatis aktif setelah reboot?

---

## 12. Completion Checklist

- [ ] Memahami konsep swap space.
- [ ] Memahami hubungan RAM dan swap.
- [ ] Memahami swap partition.
- [ ] Memahami fungsi `mkswap`.
- [ ] Memahami fungsi `swapon` dan `swapoff`.
- [ ] Memahami pembuatan swap file menggunakan `dd`.
- [ ] Memahami permission `600`.
- [ ] Memahami cara memeriksa swap aktif.
- [ ] Memahami perbedaan temporary dan persistent swap configuration.
- [ ] Menjawab Knowledge Check.

## 13. Status Pembelajaran

**Current Status:** Theory — Not Started

Setelah mempelajari seluruh materi dan menyelesaikan Knowledge Check, beri tahu saya bahwa kamu sudah selesai.

Tahap berikutnya adalah membuat Hands-on Lab untuk mempraktikkan konfigurasi Swap Partition dan Swap File secara bertahap menggunakan Linux.
