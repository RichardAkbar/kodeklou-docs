
# Lab: Diagnose and Manage Processes

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Process Management  
> **Level:** Beginner – Intermediate  
> **Topic:** Diagnose and Manage Processes  
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground  
> **Tools:** ps, top, pgrep, nice, renice, kill, pkill, jobs, lsof  
> **Estimated Duration:** 90–120 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan cara melakukan diagnosis dan pengelolaan Linux processes menggunakan command line.

Sebagai Linux System Administrator atau DevOps Engineer, kita perlu memahami bagaimana memeriksa proses yang berjalan, mengidentifikasi penggunaan resource, mengatur process priority, mengirim signals, mengelola background jobs, dan memeriksa file yang sedang digunakan oleh suatu proses.

Praktik dilakukan menggunakan proses simulasi agar tidak mengganggu service sistem.

## 2. Scenario

Kamu bertugas sebagai Linux System Administrator pada sebuah server aplikasi.

Tim melaporkan beberapa kondisi:

1. Server terasa lambat dan perlu diperiksa proses yang menggunakan resource.
2. Ada proses aplikasi yang perlu diidentifikasi berdasarkan nama.
3. Sebuah proses membutuhkan pengaturan priority.
4. Proses aplikasi perlu dihentikan atau dijeda untuk troubleshooting.
5. Beberapa command perlu dijalankan di background.
6. Administrator perlu mengetahui file apa saja yang sedang digunakan oleh suatu proses.

Tugasmu adalah melakukan diagnosis dan pengelolaan proses menggunakan Linux commands.

## 3. Learning Objectives

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Memahami dan mengidentifikasi Linux processes.
- Memeriksa proses menggunakan `ps`.
- Menganalisis proses menggunakan `ps aux`.
- Melakukan real-time monitoring menggunakan `top`.
- Mencari proses menggunakan `pgrep`.
- Memahami dan mengatur process niceness.
- Mengubah process priority menggunakan `renice`.
- Memahami dan mengirim Linux signals.
- Menghentikan proses menggunakan `kill`.
- Memahami penggunaan `pkill`.
- Mengelola foreground dan background jobs.
- Memeriksa open files menggunakan `lsof`.

## 4. Prerequisites

Pastikan kamu memiliki:

- Linux environment yang dapat diakses melalui terminal.
- User Linux dengan akses shell.
- Bash shell.
- Permission untuk menjalankan command process management.
- Akses `sudo` jika tersedia.
- Koneksi ke KodeKloud Playground.

Periksa environment:

```bash
whoami
hostname
uname -a
echo $SHELL
```

## 5. Lab Tasks

### Task 1 — Inspect Linux Process Environment

**Objective**

Memeriksa environment Linux dan memahami proses yang sedang berjalan.

**Steps**

1. Periksa identitas user.
2. Periksa hostname.
3. Periksa versi kernel.
4. Periksa shell yang digunakan.

**Commands**

```bash
whoami
hostname
uname -a
echo $SHELL
```

**Expected Output**

Contoh:

```text
student
kodekloud
Linux kodekloud 5.x.x ...
/bin/bash
```

Output aktual dapat berbeda sesuai environment.

**Verification**

Pastikan semua command berhasil dijalankan dan informasi sistem ditampilkan.

**Checkpoint**

- [ ] Berhasil mengidentifikasi user.
- [ ] Berhasil mengidentifikasi hostname.
- [ ] Berhasil memeriksa kernel.
- [ ] Berhasil memeriksa shell.

---

### Task 2 — Inspect Processes Using ps

**Objective**

Memahami cara melihat proses menggunakan command `ps`.

**Steps**

1. Jalankan `ps` tanpa option.
2. Periksa proses yang tampil.
3. Identifikasi PID, TTY, TIME, dan CMD.
4. Periksa informasi PID 1.

**Commands**

```bash
ps
```

```bash
ps 1
```

```bash
ps u 1
```

**Expected Output**

Contoh:

```text
PID TTY          TIME CMD
123 pts/0    00:00:00 bash
```

**Important Columns**

| Column | Description |
|---|---|
| PID | Process ID |
| TTY | Terminal yang mengendalikan proses |
| TIME | CPU time yang digunakan |
| CMD | Command yang dijalankan |

