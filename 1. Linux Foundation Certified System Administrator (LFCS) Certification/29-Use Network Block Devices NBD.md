
# LFCS Theory: Use Network Block Devices (NBD)

## 1. Informasi Lesson

| Komponen | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Storage Management |
| Topic | Use Network Block Devices (NBD) |
| Level | Beginner – Intermediate |
| Technology | Linux, NBD Server, NBD Client |
| Main Tools | nbd-server, nbd-client, modprobe, mount, lsblk |
| Status | Theory |

---

## 2. Overview

Network Block Device (NBD) adalah teknologi Linux yang memungkinkan sebuah komputer mengakses block device yang berada di komputer lain melalui jaringan.

Secara umum, Linux menggunakan special block device files untuk merepresentasikan perangkat penyimpanan.

Contohnya:

| Device | Fungsi |
|---|---|
| `/dev/sda` | Disk pertama |
| `/dev/sda1` | Partisi pertama pada disk pertama |
| `/dev/vda` | Disk virtual pertama |
| `/dev/vda1` | Partisi pertama pada disk virtual |
| `/dev/nbd0` | Network Block Device pertama |

Perbedaan utamanya:

- Local block device: perangkat penyimpanan terhubung langsung ke sistem.
- Network block device: perangkat penyimpanan berada di komputer lain dan diakses melalui jaringan.

[Dokumentasi] [Transcript]

---

## 3. How Network Block Device Works

Misalnya terdapat dua server:

### Server 1
Memiliki storage:
- `/dev/vda`
- `/dev/vdb`

### Server 2
Memiliki storage:
- `/dev/vda`
- `/dev/vdb`

Dengan NBD, Server 1 dapat mengakses salah satu block device milik Server 2 melalui jaringan.

Pada Server 1 akan muncul perangkat seperti:

`/dev/nbd0`

Perangkat tersebut menjadi representasi dari block device yang berada di Server 2.

Ketika aplikasi membaca atau menulis ke `/dev/nbd0`, permintaan tersebut diteruskan melalui jaringan menuju perangkat fisik atau virtual yang diekspor oleh NBD Server.

### Architecture

```text
             SERVER 1
          (NBD CLIENT)
       +------------------+
       |                  |
       | /dev/vda         |
       | /dev/vdb         |
       |                  |
       | /dev/nbd0        |
       +--------+---------+
                |
                | Network
                |
       +--------+---------+
       |                  |
       | /dev/vda         |
       | /dev/vdb         |
       |                  |
       +------------------+
             SERVER 2
           (NBD SERVER)

      /dev/nbd0 on Server 1
      represents a remote
      block device on Server 2
```

[Dokumentasi] [Transcript]

---

## 4. NBD Server and NBD Client

NBD membutuhkan dua komponen utama.

### A. NBD Server

NBD Server adalah machine yang menyediakan block device untuk diakses melalui jaringan.

Tanggung jawabnya:
- Menginstal NBD Server package.
- Mengatur konfigurasi export.
- Menentukan block device yang dibagikan.
- Menjalankan NBD daemon.

Package:

```bash
sudo apt install nbd-server
```

### B. NBD Client

NBD Client adalah machine yang menghubungkan diri ke NBD Server untuk menggunakan remote block device.

Tanggung jawabnya:
- Menginstal NBD Client package.
- Memuat kernel module NBD.
- Menghubungkan remote block device.
- Melakukan mount filesystem jika perangkat memiliki filesystem yang sesuai.

Package:

```bash
sudo apt install nbd-client
```

[Dokumentasi] [Transcript]

---

## 5. Configuring the NBD Server

### 5.1 Install NBD Server

Pada machine yang berperan sebagai server:

```bash
sudo apt install nbd-server
```

Package ini menyediakan layanan NBD Server.

### 5.2 Configure NBD Server

Materi membahas konfigurasi NBD Server melalui file konfigurasi.

Dokumentasi tertulis menggunakan:

```bash
sudo vim /etc/nbd-server/config
```

Sementara transcript video menggunakan:

```bash
sudo vim /etc/nbd-server.conf
```

**Catatan:** Kedua path tersebut berbeda. Jangan menganggap keduanya identik. Pada praktik lab, kita akan memeriksa file konfigurasi yang benar-benar tersedia pada environment.

### 5.3 Generic Configuration

Contoh konfigurasi:

```ini
[generic]
# user = nbd
# group = nbd
includedir = /etc/nbd-server/conf.d
allowlist = true
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| `[generic]` | Section konfigurasi umum |
| `user` | User yang menjalankan daemon |
| `group` | Group yang digunakan daemon |
| `includedir` | Directory konfigurasi tambahan |
| `allowlist` | Mengizinkan client melihat daftar export |

Secara default, daemon dapat berjalan menggunakan user `nbd`.

Namun user tersebut mungkin tidak memiliki permission untuk mengakses block device tertentu.

Transcript menjelaskan bahwa konfigurasi dapat diubah agar daemon berjalan sebagai root, yaitu dengan mengatur `user` dan `group` menjadi root atau mengomentari kedua baris tersebut.

**Security Warning:**

Menjalankan daemon sebagai root meningkatkan risiko keamanan. Jangan menerapkannya secara otomatis di production. Gunakan privilege paling rendah yang tetap memungkinkan akses ke perangkat yang diperlukan.

### 5.4 Export Definition

Contoh:

```ini
[partition2]
exportname=/dev/sda1
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| `[partition2]` | Nama export |
| `exportname` | Block device yang dibagikan |

