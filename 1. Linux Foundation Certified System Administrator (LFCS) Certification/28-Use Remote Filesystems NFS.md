
# LFCS — Use Remote Filesystems (NFS)

## 1. Informasi Materi

| Detail | Keterangan |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Linux Storage Management |
| Topic | Use Remote Filesystems — NFS |
| Level | Beginner – Intermediate |
| Environment | Ubuntu / Linux |
| Tools | NFS, nfs-kernel-server, nfs-common, exportfs, mount, umount |
| Status | Theory |

---

## 2. Overview

Pada materi sebelumnya, kita mempelajari local filesystem dan local block storage, yaitu data yang berada pada sistem yang sedang kita gunakan.

Namun, dalam lingkungan server, terkadang kita membutuhkan data yang berada pada komputer lain.

Untuk kebutuhan tersebut, Linux dapat menggunakan **Network File System (NFS)**.

NFS adalah protokol yang memungkinkan komputer Linux berbagi filesystem atau direktori melalui jaringan.

Dengan NFS:
- Server menyediakan direktori untuk dibagikan.
- Client mengakses direktori tersebut melalui jaringan.
- Client dapat melakukan mount remote filesystem seolah-olah direktori tersebut tersedia secara lokal.

[Dokumentasi] [Transcript]

---

## 3. Understanding NFS Architecture

NFS menggunakan model client-server.

Terdapat dua komponen utama:

1. **NFS Server** — komputer yang membagikan direktori atau filesystem.
2. **NFS Client** — komputer yang mengakses dan melakukan mount terhadap direktori yang dibagikan server.

### Architecture

```text
          Network
             |
    +--------+--------+
    |                 |
    v                 v
+-----------+    +-----------+
| NFS Server|    | NFS Client|
|           |    |           |
| /srv/share|--->| /mnt/share|
|           | NFS|           |
+-----------+    +-----------+
```

Alur kerja:

1. Administrator mengonfigurasi NFS Server.
2. Server menentukan direktori yang akan dibagikan.
3. Server menentukan client yang diizinkan mengakses direktori.
4. NFS Client memasang remote directory menggunakan `mount`.
5. Client dapat mengakses data sesuai permission dan export options.

[Dokumentasi] [Transcript]

---

## 4. Configuring the NFS Server

NFS Server adalah komputer yang menyediakan direktori agar dapat diakses oleh komputer lain.

### 4.1 Install NFS Server Package

Pada Ubuntu, install package:

```bash
sudo apt install nfs-kernel-server
```

Package `nfs-kernel-server` menyediakan komponen yang diperlukan untuk menjalankan NFS Server.

### 4.2 Configure Shared Directories

Konfigurasi direktori yang akan dibagikan disimpan pada:

```text
/etc/exports
```

Buka file konfigurasi:

```bash
sudo vim /etc/exports
```

File tersebut digunakan untuk menentukan:
- Direktori yang akan dibagikan.
- Hostname atau IP address client yang diizinkan.
- Export options yang mengatur hak akses dan perilaku NFS.

### 4.3 NFS Export Declaration Syntax

Format umum:

```text
/shared/directory client(options)
```

Contoh:

```text
/nfs/disk1/backups hostname1(rw,sync,no_subtree_check)
```

Keterangan:

| Bagian | Fungsi |
|---|---|
| `/nfs/disk1/backups` | Direktori yang dibagikan |
| `hostname1` | Client yang diizinkan |
| `rw` | Read dan write |
| `sync` | Synchronous write |
| `no_subtree_check` | Menonaktifkan subtree checking |

Client dapat ditentukan menggunakan:
- Hostname.
- Fully Qualified Domain Name (FQDN).
- IP address.
- IP address range dengan CIDR notation.

Contoh menggunakan IP address:

```text
/nfs/disk1/backups 10.0.0.9(rw,sync,no_subtree_check)
```

Contoh menggunakan CIDR:

```text
/nfs/disk1/backups 10.0.16.0/24(rw,sync,no_subtree_check)
```

[Dokumentasi] [Transcript]

---

## 5. Understanding NFS Export Options

Export options menentukan bagaimana client dapat mengakses shared directory.

