# Theory: Diagnose and Manage Processes

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Process Management  
> **Level:** Beginner  
> **Topic:** Diagnose and Manage Processes  
> **Source:** KodeKloud Documentation & Video Transcript  
> **Status:** Theory

---

## 1. TL;DR

Process adalah program yang sedang dieksekusi oleh sistem operasi Linux. Setiap command yang dijalankan akan membuat process, baik process yang berlangsung singkat maupun process yang berjalan terus-menerus sebagai service.

Dalam materi ini, kita mempelajari cara memeriksa, memonitor, mengatur prioritas, menghentikan, dan mengelola process di Linux.

Command utama:

| Command | Fungsi |
|---|---|
| `ps` | Melihat process yang sedang berjalan |
| `top` | Monitoring process secara real-time |
| `pgrep` | Mencari process berdasarkan nama |
| `nice` | Menentukan prioritas process saat dijalankan |
| `renice` | Mengubah prioritas process yang sedang berjalan |
| `kill` | Mengirim signal ke process berdasarkan PID |
| `pkill` | Mengirim signal berdasarkan nama process |
| `jobs` | Melihat background dan suspended jobs |
| `fg` | Membawa process ke foreground |
| `bg` | Melanjutkan process di background |
| `lsof` | Melihat file atau direktori yang digunakan process |

## 2. Tujuan Pembelajaran

Setelah menyelesaikan materi ini, saya diharapkan mampu:

1. Memahami konsep process dalam Linux.
2. Melihat daftar process menggunakan `ps`.
3. Menganalisis penggunaan CPU dan memory.
4. Melakukan monitoring process menggunakan `top`.
5. Mencari process berdasarkan PID dan nama.
6. Memahami niceness dan process priority.
7. Mengubah prioritas process menggunakan `nice` dan `renice`.
8. Memahami Linux signals.
9. Menghentikan process menggunakan `kill` dan `pkill`.
10. Mengelola foreground dan background processes.
11. Menggunakan `jobs`, `fg`, dan `bg`.
12. Memeriksa file yang sedang digunakan process menggunakan `lsof`.

## 3. Prasyarat

Sebelum mempelajari materi ini, saya perlu memahami:

- Dasar Linux command line.
- Cara menjalankan command di terminal.
- Dasar user dan permission Linux.
- Penggunaan `sudo`.
- Dasar Linux system administration.

### Tools

| Tools | Fungsi |
|---|---|
| Linux Terminal | Menjalankan command |
| `ps` | Process inspection |
| `top` | Real-time monitoring |
| `nice` / `renice` | Process priority management |
| `kill` / `pkill` | Process signaling |
| `lsof` | Open file inspection |
| `sudo` | Menjalankan perintah dengan elevated privileges |

## 4. Konsep Inti

### 4.1 Understanding Linux Processes

[Dokumentasi] Setiap program yang dijalankan di Linux akan menjadi sebuah process.

Process berjalan sampai pekerjaannya selesai atau dihentikan secara manual.

Contoh process:

**Short-lived process**

Command seperti:

```bash
ls
```

Process dibuat untuk menampilkan isi direktori. Setelah selesai, process akan berhenti.

**Long-running process**

Contohnya SSH daemon:

```text
sshd
```

Process ini berjalan terus-menerus untuk menyediakan layanan SSH.

Perbedaan:

| Process Type | Karakteristik | Contoh |
|---|---|---|
| Short-lived | Berjalan sebentar lalu selesai | `ls`, `pwd` |
| Long-running | Berjalan dalam waktu lama | `sshd`, service |

[Transcript] Process merupakan bagian penting dari Linux karena setiap aplikasi atau command yang dijalankan membutuhkan process untuk melakukan pekerjaannya.

### 4.2 Inspecting Processes with ps

[Dokumentasi] `ps` merupakan command fundamental untuk melihat informasi process yang sedang berjalan.

Jika dijalankan tanpa opsi:

```bash
ps
```

Command ini hanya menampilkan process yang berhubungan dengan terminal session saat ini.

Untuk melihat seluruh process menggunakan format user-oriented:

```bash
ps aux
```

Penjelasan opsi:

- `a`: Menampilkan process dari berbagai controlling terminal.
- `x`: Menyertakan process yang tidak memiliki controlling terminal.
- `u`: Menggunakan user-oriented format.

Command ini umum digunakan untuk mendapatkan snapshot process dalam sistem.

#### Analyzing ps aux Output

Output `ps aux` memiliki beberapa kolom penting.

| Column | Penjelasan |
|---|---|
| USER | Pemilik process |
| PID | Process ID |
| %CPU | Persentase penggunaan CPU |
| %MEM | Persentase penggunaan memory |
| VSZ | Virtual memory size |
| RSS | Resident memory size |
| TTY | Terminal yang digunakan |
| STAT | Status process |
| START | Waktu atau tanggal process dimulai |
| TIME | Total CPU time yang digunakan |
| COMMAND | Command yang menjalankan process |

[Dokumentasi] Nilai `%CPU` dapat melebihi 100%. Sebagai contoh, nilai 150 dapat menunjukkan penggunaan satu core penuh ditambah 50% kapasitas core lainnya.

Kolom `%MEM` menunjukkan persentase total memory sistem yang digunakan process.

Kolom `TIME` menunjukkan total waktu CPU yang dikonsumsi process, bukan keseluruhan waktu sejak process dimulai.

#### Kernel Processes

Beberapa process ditampilkan menggunakan tanda kurung siku.

Contoh:

```text
[kthreadd]
```

[Dokumentasi] Process tersebut merupakan kernel process yang berjalan di area privileged kernel.

Umumnya administrator tidak perlu berinteraksi langsung dengan kernel process karena dikelola oleh Linux kernel.

Process yang tidak menggunakan tanda kurung siku umumnya merupakan aplikasi yang berjalan di user space.

#### Melihat Process Berdasarkan PID

Melihat process dengan PID 1:

```bash
ps 1
```

Melihat informasi user-oriented untuk PID 1:

```bash
ps u 1
```

#### Melihat Process Berdasarkan User

Menggunakan opsi uppercase `-U`:

```bash
ps u -U username
```

Contoh:

```bash
ps u -U jeremy
```

Command tersebut menampilkan process yang dijalankan oleh user yang ditentukan.

### 4.3 Searching Processes with pgrep

[Dokumentasi] `pgrep` digunakan untuk mencari process berdasarkan nama.

Contoh:

```bash
pgrep syslog
```

Menampilkan PID beserta command line:

```bash
pgrep -a syslog
```

Contoh output:

```text
1084 /usr/sbin/rsyslogd -n -iNONE
```

Penjelasan:

- Angka pertama merupakan PID.
- Informasi setelahnya menunjukkan command yang menjalankan process.

`pgrep` berguna ketika administrator mengetahui nama process tetapi belum mengetahui PID-nya.

### 4.4 Real-Time Monitoring with top

[Dokumentasi] Berbeda dengan `ps` yang memberikan snapshot pada saat command dijalankan, `top` menyediakan monitoring process secara real-time.

Jalankan:

```bash
top
```

Informasi yang ditampilkan antara lain:

- System uptime.
- Load average.
- Total process.
- Running dan sleeping processes.
- CPU utilization.
- Memory utilization.
- Daftar process.
- PID dan user pemilik process.

Contoh informasi:

```text
top - 18:13:36 up 3:05, 2 users, load average: 0.05, 0.04, 0.00
Tasks: 215 total, 1 running, 214 sleeping, 0 stopped, 0 zombie
%Cpu(s): 0.0 us, 0.0 sy, 99.3 id
MiB Mem : 7939.4 total, 7303.2 free, 546.3 used
```

[Transcript] Secara default, `top` mengurutkan process berdasarkan penggunaan CPU sehingga process yang paling banyak menggunakan CPU lebih mudah ditemukan.

Navigasi:

| Key | Fungsi |
|---|---|
| Arrow Up | Bergerak ke atas |
| Arrow Down | Bergerak ke bawah |
| Page Up | Berpindah ke atas |
| Page Down | Berpindah ke bawah |
| Q | Keluar dari top |

Perbedaan `ps` dan `top`:

| ps | top |
|---|---|
| Static snapshot | Real-time monitoring |
| Menampilkan kondisi saat command dijalankan | Memperbarui informasi secara berkala |
| Cocok untuk pemeriksaan cepat | Cocok untuk monitoring resource |

### 4.5 Understanding Process Niceness

[Dokumentasi] Linux memiliki konsep niceness untuk menentukan scheduling priority sebuah process.

Nilai niceness berada dalam rentang:

\[
-20 \text{ sampai } 19
\]

Interpretasi:

| Nice Value | Priority |
|---|---|
| -20 | Highest priority |
| 0 | Default priority |
| 19 | Lowest priority |

Semakin rendah nilai niceness, semakin tinggi prioritas process.

Semakin tinggi nilai niceness, semakin rendah prioritas process.

[Transcript] Process dengan prioritas lebih tinggi dapat memperoleh lebih banyak kesempatan menggunakan CPU dibandingkan process dengan prioritas lebih rendah ketika keduanya bersaing menggunakan CPU.

#### Menjalankan Process dengan nice

Command:

```bash
nice -n 11 bash
```

Artinya, menjalankan Bash dengan niceness 11.

#### Melihat Nice Value

Gunakan:

```bash
ps l
```

Kolom yang perlu diperhatikan:

| Column | Fungsi |
|---|---|
| PID | Process ID |
| PPID | Parent Process ID |
| PRI | Scheduling priority |
| NI | Nice value |
| STAT | Process state |
| COMMAND | Command yang dijalankan |

[Transcript] Child process akan mewarisi nilai niceness dari parent process.

Untuk melihat hubungan parent dan child process, dapat menggunakan forest format:

```bash
ps fax
```

Untuk melihat informasi user-oriented beserta hubungan process:

```bash
ps faux
```

### 4.6 Changing Process Priority with renice

[Dokumentasi] `renice` digunakan untuk mengubah nilai niceness process yang sudah berjalan.

Sintaks:

```bash
renice <nice-value> <PID>
```

Contoh:

```bash
renice 7 12238
```

Contoh output:

```text
12238 (process ID) old priority 0, new priority 7
```

Perubahan tersebut mengubah nice value process dari 0 menjadi 7.

#### Permission Rules

[Dokumentasi] Pengaturan niceness memiliki batasan permission:

- Regular user dapat meningkatkan nilai niceness process miliknya.
- Regular user tidak dapat menurunkan nilai niceness untuk meningkatkan prioritas di bawah nilai yang sudah dimilikinya.
- Superuser dapat menurunkan nilai niceness untuk meningkatkan prioritas process.

Contoh menjalankan process dengan prioritas lebih tinggi:

```bash
sudo nice -n -12 bash
```

Contoh mengubah prioritas process yang sudah berjalan:

```bash
sudo renice -12 <PID>
```

Gunakan elevated privileges hanya ketika memang diperlukan.

### 4.7 Understanding Linux Signals

[Dokumentasi] Linux menggunakan signals untuk mengirim pesan kepada process agar melakukan tindakan tertentu.

Signal dapat digunakan untuk:

- Menghentikan process.
- Menjeda process.
- Melanjutkan process.
- Meminta aplikasi melakukan tindakan tertentu.

Melihat daftar signal:

```bash
kill -l
```

Beberapa signal penting:

| Signal | Nomor | Fungsi |
|---|---:|---|
| SIGHUP | 1 | Umumnya meminta service reload konfigurasi |
| SIGINT | 2 | Interrupt |
| SIGKILL | 9 | Menghentikan process secara paksa |
| SIGTERM | 15 | Meminta process berhenti secara graceful |
| SIGCONT | 18 | Melanjutkan process |
| SIGSTOP | 19 | Menjeda process |

Nomor signal dapat berbeda pada platform tertentu, sehingga periksa `kill -l` pada environment yang digunakan.

#### SIGTERM

[Dokumentasi] Jika tidak menentukan signal, command `kill` secara default mengirim SIGTERM.

Contoh:

```bash
kill 1752
```

SIGTERM memberikan kesempatan kepada aplikasi untuk menyimpan pekerjaan dan melakukan shutdown secara normal.

#### SIGKILL

SIGKILL menghentikan process secara paksa.

