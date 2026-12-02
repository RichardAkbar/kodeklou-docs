
# Theory: Locate and Analyze System Log Files

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux System Administration  
> **Level:** Beginner – Intermediate  
> **Topic:** Locate and Analyze System Log Files  
> **Source:** KodeKloud Documentation & Video Transcript  
> **Status:** Theory

---

## 1. TL;DR

Linux system logs adalah catatan aktivitas yang terjadi pada sistem operasi dan aplikasi.

Log menyimpan informasi seperti:

- Aktivitas user.
- SSH login attempts.
- Authentication dan authorization.
- Penggunaan `sudo`.
- System errors dan warnings.
- Service operations.
- Kernel messages.
- Informasi ketika sistem melakukan boot.

Sebagian besar log tradisional Linux disimpan di direktori `/var/log`.

Untuk menganalisis log, kita dapat menggunakan beberapa command:

| Command | Fungsi |
|---|---|
| `ls` | Melihat daftar file log |
| `grep` | Mencari informasi di dalam log |
| `less` | Membaca file log |
| `tail -F` | Memantau log secara real-time |
| `journalctl` | Menganalisis systemd journal |
| `last` | Melihat riwayat login |
| `lastlog` | Melihat login terakhir setiap user |

## 2. Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Memahami fungsi Linux system logs.
- Memahami peran logging daemon.
- Mengetahui lokasi penyimpanan log di Linux.
- Mengidentifikasi file log berdasarkan kebutuhan.
- Membaca dan mencari informasi menggunakan `grep` dan `less`.
- Memantau log secara real-time menggunakan `tail`.
- Menganalisis log menggunakan `journalctl`.
- Memfilter journal berdasarkan command, service, priority, regex, waktu, dan boot session.
- Memahami persistent journal.
- Memeriksa riwayat login menggunakan `last` dan `lastlog`.

## 3. Prasyarat

Sebelum mempelajari materi ini, sebaiknya memahami:

- Linux filesystem.
- Linux command line.
- File permissions.
- Basic text processing.
- Linux users dan groups.
- Linux services dan systemd.

### Tools yang Digunakan

| Tool | Kegunaan |
|---|---|
| `ls` | Melihat file dan direktori |
| `grep` | Mencari teks |
| `less` | Membaca file |
| `tail` | Melihat bagian akhir file dan mengikuti perubahan |
| `which` | Mengetahui lokasi executable |
| `journalctl` | Mengakses systemd journal |
| `last` | Melihat login history |
| `lastlog` | Melihat waktu login terakhir |

---

## 4. Konsep Inti

### 4.1 Understanding Linux System Logs

[Dokumentasi]

Linux system logs merupakan catatan aktivitas yang dihasilkan oleh Linux kernel dan berbagai aplikasi.

Log dapat berisi:

- Status messages.
- Error messages.
- Warning messages.
- User activities.
- Service operations.
- Authentication events.

Log disimpan sebagai text messages sehingga dapat dibaca dan dianalisis menggunakan command-line utilities.

[Transcript]

Pada sistem server, administrator perlu mengetahui apa yang terjadi di dalam sistem, siapa yang melakukan aktivitas, aktivitas apa yang berhasil, dan kesalahan apa yang terjadi.

Informasi tersebut dicatat dalam log files.

**Contoh aktivitas yang dicatat:**

- User berhasil login.
- User gagal melakukan SSH authentication.
- User menjalankan command menggunakan sudo.
- Sistem mengalami error.
- Service mengalami perubahan status.

**Production Relevance**

Ketika aplikasi mengalami masalah, administrator dapat memeriksa log untuk mengetahui penyebabnya daripada hanya menebak berdasarkan gejala.

### 4.2 Logging Daemons

[Dokumentasi]

Linux memiliki logging daemons yang bertugas mengumpulkan dan mengorganisasi pesan log dari berbagai program.

Salah satu logging daemon yang umum digunakan adalah `rsyslog`.

`rsyslog` merupakan singkatan dari Rocket Fast System for Log Processing.

Secara default, rsyslog menyimpan log files di:

```bash
/var/log
```

[Transcript]

Banyak program menghasilkan pesan log secara bersamaan. Logging daemon bertugas mengumpulkan pesan tersebut dan menyimpannya dalam file yang terorganisasi.

**Alur logging:**