### 5.1 rw — Read Write

```text
rw
```

Memberikan izin kepada client untuk membaca dan menulis data.

### 5.2 ro — Read Only

```text
ro
```

Client hanya dapat membaca data dan tidak dapat melakukan perubahan melalui akses NFS tersebut.

### 5.3 sync — Synchronous Write

```text
sync
```

NFS memastikan data ditulis ke storage sebelum operasi dilaporkan berhasil.

Karakteristik:
- Lebih mengutamakan konsistensi penyimpanan.
- Dapat memiliki performa lebih rendah dibandingkan asynchronous write.

### 5.4 async — Asynchronous Write

```text
async
```

Server dapat melaporkan operasi write selesai sebelum data benar-benar disimpan ke storage.

Karakteristik:
- Dapat meningkatkan performa.
- Memiliki risiko kehilangan data jika server mengalami reboot atau crash sebelum data tersimpan.

### 5.5 no_subtree_check

```text
no_subtree_check
```

Menonaktifkan subtree checking.

Subtree checking digunakan untuk memastikan file yang diminta client berada dalam subdirektori yang memang diekspor.

Jika subtree checking aktif, pemindahan atau perubahan nama file pada struktur direktori tertentu dapat menimbulkan masalah.

Menonaktifkannya dapat menghindari beberapa masalah tersebut.

### 5.6 no_root_squash

```text
no_root_squash
```

Secara default, NFS menerapkan root squashing.

Artinya, akses root dari client dipetakan menjadi user dengan privilege lebih rendah, yaitu `nobody` pada contoh materi.

Dengan `no_root_squash`, root pada client dapat mempertahankan privilege root ketika mengakses remote filesystem.

**Security Warning:**

`no_root_squash` dapat meningkatkan risiko keamanan. Jangan menggunakannya tanpa kebutuhan yang jelas dan pembatasan client yang ketat.

[Dokumentasi] [Transcript]

---

## 6. Understanding /etc/exports

File `/etc/exports` menjadi pusat konfigurasi shared directories pada NFS Server.

Contoh:

```text
/nfs/disk1/backups hostname1(rw,sync,no_subtree_check)
/srv/homes hostname2(ro,sync,no_subtree_check)
```

Penjelasan:

- Share pertama memberikan akses read-write kepada `hostname1`.
- Share kedua memberikan akses read-only kepada `hostname2`.

Satu direktori juga dapat dibagikan kepada beberapa client dengan options yang berbeda.

### 6.1 Wildcard Client Specification

NFS mendukung wildcard untuk menentukan client.

Contoh:

```text
/etc *.example.com(ro,sync,no_subtree_check)
```

Wildcard `*` mencocokkan bagian hostname sebelum `example.com`.

Contoh client:
- `server1.example.com`
- `mail.example.com`

Untuk mengizinkan semua client, materi juga menunjukkan penggunaan wildcard `*`.

**Penting:** Jangan menambahkan spasi antara hostname atau wildcard dengan tanda kurung export options.

Benar:

```text
/etc *.example.com(ro,sync,no_subtree_check)
```

Tidak benar:

```text
/etc *.example.com (ro,sync,no_subtree_check)
```

[Dokumentasi] [Transcript]

---

## 7. Applying NFS Export Configuration

Setelah mengubah `/etc/exports`, server perlu diberi tahu untuk memperbarui daftar shared directories.

### 7.1 Re-export Directories

```bash
sudo exportfs -r
```

Keterangan:
- `exportfs`: utility untuk mengelola NFS exports.
- `-r`: melakukan re-export berdasarkan konfigurasi `/etc/exports`.

Perintah ini memperbarui daftar export, termasuk membagikan konfigurasi baru dan melepaskan export yang sudah dihapus dari konfigurasi.

### 7.2 Verify Current Exports

```bash
sudo exportfs -v
```

Opsi:
- `-v`: verbose output.

Command tersebut menampilkan:
- Direktori yang sedang dibagikan.
- Client yang diizinkan.
- Export options yang aktif.

Output dapat memperlihatkan opsi default yang diterapkan server meskipun tidak ditulis secara eksplisit di `/etc/exports`.

### 7.3 Read Exports Manual

