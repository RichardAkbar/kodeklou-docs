# Search for Files

> **Level:** Beginner  
> **Kategori:** Linux Administration / Filesystem Management  
> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Topik:** Linux Filesystem Management  
> **Materi:** Search for Files  
> **Sumber:** KodeKloud

---

## 1. TL;DR

- Command `find` digunakan untuk mencari file dan directory berdasarkan lokasi dan kriteria tertentu.
- Syntax dasar `find` adalah `find [path] [expression]`.
- `-name` digunakan untuk mencari nama file dengan memperhatikan huruf besar dan kecil.
- `-iname` digunakan untuk mencari nama file tanpa memperhatikan huruf besar dan kecil.
- Wildcard `*` digunakan untuk mencocokkan nol atau lebih karakter.
- `-size` digunakan untuk mencari file berdasarkan ukuran.
- `-mmin` digunakan untuk mencari file berdasarkan modification time dalam satuan menit.
- `-mtime` digunakan untuk mencari file berdasarkan modification time dalam satuan hari.
- Beberapa expression dapat digabungkan menggunakan AND, OR (`-o`), dan NOT (`-not` atau `\!`).
- `-perm` digunakan untuk mencari file berdasarkan permission.
- `find` berguna untuk disk investigation, log investigation, configuration discovery, dan permission auditing.

## 2. Prasyarat

Sebelum mempelajari command `find`, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Linux Filesystem | Struktur penyimpanan file dan directory di Linux |
| Directory | Lokasi untuk menyimpan file dan subdirectory |
| File Path | Alamat atau lokasi file di filesystem |
| Current Working Directory | Directory tempat user sedang bekerja |
| Wildcard | Karakter pola untuk mencocokkan nama file |
| File Size | Ukuran data yang disimpan dalam file |
| Modification Time | Waktu terakhir isi file dimodifikasi |
| File Permissions | Hak akses terhadap file dan directory |
| Linux Command Line | Interface untuk menjalankan command Linux |

Pastikan kamu memahami penggunaan terminal Linux dan command dasar seperti `pwd`, `ls`, `cd`, `touch`, dan `sudo`.

## 3. Konsep Inti

### 3.1 Understanding the find Command

[Dokumentasi] Command `find` digunakan untuk mencari file dan directory berdasarkan lokasi serta kriteria tertentu.

Command ini berguna ketika administrator mengetahui sebagian informasi file, tetapi tidak mengetahui lokasi pastinya.

Syntax:

```bash
find [path] [expression]
```

| Component | Penjelasan |
|---|---|
| `find` | Menjalankan proses pencarian |
| `path` | Menentukan directory awal pencarian |
| `expression` | Menentukan kriteria pencarian |

Contoh mencari file bernama `file1.txt` di dalam directory `/bin`:

```bash
find /bin -name file1.txt
```

Jika path tidak ditentukan, pencarian dimulai dari current working directory:

```bash
find -name file1.txt
```

**Important Note**

Path pencarian sebaiknya ditulis sebelum parameter pencarian.

Contoh:

```bash
find /bin -name file1.txt
```

### 3.2 Finding Specific File Types

[Dokumentasi] `find` dapat digunakan untuk mencari file berdasarkan ekstensi.

Contoh mencari file JPEG dengan ekstensi `.jpg` di dalam `/usr/share`:

```bash
find /usr/share/ -name '*.jpg'
```

Contoh output:

```text
/usr/share/example/1.jpg
/usr/share/example/2.jpg
/usr/share/example/3.jpg
```

Pola `*.jpg` berarti nama file yang diakhiri dengan `.jpg`.

Tanda kutip membantu menjaga agar wildcard diteruskan kepada command `find`, bukan lebih dahulu dikembangkan oleh shell.

### 3.3 Searching by Name

[Dokumentasi] Parameter `-name` digunakan untuk mencari file atau directory berdasarkan nama.

#### A. Case-Sensitive Search

`-name` memperhatikan huruf besar dan kecil.

```bash
find /home -name felix
```

Pencarian tersebut tidak akan mencocokkan nama `Felix`.

#### B. Case-Insensitive Search