```text
Linux Kernel
     |
     v
Applications
     |
     v
Logging Daemon
     |
     v
rsyslog
     |
     v
/var/log/
     |
     v
Log Files
```

### 4.3 Understanding /var/log Directory

[Dokumentasi]

Direktori `/var/log` merupakan lokasi penyimpanan berbagai system logs.

Untuk melihat daftar file:

```bash
ls /var/log/
```

Contoh isi direktori:

```text
alternatives.log
apt/
auth.log
auth.log.1
auth.log.2.gz
bootstrap.log
cloud-init.log
dpkg.log
kern.log
syslog
syslog.1
syslog.2.gz
wtmp
btmp
lastlog
```

**Important Log Files**

| Log File | Keterangan |
|---|---|
| `/var/log/auth.log` | Authentication dan authorization logs |
| `/var/log/syslog` | General system messages |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dmesg` | Kernel ring buffer messages yang disimpan sebagai file |
| `/var/log/boot.log` | Informasi proses boot jika tersedia |
| `/var/log/dpkg.log` | Aktivitas package management pada sistem berbasis Debian |
| `/var/log/lastlog` | Informasi login terakhir setiap user |
| `/var/log/wtmp` | Database riwayat login dan logout |
| `/var/log/btmp` | Database failed login attempts |

Catatan: Ketersediaan dan nama file dapat berbeda tergantung distribusi Linux dan konfigurasi logging.

### 4.4 Log File Permissions

[Dokumentasi]

Sebagian besar file log di `/var/log` memiliki permission terbatas dan hanya dapat dibaca oleh root atau user dengan privilege yang sesuai.

Untuk masuk ke root login shell:

```bash
su --login
```

Atau menggunakan:

```bash
sudo --login
```

Untuk membaca file tertentu tanpa berpindah ke root shell:

```bash
sudo less /var/log/auth.log
```

[Transcript]

Tidak semua regular users dapat membaca log files karena beberapa log mengandung informasi sensitif mengenai authentication dan aktivitas sistem.

**Production Relevance**

Permission pada log files penting untuk menjaga keamanan informasi sistem dan aktivitas pengguna.

### 4.5 Identifying Specific Log Files Using grep

[Dokumentasi]

Ketika belum mengetahui lokasi log tertentu, kita dapat mencari isi direktori `/var/log` menggunakan `grep`.

Contoh mencari informasi SSH:

```bash
grep -r 'ssh' /var/log/
```

Option:

| Option | Fungsi |
|---|---|
| `-r` | Melakukan pencarian secara recursive |

Contoh output:

```text
/var/log/auth.log:sshd[1653]: Connection closed by authenticating user
/var/log/auth.log:sshd[1655]: Accepted password for user
/var/log/auth.log:sshd[1655]: session opened for user
```

Dari hasil pencarian tersebut, kita dapat mengetahui bahwa informasi SSH terutama ditemukan di:

```bash
/var/log/auth.log
```

**Contoh kasus:**

Administrator ingin mengetahui apakah ada user yang gagal melakukan SSH login.

Command:

```bash
grep 'Failed password' /var/log/auth.log
```

Untuk mencari successful login:

```bash
grep 'Accepted password' /var/log/auth.log
```

Contoh pencarian aktivitas sudo:

```bash
grep 'sudo' /var/log/auth.log
```

Catatan: Contoh pencarian di atas mengikuti pola pesan log yang ditampilkan dalam materi.

### 4.6 Understanding auth.log

[Dokumentasi]

File `/var/log/auth.log` berisi informasi authentication dan authorization.

Contoh:

```bash
less /var/log/auth.log
```

Contoh isi:

```text
Mar  3 03:21:24 kodekloud sshd[1501]: Accepted password for aaron
Mar  3 03:32:34 kodekloud sshd[1653]: Failed password for aaron
Mar  3 03:32:53 kodekloud sudo: aaron : COMMAND=/usr/bin/apt update
Mar  3 03:37:30 kodekloud passwd[2129]: password changed for aaron
```

Informasi yang dapat ditemukan:

- SSH successful login.
- SSH failed login.
- User yang menjalankan sudo.
- Command yang dijalankan menggunakan sudo.
- Perubahan password.

**Struktur Log Entry**

Secara umum, log entry dapat berisi:

| Component | Description |
|---|---|
| Timestamp | Tanggal dan waktu |
| Hostname | Nama komputer |
| Application | Aplikasi yang menghasilkan log |
| PID | Process ID jika dicantumkan |
| Message | Isi pesan log |

### 4.7 Understanding syslog

[Dokumentasi]

File `/var/log/syslog` menyimpan general system messages.

Untuk membaca:

```bash
less /var/log/syslog
```

Contoh informasi yang dapat ditemukan:

- systemd activities.
- rsyslog activities.
- CRON activities.
- Network configuration changes.
- Service startup messages.

**Perbedaan auth.log dan syslog**

| auth.log | syslog |
|---|---|
| Berfokus pada authentication dan authorization | Berisi general system messages |
| SSH login attempts | System activities |
| sudo activities | Service dan daemon messages |
| Password changes | Berbagai pesan sistem |

### 4.8 Log Rotation and Archived Logs

[Dokumentasi]

Log files dapat memiliki suffix seperti `.1` atau `.gz`.

Contoh:

```text
auth.log
auth.log.1
auth.log.2.gz
```

Penjelasan:

- `auth.log` berisi log terbaru.
- `auth.log.1` berisi log sebelumnya.
- `auth.log.2.gz` merupakan log yang lebih lama dan telah dikompresi menggunakan gzip.

[Transcript]

Ketika log terus bertambah, sistem dapat melakukan log rotation untuk mengelola ukuran file.

Contoh urutan:

```text
auth.log
   |
   v
