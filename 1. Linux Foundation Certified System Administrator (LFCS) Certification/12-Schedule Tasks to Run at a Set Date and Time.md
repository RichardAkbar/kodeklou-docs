
# Theory: Schedule Tasks to Run at a Set Date and Time

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux System Administration  
> **Level:** Beginner – Intermediate  
> **Topic:** Schedule Tasks to Run at a Set Date and Time  
> **Source:** KodeKloud Documentation & Video Transcript  
> **Status:** Theory

---

## 1. TL;DR

Linux menyediakan beberapa utilities untuk menjalankan task secara otomatis pada waktu tertentu.

Terdapat tiga tools utama:

| Utility | Fungsi Utama |
|---|---|
| Cron | Menjalankan task secara berulang pada interval atau waktu tertentu |
| Anacron | Menjalankan task periodik yang mungkin terlewat ketika sistem mati |
| At | Menjadwalkan task yang hanya dijalankan satu kali |

Contoh penggunaan dalam server:

- Menjalankan database backup setiap hari Minggu pukul 03:00.
- Menjalankan maintenance script setiap hari.
- Menjalankan task mingguan pada sistem yang tidak selalu menyala.
- Menjadwalkan command untuk dijalankan 30 menit kemudian.

Pemilihan utility bergantung pada kebutuhan scheduling dan kondisi sistem.

## 2. Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Memahami fungsi task scheduling di Linux.
- Memahami perbedaan Cron, Anacron, dan At.
- Memahami struktur Cron expression.
- Mengidentifikasi lima time fields pada Cron.
- Memahami special characters pada Cron.
- Membuat dan mengelola personal crontab.
- Memeriksa system-wide crontab.
- Mengelola cron jobs milik user lain.
- Menggunakan direktori `/etc/cron.hourly`, `/etc/cron.daily`, `/etc/cron.weekly`, dan `/etc/cron.monthly`.
- Memahami konfigurasi Anacron.
- Memvalidasi konfigurasi menggunakan `anacron -T`.
- Menjadwalkan one-time job menggunakan `at`.
- Melihat dan menghapus scheduled jobs menggunakan `atq` dan `atrm`.

## 3. Prasyarat

Sebelum mempelajari materi ini, sebaiknya memahami:

- Linux command line.
- Linux filesystem.
- Linux users dan permissions.
- Basic shell commands.
- Absolute file paths.
- Basic shell scripting.

### Tools yang Digunakan

| Tool | Kegunaan |
|---|---|
| `cron` | Menjalankan recurring scheduled tasks |
| `crontab` | Mengelola personal crontab |
| `anacron` | Menjalankan periodic tasks yang terlewat |
| `at` | Menjadwalkan one-time tasks |
| `atq` | Melihat daftar scheduled at jobs |
| `atrm` | Menghapus scheduled at jobs |
| `which` | Menemukan lokasi executable |
| `touch` | Membuat file untuk menguji scheduled jobs |
| `cat` | Membaca file konfigurasi |
| `man` | Membaca manual Linux |

---

## 4. Konsep Inti

### 4.1 Understanding Linux Task Scheduling

[Dokumentasi]

Linux menyediakan utilities untuk menjadwalkan task agar dapat berjalan secara otomatis pada waktu tertentu.

Contoh kebutuhan di server adalah menjalankan database backup setiap hari Minggu pukul 03:00.

Task scheduling membantu administrator menjalankan pekerjaan secara konsisten tanpa harus menjalankannya secara manual.

[Transcript]

Terdapat tiga cara utama untuk menjadwalkan task:

1. Cron Utility.
2. Anacron.
3. At Utility.

Ketiganya memiliki tujuan yang berbeda.

**Production Relevance**

Dalam pekerjaan Linux System Administrator, task scheduling dapat digunakan untuk:

- Database backup.
- Maintenance scripts.
- Automated file creation.
- Periodic system operations.
- One-time administrative tasks.

### 4.2 Understanding Cron Utility