Gunakan `-iname` jika pencarian tidak perlu membedakan huruf besar dan kecil.

```bash
find /home -iname felix
```

#### C. Wildcard Patterns

Wildcard `*` digunakan untuk mencocokkan nol atau lebih karakter.

```bash
find /home -name "f*"
```

Command tersebut mencari nama yang diawali huruf `f`.

Contoh lainnya:

```bash
find /home -name "*.jpg"
find /home -name "config*"
find /home -name "*backup*"
```

| Parameter | Fungsi |
|---|---|
| `-name` | Pencarian nama case-sensitive |
| `-iname` | Pencarian nama case-insensitive |
| `*` | Mencocokkan nol atau lebih karakter |

### 3.4 Searching by File Size

[Dokumentasi] Parameter `-size` digunakan untuk mencari file berdasarkan ukuran.

Contoh mencari file lebih besar dari 10 megabytes di directory `/lib64`:

```bash
find /lib64/ -size +10M
```

#### Size Units

| Suffix | Keterangan |
|---|---|
| Tanpa suffix | Bytes |
| `k` | Kilobytes |
| `M` | Megabytes |
| `G` | Gigabytes |

Huruf `M` dan `G` menggunakan huruf kapital.

#### Size Operators

| Operator | Fungsi |
|---|---|
| `+` | Lebih besar dari ukuran yang ditentukan |
| `-` | Lebih kecil dari ukuran yang ditentukan |
| Tanpa operator | Ukuran sesuai nilai yang ditentukan |

Contoh mencari file dengan ukuran 512 KB:

```bash
find /home -size 512k
```

Mencari file lebih besar dari 512 KB:

```bash
find /home -size +512k
```

Mencari file lebih kecil dari 512 KB:

```bash
find /home -size -512k
```

### 3.5 Searching by Modification Time

[Dokumentasi] `find` dapat mencari file berdasarkan waktu modifikasi menggunakan parameter `-mmin` dan `-mtime`.

#### A. Using -mmin

`-mmin` digunakan untuk mencari file berdasarkan waktu modifikasi dalam satuan menit.

```bash
find /dev/ -mmin -1
```

Command tersebut mencari file yang dimodifikasi dalam satu menit terakhir.

| Parameter | Keterangan |
|---|---|
| `-mmin 5` | File dengan umur modifikasi dalam interval 5 menit |
| `-mmin -5` | Dimodifikasi dalam 5 menit terakhir |
| `-mmin +5` | Dimodifikasi lebih dari 5 menit yang lalu |

#### B. Using -mtime

`-mtime` digunakan untuk mencari file berdasarkan waktu modifikasi dalam satuan hari.

```bash
find -mtime 2
```

Contoh lainnya:

```bash
find /var/log -mtime 0
find /var/log -mtime 1
```

| Parameter | Keterangan |
|---|---|
| `-mtime 0` | Dimodifikasi dalam 24 jam terakhir |
| `-mtime 1` | Dimodifikasi antara 24 sampai 48 jam yang lalu |
| `-mtime 2` | Dimodifikasi antara 48 sampai 72 jam yang lalu |

**Important Note**

Modification time mengacu pada perubahan isi file, bukan waktu pertama kali file dibuat.

### 3.6 Modification Time vs Change Time

[Dokumentasi] Linux membedakan waktu perubahan isi file dan perubahan metadata.

| Timestamp | Makna |
|---|---|
| Modification Time (`mtime`) | Waktu ketika isi file berubah |
| Change Time (`ctime`) | Waktu ketika metadata file berubah, misalnya permission atau ownership |

Perbedaan ini berguna ketika melakukan troubleshooting terhadap perubahan isi file maupun metadata.

### 3.7 Combining Multiple Search Parameters

[Dokumentasi] Beberapa expression dapat digabungkan untuk mempersempit hasil pencarian.

Secara default, beberapa kondisi yang digabungkan menggunakan logika AND.

Contoh mencari file yang namanya diawali huruf `f` dan memiliki ukuran 512 KB:

```bash
find /home -name "f*" -size 512k
```

Kedua kondisi harus terpenuhi:

1. Nama file cocok dengan pola `f*`.
2. Ukuran file sesuai kriteria `512k`.