auth.log.1
   |
   v
auth.log.2.gz
```

Log yang dikompresi dapat dibaca menggunakan:

```bash
zless /var/log/auth.log.2.gz
```

Catatan: `zless` merupakan tambahan command untuk membaca file gzip melalui pager.

### 4.9 Monitoring Logs in Real Time Using tail

[Dokumentasi]

Ketika melakukan troubleshooting aplikasi, administrator terkadang perlu melihat log secara langsung ketika aktivitas berlangsung.

Gunakan:

```bash
tail -F /var/log/auth.log
```

Option:

| Option | Fungsi |
|---|---|
| `-F` | Mengikuti file berdasarkan nama dan mencoba membukanya kembali ketika file mengalami perubahan atau rotasi |

Untuk menghentikan follow mode:

```text
Ctrl + C
```

**Contoh Filtering Real-Time Logs**

Untuk melihat aktivitas yang berkaitan dengan sudo:

```bash
tail -F /var/log/auth.log | grep "sudo"
```

[Transcript]

Dengan cara ini, administrator dapat melihat pesan log segera setelah pesan baru ditambahkan.

**Production Relevance**

Ketika melakukan debugging aplikasi, administrator dapat menjalankan `tail -F` untuk mengamati pesan error yang muncul ketika aplikasi digunakan.

### 4.10 Understanding systemd-journald

[Dokumentasi]

Sistem Linux modern yang menggunakan systemd juga menggunakan journal daemon untuk mengelola log secara terstruktur.

Daemon tersebut adalah:

```text
systemd-journald
```

Untuk menganalisis journal logs, kita menggunakan:

```bash
journalctl
```

[Transcript]

Selain rsyslog yang menyimpan log dalam file di `/var/log`, systemd-journald menyediakan cara lain untuk mengumpulkan dan mengelola log.

`journalctl` memungkinkan administrator melakukan filtering berdasarkan berbagai kriteria.

**Logging Architecture**

```text
Linux Kernel
     |
     v
Applications
     |
     v
+----------------------+
| Logging Mechanisms   |
+----------------------+
     |
     +--------------------+
     |                    |
     v                    v
  rsyslog          systemd-journald
     |                    |
     v                    v
 /var/log/             journal
     |                    |
     v                    v
 grep, less, tail     journalctl
