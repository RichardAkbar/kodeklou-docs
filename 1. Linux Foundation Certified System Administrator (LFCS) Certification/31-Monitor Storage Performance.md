
# Linux Foundation Certified System Administrator (LFCS)
# Category: Storage Management
# Topic: Monitor Storage Performance

## 1. Overview

Storage memiliki batas kemampuan dalam menangani operasi read dan write. Sama seperti CPU dan RAM, storage yang digunakan secara berlebihan dapat menyebabkan performa sistem menurun.

Contohnya:
- Database melakukan operasi write terlalu sering.
- Aplikasi membaca atau menulis data dalam jumlah besar.
- Banyak proses mengakses disk secara bersamaan.
- Storage mengalami antrean operasi I/O.

Linux menyediakan beberapa tools untuk memantau aktivitas storage. Pada materi ini, kita berfokus pada:
- `iostat`: memantau aktivitas I/O pada storage device.
- `pidstat`: mengidentifikasi aktivitas I/O berdasarkan process ID (PID).
- `dmsetup`: memeriksa Device Mapper.
- `lsblk`: melihat hubungan antara disk, partition, dan logical volume.

## 2. Learning Objectives

Setelah mempelajari materi ini, kamu diharapkan mampu:

1. Memahami konsep storage performance dan I/O.
2. Menginstal dan menggunakan package `sysstat`.
3. Membaca output perintah `iostat`.
4. Memantau aktivitas storage secara real-time.
5. Mengidentifikasi proses yang menghasilkan aktivitas I/O tinggi menggunakan `pidstat`.
6. Memahami hubungan Device Mapper dengan LVM.
7. Menggunakan `dmsetup` dan `lsblk` untuk melakukan troubleshooting.
8. Menghentikan proses yang menyebabkan beban I/O tinggi dengan aman.

## 3. Storage Performance dan I/O

I/O merupakan singkatan dari Input/Output.

Dalam konteks storage:
- Write: proses mengirim atau menulis data ke storage.
- Read: proses membaca data dari storage.

Storage dapat mengalami beban tinggi melalui dua kondisi:

### A. High I/O Frequency

Proses melakukan operasi read/write dalam frekuensi tinggi.

Contoh:
- Aplikasi menulis data kecil secara berulang.
- Database melakukan banyak transaksi kecil.
- Banyak request mengakses disk dalam waktu bersamaan.

Kondisi ini dapat terlihat melalui nilai TPS yang tinggi.

### B. High Data Throughput

Proses melakukan transfer data dalam jumlah besar.

Contoh:
- Backup database.
- Transfer file berukuran besar.
- Proses aplikasi yang menulis data dalam jumlah besar.

Kondisi ini dapat terlihat melalui nilai kB_read/s dan kB_wrtn/s yang tinggi.

Catatan:
Storage dapat mengalami tekanan akibat banyaknya request maupun besarnya volume data yang ditransfer. Keduanya dapat menyebabkan proses lain mengalami keterlambatan.

## 4. Package sysstat

Linux menyediakan package `sysstat` yang berisi beberapa utilities untuk mengumpulkan dan menampilkan statistik sistem.

Tools yang dipelajari:

| Tool | Fungsi |
|---|---|
| iostat | Memantau statistik I/O storage device |
| pidstat | Memantau statistik berdasarkan process ID |
| sar | Mengumpulkan dan menampilkan aktivitas sistem |

### Install sysstat

```bash
sudo apt install sysstat
```

Untuk memastikan tools tersedia:

```bash
iostat
pidstat
```

## 5. Monitoring Storage dengan iostat

`iostat` merupakan singkatan dari Input/Output Statistics.

Tool ini digunakan untuk melihat aktivitas read dan write pada storage device.

### A. Menampilkan statistik storage

```bash
iostat
```

Secara default, output menampilkan statistik rata-rata sejak sistem melakukan boot.

Contoh output:

```text
avg-cpu:  %user  %nice  %system  %iowait  %steal  %idle
           0.47   0.00    1.09     4.17    0.03   94.24

Device    tps    kB_read/s  kB_wrtn/s  kB_read  kB_wrtn
dm-0      197.23 517.01     600.42     256513   297900
sda       155.28 535.50     600.66     265686   298016
```

### B. Memahami kolom iostat

| Kolom | Penjelasan |
|---|---|
| Device | Nama storage device |
| tps | Transfers per second |
| kB_read/s | Rata-rata kilobytes yang dibaca per detik |
| kB_wrtn/s | Rata-rata kilobytes yang ditulis per detik |
| kB_dscd/s | Rata-rata kilobytes yang di-discard per detik |
| kB_read | Total kilobytes yang dibaca |
| kB_wrtn | Total kilobytes yang ditulis |
| kB_dscd | Total kilobytes yang di-discard |

### C. Memahami TPS