[Dokumentasi]

Cron paling sesuai untuk task yang harus dijalankan secara berulang pada interval tertentu.

Contohnya:

- Setiap beberapa menit.
- Setiap jam.
- Pada jam tertentu.
- Pada hari tertentu.
- Setiap bulan.

Cron menggunakan time fields untuk menentukan kapan sebuah command harus dijalankan.

**Contoh:**

```bash
35 6 * * * /usr/bin/touch test_passed
```

Artinya command dijalankan setiap hari pada pukul 06:35.

[Transcript]

Cron dapat menjalankan command maupun shell scripts secara otomatis.

### 4.3 Cron Expression Structure

[Dokumentasi]

Cron expression terdiri dari lima time-and-date fields yang diikuti oleh command.

Strukturnya:

```text
* * * * * command
| | | | |
| | | | +----- Day of week
| | | +------- Month
| | +--------- Day of month
| +----------- Hour
+------------- Minute
```

Lima field Cron:

| Field | Range | Keterangan |
|---|---|---|
| Minute | 0–59 | Menentukan menit |
| Hour | 0–23 | Menentukan jam |
| Day of Month | 1–31 | Menentukan tanggal |
| Month | 1–12 | Menentukan bulan |
| Day of Week | 0–6 | Menentukan hari |

Day of Week menggunakan angka 0 untuk Sunday. Dokumentasi juga menerima 7 sebagai alternatif Sunday.

**Contoh:**

```bash
35 6 * * * /usr/bin/touch test_passed
```

Penjelasan:

- `35` = menit ke-35.
- `6` = pukul 06.
- `*` = setiap tanggal.
- `*` = setiap bulan.
- `*` = setiap hari dalam seminggu.

### 4.4 Cron Special Characters

[Dokumentasi]

Cron menyediakan special characters untuk menentukan jadwal secara fleksibel.

Terdapat empat karakter utama:

| Character | Fungsi |
|---|---|
| `*` | Setiap kemungkinan nilai |
| `,` | Memilih beberapa nilai |
| `-` | Menentukan range |
| `/` | Menentukan step atau interval |

#### A. Asterisk (*)

Digunakan untuk mencocokkan semua nilai yang memungkinkan pada field tersebut.

Contoh:

```bash
* * * * * command
```

Artinya command dijadwalkan setiap menit.

Jika digunakan pada field hour:

```bash
0 * * * * command
```

Artinya dijalankan setiap jam ketika menit menunjukkan 00.

#### B. Comma (,)

Digunakan untuk menentukan beberapa nilai.

Contoh:

```bash
15,45 * * * * command
```

Artinya command dijalankan pada menit ke-15 dan ke-45 setiap jam.

#### C. Dash (-)

Digunakan untuk menentukan range.

Contoh:

```bash
0 2-4 * * * command
```

Artinya command dijalankan pada pukul 02:00, 03:00, dan 04:00 setiap hari.

#### D. Slash (/)

Digunakan untuk menentukan interval atau step.

Contoh:

```bash
0 */4 * * * command
```

Artinya command dijalankan setiap empat jam, dimulai dari pukul 00:00.

Range dan step juga dapat digabungkan:

```bash
0 0-8/4 * * * command
```

Artinya command dijalankan pada pukul 00:00, 04:00, dan 08:00.

### 4.5 Understanding System-Wide Crontab

[Dokumentasi]

System-wide crontab berada di:

```bash
/etc/crontab
```

Untuk membaca konfigurasi:

```bash
cat /etc/crontab
```

Contoh isi:

```bash
SHELL=/bin/sh

# Example of job definition:
# minute hour day-of-month month day-of-week user command

35 6 * * * root /bin/some_command --some_options
```

Berbeda dengan personal crontab, system-wide crontab memiliki username field.

Struktur system-wide crontab:

```text
minute hour day-of-month month day-of-week username command
```

[Transcript]

Cron akan menjalankan command seolah-olah command tersebut dijalankan oleh user yang ditentukan pada username field.