Contoh:

```bash
kill -s SIGKILL <PID>
```

Atau:

```bash
kill -KILL <PID>
```

Atau:

```bash
kill -9 <PID>
```

[Transcript] SIGKILL tidak dapat diabaikan atau ditangani oleh process seperti signal biasa.

Gunakan SIGKILL sebagai pilihan terakhir ketika process tidak dapat dihentikan secara normal.

#### SIGSTOP dan SIGCONT

Menghentikan sementara process:

```bash
kill -STOP <PID>
```

Melanjutkan process:

```bash
kill -CONT <PID>
```

SIGSTOP menghentikan sementara eksekusi process sampai menerima SIGCONT.

#### Mengirim SIGHUP

Contoh:

```bash
sudo kill -s SIGHUP <PID>
```

[Dokumentasi] SIGHUP sering digunakan untuk meminta daemon seperti SSHD memuat ulang konfigurasi, jika aplikasi tersebut memang dirancang untuk merespons signal tersebut.

### 4.8 Managing Processes with pkill

[Dokumentasi] `pkill` memungkinkan administrator mengirim signal berdasarkan nama process, bukan PID.

Sebelum menghentikan process, periksa terlebih dahulu targetnya:

```bash
pgrep -a bash
```

Jika target sudah dipastikan benar, signal dapat dikirim:

```bash
pkill -KILL bash
```

**Peringatan:** Jangan menjalankan command tersebut secara sembarangan. Menghentikan seluruh process Bash dapat memutus terminal atau SSH session yang sedang digunakan.

Selalu identifikasi target terlebih dahulu.

### 4.9 Foreground and Background Processes

[Dokumentasi] Process dapat berjalan di foreground maupun background.

**Foreground Process**

Process berjalan dengan menguasai terminal yang sedang digunakan.

Contoh:

```bash
sleep 180
```

Terminal akan menunggu sampai process selesai.

Menghentikan process dengan keyboard:

```text
CTRL + C
```

**Background Process**

Process berjalan di belakang sehingga terminal dapat digunakan untuk menjalankan command lainnya.

Contoh:

```bash
sleep 300 &
```

Simbol `&` menjalankan command di background.

Contoh output:

```text
[1] 13868
```

Informasi:

- `1` merupakan job ID.
- `13868` merupakan PID process.

#### Melihat Background Jobs

```bash
jobs
```

Contoh output:

```text
[1]+ Running sleep 300 &
```

#### Membawa Process ke Foreground

```bash
fg
```

Atau menggunakan job ID:

```bash
fg %1
```

#### Melanjutkan Process di Background

Jika process dihentikan sementara menggunakan CTRL-Z, gunakan:

```bash
bg
```

[Transcript] Process yang dihentikan sementara menggunakan CTRL-Z tidak membuat kemajuan pekerjaan selama dalam kondisi stopped.

Command `bg` melanjutkan process tersebut agar tetap bekerja di background.

### 4.10 Understanding CTRL-C and CTRL-Z

Kedua kombinasi keyboard memiliki fungsi berbeda.

| Shortcut | Fungsi |
|---|---|
| CTRL-C | Mengirim interrupt kepada foreground process |
| CTRL-Z | Menghentikan sementara foreground process |

Contoh:

Menjalankan:

```bash
sleep 180
```

Menghentikan dengan CTRL-C akan menginterupsi process.

Jika sedang menggunakan Vim, CTRL-Z dapat menangguhkan Vim dan mengembalikan terminal ke shell.

Untuk kembali:

```bash
fg
```

Untuk keluar dari Vim setelah kembali:

```vim
:q
```

Catatan: Perilaku CTRL-C dan CTRL-Z bergantung pada program yang dijalankan dan cara program tersebut menangani input terminal.

### 4.11 Inspecting Open Files with lsof

[Dokumentasi] `lsof` merupakan singkatan dari List Open Files.

Command ini digunakan untuk mengetahui file atau direktori yang sedang digunakan oleh process.

Dalam Linux, informasi file yang dibuka process dapat membantu troubleshooting.

#### Melihat PID Bash

```bash
pgrep -a bash
```

Contoh:

```text
13536 bash
```

