
# HANDS-ON LAB
# Start, Stop and Check Status of Network Services

## 1. Lab Information

- **Course:** Linux Foundation Certified System Administrator (LFCS)
- **Category:** Linux Networking
- **Topic:** Start, Stop and Check Status of Network Services
- **Level:** Beginner - Intermediate
- **Environment:** Ubuntu Server / KodeKloud Playground
- **Tools:** ss, netstat, systemctl, ps, lsof
- **Estimated Duration:** 90–120 minutes
- **Status:** Not Started

---

## 2. Lab Overview

Lab ini berfokus pada pengelolaan network services di Linux.

Kamu akan melakukan praktik:

1. Memeriksa service yang sedang berjalan.
2. Mengidentifikasi listening TCP dan UDP ports.
3. Memahami local address dan port.
4. Memeriksa status SSH dan service lainnya.
5. Menghentikan dan menjalankan service.
6. Mengelola service startup.
7. Mengidentifikasi PID.
8. Memeriksa process menggunakan `ps`.
9. Memeriksa open files dan sockets menggunakan `lsof`.
10. Menggunakan `netstat` sebagai alternatif `ss`.
11. Melakukan troubleshooting network service.

## 3. Scenario

Kamu bekerja sebagai Junior Linux System Administrator.

Tim Infrastructure melaporkan bahwa beberapa aplikasi pada Ubuntu Server tidak dapat diakses.

Tugas kamu adalah melakukan initial investigation untuk mengetahui:

- Service apa saja yang sedang berjalan?
- Port apa yang sedang listening?
- Process apa yang menggunakan port tersebut?
- Apakah service berjalan dengan normal?
- Bagaimana cara melakukan restart atau recovery?
- Apakah service dikonfigurasi untuk otomatis berjalan saat boot?

### Target Investigation

| Component | Target |
|---|---|
| SSH | Inspect service status |
| TCP | Identify listening ports |
| UDP | Identify listening ports |
| MariaDB | Inspect if installed |
| NGINX | Inspect if installed |
| Process | Identify PID |
| Open Files | Inspect using lsof |
| Service Management | Start / Stop |
| Startup Management | Enable / Disable |

---

## 4. Lab Architecture

```text
                 Administrator
                       |
                       |
                 Ubuntu Server
                       |
          +------------+------------+
          |            |            |
         SSH         NGINX        MariaDB
       Port 22      Port 80      Port 3306
          |            |            |
          +------------+------------+
                       |
                  Linux Kernel
                       |
                 Network Sockets
                       |
                ss / netstat
                       |
              Process Investigation
                   ps / lsof
```

Architecture di atas merupakan gambaran layanan yang akan diinvestigasi. Tidak semua service harus tersedia pada playground.

---

## 5. Safety Rules

Sebelum praktik, pahami aturan berikut:

1. Jangan menghentikan `ssh.service` atau `sshd.service` karena dapat memutus koneksi remote.
2. Jangan menonaktifkan SSH autostart.
3. Jangan menghentikan database production.
4. Jangan menjalankan `kill -9` terhadap process secara sembarangan.
5. Periksa status service sebelum melakukan perubahan.
6. Lakukan perubahan hanya pada service yang aman untuk diuji.
7. Jika MariaDB atau NGINX tidak tersedia, jangan menganggap service tersebut sudah terpasang.
8. Jangan memasang package tambahan tanpa kebutuhan dan izin lab.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Linux server sebelum melakukan network service investigation.

## Steps

### Step 1 - Periksa user

```bash
whoami
```

### Step 2 - Periksa hostname

```bash
hostname
```

### Step 3 - Periksa operating system

```bash
cat /etc/os-release
```

### Step 4 - Periksa kernel

```bash
uname -r
```

### Step 5 - Periksa sudo privileges

```bash
sudo -l
```

## Expected Output

Contoh:

```text
root
```

Output aktual akan bergantung pada environment.

## Verification

- [ ] Mengetahui user aktif.
- [ ] Mengetahui hostname server.
- [ ] Mengetahui versi Ubuntu.
- [ ] Memastikan sudo dapat digunakan.