**Important Notes**

Dokumentasi menyarankan penggunaan personal crontab untuk menambahkan cron jobs karena package updates dalam kondisi tertentu dapat menimpa perubahan pada `/etc/crontab`.

Namun, ketika melakukan pemeriksaan server, administrator tetap perlu memeriksa system-wide crontab terlebih dahulu.

### 4.6 Understanding Personal Crontab

[Dokumentasi]

Personal crontab digunakan untuk mengelola scheduled jobs milik user yang sedang login.

Untuk mengedit personal crontab:

```bash
crontab -e
```

Command tersebut membuka editor untuk mengubah cron table milik current user.

Contoh entry:

```bash
35 6 * * * /usr/bin/touch test_path
```

Command tersebut akan membuat file `test_path` setiap hari pukul 06:35.

[Transcript]

Pada personal crontab, username tidak perlu ditulis karena Cron sudah mengetahui pemilik crontab tersebut.

Command akan dijalankan menggunakan privilege user pemilik crontab.

**Important Notes**

Gunakan full path untuk command yang dijalankan melalui cron.

Contoh:

```bash
which touch
```

Output:

```text
/usr/bin/touch
```

Kemudian gunakan:

```bash
35 6 * * * /usr/bin/touch test_path
```

### 4.7 Practical Cron Scheduling Examples

[Dokumentasi]

Berikut beberapa contoh cron expressions.

**Setiap hari pukul 06:35**

```bash
35 6 * * * /usr/bin/touch test_passed
```

**Setiap Minggu pukul 03:00**

```bash
0 3 * * 0 /usr/bin/touch test_passed
```

Alternatif menggunakan 7 untuk Sunday:

```bash
0 3 * * 7 /usr/bin/touch test_passed
```

**Setiap tanggal 15 pukul 03:00**

```bash
0 3 15 * * /usr/bin/touch test_passed
```

**Setiap hari pukul 03:00**

```bash
0 3 * * * /usr/bin/touch test_passed
```

**Setiap jam pada menit 00**

```bash
0 * * * * /usr/bin/touch test_passed
```

[Dokumentasi]

Untuk membantu menguji cron expressions, materi merekomendasikan:

http://www.crontab.guru

### 4.8 Listing Current Cron Jobs

[Dokumentasi]

Untuk melihat cron jobs milik current user:

```bash
crontab -l
```

Contoh output:

```text
35 6 * * * /usr/bin/touch aaron_test
```

Untuk melihat cron jobs milik root:

```bash
sudo crontab -l
```

Untuk melihat crontab milik user lain:

```bash
sudo crontab -l -u jane
```

[Transcript]

Administrator perlu memeriksa cron jobs yang dimiliki user berbeda ketika melakukan investigasi atau maintenance server.

### 4.9 Editing Other Users' Cron Jobs

[Dokumentasi]

Root user dapat mengedit crontab milik user lain menggunakan option `-u`.

Contoh:

```bash
sudo crontab -e -u jane
```

Command tersebut membuka crontab milik user Jane.

[Transcript]

Alternatif lainnya adalah login langsung sebagai user tersebut dan menjalankan perintah crontab biasa.

Namun, untuk mengelola crontab user lain, dibutuhkan privilege root.

### 4.10 Removing Cron Jobs

[Dokumentasi]

Untuk menghapus seluruh cron jobs milik current user:

```bash
crontab -r
```

Untuk menghapus seluruh cron jobs milik user lain:

```bash
sudo crontab -r -u jane
```

**Important Warning**

Option `-r` menghapus seluruh crontab milik user yang ditentukan.

Gunakan dengan hati-hati karena command ini bukan sekadar menghapus satu entry.

Sebelum menghapus, periksa terlebih dahulu:

```bash
crontab -l
```

### 4.11 Using Cron Special Directories

[Dokumentasi]

Selain menggunakan crontab, Linux menyediakan direktori khusus untuk scheduled scripts.