#### Melihat Open Files Berdasarkan PID

```bash
lsof -p 13536
```

Contoh output:

```text
COMMAND PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash    13536 jeremy cwd  DIR  252,0     4096 786475 /home/jeremy
bash    13536 jeremy rtd  DIR  252,0     4096      2 /
```

Kolom penting:

| Column | Penjelasan |
|---|---|
| COMMAND | Nama process |
| PID | Process ID |
| USER | Pemilik process |
| FD | File descriptor |
| TYPE | Jenis file |
| NAME | Nama atau lokasi file |

#### Memeriksa File Tertentu

```bash
sudo lsof /var/log/auth.log
```

Command tersebut digunakan untuk mengetahui process yang sedang membuka file tersebut.

#### Mengapa Menggunakan sudo?

[Dokumentasi] Process milik user lain atau root mungkin tidak dapat diperiksa sepenuhnya oleh regular user.

Karena itu, ketika membutuhkan informasi lengkap:

```bash
sudo lsof /path/to/file
```

[Transcript] Output kosong tidak selalu berarti tidak ada process yang menggunakan file tersebut. Bisa saja informasi tidak terlihat karena keterbatasan permission.

---

## 5. Process Management Workflow

Alur dasar troubleshooting process:

```text
Identify Problem
       |
       v
Inspect Processes
       |
       v
    ps aux
       |
       v
Find Specific Process
       |
       v
   pgrep -a
       |
       v
Monitor Resource Usage
       |
       v
      top
       |
       v
Analyze Process Priority
       |
       v
  nice / renice
       |
       v
Send Appropriate Signal
       |
       v
  kill / pkill
       |
       v
Inspect Open Files
       |
       v
      lsof
```

## 6. Command Cheat Sheet

### Process Inspection

```bash
ps
ps aux
ps 1
ps u 1
ps u -U username
ps l
ps fax
ps faux
pgrep -a process_name
```

### Real-Time Monitoring

```bash
top
```

### Process Priority

```bash
nice -n 11 bash
ps l
renice 7 <PID>
sudo renice -12 <PID>
```

### Signals

```bash
kill -l
kill <PID>
kill -s SIGTERM <PID>
kill -s SIGKILL <PID>
kill -STOP <PID>
kill -CONT <PID>
sudo kill -s SIGHUP <PID>
```

### Process Name Management

```bash
pgrep -a process_name
pkill -TERM process_name
```

### Background and Foreground

```bash
sleep 300 &
jobs
fg
fg %1
bg
```

### Open Files

```bash
pgrep -a bash
lsof -p <PID>
sudo lsof /path/to/file
```

## 7. Practical DevOps Relevance

Materi ini penting untuk pekerjaan Linux System Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

### 7.1 Troubleshooting High CPU Usage

Ketika server mengalami penggunaan CPU tinggi:

```bash
top
```

Kemudian identifikasi process yang menggunakan CPU paling banyak.

Untuk snapshot process:

```bash
ps aux
```

### 7.2 Troubleshooting Memory Usage

Gunakan:

```bash
ps aux
```

Perhatikan kolom `%MEM`.

Administrator dapat mengidentifikasi process yang menggunakan memory dalam jumlah besar.

### 7.3 Managing Application Priority

Jika terdapat background task yang tidak membutuhkan prioritas tinggi, administrator dapat menggunakan `nice` untuk memberikan prioritas lebih rendah.

Contoh:

```bash
nice -n 15 backup-command
```

### 7.4 Managing Long-Running Tasks

Task seperti backup atau log processing dapat dijalankan di background:

```bash
backup-command &
```

Dengan begitu, terminal tetap dapat digunakan untuk pekerjaan lain.

### 7.5 Troubleshooting Open Files

Ketika file atau log sedang digunakan process tertentu:

```bash
sudo lsof /var/log/auth.log
```

Informasi tersebut membantu administrator mengetahui process yang mengakses file.

### 7.6 Managing Linux Services

Process seperti SSH daemon berjalan terus-menerus.

Administrator perlu memahami PID, signal, dan permission ketika melakukan troubleshooting service.

---

## 8. Troubleshooting Notes

### 8.1 Process Tidak Terlihat

