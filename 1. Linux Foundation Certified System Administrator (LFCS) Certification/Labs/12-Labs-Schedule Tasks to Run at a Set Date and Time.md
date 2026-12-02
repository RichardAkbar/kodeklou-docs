
# Lab: Schedule Tasks to Run at a Set Date and Time

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux System Administration  
> **Level:** Beginner – Intermediate  
> **Topic:** Schedule Tasks to Run at a Set Date and Time  
> **Environment:** Ubuntu Linux / KodeKloud Playground  
> **Tools:** Cron, Crontab, Anacron, At  
> **Estimated Duration:** 90–120 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan cara menjadwalkan task secara otomatis di Linux menggunakan Cron, Anacron, dan At.

Task scheduling merupakan kemampuan penting bagi Linux System Administrator, DevOps Engineer, dan SRE karena banyak pekerjaan server harus dijalankan secara otomatis.

Contoh pekerjaan:

- Database backup setiap hari.
- Maintenance script setiap minggu.
- Membersihkan temporary files secara berkala.
- Menjalankan command pada waktu tertentu.
- Menjalankan task yang terlewat ketika sistem mati.

## 2. Scenario

Kamu bertugas sebagai Linux System Administrator pada server perusahaan.

Tim Infrastructure meminta kamu mengatur beberapa automated tasks:

1. Membuat file secara otomatis menggunakan Cron.
2. Menjadwalkan pekerjaan harian dan mingguan.
3. Memeriksa cron jobs milik user.
4. Memahami system-wide dan personal crontab.
5. Memeriksa konfigurasi Anacron.
6. Menjadwalkan one-time task menggunakan At.
7. Memverifikasi scheduled jobs.
8. Membersihkan job setelah pengujian.

Seluruh task akan menggunakan file pengujian agar tidak mengubah data aplikasi atau production services.

## 3. Learning Objectives

Setelah menyelesaikan lab, kamu diharapkan mampu:

- Memahami Linux task scheduling.
- Mengidentifikasi Cron, Anacron, dan At.
- Membaca Cron expression.
- Menggunakan special characters pada Cron.
- Membuat dan mengelola personal crontab.
- Memeriksa system-wide crontab.
- Mengelola cron jobs milik user.
- Memahami cron special directories.
- Membaca dan memvalidasi Anacron configuration.
- Menjadwalkan one-time job menggunakan At.
- Melihat dan menghapus scheduled jobs.
- Melakukan troubleshooting scheduling.

## 4. Prerequisites

Pastikan kamu memiliki:

- Linux terminal.
- User Linux dengan akses shell.
- Akses sudo jika tersedia.
- Basic Linux command-line knowledge.
- Pemahaman Linux file permissions.

Periksa environment:

```bash
whoami
hostname
uname -a
date
```

Periksa tools:

```bash
which crontab
which cron
which anacron
which at
```

Catat tools yang tersedia. Tidak semua utility harus terpasang pada setiap environment.

**Important Notes**

- Jangan menghapus crontab yang sudah ada.
- Jangan mengubah scheduled jobs milik user lain.
- Gunakan file khusus lab.
- Simpan backup sebelum mengubah konfigurasi sistem.
- Jangan menjadwalkan command yang menghapus atau mengubah data penting.
- Beberapa KodeKloud Playground memiliki keterbatasan service dan package installation.

---

## 5. Lab Tasks

### Task 1 — Inspect Linux Scheduling Environment

**Objective**

Memeriksa Linux environment dan mengetahui scheduling utilities yang tersedia.

**Steps**

1. Periksa user yang sedang login.
2. Periksa hostname.
3. Periksa waktu sistem.
4. Periksa lokasi scheduling commands.
5. Periksa status cron service.

**Commands**

```bash
whoami
hostname
date
which crontab
which cron
which anacron
which at
```

Periksa cron service:

```bash
systemctl status cron
```

Jika service tidak ditemukan, coba:

```bash
systemctl status crond
```

**Expected Output**

Contoh:

```text
/usr/bin/crontab
/usr/sbin/cron
```

Status service dapat menunjukkan `active (running)` jika cron daemon tersedia dan berjalan.

**Verification**

Pastikan kamu mengetahui tools yang tersedia pada environment.