## Screenshot

`01-initial-system-inspection.png`

---

# TASK 2 - Inspect Listening Network Sockets

## Objective

Melihat service yang sedang listening pada TCP dan UDP ports.

## Steps

### Step 1 - Jalankan ss

```bash
sudo ss -ltunp
```

### Step 2 - Periksa TCP listening sockets

```bash
sudo ss -ltnp
```

### Step 3 - Periksa UDP listening sockets

```bash
sudo ss -lunp
```

### Step 4 - Tampilkan seluruh sockets

```bash
sudo ss -a
```

### Step 5 - Periksa help

```bash
ss --help
```

## Expected Output

Contoh:

```text
Netid State  Recv-Q Send-Q Local Address:Port
tcp   LISTEN 0      128    0.0.0.0:22
tcp   LISTEN 0      128    [::]:22
```

## Analysis

Perhatikan:

- `Netid`: protokol yang digunakan.
- `State`: kondisi socket.
- `Local Address:Port`: alamat dan port lokal.
- `Peer Address:Port`: alamat peer.
- `Process`: process pemilik socket.

## Verification

- [ ] Berhasil menjalankan `ss`.
- [ ] Menemukan TCP listening sockets.
- [ ] Menemukan UDP listening sockets.
- [ ] Memahami kolom output.

## Screenshot

`02-listening-network-sockets.png`

---

# TASK 3 - Analyze Local Address and Port

## Objective

Memahami perbedaan localhost, wildcard address, dan port service.

## Steps

### Step 1 - Cari localhost

```bash
sudo ss -ltunp | grep '127.0.0.1'
```

### Step 2 - Cari IPv4 wildcard

```bash
sudo ss -ltunp | grep '0.0.0.0'
```

### Step 3 - Cari IPv6 wildcard

```bash
sudo ss -ltunp | grep -E '\[::\]|:::'
```

### Step 4 - Periksa SSH port

```bash
sudo ss -ltnp | grep ':22'
```

### Step 5 - Periksa database port jika tersedia

```bash
sudo ss -ltnp | grep ':3306'
```

## Analysis

| Address | Meaning |
|---|---|
| 127.0.0.1 | IPv4 localhost |
| 0.0.0.0 | Semua IPv4 interfaces |
| [::] | IPv6 wildcard address |
| 127.0.0.1:3306 | Localhost pada port 3306 |
| 0.0.0.0:22 | Semua IPv4 interfaces pada port 22 |

**Catatan:** Jika hasil pencarian kosong, artinya tidak ada baris yang cocok dengan filter tersebut. Jangan langsung menyimpulkan bahwa seluruh service bermasalah.

## Verification

- [ ] Memahami localhost.
- [ ] Memahami IPv4 wildcard.
- [ ] Memahami IPv6 wildcard.
- [ ] Mengetahui port SSH jika tersedia.
- [ ] Mengetahui port database jika tersedia.

## Screenshot

`03-local-address-port-analysis.png`

---

# TASK 4 - Check SSH Service Status

## Objective

Memeriksa kondisi SSH service pada Ubuntu Server.

## Steps

### Step 1 - Periksa SSH service

```bash
systemctl status ssh.service
```

Jika perlu detail lebih lengkap:

```bash
sudo systemctl status ssh.service
```

### Step 2 - Periksa apakah SSH aktif

```bash
systemctl is-active ssh.service
```

### Step 3 - Periksa apakah SSH enabled

```bash
systemctl is-enabled ssh.service
```

### Step 4 - Periksa port SSH

```bash
sudo ss -ltnp | grep ':22'
```

## Expected Output

Contoh:

```text
active
```

Status dan port aktual dapat berbeda.

## Important

Jangan menjalankan command berikut pada sesi remote yang sedang digunakan:

```bash
sudo systemctl stop ssh.service
```

Menghentikan SSH dapat memutus akses ke server.

## Verification

- [ ] SSH service berhasil diperiksa.
- [ ] Mengetahui active atau inactive.
- [ ] Mengetahui enabled atau disabled.
- [ ] Mengetahui apakah SSH memiliki listening socket.