Periksa seluruh process:

```bash
ps aux
```

Cari berdasarkan nama:

```bash
pgrep -a process_name
```

### 8.2 Tidak Dapat Mengubah Nice Value

Periksa permission dan nice value saat ini:

```bash
ps l
```

Regular user tidak dapat meningkatkan prioritas dengan menurunkan nice value secara sembarangan.

Gunakan `sudo` jika memang memiliki izin dan diperlukan.

### 8.3 Operation Not Permitted saat kill

Process mungkin dimiliki user lain atau root.

Periksa pemilik process:

```bash
ps aux
```

Gunakan elevated privileges jika memang diperlukan dan kamu berwenang:

```bash
sudo kill -TERM <PID>
```

### 8.4 Process Tidak Berhenti

Coba graceful termination terlebih dahulu:

```bash
kill -TERM <PID>
```

Jika process benar-benar tidak merespons dan sudah dipastikan aman untuk dihentikan:

```bash
kill -KILL <PID>
```

### 8.5 lsof Tidak Menampilkan Informasi Lengkap

Gunakan:

```bash
sudo lsof -p <PID>
```

atau:

```bash
sudo lsof /path/to/file
```

Perhatikan bahwa hasil kosong tanpa privilege belum tentu menunjukkan file tidak sedang digunakan.

### 8.6 Background Process Berhenti

Periksa:

```bash
jobs
```

Jika statusnya stopped:

```bash
bg
```

Untuk membawa kembali ke foreground:

```bash
fg
```

---

## 9. Glossary

| Term | Penjelasan |
|---|---|
| Process | Program yang sedang dieksekusi |
| PID | Process Identifier |
| PPID | Parent Process Identifier |
| Kernel Process | Process yang dikelola dalam kernel space |
| User Space | Area tempat aplikasi user berjalan |
| Daemon | Process yang berjalan di background untuk menyediakan layanan |
| CPU Usage | Penggunaan kapasitas CPU |
| Memory Usage | Penggunaan RAM oleh process |
| Niceness | Nilai yang memengaruhi scheduling priority |
| Signal | Pesan yang dikirim kepada process |
| SIGTERM | Signal untuk graceful termination |
| SIGKILL | Signal untuk forceful termination |
| SIGSTOP | Signal untuk menghentikan sementara process |
| SIGCONT | Signal untuk melanjutkan process |
| Foreground | Process yang berjalan dengan kontrol terminal |
| Background | Process yang berjalan di belakang terminal |
| Job ID | Identitas job dalam shell |
| File Descriptor | Referensi yang digunakan process untuk mengakses file atau resource |
| lsof | List Open Files |

## 10. Knowledge Check

**1. Apa fungsi command `ps aux`?**

A. Menghapus seluruh process  
B. Menampilkan process dalam user-oriented format  
C. Mengubah prioritas process  
D. Menghentikan service

**2. Apa perbedaan `ps` dan `top`?**

A. `ps` memberikan snapshot, sedangkan `top` melakukan monitoring real-time  
B. Keduanya hanya untuk menghentikan process  
C. `top` digunakan untuk menghapus file  
D. `ps` hanya dapat digunakan oleh root

**3. Apa fungsi `pgrep -a`?**

A. Membuat process baru  
B. Menampilkan PID dan command line berdasarkan pencarian nama process  
C. Mengubah nice value  
D. Menghentikan seluruh process

**4. Nilai niceness berapa yang menunjukkan prioritas tertinggi?**

A. 19  
B. 10  
C. 0  
D. -20

**5. Apa fungsi `renice`?**

A. Mengubah prioritas process yang sudah berjalan  
B. Menghapus process  
C. Melihat open files  
D. Menampilkan semua user

**6. Signal apa yang digunakan untuk graceful termination secara default oleh `kill`?**

A. SIGKILL  
B. SIGSTOP  
C. SIGTERM  
D. SIGCONT

**7. Apa perbedaan SIGSTOP dan SIGCONT?**

A. SIGSTOP menjeda process, SIGCONT melanjutkannya  
B. SIGSTOP menghapus process, SIGCONT membuat process baru  
C. Keduanya menghentikan process secara permanen  
D. Keduanya hanya digunakan untuk file