**Checkpoint**

- [ ] Mengetahui current user.
- [ ] Mengetahui waktu sistem.
- [ ] Mengidentifikasi Cron.
- [ ] Mengidentifikasi Anacron.
- [ ] Mengidentifikasi At.

---

### Task 2 — Inspect System-Wide Crontab

**Objective**

Membaca konfigurasi system-wide crontab.

**Steps**

1. Buka `/etc/crontab`.
2. Identifikasi lima time fields.
3. Identifikasi username field.
4. Identifikasi command field.

**Commands**

```bash
cat /etc/crontab
```

Jika permission diperlukan:

```bash
sudo cat /etc/crontab
```

**Expected Output**

Contoh:

```text
SHELL=/bin/sh

# minute hour day-of-month month day-of-week user command
35 6 * * * root /bin/some_command --some_options
```

**Analysis**

Struktur system-wide crontab:

```text
minute hour day-of-month month day-of-week username command
```

**Verification**

Pastikan kamu dapat membedakan system-wide crontab dengan personal crontab.

**Checkpoint**

- [ ] Berhasil membaca `/etc/crontab`.
- [ ] Memahami lima time fields.
- [ ] Memahami username field.
- [ ] Memahami command field.

---

### Task 3 — Understand Cron Expression Fields

**Objective**

Memahami lima field pada Cron expression.

**Steps**

1. Perhatikan contoh cron expression.
2. Identifikasi setiap field.
3. Tentukan jadwal yang dihasilkan.

**Cron Expression**

```bash
35 6 * * * /usr/bin/touch test_passed
```

**Field Reference**

| Field | Value | Meaning |
|---|---|---|
| Minute | 35 | Menit ke-35 |
| Hour | 6 | Pukul 06 |
| Day of Month | * | Setiap tanggal |
| Month | * | Setiap bulan |
| Day of Week | * | Setiap hari |

**Practice**

Analisis expression berikut:

```bash
0 3 * * 0 /usr/bin/touch sunday_backup
```

```bash
0 3 15 * * /usr/bin/touch monthly_task
```

```bash
0 * * * * /usr/bin/touch hourly_task
```

**Expected Result**

| Expression | Schedule |
|---|---|
| `0 3 * * 0` | Setiap Minggu pukul 03:00 |
| `0 3 15 * *` | Tanggal 15 setiap bulan pukul 03:00 |
| `0 * * * *` | Setiap jam pada menit 00 |

**Verification**

Pastikan kamu dapat membaca lima field tanpa bantuan.

**Checkpoint**

- [ ] Memahami Minute.
- [ ] Memahami Hour.
- [ ] Memahami Day of Month.
- [ ] Memahami Month.
- [ ] Memahami Day of Week.

---

### Task 4 — Practice Cron Special Characters

**Objective**

Memahami penggunaan `*`, `,`, `-`, dan `/`.

**Steps**

Analisis beberapa expression berikut.

**A. Asterisk**

```bash
* * * * * command
```

Artinya setiap menit.

**B. Comma**

```bash
15,45 * * * * command
```

Artinya pada menit ke-15 dan ke-45 setiap jam.

**C. Dash**

```bash
0 2-4 * * * command
```

Artinya pukul 02:00, 03:00, dan 04:00.

**D. Slash**

```bash
0 */4 * * * command
```

Artinya setiap empat jam, dimulai dari pukul 00:00.

**E. Range and Step**

```bash
0 0-8/4 * * * command
```

Artinya pukul 00:00, 04:00, dan 08:00.

**Verification**

Buat tabel analisis sendiri:

| Expression | Jadwal |
|---|---|
| `*/5 * * * *` | Setiap 5 menit |
| `0 8,12,16 * * *` | Pukul 08:00, 12:00, 16:00 |
| `0 9-17 * * 1-5` | Setiap jam 09:00–17:00 pada Senin–Jumat |
| `0 */2 * * *` | Setiap 2 jam |

**Checkpoint**

- [ ] Memahami asterisk.
- [ ] Memahami comma.
- [ ] Memahami dash.
- [ ] Memahami slash.
- [ ] Mampu menganalisis Cron expression.

---

### Task 5 — Locate Executable Paths for Cron