## Screenshot

`04-ssh-service-status.png`

---

# TASK 5 - Inspect Other Network Services

## Objective

Memeriksa service MariaDB dan NGINX jika tersedia.

## Steps

### Step 1 - Periksa MariaDB

```bash
systemctl status mariadb.service
```

Jika tidak ditemukan, catat bahwa MariaDB tidak tersedia.

### Step 2 - Periksa NGINX

```bash
systemctl status nginx.service
```

Jika tidak ditemukan, catat bahwa NGINX tidak tersedia.

### Step 3 - Periksa service SSH

```bash
systemctl status ssh.service
```

### Step 4 - Periksa service aktif

```bash
systemctl --type=service --state=running
```

### Step 5 - Periksa service yang gagal

```bash
systemctl --failed
```

## Verification

- [ ] MariaDB berhasil diperiksa atau dicatat tidak tersedia.
- [ ] NGINX berhasil diperiksa atau dicatat tidak tersedia.
- [ ] SSH berhasil diperiksa.
- [ ] Mengetahui service yang sedang running.
- [ ] Mengetahui apakah terdapat failed services.

## Screenshot

`05-network-services-status.png`

---

# TASK 6 - Inspect Service Listening Ports

## Objective

Menghubungkan informasi systemd service dengan listening ports.

## Steps

### Step 1 - Tampilkan seluruh listening ports

```bash
sudo ss -ltunp
```

### Step 2 - Periksa port SSH

```bash
sudo ss -ltnp 'sport = :22'
```

### Step 3 - Periksa port HTTP

```bash
sudo ss -ltnp 'sport = :80'
```

### Step 4 - Periksa port HTTPS

```bash
sudo ss -ltnp 'sport = :443'
```

### Step 5 - Periksa port MariaDB

```bash
sudo ss -ltnp 'sport = :3306'
```

## Analysis

| Port | Common Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MariaDB / MySQL |

Port tersebut merupakan port umum. Service aktual harus diverifikasi dari output sistem.

## Verification

- [ ] Menemukan port yang listening.
- [ ] Mengetahui service yang menggunakan port.
- [ ] Dapat membandingkan port dengan status systemd.

## Screenshot

`06-service-listening-ports.png`

---

# TASK 7 - Inspect Process Using PID

## Objective

Mengidentifikasi process yang memiliki listening socket.

## Steps

### Step 1 - Periksa process dari ss

```bash
sudo ss -ltunp
```

Contoh:

```text
users:(("sshd",pid=679,fd=3))
```

### Step 2 - Catat PID aktual

Gunakan PID yang muncul pada environment kamu.

### Step 3 - Periksa process menggunakan ps

```bash
ps <PID>
```

Ganti `<PID>` dengan PID aktual.

Contoh:

```bash
ps 679
```

### Step 4 - Periksa informasi process lengkap

```bash
ps -fp <PID>
```

### Step 5 - Periksa process tree

```bash
pstree -p
```

Jika `pstree` tidak tersedia, cukup gunakan `ps`.

## Expected Output

Contoh:

```text
PID TTY STAT TIME COMMAND
679 ?   Ss   0:00 sshd
```

## Verification

- [ ] Menemukan PID.
- [ ] Mengetahui nama process.
- [ ] Memeriksa process menggunakan ps.
- [ ] Memahami hubungan PID dan listening socket.

## Screenshot

`07-process-pid-investigation.png`

---

# TASK 8 - Inspect Open Files with lsof

## Objective

Melihat file dan resource yang digunakan oleh suatu process.

## Steps

### Step 1 - Periksa apakah lsof tersedia

```bash
command -v lsof
```

### Step 2 - Pilih PID dari Task 7

Gunakan process yang aman untuk diperiksa.

### Step 3 - Periksa open files

```bash
sudo lsof -p <PID>
```

Contoh:

```bash
sudo lsof -p 679
```

### Step 4 - Periksa port tertentu

```bash
sudo lsof -i :22
```

### Step 5 - Periksa TCP connections

```bash
sudo lsof -iTCP -sTCP:LISTEN
```

## Analysis

Perhatikan kolom:

| Column | Meaning |
|---|---|
| COMMAND | Nama process |
| PID | Process ID |
| USER | Pemilik process |
| FD | File descriptor |
| TYPE | Jenis file |
| NAME | Nama file atau resource |

## Verification

- [ ] lsof tersedia atau dicatat tidak tersedia.
- [ ] Berhasil memeriksa process.
- [ ] Menemukan file descriptor.
- [ ] Memahami fungsi lsof untuk troubleshooting.

## Screenshot

`08-lsof-process-investigation.png`

---

# TASK 9 - Inspect Netstat Utility

## Objective

Menggunakan netstat untuk melihat informasi network sockets.

## Steps

### Step 1 - Periksa apakah netstat tersedia

```bash
command -v netstat
```

### Step 2 - Jalankan netstat

```bash
sudo netstat -ltunp
```

### Step 3 - Periksa TCP listening ports

```bash
sudo netstat -ltnp
```

### Step 4 - Periksa UDP listening ports

```bash
sudo netstat -lunp
```

### Step 5 - Bandingkan dengan ss

```bash
sudo ss -ltunp
```

## Analysis

Bandingkan:

- Informasi port.
- Protocol.
- Listening state.
- PID dan process name.

Jika `netstat` tidak ditemukan, jangan langsung memasang package. Catat hasilnya dan gunakan `ss` sebagai utility utama.

## Verification

- [ ] Mengetahui apakah netstat tersedia.
- [ ] Memahami command netstat.
- [ ] Membandingkan hasil ss dan netstat.

## Screenshot

`09-netstat-comparison.png`

---

# TASK 10 - Understand systemctl Start and Stop

## Objective

Memahami cara menjalankan dan menghentikan service menggunakan systemctl.

## Safety Prerequisite

Gunakan hanya service yang:

- Memang tersedia.
- Tidak digunakan untuk akses remote.
- Tidak memiliki workload penting.
- Aman untuk dihentikan sementara.

**Jangan gunakan SSH sebagai target stop/start.**

Jika MariaDB tersedia dan bukan database yang sedang digunakan, MariaDB dapat menjadi target latihan setelah memastikan tidak ada workload penting.

Jika tidak ada service yang aman, lakukan pemeriksaan command dan status saja. Jangan memaksakan perubahan.

## Steps

### Step 1 - Pilih service latihan

Contoh target:

```bash
systemctl status mariadb.service
```

### Step 2 - Periksa status awal

```bash
systemctl is-active mariadb.service
```

### Step 3 - Jika aktif dan aman, hentikan service

```bash
sudo systemctl stop mariadb.service
```

### Step 4 - Periksa kembali

```bash
systemctl is-active mariadb.service
```

### Step 5 - Periksa listening sockets

```bash
sudo ss -ltunp
```

### Step 6 - Jalankan kembali service

```bash
sudo systemctl start mariadb.service
```

### Step 7 - Periksa status akhir

```bash
systemctl status mariadb.service
```

Jika MariaDB tidak tersedia, jangan jalankan command perubahan tersebut. Catat hasil pemeriksaannya.

## Expected Result

Setelah service dihentikan, status umumnya menjadi:

```text
inactive
```

Setelah dijalankan kembali, status umumnya menjadi:

```text
active
```

## Verification

- [ ] Memeriksa status awal.
- [ ] Menghentikan service yang aman.
- [ ] Memverifikasi perubahan status.
- [ ] Menjalankan kembali service.
- [ ] Memastikan service kembali normal.

## Screenshot

`10-service-stop-start.png`

---

# TASK 11 - Understand Enable and Disable

## Objective

Memahami pengaturan automatic service startup.

## Steps

### Step 1 - Periksa status enabled

```bash
systemctl is-enabled mariadb.service
```

### Step 2 - Periksa konfigurasi unit

```bash
systemctl cat mariadb.service
```

### Step 3 - Pahami command enable

```bash
sudo systemctl enable mariadb.service
```

### Step 4 - Pahami command disable

```bash
sudo systemctl disable mariadb.service
```

