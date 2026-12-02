
# THEORY: Start, Stop and Check Status of Network Services

## 1. Course Information

- **Course:** Linux Foundation Certified System Administrator (LFCS)
- **Category:** Linux Networking
- **Topic:** Start, Stop and Check Status of Network Services
- **Level:** Beginner - Intermediate
- **Environment:** Ubuntu / Linux Server
- **Main Tools:** ss, netstat, systemctl, ps, lsof

---

## 2. Overview

Network services adalah layanan yang berjalan di Linux dan dapat menerima atau menangani koneksi jaringan.

Contohnya:

| Service | Function |
|---|---|
| SSH | Remote login |
| NGINX | Web server |
| MariaDB | Database server |

Service seperti SSH daemon berjalan di background dan menunggu incoming network connections.

Sebagai Linux System Administrator, kita harus bisa:

1. Melihat service yang listening pada port.
2. Mengetahui port yang digunakan aplikasi.
3. Memeriksa status service.
4. Menghentikan dan mengaktifkan service.
5. Mengontrol apakah service berjalan otomatis saat boot.
6. Memeriksa proses yang menggunakan network socket.

---

## 3. Viewing Active Network Connections

Ada dua utilities yang dibahas:

- `ss`: modern utility untuk memeriksa socket.
- `netstat`: utility lama yang masih dapat digunakan, tetapi mungkin tidak tersedia secara default pada sistem Linux.

### 3.1 Menggunakan ss

Command utama:

```bash
sudo ss -ltunp
```

Penjelasan parameter:

| Option | Function |
|---|---|
| `-l` | Menampilkan listening sockets |
| `-t` | Menampilkan TCP |
| `-u` | Menampilkan UDP |
| `-n` | Menampilkan angka port, bukan nama service |
| `-p` | Menampilkan process yang menggunakan socket |

Cara mengingat:

**L-T-U-N-P**

- Listening
- TCP
- UDP
- Numeric
- Process

### 3.2 Contoh Output

```text
Netid State  Recv-Q Send-Q Local Address:Port
tcp   LISTEN 0      128    0.0.0.0:22
```

Artinya:

- `tcp`: menggunakan protokol TCP.
- `LISTEN`: sedang menunggu incoming connections.
- `0.0.0.0:22`: listening pada semua IPv4 interfaces di port 22.

Port 22 biasanya digunakan oleh SSH.

### 3.3 Melihat Help

```bash
ss --help
```

Command ini membantu ketika kita lupa parameter yang tersedia.

---

## 4. Understanding Local Address and Port

Bagian penting dari output `ss` adalah:

- Local Address:Port
- Peer Address:Port
- Process

Contoh:

```text
Netid State  Local Address:Port  Peer Address:Port  Process
tcp   LISTEN 127.0.0.1:3306      0.0.0.0:*         mariadb
tcp   LISTEN 0.0.0.0:22          0.0.0.0:*         sshd
tcp   LISTEN [::]:22             [::]:*            sshd
```

### 4.1 Localhost - 127.0.0.1

Jika service listening pada:

```text
127.0.0.1:3306
```

Artinya service hanya menerima koneksi melalui localhost.

Contoh:

NGINX dan MariaDB berjalan pada server yang sama. NGINX dapat mengakses MariaDB melalui:

```text
127.0.0.1:3306
```

Koneksi eksternal dari komputer lain tidak diterima melalui binding tersebut.

### 4.2 0.0.0.0

Jika service listening pada:

```text
0.0.0.0:22
```

Artinya service melakukan binding ke semua IPv4 interfaces.

Ini memungkinkan koneksi melalui alamat IPv4 interface yang tersedia, selama firewall dan aturan jaringan mengizinkan.

### 4.3 [::]

Contoh:

```text
[::]:22
```

Menunjukkan socket yang menggunakan IPv6 wildcard address.

Dalam contoh materi, SSH menerima koneksi melalui IPv4 dan IPv6.

**Catatan:** Binding IPv6 wildcard tidak selalu berarti IPv4 ikut diterima. Perilakunya bergantung pada konfigurasi sistem.

---

## 5. Checking Service Status with systemctl