**Verification**

```bash
ps u 1
```

Pastikan informasi proses PID 1 ditampilkan jika proses tersebut dapat diakses.

**Checkpoint**

- [ ] Memahami fungsi `ps`.
- [ ] Dapat mengidentifikasi PID.
- [ ] Memahami kolom TTY, TIME, dan CMD.

---

### Task 3 — Analyze All Processes Using ps aux

**Objective**

Melihat seluruh proses menggunakan format user-oriented.

**Steps**

1. Jalankan `ps aux`.
2. Periksa daftar proses.
3. Identifikasi proses dengan penggunaan CPU dan memory.
4. Perhatikan proses yang tidak memiliki controlling terminal.

**Commands**

```bash
ps aux
```

Untuk melihat output dengan lebih mudah dibaca:

```bash
ps aux | less
```

Tekan `q` untuk keluar dari `less`.

Untuk menampilkan beberapa baris pertama:

```bash
ps aux | head -n 15
```

**Expected Output**

Contoh:

```text
USER       PID %CPU %MEM    VSZ   RSS TTY STAT START TIME COMMAND
root         1  0.0  0.1  ...   ... ?   Ss   ...   ...  /sbin/init
```

**Important Columns**

| Column | Description |
|---|---|
| USER | Pemilik proses |
| PID | Process ID |
| %CPU | Persentase CPU usage |
| %MEM | Persentase memory usage |
| VSZ | Virtual memory size |
| RSS | Resident memory size |
| TTY | Controlling terminal |
| STAT | Process state |
| START | Waktu proses dimulai |
| TIME | CPU time |
| COMMAND | Command lengkap |

**Important Notes**

- Option `a` menampilkan proses yang terkait dengan terminal pengguna lain.
- Option `x` menyertakan proses yang tidak memiliki controlling terminal.
- Option `u` menggunakan format user-oriented.
- Nilai `%CPU` dapat melebihi 100 pada sistem multi-core.

**Verification**

```bash
ps aux | head -n 15
```

**Checkpoint**

- [ ] Berhasil menampilkan semua proses.
- [ ] Memahami `%CPU` dan `%MEM`.
- [ ] Memahami fungsi option `a`, `u`, dan `x`.

---

### Task 4 — Monitor Processes Using top

**Objective**

Melakukan real-time monitoring terhadap Linux processes.

**Steps**

1. Jalankan `top`.
2. Amati informasi CPU dan memory.
3. Perhatikan daftar proses.
4. Amati proses yang berada di bagian atas.
5. Gunakan arrow keys untuk navigasi.
6. Keluar menggunakan tombol `q`.

**Command**

```bash
top
```

**Expected Output**

Tampilan `top` akan memperlihatkan informasi seperti:

- System uptime.
- Load average.
- CPU usage.
- Memory usage.
- Swap usage.
- Daftar proses.
- PID dan resource usage.

**Verification**

Pastikan tampilan monitoring muncul dan proses dapat diamati secara real-time.

**Checkpoint**

- [ ] Berhasil menjalankan `top`.
- [ ] Dapat melihat CPU usage.
- [ ] Dapat melihat memory usage.
- [ ] Dapat keluar menggunakan `q`.

---

### Task 5 — Find Processes Using pgrep

**Objective**

Mencari proses berdasarkan nama menggunakan `pgrep`.

**Steps**

1. Cari proses dengan nama `bash`.
2. Tampilkan PID dan command line.
3. Bandingkan hasil pencarian.

**Commands**

```bash
pgrep bash
```

Kemudian:

```bash
pgrep -a bash
```

Cari proses dengan nama lain:

```bash
pgrep -a systemd
```

**Expected Output**

Contoh:

```text
123 bash
456 bash
```

Hasil bergantung pada proses yang berjalan di environment.

**Important Notes**

Option `-a` menampilkan PID beserta full command line.

**Verification**

```bash
pgrep -a bash
```

**Checkpoint**

- [ ] Berhasil mencari proses.
- [ ] Memahami output PID.
- [ ] Memahami fungsi option `-a`.

---

### Task 6 — Inspect Process Niceness

