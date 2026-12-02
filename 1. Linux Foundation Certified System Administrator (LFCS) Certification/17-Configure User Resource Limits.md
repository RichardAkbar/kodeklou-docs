
# Configure User Resource Limits

## 1. Informasi Materi

- **Course:** Linux Foundation Certified System Administrator (LFCS)
- **Topic:** Configure User Resource Limits
- **Category:** Linux System Administration
- **Level:** Beginner – Intermediate
- **Main Configuration:** `/etc/security/limits.conf`

---

## 2. TL;DR

Linux memungkinkan administrator membatasi penggunaan resource oleh user agar tidak ada satu user yang memonopoli resource sistem.

Contohnya:
- Membatasi jumlah process yang dapat dijalankan user.
- Membatasi ukuran maksimum file.
- Membatasi CPU time.
- Memberikan batas resource berbeda berdasarkan user atau group.

Konfigurasi utama berada di:

```bash
/etc/security/limits.conf
```

Command untuk memeriksa resource limit session saat ini:

```bash
ulimit -a
```

---

## 3. Learning Objectives

Setelah mempelajari materi ini, kamu diharapkan mampu:

1. Memahami fungsi resource limits di Linux.
2. Memahami file `/etc/security/limits.conf`.
3. Memahami empat field konfigurasi limits.
4. Membedakan soft limit dan hard limit.
5. Mengatur limit berdasarkan user.
6. Mengatur limit berdasarkan group.
7. Mengatur default limit untuk semua user.
8. Memahami item `nproc`, `fsize`, dan `cpu`.
9. Menggunakan `ulimit -a` untuk memeriksa resource limits.
10. Mengubah limit pada session menggunakan `ulimit`.

---

## 4. Core Concepts

### 4.1 What Are User Resource Limits?

[Documentation] [Transcript]

Resource limits merupakan mekanisme Linux untuk membatasi penggunaan resource oleh user.

Ketika banyak user menggunakan satu server, administrator perlu memastikan setiap user menggunakan resource secara wajar.

Contoh:

Sebuah Linux server digunakan oleh beberapa developer. Salah satu developer menjalankan terlalu banyak process sehingga resource server menjadi terbebani.

Administrator dapat memberikan batas jumlah process agar user tersebut tidak menggunakan resource secara berlebihan.

Manfaat resource limits:

- Mencegah penggunaan resource secara berlebihan.
- Menjaga stabilitas sistem.
- Membantu membagi resource antar-user.
- Mengurangi risiko satu user mengganggu aktivitas user lain.

**Production scenario:**

Pada shared Linux server, beberapa user menjalankan aplikasi dan script secara bersamaan. Resource limit membantu administrator mengontrol penggunaan resource setiap user.

---

## 5. Understanding /etc/security/limits.conf

[Documentation] [Transcript]

File konfigurasi utama:

```bash
/etc/security/limits.conf
```

File tersebut digunakan untuk mengatur resource limits berdasarkan user atau group.

Untuk melihat konfigurasi:

```bash
sudo vim /etc/security/limits.conf
```

Struktur konfigurasi memiliki empat field:

```text
<domain> <type> <item> <value>
```

Penjelasan:

| Field | Fungsi |
|---|---|
| Domain | User atau group yang dikenai limit |
| Type | Jenis limit: soft, hard, atau keduanya |
| Item | Resource yang dibatasi |
| Value | Nilai maksimum resource |

Contoh:

```conf
trinity hard nproc 10
```

Artinya user `trinity` memiliki hard limit sebanyak 10 process.

---

## 6. Understanding Domain Field

[Documentation] [Transcript]

Domain menentukan siapa yang akan dikenai resource limit.

Ada tiga jenis domain yang dibahas.

### 6.1 Username

Untuk menerapkan limit kepada satu user tertentu:

```conf
trinity hard nproc 10
```

Artinya limit hanya berlaku untuk user `trinity`.

### 6.2 Group Name

Untuk menerapkan limit kepada semua anggota group:

```conf
@developers soft nproc 20
```

Simbol `@` digunakan sebelum nama group.

Artinya anggota group `developers` mendapatkan soft limit sebanyak 20 process.

### 6.3 Asterisk (*)

Untuk memberikan default limit kepada user yang tidak memiliki konfigurasi khusus:

```conf
* soft cpu 5
```

Artinya default CPU time limit adalah 5 menit bagi user yang termasuk cakupan aturan tersebut.

### 6.4 User-Specific vs Global Limit

[Documentation] [Transcript]

User-specific limit memiliki prioritas terhadap global `*` limit menurut penjelasan materi.

Contoh:

```conf
*       soft    nproc   10
trinity hard    nproc   20
```

User secara umum mendapatkan soft limit 10 process.