#### A. AND Operator

AND merupakan perilaku default ketika beberapa kondisi dituliskan tanpa operator OR.

#### B. OR Operator

Gunakan `-o` untuk menggabungkan kondisi dengan logika OR.

```bash
find /home -name "*.jpg" -o -name "*.png"
```

Artinya file yang ditemukan dapat cocok dengan pola `.jpg` atau `.png`.

#### C. NOT Operator

Gunakan `-not` untuk mengecualikan kondisi tertentu.

```bash
find /home -not -name "f*"
```

Bentuk lainnya:

```bash
find /home \! -name "f*"
```

Dalam Bash, tanda `!` memiliki makna khusus. Karena itu, gunakan backslash (`\!`) agar tanda tersebut diteruskan sebagai operator NOT kepada `find`.

### 3.8 Searching by File Permissions

[Dokumentasi] Parameter `-perm` digunakan untuk mencari file berdasarkan permission.

#### A. Exact Permission Match

```bash
find /home -perm 664
```

Mencari file dengan permission tepat `664`.

#### B. At Least These Permissions

Tambahkan tanda minus sebelum nilai permission:

```bash
find /home -perm -664
```

Mencari file yang memiliki setidaknya permission yang ditentukan.

#### C. Any of These Permissions

Gunakan tanda slash `/` sebelum nilai permission:

```bash
find /home -perm /664
```

Mencari file yang memiliki salah satu permission yang ditentukan.

#### Permission Search Examples

Mencari file dengan permission tepat `600`:

```bash
find /home -perm 600
```

Mencari file yang owner-nya setidaknya memiliki execute permission:

```bash
find /home -perm -100
```

Mencari file yang tidak memiliki read permission untuk others:

```bash
find /home \! -perm -o=r
```

| Expression | Fungsi |
|---|---|
| `-perm 664` | Permission harus tepat 664 |
| `-perm -664` | Harus memiliki setidaknya permission yang ditentukan |
| `-perm /664` | Harus memiliki salah satu permission yang ditentukan |

## 4. Diagram

### 4.1 Basic find Workflow

```mermaid
flowchart TD
    A["Start find command"] --> B["Specify search path"]
    B --> C["Set search expression"]
    C --> D["find evaluates criteria"]
    D --> E["Display matching files"]
```

Diagram menunjukkan alur dasar pencarian menggunakan command `find`.

### 4.2 Search Criteria

```mermaid
flowchart TD
    A["find"] --> B["Name"]
    A --> C["Size"]
    A --> D["Modification Time"]
    A --> E["Permissions"]
    B --> F["-name / -iname"]
    C --> G["-size"]
    D --> H["-mmin / -mtime"]
    E --> I["-perm"]
```

### 4.3 Combining Conditions

```mermaid
flowchart TD
    A["Search Conditions"] --> B["AND"]
    A --> C["OR"]
    A --> D["NOT"]
    B --> E["All conditions must match"]
    C --> F["At least one condition matches"]
    D --> G["Exclude matching condition"]
```

## 5. Cara Kerja / Alur

### 5.1 Determine the Search Location

Pertama, tentukan directory tempat pencarian dimulai.

Contoh:

```bash
find /var/log -name "*.log"
```

Pencarian dibatasi mulai dari directory `/var/log`.

### 5.2 Choose the Search Criteria

Tentukan informasi file yang diketahui:

- Nama atau ekstensi file.
- Ukuran file.
- Waktu modifikasi.
- Permission file.

### 5.3 Build the find Expression

Gabungkan path dan kriteria pencarian.

Contoh mencari file log lebih besar dari 10 MB:

```bash
find /var/log -name "*.log" -size +10M
```

### 5.4 Execute and Review Results

Jalankan command dan periksa hasilnya.

Jika hasil terlalu banyak atau tidak sesuai, perbaiki path atau expression yang digunakan.

### 5.5 Use Privileges When Necessary

Jika user tidak memiliki akses ke directory tertentu, pencarian dapat menghasilkan `Permission denied`.

Contoh:

```bash
sudo find /var/log -name "*.log"
```

Gunakan `sudo` hanya ketika diperlukan dan sesuai kewenangan.