**Objective**

Menemukan absolute path command yang akan digunakan dalam Cron.

**Scenario**

Kamu ingin membuat file otomatis menggunakan command `touch`.

**Steps**

1. Cari lokasi executable `touch`.
2. Periksa lokasi executable.
3. Gunakan absolute path pada scheduled command.

**Commands**

```bash
which touch
```

Periksa executable:

```bash
ls -l /usr/bin/touch
```

**Expected Output**

```text
/usr/bin/touch
```

**Important Notes**

Cron environment tidak selalu memiliki PATH yang sama dengan interactive shell.

Karena itu, gunakan absolute path untuk command yang dijadwalkan.

**Verification**

Pastikan kamu mengetahui absolute path `touch`.

**Checkpoint**

- [ ] Berhasil menggunakan `which`.
- [ ] Mengetahui absolute path.
- [ ] Memahami pentingnya absolute path pada Cron.

---

### Task 6 — Create and Manage Personal Crontab

**Objective**

Membuat personal crontab untuk current user.

**Scenario**

Kamu diminta membuat file pengujian setiap menit untuk memverifikasi Cron.

**Steps**

1. Periksa personal crontab yang sudah ada.
2. Backup konfigurasi jika ada.
3. Buat direktori lab.
4. Edit personal crontab.
5. Tambahkan scheduled job.

**Commands**

Periksa crontab:

```bash
crontab -l
```

Buat direktori lab:

```bash
mkdir -p ~/scheduling-lab
```

Backup crontab jika sudah ada:

```bash
crontab -l > ~/scheduling-lab/crontab-backup.txt 2>/dev/null
```

Edit crontab:

```bash
crontab -e
```

Tambahkan entry berikut:

```bash
* * * * * /usr/bin/touch /home/USER/scheduling-lab/cron-minute-test
```

Ganti `USER` dengan username hasil command:

```bash
whoami
```

Simpan dan keluar dari editor.

**Verification**

Periksa crontab:

```bash
crontab -l
```

Tunggu sekitar satu sampai dua menit, kemudian:

```bash
ls -l ~/scheduling-lab/
```

Periksa timestamp file:

```bash
stat ~/scheduling-lab/cron-minute-test
```

**Expected Output**

File berikut seharusnya dibuat:

```text
cron-minute-test
```

**Important Notes**

Jika Cron daemon tidak berjalan atau environment tidak mendukung scheduled execution, file mungkin tidak dibuat.

Jangan lanjut mengasumsikan job berhasil sebelum memverifikasinya.

**Checkpoint**

- [ ] Berhasil membuat personal crontab.
- [ ] Berhasil menambahkan cron entry.
- [ ] Berhasil memeriksa crontab.
- [ ] Memverifikasi file hasil eksekusi.

---

### Task 7 — Schedule Daily and Weekly Cron Jobs

**Objective**

Membuat scheduled jobs dengan jadwal harian dan mingguan.

**Steps**

1. Buka personal crontab.
2. Tambahkan daily job.
3. Tambahkan weekly job.
4. Periksa konfigurasi.

**Commands**

```bash
crontab -e
```

Tambahkan:

```bash
0 3 * * * /usr/bin/touch /home/USER/scheduling-lab/daily-test
0 3 * * 0 /usr/bin/touch /home/USER/scheduling-lab/weekly-test
```

Ganti `USER` dengan username aktual.

Periksa:

```bash
crontab -l
```

**Expected Schedule**

| Cron Expression | Schedule |
|---|---|
| `0 3 * * *` | Setiap hari pukul 03:00 |
| `0 3 * * 0` | Setiap Minggu pukul 03:00 |

**Verification**

Pastikan kedua entry muncul dalam personal crontab.

Karena jadwal tersebut tidak langsung berjalan, verifikasi pada task ini dilakukan melalui pemeriksaan konfigurasi, bukan menunggu jadwal eksekusi.

**Checkpoint**

- [ ] Membuat daily cron job.
- [ ] Membuat weekly cron job.
- [ ] Memahami perbedaan jadwal.

---

### Task 8 — Inspect and Manage User Crontabs

**Objective**

Memeriksa crontab current user dan memahami pengelolaan crontab user lain.

**Steps**