**8. Apa fungsi simbol `&` pada command Linux?**

A. Menjalankan command sebagai root  
B. Menjalankan command di background  
C. Menghapus process  
D. Menampilkan history

**9. Apa fungsi command `jobs`?**

A. Melihat background dan suspended jobs  
B. Mengubah user  
C. Melihat disk usage  
D. Menghapus file

**10. Apa fungsi `lsof`?**

A. Melihat seluruh user  
B. Melihat file yang sedang digunakan process  
C. Membuat process baru  
D. Mengubah permission

## 11. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

- Process merupakan program yang sedang dieksekusi oleh Linux.
- `ps aux` digunakan untuk mendapatkan snapshot process.
- `top` digunakan untuk monitoring process secara real-time.
- `pgrep` membantu mencari process berdasarkan nama.
- Niceness memengaruhi scheduling priority.
- `nice` menentukan niceness saat menjalankan process.
- `renice` mengubah niceness process yang sudah berjalan.
- Linux signals digunakan untuk mengontrol process.
- SIGTERM digunakan untuk graceful termination.
- SIGKILL digunakan untuk menghentikan process secara paksa.
- `kill` bekerja berdasarkan PID.
- `pkill` bekerja berdasarkan nama process.
- `&` menjalankan command di background.
- `jobs`, `fg`, dan `bg` membantu mengelola job.
- `lsof` membantu memeriksa file yang sedang digunakan process.

## 12. Checklist Pembelajaran

- [ ] Memahami konsep Linux process.
- [ ] Memahami short-lived dan long-running process.
- [ ] Menggunakan `ps`.
- [ ] Menganalisis output `ps aux`.
- [ ] Menggunakan `top`.
- [ ] Mencari process dengan `pgrep`.
- [ ] Memahami PID dan PPID.
- [ ] Memahami niceness.
- [ ] Menggunakan `nice`.
- [ ] Menggunakan `renice`.
- [ ] Memahami Linux signals.
- [ ] Menggunakan `kill`.
- [ ] Menggunakan `pkill`.
- [ ] Memahami SIGTERM, SIGKILL, SIGSTOP, dan SIGCONT.
- [ ] Mengelola foreground dan background process.
- [ ] Menggunakan `jobs`.
- [ ] Menggunakan `fg` dan `bg`.
- [ ] Memeriksa open files menggunakan `lsof`.

## 13. Hands-on Lab

**Status:** Not Started

Rencana praktik:

1. Inspect Linux Process Environment.
2. Inspect Processes Using ps.
3. Analyze ps aux Output.
4. Monitor Processes Using top.
5. Search Processes Using pgrep.
6. Inspect Process Priority and Niceness.
7. Start Processes with nice.
8. Change Priority Using renice.
9. Inspect and Send Linux Signals.
10. Terminate Processes Using kill and pkill.
11. Manage Foreground and Background Jobs.
12. Inspect Open Files Using lsof.
13. Negative Testing and Troubleshooting.

## 14. Referensi

- KodeKloud Documentation: Diagnose and Manage Processes.
- KodeKloud Video Transcript: Diagnose and Manage Processes.
- Linux Process Management: https://www.kernel.org/doc/html/latest/admin-guide/processes.html
- Linux Signal Documentation: https://man7.org/linux/man-pages/man7/signal.7.html
- Linux Manual Pages:
  - `man ps`
  - `man top`
  - `man nice`
  - `man renice`
  - `man kill`
  - `man lsof`

## 15. Source Notes

Materi ini disusun berdasarkan dokumentasi dan transcript video KodeKloud.

- **[Dokumentasi]** Menjadi sumber utama konsep, command, dan contoh output.
- **[Transcript]** Memperjelas demonstrasi instruktur, terutama penggunaan `ps`, `top`, `nice`, `renice`, signals, foreground/background, dan `lsof`.
- **[Tambahan]** Penjelasan pendukung untuk menghubungkan materi dengan pekerjaan Linux System Administration dan DevOps.

Catatan: PID, output command, dan kondisi process dapat berbeda pada setiap environment. Contoh output dalam materi bukan hasil aktual dari lab yang dijalankan.