## 6. Cheat Sheet Command

```bash
# Mencari file berdasarkan nama
find /path -name "file.txt"

# Mencari tanpa membedakan huruf besar dan kecil
find /path -iname "file.txt"

# Mencari file berdasarkan ekstensi
find /path -name "*.jpg"

# Mencari nama dengan wildcard
find /path -name "f*"

# Mencari file lebih besar dari 10 MB
find /path -size +10M

# Mencari file lebih kecil dari 10 MB
find /path -size -10M

# Mencari file tepat 512 KB
find /path -size 512k

# Mencari file yang dimodifikasi dalam 5 menit terakhir
find /path -mmin -5

# Mencari file yang dimodifikasi dalam 24 jam terakhir
find /path -mtime 0

# Mencari permission tepat 600
find /path -perm 600

# Mencari permission minimal sesuai 644
find /path -perm -644

# Mencari file dengan salah satu permission yang ditentukan
find /path -perm /644

# Menggabungkan kondisi OR
find /path -name "*.jpg" -o -name "*.png"

# Mengecualikan nama tertentu
find /path -not -name "*.log"

# Mencari file regular dengan ekstensi .log
find /path -type f -name "*.log"

# Mencari file log lebih besar dari 10 MB
find /var/log -type f -name "*.log" -size +10M
```

## 7. Hands-on Lab

### Objective

Mempraktikkan command `find` untuk mencari file berdasarkan nama, ukuran, waktu modifikasi, dan permission.

### Prasyarat

- Linux Playground atau Linux environment.
- Terminal Linux.
- User yang dapat membuat file dan directory di area latihan.
- `sudo` jika diperlukan untuk mengakses directory tertentu.

### Task 1 — Prepare a Test Directory

Buat directory latihan:

```bash
mkdir -p /tmp/find-lab
cd /tmp/find-lab
```

Buat beberapa file:

```bash
touch report.txt
touch notes.txt
touch image.jpg
touch backup.log
```

Periksa:

```bash
ls -l
```

### Task 2 — Search by Name

Cari file bernama `report.txt`:

```bash
find /tmp/find-lab -name report.txt
```

Cari file dengan ekstensi `.txt`:

```bash
find /tmp/find-lab -name "*.txt"
```

### Task 3 — Search by Case

Buat file dengan nama huruf kapital:

```bash
touch /tmp/find-lab/Report.TXT
```

Bandingkan hasil:

```bash
find /tmp/find-lab -name "report.txt"
find /tmp/find-lab -iname "report.txt"
```

Perhatikan perbedaan hasil pencarian antara `-name` dan `-iname`.

### Task 4 — Search by Size

Buat file uji berukuran sekitar 2 MB:

```bash
dd if=/dev/zero of=/tmp/find-lab/large-file.bin bs=1M count=2
```

Cari file lebih besar dari 1 MB:

```bash
find /tmp/find-lab -size +1M
```

### Task 5 — Search by Modification Time

Buat file baru:

```bash
touch /tmp/find-lab/recent.log
```

Cari file yang dimodifikasi dalam lima menit terakhir:

```bash
find /tmp/find-lab -mmin -5
```

### Task 6 — Search by Permission

Atur permission file:

```bash
chmod 600 /tmp/find-lab/report.txt
chmod 644 /tmp/find-lab/notes.txt
```

Cari file dengan permission tepat `600`:

```bash
find /tmp/find-lab -perm 600
```

### Task 7 — Combine Search Criteria

Cari file regular dengan ekstensi `.log`:

```bash
find /tmp/find-lab -type f -name "*.log"
```

Cari file regular lebih besar dari 1 MB:

```bash
find /tmp/find-lab -type f -size +1M
```

### Expected Result

- Directory latihan dan file uji berhasil dibuat.
- File dapat ditemukan berdasarkan nama dan ekstensi.
- Perbedaan `-name` dan `-iname` dapat diamati.
- File besar dapat ditemukan dengan `-size`.
- File yang baru dimodifikasi dapat ditemukan dengan `-mmin`.
- File dengan permission tertentu dapat ditemukan dengan `-perm`.
- Beberapa kriteria dapat digabungkan dalam satu command.