1. Periksa crontab current user.
2. Periksa root crontab jika memiliki sudo.
3. Periksa crontab user lain jika tersedia.
4. Identifikasi perbedaan privilege.

**Commands**

Current user:

```bash
crontab -l
```

Root user:

```bash
sudo crontab -l
```

User lain:

```bash
sudo crontab -l -u jane
```

Contoh mengedit crontab user lain:

```bash
sudo crontab -e -u jane
```

**Important Notes**

- `crontab -l` menampilkan crontab current user.
- `sudo crontab -l` menampilkan root crontab.
- `-u` menentukan user yang ingin dikelola.
- Mengelola crontab user lain membutuhkan root privilege.

Jangan mengubah atau menghapus cron jobs user lain dalam lab ini.

**Verification**

Pastikan kamu memahami perbedaan crontab berdasarkan user.

**Checkpoint**

- [ ] Memahami current user crontab.
- [ ] Memahami root crontab.
- [ ] Memahami option `-u`.
- [ ] Memahami kebutuhan privilege.

---

### Task 9 — Understand Cron Special Directories

**Objective**

Mengidentifikasi direktori khusus untuk scheduled scripts.

**Steps**

Periksa direktori berikut:

```bash
ls -ld /etc/cron.hourly
ls -ld /etc/cron.daily
ls -ld /etc/cron.weekly
ls -ld /etc/cron.monthly
```

Periksa isi direktori:

```bash
ls -lah /etc/cron.hourly/
ls -lah /etc/cron.daily/
ls -lah /etc/cron.weekly/
ls -lah /etc/cron.monthly/
```

**Directory Reference**

| Directory | Schedule |
|---|---|
| `/etc/cron.hourly` | Hourly |
| `/etc/cron.daily` | Daily |
| `/etc/cron.weekly` | Weekly |
| `/etc/cron.monthly` | Monthly |

**Optional Practice**

Buat script pengujian:

```bash
cat > ~/scheduling-lab/lab-hourly <<'EOF'
#!/bin/sh
/usr/bin/touch /home/USER/scheduling-lab/hourly-test
EOF
```

Ganti `USER` dengan username aktual.

Jadikan executable:

```bash
chmod +x ~/scheduling-lab/lab-hourly
```

Periksa permission:

```bash
ls -l ~/scheduling-lab/lab-hourly
```

Jangan menyalin script ke `/etc/cron.hourly` kecuali memang diizinkan oleh environment dan kamu memahami dampaknya. Praktik ini cukup dilakukan dengan memahami lokasi dan permission direktori.

**Verification**

Pastikan kamu dapat mengidentifikasi empat direktori special Cron.

**Checkpoint**

- [ ] Mengetahui cron.hourly.
- [ ] Mengetahui cron.daily.
- [ ] Mengetahui cron.weekly.
- [ ] Mengetahui cron.monthly.
- [ ] Memahami script permission.

---

### Task 10 — Inspect Anacron Installation and Configuration

**Objective**

Memeriksa instalasi dan konfigurasi Anacron.

**Steps**

1. Periksa apakah Anacron tersedia.
2. Periksa lokasi executable.
3. Baca konfigurasi Anacron.
4. Identifikasi empat fields.

**Commands**

```bash
which anacron
```

Periksa package:

```bash
dpkg -l anacron
```

Baca konfigurasi:

```bash
sudo cat /etc/anacrontab
```

**Expected Configuration**

Contoh:

```text
1       5       cron.daily      run-parts --report /etc/cron.daily
7       10      cron.weekly     run-parts --report /etc/cron.weekly
@monthly 15      cron.monthly    run-parts --report /etc/cron.monthly
```

**Anacron Fields**

| Field | Function |
|---|---|
| Period | Interval dalam hari |
| Delay | Delay setelah system startup |
| Job Identifier | Identitas job |
| Command | Command yang dijalankan |

**Verification**

Pastikan kamu dapat membaca konfigurasi dan mengidentifikasi empat fields.

**Checkpoint**

- [ ] Memeriksa instalasi Anacron.
- [ ] Membaca `/etc/anacrontab`.
- [ ] Memahami period.
- [ ] Memahami delay.
- [ ] Memahami job identifier.
- [ ] Memahami command.