TPS adalah Transfers Per Second.

Nilai ini menunjukkan jumlah transfer I/O yang dilakukan storage device setiap detik.

Contoh:
- TPS tinggi: banyak operasi read/write terjadi.
- TPS rendah: jumlah operasi transfer relatif sedikit.

TPS tinggi tidak selalu berarti storage mengalami masalah. Perlu diperiksa bersama throughput dan kondisi sistem lainnya.

### D. Memahami average sejak boot

Ketika menjalankan:

```bash
iostat
```

Nilai statistik yang ditampilkan merupakan rata-rata sejak sistem dinyalakan.

Misalnya:
- Detik pertama: 100 KB/s.
- Detik kedua: 200 KB/s.
- Detik ketiga: 0 KB/s.

Rata-rata:

(100 + 200 + 0) / 3 = 100 KB/s.

Artinya, output default bukan selalu menggambarkan aktivitas storage saat ini.

## 6. Monitoring Storage secara Real-Time

Untuk melihat perubahan aktivitas storage secara berkala:

```bash
iostat 1
```

Angka `1` berarti output diperbarui setiap satu detik.

Contoh lain:

```bash
iostat 5
```

Output diperbarui setiap lima detik.

Pada mode interval, statistik setelah laporan pertama menggambarkan aktivitas selama interval pengamatan, bukan rata-rata sejak boot.

Untuk menghentikan monitoring:

```text
Ctrl + C
```

### Mengapa monitoring real-time penting?

Misalnya, sebuah aplikasi tiba-tiba melakukan banyak operasi write. Dengan `iostat 1`, kita dapat melihat perubahan nilai TPS dan kB_wrtn/s dari waktu ke waktu.

Namun, `iostat` belum menunjukkan proses mana yang menjadi penyebabnya. Untuk itu, kita membutuhkan `pidstat`.

## 7. Membuat Simulasi Storage Load dengan dd

Materi menggunakan perintah `dd` untuk menghasilkan aktivitas write ke storage.

Contoh:

```bash
dd if=/dev/zero of=DELETEME bs=1 count=1000000 oflag=dsync &
```

Penjelasan parameter:

| Parameter | Fungsi |
|---|---|
| if=/dev/zero | Menghasilkan aliran data berisi zero |
| of=DELETEME | Menentukan file output |
| bs=1 | Mengatur ukuran block menjadi 1 byte |
| count=1000000 | Menulis sebanyak satu juta block |
| oflag=dsync | Meminta operasi write disinkronkan ke storage |
| & | Menjalankan proses di background |

Perintah ini menghasilkan aktivitas write yang dapat diamati menggunakan `iostat`.

Penting:
- Gunakan file khusus untuk simulasi.
- Jangan gunakan file penting atau file sistem sebagai output.
- Hentikan proses setelah pengujian.
- Perintah ini dapat menghasilkan banyak operasi write dan membebani storage.

## 8. Mengidentifikasi Proses dengan pidstat

`pidstat` merupakan singkatan dari Process ID Statistics.

Tool ini digunakan untuk melihat statistik penggunaan resource berdasarkan process ID.

Untuk melihat statistik I/O setiap proses:

```bash
pidstat -d
```

Contoh output:

```text
UID    PID    kB_rd/s  kB_wr/s  kB_ccwr/s  iodelay  Command
1000   1274   0.97     0.00     0.00       0        bash
1000   1411   0.04     75.50    0.00       0        dd
1000   1418   0.03     0.00     0.00       0        pidstat
```

### Memahami kolom pidstat

| Kolom | Penjelasan |
|---|---|
| UID | User ID pemilik proses |
| PID | Process ID |
| kB_rd/s | Kilobytes yang dibaca per detik |
| kB_wr/s | Kilobytes yang ditulis per detik |
| kB_ccwr/s | Kilobytes yang dibatalkan sebelum ditulis ke disk |
| iodelay | Waktu tunggu I/O yang tercatat untuk proses |
| Command | Nama command atau proses |

Pada contoh tersebut, proses `dd` dengan PID `1411` memiliki aktivitas write paling tinggi.

### Monitoring pidstat secara berkala

```bash
pidstat -d 1
```

Perintah ini menampilkan statistik I/O setiap satu detik.

Untuk menghentikan monitoring:

```text
Ctrl + C
```

### Membaca hasil investigasi

Jika nilai `kB_wr/s` suatu proses jauh lebih tinggi dibanding proses lain, proses tersebut patut diperiksa lebih lanjut.

Jangan langsung menghentikan proses hanya berdasarkan satu angka. Periksa fungsi proses dan dampaknya terhadap aplikasi terlebih dahulu.

## 9. Memahami Device Mapper (dm-0)

Saat menjalankan `iostat`, kamu mungkin melihat device seperti:

```text
dm-0
```