## 8. Penerapan di Production

### 8.1 Disk Space Investigation

Ketika server hampir kehabisan disk space, administrator dapat mencari file besar untuk diinvestigasi.

```bash
find /var -size +100M
```

Hasil pencarian dapat digunakan untuk mengidentifikasi file yang membutuhkan pemeriksaan lebih lanjut.

### 8.2 Log File Investigation

Mencari file log yang baru dimodifikasi:

```bash
find /var/log -type f -mmin -10
```

Command ini membantu administrator menemukan log yang mengalami perubahan dalam sepuluh menit terakhir.

### 8.3 Configuration File Discovery

Mencari file konfigurasi dengan ekstensi `.conf`:

```bash
find /etc -name "*.conf"
```

### 8.4 Permission Investigation

Mencari file dengan permission `777` untuk ditinjau:

```bash
find /home -type f -perm 777
```

Hasil pencarian perlu ditinjau sebelum melakukan perubahan permission.

### 8.5 Application Troubleshooting

Saat troubleshooting aplikasi, `find` dapat membantu menemukan:

- File konfigurasi.
- File log.
- File aplikasi tertentu.
- File yang baru mengalami perubahan.
- File dengan permission tertentu.

## 9. Perbandingan dengan Alternatif

| Approach | Kegunaan | Keterbatasan / Catatan | Use Case |
|---|---|---|---|
| `find -name` | Mencari berdasarkan nama | Case-sensitive | Nama file diketahui |
| `find -iname` | Mencari nama tanpa case-sensitive | Tetap perlu menentukan path | Nama file tidak pasti kapitalisasinya |
| `find -size` | Mencari berdasarkan ukuran | Perlu memahami suffix dan operator | Disk investigation |
| `find -mmin` | Mencari berdasarkan waktu dalam menit | Menggunakan interval waktu | Investigasi perubahan file terbaru |
| `find -mtime` | Mencari berdasarkan waktu dalam hari | Menggunakan interval waktu | Investigasi file berdasarkan umur modifikasi |
| `find -perm` | Mencari berdasarkan permission | Perlu memahami mode pencarian permission | Permission auditing |

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| File tidak ditemukan | Path pencarian salah | Periksa path dan ulangi pencarian |
| File tidak ditemukan | Huruf besar dan kecil berbeda | Gunakan `-iname` |
| `Permission denied` | User tidak memiliki akses ke directory | Gunakan `sudo` jika berwenang |
| Hasil terlalu banyak | Path terlalu luas atau kriteria terlalu umum | Batasi path dan tambahkan expression |
| File besar tidak ditemukan | Nilai ukuran atau suffix salah | Periksa `-size` dan gunakan `M` atau `G` sesuai kebutuhan |
| Hasil waktu tidak sesuai | Salah memahami interval `-mmin` atau `-mtime` | Periksa tanda `+`, `-`, dan nilai waktunya |
| Hasil permission tidak sesuai | Salah memilih exact, minimum, atau any-match | Periksa penggunaan `-perm`, `-perm -`, atau `-perm /` |

### Problem 1 — File Tidak Ditemukan

Kemungkinan penyebab:

- Path pencarian salah.
- Nama file berbeda.
- Huruf besar dan kecil tidak cocok.
- File berada di directory lain.

Solusi:

```bash
find / -iname "nama-file"
```

### Problem 2 — Permission Denied

Kemungkinan penyebab:

- User tidak memiliki permission untuk mengakses directory tertentu.

Solusi:

```bash
sudo find /var/log -name "*.log"
```

Gunakan `sudo` hanya jika diperlukan dan kamu memiliki kewenangan.

### Problem 3 — Hasil Pencarian Terlalu Banyak

Kemungkinan penyebab:

- Path pencarian terlalu luas.
- Kriteria pencarian terlalu umum.

Solusi:

```bash
find /var/log -type f -name "*.log" -size +10M
```

Command tersebut membatasi hasil pada regular file dengan ekstensi `.log` dan ukuran lebih dari 10 MB.

## 11. Glossary