```bash
man exports
```

Manual page menjelaskan syntax dan berbagai export options.

[Dokumentasi] [Transcript]

---

## 8. Configuring the NFS Client

NFS Client adalah komputer yang mengakses shared directory dari NFS Server.

### 8.1 Install NFS Client Utilities

Pada Ubuntu:

```bash
sudo apt install nfs-common
```

Package `nfs-common` menyediakan utility yang diperlukan untuk mengakses NFS share.

### 8.2 Mount NFS Share

Format umum:

```bash
sudo mount IP_or_hostname_of_server:/path/to/remote/directory /path/to/local/directory
```

Terdapat tiga komponen penting:

1. IP address atau hostname NFS Server.
2. Path direktori remote yang dibagikan.
3. Local mount point pada client.

Contoh:

```bash
sudo mount 127.0.0.1:/etc /mnt
```

Keterangan:
- `127.0.0.1`: alamat server pada contoh.
- `/etc`: direktori remote yang dibagikan.
- `/mnt`: local mount point.

Client juga dapat menggunakan hostname:

```bash
sudo mount server1:/etc /mnt
```

Setelah berhasil, direktori remote dapat diakses melalui `/mnt`.

[Dokumentasi] [Transcript]

---

## 9. Unmount NFS Share

Jika remote filesystem tidak lagi diperlukan, client dapat melepaskannya menggunakan `umount`.

Contoh:

```bash
sudo umount /mnt
```

Perintah tersebut melepaskan NFS share dari local mount point `/mnt`.

Setelah unmount, direktori remote tidak lagi diakses melalui mount point tersebut.

Sebelum unmount, pastikan tidak ada proses yang masih menggunakan mount point.

[Dokumentasi] [Transcript]

---

## 10. Auto-Mount NFS at Boot

Mount manual tidak otomatis dipertahankan setelah sistem reboot.

Untuk mengaktifkan automatic mounting, konfigurasi dilakukan melalui:

```text
/etc/fstab
```

Buka file:

```bash
sudo vim /etc/fstab
```

Tambahkan entry:

```text
127.0.0.1:/etc /mnt nfs defaults 0 0
```

### 10.1 Understanding /etc/fstab Fields

Format entry:

```text
SOURCE MOUNT_POINT FILESYSTEM_TYPE OPTIONS DUMP PASS
```

Penjelasan:

| Field | Value | Keterangan |
|---|---|---|
| Source | `127.0.0.1:/etc` | Remote directory |
| Mount Point | `/mnt` | Lokasi mount lokal |
| Filesystem Type | `nfs` | Jenis filesystem |
| Options | `defaults` | Mount options |
| Dump | `0` | Tidak digunakan untuk dump |
| Pass | `0` | Tidak melakukan filesystem check seperti filesystem lokal |

Contoh:

```text
127.0.0.1:/etc /mnt nfs defaults 0 0
```

Mount options dapat disesuaikan dengan kebutuhan.

### 10.2 Important Consideration

Sebelum menggunakan automatic mounting, pastikan:
- NFS Server dapat dijangkau.
- Direktori remote tersedia.
- NFS Client memiliki utility yang diperlukan.
- Firewall mengizinkan traffic NFS.

[Dokumentasi] [Transcript]

---

## 11. Firewall and Network Considerations

NFS membutuhkan komunikasi antara client dan server melalui jaringan.

Firewall atau network restrictions dapat menyebabkan client gagal mengakses remote filesystem.

Materi menekankan bahwa:
- NFS Server harus dapat dijangkau client.
- Firewall server harus mengizinkan traffic NFS.
- Firewall client dan network restrictions juga harus diperiksa.

Jika mount gagal, jangan hanya memeriksa konfigurasi filesystem. Periksa juga konektivitas jaringan dan firewall.

[Dokumentasi]

---

## 12. Important Commands Summary

| Command | Fungsi |
|---|---|
| `sudo apt install nfs-kernel-server` | Install NFS Server |
| `sudo vim /etc/exports` | Mengedit export configuration |
| `sudo exportfs -r` | Memperbarui daftar NFS exports |
| `sudo exportfs -v` | Menampilkan exports dan options |
| `man exports` | Membaca dokumentasi export configuration |
| `sudo apt install nfs-common` | Install NFS Client utilities |
| `sudo mount server:/remote/path /mnt` | Mount remote NFS share |
| `sudo umount /mnt` | Unmount NFS share |
| `sudo vim /etc/fstab` | Mengatur automatic mounting |