DM merupakan singkatan dari Device Mapper.

Device Mapper adalah mekanisme Linux untuk memetakan block device virtual ke block device lain. LVM menggunakan Device Mapper untuk mengelola Logical Volume.

Untuk memeriksa informasi device:

```bash
sudo dmsetup info /dev/dm-0
```

Contoh output:

```text
Name:              ubuntu--vg-ubuntu--lv
State:             ACTIVE
Read Ahead:        256
Tables present:    LIVE
Open count:        1
Event number:      0
Major, minor:      252, 0
Number of targets: 1
UUID:              LVM-...
```

Dari output tersebut, nama `ubuntu--vg-ubuntu--lv` menunjukkan logical volume yang dikelola oleh LVM.

### Mengapa dm-0 dan sda muncul bersamaan?

Logical Volume bukan selalu physical storage tersendiri.

Sebagai contoh:

```text
/dev/sda
└── /dev/sda3
    └── ubuntu-vg
        └── ubuntu-lv
            └── /
```

Dalam contoh ini:
- `/dev/sda` merupakan physical disk.
- `/dev/sda3` merupakan partition.
- `ubuntu-vg` merupakan Volume Group.
- `ubuntu-lv` merupakan Logical Volume.
- `dm-0` merupakan representasi Device Mapper dari logical volume.

Karena logical volume menggunakan physical disk di bawahnya, aktivitas I/O dapat terlihat pada `dm-0` maupun `/dev/sda`.

## 10. Menelusuri Storage dengan lsblk

Untuk melihat hubungan disk, partition, dan logical volume:

```bash
sudo lsblk
```

Contoh output:

```text
NAME                   SIZE TYPE MOUNTPOINTS
sda                     45G disk
├─sda1                   1M part /boot
├─sda2                   2G part
├─sda3                  43G part
└─ubuntu--vg-ubuntu--lv 21.5G lvm  /
```

Dari output tersebut dapat diketahui bahwa logical volume berada di atas `/dev/sda3`.

Kombinasi `dmsetup` dan `lsblk` membantu kita menelusuri hubungan antara virtual block device dan physical disk.

## 11. Investigasi Proses dengan PID

Setelah menemukan proses yang menghasilkan aktivitas I/O tinggi, kita dapat memeriksa command lengkapnya.

Contoh:

```bash
ps -ef | grep 1411
```

Atau:

```bash
ps 1411
```

Perintah tersebut membantu mengidentifikasi proses berdasarkan PID.

### Menghentikan proses

Untuk meminta proses berhenti secara normal:

```bash
kill 1411
```

Perintah `kill` secara default mengirimkan sinyal SIGTERM.

Periksa apakah proses masih berjalan:

```bash
ps 1411
```

Jika proses tidak berhenti dan memang aman untuk dihentikan, opsi terakhir adalah:

```bash
kill -9 1411
```

Perintah tersebut mengirimkan SIGKILL.

Perbedaan:

| Perintah | Fungsi |
|---|---|
| kill PID | Meminta proses berhenti secara normal (SIGTERM) |
| kill -9 PID | Menghentikan proses secara paksa (SIGKILL) |

SIGKILL tidak memberi kesempatan kepada proses untuk melakukan cleanup. Karena itu, gunakan hanya sebagai pilihan terakhir.

Dalam production, jangan sembarangan menghentikan proses database atau service penting. Investigasi log dan dampak operasional terlebih dahulu.

## 12. Additional iostat Options

### A. Hanya menampilkan statistik device

```bash
iostat -d
```

Opsi `-d` menampilkan device utilization report tanpa bagian statistik CPU.

### B. Human-readable output

```bash
iostat -h
```

Opsi `-h` menampilkan nilai dengan satuan yang lebih mudah dibaca, misalnya KB, MB, atau GB.

### C. Melihat seluruh partition

```bash
iostat -p ALL
```

Menampilkan statistik seluruh device dan partition.

### D. Melihat partition pada device tertentu

```bash
iostat -p sda
```

Menampilkan statistik partition yang terkait dengan device `sda`.

## 13. Additional pidstat Options

### Human-readable output

```bash
pidstat -d --human
```

Opsi `--human` membuat statistik I/O lebih mudah dibaca.

Catatan:
Untuk `pidstat`, gunakan `--human`, bukan `-h`, karena opsi `-h` memiliki fungsi berbeda.

## 14. Manual Pages

Untuk mempelajari opsi tambahan:

```bash
man iostat
man pidstat
```

Manual pages merupakan referensi penting ketika melakukan troubleshooting Linux.

## 15. Troubleshooting Workflow

Ketika menemukan indikasi storage mengalami beban tinggi, lakukan investigasi bertahap.

### Step 1 — Periksa aktivitas storage

```bash
iostat 1
```