Nama `partition2` merupakan identifier yang digunakan client untuk memilih export.

Perhatikan bahwa contoh dokumentasi menggunakan `/dev/sda1`, sedangkan transcript video menggunakan `/dev/sda2`.

Keduanya hanya contoh. Device yang benar harus diidentifikasi terlebih dahulu pada server.

### Peringatan penting

Mengexport block device berarti memberikan akses ke perangkat penyimpanan pada level block.

Jangan pernah sembarangan mengexport:
- Disk sistem.
- Root partition.
- Disk yang sedang digunakan aplikasi.
- Disk yang memiliki data penting.
- Block device yang sedang digunakan oleh filesystem lain.

Untuk lab, gunakan dedicated virtual disk atau block device kosong yang memang disediakan khusus untuk latihan.

[Dokumentasi] [Transcript]

---

## 6. Restart NBD Server

Setelah mengubah konfigurasi, restart service agar perubahan diterapkan.

```bash
sudo systemctl restart nbd-server.service
```

Untuk melihat manual konfigurasi:

```bash
man 5 nbd-server
```

Manual tersebut menjelaskan:
- Generic configuration.
- Export-specific configuration.
- Parameter konfigurasi.
- Boolean dan string options.

Perbedaan manual section:
- Section 1: user commands.
- Section 5: file formats dan configuration conventions.
- Section 8: system administration commands.

[Dokumentasi] [Transcript]

---

## 7. Configuring the NBD Client

### 7.1 Install NBD Client

Pada machine client:

```bash
sudo apt install nbd-client
```

Package ini menyediakan utilities untuk menghubungkan client dengan NBD Server.

### 7.2 Load NBD Kernel Module

Linux kernel membutuhkan module NBD agar sistem dapat menangani Network Block Device.

Jalankan:

```bash
sudo modprobe nbd
```

Perintah ini memuat module untuk session berjalan.

Periksa module:

```bash
lsmod | grep nbd
```

### 7.3 Load Module Automatically at Boot

Jika module harus dimuat otomatis ketika sistem boot, tambahkan konfigurasi ke:

```bash
sudo vim /etc/modules-load.d/modules.conf
```

Tambahkan:

```text
nbd
```

Dengan demikian, sistem akan mencoba memuat module NBD pada proses boot.

[Dokumentasi] [Transcript]

---

## 8. Connecting to a Remote Block Device

Untuk menghubungkan NBD Client dengan server:

```bash
sudo nbd-client <SERVER_IP> -N <EXPORT_NAME>
```

Contoh dari materi:

```bash
sudo nbd-client 127.0.0.1 -N partition2
```

Keterangan:

| Parameter | Fungsi |
|---|---|
| `nbd-client` | NBD client utility |
| `127.0.0.1` | Alamat server dalam contoh |
| `-N` | Memilih nama export |
| `partition2` | Identifier export |

Contoh output:

```text
Negotiation: ..size = 2048MB
Connected /dev/nbd0
```

Artinya:
- Negosiasi koneksi berhasil.
- Remote block device berhasil dihubungkan.
- Kernel menyediakan special device `/dev/nbd0`.

Catatan: `127.0.0.1` adalah loopback address. Untuk koneksi antar-server, gunakan IP address NBD Server yang sebenarnya.

[Dokumentasi] [Transcript]

---

## 9. Mount the Remote Block Device

Setelah koneksi berhasil, remote block device dapat diperlakukan seperti block device lokal.

Contoh:

```bash
sudo mount /dev/nbd0 /mnt
```

Periksa isi filesystem:

```bash
ls /mnt
```

Jika perangkat yang diekspor sudah memiliki filesystem yang valid, client dapat mengakses file dan directory di dalamnya.

Hal penting:

NBD menyediakan akses ke block device, bukan langsung membagikan directory seperti NFS.

Karena itu, mount dilakukan terhadap block device seperti `/dev/nbd0`.

Jangan menjalankan `mkfs` pada perangkat yang sudah berisi filesystem atau data yang ingin dipertahankan.

[Dokumentasi] [Transcript]

---

## 10. Disconnecting the NBD Device

Sebelum melepaskan koneksi NBD, filesystem harus di-unmount terlebih dahulu.

### Step 1 — Unmount Filesystem

```bash
sudo umount /mnt
```

Pastikan tidak ada proses yang masih menggunakan mount point.

### Step 2 — Check Block Device

```bash
lsblk
```