**Praktik perubahan hanya dilakukan pada service latihan yang aman.** Jika MariaDB merupakan service penting atau status awalnya harus dipertahankan, cukup pelajari command dan jangan mengubahnya.

### Step 5 - Periksa status kembali

```bash
systemctl is-enabled mariadb.service
```

### Step 6 - Pastikan service kembali ke konfigurasi awal

Jika kamu mengubah status enable/disable, pulihkan status awal yang telah dicatat pada awal task.

## Important Difference

| Command | Effect |
|---|---|
| start | Menjalankan service sekarang |
| stop | Menghentikan service sekarang |
| enable | Mengatur autostart |
| disable | Menonaktifkan autostart |

`enable` tidak selalu langsung menjalankan service. `disable` juga tidak otomatis menghentikan service yang sedang berjalan.

## Verification

- [ ] Memahami enable.
- [ ] Memahami disable.
- [ ] Memahami start.
- [ ] Memahami stop.
- [ ] Mengetahui status startup awal dan akhir.

## Screenshot

`11-service-enable-disable.png`

---

# TASK 12 - Troubleshooting Network Service

## Objective

Melakukan investigasi ketika suatu service tidak memiliki listening port yang diharapkan.

## Scenario

Tim melaporkan bahwa aplikasi tidak dapat diakses melalui HTTP port 80.

Kamu harus memeriksa apakah NGINX tersedia, apakah servicenya aktif, dan apakah port 80 listening.

## Steps

### Step 1 - Periksa service NGINX

```bash
systemctl status nginx.service
```

### Step 2 - Periksa listening port 80

```bash
sudo ss -ltnp 'sport = :80'
```

### Step 3 - Periksa process NGINX

```bash
ps aux | grep '[n]ginx'
```

### Step 4 - Periksa port menggunakan lsof

```bash
sudo lsof -i :80
```

### Step 5 - Analisis hasil

Kemungkinan kondisi:

**Condition A: Service active dan port listening**

Service berjalan dan memiliki listening socket pada port tersebut.

**Condition B: Service inactive dan port tidak listening**

Service mungkin sedang berhenti.

**Condition C: Service active tetapi port tidak listening**

Periksa konfigurasi service dan kemungkinan service tidak melakukan bind pada port 80.

**Condition D: Service tidak ditemukan**

NGINX kemungkinan belum terpasang atau nama unit berbeda.

## Verification

- [ ] Memeriksa service.
- [ ] Memeriksa listening port.
- [ ] Memeriksa process.
- [ ] Menghubungkan hasil investigasi.
- [ ] Dapat menjelaskan kemungkinan penyebab masalah.

## Screenshot

`12-network-service-troubleshooting.png`

---

# TASK 13 - Final Network Service Audit

## Objective

Melakukan audit akhir terhadap network services pada Linux server.

## Steps

### Step 1 - Periksa listening sockets

```bash
sudo ss -ltunp
```

### Step 2 - Periksa active services

```bash
systemctl --type=service --state=running
```

### Step 3 - Periksa failed services

```bash
systemctl --failed
```

### Step 4 - Periksa SSH

```bash
systemctl is-active ssh.service
systemctl is-enabled ssh.service
```

### Step 5 - Periksa service latihan

Gunakan nama service yang benar-benar tersedia.

```bash
systemctl status mariadb.service
```

### Step 6 - Periksa process

```bash
ps aux
```

### Step 7 - Periksa listening TCP sockets

```bash
sudo ss -ltnp
```

### Step 8 - Periksa listening UDP sockets

```bash
sudo ss -lunp
```

## Verification

- [ ] Listening sockets berhasil diperiksa.
- [ ] Active services berhasil diperiksa.
- [ ] Failed services berhasil diperiksa.
- [ ] SSH tetap berjalan.
- [ ] Service latihan berada pada kondisi yang diharapkan.
- [ ] Tidak ada perubahan konfigurasi yang tidak disengaja.

## Screenshot

`13-final-network-service-audit.png`

---

## 6. Troubleshooting Guide

### Problem 1 - ss Tidak Menampilkan Process

Gunakan sudo:

```bash
sudo ss -ltunp
```

