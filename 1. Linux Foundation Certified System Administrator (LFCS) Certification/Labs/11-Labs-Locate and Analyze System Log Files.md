
# Lab: Locate and Analyze System Log Files

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux System Administration  
> **Level:** Beginner – Intermediate  
> **Topic:** Locate and Analyze System Log Files  
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground  
> **Tools:** rsyslog, grep, less, tail, journalctl, last, lastlog  
> **Estimated Duration:** 90–120 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan cara menemukan, membaca, mencari, dan menganalisis Linux system log files menggunakan command line.

Sebagai Linux System Administrator, DevOps Engineer, atau SRE, kemampuan menganalisis log sangat penting untuk mengetahui aktivitas yang terjadi pada server.

Log dapat membantu administrator mengidentifikasi:

- User yang berhasil atau gagal melakukan login.
- Aktivitas authentication dan authorization.
- Penggunaan privilege melalui sudo.
- System errors dan warnings.
- Aktivitas service dan daemon.
- Informasi proses boot.
- Riwayat login pengguna.

Pada lab ini, kita akan menggunakan tools seperti `grep`, `less`, `tail`, `journalctl`, `last`, dan `lastlog`.

## 2. Scenario

Kamu bertugas sebagai Linux System Administrator pada sebuah server perusahaan.

Tim melaporkan beberapa kondisi yang perlu diperiksa:

1. Administrator belum mengetahui lokasi penyimpanan system logs.
2. Tim ingin mengetahui apakah terdapat SSH login failures.
3. Administrator perlu memeriksa aktivitas penggunaan sudo.
4. Server perlu dimonitor ketika menghasilkan log baru.
5. Tim ingin mengetahui error yang terjadi pada sistem.
6. Administrator perlu memeriksa log berdasarkan waktu dan boot session.
7. Tim keamanan meminta riwayat login pengguna.

Tugasmu adalah melakukan log investigation dan system log analysis menggunakan Linux commands.

## 3. Learning Objectives

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Memahami struktur Linux logging.
- Mengidentifikasi lokasi log files di `/var/log`.
- Memahami fungsi rsyslog.
- Mengidentifikasi authentication dan system logs.
- Mencari informasi menggunakan `grep`.
- Membaca log menggunakan `less`.
- Melakukan real-time monitoring menggunakan `tail`.
- Memahami systemd-journald.
- Menggunakan `journalctl` untuk menganalisis logs.
- Memfilter journal berdasarkan executable dan service.
- Memfilter journal berdasarkan priority.
- Menggunakan regular expressions pada journalctl.
- Memfilter logs berdasarkan waktu.
- Memeriksa logs berdasarkan boot session.
- Memahami persistent journal.
- Memeriksa riwayat login menggunakan `last` dan `lastlog`.

## 4. Prerequisites

Pastikan kamu memiliki:

- Linux environment yang dapat diakses melalui terminal.
- User Linux dengan akses shell.
- Basic Linux command-line knowledge.
- Pemahaman dasar Linux filesystem.
- Pemahaman dasar file permissions.
- Akses `sudo` jika tersedia.
- Koneksi ke KodeKloud Playground.

Periksa environment:

```bash
whoami
hostname
uname -a
echo $SHELL
```

Periksa privilege:

```bash
sudo -v
```

Jika command tersebut gagal, catat kondisi permission environment dan lanjutkan menggunakan command yang dapat diakses.

**Important Notes**

- Sebagian besar log files membutuhkan root permission atau akses group tertentu.
- Tidak semua distribusi Linux menggunakan nama file log yang sama.
- Beberapa environment KodeKloud mungkin tidak menyimpan persistent journal.
- Jangan mengubah atau menghapus system log files selama lab.

## 5. Lab Tasks

### Task 1 — Inspect Linux Log Directory

**Objective**

Mengidentifikasi lokasi penyimpanan Linux system logs.

**Steps**

1. Periksa direktori `/var/log`.
2. Tampilkan daftar log files.
3. Identifikasi beberapa file log yang tersedia.
4. Periksa informasi file dan permission.

**Commands**

```bash
ls /var/log/
```

Tampilkan detail file:

```bash
ls -lh /var/log/
```

Tampilkan permission:

```bash
ls -l /var/log/
```

Periksa beberapa file log:

```bash
ls -l /var/log/auth.log
ls -l /var/log/syslog
ls -l /var/log/kern.log
```

**Expected Output**

Contoh:

```text
alternatives.log
apt
auth.log
auth.log.1
cloud-init.log
dpkg.log
kern.log
syslog
syslog.1
```

Output aktual dapat berbeda sesuai distribusi Linux dan konfigurasi server.

**Verification**

Pastikan direktori `/var/log` dapat diakses dan kamu dapat mengidentifikasi file log yang tersedia.