Direktori tersebut adalah:

| Directory | Scheduling |
|---|---|
| `/etc/cron.hourly` | Setiap jam |
| `/etc/cron.daily` | Setiap hari |
| `/etc/cron.weekly` | Setiap minggu |
| `/etc/cron.monthly` | Setiap bulan |

Contoh menambahkan shell script ke cron.hourly:

```bash
touch shellscript
sudo cp shellscript /etc/cron.hourly/
```

Script harus memiliki permission readable dan executable agar dapat dijalankan.

Untuk menghapus scheduled script, hapus file dari direktori tersebut.

[Transcript]

Script yang digunakan pada direktori khusus ini mengikuti format nama tanpa ekstensi seperti `.sh`, sebagaimana dijelaskan dalam materi.

**Important Notes**

- Penempatan script membutuhkan root privilege.
- Script harus readable dan executable.
- Direktori tersebut digunakan untuk mengelompokkan periodic jobs berdasarkan intervalnya.

### 4.12 Understanding Anacron

[Dokumentasi]

Anacron digunakan untuk task periodik yang berjalan berdasarkan hari, seperti:

- Daily.
- Every few days.
- Weekly.
- Monthly.

Anacron dirancang untuk sistem yang tidak selalu menyala.

Jika sebuah scheduled task terlewat karena komputer dalam keadaan mati, Anacron dapat menjalankannya ketika sistem tersedia kembali.

[Transcript]

Perbedaan penting antara Cron dan Anacron adalah kemampuan menangani task yang terlewat ketika sistem tidak menyala.

Contoh:

Sebuah komputer dijadwalkan menjalankan task setiap hari pukul 12:00.

Jika komputer baru dinyalakan pukul 12:01, Cron dapat melewatkan jadwal tersebut untuk hari itu.

Anacron akan memeriksa apakah task hari tersebut sudah dijalankan. Jika belum, Anacron akan menjalankannya ketika sistem tersedia.

**Important Limitation**

Menurut materi, Anacron tidak dapat menjadwalkan task setiap beberapa menit atau jam.

Interval terkecil yang digunakan adalah satu hari.

### 4.13 Installing Anacron

[Dokumentasi]

Pada beberapa sistem Ubuntu, Anacron mungkin belum terpasang secara default.

Untuk menginstalnya:

```bash
sudo apt install anacron
```

Periksa ketersediaan command:

```bash
which anacron
```

### 4.14 Understanding Anacron Configuration

[Dokumentasi]

Konfigurasi Anacron berada di:

```bash
/etc/anacrontab
```

Untuk membaca konfigurasi:

```bash
sudo cat /etc/anacrontab
```

Contoh isi:

```bash
1       5       cron.daily      run-parts --report /etc/cron.daily
7       10      cron.weekly     run-parts --report /etc/cron.weekly
@monthly 15      cron.monthly    run-parts --report /etc/cron.monthly
```

Anacrontab menggunakan empat fields.

| Field | Description |
|---|---|
| Period | Interval dalam hari |
| Delay | Waktu tunggu dalam menit setelah system startup |
| Job Identifier | Nama unik job |
| Command | Command yang dijalankan |

Struktur:

```text
period delay job-identifier command
```

### 4.15 Anacron Scheduling Examples

[Dokumentasi]

Contoh menjalankan task setiap tiga hari dengan delay sepuluh menit:

```bash
3 10 test_job /usr/bin/touch /root/anacron_created_this
```

Penjelasan:

- `3` = task berjalan setiap tiga hari.
- `10` = delay sepuluh menit setelah startup.
- `test_job` = job identifier.
- Command = membuat file menggunakan touch.

Contoh task mingguan:

```bash
7 10 test_job /usr/bin/touch /root/anacron_created_this
```

Contoh task bulanan:

```bash
@monthly 10 test_job /usr/bin/touch /root/anacron_created_this
```

### 4.16 Validating Anacron Configuration

[Dokumentasi]