**Objective**

Memahami process priority dan nilai niceness.

**Steps**

1. Jalankan `ps l`.
2. Identifikasi kolom NI.
3. Periksa nilai niceness proses.
4. Lihat process tree.

**Commands**

```bash
ps l
```

Untuk melihat process tree:

```bash
ps fax
```

Untuk menampilkan process tree dengan user-oriented format:

```bash
ps faux
```

**Expected Output**

Contoh:

```text
F UID PID PPID PRI NI ... CMD
4 1000 123 1000 20 0 ... bash
```

Kolom `NI` menunjukkan nilai niceness.

**Niceness Values**

| Niceness | Priority |
|---|---|
| -20 | Priority tertinggi |
| 0 | Default |
| 19 | Priority terendah |

**Important Notes**

- Nilai niceness lebih rendah berarti priority lebih tinggi.
- Nilai niceness lebih tinggi berarti priority lebih rendah.
- Child process mewarisi niceness dari parent process.

**Verification**

```bash
ps -o pid,ppid,ni,comm -p $$
```

**Checkpoint**

- [ ] Memahami niceness.
- [ ] Memahami hubungan NI dengan priority.
- [ ] Dapat memeriksa nilai NI.

---

### Task 7 — Start a Process Using nice

**Objective**

Menjalankan proses dengan nilai niceness tertentu.

**Steps**

1. Jalankan proses simulasi menggunakan `nice`.
2. Gunakan nilai niceness 11.
3. Simpan PID proses.
4. Periksa nilai niceness proses tersebut.

**Commands**

Jalankan:

```bash
nice -n 11 sleep 600 &
```

Simpan PID:

```bash
PROCESS_PID=$!
```

Periksa PID:

```bash
echo $PROCESS_PID
```

Periksa niceness:

```bash
ps -o pid,ni,comm -p "$PROCESS_PID"
```

**Expected Output**

Contoh:

```text
PID  NI COMMAND
789  11 sleep
```

**Verification**

Pastikan proses `sleep` berjalan dengan nilai NI 11.

**Checkpoint**

- [ ] Berhasil menjalankan `nice`.
- [ ] Berhasil menjalankan proses di background.
- [ ] Berhasil memeriksa nilai niceness.

---

### Task 8 — Change Process Priority Using renice

**Objective**

Mengubah nilai niceness proses yang sedang berjalan.

**Steps**

1. Pastikan proses dari Task 7 masih berjalan.
2. Ubah nilai niceness menjadi 7.
3. Periksa kembali nilai NI.

**Commands**

```bash
renice 7 "$PROCESS_PID"
```

Periksa hasil:

```bash
ps -o pid,ni,comm -p "$PROCESS_PID"
```

**Expected Output**

Contoh:

```text
PID  NI COMMAND
789   7 sleep
```

**Important Notes**

- User biasa umumnya dapat menaikkan nilai niceness.
- Menurunkan nilai niceness untuk meningkatkan priority membutuhkan privilege yang sesuai, biasanya superuser.
- Permission dapat berbeda berdasarkan konfigurasi sistem.

**Verification**

Pastikan nilai NI berubah menjadi 7.

**Checkpoint**

- [ ] Berhasil menjalankan `renice`.
- [ ] Memahami perubahan nilai niceness.
- [ ] Memahami permission yang dibutuhkan.

---

### Task 9 — Understand and Send Linux Signals

**Objective**

Memahami Linux signals dan mempraktikkan signal pada proses simulasi.

**Steps**

1. Lihat daftar signals.
2. Jalankan proses simulasi.
3. Kirim SIGSTOP.
4. Periksa status proses.
5. Kirim SIGCONT.
6. Periksa kembali status proses.

**Commands**

Lihat daftar signals:

```bash
kill -l
```

Jalankan proses:

```bash
sleep 600 &
SIGNAL_PID=$!
```

Kirim SIGSTOP:

```bash
kill -s SIGSTOP "$SIGNAL_PID"
```

Periksa status:

```bash
ps -o pid,stat,comm -p "$SIGNAL_PID"
```

Kirim SIGCONT:

```bash
kill -s SIGCONT "$SIGNAL_PID"
```

