
# LFCS Hands-on Lab: Use Remote Filesystems NFS

## Informasi Lab

| Komponen | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Category | Storage Management |
| Topic | Use Remote Filesystems NFS |
| Level | Beginner – Intermediate |
| Environment | KodeKloud Linux Playground |
| OS | Ubuntu / Linux |
| Tools | NFS, systemd, mount, exportfs, firewall |
| Duration | 90–120 menit |
| Status | Not Started |

---

## 1. Overview

Pada lab ini kita akan mengimplementasikan Network File System (NFS) untuk memungkinkan dua Linux machine berbagi filesystem melalui jaringan.

NFS menggunakan model client-server:

- NFS Server: menyediakan directory yang dapat diakses melalui jaringan.
- NFS Client: melakukan mount terhadap directory yang diekspor oleh server.
- Shared Directory: directory yang dibagikan oleh server kepada client.

### Architecture

```text
             NETWORK
                |
       +--------+--------+
       |                 |
+--------------+  +--------------+
|  NFS SERVER  |  |  NFS CLIENT  |
|              |  |              |
| Ubuntu Linux |  | Ubuntu Linux |
|              |  |              |
| /srv/nfs/    |  | /mnt/nfs/    |
| shared       |  | shared       |
|              |  |              |
| NFS Server   |  | NFS Client   |
+--------------+  +--------------+
       |                 |
       +-----------------+
          Shared Files
```

### Lab Scenario

Sebuah perusahaan memiliki dua Linux server.

Tim Infrastructure ingin menyediakan shared storage agar file yang disimpan di NFS Server dapat diakses oleh NFS Client.

Kita diminta untuk:

1. Memeriksa environment dan konektivitas kedua server.
2. Menginstal NFS Server.
3. Membuat shared directory.
4. Mengonfigurasi `/etc/exports`.
5. Mengekspor directory menggunakan `exportfs`.
6. Menginstal NFS Client.
7. Melakukan mount NFS share.
8. Menguji read dan write dari client.
9. Mengonfigurasi persistent mount menggunakan `/etc/fstab`.
10. Melakukan troubleshooting dan negative testing.

---

## 2. Prerequisites

Pastikan tersedia:

- Dua Linux machine yang dapat saling berkomunikasi.
- Akses sudo pada kedua machine.
- Koneksi jaringan antar-server.
- Package manager yang dapat digunakan untuk instalasi package.

### Pembagian server

| Machine | Role | Directory |
|---|---|---|
| Server 1 | NFS Server | `/srv/nfs/shared` |
| Server 2 | NFS Client | `/mnt/nfs/shared` |

Catatan:
- Gunakan IP address aktual dari environment.
- Jangan menggunakan IP contoh sebelum mengetahui IP server.
- Jika playground hanya menyediakan satu machine, jangan langsung menganggap lab ini setara dengan implementasi dua server. Kita perlu menyesuaikan topologi terlebih dahulu.

---

# 3. LAB TASKS

## TASK 1 — Environment Inspection

**Objective:**

Memeriksa sistem operasi, hostname, user, hak akses, dan network interface pada kedua machine.

### Steps

Jalankan pada NFS Server dan NFS Client:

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

### Verification

Pastikan:
- Kedua machine memiliki hostname yang dapat dibedakan.
- Kedua machine memiliki IP address.
- User memiliki akses sudo.
- Kita mengetahui IP address masing-masing machine.

### Expected Output

Contoh format output:

```text
NFS Server:
Hostname: nfs-server
IP: 192.168.1.10

NFS Client:
Hostname: nfs-client
IP: 192.168.1.20
```

IP tersebut hanya ilustrasi, bukan IP yang harus digunakan.

### Checkpoint

Catat:
- NFS Server IP
- NFS Client IP
- Operating System
- Hostname kedua machine

Jangan lanjut sebelum informasi ini diketahui.

---

## TASK 2 — Network Connectivity Testing

**Objective:**

Memastikan NFS Server dan NFS Client dapat berkomunikasi.