Setelah mengedit `/etc/anacrontab`, konfigurasi dapat diperiksa menggunakan:

```bash
anacron -T
```

Option `-T` digunakan untuk menguji syntax konfigurasi Anacron.

Jika terdapat kesalahan, Anacron dapat menampilkan pesan error.

Contoh:

```text
anacron: /etc/anacrontab: Unknown named period on line 13, skipping
```

Jika konfigurasi benar, tidak ada pesan error yang ditampilkan.

Untuk membaca manual Anacron:

```bash
man 5 anacrontab
```

### 4.17 Understanding At Utility

[Dokumentasi]

At digunakan untuk menjadwalkan task yang hanya perlu dijalankan satu kali.

Berbeda dengan Cron dan Anacron yang digunakan untuk recurring tasks, At berfokus pada one-time scheduling.

Contoh kebutuhan:

- Menjalankan command 30 menit kemudian.
- Menjalankan command tiga jam kemudian.
- Menjalankan command pada tanggal tertentu.
- Menjalankan command pada jam tertentu.

[Transcript]

Dengan At, administrator menentukan waktu eksekusi, kemudian memasukkan command yang ingin dijalankan.

### 4.18 Installing At

[Dokumentasi]

Pada beberapa sistem Ubuntu, At mungkin belum terpasang secara default.

Untuk menginstalnya:

```bash
sudo apt install at
```

Periksa ketersediaan:

```bash
which at
```

### 4.19 Scheduling One-Time Jobs Using at

[Dokumentasi]

Untuk menjadwalkan command pukul 15:00:

```bash
at '15:00'
```

Setelah command tersebut dijalankan, terminal akan masuk ke at prompt.

Contoh:

```text
at> /usr/bin/touch file_created_by_at
at> <CTRL-D>
```

Tekan `Ctrl + D` untuk menyimpan scheduled job.

[Transcript]

Setelah menentukan waktu, kita dapat memasukkan satu atau beberapa command.

Setiap command ditulis pada baris tersendiri.

Setelah semua command dimasukkan, tekan `Ctrl + D` pada baris kosong untuk menyelesaikan job.

### 4.20 At Scheduling Time Formats

[Dokumentasi]

At mendukung beberapa format waktu dan tanggal.

Contoh tanggal tertentu:

```bash
at 'August 20 2024'
```

Contoh tanggal dan waktu:

```bash
at '2:30 August 20 2024'
```

Contoh relative time:

```bash
at 'now + 30 minutes'
```

```bash
at 'now + 3 hours'
```

```bash
at 'now + 3 days'
```

```bash
at 'now + 3 weeks'
```

```bash
at 'now + 3 months'
```

[Transcript]

Format waktu relatif harus ditulis menggunakan single quotes agar diproses sebagai satu time specification.

### 4.21 Listing Scheduled At Jobs

[Dokumentasi]

Untuk melihat scheduled jobs yang dibuat menggunakan At:

```bash
atq
```

Contoh output:

```text
1 Wed Mar  6 15:00:00 2024 a aaron
```

Informasi penting:

- Angka pertama merupakan job ID.
- Informasi berikutnya menunjukkan jadwal.
- Informasi lainnya menunjukkan queue dan pemilik job.

Job ID diperlukan untuk melihat atau menghapus scheduled job.

### 4.22 Inspecting At Job Contents

[Dokumentasi]

Untuk melihat isi scheduled job, gunakan option `-c` dan job ID.

Contoh:

```bash
at -c 1
```

Command tersebut menampilkan isi job dengan ID 1.

Output dapat berisi informasi tambahan mengenai environment dan command yang dijadwalkan.

### 4.23 Removing Scheduled At Jobs

[Dokumentasi]

Untuk menghapus scheduled job, gunakan `atrm` diikuti job ID.

Contoh:

```bash
atrm 1
```

Command tersebut menghapus scheduled job dengan ID 1.

**Important Notes**

