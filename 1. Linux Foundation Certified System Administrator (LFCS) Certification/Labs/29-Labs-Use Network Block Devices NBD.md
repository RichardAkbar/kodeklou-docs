
# LFCS Hands-on Lab: Use Network Block Devices (NBD)

## 1. Informasi Lab

| Komponen | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Storage Management |
| Topic | Use Network Block Devices (NBD) |
| Level | Beginner – Intermediate |
| Environment | KodeKloud Linux Playground |
| OS | Ubuntu Linux |
| Tools | nbd-server, nbd-client, loop device, systemd, mount, lsblk |
| Duration | 90–120 menit |
| Status | Not Started |

---

## 2. Overview

Lab ini berfokus pada implementasi Network Block Device (NBD).

Kita akan mengonfigurasi satu Linux machine sebagai NBD Server dan machine lainnya sebagai NBD Client.

NBD Server akan menyediakan block device melalui jaringan. NBD Client akan menghubungkan remote block device tersebut dan menggunakannya seperti disk lokal.

### Lab Architecture

```text
                 NETWORK
                    |
       +------------+------------+
       |                         |
+------------------+    +------------------+
|    NBD SERVER    |    |    NBD CLIENT    |
|                  |    |                  |
| Ubuntu Linux     |    | Ubuntu Linux     |
|                  |    |                  |
| /srv/nbd-lab/    |    | /dev/nbd0        |
| nbd-disk.img     |    |                  |
|       |          |    | /mnt/nbd-lab     |
|       v          |    |                  |
| /dev/loop0       |--->| Remote Block     |
|       |          |    | Device           |
|       v          |    |                  |
| ext4 filesystem  |    | ext4 filesystem  |
+------------------+    +------------------+
```

Catatan:
- `/dev/loop0` hanya contoh. Gunakan loop device yang benar-benar tersedia.
- `/dev/nbd0` juga contoh. Pastikan belum digunakan.
- Kita menggunakan file image khusus agar tidak mengubah disk sistem.

---

## 3. Lab Scenario

Tim Infrastructure ingin menyediakan remote block storage untuk sebuah Linux client.

NBD Server memiliki sebuah storage image khusus berukuran 1 GB. Storage tersebut akan disediakan melalui NBD.

Tugas kita:

1. Memeriksa environment dan konektivitas.
2. Memastikan tersedia dua Linux machine.
3. Mengidentifikasi konfigurasi NBD Server.
4. Membuat dedicated storage image.
5. Membuat loop device.
6. Membuat filesystem pada storage khusus.
7. Mengonfigurasi NBD Server.
8. Mengaktifkan NBD service.
9. Menginstal NBD Client.
10. Memuat kernel module.
11. Menghubungkan remote block device.
12. Melakukan mount dan pengujian read/write.
13. Melakukan listing export.
14. Melakukan unmount dan detach.
15. Melakukan negative testing dan cleanup.

---

# 4. Prerequisites

Pastikan tersedia:

- Dua Linux machine yang dapat berkomunikasi.
- Akses sudo pada kedua machine.
- Package manager APT.
- NBD Server dan Client packages tersedia.
- Dedicated storage untuk lab.

### Pembagian Machine

| Machine | Role |
|---|---|
| Linux 1 | NBD Server |
| Linux 2 | NBD Client |

### Lab Variables

Catat informasi berikut sebelum memulai:

```text
NBD_SERVER_IP=
NBD_CLIENT_IP=
NBD_EXPORT_NAME=lfcs-storage
NBD_IMAGE=/srv/nbd-lab/nbd-disk.img
NBD_SERVER_LOOP_DEVICE=
NBD_CLIENT_DEVICE=/dev/nbd0
NBD_MOUNTPOINT=/mnt/nbd-lab
```

Jangan mengisi IP atau nama device berdasarkan perkiraan.

---

# 5. LAB TASKS

## TASK 1 — Environment Inspection

**Objective:**

Memeriksa Linux environment sebelum melakukan konfigurasi NBD.

### Steps

Jalankan pada kedua machine:

```bash
whoami
hostname
hostname -I
ip -br addr
ip route
cat /etc/os-release
uname -r
sudo -l
```

Periksa block devices:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Periksa NBD module:

```bash
lsmod | grep nbd
```

### Verification