Periksa kembali:

```bash
ps -o pid,stat,comm -p "$SIGNAL_PID"
```

**Expected Output**

Setelah SIGSTOP, status proses biasanya menunjukkan `T` yang berarti stopped.

Setelah SIGCONT, proses kembali berjalan.

**Important Signals**

| Signal | Function |
|---|---|
| SIGTERM | Meminta proses berhenti secara graceful |
| SIGKILL | Memaksa proses berhenti |
| SIGSTOP | Menghentikan sementara proses |
| SIGCONT | Melanjutkan proses yang dihentikan |
| SIGHUP | Meminta aplikasi melakukan reload atau menangani hangup, bergantung aplikasi |

**Verification**

Pastikan proses berubah status setelah menerima SIGSTOP dan SIGCONT.

**Checkpoint**

- [ ] Dapat melihat daftar signals.
- [ ] Berhasil mengirim SIGSTOP.
- [ ] Berhasil mengirim SIGCONT.
- [ ] Memahami perbedaan signal.

---

### Task 10 — Terminate a Process Using kill

**Objective**

Menghentikan proses simulasi menggunakan SIGTERM dan SIGKILL.

**Steps**

1. Jalankan proses simulasi.
2. Simpan PID.
3. Hentikan proses menggunakan SIGTERM.
4. Periksa apakah proses sudah berhenti.
5. Jalankan proses simulasi kedua.
6. Hentikan menggunakan SIGKILL.

**Commands**

Jalankan proses pertama:

```bash
sleep 600 &
TERM_PID=$!
```

Periksa proses:

```bash
ps -p "$TERM_PID"
```

Kirim SIGTERM:

```bash
kill "$TERM_PID"
```

Periksa kembali:

```bash
ps -p "$TERM_PID"
```

Jalankan proses kedua:

```bash
sleep 600 &
KILL_PID=$!
```

Kirim SIGKILL:

```bash
kill -s SIGKILL "$KILL_PID"
```

Periksa kembali:

```bash
ps -p "$KILL_PID"
```

**Expected Output**

Setelah proses dihentikan, `ps` tidak lagi menampilkan proses tersebut.

**Important Notes**

Command berikut memiliki fungsi yang sama untuk mengirim SIGKILL:

```bash
kill -s SIGKILL PID
kill -KILL PID
kill -9 PID
```

`kill` tanpa signal secara default mengirim SIGTERM.

Gunakan SIGKILL hanya jika proses tidak dapat dihentikan secara normal.

**Verification**

Pastikan kedua proses simulasi sudah berhenti.

**Checkpoint**

- [ ] Berhasil mengirim SIGTERM.
- [ ] Berhasil mengirim SIGKILL.
- [ ] Memahami perbedaan graceful dan forceful termination.

---

### Task 11 — Understand pkill

**Objective**

Memahami cara mengirim signal berdasarkan nama proses menggunakan `pkill`.

**Steps**

1. Jalankan proses simulasi dengan nama command `sleep`.
2. Cari proses tersebut menggunakan `pgrep`.
3. Periksa PID yang akan menjadi target.
4. Pahami sintaks `pkill` dan risiko pencocokan nama proses.

**Commands**

Jalankan:

```bash
sleep 600 &
PKILL_TEST_PID=$!
```

Cari proses:

```bash
pgrep -a sleep
```

Periksa target:

```bash
ps -p "$PKILL_TEST_PID" -o pid,comm
```

Contoh sintaks `pkill`:

```bash
pkill -TERM process_name
```

**Important Safety Notes**

Jangan menjalankan:

```bash
pkill -KILL bash
```

Command tersebut dapat menghentikan shell yang sedang digunakan dan memutus sesi SSH.

Karena `pkill` mencocokkan nama proses, target yang terlalu umum dapat menghentikan lebih banyak proses daripada yang dimaksud.

Untuk menghentikan proses simulasi pada task ini, gunakan PID yang sudah diverifikasi:

```bash
kill -TERM "$PKILL_TEST_PID"
```

**Verification**

```bash
ps -p "$PKILL_TEST_PID"
```

Pastikan proses simulasi sudah berhenti.

**Checkpoint**