---

### Task 11 — Create and Validate Anacron Jobs

**Objective**

Memahami cara membuat dan memvalidasi Anacron jobs.

**Important Safety**

Task ini menggunakan backup konfigurasi. Jangan menimpa konfigurasi Anacron asli tanpa backup.

**Steps**

1. Periksa apakah Anacron tersedia.
2. Backup `/etc/anacrontab`.
3. Buat salinan konfigurasi untuk latihan.
4. Pelajari format entry.
5. Jalankan validation terhadap konfigurasi asli.

**Commands**

Periksa file:

```bash
ls -l /etc/anacrontab
```

Backup jika tersedia:

```bash
sudo cp /etc/anacrontab /tmp/anacrontab.lab.backup
```

Buat salinan latihan:

```bash
sudo cp /etc/anacrontab /tmp/anacrontab.lab
```

Baca salinan:

```bash
cat /tmp/anacrontab.lab
```

Contoh entry untuk latihan:

```text
3 10 test_job /usr/bin/touch /tmp/anacron_lab_test
```

Entry tersebut memiliki arti:

- Period: 3 hari.
- Delay: 10 menit.
- Job identifier: test_job.
- Command: membuat file pengujian.

**Validation**

Jalankan:

```bash
sudo anacron -T
```

**Expected Output**

Jika konfigurasi valid, tidak ada pesan error syntax.

**Important Notes**

`anacron -T` memvalidasi konfigurasi default Anacron. File latihan `/tmp/anacrontab.lab` hanya digunakan untuk memahami format dan tidak otomatis menjadi konfigurasi aktif.

Jangan menjalankan Anacron secara manual dengan konfigurasi produksi tanpa memahami job yang akan dieksekusi.

**Verification**

Pastikan kamu memahami struktur Anacron dan dapat menjalankan syntax validation.

**Checkpoint**

- [ ] Backup konfigurasi.
- [ ] Membuat salinan latihan.
- [ ] Memahami empat fields.
- [ ] Berhasil menjalankan `anacron -T`.

---

### Task 12 — Install and Inspect At Utility

**Objective**

Memeriksa instalasi At utility.

**Steps**

1. Periksa apakah At tersedia.
2. Periksa lokasi executable.
3. Periksa package.
4. Periksa service jika tersedia.

**Commands**

```bash
which at
```

Periksa package:

```bash
dpkg -l at
```

Periksa service:

```bash
systemctl status atd
```

Jika At belum tersedia dan environment mengizinkan instalasi:

```bash
sudo apt update
sudo apt install at
```

Periksa kembali:

```bash
which at
```

**Important Notes**

Pada Ubuntu, At mungkin belum terpasang secara default.

Jika tidak memiliki sudo atau package installation dibatasi, catat kondisi tersebut dan lanjutkan ke task berikutnya jika utility tersedia.

**Checkpoint**

- [ ] Memeriksa instalasi At.
- [ ] Mengetahui lokasi executable.
- [ ] Memeriksa service atd jika tersedia.

---

### Task 13 — Schedule One-Time Jobs Using At

**Objective**

Membuat one-time scheduled job menggunakan At.

**Scenario**

Administrator diminta membuat file pengujian satu kali sekitar dua menit dari sekarang.

**Steps**

1. Pastikan At tersedia.
2. Buat direktori lab.
3. Jadwalkan job.
4. Masukkan command.
5. Simpan job menggunakan Ctrl + D.

**Commands**

Pastikan direktori:

```bash
mkdir -p ~/scheduling-lab
```

Jadwalkan job:

```bash
at now + 2 minutes
```

Pada prompt `at>`, masukkan:

```bash
/usr/bin/touch /home/USER/scheduling-lab/at-test
```

Ganti `USER` dengan username aktual.

Tekan:

```text
Ctrl + D
```

untuk menyimpan job.

**Expected Output**

Contoh:

```text
warning: commands will be executed using /bin/sh
job 1 at Wed Dec  2 19:17:00 2026
```

Job ID dan waktu aktual dapat berbeda.

**Verification**

Tunggu hingga waktu eksekusi, kemudian:

```bash
ls -l ~/scheduling-lab/at-test
```

Periksa timestamp:

```bash
stat ~/scheduling-lab/at-test
```

**Important Notes**

Gunakan waktu relatif untuk menghindari job terjadwal pada waktu yang sudah lewat.

Jika At daemon tidak berjalan, job mungkin tidak dieksekusi.

**Checkpoint**

- [ ] Berhasil membuat At job.
- [ ] Memahami at prompt.
- [ ] Berhasil menyimpan dengan Ctrl + D.
- [ ] Memverifikasi file hasil eksekusi.

---

### Task 14 — Inspect Scheduled At Jobs Using atq and at -c

**Objective**

Melihat daftar dan isi scheduled At jobs.

**Steps**

1. Jadwalkan job pengujian.
2. Catat job ID.
3. Periksa daftar job.
4. Periksa isi job.

**Commands**

Buat job:

```bash
at now + 30 minutes
```

Masukkan command:

```bash
/usr/bin/touch /tmp/at-inspection-test
```

Simpan menggunakan Ctrl + D.

Periksa daftar job:

```bash
atq
```

Contoh output:

```text
2 Wed Dec  2 19:45:00 2026 a user
```

Periksa isi job:

```bash
at -c 2
```

Ganti `2` dengan job ID aktual.

**Expected Output**

`at -c` menampilkan isi scheduled job beserta informasi environment yang digunakan.

Command yang dijadwalkan dapat ditemukan pada bagian akhir output.

**Verification**

Pastikan kamu dapat menemukan job ID dan command yang dijadwalkan.

**Checkpoint**

- [ ] Berhasil menggunakan `atq`.
- [ ] Mengetahui job ID.
- [ ] Berhasil menggunakan `at -c`.
- [ ] Dapat mengidentifikasi command dalam job.

---

### Task 15 — Remove Scheduled At Jobs Using atrm

**Objective**

Menghapus scheduled At jobs berdasarkan job ID.

**Steps**

1. Periksa scheduled jobs.
2. Identifikasi job ID.
3. Hapus job pengujian.
4. Periksa kembali daftar jobs.

**Commands**

Lihat job:

```bash
atq
```

Hapus job:

```bash
atrm JOB_ID
```

Ganti `JOB_ID` dengan ID aktual.

Periksa kembali:

```bash
atq
```

**Expected Output**

Job yang dihapus tidak lagi muncul dalam daftar.

**Important Notes**

Pastikan job ID benar sebelum menghapus.

Jangan menghapus scheduled jobs milik user lain atau jobs yang tidak dibuat untuk lab ini.

**Checkpoint**

- [ ] Berhasil memeriksa At jobs.
- [ ] Berhasil menghapus job pengujian.
- [ ] Memastikan job tidak lagi terdaftar.

---

### Task 16 — Negative Test and Troubleshooting

**Objective**

Memahami kesalahan umum pada Linux task scheduling.

#### Test A — Invalid Cron Expression

Contoh expression yang tidak valid:

```text
70 25 * * * /usr/bin/touch invalid-test
```

Analisis kesalahan:

- Minute `70` berada di luar range.
- Hour `25` berada di luar range.

Jangan menambahkan expression tersebut ke crontab aktif.

#### Test B — Missing Executable Path

Periksa executable:

```bash
which touch
```

Bandingkan:

```bash
touch /tmp/test-file
```

dengan:

```bash
/usr/bin/touch /tmp/test-file
```

Tujuan: memahami pentingnya absolute path pada scheduled commands.

#### Test C — Inspect Missing At Job

Periksa job ID yang tidak ada:

```bash
at -c 99999
```

Hasilnya dapat menunjukkan bahwa job tidak ditemukan.

#### Test D — Inspect Missing Anacron Configuration

Periksa file:

```bash
ls -l /etc/anacrontab
```

Jika file tidak tersedia, catat kondisi environment.

#### Test E — Inspect Cron Daemon

Periksa service:

```bash
systemctl status cron
```

Jika tidak tersedia:

```bash
systemctl status crond
```

**Troubleshooting Table**