Pastikan:
- Kedua machine memiliki hostname berbeda.
- Kedua machine memiliki IP address.
- User mempunyai akses sudo.
- Kita dapat mengidentifikasi disk dan partition yang sedang digunakan.
- Tidak ada NBD device yang sedang digunakan untuk pekerjaan lain.

### Expected Output

Contoh:

```text
NBD Server:
Hostname: nbd-server
IP: 192.168.1.10

NBD Client:
Hostname: nbd-client
IP: 192.168.1.20
```

IP tersebut hanya ilustrasi.

### Checkpoint

Catat:
- NBD Server IP
- NBD Client IP
- OS
- Kernel version
- Daftar block device

**STOP jika hanya tersedia satu machine.** Jangan menganggap koneksi localhost setara dengan pengujian antar-server.

---

## TASK 2 — Network Connectivity Testing

**Objective:**

Memastikan NBD Server dan Client dapat saling berkomunikasi.

### Steps

Dari NBD Client:

```bash
ping -c 4 <NBD_SERVER_IP>
```

Dari NBD Server:

```bash
ping -c 4 <NBD_CLIENT_IP>
```

### Verification

```bash
ip route
```

### Expected Output

```text
4 packets transmitted, 4 received,
0% packet loss
```

### Troubleshooting

Jika koneksi gagal, periksa:

```bash
ip -br addr
ip route
```

Jangan lanjut sebelum konektivitas dapat dipastikan.

---

## TASK 3 — Install NBD Server

**Objective:**

Menginstal NBD Server pada Linux Server.

### Steps

Pada NBD Server:

```bash
sudo apt update
sudo apt install nbd-server -y
```

Periksa package:

```bash
dpkg -l | grep nbd-server
```

Cari service:

```bash
systemctl list-unit-files | grep nbd
```

Periksa status:

```bash
sudo systemctl status nbd-server.service
```

### Verification

Pastikan package telah terinstal.

Catat nama service dan statusnya.

### Checkpoint

Jangan mengubah konfigurasi sebelum memastikan package dan lokasi konfigurasi.

---

## TASK 4 — Inspect NBD Server Configuration

**Objective:**

Mengidentifikasi lokasi file konfigurasi NBD Server pada environment.

Dokumentasi lesson dan transcript menyebutkan dua path berbeda:
- `/etc/nbd-server/config`
- `/etc/nbd-server.conf`

Kita harus memeriksa path aktual.

### Steps

Pada NBD Server:

```bash
dpkg -L nbd-server | grep -E 'nbd-server.*(conf|config)'
```

Periksa kemungkinan lokasi:

```bash
sudo ls -l /etc/nbd-server/
sudo ls -l /etc/nbd-server.conf
```

Periksa konfigurasi yang ditemukan.

Contoh:

```bash
sudo cat /etc/nbd-server/config
```

Jika file berada di lokasi berbeda, gunakan path aktual.

Baca manual:

```bash
man 5 nbd-server
```

### Verification

Identifikasi:
- Generic section.
- User dan group daemon.
- Included directory.
- Allowlist setting.
- Export definition.

### Checkpoint

Catat lokasi konfigurasi aktual.

Jangan lanjut dengan mengedit file yang belum dipastikan benar.

---

## TASK 5 — Create Dedicated Storage Image

**Objective:**

Membuat storage image khusus yang akan digunakan sebagai remote block device.

### Security Rule

Kita tidak akan menggunakan:
- `/dev/sda`
- `/dev/vda`
- Root partition.
- Disk yang sedang digunakan sistem.

Kita akan membuat file image khusus.

### Steps

Pada NBD Server:

```bash
sudo mkdir -p /srv/nbd-lab
```

Buat image berukuran 1 GB:

```bash
sudo truncate -s 1G /srv/nbd-lab/nbd-disk.img
```

Periksa file:

```bash
ls -lh /srv/nbd-lab/nbd-disk.img
```

Periksa ukuran:

```bash
sudo stat /srv/nbd-lab/nbd-disk.img
```

### Expected Output

Ukuran image:

```text
1.0G
```

Perlu diketahui bahwa `truncate` membuat sparse file. Ukuran logisnya 1 GB, tetapi penggunaan ruang fisik dapat lebih kecil.

### Checkpoint

Pastikan file image berhasil dibuat.

---

## TASK 6 — Create Loop Device

**Objective:**

Memetakan storage image menjadi block device yang dapat digunakan NBD Server.

### Steps

Pada NBD Server:

Periksa loop devices:

```bash
sudo losetup -f
```

Hubungkan image ke loop device:

```bash
sudo losetup --find --show /srv/nbd-lab/nbd-disk.img
```

Perintah tersebut akan menampilkan nama loop device yang digunakan.

Contoh:

```text
/dev/loop0
```

Simpan nama aktualnya.

Periksa:

```bash
sudo losetup -a
```

Periksa block device:

```bash
lsblk
```

### Verification

Pastikan loop device mengarah ke:

```text
/srv/nbd-lab/nbd-disk.img
```

### Checkpoint

Catat nama loop device aktual.

Jangan menebak bahwa device selalu `/dev/loop0`.

---

## TASK 7 — Create Filesystem on Dedicated Loop Device

**Objective:**

Membuat filesystem ext4 pada storage image khusus.

### Important Safety Check

Sebelum menjalankan `mkfs`, periksa kembali loop device:

```bash
lsblk -f
sudo losetup -l
```

Pastikan:
- Device merupakan loop device lab.
- Device mengarah ke file `nbd-disk.img`.
- Device tidak sedang di-mount.
- Device bukan disk sistem.

### Steps

Ganti `<LOOP_DEVICE>` dengan device aktual.

```bash
sudo mkfs.ext4 <LOOP_DEVICE>
```

Contoh format command:

```bash
sudo mkfs.ext4 /dev/loop0
```

### Verification

```bash
lsblk -f
```

Pastikan filesystem type menunjukkan:

```text
ext4
```

### Checkpoint

Filesystem ext4 berhasil dibuat pada dedicated loop device.

Jangan melakukan `mkfs` ulang setelah export berjalan.

---

## TASK 8 — Configure NBD Server

**Objective:**

Mengatur export definition agar loop device dapat diakses oleh NBD Client.

### Steps

Backup konfigurasi:

```bash
sudo cp -a <CONFIG_FILE> <CONFIG_FILE>.bak
```

Ganti `<CONFIG_FILE>` dengan lokasi konfigurasi aktual dari Task 4.

Edit file:

```bash
sudo nano <CONFIG_FILE>
```

Contoh konfigurasi berdasarkan materi lesson:

```ini
[generic]
# user = nbd
# group = nbd
includedir = /etc/nbd-server/conf.d
allowlist = true

[lfcs-storage]
exportname=/dev/loop0
```

**Penting:**
- Gunakan loop device aktual, bukan selalu `/dev/loop0`.
- Jangan menghapus section `[generic]`.
- Sesuaikan `includedir` dengan konfigurasi bawaan.
- Jika konfigurasi bawaan sudah memiliki `[generic]`, ubah bagian yang diperlukan saja.
- Jangan membuat section duplikat.

Pada contoh lesson, daemon dijalankan sebagai root dengan mengomentari `user` dan `group`, karena user `nbd` mungkin tidak mempunyai akses ke block device.

Untuk lab ini, hal tersebut hanya dilakukan jika memang diperlukan oleh environment dan setelah memahami risikonya. Jangan menerapkan privilege root secara otomatis pada production.

### Verification

Periksa kembali konfigurasi:

```bash
sudo cat <CONFIG_FILE>
```

Pastikan export name:

```text
lfcs-storage
```

dan export device mengarah ke loop device lab.

### Checkpoint

Pastikan konfigurasi tidak menunjuk ke disk sistem.

---

## TASK 9 — Restart and Verify NBD Server

**Objective:**

Menerapkan konfigurasi export dan memeriksa status daemon.

### Steps

Pada NBD Server:

```bash
sudo systemctl restart nbd-server.service
```

Periksa:

```bash
sudo systemctl status nbd-server.service
```

Periksa log:

```bash
sudo journalctl -u nbd-server.service --no-pager -n 50
```

### Verification

Pastikan service berjalan dan tidak terdapat error konfigurasi.

### Troubleshooting

Jika service gagal:

```bash
sudo journalctl -xeu nbd-server.service
```

Periksa:
- Path konfigurasi.
- Syntax INI.
- Export name.
- Loop device.
- Permission daemon.
- Apakah device masih tersedia.

### Checkpoint

Jangan lanjut sebelum service berhasil dijalankan.

---

## TASK 10 — Install NBD Client

**Objective:**

Menginstal utilities NBD Client.

### Steps

Pada NBD Client:

```bash
sudo apt update
sudo apt install nbd-client -y
```