Sebelum detach, `/dev/nbd0` akan terlihat dengan ukuran non-zero jika koneksi masih aktif.

### Step 3 — Detach NBD Connection

```bash
sudo nbd-client -d /dev/nbd0
```

Parameter `-d` digunakan untuk melepaskan koneksi NBD.

### Step 4 — Verify

```bash
lsblk
```

Contoh hasil:

Sebelum detach:

```text
nbd0    43:0    0    2G    0 disk
```

Setelah detach:

```text
nbd0    43:16   0    0B    0 disk
```

Ukuran 0B menunjukkan perangkat telah dilepaskan dari remote block device.

[Dokumentasi] [Transcript]

---

## 11. Listing Available NBD Exports

Jika administrator belum mengetahui nama export yang tersedia, client dapat meminta daftar export dari server.

Gunakan:

```bash
sudo nbd-client -l <SERVER_IP>
```

Contoh:

```bash
sudo nbd-client -l 127.0.0.1
```

Contoh output:

```text
Negotiation: ..
partition2
```

Parameter:

| Parameter | Fungsi |
|---|---|
| `-l` | Menampilkan daftar export yang tersedia |

Fitur ini membutuhkan:

```ini
allowlist = true
```

pada bagian `[generic]` konfigurasi NBD Server.

[Dokumentasi] [Transcript]

---

## 12. Important Commands Cheat Sheet

| Command | Fungsi |
|---|---|
| `sudo apt install nbd-server` | Install NBD Server |
| `sudo apt install nbd-client` | Install NBD Client |
| `sudo modprobe nbd` | Load NBD kernel module |
| `lsmod` | Melihat kernel module aktif |
| `sudo systemctl restart nbd-server.service` | Restart NBD Server |
| `man 5 nbd-server` | Membuka manual konfigurasi |
| `sudo nbd-client IP -N NAME` | Connect ke export |
| `sudo nbd-client -l IP` | List available exports |
| `sudo mount /dev/nbd0 /mnt` | Mount remote block device |
| `sudo umount /mnt` | Unmount filesystem |
| `lsblk` | Melihat block device |
| `sudo nbd-client -d /dev/nbd0` | Detach NBD connection |

---

## 13. NFS vs NBD

Keduanya sama-sama memungkinkan akses storage melalui jaringan, tetapi bekerja pada level yang berbeda.

| Aspek | NFS | NBD |
|---|---|---|
| Access Level | File-level | Block-level |
| Resource | Directory / filesystem | Block device |
| Client sees | Remote directory | Remote block device |
| Example | `/mnt/nfs/shared` | `/dev/nbd0` |
| Main use | Shared files | Remote storage device |
| Mount target | NFS export | Block device |

Analogi:

- NFS seperti meminjam sebuah folder dari komputer lain.
- NBD seperti menggunakan sebuah hard disk yang secara fisik berada di komputer lain.

---

## 14. Production Relevance

NBD berguna untuk memahami konsep remote block storage pada Linux.

Beberapa hal yang harus diperhatikan dalam implementasi nyata:

1. Pastikan block device yang diekspor memang diperuntukkan bagi NBD.
2. Jangan mengizinkan beberapa client menulis secara bersamaan ke filesystem biasa pada block device yang sama tanpa mekanisme cluster filesystem atau koordinasi yang sesuai.
3. Batasi akses jaringan ke NBD Server.
4. Perhatikan permission dan privilege daemon.
5. Pastikan filesystem di-unmount sebelum detach.
6. Jangan melepas perangkat saat masih ada proses yang menggunakannya.
7. Siapkan backup sebelum melakukan operasi storage.

NBD bukan pengganti otomatis untuk distributed filesystem atau shared filesystem yang mendukung concurrent access.

---

## 15. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman:

1. Apa yang dimaksud dengan Network Block Device?
2. Apa perbedaan NBD dan local block device?
3. Apa perbedaan NBD Server dan NBD Client?
4. Apa fungsi package `nbd-server`?
5. Apa fungsi package `nbd-client`?
6. Mengapa kita perlu menjalankan `modprobe nbd`?
7. Apa fungsi parameter `-N` pada `nbd-client`?
8. Apa fungsi parameter `-l`?
9. Apa fungsi parameter `-d`?
10. Mengapa filesystem harus di-unmount sebelum NBD di-detach?
11. Apa perbedaan NFS dan NBD?
12. Mengapa kita tidak boleh sembarangan mengexport `/dev/sda1`?

---

## 16. Lesson Summary

Setelah mempelajari lesson ini, kita memahami:

- Konsep Network Block Device.
- Perbedaan local dan remote block device.
- Cara menginstal NBD Server.
- Cara mengatur export configuration.
- Cara menginstal NBD Client.
- Cara memuat NBD kernel module.
- Cara menghubungkan remote block device.
- Cara mount dan unmount NBD device.
- Cara detach NBD connection.
- Cara melihat daftar export yang tersedia.

**Status: Theory Completed — Menunggu konfirmasi selesai belajar.**