---

## 13. Troubleshooting

### Problem 1 — NFS Share Not Accessible

Kemungkinan penyebab:
- NFS Server belum dikonfigurasi.
- Client tidak diizinkan dalam `/etc/exports`.
- Network tidak dapat menjangkau server.
- Firewall memblokir traffic NFS.

Periksa konfigurasi:

```bash
sudo exportfs -v
```

### Problem 2 — Changes in /etc/exports Not Applied

Setelah mengubah konfigurasi, jalankan:

```bash
sudo exportfs -r
```

Kemudian verifikasi:

```bash
sudo exportfs -v
```

### Problem 3 — Mount Failed

Periksa:
- IP address atau hostname server.
- Remote directory.
- Local mount point.
- NFS Client utilities.
- Firewall dan network connectivity.

### Problem 4 — Cannot Unmount NFS Share

Pastikan tidak ada proses yang sedang menggunakan mount point.

Periksa:

```bash
findmnt /mnt
```

Periksa proses yang menggunakan mount point:

```bash
sudo fuser -vm /mnt
```

---

## 14. Production Relevance

NFS banyak digunakan untuk kebutuhan shared storage dalam lingkungan Linux.

### Linux System Administration
- Mengelola shared directory.
- Mengatur akses client.
- Melakukan mount dan unmount remote filesystem.

### DevOps Engineering
- Menyediakan shared storage untuk beberapa server.
- Mengelola data yang harus dapat diakses oleh beberapa workload.
- Mengotomatisasi mounting melalui konfigurasi sistem.

### Cloud Engineering
- Mengakses remote filesystem dari virtual machines.
- Menghubungkan beberapa server ke shared storage.

### SRE
- Memahami dependensi jaringan pada storage.
- Melakukan troubleshooting NFS connectivity.
- Memahami risiko availability ketika remote storage tidak dapat dijangkau.

---

## 15. Knowledge Check

1. Apa yang dimaksud dengan NFS?
2. Apa perbedaan NFS Server dan NFS Client?
3. Apa fungsi package `nfs-kernel-server`?
4. Apa fungsi file `/etc/exports`?
5. Apa perbedaan export options `rw` dan `ro`?
6. Apa perbedaan `sync` dan `async`?
7. Apa fungsi `no_subtree_check`?
8. Apa yang dimaksud dengan root squashing?
9. Apa risiko penggunaan `no_root_squash`?
10. Apa fungsi `exportfs -r`?
11. Apa fungsi `exportfs -v`?
12. Apa fungsi package `nfs-common`?
13. Bagaimana syntax umum untuk melakukan mount NFS?
14. Apa perbedaan `mount` dan `umount`?
15. Bagaimana cara membuat NFS share otomatis ter-mount setelah reboot?
16. Mengapa firewall perlu diperiksa ketika NFS mount gagal?

---

## 16. Completion Checklist

- [ ] Memahami konsep NFS.
- [ ] Memahami NFS Server dan NFS Client.
- [ ] Memahami instalasi NFS Server.
- [ ] Memahami konfigurasi `/etc/exports`.
- [ ] Memahami client specification.
- [ ] Memahami export options.
- [ ] Memahami root squashing.
- [ ] Memahami fungsi `exportfs -r`.
- [ ] Memahami fungsi `exportfs -v`.
- [ ] Memahami instalasi NFS Client.
- [ ] Memahami mount dan unmount NFS.
- [ ] Memahami automatic mounting melalui `/etc/fstab`.
- [ ] Memahami network dan firewall considerations.

## 17. Status Pembelajaran

**Current Status:** Theory — Not Started

Setelah kamu selesai mempelajari materi ini dan menjawab Knowledge Check, beri tahu saya.

Tahap berikutnya adalah Hands-on Lab yang akan mempraktikkan konfigurasi NFS Server dan NFS Client secara bertahap.