Perhatikan:
- TPS.
- kB_read/s.
- kB_wrtn/s.
- Perubahan aktivitas dari waktu ke waktu.

### Step 2 — Identifikasi proses penyebabnya

```bash
pidstat -d 1
```

Perhatikan proses dengan aktivitas read/write tinggi.

### Step 3 — Periksa detail proses

```bash
ps -ef | grep <PID>
```

Pastikan proses tersebut memang berkaitan dengan aktivitas yang sedang diselidiki.

### Step 4 — Telusuri storage device

```bash
sudo dmsetup info /dev/dm-0
sudo lsblk
```

Gunakan kedua perintah tersebut untuk memahami hubungan Device Mapper, LVM, partition, dan physical disk.

### Step 5 — Tentukan tindakan

Tindakan dapat berupa:
- Memeriksa application logs.
- Mengidentifikasi aktivitas database.
- Memeriksa konfigurasi aplikasi.
- Mengurangi beban I/O jika memungkinkan.
- Melakukan restart service hanya jika memang diperlukan dan aman.

## 16. Production Relevance

Dalam pekerjaan DevOps, Cloud Engineer, SRE, dan Linux System Administrator, monitoring storage penting untuk menjaga stabilitas sistem.

Contoh kasus:

**Case 1 — Database lambat**

Database mengalami peningkatan waktu respons. `iostat` menunjukkan aktivitas write tinggi. `pidstat` membantu mengidentifikasi proses database yang melakukan operasi tersebut.

**Case 2 — Backup membebani storage**

Proses backup melakukan transfer data besar. Aktivitas throughput meningkat dan proses aplikasi lain dapat mengalami keterlambatan.

**Case 3 — Investigasi LVM**

Monitoring menunjukkan aktivitas pada `dm-0` dan physical disk. `dmsetup` serta `lsblk` digunakan untuk memahami hubungan keduanya.

## 17. Ringkasan Command

| Command | Kegunaan |
|---|---|
| `sudo apt install sysstat` | Install utilities sysstat |
| `iostat` | Statistik I/O sejak boot |
| `iostat 1` | Monitoring I/O setiap 1 detik |
| `iostat -d` | Statistik device saja |
| `iostat -h` | Human-readable output |
| `iostat -p ALL` | Statistik seluruh partition |
| `iostat -p sda` | Statistik partition pada sda |
| `pidstat -d` | Statistik I/O per proses |
| `pidstat -d 1` | Monitoring I/O per proses setiap detik |
| `pidstat -d --human` | Statistik proses dengan satuan mudah dibaca |
| `sudo dmsetup info /dev/dm-0` | Informasi Device Mapper |
| `sudo lsblk` | Melihat struktur block device |
| `ps -ef | grep <PID>` | Mencari detail proses |
| `kill <PID>` | Meminta proses berhenti |
| `kill -9 <PID>` | Menghentikan proses secara paksa |
| `man iostat` | Dokumentasi iostat |
| `man pidstat` | Dokumentasi pidstat |

## 18. Knowledge Check

Jawab pertanyaan berikut setelah mempelajari materi.

1. Apa perbedaan fungsi `iostat` dan `pidstat`?
2. Apa arti TPS pada output `iostat`?
3. Mengapa output `iostat` tanpa interval tidak selalu menunjukkan aktivitas storage saat ini?
4. Apa fungsi parameter `iostat 1`?
5. Bagaimana cara mengetahui proses yang memiliki aktivitas write paling tinggi?
6. Apa fungsi `dmsetup info`?
7. Mengapa `dm-0` dan `/dev/sda` dapat muncul bersamaan pada output `iostat`?
8. Apa perbedaan `kill PID` dengan `kill -9 PID`?
9. Apa fungsi `iostat -p ALL`?
10. Mengapa kita perlu menggabungkan beberapa tools ketika melakukan troubleshooting storage?

## 19. Completion Checklist

- [ ] Memahami konsep storage I/O.
- [ ] Memahami fungsi package sysstat.
- [ ] Memahami output iostat.
- [ ] Mampu menjalankan monitoring real-time.
- [ ] Memahami penggunaan pidstat.
- [ ] Mampu mengidentifikasi proses dengan aktivitas I/O tinggi.
- [ ] Memahami Device Mapper dan LVM.
- [ ] Mampu menggunakan dmsetup dan lsblk.
- [ ] Memahami cara menghentikan proses dengan aman.
- [ ] Menyelesaikan Knowledge Check.

## 20. Status Pembelajaran

Status: THEORY — READY TO STUDY

Setelah selesai mempelajari materi ini, beri tahu instruktur dengan mengatakan:

"Sudah selesai, lanjut Lab."

Selanjutnya akan dibuat hands-on lab untuk mempraktikkan monitoring storage menggunakan iostat, pidstat, dd, dmsetup, dan lsblk.