| Problem | Possible Cause | Solution |
|---|---|---|
| Cron job tidak berjalan | Cron daemon tidak aktif | Periksa service cron |
| Cron expression tidak valid | Time field di luar range | Periksa lima fields |
| Command tidak ditemukan | PATH tidak sesuai | Gunakan absolute path |
| Job terlewat saat sistem mati | Cron tidak menjalankan missed jobs otomatis | Pertimbangkan Anacron |
| Anacron tidak tersedia | Package belum terpasang | Periksa instalasi |
| Anacron syntax error | Format entry salah | Jalankan `anacron -T` |
| At command tidak ditemukan | Package belum terpasang | Periksa instalasi At |
| At job tidak berjalan | atd tidak aktif | Periksa service atd |
| At job tidak ditemukan | Job ID salah atau sudah dieksekusi | Periksa `atq` |

**Checkpoint**

- [ ] Memahami invalid Cron expression.
- [ ] Memahami absolute path.
- [ ] Memahami missing At job.
- [ ] Memahami Anacron errors.
- [ ] Memahami service troubleshooting.

---

## 6. Comparison: Cron vs Anacron vs At

| Feature | Cron | Anacron | At |
|---|---|---|---|
| Scheduling | Repeating | Periodic | One-time |
| Minimum interval | Minutes | One day | Specific time |
| Missed job handling | Can be missed | Runs missed periodic jobs when available | One-time scheduled job |
| Configuration | Crontab | `/etc/anacrontab` | At queue |
| List jobs | `crontab -l` | Configuration file | `atq` |
| Remove job | Edit crontab | Edit configuration | `atrm` |

## 7. Command Cheat Sheet

### Cron

```bash
cat /etc/crontab
crontab -e
crontab -l
sudo crontab -l
sudo crontab -e -u USER
which touch
```

### Anacron

```bash
which anacron
sudo cat /etc/anacrontab
sudo anacron -T
man 5 anacrontab
```

### At

```bash
which at
at now + 2 minutes
atq
at -c JOB_ID
atrm JOB_ID
```

## 8. Production Relevance

### 8.1 Automated Backup

Cron dapat digunakan untuk menjadwalkan database backup.

Contoh:

```bash
0 3 * * 0 /path/to/backup-script
```

Artinya setiap Minggu pukul 03:00.

### 8.2 Daily Maintenance

```bash
0 2 * * * /path/to/maintenance-script
```

Artinya setiap hari pukul 02:00.

### 8.3 Periodic Jobs on Offline Systems

Anacron dapat digunakan untuk task harian atau mingguan yang harus tetap dijalankan meskipun jadwal awal terlewat karena sistem mati.

### 8.4 One-Time Administrative Tasks

At dapat digunakan untuk menjalankan command satu kali pada waktu tertentu.

Contoh:

```bash
at now + 30 minutes
```

## 9. Screenshot Documentation Guide

Ambil screenshot setelah setiap task berhasil diverifikasi.

| Screenshot | Task | Bagian yang Harus Ditampilkan |
|---|---|---|
| 01-scheduling-environment.png | Task 1 | User, hostname, date, dan tools |
| 02-system-crontab.png | Task 2 | Isi `/etc/crontab` |
| 03-cron-fields.png | Task 3 | Analisis lima time fields |
| 04-cron-special-characters.png | Task 4 | Contoh special characters |
| 05-executable-path.png | Task 5 | Output `which touch` |
| 06-personal-crontab.png | Task 6 | Cron entry dan file hasil eksekusi |
| 07-daily-weekly-jobs.png | Task 7 | Daily dan weekly entries |
| 08-user-crontabs.png | Task 8 | Hasil pemeriksaan crontab |
| 09-cron-directories.png | Task 9 | Direktori cron special |
| 10-anacron-config.png | Task 10 | Isi `/etc/anacrontab` |
| 11-anacron-validation.png | Task 11 | Hasil `anacron -T` |
| 12-at-installation.png | Task 12 | Ketersediaan At |
| 13-at-execution.png | Task 13 | At job dan file hasil |
| 14-at-job-inspection.png | Task 14 | Output `atq` dan `at -c` |
| 15-at-job-removal.png | Task 15 | Hasil `atrm` dan `atq` |
| 16-negative-testing.png | Task 16 | Hasil negative tests |

**Screenshot Safety**