Namun, user `trinity` memiliki hard limit khusus sebanyak 20 process.

**Catatan:** Contoh ini menunjukkan konsep domain dan override yang dibahas dalam materi. Jangan menganggap semua kombinasi limit otomatis menghasilkan konfigurasi yang efektif tanpa memeriksa aturan dan session yang berlaku.

---

## 7. Understanding Limit Types

[Documentation] [Transcript]

Type menentukan bagaimana resource limit diterapkan.

Ada tiga jenis:

1. Soft limit.
2. Hard limit.
3. Combined limit (`-`).

### 7.1 Soft Limit

Soft limit merupakan batas awal yang diterapkan pada user ketika login.

User dapat menaikkan soft limit sementara hingga mencapai hard limit.

Contoh:

```conf
trinity soft nproc 10
trinity hard nproc 20
```

Artinya:

- Saat login, Trinity mendapatkan batas 10 process.
- Trinity dapat menaikkan soft limit hingga 20.
- Trinity tidak dapat melewati hard limit.

### 7.2 Hard Limit

Hard limit merupakan batas maksimum yang tidak dapat dilampaui oleh regular user.

Contoh:

```conf
trinity hard nproc 30
```

Artinya Trinity tidak dapat meningkatkan batas process melebihi 30.

### 7.3 Combined Limit

Menggunakan tanda `-` untuk menerapkan nilai yang sama pada soft dan hard limit.

Contoh:

```conf
trinity - nproc 20
```

Artinya soft dan hard limit sama-sama ditetapkan menjadi 20.

User dapat menggunakan alokasi tersebut tanpa perlu menaikkan soft limit secara manual.

### 7.4 Perbandingan Limit Types

| Type | Penjelasan |
|---|---|
| `soft` | Batas awal yang dapat dinaikkan hingga hard limit |
| `hard` | Batas maksimum yang tidak dapat dilampaui regular user |
| `-` | Menerapkan nilai yang sama pada soft dan hard |

---

## 8. Common Resource Items

[Documentation] [Transcript]

Materi membahas tiga resource item utama.

### 8.1 nproc

`nproc` membatasi jumlah process yang dapat dijalankan oleh user secara bersamaan.

Contoh:

```conf
trinity hard nproc 10
```

Artinya Trinity dibatasi maksimal 10 process.

Penggunaan:

- Mengontrol jumlah process user.
- Mengurangi risiko user menjalankan terlalu banyak process.
- Membantu menjaga stabilitas shared server.

### 8.2 fsize

`fsize` membatasi ukuran maksimum file yang dapat dibuat.

Nilainya menggunakan kilobytes.

Contoh:

```conf
trinity hard fsize 1024
```

Artinya ukuran maksimum file adalah 1024 KB atau sekitar 1 MB.

### 8.3 cpu

`cpu` membatasi CPU time yang digunakan oleh user.

Nilainya menggunakan menit.

Contoh:

```conf
trinity hard cpu 1
```

Artinya CPU time dibatasi sebesar 1 menit.

Perlu dibedakan antara CPU time dan elapsed time.

Contoh:

- Process berjalan selama 10 detik dengan penggunaan CPU 100% menghabiskan sekitar 10 detik CPU time.
- Process berjalan selama 10 detik dengan penggunaan CPU 50% menghabiskan sekitar 5 detik CPU time.

Waktu ketika process sedang idle tidak dihitung sebagai penggunaan CPU time dalam ilustrasi materi.

---

## 9. Example Resource Limit Configuration

[Documentation]

Contoh konfigurasi:

```conf
#<domain>      <type>  <item>      <value>

trinity        hard    nproc       30
trinity        hard    fsize       1024
trinity        hard    cpu         1

@developers    soft    nproc       20

*              soft    cpu         5
```

Penjelasan:

| Configuration | Fungsi |
|---|---|
| `trinity hard nproc 30` | Membatasi process Trinity |
| `trinity hard fsize 1024` | Membatasi ukuran file Trinity |
| `trinity hard cpu 1` | Membatasi CPU time Trinity |
| `@developers soft nproc 20` | Soft process limit untuk group developers |
| `* soft cpu 5` | Default soft CPU time limit |

### 9.1 Multiple Limit Entries

Materi juga memberikan contoh:

```conf
trinity hard nproc 30
trinity hard nproc 20
trinity soft nproc 10
trinity - nproc 20
```

Penjelasan yang diberikan:

- Soft limit awal Trinity adalah 10.
- Trinity dapat menaikkannya sampai 20.
- Combined limit menerapkan nilai 20 pada soft dan hard.

**Catatan penting:** Materi menampilkan beberapa entry `nproc` sekaligus sebagai ilustrasi. Dalam konfigurasi nyata, jangan menumpuk aturan yang bertentangan tanpa memahami bagaimana sistem memprosesnya. Gunakan konfigurasi yang jelas dan verifikasi hasilnya.