- [ ] Memahami fungsi `pkill`.
- [ ] Memahami risiko pencocokan nama proses.
- [ ] Berhasil memverifikasi target sebelum termination.

---

### Task 12 — Manage Foreground and Background Jobs

**Objective**

Mengelola proses foreground dan background menggunakan shell job control.

#### Steps A — Foreground Process

Jalankan:

```bash
sleep 180
```

Proses berjalan di foreground.

Tekan:

```text
Ctrl + C
```

Proses akan dihentikan.

#### Steps B — Background Process

Jalankan:

```bash
sleep 300 &
```

Periksa jobs:

```bash
jobs
```

#### Steps C — Bring Background Job to Foreground

Jalankan:

```bash
fg
```

Jika terdapat beberapa jobs:

```bash
fg %1
```

Hentikan proses menggunakan:

```text
Ctrl + C
```

#### Steps D — Suspend and Resume a Process

Jalankan:

```bash
sleep 300
```

Tekan:

```text
Ctrl + Z
```

Periksa jobs:

```bash
jobs
```

Lanjutkan di background:

```bash
bg
```

Periksa kembali:

```bash
jobs
```

**Expected Output**

Contoh:

```text
[1]+ Running sleep 300 &
```

Status job dapat berubah menjadi `Stopped` ketika proses disuspend.

**Important Notes**

| Command / Shortcut | Function |
|---|---|
| Ctrl + C | Mengirim interrupt ke foreground process |
| Ctrl + Z | Menyuspend foreground process |
| jobs | Menampilkan shell jobs |
| fg | Melanjutkan job di foreground |
| bg | Melanjutkan job di background |
| & | Menjalankan command di background |

`Ctrl + Z` tidak menghentikan proses secara permanen. Proses berada dalam keadaan stopped sampai dilanjutkan.

**Verification**

Pastikan dapat memindahkan proses antara foreground dan background.

**Checkpoint**

- [ ] Berhasil menjalankan foreground process.
- [ ] Berhasil menjalankan background process.
- [ ] Memahami `jobs`.
- [ ] Berhasil menggunakan `fg`.
- [ ] Berhasil menggunakan `bg`.

---

### Task 13 — Inspect Open Files Using lsof

**Objective**

Memeriksa file yang sedang dibuka atau digunakan oleh proses.

**Steps**

1. Periksa apakah `lsof` tersedia.
2. Jalankan proses simulasi.
3. Periksa file descriptor proses.
4. Hentikan proses simulasi.

**Commands**

Periksa ketersediaan:

```bash
command -v lsof
```

Jika tersedia, jalankan:

```bash
sleep 600 &
LSOF_PID=$!
```

Periksa file yang digunakan proses:

```bash
lsof -p "$LSOF_PID"
```

Hentikan proses:

```bash
kill "$LSOF_PID"
```

Periksa file tertentu jika tersedia dan permission mencukupi:

```bash
sudo lsof /var/log/auth.log
```

**Expected Output**

`lsof` dapat menampilkan informasi seperti:

| Column | Function |
|---|---|
| COMMAND | Nama command |
| PID | Process ID |
| USER | Pemilik proses |
| FD | File descriptor |
| TYPE | Jenis file |
| NAME | Nama atau lokasi file |

**Important Notes**

- `lsof -p PID` menampilkan open files milik proses tertentu.
- `lsof /path/to/file` menampilkan proses yang menggunakan file tertentu.
- Informasi proses milik user lain atau root mungkin memerlukan `sudo`.
- Tidak adanya output belum tentu berarti file tidak digunakan; periksa permission dan keberadaan file.

Jika `lsof` tidak tersedia, catat kondisi tersebut. Jangan menganggap command berhasil dijalankan.

**Verification**

Pastikan `lsof` dapat menampilkan informasi proses jika tersedia dan memiliki permission yang cukup.

**Checkpoint**

- [ ] Memeriksa ketersediaan `lsof`.
- [ ] Berhasil menjalankan `lsof -p`.
- [ ] Memahami informasi file descriptor.
- [ ] Memahami kebutuhan privilege.

---

### Task 14 — Negative Test and Troubleshooting

**Objective**

Memahami kondisi ketika command process management tidak memberikan hasil sesuai harapan.