### Steps

Dari NFS Client, jalankan:

```bash
ping -c 4 <NFS_SERVER_IP>
```

Ganti `<NFS_SERVER_IP>` dengan IP aktual NFS Server.

Periksa koneksi dari server ke client:

```bash
ping -c 4 <NFS_CLIENT_IP>
```

### Verification

```bash
ip route
```

Pastikan komunikasi jaringan berhasil.

### Expected Output

```text
4 packets transmitted, 4 received,
0% packet loss
```

### Troubleshooting

Jika ping gagal:

```bash
ip -br addr
ip route
```

Periksa:
- IP address.
- Network interface.
- Routing.
- Firewall.
- Apakah kedua machine berada pada jaringan yang dapat saling berkomunikasi.

### Checkpoint

Jangan lanjut jika konektivitas antar-machine belum berhasil.

---

## TASK 3 — Install NFS Server

**Objective:**

Menginstal package NFS Server pada machine yang bertindak sebagai server.

### Steps

Jalankan pada NFS Server:

```bash
sudo apt update
sudo apt install nfs-kernel-server -y
```

### Verification

```bash
dpkg -l | grep nfs-kernel-server
```

Periksa service:

```bash
sudo systemctl status nfs-kernel-server
```

Jika service belum aktif:

```bash
sudo systemctl enable --now nfs-kernel-server
```

### Expected Output

Service menunjukkan status:

```text
Active: active (exited)
```

atau status aktif yang sesuai dengan versi dan konfigurasi sistem.

### Checkpoint

Pastikan package NFS Server sudah terinstal dan service dapat dijalankan.

---

## TASK 4 — Create NFS Shared Directory

**Objective:**

Membuat directory yang akan dibagikan kepada NFS Client.

### Steps

Jalankan pada NFS Server:

```bash
sudo mkdir -p /srv/nfs/shared
```

Buat file pengujian:

```bash
echo "Hello from NFS Server" | sudo tee /srv/nfs/shared/server.txt
```

Periksa directory:

```bash
ls -ld /srv/nfs/shared
ls -l /srv/nfs/shared
```

### Verification

```bash
cat /srv/nfs/shared/server.txt
```

### Expected Output

```text
Hello from NFS Server
```

### Checkpoint

Pastikan directory dan file berhasil dibuat.

---

## TASK 5 — Configure /etc/exports

**Objective:**

Mengatur directory yang akan diekspor oleh NFS Server.

### Steps

Backup konfigurasi terlebih dahulu:

```bash
sudo cp -a /etc/exports /etc/exports.bak
```

Edit file:

```bash
sudo nano /etc/exports
```

Tambahkan konfigurasi berikut:

```text
/srv/nfs/shared <NFS_CLIENT_IP>(rw,sync,no_subtree_check)
```

Ganti `<NFS_CLIENT_IP>` dengan IP aktual NFS Client.

### Penjelasan Export Options

| Option | Fungsi |
|---|---|
| rw | Mengizinkan read dan write |
| ro | Hanya mengizinkan read |
| sync | Menulis perubahan secara sinkron |
| async | Mengizinkan penulisan asynchronous |
| no_subtree_check | Menonaktifkan subtree checking |
| no_root_squash | Tidak melakukan root squashing |

Penting:
- Jangan menggunakan `no_root_squash` untuk konfigurasi lab ini.
- Secara default, root pada client akan terkena root squashing.
- Gunakan opsi yang paling terbatas sesuai kebutuhan akses.

### Verification

```bash
sudo cat /etc/exports
```

Pastikan IP Client dan opsi export sudah benar.

---

## TASK 6 — Apply NFS Export Configuration

**Objective:**

Menerapkan konfigurasi export yang sudah dibuat.

### Steps

Jalankan pada NFS Server:

```bash
sudo exportfs -r
```

Tampilkan daftar export:

```bash
sudo exportfs -v
```

### Verification

```bash
sudo exportfs -s
```

### Expected Output