```

### 4.11 Viewing Logs by Command

[Dokumentasi]

`journalctl` dapat menampilkan log berdasarkan executable atau command tertentu.

Pertama, cari lokasi executable menggunakan `which`:

```bash
which sudo
```

Contoh output:

```text
/usr/bin/sudo
```

Kemudian tampilkan log yang berkaitan dengan executable tersebut:

```bash
journalctl /usr/bin/sudo
```

Output biasanya dibuka menggunakan pager seperti `less`.

Tekan:

```text
q
```

untuk keluar.

### 4.12 Viewing Logs by Service Unit

[Transcript]

Jika mengetahui nama service unit, kita dapat menampilkan log yang dihasilkan oleh service tersebut menggunakan option `-u`.

Contoh untuk SSH service:

```bash
journalctl -u ssh.service
```

**Important Notes**

- `-u` digunakan untuk memfilter berdasarkan systemd unit.
- Nama unit harus sesuai dengan nama service yang tersedia di sistem.
- Pada beberapa distribusi, nama service SSH dapat berbeda.

### 4.13 Viewing All Journal Logs

[Dokumentasi]

Untuk menampilkan seluruh log yang dikumpulkan oleh journal daemon:

```bash
journalctl
```

Untuk langsung menuju bagian akhir output:

```bash
journalctl -e
```

Atau ketika sedang berada dalam pager, tekan:

```text
>
```

Untuk keluar:

```text
q
```

### 4.14 Following Journal Logs in Real Time

[Dokumentasi]

Seperti `tail -F`, `journalctl` juga memiliki mode follow.

Command:

```bash
journalctl -f
```

Command tersebut akan menampilkan log baru ketika muncul.

Untuk keluar:

```text
Ctrl + C
```

**Perbandingan**

| Command | Fungsi |
|---|---|
| `tail -F /var/log/auth.log` | Follow log file tertentu |
| `journalctl -f` | Follow systemd journal secara real-time |

### 4.15 Filtering Logs by Priority

[Dokumentasi]

Tidak semua log memiliki tingkat kepentingan yang sama.

Ada log yang hanya berisi informasi normal, ada warning, error, hingga kondisi kritis.

`journalctl` menyediakan option `-p` untuk melakukan filtering berdasarkan priority.

Contoh:

```bash
journalctl -p err
```

Command tersebut menampilkan log dengan priority error.

**Priority Levels**

| Priority | Description |
|---|---|
| emerg | Emergency |
| alert | Alert |
| crit | Critical |
| err | Error |
| warning | Warning |
| notice | Notice |
| info | Informational |
| debug | Debugging |

Untuk melihat daftar priority menggunakan shell completion, jalankan:

```bash
journalctl -p 
```

Kemudian tekan Tab dua kali.

**Important Notes**

Pada dokumentasi digunakan `err`, sedangkan transcript menyebut `error`. Keduanya mengacu pada level priority error pada konteks journalctl.

### 4.16 Filtering Logs Using Regular Expressions

[Dokumentasi]

`journalctl` mendukung filtering menggunakan regular expressions melalui option `-g`.

Contoh:

```bash
journalctl -p info -g '^b'
```

Penjelasan:

- `-p info` memilih log dengan priority info.
- `-g` digunakan untuk filtering menggunakan regex.
- `^b` mencari pesan yang dimulai dengan huruf `b`.

Contoh pola regex:

| Regex | Fungsi |
|---|---|
| `^b` | Baris dimulai dengan huruf b |
| `error` | Mencari teks error |
| `^Failed` | Pesan dimulai dengan Failed |

### 4.17 Filtering Logs by Time Range

[Dokumentasi]

`journalctl` dapat menampilkan log berdasarkan rentang waktu menggunakan option:

- `-S` atau `--since`.
- `-U` atau `--until`.

Contoh menampilkan log antara pukul 01:00 dan 02:00:

```bash
journalctl -S 01:00 -U 02:00
```

Untuk menampilkan log sejak waktu tertentu:

```bash
journalctl -S '2024-03-03 01:00:30'
```

[Transcript]

Option `--since` digunakan untuk menampilkan log sejak waktu tertentu.

Option `--until` digunakan untuk menentukan batas akhir waktu.

Tanggal dan waktu dapat ditentukan secara lebih detail hingga detik.

**Important Notes**

Gunakan single quotes untuk membungkus datetime string yang mengandung spasi.

### 4.18 Viewing Logs by Boot Session

[Dokumentasi]

Journal menyimpan informasi berdasarkan boot session.

Untuk melihat log dari boot saat ini:

```bash
journalctl -b 0
```

Untuk melihat log dari boot sebelumnya:

```bash
journalctl -b -1
```

Untuk melihat log dari dua boot sebelumnya:

```bash
journalctl -b -2
```

**Boot Session Reference**

| Command | Function |
|---|---|
| `journalctl -b 0` | Current boot |
| `journalctl -b -1` | Previous boot |
| `journalctl -b -2` | Two boots ago |

[Transcript]

Tidak semua sistem menyimpan journal secara persistent. Beberapa sistem hanya menyimpan log dalam memory untuk boot session saat ini.

Ketika sistem reboot, log sebelumnya dapat hilang jika persistent journal tidak diaktifkan.

### 4.19 Persistent Journal

[Dokumentasi]

Untuk mengaktifkan penyimpanan journal secara persistent, buat direktori:

```bash
sudo mkdir /var/log/journal/
```

[Transcript]

Systemd-journald dapat menggunakan keberadaan direktori `/var/log/journal` sebagai indikasi untuk menyimpan journal logs secara persistent.

Jika direktori tidak tersedia, journal mungkin hanya disimpan di memory.

**Important Notes**

- Persistent logging memungkinkan log tetap tersedia setelah reboot.
- Konfigurasi aktual bergantung pada pengaturan systemd-journald.
- Pembuatan direktori perlu menggunakan privilege root.

### 4.20 Journal Permissions

[Dokumentasi]

Jika command `journalctl` tidak menampilkan log, kemungkinan user tidak memiliki permission yang sesuai.

Gunakan:

```bash
sudo journalctl
```

[Transcript]

Akses journal dapat diberikan kepada user melalui group tertentu.

Contoh group:

- `wheel` pada sistem keluarga Red Hat.
- `adm` atau `sudo` pada sistem Ubuntu.

Untuk troubleshooting permission, administrator dapat mencoba menjalankan command dengan `sudo`.

### 4.21 Viewing User Login History Using last

[Dokumentasi]

Command `last` digunakan untuk melihat riwayat login user.

Command:

```bash
last
```

Contoh output:

```text
aaron   pts/0   10.11.12.1   Sun Mar 3 23:15 - 23:15 still logged in
reboot  system boot          Sun Mar 3 23:12 - 23:12 still running
aaron   tty1                  Sun Mar 3 04:14 - 04:22 (00:08)
```

Informasi yang ditampilkan:

- Username.
- Terminal.
- Remote host atau IP address jika tersedia.
- Waktu login.
- Waktu logout.
- Status session.

[Transcript]

Entri terbaru biasanya ditampilkan di bagian atas.

Baris yang diawali `reboot` menunjukkan informasi waktu sistem melakukan boot.

**Production Relevance**

Administrator dapat menggunakan `last` untuk memeriksa riwayat akses dan aktivitas login ke server.

### 4.22 Viewing Last Login Using lastlog

[Dokumentasi]

Command `lastlog` menampilkan ringkasan waktu login terakhir untuk setiap user.

Command:

```bash
lastlog
```

Contoh output:

```text
Username      Port     From             Latest
root          pts/0                     Never logged in
daemon        pts/0                     Never logged in
aaron         pts/0    10.11.12.1       Sun Mar 3 23:15:19
```

Informasi yang ditampilkan:

- Username.
- Port atau terminal.
- From, yaitu asal login jika tersedia.
- Latest, yaitu waktu login terakhir.

**Perbedaan last dan lastlog**

| last | lastlog |
|---|---|
| Menampilkan login history | Menampilkan login terakhir setiap user |
| Menampilkan beberapa session | Berfokus pada login terakhir |
| Menampilkan reboot entries | Menampilkan status last login per user |

---

## 5. Troubleshooting Workflow

Ketika menemukan masalah pada server, administrator dapat menggunakan workflow berikut.

### Step 1 — Identify Log Directory

```bash
ls /var/log/
```

Tujuan: Mengetahui file log yang tersedia.

### Step 2 — Search for Relevant Events

```bash
grep -r 'ssh' /var/log/
```

Tujuan: Menemukan log yang berhubungan dengan SSH.

### Step 3 — Read Relevant Log File

```bash
less /var/log/auth.log
```

Tujuan: Membaca detail authentication events.

### Step 4 — Monitor New Log Entries

```bash
tail -F /var/log/auth.log
```

Tujuan: Melihat aktivitas baru secara real-time.

### Step 5 — Analyze Journal Logs

```bash
journalctl -p err
```

Tujuan: Mencari error messages pada systemd journal.

### Step 6 — Check Login History

```bash
last
lastlog
```

Tujuan: Memeriksa riwayat login dan login terakhir user.

---

## 6. Command Cheat Sheet

| Command | Function |
|---|---|
| `ls /var/log/` | Melihat daftar log files |
| `grep -r 'ssh' /var/log/` | Mencari SSH-related logs |
| `less /var/log/auth.log` | Membaca authentication logs |
| `less /var/log/syslog` | Membaca system logs |
| `tail -F /var/log/auth.log` | Memantau authentication logs |
| `tail -F /var/log/auth.log \| grep sudo` | Memantau log yang mengandung sudo |
| `which sudo` | Mengetahui lokasi executable sudo |
| `journalctl` | Melihat journal logs |
| `journalctl -e` | Membuka journal pada bagian akhir |
| `journalctl -f` | Follow journal secara real-time |
| `journalctl /usr/bin/sudo` | Filter log berdasarkan executable |
| `journalctl -u ssh.service` | Filter log berdasarkan service unit |
| `journalctl -p err` | Filter log berdasarkan error priority |
| `journalctl -p info -g '^b'` | Filter log menggunakan priority dan regex |
| `journalctl -S 01:00 -U 02:00` | Filter log berdasarkan waktu |
| `journalctl -b 0` | Melihat log current boot |
| `journalctl -b -1` | Melihat log previous boot |
| `sudo mkdir /var/log/journal/` | Membuat direktori persistent journal |
| `last` | Melihat login history |
| `lastlog` | Melihat last login setiap user |

---

## 7. Practical DevOps / SRE Relevance

### 7.1 Troubleshooting SSH Login

Ketika user tidak dapat melakukan SSH login, administrator dapat memeriksa:

```bash
sudo grep 'Failed password' /var/log/auth.log
```

Tujuannya untuk mencari failed authentication events.

### 7.2 Investigating Sudo Activities

Untuk memeriksa aktivitas sudo:

```bash
sudo grep 'sudo' /var/log/auth.log
```

Administrator dapat melihat aktivitas penggunaan privilege berdasarkan log yang tersedia.

### 7.3 Monitoring Application Logs

Ketika melakukan debugging aplikasi:

```bash
tail -F /var/log/syslog
```

Administrator dapat mengamati pesan baru yang muncul.

### 7.4 Investigating System Errors

Untuk memeriksa error pada systemd journal:

```bash
sudo journalctl -p err
```

### 7.5 Investigating Previous Boot

Ketika server mengalami reboot atau masalah setelah restart:

```bash
sudo journalctl -b -1
```

Command tersebut digunakan untuk melihat log dari boot session sebelumnya jika persistent journal tersedia.

### 7.6 Auditing User Login

Untuk memeriksa riwayat login:

```bash
last
```

Untuk memeriksa login terakhir setiap user:

```bash
lastlog
```

---

## 8. Troubleshooting Notes

| Problem | Possible Cause | Solution |
|---|---|---|
| Permission denied saat membaca log | User tidak memiliki permission | Gunakan `sudo` jika diizinkan |
| `/var/log/auth.log` tidak tersedia | Distribusi atau konfigurasi berbeda | Periksa file log yang tersedia |
| `journalctl` tidak menampilkan output | Permission atau journal tidak tersedia | Coba `sudo journalctl` |
| `journalctl -b -1` tidak menampilkan log | Persistent journal belum aktif | Periksa `/var/log/journal` |
| `tail -F` tidak menampilkan pesan baru | Belum ada log baru | Lakukan aktivitas yang menghasilkan log |
| `grep` tidak menemukan hasil | Pola pencarian tidak cocok | Periksa keyword dan file yang dicari |
| `lastlog` menampilkan Never logged in | User belum memiliki login record | Periksa aktivitas login user |

---

## 9. Glossary

| Term | Definition |
|---|---|
| System Logs | Catatan aktivitas sistem operasi dan aplikasi |
| Logging Daemon | Program yang mengumpulkan dan mengorganisasi log |
| rsyslog | Logging daemon yang umum digunakan di Linux |
| systemd-journald | Daemon pengelola systemd journal |
| journalctl | Command untuk membaca dan memfilter journal logs |
| Authentication | Proses memverifikasi identitas user |
| Authorization | Proses menentukan hak akses user |
| Log Rotation | Proses pengelolaan dan pergantian log files |
| Persistent Journal | Journal yang disimpan secara persisten |
| Priority | Tingkat kepentingan suatu log message |
| Boot Session | Sesi sejak sistem melakukan boot |
| Regex | Pola untuk mencari dan mencocokkan teks |

---

## 10. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa fungsi Linux system logs?
2. Apa tugas logging daemon?
3. Apa fungsi rsyslog?
4. Di mana lokasi default log files pada Linux menurut materi?
5. Apa perbedaan `/var/log/auth.log` dan `/var/log/syslog`?
6. Mengapa beberapa log files membutuhkan root permission?
7. Apa fungsi command `grep -r`?
8. Apa perbedaan `tail -f` dan `tail -F`?
9. Apa fungsi systemd-journald?
10. Apa fungsi `journalctl`?
11. Bagaimana cara melihat error logs menggunakan journalctl?
12. Bagaimana cara memfilter journal berdasarkan service?
13. Bagaimana cara memfilter journal berdasarkan waktu?
14. Apa perbedaan `journalctl -b 0` dan `journalctl -b -1`?
15. Apa fungsi direktori `/var/log/journal`?
16. Apa perbedaan command `last` dan `lastlog`?

---

## 11. Yang Saya Pelajari

Setelah menyelesaikan materi ini, saya memahami bahwa:

- Linux menyimpan aktivitas sistem dan aplikasi dalam log files.
- Logging daemon mengumpulkan dan mengorganisasi pesan log.
- `rsyslog` menyimpan log secara default di `/var/log`.
- `auth.log` digunakan untuk melihat authentication dan authorization activities.
- `syslog` berisi general system messages.
- `grep` dan `less` membantu mencari dan membaca log files.
- `tail -F` membantu memonitor log secara real-time.
- `journalctl` menyediakan filtering log berdasarkan berbagai kriteria.
- Persistent journal membantu mempertahankan log setelah reboot.
- `last` dan `lastlog` membantu administrator memeriksa aktivitas login user.

---

## 12. Checklist Pembelajaran

- [ ] Memahami Linux system logs.
- [ ] Memahami logging daemon.
- [ ] Memahami fungsi rsyslog.
- [ ] Mengetahui lokasi `/var/log`.
- [ ] Memahami auth.log.
- [ ] Memahami syslog.
- [ ] Memahami log rotation.
- [ ] Menggunakan grep untuk mencari log.
- [ ] Menggunakan less untuk membaca log.
- [ ] Menggunakan tail untuk real-time monitoring.
- [ ] Memahami systemd-journald.
- [ ] Menggunakan journalctl.
- [ ] Memfilter log berdasarkan priority.
- [ ] Memfilter log menggunakan regex.
- [ ] Memfilter log berdasarkan waktu.
- [ ] Memeriksa log berdasarkan boot session.
- [ ] Memahami persistent journal.
- [ ] Menggunakan last dan lastlog.

---

## 13. Hands-on Lab

**Status:** Not Started

Setelah menyelesaikan pembelajaran Theory, kita akan melanjutkan ke Hands-on Lab.

Rencana task:

1. Inspect Linux Log Directory.
2. Identify Important Log Files.
3. Inspect Authentication Logs.
4. Search Log Entries Using grep.
5. Read Logs Using less.
6. Monitor Logs in Real Time Using tail.
7. Filter Logs Using grep.
8. Inspect System Logs.
9. Analyze Logs Using journalctl.
10. Filter Journal by Command and Service.
11. Filter Journal by Priority.
12. Filter Journal Using Regular Expressions.
13. Filter Journal by Time Range.
14. Inspect Logs by Boot Session.
15. Understand Persistent Journal.
16. Inspect User Login History Using last and lastlog.
17. Negative Test and Troubleshooting.

---

## 14. Referensi

- KodeKloud Documentation: Locate and Analyze System Log Files.
- KodeKloud Video Transcript: Locate and Analyze System Log Files.
- Linux manual pages:
  - `man rsyslog`
  - `man grep`
  - `man less`
  - `man tail`
  - `man journalctl`
  - `man last`
  - `man lastlog`

## 15. Source Notes

Materi utama berasal dari KodeKloud Documentation dan Video Transcript untuk lesson **Locate and Analyze System Log Files**.

Penjelasan konsep, contoh penggunaan command, dan keterkaitan dengan pekerjaan DevOps/SRE disusun berdasarkan materi tersebut.

Informasi tambahan diberi konteks sebagai penjelasan pendukung dan tidak menggantikan materi utama.