#### Test A — Search Nonexistent Process

```bash
pgrep nonexistent_process_12345
```

**Expected Result**

Tidak ada output karena proses tidak ditemukan.

#### Test B — Inspect Invalid PID

```bash
ps -p 99999999
```

**Expected Result**

Tidak ada proses yang ditampilkan jika PID tersebut tidak ada.

#### Test C — Inspect Process After Termination

Jalankan:

```bash
sleep 600 &
TEST_PID=$!
```

Hentikan:

```bash
kill "$TEST_PID"
```

Periksa:

```bash
ps -p "$TEST_PID"
```

**Expected Result**

Proses tidak lagi berjalan.

#### Test D — Check lsof Availability

```bash
command -v lsof
```

**Expected Result**

Jika command tidak tersedia, terminal tidak menampilkan path executable dan dapat memberikan exit status non-zero.

#### Troubleshooting Table

| Problem | Possible Cause | Solution |
|---|---|---|
| Process tidak ditemukan | PID salah atau proses sudah berhenti | Periksa dengan `pgrep` atau `ps` |
| `renice` permission denied | Tidak memiliki privilege yang dibutuhkan | Gunakan nilai NI yang diizinkan atau privilege sesuai |
| `lsof` tidak tersedia | Package belum terpasang | Periksa package manager dan kebijakan environment |
| Tidak bisa menghentikan proses | Permission tidak cukup | Periksa owner dan privilege |
| Background job tidak terlihat | Job sudah selesai atau shell berbeda | Periksa `jobs` pada shell yang menjalankannya |
| Ctrl + Z tidak bekerja | Program atau terminal tidak mendukung perilaku tersebut | Gunakan mekanisme signal yang sesuai |

**Checkpoint**

- [ ] Berhasil melakukan negative test.
- [ ] Memahami proses yang tidak ditemukan.
- [ ] Memahami permission error.
- [ ] Dapat mengidentifikasi kemungkinan penyebab masalah.

---

## 6. Process Management Cheat Sheet

| Command | Function |
|---|---|
| `ps` | Melihat proses pada terminal |
| `ps aux` | Melihat seluruh proses dalam user-oriented format |
| `ps l` | Melihat informasi proses termasuk NI |
| `ps fax` | Melihat process tree |
| `top` | Real-time process monitoring |
| `pgrep -a NAME` | Mencari proses dan menampilkan command line |
| `nice -n 11 COMMAND` | Menjalankan proses dengan niceness tertentu |
| `renice 7 PID` | Mengubah niceness proses |
| `kill PID` | Mengirim SIGTERM secara default |
| `kill -9 PID` | Mengirim SIGKILL |
| `kill -s SIGSTOP PID` | Menghentikan sementara proses |
| `kill -s SIGCONT PID` | Melanjutkan proses |
| `pkill NAME` | Mengirim signal berdasarkan nama proses |
| `jobs` | Melihat shell jobs |
| `fg` | Membawa job ke foreground |
| `bg` | Melanjutkan job di background |
| `lsof -p PID` | Melihat open files milik proses |

## 7. Production Relevance

Kemampuan process management sangat penting dalam pekerjaan Linux System Administrator, DevOps Engineer, dan SRE.

Contoh penerapan:

1. **Incident Troubleshooting**  
   Menggunakan `ps` dan `top` untuk mengidentifikasi proses yang menggunakan resource secara berlebihan.

2. **Application Management**  
   Mengidentifikasi PID aplikasi menggunakan `pgrep` sebelum melakukan tindakan lebih lanjut.

3. **Resource Prioritization**  
   Mengatur niceness untuk mengendalikan prioritas CPU relatif antarproses.

4. **Service Troubleshooting**  
   Menggunakan signals untuk meminta proses berhenti, berhenti sementara, melanjutkan, atau melakukan reload jika aplikasi mendukungnya.

5. **Background Operations**  
   Menjalankan pekerjaan tertentu di background agar terminal tetap dapat digunakan.

6. **File Troubleshooting**  
   Menggunakan `lsof` untuk mengidentifikasi proses yang sedang menggunakan file.

## 8. Screenshot Documentation Guide