Sebelum menghapus job, periksa daftar job terlebih dahulu:

```bash
atq
```

Pastikan job ID yang digunakan sudah benar.

---

## 5. Comparison: Cron vs Anacron vs At

Ketiga utilities memiliki fungsi dan karakteristik berbeda.

| Feature | Cron | Anacron | At |
|---|---|---|---|
| Scheduling type | Repeating | Periodic | One-time |
| Interval | Menit, jam, hari, bulan | Minimal satu hari | Waktu tertentu |
| Missed job handling | Dapat terlewat ketika sistem mati | Menjalankan task yang terlewat | One-time scheduled job |
| Configuration | Crontab | `/etc/anacrontab` | At queue |
| Main command | `crontab` | `anacron` | `at` |
| List jobs | `crontab -l` | Configuration file | `atq` |
| Remove job | `crontab -r` untuk seluruh table | Mengubah konfigurasi | `atrm JOB_ID` |

### Kapan Menggunakan Cron?

Gunakan Cron ketika:

- Task harus berjalan pada waktu tertentu.
- Task harus dijalankan beberapa kali sehari.
- Task membutuhkan interval menit atau jam.
- Server aktif secara konsisten pada jadwal yang ditentukan.

### Kapan Menggunakan Anacron?

Gunakan Anacron ketika:

- Task dijalankan harian atau lebih jarang.
- Sistem tidak selalu menyala.
- Task yang terlewat perlu dijalankan ketika sistem tersedia.

### Kapan Menggunakan At?

Gunakan At ketika:

- Task hanya perlu dijalankan satu kali.
- Command perlu dijalankan pada waktu tertentu.
- Task dijadwalkan berdasarkan relative time.

---

## 6. Scheduling Workflow

Berikut workflow sederhana untuk menentukan scheduling utility.

```text
Start
  |
  v
Apakah task berulang?
  |
  +---- No ----> Gunakan At
  |
  +---- Yes
          |
          v
  Apakah interval kurang dari satu hari?
          |
          +---- Yes ----> Gunakan Cron
          |
          +---- No
                  |
                  v
       Apakah task harus tetap berjalan
       ketika jadwal terlewat karena
       sistem mati?
                  |
                  +---- Yes ----> Anacron
                  |
                  +---- No -----> Cron
```

## 7. Command Cheat Sheet

### Cron

| Command | Function |
|---|---|
| `cat /etc/crontab` | Membaca system-wide crontab |
| `crontab -e` | Mengedit personal crontab |
| `crontab -l` | Melihat personal cron jobs |
| `sudo crontab -l` | Melihat root crontab |
| `sudo crontab -e -u jane` | Mengedit crontab user lain |
| `crontab -r` | Menghapus seluruh personal crontab |
| `which touch` | Mencari lokasi executable |
| `sudo cp shellscript /etc/cron.hourly/` | Menambahkan script ke cron.hourly |

### Anacron

| Command | Function |
|---|---|
| `sudo apt install anacron` | Menginstal Anacron |
| `sudo cat /etc/anacrontab` | Membaca konfigurasi Anacron |
| `sudo vim /etc/anacrontab` | Mengedit konfigurasi |
| `anacron -T` | Memvalidasi konfigurasi |
| `man 5 anacrontab` | Membaca manual Anacrontab |

### At

| Command | Function |
|---|---|
| `sudo apt install at` | Menginstal At |
| `at '15:00'` | Menjadwalkan one-time job |
| `at 'now + 30 minutes'` | Menjadwalkan job 30 menit kemudian |
| `atq` | Melihat scheduled jobs |
| `at -c 1` | Melihat isi job ID 1 |
| `atrm 1` | Menghapus job ID 1 |

---

## 8. Practical DevOps / SRE Relevance

### 8.1 Automated Database Backup

Cron dapat digunakan untuk menjalankan backup database setiap Minggu pukul 03:00.

Contoh cron expression:

```bash
0 3 * * 0 /path/to/backup-script
```