Linux menggunakan `systemctl` untuk mengelola systemd services.

### 5.1 Memeriksa MariaDB

```bash
systemctl status mariadb.service
```

### 5.2 Memeriksa SSH

```bash
systemctl status ssh.service
```

Pada Ubuntu, nama service biasanya `ssh.service`, bukan `sshd.service`.

Pada distribusi lain seperti Red Hat, nama service dapat menggunakan `sshd.service`.

### 5.3 Memahami Output systemctl

Contoh:

```text
● mariadb.service
   Loaded: loaded
   Active: active (running)
   Main PID: 738 (mariadb)
```

Penjelasan:

| Field | Meaning |
|---|---|
| Loaded | Unit service ditemukan dan dimuat |
| Active | Status service |
| active (running) | Service sedang berjalan |
| Main PID | Process ID utama |

Status penting:

- `active (running)`: service sedang berjalan.
- `inactive (dead)`: service tidak sedang berjalan.
- `failed`: service gagal dijalankan.
- `enabled`: service dikonfigurasi untuk otomatis saat boot.
- `disabled`: service tidak otomatis dijalankan saat boot.

---

## 6. Stopping Network Services

Untuk menghentikan MariaDB:

```bash
sudo systemctl stop mariadb.service
```

Setelah dihentikan, periksa kembali:

```bash
sudo ss -ltunp
```

Jika MariaDB sebelumnya listening pada port 3306, port tersebut tidak lagi muncul sebagai listening socket dari service tersebut.

### Mengapa ini penting?

Administrator dapat menghentikan service yang:

- Tidak sedang digunakan.
- Mengalami masalah.
- Perlu maintenance.
- Perlu dihentikan sementara untuk troubleshooting.

**Production note:** Menghentikan service dapat menyebabkan aplikasi yang bergantung padanya mengalami gangguan.

---

## 7. Disabling Services

Ada perbedaan antara `stop` dan `disable`.

### Stop

```bash
sudo systemctl stop mariadb.service
```

Menghentikan service yang sedang berjalan.

### Disable

```bash
sudo systemctl disable mariadb.service
```

Mencegah service diaktifkan otomatis melalui mekanisme boot yang dikonfigurasi.

Perbandingan:

| Command | Function |
|---|---|
| `stop` | Menghentikan service sekarang |
| `disable` | Menonaktifkan autostart |
| `start` | Menjalankan service |
| `enable` | Mengaktifkan autostart |

Untuk mengaktifkan kembali MariaDB:

```bash
sudo systemctl enable mariadb.service
sudo systemctl start mariadb.service
```

---

## 8. Inspecting Process Details

Setiap proses yang berjalan memiliki Process ID (PID).

PID dapat ditemukan melalui output:

```bash
sudo ss -ltunp
```

Contoh:

```text
users:(("sshd",pid=679,fd=3))
```

Artinya:

- Process: sshd
- PID: 679
- File descriptor: 3

### 8.1 Menggunakan ps

```bash
ps 679
```

Contoh output:

```text
PID TTY STAT TIME COMMAND
679 ?   Ss   0:00 sshd
```

`ps` digunakan untuk melihat informasi proses.

### 8.2 Menggunakan lsof

```bash
sudo lsof -p 679
```

Digunakan untuk melihat file dan resource yang sedang dibuka oleh proses dengan PID tertentu.

Contohnya:

- Executable file.
- Shared libraries.
- Working directory.
- File descriptors.

**Catatan:** PID pada contoh hanya ilustrasi. Gunakan PID aktual dari sistem.

---

## 9. Using Netstat Utility

Selain `ss`, kita juga dapat menggunakan `netstat`.

Command:

```bash
sudo netstat -ltunp
```

`netstat` menampilkan informasi koneksi jaringan dengan opsi yang hampir sama seperti `ss`.

Contoh output:

```text
Proto Recv-Q Send-Q Local Address  Foreign Address State
tcp        0      0 0.0.0.0:22     0.0.0.0:*       LISTEN
```

### Perbandingan ss dan netstat