- Jangan menampilkan credentials.
- Jangan menampilkan informasi sensitif.
- Jangan menampilkan konfigurasi user lain tanpa izin.
- Pastikan output terminal terbaca.
- Sensor informasi yang tidak boleh dipublikasikan.

## 10. Cleanup

Setelah menyelesaikan lab, lakukan cleanup agar tidak ada scheduled jobs yang tertinggal.

### A. Periksa Personal Crontab

```bash
crontab -l
```

Hapus hanya entry yang dibuat khusus untuk lab menggunakan:

```bash
crontab -e
```

Jangan menggunakan `crontab -r` karena command tersebut menghapus seluruh personal crontab.

### B. Hapus File Pengujian

```bash
rm -f ~/scheduling-lab/cron-minute-test
rm -f ~/scheduling-lab/daily-test
rm -f ~/scheduling-lab/weekly-test
rm -f ~/scheduling-lab/at-test
rm -f ~/scheduling-lab/hourly-test
```

### C. Periksa At Jobs

```bash
atq
```

Hapus hanya job yang dibuat untuk lab:

```bash
atrm JOB_ID
```

### D. Periksa Anacron

Jika membuat backup:

```bash
ls -l /tmp/anacrontab.lab.backup
```

Jangan mengubah atau menghapus konfigurasi asli jika tidak ada perubahan yang dilakukan.

### E. Hapus Direktori Lab Jika Sudah Tidak Dibutuhkan

```bash
rm -rf ~/scheduling-lab
```

Pastikan direktori tersebut hanya berisi file pengujian lab sebelum menghapusnya.

## 11. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa perbedaan Cron, Anacron, dan At?
2. Apa saja lima field pada Cron expression?
3. Apa fungsi `*`, `,`, `-`, dan `/`?
4. Apa perbedaan system-wide crontab dan personal crontab?
5. Mengapa Cron membutuhkan absolute path?
6. Apa fungsi `crontab -e` dan `crontab -l`?
7. Apa risiko menggunakan `crontab -r`?
8. Apa fungsi direktori `/etc/cron.hourly`?
9. Mengapa Anacron dibutuhkan pada sistem yang tidak selalu menyala?
10. Apa saja empat fields dalam `/etc/anacrontab`?
11. Apa fungsi `anacron -T`?
12. Mengapa At digunakan untuk one-time tasks?
13. Apa fungsi `atq`?
14. Apa fungsi `at -c`?
15. Apa fungsi `atrm`?

## 12. Lab Completion Checklist

- [ ] Task 1 — Inspect Linux Scheduling Environment
- [ ] Task 2 — Inspect System-Wide Crontab
- [ ] Task 3 — Understand Cron Expression Fields
- [ ] Task 4 — Practice Cron Special Characters
- [ ] Task 5 — Locate Executable Paths for Cron
- [ ] Task 6 — Create and Manage Personal Crontab
- [ ] Task 7 — Schedule Daily and Weekly Cron Jobs
- [ ] Task 8 — Inspect and Manage User Crontabs
- [ ] Task 9 — Understand Cron Special Directories
- [ ] Task 10 — Inspect Anacron Installation and Configuration
- [ ] Task 11 — Create and Validate Anacron Jobs
- [ ] Task 12 — Install and Inspect At Utility
- [ ] Task 13 — Schedule One-Time Jobs Using At
- [ ] Task 14 — Inspect Scheduled At Jobs
- [ ] Task 15 — Remove Scheduled At Jobs
- [ ] Task 16 — Negative Test and Troubleshooting
- [ ] Cleanup completed
- [ ] Screenshots captured
- [ ] Reflection questions answered

## 13. Lab Status

| Item | Status |
|---|---|
| Theory | Completed |
| Hands-on Lab | Not Started |
| Task Verification | Pending |
| Screenshot Documentation | Pending |
| GitHub README | Pending |

## 14. Source Notes

Materi utama lab mengacu pada KodeKloud Documentation dan Video Transcript untuk lesson **Schedule Tasks to Run at a Set Date and Time**.

Praktik mencakup Cron, Anacron, dan At sesuai urutan materi.

Contoh output merupakan ilustrasi. Hasil aktual dapat berbeda berdasarkan distribusi Linux, konfigurasi scheduling services, privilege, dan environment KodeKloud Playground.