### 8.2 Daily Maintenance

Cron dapat digunakan untuk menjalankan maintenance script setiap hari.

Contoh:

```bash
0 2 * * * /path/to/maintenance-script
```

### 8.3 Periodic Jobs on Systems That May Be Offline

Anacron dapat membantu menjalankan pekerjaan periodik yang terlewat ketika sistem tidak menyala.

Contoh:

```bash
7 10 weekly_job /path/to/weekly-script
```

### 8.4 One-Time Administrative Task

At dapat digunakan untuk menjadwalkan satu kali eksekusi command.

Contoh:

```bash
at 'now + 30 minutes'
```

Kemudian masukkan command yang ingin dijalankan.

### 8.5 Scheduled Shell Scripts

Administrator dapat menempatkan script ke direktori khusus seperti:

```text
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

Hal ini membantu mengelompokkan scheduled scripts berdasarkan intervalnya.

---

## 9. Troubleshooting Notes

| Problem | Possible Cause | Solution |
|---|---|---|
| Cron job tidak berjalan | Cron expression salah | Periksa lima time fields |
| Command tidak ditemukan | PATH tidak sesuai | Gunakan absolute path |
| Cron job tidak memiliki username | Salah menempatkan entry | Periksa apakah menggunakan personal atau system-wide crontab |
| Tidak dapat mengedit crontab user lain | Tidak memiliki root privilege | Gunakan sudo jika diizinkan |
| Cron job terlewat ketika sistem mati | Cron tidak menjalankan missed jobs secara otomatis | Pertimbangkan Anacron |
| Anacron tidak tersedia | Package belum terpasang | Periksa package dan environment |
| Anacron configuration error | Syntax tidak sesuai | Jalankan `anacron -T` |
| At command tidak tersedia | Package belum terpasang | Periksa instalasi At |
| At job tidak terlihat | Tidak ada scheduled job | Periksa menggunakan `atq` |
| Salah menghapus scheduled job | Job ID tidak diperiksa | Periksa `atq` sebelum menjalankan `atrm` |

---

## 10. Glossary

| Term | Definition |
|---|---|
| Task Scheduling | Menjadwalkan command agar berjalan pada waktu tertentu |
| Cron | Utility untuk recurring scheduled tasks |
| Cron Job | Task yang dijadwalkan menggunakan Cron |
| Crontab | Tabel konfigurasi cron jobs |
| Cron Expression | Lima time fields untuk menentukan jadwal |
| System-Wide Crontab | Crontab yang berlaku untuk sistem |
| Personal Crontab | Crontab milik user tertentu |
| Anacron | Utility untuk menjalankan periodic jobs yang mungkin terlewat |
| Anacrontab | File konfigurasi Anacron |
| At | Utility untuk one-time scheduled jobs |
| At Job | Task yang dijadwalkan menggunakan At |
| Job ID | Identitas scheduled job |
| Absolute Path | Lokasi lengkap executable atau file |
| Period | Interval task pada konfigurasi Anacron |
| Delay | Waktu tunggu sebelum task dijalankan |
| Special Characters | Karakter khusus pada Cron expression |

---

## 11. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa fungsi Linux task scheduling?
2. Apa perbedaan Cron, Anacron, dan At?
3. Apa fungsi Cron utility?
4. Apa saja lima time fields pada Cron?
5. Apa arti karakter `*` pada Cron?
6. Apa fungsi comma `,`?
7. Apa fungsi dash `-`?
8. Apa fungsi slash `/`?
9. Apa perbedaan system-wide crontab dan personal crontab?
10. Mengapa personal crontab tidak membutuhkan username field?
11. Apa fungsi `crontab -e`?
12. Apa fungsi `crontab -l`?
13. Apa risiko menggunakan `crontab -r`?
14. Apa fungsi direktori `/etc/cron.hourly`?
15. Mengapa Anacron diperlukan?
16. Apa saja empat fields pada anacrontab?
17. Apa fungsi `anacron -T`?
18. Mengapa Anacron tidak cocok untuk task setiap beberapa menit?
19. Apa fungsi At utility?
20. Apa fungsi `atq`?
21. Apa fungsi `at -c`?
22. Apa fungsi `atrm`?

---

## 12. Yang Saya Pelajari

Setelah menyelesaikan materi ini, saya memahami bahwa:

- Linux menyediakan beberapa utilities untuk task scheduling.
- Cron digunakan untuk menjalankan recurring jobs.
- Cron expression memiliki lima time fields.
- Special characters membantu menentukan jadwal secara fleksibel.
- Personal crontab dikelola menggunakan command `crontab`.
- System-wide crontab berada di `/etc/crontab`.
- Cron menyediakan direktori khusus untuk hourly, daily, weekly, dan monthly scripts.
- Anacron membantu menjalankan periodic tasks yang terlewat ketika sistem mati.
- Anacron menggunakan empat fields pada `/etc/anacrontab`.
- `anacron -T` digunakan untuk memeriksa konfigurasi.
- At digunakan untuk menjadwalkan one-time jobs.
- `atq` digunakan untuk melihat scheduled jobs.
- `atrm` digunakan untuk menghapus scheduled jobs berdasarkan job ID.

---

## 13. Checklist Pembelajaran

- [ ] Memahami Linux task scheduling.
- [ ] Memahami Cron utility.
- [ ] Memahami Anacron.
- [ ] Memahami At utility.
- [ ] Memahami Cron expression.
- [ ] Memahami lima time fields.
- [ ] Memahami special characters.
- [ ] Membaca `/etc/crontab`.
- [ ] Memahami personal crontab.
- [ ] Menggunakan `crontab -e`.
- [ ] Menggunakan `crontab -l`.
- [ ] Memahami pengelolaan crontab user lain.
- [ ] Memahami cron special directories.
- [ ] Memahami Anacron configuration.
- [ ] Menggunakan `anacron -T`.
- [ ] Memahami one-time scheduling dengan At.
- [ ] Menggunakan `atq`.
- [ ] Menggunakan `at -c`.
- [ ] Menggunakan `atrm`.

---

## 14. Hands-on Lab

**Status:** Not Started

Setelah menyelesaikan pembelajaran Theory, kita akan melanjutkan ke Hands-on Lab.

Rencana task:

1. Inspect Linux Scheduling Environment.
2. Inspect System-Wide Crontab.
3. Understand Cron Expression Fields.
4. Practice Cron Special Characters.
5. Locate Executable Paths for Cron.
6. Create and Manage Personal Crontab.
7. Schedule Daily and Weekly Cron Jobs.
8. Inspect and Manage User Crontabs.
9. Understand Cron Special Directories.
10. Inspect Anacron Installation and Configuration.
11. Create and Validate Anacron Jobs.
12. Install and Inspect At Utility.
13. Schedule One-Time Jobs Using At.
14. Inspect Scheduled At Jobs Using atq and at -c.
15. Remove Scheduled At Jobs Using atrm.
16. Negative Test and Troubleshooting.

---

## 15. Referensi

- KodeKloud Documentation: Schedule Tasks to Run at a Set Date and Time.
- KodeKloud Video Transcript: Schedule Tasks to Run at a Set Date and Time.
- Linux manual pages:
  - `man crontab`
  - `man 5 crontab`
  - `man anacron`
  - `man 5 anacrontab`
  - `man at`
  - `man atrm`

Additional reference:

- https://crontab.guru

## 16. Source Notes

Materi utama berasal dari KodeKloud Documentation dan Video Transcript untuk lesson **Schedule Tasks to Run at a Set Date and Time**.

Penjelasan Cron, Anacron, dan At mengikuti pembagian serta contoh yang terdapat dalam sumber.

Contoh command dan cron expressions disusun berdasarkan materi. Hasil aktual dapat berbeda sesuai konfigurasi sistem dan environment Linux yang digunakan.