| Feature | ss | netstat |
|---|---|---|
| Modern utility | Ya | Lebih lama |
| Melihat listening sockets | Ya | Ya |
| Melihat TCP/UDP | Ya | Ya |
| Melihat process | Ya | Ya |
| Availability | Umumnya tersedia | Bisa tidak terpasang |

Materi merekomendasikan memahami keduanya, tetapi `ss` merupakan pilihan modern.

---

## 10. Practical Troubleshooting Workflow

Contoh skenario: aplikasi tidak dapat diakses melalui port 8080.

Langkah pemeriksaan:

### Step 1 - Periksa listening ports

```bash
sudo ss -ltunp
```

### Step 2 - Periksa service

```bash
systemctl status nginx.service
```

### Step 3 - Periksa process

```bash
ps aux | grep nginx
```

### Step 4 - Periksa socket dan process

```bash
sudo lsof -i :8080
```

`lsof -i :8080` merupakan tambahan command yang berguna untuk investigasi port.

### Step 5 - Periksa kembali service setelah tindakan perbaikan

```bash
sudo systemctl status nginx.service
sudo ss -ltunp
```

---

## 11. Important Command Reference

| Command | Function |
|---|---|
| `sudo ss -ltunp` | Melihat listening TCP/UDP dan process |
| `ss --help` | Melihat opsi ss |
| `systemctl status ssh.service` | Memeriksa SSH |
| `systemctl status mariadb.service` | Memeriksa MariaDB |
| `sudo systemctl stop mariadb` | Menghentikan MariaDB |
| `sudo systemctl start mariadb` | Menjalankan MariaDB |
| `sudo systemctl disable mariadb` | Menonaktifkan autostart |
| `sudo systemctl enable mariadb` | Mengaktifkan autostart |
| `ps PID` | Memeriksa process |
| `sudo lsof -p PID` | Memeriksa resource yang dibuka process |
| `sudo netstat -ltunp` | Alternatif pemeriksaan socket |

---

## 12. Production Relevance

Materi ini sangat berguna untuk pekerjaan:

### Linux System Administrator
- Memeriksa service yang berjalan.
- Mengelola service saat maintenance.
- Memastikan service aktif.

### DevOps Engineer
- Memastikan aplikasi listening pada port yang benar.
- Troubleshooting service deployment.
- Memeriksa process aplikasi.

### Cloud Engineer
- Memeriksa service pada VM.
- Mengidentifikasi port yang listening.
- Memastikan service dapat menerima koneksi.

### SRE
- Melakukan initial investigation ketika service tidak dapat diakses.
- Mengidentifikasi process dan port.
- Memastikan service kembali berjalan setelah recovery.

---

## 13. Knowledge Check

Jawab pertanyaan berikut setelah mempelajari materi.

1. Apa fungsi command `ss`?
2. Apa perbedaan `ss` dan `netstat`?
3. Apa fungsi opsi `-l`?
4. Apa fungsi opsi `-t` dan `-u`?
5. Apa fungsi opsi `-n`?
6. Apa fungsi opsi `-p`?
7. Apa arti `127.0.0.1:3306`?
8. Apa arti `0.0.0.0:22`?
9. Apa fungsi `systemctl status`?
10. Apa perbedaan `stop` dan `disable`?
11. Apa perbedaan `start` dan `enable`?
12. Bagaimana cara menemukan PID dari service yang listening?
13. Apa fungsi `ps`?
14. Apa fungsi `lsof`?
15. Mengapa administrator harus memeriksa listening ports saat troubleshooting?

---

## 14. Summary

Materi ini mengajarkan pengelolaan network services di Linux.

Hal utama yang harus dikuasai:

1. Gunakan `ss` untuk melihat listening sockets.
2. Pahami alamat IP dan port tempat service melakukan binding.
3. Gunakan `systemctl` untuk memeriksa dan mengelola service.
4. Bedakan menghentikan service dengan menonaktifkan autostart.
5. Gunakan `ps` untuk memeriksa process.
6. Gunakan `lsof` untuk melihat resource yang dibuka process.
7. Kenali `netstat` sebagai alternatif utility yang lebih lama.

**Status:** Theory - Ready for Study.