**Checkpoint**

- [ ] Berhasil mengakses `/var/log`.
- [ ] Berhasil menampilkan daftar log files.
- [ ] Memahami permission log files.

---

### Task 2 — Identify Important Log Files

**Objective**

Mengidentifikasi fungsi beberapa log files penting di Linux.

**Steps**

1. Periksa keberadaan `auth.log`.
2. Periksa keberadaan `syslog`.
3. Periksa keberadaan `kern.log`.
4. Periksa file log lainnya.
5. Catat file yang tersedia di environment.

**Commands**

```bash
ls -lh /var/log/auth.log
ls -lh /var/log/syslog
ls -lh /var/log/kern.log
ls -lh /var/log/dmesg
ls -lh /var/log/boot.log
```

Untuk memeriksa seluruh file:

```bash
find /var/log -maxdepth 2 -type f
```

**Log File Reference**

| Log File | Function |
|---|---|
| `/var/log/auth.log` | Authentication dan authorization logs |
| `/var/log/syslog` | General system messages |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dmesg` | Kernel messages yang disimpan sebagai file |
| `/var/log/boot.log` | Informasi proses boot jika tersedia |
| `/var/log/dpkg.log` | Package management activities |
| `/var/log/lastlog` | Informasi login terakhir user |
| `/var/log/wtmp` | Login dan logout history |
| `/var/log/btmp` | Failed login records |

**Important Notes**

Tidak semua file di atas harus tersedia pada setiap distribusi Linux.

**Verification**

Pastikan kamu dapat membedakan fungsi authentication logs, system logs, dan kernel logs.

**Checkpoint**

- [ ] Mengidentifikasi auth.log.
- [ ] Mengidentifikasi syslog.
- [ ] Mengidentifikasi kern.log.
- [ ] Memahami fungsi log files lainnya.

---

### Task 3 — Inspect Authentication Logs

**Objective**

Memeriksa authentication dan authorization activities melalui `auth.log`.

**Steps**

1. Periksa keberadaan `auth.log`.
2. Baca isi file.
3. Identifikasi informasi SSH.
4. Identifikasi aktivitas sudo.
5. Identifikasi informasi perubahan password jika tersedia.

**Commands**

Periksa file:

```bash
ls -l /var/log/auth.log
```

Baca log:

```bash
sudo less /var/log/auth.log
```

Jika user memiliki permission tanpa sudo:

```bash
less /var/log/auth.log
```

Gunakan `/` di dalam `less` untuk mencari teks:

```text
/sshd
```

Tekan `n` untuk mencari hasil berikutnya.

Tekan `q` untuk keluar.

**Expected Output**

Contoh:

```text
Mar  3 03:21:24 kodekloud sshd[1501]: Accepted password for user
Mar  3 03:32:34 kodekloud sshd[1653]: Failed password for user
Mar  3 03:32:53 kodekloud sudo: user : COMMAND=/usr/bin/apt update
```

**Important Notes**

Authentication logs dapat berisi:

- Successful SSH login.
- Failed SSH login.
- Sudo activities.
- Password changes.
- Authentication session events.

**Verification**

Pastikan kamu dapat membaca authentication logs dan mengidentifikasi minimal satu jenis aktivitas jika tersedia.

**Checkpoint**

- [ ] Berhasil membuka auth.log.
- [ ] Memahami SSH login records.
- [ ] Memahami sudo records.
- [ ] Memahami authentication events.

---

### Task 4 — Search SSH Activities Using grep

**Objective**

Mencari informasi SSH di dalam log files menggunakan `grep`.

**Scenario**

Tim keamanan ingin mengetahui apakah terdapat aktivitas SSH yang mencurigakan.

**Steps**

1. Cari semua log yang mengandung kata SSH.
2. Periksa hasil pencarian.
3. Identifikasi file yang menyimpan SSH logs.
4. Cari successful login.
5. Cari failed login.

**Commands**

Cari SSH di seluruh direktori log:

```bash
sudo grep -r 'ssh' /var/log/
```

Cari SSH daemon:

```bash
sudo grep -r 'sshd' /var/log/
```

Cari successful login:

```bash
sudo grep 'Accepted password' /var/log/auth.log
```

Cari failed login:

```bash
sudo grep 'Failed password' /var/log/auth.log
```

**Expected Output**

Contoh:

```text
/var/log/auth.log:sshd[1653]: Connection closed by authenticating user
/var/log/auth.log:sshd[1655]: Accepted password for user
/var/log/auth.log:sshd[1657]: Failed password for user
```

Jika terdapat pesan `Permission denied`, catat bahwa sebagian file membutuhkan privilege lebih tinggi.

**Verification**

Pastikan kamu dapat menggunakan `grep` untuk mencari SSH-related entries.

**Checkpoint**

- [ ] Berhasil mencari SSH logs.
- [ ] Memahami fungsi `grep -r`.
- [ ] Dapat mencari successful login.
- [ ] Dapat mencari failed login.

---

### Task 5 — Investigate sudo Activities

**Objective**

Mencari aktivitas penggunaan sudo pada authentication logs.

**Scenario**

Tim ingin mengetahui command yang dijalankan menggunakan administrative privileges.

**Steps**

1. Cari kata `sudo` di auth.log.
2. Identifikasi user yang menggunakan sudo.
3. Periksa command yang dijalankan.
4. Perhatikan timestamp aktivitas.

**Commands**

```bash
sudo grep 'sudo' /var/log/auth.log
```

Untuk melihat hasil dengan line number:

```bash
sudo grep -n 'sudo' /var/log/auth.log
```

Untuk menghitung jumlah baris yang cocok:

```bash
sudo grep -c 'sudo' /var/log/auth.log
```

**Expected Output**

Contoh:

```text
Mar  3 03:32:53 kodekloud sudo: user : TTY=pts/0 ; PWD=/home/user ; USER=root ; COMMAND=/usr/bin/apt update
```

Informasi yang dapat dianalisis:

- User yang menjalankan sudo.
- Working directory.
- Target user.
- Command yang dijalankan.
- Timestamp aktivitas.

**Verification**

Pastikan hasil pencarian dapat menampilkan sudo-related entries jika tersedia.

**Checkpoint**

- [ ] Berhasil mencari sudo activities.
- [ ] Dapat mengidentifikasi user.
- [ ] Dapat mengidentifikasi command.
- [ ] Memahami informasi timestamp.

---

### Task 6 — Inspect General System Logs

**Objective**

Membaca general system messages menggunakan syslog.

**Steps**

1. Periksa keberadaan syslog.
2. Buka file menggunakan `less`.
3. Identifikasi systemd messages.
4. Identifikasi service activities.
5. Identifikasi CRON activities jika tersedia.

**Commands**

Periksa file:

```bash
ls -lh /var/log/syslog
```

Baca log:

```bash
sudo less /var/log/syslog
```

Cari systemd:

```bash
sudo grep 'systemd' /var/log/syslog
```

Cari CRON:

```bash
sudo grep 'CRON' /var/log/syslog
```

Cari error:

```bash
sudo grep -i 'error' /var/log/syslog
```

**Expected Output**

Contoh:

```text
Mar  3 00:00:14 kodekloud systemd[1]: Finished Daily dpkg database backup service.
Mar  3 00:17:01 kodekloud CRON[1357]: (root) CMD ...
Mar  3 00:18:52 kodekloud systemd-timesyncd[521]: Network configuration changed.
```

**Verification**

Pastikan kamu dapat membaca general system messages dan mencari aktivitas berdasarkan keyword.

**Checkpoint**

- [ ] Berhasil membuka syslog.
- [ ] Berhasil mencari systemd messages.
- [ ] Berhasil mencari CRON messages.
- [ ] Memahami general system logs.

---

### Task 7 — Understand Log Rotation and Archived Logs

**Objective**

Memahami struktur log files yang mengalami rotation dan compression.

**Steps**

1. Cari file log yang memiliki suffix `.1`.
2. Cari file log yang memiliki suffix `.gz`.
3. Identifikasi file terbaru.
4. Identifikasi archived logs.

**Commands**

```bash
ls -lh /var/log/
```

Cari file auth log:

```bash
ls -lh /var/log/auth.log*
```

Cari file syslog:

```bash
ls -lh /var/log/syslog*
```

Jika tersedia, baca compressed log:

```bash
sudo zless /var/log/auth.log.2.gz
```

**Expected Output**

Contoh:

```text
auth.log
auth.log.1
auth.log.2.gz
```

**Important Notes**

- `auth.log` merupakan file log terbaru.
- `auth.log.1` merupakan log sebelumnya.
- `auth.log.2.gz` merupakan log yang lebih lama dan dikompresi.
- File rotation membantu mengelola ukuran log files.

Jika file `.gz` tidak tersedia, catat kondisi tersebut dan lanjutkan.

**Verification**

Pastikan kamu dapat membedakan current log dan archived logs.

**Checkpoint**

- [ ] Memahami log rotation.
- [ ] Mengidentifikasi file `.1`.
- [ ] Mengidentifikasi file `.gz`.
- [ ] Memahami compressed logs.

---

### Task 8 — Monitor Logs in Real Time Using tail

**Objective**

Melakukan real-time monitoring terhadap log files menggunakan `tail -F`.

**Scenario**

Kamu sedang melakukan troubleshooting dan ingin melihat log baru ketika aktivitas sistem terjadi.

**Steps**

1. Buka terminal.
2. Jalankan tail follow mode.
3. Biarkan command tetap berjalan.
4. Buka terminal kedua jika tersedia.
5. Lakukan aktivitas yang menghasilkan log.
6. Amati perubahan pada terminal pertama.
7. Keluar menggunakan Ctrl + C.

**Commands**

Jalankan:

```bash
sudo tail -F /var/log/auth.log
```

Jika ingin memantau system logs:

```bash
sudo tail -F /var/log/syslog
```

**Expected Output**

Contoh:

```text
Mar  3 03:32:53 kodekloud sudo: user : COMMAND=/usr/bin/apt update
Mar  3 03:32:58 kodekloud sudo: pam_unix(sudo:session): session closed
```

Output baru akan muncul ketika ada log entry yang ditambahkan.

**Important Notes**

- `tail -F` mengikuti file berdasarkan nama.
- Gunakan `Ctrl + C` untuk keluar dari follow mode.
- Jangan menutup terminal jika masih ingin mengamati log.

**Verification**

Pastikan command tetap berjalan dan dapat menampilkan log baru ketika ada aktivitas yang menghasilkan log.

**Checkpoint**

- [ ] Berhasil menjalankan `tail -F`.
- [ ] Memahami follow mode.
- [ ] Berhasil keluar menggunakan Ctrl + C.

---

### Task 9 — Filter Real-Time Logs Using grep

**Objective**

Menggabungkan `tail` dan `grep` untuk memantau log berdasarkan keyword tertentu.

**Scenario**

Tim hanya ingin memantau aktivitas sudo tanpa melihat seluruh authentication logs.

**Steps**

1. Jalankan tail follow mode.
2. Pipe output ke grep.
3. Filter pesan yang mengandung `sudo`.
4. Amati output.
5. Keluar menggunakan Ctrl + C.

**Command**

```bash
sudo tail -F /var/log/auth.log | grep "sudo"
```

Untuk memantau SSH:

```bash
sudo tail -F /var/log/auth.log | grep "sshd"
```

Untuk memantau failed password:

```bash
sudo tail -F /var/log/auth.log | grep "Failed password"
```

**Expected Output**

Contoh:

```text
Mar  3 03:32:53 kodekloud sudo: user : COMMAND=/usr/bin/apt update
```

**Important Notes**

Command ini menggunakan pipeline:

```text
tail -F
   |
   v