---

## 10. Configure a Custom Process Limit

[Documentation] [Transcript]

Contoh skenario:

Administrator ingin membatasi user `trinity` agar hanya dapat menjalankan maksimal 3 process.

### 10.1 Edit Configuration

Buka:

```bash
sudo vim /etc/security/limits.conf
```

Tambahkan:

```conf
trinity - nproc 3
```

Pastikan baris tidak diawali karakter `#`.

Karakter `#` menjadikan baris sebagai komentar sehingga tidak diterapkan.

Contoh:

```conf
#trinity - nproc 3
```

Baris tersebut tidak aktif.

Sedangkan:

```conf
trinity - nproc 3
```

Merupakan konfigurasi aktif.

### 10.2 Login as Trinity

```bash
sudo -iu trinity
```

Penjelasan:

- `sudo`: menjalankan command dengan privilege yang sesuai.
- `-u`: menentukan user target.
- `-i`: memulai login shell sebagai user target.

### 10.3 Inspect Running Processes

```bash
ps | less
```

Contoh output:

```text
PID TTY      TIME CMD
6314 pts/0   00:00:00 bash
6348 pts/0   00:00:00 ps
6349 pts/0   00:00:00 less
```

Dalam contoh tersebut, tiga process berjalan:

1. bash
2. ps
3. less

### 10.4 Test the Process Limit

Jalankan:

```bash
ls -a | grep bash | less
```

Command tersebut mencoba membuat tiga process tambahan:

- `ls`
- `grep`
- `less`

Ditambah process bash yang sudah berjalan, sehingga melebihi limit 3.

Contoh error:

```text
bash: fork: retry: Resource temporarily unavailable.
```

Error tersebut menunjukkan bahwa batas process berhasil diterapkan dalam demonstrasi materi.

### 10.5 Exit the User Session

```bash
logout
```

---

## 11. Viewing Current Resource Limits with ulimit

[Documentation] [Transcript]

Command `ulimit` digunakan untuk melihat atau mengubah resource limits pada shell session.

### 11.1 View All Limits

```bash
ulimit -a
```

Contoh output:

```text
core file size         (blocks, -c)          0
data seg size          (kbytes, -d)    unlimited
scheduling priority    (-e)                  0
file size              (blocks, -f)    unlimited
pending signals        (-i)              14722
max locked memory      (kbytes, -l)         64
max memory size        (kbytes, -m)    unlimited
open files             (-n)              1024
pipe size              (512 bytes, -p)       8
POSIX message queues   (bytes, -q)      819200
real-time priority     (-r)                  0
stack size             (kbytes, -s)       8192
cpu time               (seconds, -t)    unlimited
max user processes     (-u)              14722
virtual memory         (kbytes, -v)    unlimited
file locks             (-x)           unlimited
```

Nilai aktual dapat berbeda sesuai environment.

### 11.2 Understanding -u

Opsi `-u` menunjukkan maximum user processes.

Contoh:

```bash
ulimit -u
```

Untuk menurunkan batas menjadi 5000:

```bash
ulimit -u 5000
```

### 11.3 Adjusting Limits

[Documentation] [Transcript]

Secara default, user hanya dapat menurunkan resource limits yang dimilikinya.

Jika soft dan hard limit tersedia:

- Soft limit dapat dinaikkan sampai hard limit.
- Soft limit tidak dapat dinaikkan melebihi hard limit.
- Setelah dinaikkan menggunakan `ulimit`, perubahan selanjutnya hanya dapat menurunkan limit kembali dalam session tersebut, sesuai penjelasan transcript.

Periksa hasil perubahan:

```bash
ulimit -a
```

**Penting:** Perubahan `ulimit` berlaku pada shell session dan process turunannya, bukan otomatis menjadi konfigurasi permanen untuk semua login.

---

## 12. Command Cheat Sheet

| Kebutuhan | Command |
|---|---|
| Melihat semua resource limits | `ulimit -a` |
| Melihat max user processes | `ulimit -u` |
| Menurunkan max user processes | `ulimit -u 5000` |
| Membuka limits.conf | `sudo vim /etc/security/limits.conf` |
| Melihat dokumentasi | `man limits.conf` |
| Login sebagai user lain | `sudo -iu trinity` |
| Melihat process session | `ps` |
| Keluar dari session | `logout` |

---

## 13. Production Relevance

Resource limits relevan untuk Linux System Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

### A. Shared Linux Server

Beberapa user menggunakan satu server. Resource limit membantu mencegah satu user menjalankan terlalu banyak process.

### B. Developer Environment

Developer dapat diberi batas process agar script atau aplikasi yang bermasalah tidak menggunakan resource secara berlebihan.