Ambil screenshot setelah task berhasil diverifikasi.

| Screenshot | Task | Bagian yang Harus Ditampilkan |
|---|---|---|
| 01-process-environment.png | Task 1 | Output `whoami`, `hostname`, dan `uname -a` |
| 02-ps-process-list.png | Task 2 | Output command `ps` |
| 03-ps-aux.png | Task 3 | Output `ps aux` dan kolom resource |
| 04-top-monitoring.png | Task 4 | Tampilan monitoring `top` |
| 05-pgrep-process.png | Task 5 | Output `pgrep -a` |
| 06-process-niceness.png | Task 6 | Output kolom NI |
| 07-nice-process.png | Task 7 | Proses sleep dengan NI 11 |
| 08-renice-process.png | Task 8 | Proses sleep setelah NI berubah menjadi 7 |
| 09-process-signals.png | Task 9 | Perubahan status setelah SIGSTOP dan SIGCONT |
| 10-kill-process.png | Task 10 | Verifikasi proses sudah berhenti |
| 11-job-control.png | Task 12 | Output `jobs`, `fg`, atau `bg` |
| 12-lsof-process.png | Task 13 | Output `lsof`, jika tersedia |
| 13-negative-test.png | Task 14 | Hasil pengujian proses yang tidak ditemukan |

**Screenshot Safety**

- Jangan menampilkan password, token, private key, atau credential.
- Jangan menampilkan informasi sensitif server.
- Pastikan output terminal dapat dibaca.
- Ambil screenshot dari terminal setelah command selesai dijalankan.

## 9. Cleanup

Pastikan tidak ada proses simulasi yang tertinggal.

Jika variabel PID masih tersedia dari task sebelumnya, periksa terlebih dahulu:

```bash
ps -p "$PROCESS_PID","$SIGNAL_PID","$TERM_PID","$KILL_PID","$PKILL_TEST_PID","$LSOF_PID" -o pid,stat,comm
```

Jika ada proses simulasi yang masih berjalan, hentikan berdasarkan PID yang sudah diverifikasi:

```bash
kill -TERM PID
```

Ganti `PID` dengan PID proses simulasi yang benar.

Verifikasi kembali:

```bash
pgrep -a sleep
```

Jangan menghentikan proses `sleep` milik pengguna lain atau proses yang tidak dibuat selama lab.

## 10. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan seluruh task.

1. Apa perbedaan `ps` dan `ps aux`?
2. Mengapa administrator menggunakan `top`?
3. Apa fungsi PID dalam Linux process management?
4. Apa perbedaan `pgrep` dan `pkill`?
5. Apa hubungan nilai niceness dengan process priority?
6. Apa perbedaan SIGTERM dan SIGKILL?
7. Apa fungsi SIGSTOP dan SIGCONT?
8. Apa perbedaan foreground dan background process?
9. Apa fungsi `jobs`, `fg`, dan `bg`?
10. Mengapa administrator membutuhkan `lsof`?

## 11. Lab Completion Checklist

- [ ] Task 1 — Inspect Linux Process Environment
- [ ] Task 2 — Inspect Processes Using ps
- [ ] Task 3 — Analyze All Processes Using ps aux
- [ ] Task 4 — Monitor Processes Using top
- [ ] Task 5 — Find Processes Using pgrep
- [ ] Task 6 — Inspect Process Niceness
- [ ] Task 7 — Start a Process Using nice
- [ ] Task 8 — Change Process Priority Using renice
- [ ] Task 9 — Understand and Send Linux Signals
- [ ] Task 10 — Terminate a Process Using kill
- [ ] Task 11 — Understand pkill
- [ ] Task 12 — Manage Foreground and Background Jobs
- [ ] Task 13 — Inspect Open Files Using lsof
- [ ] Task 14 — Negative Test and Troubleshooting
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

Materi utama lab mengacu pada KodeKloud Documentation dan Video Transcript untuk lesson **Diagnose and Manage Processes**.

Perintah tambahan dan contoh proses simulasi digunakan untuk membantu praktik secara aman. Hasil aktual dapat berbeda berdasarkan distribusi Linux, permission, dan konfigurasi KodeKloud Playground.