| Term | Meaning |
|---|---|
| `find` | Command untuk mencari file dan directory |
| Path | Lokasi file atau directory |
| Expression | Kriteria pencarian |
| Current Working Directory | Directory aktif saat ini |
| Case-Sensitive | Membedakan huruf besar dan kecil |
| Case-Insensitive | Tidak membedakan huruf besar dan kecil |
| Wildcard | Pola untuk mencocokkan nama |
| `-name` | Pencarian berdasarkan nama, case-sensitive |
| `-iname` | Pencarian berdasarkan nama, case-insensitive |
| `-size` | Pencarian berdasarkan ukuran |
| `-mmin` | Pencarian berdasarkan modification time dalam menit |
| `-mtime` | Pencarian berdasarkan modification time dalam hari |
| `mtime` | Waktu perubahan isi file |
| `ctime` | Waktu perubahan metadata file |
| `-perm` | Pencarian berdasarkan permission |
| AND | Semua kondisi harus terpenuhi |
| OR | Salah satu kondisi harus terpenuhi |
| NOT | Mengecualikan kondisi tertentu |
| Regular File | File biasa yang menyimpan data |

## 12. Yang Saya Pelajari

- Saya memahami fungsi command `find` untuk mencari file dan directory.
- Saya memahami syntax dasar `find [path] [expression]`.
- Saya dapat menentukan directory awal pencarian.
- Saya dapat mencari file berdasarkan nama menggunakan `-name` dan `-iname`.
- Saya memahami penggunaan wildcard `*`.
- Saya dapat mencari file berdasarkan ukuran menggunakan `-size`.
- Saya memahami pencarian berdasarkan waktu menggunakan `-mmin` dan `-mtime`.
- Saya memahami perbedaan modification time dan change time.
- Saya dapat menggabungkan beberapa expression menggunakan AND, OR, dan NOT.
- Saya dapat mencari file berdasarkan permission menggunakan `-perm`.
- Saya memahami penerapan `find` untuk disk investigation, log investigation, dan Linux troubleshooting.

## 13. Checklist

- [ ] Memahami fungsi command `find`.
- [ ] Memahami syntax `find [path] [expression]`.
- [ ] Menentukan path pencarian.
- [ ] Mencari file berdasarkan nama dengan `-name`.
- [ ] Mencari file tanpa case-sensitive dengan `-iname`.
- [ ] Menggunakan wildcard `*`.
- [ ] Mencari file berdasarkan ekstensi.
- [ ] Mencari file berdasarkan ukuran dengan `-size`.
- [ ] Memahami suffix ukuran `k`, `M`, dan `G`.
- [ ] Memahami operator `+` dan `-` pada `-size`.
- [ ] Mencari file berdasarkan waktu dengan `-mmin`.
- [ ] Mencari file berdasarkan waktu dengan `-mtime`.
- [ ] Memahami perbedaan mtime dan ctime.
- [ ] Menggabungkan beberapa kriteria pencarian.
- [ ] Menggunakan operator AND.
- [ ] Menggunakan operator OR (`-o`).
- [ ] Menggunakan operator NOT (`-not` atau `\!`).
- [ ] Mencari file berdasarkan permission dengan `-perm`.
- [ ] Memahami exact permission matching.
- [ ] Memahami minimum permission matching.
- [ ] Memahami any permission matching.
- [ ] Memahami penerapan `find` dalam Linux System Administration.

## 14. Referensi

- KodeKloud — Linux Foundation Certified System Administrator (LFCS).
- KodeKloud — Search for Files.
- Linux Manual — [find(1)](https://man7.org/linux/man-pages/man1/find.1.html)

## 15. Source Notes

Materi utama README ini disusun berdasarkan dokumentasi KodeKloud **Search for Files**.

**Catatan transcript:**

Transcript yang tersedia pada sumber sebelumnya membahas lesson **List, Set and Change Standard File Permissions**, bukan **Search for Files**.

Oleh karena itu, pembahasan transcript permission tidak digabungkan ke dalam README ini agar materi tetap sesuai dengan topik lesson.

---

**Course:** Linux Foundation Certified System Administrator (LFCS)  
**Topic:** Search for Files  
**Category:** Linux Administration / Filesystem Management  
**Main Command:** `find`