Contoh:

```text
/srv/nfs/shared
    <NFS_CLIENT_IP>(sync,wdelay,hide,
    no_subtree_check,sec=sys,rw,...)
```

Detail output dapat berbeda berdasarkan versi NFS dan sistem operasi.

### Checkpoint

Pastikan `/srv/nfs/shared` sudah terdaftar sebagai exported filesystem.

---

## TASK 7 — Install NFS Client

**Objective:**

Menginstal package yang diperlukan agar machine dapat melakukan mount NFS share.

### Steps

Jalankan pada NFS Client:

```bash
sudo apt update
sudo apt install nfs-common -y
```

### Verification

```bash
dpkg -l | grep nfs-common
```

Periksa command:

```bash
command -v mount.nfs
```

### Expected Output

```text
/usr/sbin/mount.nfs
```

### Checkpoint

Pastikan NFS Client package telah terinstal.

---

## TASK 8 — Discover NFS Exports

**Objective:**

Memeriksa directory yang diekspor oleh NFS Server dari sisi Client.

### Steps

Jalankan pada NFS Client:

```bash
showmount -e <NFS_SERVER_IP>
```

### Expected Output

```text
Export list for <NFS_SERVER_IP>:
/srv/nfs/shared <NFS_CLIENT_IP>
```

### Verification

Pastikan shared directory muncul pada daftar export.

### Troubleshooting

Jika tidak muncul:
- Periksa konfigurasi `/etc/exports`.
- Periksa hasil `sudo exportfs -v`.
- Pastikan NFS Server aktif.
- Periksa firewall dan network connectivity.

Catatan: `showmount` menggunakan mekanisme RPC yang dapat dipengaruhi konfigurasi NFS server. Kegagalan command ini tidak selalu membuktikan bahwa semua versi NFS tidak dapat diakses.

---

## TASK 9 — Mount NFS Share

**Objective:**

Menghubungkan directory NFS Server ke filesystem NFS Client.

### Steps

Pada NFS Client:

```bash
sudo mkdir -p /mnt/nfs/shared
```

Lakukan mount:

```bash
sudo mount -t nfs <NFS_SERVER_IP>:/srv/nfs/shared /mnt/nfs/shared
```

### Verification

```bash
findmnt /mnt/nfs/shared
```

Periksa filesystem:

```bash
df -hT
```

### Expected Output

Mount point menunjukkan sumber:

```text
<NFS_SERVER_IP>:/srv/nfs/shared
```

Filesystem type dapat terlihat sebagai `nfs` atau `nfs4`, tergantung versi dan negosiasi mount.

### Checkpoint

Pastikan NFS share berhasil di-mount pada `/mnt/nfs/shared`.

---

## TASK 10 — Read and Write Testing

**Objective:**

Menguji apakah file dari NFS Server dapat dibaca dan ditulis melalui NFS Client.

### Test 1: Read

Pada NFS Client:

```bash
cat /mnt/nfs/shared/server.txt
```

Expected Output:

```text
Hello from NFS Server
```

### Test 2: Write

Pada NFS Client:

```bash
echo "Hello from NFS Client" | sudo tee /mnt/nfs/shared/client.txt
```

### Test 3: Verify from Server

Kembali ke NFS Server:

```bash
ls -l /srv/nfs/shared
cat /srv/nfs/shared/client.txt
```

Expected Output:

```text
Hello from NFS Client
```

### Checkpoint

Pastikan file yang dibuat melalui Client muncul di directory Server.

Catatan:
Keberhasilan write bergantung pada permission directory dan file di sisi server. Jika ditolak, periksa ownership, mode permission, dan mapping user terlebih dahulu. Jangan langsung menggunakan chmod 777.

---

## TASK 11 — Configure Persistent Mount with /etc/fstab

**Objective:**

Membuat NFS share otomatis di-mount setelah sistem melakukan reboot.

### Steps

Pada NFS Client, backup konfigurasi:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

Edit:

```bash
sudo nano /etc/fstab
```