New Log Entries
   |
   v
grep
   |
   v
Filtered Output
```

**Verification**

Pastikan hanya log yang cocok dengan keyword yang ditampilkan.

**Checkpoint**

- [ ] Berhasil menggabungkan tail dan grep.
- [ ] Memahami pipeline.
- [ ] Dapat memfilter sudo atau SSH logs.

---

### Task 10 — Inspect systemd Journal

**Objective**

Memahami dan menggunakan `journalctl` untuk membaca systemd journal.

**Steps**

1. Periksa lokasi executable sudo.
2. Jalankan journalctl.
3. Baca output journal.
4. Pindah ke bagian akhir log.
5. Keluar dari pager.

**Commands**

Periksa lokasi sudo:

```bash
which sudo
```

Contoh output:

```text
/usr/bin/sudo
```

Tampilkan seluruh journal:

```bash
sudo journalctl
```

Tampilkan bagian akhir:

```bash
sudo journalctl -e
```

**Expected Output**

Journal akan menampilkan berbagai system messages yang dikumpulkan oleh systemd-journald.

**Important Notes**

- `journalctl` digunakan untuk membaca systemd journal.
- `-e` membuka journal pada bagian akhir output.
- Tekan `q` untuk keluar dari pager.
- Gunakan `sudo` jika user tidak memiliki akses journal.

**Verification**

Pastikan kamu dapat membaca journal logs dan membuka bagian akhir output.

**Checkpoint**

- [ ] Memahami systemd-journald.
- [ ] Berhasil menjalankan journalctl.
- [ ] Berhasil menggunakan `journalctl -e`.
- [ ] Memahami kebutuhan permission.

---

### Task 11 — Filter Journal by Command and Service

**Objective**

Memfilter journal logs berdasarkan executable dan systemd service unit.

**Steps A — Filter by Command**

Cari lokasi executable:

```bash
which sudo
```

Gunakan hasil lokasi executable:

```bash
sudo journalctl /usr/bin/sudo
```

Periksa hasil output.

**Steps B — Filter by Service**

Periksa service SSH:

```bash
systemctl status ssh.service
```

Jika service tersebut tersedia, tampilkan log-nya:

```bash
sudo journalctl -u ssh.service
```

Jika nama service berbeda, periksa service yang tersedia:

```bash
systemctl list-units --type=service
```

**Expected Output**

Command pertama menampilkan log yang berkaitan dengan executable sudo.

Command kedua menampilkan log dari service unit SSH jika tersedia.

**Important Notes**

- `journalctl /path/to/executable` memfilter berdasarkan executable.
- `-u` digunakan untuk memfilter berdasarkan systemd unit.
- Nama unit service bergantung pada distribusi dan konfigurasi sistem.

**Verification**

Pastikan kamu dapat memahami perbedaan filtering berdasarkan executable dan service unit.

**Checkpoint**

- [ ] Berhasil memfilter journal berdasarkan executable.
- [ ] Memahami option `-u`.
- [ ] Berhasil memeriksa service SSH jika tersedia.

---

### Task 12 — Filter Journal by Priority

**Objective**

Menampilkan journal logs berdasarkan tingkat priority.

**Steps**

1. Jalankan journalctl dengan priority error.
2. Periksa output.
3. Coba priority warning.
4. Coba priority info.
5. Bandingkan hasil.

**Commands**

Error:

```bash
sudo journalctl -p err
```

Warning:

```bash
sudo journalctl -p warning
```

Info:

```bash
sudo journalctl -p info
```

Debug:

```bash
sudo journalctl -p debug
```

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

**Expected Output**

Command akan menampilkan journal entries sesuai priority yang dipilih.

Jika tidak ada log dengan priority tersebut, output dapat kosong.

**Verification**

Pastikan command dapat dijalankan dan kamu memahami fungsi setiap priority.

**Checkpoint**

- [ ] Berhasil memfilter error logs.
- [ ] Berhasil memfilter warning logs.
- [ ] Memahami priority levels.
- [ ] Memahami penggunaan option `-p`.

---

### Task 13 — Filter Journal Using Regular Expressions

**Objective**

Memfilter journal logs menggunakan regular expressions.

**Steps**

1. Gunakan priority info.
2. Tambahkan regex menggunakan option `-g`.
3. Cari pesan yang dimulai dengan huruf `b`.
4. Periksa hasil pencarian.

**Command**

```bash
sudo journalctl -p info -g '^b'
```

**Expected Output**

Contoh pesan yang dimulai dengan huruf `b`:

```text
kernel: Booting paravirtualized kernel on KVM
kernel: Built 1 zonelists
```

**Important Notes**

| Regex | Function |
|---|---|
| `^b` | Pesan dimulai dengan huruf b |
| `error` | Mencari teks error |
| `^Failed` | Pesan dimulai dengan Failed |

Option `-g` digunakan untuk melakukan filtering menggunakan regular expressions.

**Verification**

Pastikan command berhasil dijalankan dan hasil sesuai pola yang digunakan jika terdapat log yang cocok.

**Checkpoint**

- [ ] Memahami option `-g`.
- [ ] Memahami regex `^`.
- [ ] Berhasil menggabungkan priority dan regex.

---

### Task 14 — Filter Journal by Time Range

**Objective**

Menampilkan journal logs berdasarkan waktu tertentu.

**Steps**

1. Tampilkan log sejak pukul 01:00.
2. Batasi hingga pukul 02:00.
3. Gunakan tanggal dan waktu lengkap.
4. Bandingkan hasil filtering.

**Commands**

Filter antara pukul 01:00 dan 02:00:

```bash
sudo journalctl -S 01:00 -U 02:00
```

Menampilkan log sejak tanggal dan waktu tertentu:

```bash
sudo journalctl -S '2024-03-03 01:00:30'
```

Contoh menggunakan batas akhir:

```bash
sudo journalctl -U '2024-03-03 02:00:00'
```

**Important Notes**

- `-S` digunakan untuk menentukan waktu mulai.
- `-U` digunakan untuk menentukan waktu akhir.
- `--since` merupakan bentuk panjang dari opsi waktu mulai.
- `--until` merupakan bentuk panjang dari opsi waktu akhir.
- Gunakan single quotes untuk datetime yang mengandung spasi.

**Verification**

Pastikan command berhasil dijalankan dan hasil dibatasi berdasarkan waktu yang ditentukan.

**Checkpoint**

- [ ] Memahami `-S`.
- [ ] Memahami `-U`.
- [ ] Berhasil melakukan filtering berdasarkan waktu.

---

### Task 15 — Inspect Logs by Boot Session

**Objective**

Memeriksa journal logs berdasarkan boot session.

**Scenario**

Server sebelumnya mengalami restart dan administrator ingin memeriksa log dari boot sebelumnya.

**Steps**

1. Tampilkan log current boot.
2. Tampilkan log previous boot.
3. Tampilkan log dua boot sebelumnya.
4. Bandingkan hasil.

**Commands**

Current boot:

```bash
sudo journalctl -b 0
```

Previous boot:

```bash
sudo journalctl -b -1
```

Two boots ago:

```bash
sudo journalctl -b -2
```

**Expected Output**

Command menampilkan journal berdasarkan boot session yang dipilih.

**Important Notes**

| Command | Function |
|---|---|
| `journalctl -b 0` | Current boot |
| `journalctl -b -1` | Previous boot |
| `journalctl -b -2` | Two boots ago |

Jika persistent journal belum aktif, log dari boot sebelumnya mungkin tidak tersedia.

**Verification**

Pastikan kamu dapat menjalankan filtering berdasarkan boot session dan memahami hasilnya.

**Checkpoint**

- [ ] Berhasil melihat current boot logs.
- [ ] Memahami previous boot logs.
- [ ] Memahami keterbatasan persistent journal.

---

### Task 16 — Understand Persistent Journal

**Objective**

Memahami bagaimana systemd-journald menyimpan log secara persistent.

**Steps**

1. Periksa keberadaan direktori `/var/log/journal`.
2. Periksa permission direktori.
3. Pahami fungsi direktori tersebut.
4. Catat apakah persistent journal tersedia.

**Commands**

Periksa direktori:

```bash
ls -ld /var/log/journal
```

Periksa direktori `/var/log`:

```bash
ls -ld /var/log
```

Jika direktori `/var/log/journal` belum tersedia, dokumentasikan kondisi tersebut.

Contoh command untuk membuat direktori persistent journal:

```bash
sudo mkdir /var/log/journal/
```

**Important Notes**

Jangan langsung mengubah konfigurasi sistem pada lab ini.

Pembuatan direktori merupakan langkah konfigurasi yang dapat mengubah perilaku penyimpanan journal.

Sebelum menjalankannya:

- Pastikan kamu memiliki izin administrator.
- Periksa kebijakan environment.
- Pastikan perubahan memang diperlukan.
- Catat kondisi awal sistem.

[Dokumentasi]

Keberadaan `/var/log/journal` dapat digunakan systemd-journald untuk menyimpan journal secara persistent.

**Verification**

Periksa kembali direktori:

```bash
ls -ld /var/log/journal
```

Jika kamu tidak membuat direktori, cukup dokumentasikan hasil pemeriksaan awal.

**Checkpoint**

- [ ] Memahami persistent journal.
- [ ] Memeriksa `/var/log/journal`.
- [ ] Memahami hubungan persistent storage dengan reboot.
- [ ] Memahami kebutuhan privilege.

---

### Task 17 — Inspect User Login History Using last and lastlog

**Objective**

Memeriksa riwayat login dan waktu login terakhir pengguna.

**Steps A — Inspect Login History**

Jalankan:

```bash
last
```

Periksa informasi:

- Username.
- Terminal.
- Remote host.
- Login time.
- Logout time.
- Reboot records.

**Steps B — Inspect Last Login**

Jalankan:

```bash
lastlog
```

Periksa informasi:

- Username.
- Port.
- Remote address.
- Latest login.

**Expected Output**

Contoh output `last`:

```text
aaron pts/0 10.11.12.1 Sun Mar 3 23:15 still logged in
reboot system boot Sun Mar 3 23:12 still running
```

Contoh output `lastlog`:

```text
Username      Port     From          Latest
root                                  Never logged in
aaron         pts/0    10.11.12.1   Sun Mar 3 23:15
```

Output aktual bergantung pada login records yang tersedia di sistem.

**Important Notes**

| Command | Function |
|---|---|
| `last` | Menampilkan login history |
| `lastlog` | Menampilkan login terakhir setiap user |

**Verification**

Pastikan kedua command dapat dijalankan dan kamu memahami perbedaan informasi yang ditampilkan.

**Checkpoint**

- [ ] Berhasil menjalankan `last`.
- [ ] Berhasil menjalankan `lastlog`.
- [ ] Dapat mengidentifikasi login records.
- [ ] Memahami perbedaan kedua command.

---

### Task 18 — Negative Test and Troubleshooting

**Objective**

Memahami kondisi ketika log analysis commands tidak memberikan hasil sesuai harapan.

#### Test A — Search Nonexistent Keyword

```bash
sudo grep 'NONEXISTENT_LOG_ENTRY_12345' /var/log/syslog
```

**Expected Result**

Tidak ada output jika keyword tidak ditemukan.

#### Test B — Inspect Nonexistent Log File

```bash
ls -l /var/log/nonexistent-log-file.log
```

**Expected Result**

Command menampilkan pesan bahwa file tidak ditemukan.

#### Test C — Inspect Permission Restrictions

```bash
cat /var/log/auth.log
```

Jika user tidak memiliki permission, command dapat menampilkan:

```text
Permission denied
```

Bandingkan dengan:

```bash
sudo cat /var/log/auth.log
```

Gunakan sudo hanya jika tersedia dan diizinkan.

#### Test D — Inspect Missing Journal History

```bash
sudo journalctl -b -1
```

Jika previous boot journal tidak tersedia, command dapat menampilkan informasi bahwa journal untuk boot tersebut tidak ditemukan.

#### Test E — Inspect Missing Log Files

```bash
ls -l /var/log/auth.log
ls -l /var/log/syslog
```

Jika file tidak tersedia, periksa distribusi Linux dan konfigurasi logging.

**Troubleshooting Table**

| Problem | Possible Cause | Solution |
|---|---|---|
| Permission denied | User tidak memiliki akses | Gunakan sudo jika diizinkan |
| Log file tidak ditemukan | Nama file berbeda atau file tidak tersedia | Periksa isi `/var/log` |
| grep tidak menghasilkan output | Keyword tidak cocok | Periksa keyword dan file target |
| journalctl tidak menampilkan log | Permission atau journal tidak tersedia | Coba sudo dan periksa journal |
| Previous boot logs tidak tersedia | Persistent journal belum aktif | Periksa `/var/log/journal` |
| tail tidak menampilkan data baru | Tidak ada log entry baru | Lakukan aktivitas yang menghasilkan log |
| lastlog tidak menampilkan login | User belum memiliki login record | Periksa data login yang tersedia |

**Checkpoint**

- [ ] Berhasil melakukan negative test.
- [ ] Memahami permission denied.
- [ ] Memahami missing log files.
- [ ] Memahami journal history yang tidak tersedia.
- [ ] Dapat menentukan langkah troubleshooting.

---

## 6. Linux Logging Cheat Sheet

| Command | Function |
|---|---|
| `ls /var/log/` | Melihat daftar log files |
| `ls -lh /var/log/` | Melihat detail log files |
| `grep -r 'ssh' /var/log/` | Mencari SSH-related logs |
| `grep 'sudo' /var/log/auth.log` | Mencari sudo activities |
| `grep 'Failed password' /var/log/auth.log` | Mencari failed login |
| `less /var/log/auth.log` | Membaca authentication logs |
| `less /var/log/syslog` | Membaca system logs |
| `tail -F /var/log/auth.log` | Monitoring authentication logs |
| `tail -F /var/log/auth.log \| grep sudo` | Monitoring sudo activities |
| `which sudo` | Mengetahui lokasi executable |
| `journalctl` | Membaca journal logs |
| `journalctl -e` | Membuka journal pada bagian akhir |
| `journalctl -f` | Follow journal secara real-time |
| `journalctl /usr/bin/sudo` | Filter journal berdasarkan executable |
| `journalctl -u ssh.service` | Filter journal berdasarkan service |
| `journalctl -p err` | Filter berdasarkan error priority |
| `journalctl -p info -g '^b'` | Filter priority dan regex |
| `journalctl -S 01:00 -U 02:00` | Filter berdasarkan waktu |
| `journalctl -b 0` | Melihat current boot logs |
| `journalctl -b -1` | Melihat previous boot logs |
| `last` | Melihat login history |
| `lastlog` | Melihat last login setiap user |

## 7. Production Relevance

Kemampuan Linux log analysis sangat penting dalam pekerjaan System Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

### 7.1 Security Investigation

Administrator dapat memeriksa failed SSH login menggunakan:

```bash
sudo grep 'Failed password' /var/log/auth.log
```

Tujuannya untuk mengidentifikasi authentication failures.

### 7.2 Sudo Activity Auditing

Untuk memeriksa aktivitas sudo:

```bash
sudo grep 'sudo' /var/log/auth.log
```

Informasi tersebut dapat membantu administrator melakukan audit aktivitas privileged users.

### 7.3 Application Troubleshooting

Ketika aplikasi mengalami error, administrator dapat memonitor log secara real-time:

```bash
sudo tail -F /var/log/syslog
```

### 7.4 System Error Investigation

Untuk memeriksa error pada systemd journal:

```bash
sudo journalctl -p err
```

### 7.5 Post-Reboot Investigation

Ketika server mengalami restart, administrator dapat memeriksa log boot sebelumnya:

```bash
sudo journalctl -b -1
```

### 7.6 User Activity Investigation

Untuk memeriksa riwayat login:

```bash
last
```

Untuk memeriksa login terakhir:

```bash
lastlog
```

## 8. Screenshot Documentation Guide

Ambil screenshot setelah setiap task berhasil diverifikasi.

| Screenshot | Task | Bagian yang Harus Ditampilkan |
|---|---|---|
| 01-log-directory.png | Task 1 | Output `ls -lh /var/log/` |
| 02-important-log-files.png | Task 2 | Daftar auth.log, syslog, dan kern.log jika tersedia |
| 03-authentication-logs.png | Task 3 | Isi authentication logs |
| 04-ssh-log-search.png | Task 4 | Hasil pencarian SSH menggunakan grep |
| 05-sudo-activities.png | Task 5 | Hasil pencarian sudo |
| 06-system-logs.png | Task 6 | Output system logs |
| 07-log-rotation.png | Task 7 | Daftar archived log files |
| 08-tail-monitoring.png | Task 8 | Terminal yang menjalankan tail -F |
| 09-filtered-live-logs.png | Task 9 | Output tail dengan grep |
| 10-journalctl.png | Task 10 | Output journalctl |
| 11-journal-filter.png | Task 11 | Filtering berdasarkan executable atau service |
| 12-journal-priority.png | Task 12 | Output journalctl -p err |
| 13-journal-regex.png | Task 13 | Output journalctl dengan regex |
| 14-journal-time.png | Task 14 | Output filtering berdasarkan waktu |
| 15-boot-session.png | Task 15 | Output journalctl -b |
| 16-persistent-journal.png | Task 16 | Kondisi direktori /var/log/journal |
| 17-login-history.png | Task 17 | Output last dan lastlog |
| 18-negative-test.png | Task 18 | Hasil negative testing |

**Screenshot Safety**

- Jangan menampilkan password.
- Jangan menampilkan private keys atau credentials.
- Jangan mempublikasikan informasi sensitif user atau IP address.
- Sensor informasi sensitif sebelum mengunggah screenshot ke GitHub.
- Pastikan output terminal dapat dibaca.

## 9. Cleanup

Lab ini sebagian besar menggunakan read-only commands sehingga tidak membutuhkan cleanup khusus.

Pastikan:

- Tidak ada `tail -F` yang masih berjalan.
- Tidak ada command monitoring yang tertinggal.
- Tidak ada file log sistem yang dihapus.
- Tidak ada perubahan konfigurasi logging yang tidak diperlukan.
- Tidak ada perubahan permission log files.

Jika membuat direktori `/var/log/journal`, dokumentasikan perubahan tersebut dan jangan menghapusnya secara sembarangan.

## 10. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan seluruh task.

1. Apa fungsi Linux system logs?
2. Apa tugas logging daemon?
3. Apa fungsi rsyslog?
4. Di mana lokasi default log files?
5. Apa perbedaan auth.log dan syslog?
6. Mengapa beberapa log files membutuhkan root permission?
7. Apa fungsi command `grep -r`?
8. Apa perbedaan `tail -f` dan `tail -F`?
9. Apa fungsi systemd-journald?
10. Apa fungsi `journalctl`?
11. Bagaimana cara memfilter journal berdasarkan service?
12. Bagaimana cara memfilter journal berdasarkan priority?
13. Apa fungsi option `-g` pada journalctl?
14. Bagaimana cara memfilter journal berdasarkan waktu?
15. Apa perbedaan current boot dan previous boot logs?
16. Apa fungsi persistent journal?
17. Apa perbedaan command `last` dan `lastlog`?

## 11. Lab Completion Checklist

- [ ] Task 1 — Inspect Linux Log Directory
- [ ] Task 2 — Identify Important Log Files
- [ ] Task 3 — Inspect Authentication Logs
- [ ] Task 4 — Search SSH Activities Using grep
- [ ] Task 5 — Investigate sudo Activities
- [ ] Task 6 — Inspect General System Logs
- [ ] Task 7 — Understand Log Rotation and Archived Logs
- [ ] Task 8 — Monitor Logs in Real Time Using tail
- [ ] Task 9 — Filter Real-Time Logs Using grep
- [ ] Task 10 — Inspect systemd Journal
- [ ] Task 11 — Filter Journal by Command and Service
- [ ] Task 12 — Filter Journal by Priority
- [ ] Task 13 — Filter Journal Using Regular Expressions
- [ ] Task 14 — Filter Journal by Time Range
- [ ] Task 15 — Inspect Logs by Boot Session
- [ ] Task 16 — Understand Persistent Journal
- [ ] Task 17 — Inspect User Login History Using last and lastlog
- [ ] Task 18 — Negative Test and Troubleshooting
- [ ] Cleanup completed
- [ ] Screenshots captured
- [ ] Reflection questions answered

## 12. Lab Status

| Item | Status |
|---|---|
| Theory | Completed |
| Hands-on Lab | Not Started |
| Task Verification | Pending |
| Screenshot Documentation | Pending |
| GitHub README | Pending |

## 13. Source Notes

Materi utama lab mengacu pada KodeKloud Documentation dan Video Transcript untuk lesson **Locate and Analyze System Log Files**.

Praktik menggunakan command `grep`, `less`, `tail`, `journalctl`, `last`, dan `lastlog` sesuai materi.

Contoh output merupakan ilustrasi. Hasil aktual dapat berbeda berdasarkan distribusi Linux, konfigurasi logging, permission, dan ketersediaan journal pada KodeKloud Playground.