Periksa:

```bash
dpkg -l | grep nbd-client
```

Periksa command:

```bash
command -v nbd-client
```

### Verification

Pastikan command `nbd-client` tersedia.

---

## TASK 11 — Load NBD Kernel Module

**Objective:**

Memuat kernel module agar Linux Client dapat menggunakan Network Block Device.

### Steps

Pada NBD Client:

```bash
sudo modprobe nbd
```

Periksa:

```bash
lsmod | grep nbd
```

Periksa device:

```bash
ls -l /dev/nbd*
```

### Persistent Module Loading

Edit:

```bash
sudo nano /etc/modules-load.d/modules.conf
```

Tambahkan:

```text
nbd
```

Jika file sudah berisi konfigurasi lain, pertahankan isinya dan tambahkan baris baru.

### Verification

```bash
cat /etc/modules-load.d/modules.conf
```

Pastikan module NBD tercantum.

---

## TASK 12 — List Available NBD Exports

**Objective:**

Melihat daftar export yang tersedia dari NBD Server.

### Steps

Pada NBD Client:

```bash
sudo nbd-client -l <NBD_SERVER_IP>
```

### Expected Output

Contoh:

```text
Negotiation: ..
lfcs-storage
```

### Verification

Pastikan nama export `lfcs-storage` muncul.

Jika gagal:
- Pastikan NBD Server aktif.
- Periksa konfigurasi `allowlist = true`.
- Periksa konektivitas jaringan.
- Periksa firewall dan port NBD.
- Periksa log NBD Server.

### Checkpoint

Jangan lanjut sebelum export dapat ditemukan atau penyebab kegagalannya dipahami.

---

## TASK 13 — Connect to Remote Block Device

**Objective:**

Menghubungkan NBD Client ke remote block device.

### Steps

Pada NBD Client:

```bash
sudo nbd-client <NBD_SERVER_IP> -N lfcs-storage
```

### Expected Output

Contoh:

```text
Negotiation: ..size = 1024MB
Connected /dev/nbd0
```

Device yang muncul dapat berbeda jika `/dev/nbd0` sudah digunakan.

Periksa:

```bash
lsblk
```

### Verification

Pastikan:
- NBD connection berhasil.
- Client mendapatkan NBD device.
- Ukuran remote device sekitar 1 GB.
- Device belum digunakan untuk mount lain.

### Checkpoint

Catat nama NBD device aktual.

Jangan berasumsi selalu `/dev/nbd0`.

---

## TASK 14 — Mount Remote Block Device

**Objective:**

Mount remote filesystem pada NBD Client.

### Steps

Buat mount point:

```bash
sudo mkdir -p /mnt/nbd-lab
```

Mount remote block device:

```bash
sudo mount <NBD_DEVICE> /mnt/nbd-lab
```

Contoh:

```bash
sudo mount /dev/nbd0 /mnt/nbd-lab
```

### Verification

```bash
findmnt /mnt/nbd-lab
```

```bash
df -hT
```

Periksa isi directory:

```bash
ls -la /mnt/nbd-lab
```

### Expected Output

Filesystem type menunjukkan ext4 dan mount point:

```text
/mnt/nbd-lab
```

### Checkpoint

Pastikan filesystem remote berhasil di-mount.

---

## TASK 15 — Read and Write Testing

**Objective:**

Menguji apakah NBD Client dapat membaca dan menulis data pada remote block device.

### Test 1: Create File

Pada NBD Client:

```bash
echo "Hello from NBD Client" | sudo tee /mnt/nbd-lab/client.txt
```

### Test 2: Verify File

```bash
cat /mnt/nbd-lab/client.txt
```

Expected Output:

```text
Hello from NBD Client
```

### Test 3: Verify from NBD Server

Pada NBD Server:

Jangan mount image yang sama di server selama client sedang menggunakannya.

Kita dapat memverifikasi isi file image setelah client selesai melakukan unmount dan detach. Jangan mengakses filesystem tersebut secara bersamaan melalui dua mount biasa.

### Checkpoint

Pastikan file berhasil dibuat dan dibaca melalui NBD Client.

---

## TASK 16 — Unmount NBD Filesystem

**Objective:**

Melepas filesystem sebelum memutus koneksi NBD.

### Steps

Pada NBD Client:

```bash
sync
sudo umount /mnt/nbd-lab
```

Periksa:

```bash
findmnt /mnt/nbd-lab
```

### Verification

Mount point tidak lagi menunjukkan filesystem NBD.

Jika unmount gagal:

```bash
sudo fuser -vm /mnt/nbd-lab
```

Periksa proses yang masih menggunakan mount point sebelum mencoba kembali.

Jangan menggunakan lazy atau forced unmount sebagai jalan pintas sebelum memahami proses yang masih mengakses filesystem.

---

## TASK 17 — Detach NBD Connection

**Objective:**

Memutus koneksi remote block device.

### Steps

Pada NBD Client:

```bash
lsblk
```

Pastikan filesystem sudah tidak di-mount.

Detach:

```bash
sudo nbd-client -d <NBD_DEVICE>
```

Contoh:

```bash
sudo nbd-client -d /dev/nbd0
```

Periksa kembali:

```bash
lsblk
```

### Expected Output

Sebelum detach, NBD device memiliki ukuran non-zero.

Setelah detach, device dapat terlihat dengan ukuran 0B.

### Verification

Pastikan remote block device telah dilepaskan.

---

## TASK 18 — Negative Testing and Troubleshooting

**Objective:**

Memahami bagaimana NBD merespons kondisi koneksi atau konfigurasi yang salah.

### Test 1: Invalid Export Name

Pada NBD Client:

```bash
sudo nbd-client <NBD_SERVER_IP> -N invalid-export
```

Expected:
Koneksi gagal karena export tidak ditemukan.

Pastikan tidak ada koneksi NBD yang tertinggal dari percobaan tersebut.

### Test 2: Invalid Server Address

```bash
sudo nbd-client 192.0.2.10 -N lfcs-storage
```

Expected:
Koneksi gagal atau mengalami timeout karena alamat tersebut merupakan alamat dokumentasi, bukan server lab.

### Test 3: Inspect Server Logs

Pada NBD Server:

```bash
sudo journalctl -u nbd-server.service --no-pager -n 50
```

### Test 4: Inspect Client Logs

Pada NBD Client:

```bash
sudo dmesg | tail -n 30
```

### Troubleshooting Reference

| Problem | Possible Cause |
|---|---|
| Export tidak ditemukan | Nama export salah atau allowlist |
| Connection timeout | Network atau firewall |
| Permission denied | Permission block device atau daemon |
| NBD device tidak muncul | Kernel module atau koneksi gagal |
| Mount gagal | Filesystem atau device bermasalah |
| Device busy | Masih ada proses yang menggunakan device |

### Checkpoint

Pastikan kamu dapat membedakan:
- Network problem.
- Export configuration problem.
- Permission problem.
- Block device problem.
- Filesystem problem.

---

## TASK 19 — Cleanup and Restore

**Objective:**

Membersihkan konfigurasi dan resource yang dibuat selama lab.

Pastikan client sudah melakukan unmount dan detach sebelum membersihkan resource server.

### A. NBD Client Cleanup

Pastikan:

```bash
lsblk
```

NBD device sudah tidak digunakan.

Hapus module configuration yang khusus ditambahkan untuk lab jika tidak lagi dibutuhkan.

Jangan menghapus konfigurasi module lain.

### B. NBD Server Cleanup

Hapus export `[lfcs-storage]` yang dibuat untuk lab dari konfigurasi.

Pulihkan konfigurasi awal jika backup digunakan dan tidak ada perubahan lain yang perlu dipertahankan.

Restart service:

```bash
sudo systemctl restart nbd-server.service
```

Lepaskan loop device:

```bash
sudo losetup -d <LOOP_DEVICE>
```

Hapus image lab jika sudah dipastikan tidak diperlukan:

```bash
sudo rm -f /srv/nbd-lab/nbd-disk.img
```

Hapus directory kosong:

```bash
sudo rmdir /srv/nbd-lab
```

### Verification

```bash
sudo losetup -a
lsblk
sudo exportfs -v
```

Catatan: `exportfs` adalah perintah NFS, bukan NBD. Verifikasi export NBD dilakukan melalui konfigurasi dan `nbd-client -l` jika server masih aktif.

---

# 6. Production Relevance

NBD memperkenalkan konsep remote block storage.

Hal penting yang perlu dipahami untuk pekerjaan Infrastructure, Cloud, dan SRE:

1. Remote storage dapat direpresentasikan sebagai block device.
2. Block device dapat digunakan oleh filesystem setelah koneksi terbentuk.
3. Network latency dapat memengaruhi operasi storage.
4. Koneksi yang terputus dapat mengganggu aplikasi yang sedang mengakses storage.
5. Permission daemon dan akses device harus dikontrol.
6. Filesystem biasa tidak boleh diakses secara bersamaan dari beberapa client yang melakukan mount read-write tanpa mekanisme koordinasi yang sesuai.
7. Proses unmount dan detach harus dilakukan secara teratur.

NBD tidak otomatis menyediakan high availability, replication, atau distributed filesystem.

---

# 7. Screenshot Documentation Guide

Ambil screenshot berdasarkan output aktual dari playground.

| No. | Screenshot | Bagian yang Harus Terlihat | Filename |
|---|---|---|---|
| 1 | Environment | Hostname, IP, OS kedua machine | `01-environment.png` |
| 2 | Network | Ping antar-server berhasil | `02-network-connectivity.png` |
| 3 | NBD Server Installation | Package terinstal | `03-nbd-server-installation.png` |
| 4 | Config Inspection | Path konfigurasi aktual | `04-nbd-config-inspection.png` |
| 5 | Storage Image | File image 1 GB | `05-storage-image.png` |
| 6 | Loop Device | losetup dan lsblk | `06-loop-device.png` |
| 7 | Filesystem | ext4 pada loop device | `07-filesystem-creation.png` |
| 8 | NBD Configuration | Generic dan export definition | `08-nbd-server-config.png` |
| 9 | Service | Status NBD Server | `09-nbd-server-status.png` |
| 10 | NBD Client | Package dan module | `10-nbd-client-setup.png` |
| 11 | Export Discovery | Output nbd-client -l | `11-nbd-export-list.png` |
| 12 | NBD Connection | Device berhasil terhubung | `12-nbd-connection.png` |
| 13 | Mount | findmnt dan df -hT | `13-nbd-mount.png` |
| 14 | Read Write | File client.txt | `14-nbd-read-write.png` |
| 15 | Detach | Output lsblk setelah detach | `15-nbd-detach.png` |
| 16 | Troubleshooting | Negative test dan error | `16-nbd-troubleshooting.png` |

Screenshot harus berasal dari terminal aktual, bukan expected output.

---

# 8. Knowledge Check

Jawab setelah semua task selesai:

1. Apa fungsi Network Block Device?
2. Apa perbedaan NBD dan NFS?
3. Apa fungsi `nbd-server`?
4. Apa fungsi `nbd-client`?
5. Apa fungsi `modprobe nbd`?
6. Apa fungsi `allowlist = true`?
7. Apa fungsi `exportname`?
8. Apa fungsi parameter `-N`?
9. Apa fungsi parameter `-l`?
10. Apa fungsi parameter `-d`?
11. Mengapa filesystem harus di-unmount sebelum detach?
12. Mengapa disk sistem tidak boleh sembarangan diekspor melalui NBD?
13. Mengapa filesystem biasa tidak boleh di-mount read-write secara bersamaan oleh beberapa client tanpa mekanisme koordinasi?

---

# 9. Completion Checklist

- [ ] Environment kedua machine diperiksa.
- [ ] Network connectivity berhasil.
- [ ] NBD Server terinstal.
- [ ] Lokasi konfigurasi NBD diketahui.
- [ ] Dedicated storage image dibuat.
- [ ] Loop device berhasil dibuat.
- [ ] Filesystem ext4 berhasil dibuat.
- [ ] NBD export dikonfigurasi.
- [ ] NBD Server aktif.
- [ ] NBD Client terinstal.
- [ ] Kernel module berhasil dimuat.
- [ ] Export berhasil ditemukan.
- [ ] Remote block device berhasil dihubungkan.
- [ ] Filesystem berhasil di-mount.
- [ ] Read/write test berhasil.
- [ ] Filesystem berhasil di-unmount.
- [ ] NBD connection berhasil di-detach.
- [ ] Negative testing dilakukan.
- [ ] Cleanup berhasil.
- [ ] Screenshot dokumentasi tersedia.

---

## 10. Lab Status

Status: NOT STARTED

Lab dinyatakan selesai setelah seluruh task diverifikasi menggunakan output aktual dari terminal.

README GitHub dibuat setelah praktik selesai, berdasarkan konfigurasi dan hasil aktual dari lab.