Opsi `-p` membutuhkan privilege yang cukup untuk menampilkan process milik user lain.

### Problem 2 - Service Not Found

```bash
systemctl list-unit-files --type=service
```

Periksa nama unit yang tersedia.

### Problem 3 - Service Failed

```bash
systemctl status nginx.service
```

Periksa log:

```bash
sudo journalctl -u nginx.service -n 50 --no-pager
```

### Problem 4 - Port Tidak Listening

```bash
sudo ss -ltunp
```

Periksa status service dan process terkait.

### Problem 5 - lsof Tidak Ditemukan

```bash
command -v lsof
```

Jika tidak tersedia, gunakan `ss` dan `ps` untuk investigasi yang dapat dilakukan.

### Problem 6 - netstat Tidak Ditemukan

```bash
command -v netstat
```

Gunakan `ss` sebagai alternatif modern.

---

## 7. Production Relevance

| Role | Practical Application |
|---|---|
| Linux System Administrator | Service management |
| DevOps Engineer | Application deployment troubleshooting |
| Cloud Engineer | Inspect network services on VM |
| SRE | Service availability investigation |
| Infrastructure Engineer | Port and process investigation |

Contoh kasus nyata:

- SSH tidak dapat diakses.
- NGINX tidak listening pada port 80.
- Database hanya menerima koneksi localhost.
- Aplikasi gagal bind karena port sudah digunakan.
- Service berhenti setelah server reboot.
- Service gagal dijalankan karena konfigurasi error.

---

## 8. Screenshot Documentation Guide

Simpan screenshot dalam direktori:

```text
screenshots/
├── 01-initial-system-inspection.png
├── 02-listening-network-sockets.png
├── 03-local-address-port-analysis.png
├── 04-ssh-service-status.png
├── 05-network-services-status.png
├── 06-service-listening-ports.png
├── 07-process-pid-investigation.png
├── 08-lsof-process-investigation.png
├── 09-netstat-comparison.png
├── 10-service-stop-start.png
├── 11-service-enable-disable.png
├── 12-network-service-troubleshooting.png
└── 13-final-network-service-audit.png
```

Screenshot harus memperlihatkan:

- Command yang dijalankan.
- Output terminal.
- Nama service.
- Listening port atau process yang sedang diperiksa.

Jangan tampilkan password, token, private key, atau informasi sensitif.

---

## 9. Knowledge Check

1. Apa fungsi `ss`?
2. Apa perbedaan `ss` dan `netstat`?
3. Apa arti `LISTEN`?
4. Apa fungsi `-l`?
5. Apa fungsi `-t` dan `-u`?
6. Apa fungsi `-n`?
7. Apa fungsi `-p`?
8. Apa arti `127.0.0.1:3306`?
9. Apa arti `0.0.0.0:22`?
10. Apa fungsi `systemctl status`?
11. Apa perbedaan `stop` dan `disable`?
12. Apa perbedaan `start` dan `enable`?
13. Bagaimana cara mengetahui PID process yang listening?
14. Apa fungsi `ps`?
15. Apa fungsi `lsof`?
16. Mengapa SSH tidak boleh dihentikan sembarangan ketika menggunakan remote terminal?
17. Apa yang harus diperiksa ketika port aplikasi tidak listening?

---

## 10. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Inspect listening sockets.
- [ ] Analyze local addresses and ports.
- [ ] Check SSH status.
- [ ] Inspect other network services.
- [ ] Inspect service listening ports.
- [ ] Identify process PID.
- [ ] Inspect process using ps.
- [ ] Inspect open files using lsof.
- [ ] Use netstat.
- [ ] Understand service start and stop.
- [ ] Understand enable and disable.
- [ ] Perform network service troubleshooting.
- [ ] Complete final audit.
- [ ] Capture screenshots.
- [ ] Complete knowledge check.

---

## 11. Lab Status

**Topic:** Start, Stop and Check Status of Network Services

**Status:** Not Started

**Current Task:** Task 1 - Initial System Inspection.

Kerjakan satu task pada satu waktu. Kirimkan output terminal aktual untuk diperiksa sebelum melanjutkan.