### C. Multi-User Environment

Administrator dapat menerapkan batas berbeda untuk setiap user atau group.

### D. System Stability

Resource limits membantu mengendalikan konsumsi resource dan mengurangi risiko gangguan akibat penggunaan yang tidak terkendali.

**Prinsip utama:**

Resource limit bukan pengganti monitoring atau capacity planning. Limit harus disesuaikan dengan kebutuhan workload dan kapasitas sistem.

---

## 14. Troubleshooting

### Problem 1: Limit Tidak Berlaku

Periksa:

```bash
sudo grep -v '^#' /etc/security/limits.conf
```

Pastikan:
- Username atau group benar.
- Type benar.
- Item benar.
- Value benar.
- Baris tidak diawali `#`.

### Problem 2: Process Limit Tidak Berubah

Periksa:

```bash
ulimit -u
```

Pastikan kamu menggunakan login session yang sesuai setelah perubahan konfigurasi.

### Problem 3: Resource Limit Tidak Sesuai

Periksa:

```bash
ulimit -a
```

Bandingkan hasil dengan konfigurasi yang diharapkan.

### Problem 4: Tidak Bisa Menaikkan Soft Limit

Periksa hard limit yang berlaku.

User tidak dapat menaikkan soft limit melebihi hard limit.

### Problem 5: Fork Resource Temporarily Unavailable

Contoh:

```text
bash: fork: retry: Resource temporarily unavailable.
```

Dalam konteks lesson ini, error tersebut dapat menunjukkan bahwa batas `nproc` sudah tercapai.

Namun, error serupa juga dapat disebabkan oleh keterbatasan resource atau konfigurasi sistem lain. Periksa kondisi sistem sebelum menyimpulkan penyebabnya.

---

## 15. Important Glossary

| Term | Penjelasan |
|---|---|
| Resource Limit | Batas penggunaan resource |
| Domain | User atau group yang dikenai limit |
| Soft Limit | Batas awal resource |
| Hard Limit | Batas maksimum resource |
| Combined Limit | Penerapan soft dan hard dengan nilai sama |
| nproc | Jumlah process maksimum |
| fsize | Ukuran maksimum file |
| cpu | CPU time dalam menit |
| ulimit | Command untuk melihat dan mengubah shell resource limits |
| Session | Lingkungan login atau shell user |
| Process | Program yang sedang berjalan |

---

## 16. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman.

1. Apa fungsi `/etc/security/limits.conf`?
2. Apa saja empat field dalam konfigurasi limits?
3. Apa fungsi domain `*`?
4. Bagaimana cara menentukan limit untuk group?
5. Apa perbedaan soft limit dan hard limit?
6. Apa fungsi tanda `-` pada type?
7. Apa fungsi `nproc`?
8. Apa fungsi `fsize`?
9. Dalam unit apa nilai `cpu` ditentukan menurut materi?
10. Apa fungsi `ulimit -a`?
11. Apa fungsi `ulimit -u`?
12. Mengapa user tidak dapat menaikkan soft limit melebihi hard limit?
13. Mengapa process limit dapat menyebabkan error `Resource temporarily unavailable`?

---

## 17. Learning Checklist

- [ ] Memahami fungsi resource limits.
- [ ] Memahami `/etc/security/limits.conf`.
- [ ] Memahami domain field.
- [ ] Memahami user-specific limit.
- [ ] Memahami group-specific limit.
- [ ] Memahami global limit.
- [ ] Membedakan soft dan hard limit.
- [ ] Memahami combined limit.
- [ ] Memahami `nproc`.
- [ ] Memahami `fsize`.
- [ ] Memahami `cpu`.
- [ ] Memahami penggunaan `ulimit -a`.
- [ ] Memahami penggunaan `ulimit -u`.
- [ ] Memahami dampak process limit.

---

## 18. Planned Hands-on Lab

Setelah mempelajari teori, hands-on lab akan mencakup:

1. Inspect current resource limits.
2. Inspect `/etc/security/limits.conf`.
3. Create test user and group.
4. Configure user-specific resource limits.
5. Configure group-specific resource limits.
6. Configure soft and hard limits.
7. Configure combined limits.
8. Configure `nproc`.
9. Test process limits.
10. Inspect current limits with `ulimit`.
11. Adjust limits within a shell session.
12. Perform negative testing.
13. Restore configuration and cleanup.

---

## 19. Source Notes

- [Documentation] KodeKloud — Configure User Resource Limits.
- [Transcript] KodeKloud lesson video — Configure User Resource Limits.
- [Tambahan] Penjelasan konteks penggunaan resource limits dalam administrasi Linux.

**Status:** Theory completed. Hands-on Lab belum dimulai.