Tambahkan:

```text
<NFS_SERVER_IP>:/srv/nfs/shared /mnt/nfs/shared nfs defaults,_netdev 0 0
```

Keterangan:

| Field | Fungsi |
|---|---|
| NFS source | Lokasi export pada server |
| Mount point | Directory tujuan pada client |
| nfs | Filesystem type |
| defaults | Default mount options |
| _netdev | Menandai filesystem membutuhkan network |
| 0 | Dump |
| 0 | fsck pass |

### Verification

Jangan langsung reboot.

Uji konfigurasi:

```bash
sudo mount -a
```

Periksa:

```bash
findmnt /mnt/nfs/shared
```

Jika tersedia, lakukan pengujian reboot hanya setelah konfigurasi dipastikan benar dan akses ke server tetap tersedia.

### Checkpoint

Pastikan konfigurasi `/etc/fstab` tidak menghasilkan error.

---

## TASK 12 — Unmount and Remount

**Objective:**

Memahami proses melepas dan memasang kembali NFS filesystem.

### Steps

Pada NFS Client:

```bash
sudo umount /mnt/nfs/shared
```

Verifikasi:

```bash
findmnt /mnt/nfs/shared
```

Mount kembali:

```bash
sudo mount /mnt/nfs/shared
```

Perintah tersebut menggunakan konfigurasi `/etc/fstab`.

### Verification

```bash
findmnt /mnt/nfs/shared
cat /mnt/nfs/shared/server.txt
```

### Checkpoint

Pastikan filesystem berhasil di-mount kembali dan file masih dapat dibaca.

---

## TASK 13 — Negative Testing and Troubleshooting

**Objective:**

Memahami bagaimana NFS merespons konfigurasi atau kondisi yang salah.

### Test 1: Invalid Server IP

Coba periksa export menggunakan IP yang tidak benar:

```bash
showmount -e 192.0.2.10
```

Alamat tersebut merupakan alamat dokumentasi untuk simulasi, bukan server lab.

Expected:
Command dapat gagal karena server tidak dapat dijangkau.

### Test 2: Invalid Export Path

Coba mount path yang tidak diekspor:

```bash
sudo mount -t nfs <NFS_SERVER_IP>:/invalid/path /mnt/nfs/shared
```

Expected:
Mount gagal karena export path tidak tersedia atau tidak diizinkan.

### Test 3: Inspect NFS Logs

Pada NFS Server:

```bash
sudo journalctl -u nfs-kernel-server --no-pager -n 50
```

Pada Client:

```bash
sudo dmesg | tail -n 30
```

### Troubleshooting Checklist

| Problem | Possible Cause |
|---|---|
| Mount timeout | Network atau firewall |
| Access denied | Client tidak diizinkan dalam exports |
| No such file or directory | Export path salah |
| Permission denied saat write | Filesystem permission atau root squashing |
| Mount gagal | NFS package atau service bermasalah |

### Checkpoint

Pastikan kamu dapat membedakan masalah network, export configuration, dan filesystem permission.

---

## TASK 14 — Cleanup and Restore

**Objective:**

Membersihkan resource lab dan mengembalikan konfigurasi sistem.

Lakukan hanya setelah semua task selesai dan hasil pengujian sudah dicatat.

### Steps

Pada NFS Client:

```bash
sudo umount /mnt/nfs/shared
```

Hapus konfigurasi NFS dari `/etc/fstab` yang ditambahkan untuk lab.

Pada NFS Server:

Edit `/etc/exports` dan hapus baris export lab.

Terapkan:

```bash
sudo exportfs -ra
```

Verifikasi:

```bash
sudo exportfs -v
```

Jika ingin menghapus package dan directory lab, lakukan setelah memastikan tidak ada data penting di dalamnya.

### Checkpoint

Pastikan konfigurasi lab tidak lagi aktif dan tidak ada filesystem yang masih ter-mount.

---

# 4. Production Relevance

Konsep yang dipelajari dalam lab ini sering digunakan untuk:

1. Shared storage antar-Linux server.
2. Shared application files.
3. Centralized storage untuk beberapa server.
4. Shared volume pada lingkungan Linux.
5. Integrasi storage pada beberapa workload.

Hal yang harus diperhatikan di production:

- Batasi client yang boleh mengakses NFS.
- Hindari `no_root_squash` tanpa kebutuhan yang jelas.
- Atur ownership dan permission dengan benar.
- Pertimbangkan network security dan firewall.
- Gunakan opsi mount yang sesuai kebutuhan.
- Monitor availability dan latency NFS.
- Siapkan backup untuk data penting.

---

# 5. Screenshot Documentation Guide

Ambil screenshot setelah task terkait berhasil diverifikasi.

| No. | Screenshot | Bagian yang Harus Terlihat | Filename |
|---|---|---|---|
| 1 | Environment Inspection | Hostname, IP, OS kedua server | `01-environment-inspection.png` |
| 2 | Network Connectivity | Ping berhasil antar-server | `02-network-connectivity.png` |
| 3 | NFS Server Installation | Package dan service status | `03-nfs-server-installation.png` |
| 4 | Shared Directory | Directory dan file server.txt | `04-nfs-shared-directory.png` |
| 5 | NFS Exports | Isi konfigurasi /etc/exports | `05-nfs-exports.png` |
| 6 | Export Verification | Output exportfs -v | `06-export-verification.png` |
| 7 | NFS Client Installation | Package nfs-common | `07-nfs-client-installation.png` |
| 8 | Export Discovery | Output showmount -e | `08-nfs-export-discovery.png` |
| 9 | NFS Mount | Output findmnt dan df -hT | `09-nfs-mount.png` |
| 10 | Read and Write Test | File dari client terlihat di server | `10-nfs-read-write-test.png` |
| 11 | Persistent Mount | Baris fstab dan hasil mount -a | `11-persistent-mount.png` |
| 12 | Troubleshooting | Contoh negative test dan error | `12-nfs-troubleshooting.png` |

Jangan mengambil screenshot dari expected output. Screenshot harus berasal dari hasil terminal aktual.

---

# 6. Knowledge Check

Jawab pertanyaan berikut setelah menyelesaikan lab.

1. Apa fungsi NFS dalam Linux?
2. Apa perbedaan NFS Server dan NFS Client?
3. Apa fungsi file `/etc/exports`?
4. Apa perbedaan `rw` dan `ro`?
5. Apa fungsi `exportfs -r`?
6. Apa fungsi `exportfs -v`?
7. Apa perbedaan `mount` dan `umount`?
8. Mengapa konfigurasi `/etc/fstab` diperlukan?
9. Apa fungsi `_netdev`?
10. Apa yang dimaksud dengan root squashing?
11. Mengapa `no_root_squash` harus digunakan dengan hati-hati?
12. Bagaimana cara memeriksa NFS export dari client?

---

# 7. Completion Checklist

- [ ] Memeriksa environment kedua server.
- [ ] Memastikan konektivitas jaringan.
- [ ] Menginstal NFS Server.
- [ ] Membuat shared directory.
- [ ] Mengonfigurasi `/etc/exports`.
- [ ] Menerapkan export configuration.
- [ ] Menginstal NFS Client.
- [ ] Memeriksa daftar export.
- [ ] Melakukan mount NFS share.
- [ ] Menguji read dan write.
- [ ] Mengonfigurasi persistent mount.
- [ ] Menguji unmount dan remount.
- [ ] Melakukan negative testing.
- [ ] Melakukan cleanup.
- [ ] Mengambil screenshot dokumentasi.

---

## 8. Lab Status

**Status: Not Started**

Lab dinyatakan selesai setelah seluruh task berhasil diverifikasi, troubleshooting dipahami, dan hasil aktual sudah didokumentasikan.

README GitHub akan dibuat setelah lab selesai berdasarkan konfigurasi, command, dan output aktual dari environment.
