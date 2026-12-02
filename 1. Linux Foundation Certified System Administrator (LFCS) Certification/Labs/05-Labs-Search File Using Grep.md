# Lab: Search File Using Grep

> **Level:** Beginner – Intermediate  
> **Category:** Linux Administration / Text Processing  
> **Duration:** 60–90 minutes  
> **Environment:** KodeKloud Linux Playground / Ubuntu Linux  
> **Source:** KodeKloud — Linux Foundation Certified System Administrator (LFCS)  
> **Related Topic:** Search File Using Grep

---

## 1. Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Memahami penggunaan command `grep`.
2. Mencari text atau pattern di dalam file.
3. Memahami perbedaan case-sensitive dan case-insensitive search.
4. Menggunakan option `-i` untuk mengabaikan perbedaan huruf besar dan kecil.
5. Melakukan recursive search menggunakan option `-r`.
6. Menggabungkan option `-r` dan `-i`.
7. Menggunakan `sudo` untuk mencari text pada restricted files.
8. Menggunakan `--color` untuk menampilkan hasil pencarian dengan warna.
9. Menggunakan option `-v` untuk membalik hasil pencarian.
10. Menggunakan option `-w` untuk mencari whole word.
11. Menggunakan option `-o` untuk menampilkan hanya bagian yang cocok.
12. Melakukan troubleshooting ketika hasil pencarian tidak sesuai.
13. Menggunakan `grep` untuk kebutuhan Linux Administration dan DevOps.

## 2. Skenario

Kamu bekerja sebagai Junior Linux System Administrator pada sebuah perusahaan yang menjalankan beberapa aplikasi internal di Linux server.

Senior Engineer meminta kamu melakukan investigation terhadap file konfigurasi aplikasi dan application logs.

Tim menemukan beberapa masalah:

- Developer kesulitan menemukan konfigurasi tertentu.
- Informasi konfigurasi menggunakan kombinasi huruf besar dan kecil.
- Beberapa konfigurasi tersebar di berbagai directory.
- Ada file yang hanya bisa dibaca oleh administrator.
- Tim membutuhkan cara untuk menemukan baris yang tidak mengandung keyword tertentu.
- Tim ingin mengekstrak keyword tertentu dari file konfigurasi.

Sebagai Linux Administrator, kamu diminta menggunakan `grep` untuk menyelesaikan investigation tersebut.

**Target akhir:**

```text
Linux Server
     |
     v
Application Directory
     |
     +-----------------------+
     |                       |
     v                       v
Configuration Files     Application Logs
     |                       |
     +-----------+-----------+
                 |
                 v
              GREP
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Search    Filter    Extract
       |         |         |
       +---------+---------+
                 |
                 v
          Investigation
             Result
```

Working directory:

```text
/tmp/grep-lab
```

## 3. Prasyarat

Sebelum memulai, pastikan:

- Linux Playground sudah tersedia.
- Terminal dapat digunakan.
- User memiliki akses `sudo`.
- Memahami basic Linux commands.
- Memahami konsep file dan directory.

### Periksa Environment

```bash
whoami
hostname
uname -a
```

Periksa akses administrator:

```bash
sudo -v
```

Periksa lokasi kerja:

```bash
pwd
```

### Command yang Digunakan

| Command / Option | Fungsi |
|---|---|
| `grep` | Mencari text atau pattern di dalam file |
| `-i` | Mengabaikan perbedaan uppercase dan lowercase |
| `-r` | Melakukan recursive search |
| `-v` | Menampilkan baris yang tidak cocok dengan pattern |
| `-w` | Mencocokkan whole word |
| `-o` | Menampilkan hanya bagian yang cocok |
| `--color` | Memberikan warna pada hasil pencarian |
| `sudo` | Menjalankan command dengan privileges administrator |
| `cat` | Membaca isi file |
| `mkdir` | Membuat directory |
| `touch` | Membuat file |
| `echo` | Menambahkan text |
| `find` | Memeriksa struktur file dan directory |
| `less` | Membaca file secara interaktif |

## 4. Arsitektur Lab

### Application Architecture

```mermaid
flowchart TD
    A["Linux Server"] --> B["/tmp/grep-lab"]
    B --> C["config/"]
    B --> D["logs/"]
    B --> E["reports/"]

    C --> F["application.conf"]
    C --> G["database.conf"]
    D --> H["application.log"]
    D --> I["security.log"]

    F --> J["grep Search"]
    G --> J
    H --> J
    I --> J

    J --> K["Matched Results"]
    J --> L["Filtered Results"]
    J --> M["Extracted Text"]
```

### Target Directory Structure

```text
/tmp/grep-lab/
│
├── config/
│   ├── application.conf
│   ├── database.conf
│   └── security.conf
│
├── logs/
│   ├── application.log
│   └── security.log
│
└── reports/
    └── investigation.txt
```

### Target Investigation

| File | Investigation |
|---|---|
| `application.conf` | Mencari konfigurasi aplikasi |
| `database.conf` | Mencari konfigurasi database |
| `security.conf` | Mencari security settings |
| `application.log` | Mencari application events |
| `security.log` | Mencari security events |
| `investigation.txt` | Menyimpan hasil investigation |

---

# 5. Task 1 — Prepare Lab Environment

## Objective

Mempersiapkan working directory dan file yang akan digunakan untuk melakukan pencarian menggunakan `grep`.

### Step 1: Check Current User

```bash
whoami
id
groups
```

Pastikan terminal dapat digunakan dan user memiliki akses yang diperlukan.

### Step 2: Create Working Directory

Buat struktur directory:

```bash
mkdir -p /tmp/grep-lab/config
mkdir -p /tmp/grep-lab/logs
mkdir -p /tmp/grep-lab/reports
```

### Step 3: Create Configuration Files

Buat application configuration:

```bash
cat <<'EOF' > /tmp/grep-lab/config/application.conf
APP_NAME=InternalApplication
APP_ENV=production
APP_PORT=8080
DEBUG=false
LOG_LEVEL=INFO
PASSWORD_POLICY=enabled
EOF
```

Buat database configuration:

```bash
cat <<'EOF' > /tmp/grep-lab/config/database.conf
DB_HOST=localhost
DB_PORT=3306
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=placeholder-value
DB_SSL=enabled
EOF
```

Buat security configuration:

```bash
cat <<'EOF' > /tmp/grep-lab/config/security.conf
AUTH_METHOD=password
PasswordAuthentication=yes
MFA_ENABLED=true
SESSION_TIMEOUT=30
ROOT_LOGIN=disabled
EOF
```

> [!WARNING]
> Nilai password pada lab hanya placeholder. Jangan pernah menggunakan credential production atau memasukkan password asli ke GitHub.

### Step 4: Create Application Log

```bash
cat <<'EOF' > /tmp/grep-lab/logs/application.log
2026-12-01 08:00:00 INFO Application started
2026-12-01 08:05:00 INFO Database connection established
2026-12-01 08:10:00 WARNING High memory usage detected
2026-12-01 08:15:00 ERROR Application connection timeout
2026-12-01 08:20:00 INFO Application health check passed
2026-12-01 08:25:00 ERROR Failed to process request
2026-12-01 08:30:00 INFO Application shutdown completed
EOF
```

### Step 5: Create Security Log

```bash
cat <<'EOF' > /tmp/grep-lab/logs/security.log
2026-12-01 09:00:00 INFO User login successful
2026-12-01 09:05:00 WARNING Failed password attempt
2026-12-01 09:10:00 ERROR Unauthorized access detected
2026-12-01 09:15:00 INFO Password policy updated
2026-12-01 09:20:00 WARNING Multiple failed login attempts
2026-12-01 09:25:00 INFO Security scan completed
EOF
```

### Step 6: Create Report File

```bash
touch /tmp/grep-lab/reports/investigation.txt
```

### Step 7: Inspect Directory Structure

```bash
find /tmp/grep-lab -maxdepth 3 -type f
```

### Expected Result

```text
/tmp/grep-lab/config/application.conf
/tmp/grep-lab/config/database.conf
/tmp/grep-lab/config/security.conf
/tmp/grep-lab/logs/application.log
/tmp/grep-lab/logs/security.log
/tmp/grep-lab/reports/investigation.txt
```

### Verification

Periksa isi configuration:

```bash
cat /tmp/grep-lab/config/application.conf
```

Periksa application logs:

```bash
cat /tmp/grep-lab/logs/application.log
```

### Checkpoint

- [ ] Working directory berhasil dibuat.
- [ ] Directory `config` berhasil dibuat.
- [ ] Directory `logs` berhasil dibuat.
- [ ] Directory `reports` berhasil dibuat.
- [ ] Configuration files berhasil dibuat.
- [ ] Application logs berhasil dibuat.
- [ ] Security logs berhasil dibuat.
- [ ] Directory structure berhasil diverifikasi.

---

# 6. Task 2 — Search Text Using Basic Grep

## Objective

Memahami basic syntax dan menggunakan `grep` untuk mencari keyword tertentu di dalam file.

### Step 1: Understand Grep Syntax

Format dasar:

```bash
grep [options] 'search-pattern' [file]
```

Keterangan:

| Component | Fungsi |
|---|---|
| `grep` | Command untuk pencarian |
| `options` | Parameter tambahan |
| `search-pattern` | Text yang ingin dicari |
| `file` | File yang akan diperiksa |

Biasakan menggunakan single quotes pada search pattern agar Bash tidak menginterpretasikan karakter khusus secara tidak diinginkan.

### Step 2: Search Application Name

Jalankan:

```bash
grep 'APP_NAME' /tmp/grep-lab/config/application.conf
```

### Expected Output

```text
APP_NAME=InternalApplication
```

### Step 3: Search Application Port

```bash
grep 'APP_PORT' /tmp/grep-lab/config/application.conf
```

Expected output:

```text
APP_PORT=8080
```

### Step 4: Search Database Configuration

```bash
grep 'DB_HOST' /tmp/grep-lab/config/database.conf
```

Expected output:

```text
DB_HOST=localhost
```

### Step 5: Search Error in Application Logs

```bash
grep 'ERROR' /tmp/grep-lab/logs/application.log
```

Expected output:

```text
2026-12-01 08:15:00 ERROR Application connection timeout
2026-12-01 08:25:00 ERROR Failed to process request
```

### Step 6: Search Warning in Security Logs

```bash
grep 'WARNING' /tmp/grep-lab/logs/security.log
```

Expected output:

```text
2026-12-01 09:05:00 WARNING Failed password attempt
2026-12-01 09:20:00 WARNING Multiple failed login attempts
```

### Step 7: Verify File Content

```bash
cat /tmp/grep-lab/logs/application.log
```

Bandingkan hasil `cat` dengan hasil `grep`.

### Analisis

`cat` menampilkan seluruh isi file, sedangkan `grep` hanya menampilkan baris yang cocok dengan pattern.

### Checkpoint

- [ ] Berhasil mencari `APP_NAME`.
- [ ] Berhasil mencari `APP_PORT`.
- [ ] Berhasil mencari `DB_HOST`.
- [ ] Berhasil mencari `ERROR`.
- [ ] Berhasil mencari `WARNING`.
- [ ] Memahami basic syntax `grep`.

---

# 7. Task 3 — Perform Case-Sensitive and Case-Insensitive Search

## Objective

Memahami bahwa pencarian `grep` secara default bersifat case-sensitive dan menggunakan `-i` untuk mengabaikan perbedaan huruf besar dan kecil.

### Step 1: Search Lowercase Password

```bash
grep 'password' /tmp/grep-lab/config/security.conf
```

Perhatikan hasil pencarian.

### Step 2: Search Uppercase Password

```bash
grep 'PASSWORD' /tmp/grep-lab/config/security.conf
```

Perhatikan apakah hasilnya sama dengan pencarian sebelumnya.

### Step 3: Search Using Different Capitalization

```bash
grep 'Password' /tmp/grep-lab/config/security.conf
```

### Step 4: Perform Case-Insensitive Search

Gunakan option `-i`:

```bash
grep -i 'password' /tmp/grep-lab/config/security.conf
```

### Expected Output

```text
AUTH_METHOD=password
PasswordAuthentication=yes
```

### Step 5: Search Password in Security Logs

```bash
grep -i 'password' /tmp/grep-lab/logs/security.log
```

Expected output:

```text
2026-12-01 09:05:00 WARNING Failed password attempt
2026-12-01 09:15:00 INFO Password policy updated
```

### Step 6: Compare Results

Bandingkan:

```bash
grep 'password' /tmp/grep-lab/logs/security.log
```

Dengan:

```bash
grep -i 'password' /tmp/grep-lab/logs/security.log
```

### Analisis

- Tanpa `-i`, pencarian membedakan uppercase dan lowercase.
- Dengan `-i`, pencarian mengabaikan perbedaan uppercase dan lowercase.
- Case-insensitive search berguna ketika format penulisan keyword tidak konsisten.

### Checkpoint

- [ ] Berhasil melakukan case-sensitive search.
- [ ] Berhasil melakukan case-insensitive search.
- [ ] Memahami fungsi option `-i`.
- [ ] Memahami perbedaan output kedua pencarian.

---

# 8. Task 4 — Perform Recursive Search Using Grep

## Objective

Mencari keyword di seluruh file dalam sebuah directory dan subdirectory menggunakan option `-r`.

### Step 1: Search Error in a Single File

```bash
grep 'ERROR' /tmp/grep-lab/logs/application.log
```

### Step 2: Search Across the Logs Directory

```bash
grep -r 'ERROR' /tmp/grep-lab/logs/
```

### Expected Output

```text
/tmp/grep-lab/logs/application.log:2026-12-01 08:15:00 ERROR Application connection timeout
/tmp/grep-lab/logs/application.log:2026-12-01 08:25:00 ERROR Failed to process request
```

### Step 3: Search Password Across Configuration Directory

```bash
grep -r 'password' /tmp/grep-lab/config/
```

### Step 4: Combine Recursive and Case-Insensitive Search

Gunakan:

```bash
grep -ri 'password' /tmp/grep-lab/
```

### Expected Result

Hasil pencarian dapat berasal dari beberapa file, misalnya:

```text
/tmp/grep-lab/config/application.conf:PASSWORD_POLICY=enabled
/tmp/grep-lab/config/database.conf:DB_PASSWORD=placeholder-value
/tmp/grep-lab/config/security.conf:AUTH_METHOD=password
/tmp/grep-lab/config/security.conf:PasswordAuthentication=yes
/tmp/grep-lab/logs/security.log:2026-12-01 09:05:00 WARNING Failed password attempt
/tmp/grep-lab/logs/security.log:2026-12-01 09:15:00 INFO Password policy updated
```

### Step 5: Search INFO Across All Lab Files

```bash
grep -r 'INFO' /tmp/grep-lab/
```

### Step 6: Understand Recursive Output

Perhatikan bahwa output recursive search menampilkan:

```text
filename:matched-line
```

Dengan demikian, kita dapat mengetahui file tempat keyword ditemukan.

### Checkpoint

- [ ] Berhasil melakukan pencarian pada satu file.
- [ ] Berhasil melakukan recursive search.
- [ ] Berhasil menggabungkan `-r` dan `-i`.
- [ ] Berhasil mencari keyword pada seluruh lab directory.
- [ ] Memahami informasi filename pada hasil recursive search.

---

# 9. Task 5 — Search Restricted Files Using Sudo

## Objective

Memahami permission error saat melakukan pencarian dan menggunakan `sudo` untuk membaca file yang dibatasi.

### Step 1: Create Restricted Directory

```bash
sudo mkdir -p /tmp/grep-lab/restricted
```

### Step 2: Create Restricted Configuration File

```bash
sudo sh -c 'cat <<EOF > /tmp/grep-lab/restricted/admin.conf
ADMIN_USER=root
ADMIN_PASSWORD=placeholder-value
ACCESS_LEVEL=restricted
SECURITY_MODE=enabled
EOF'
```

### Step 3: Set Restricted Permissions

```bash
sudo chmod 700 /tmp/grep-lab/restricted
sudo chmod 600 /tmp/grep-lab/restricted/admin.conf
```

### Step 4: Inspect Permissions

```bash
ls -ld /tmp/grep-lab/restricted
ls -l /tmp/grep-lab/restricted/
```

Expected permission:

```text
drwx------ ... /tmp/grep-lab/restricted
-rw------- ... admin.conf
```

### Step 5: Attempt Search Without Sudo

```bash
grep -ri 'ACCESS_LEVEL' /tmp/grep-lab/restricted/
```

Expected result:

```text
Permission denied
```

Pesan tersebut muncul karena user biasa tidak mempunyai permission untuk membaca file atau menelusuri directory.

### Step 6: Search Using Sudo

```bash
sudo grep -ri 'ACCESS_LEVEL' /tmp/grep-lab/restricted/
```

Expected output:

```text
/tmp/grep-lab/restricted/admin.conf:ACCESS_LEVEL=restricted
```

### Step 7: Force Colored Output

```bash
sudo grep -ri --color 'ACCESS_LEVEL' /tmp/grep-lab/restricted/
```

Option `--color` digunakan untuk memaksa grep menampilkan highlight pada bagian yang cocok.

### Step 8: Verify Permissions Again

```bash
ls -ld /tmp/grep-lab/restricted
ls -l /tmp/grep-lab/restricted/admin.conf
```

### Analisis

`sudo` memberikan privileges administrator untuk menjalankan pencarian terhadap file yang tidak dapat dibaca oleh user biasa.

Gunakan `sudo` hanya ketika memang diperlukan. Jangan mengubah permission file sistem hanya agar pencarian berhasil.

### Checkpoint

- [ ] Restricted directory berhasil dibuat.
- [ ] Restricted file berhasil dibuat.
- [ ] Permission directory berhasil diatur.
- [ ] Permission file berhasil diatur.
- [ ] Permission denied berhasil diamati.
- [ ] Pencarian menggunakan `sudo` berhasil.
- [ ] Memahami fungsi `--color`.

---

# 10. Task 6 — Invert Search Using Grep -v

## Objective

Menampilkan baris yang tidak mengandung pattern tertentu menggunakan option `-v`.

### Step 1: Display All Application Logs

```bash
cat /tmp/grep-lab/logs/application.log
```

### Step 2: Search Only ERROR Lines

```bash
grep 'ERROR' /tmp/grep-lab/logs/application.log
```

### Step 3: Invert the Search

Gunakan option `-v`:

```bash
grep -v 'ERROR' /tmp/grep-lab/logs/application.log
```

### Expected Output

```text
2026-12-01 08:00:00 INFO Application started
2026-12-01 08:05:00 INFO Database connection established
2026-12-01 08:10:00 WARNING High memory usage detected
2026-12-01 08:20:00 INFO Application health check passed
2026-12-01 08:30:00 INFO Application shutdown completed
```

### Step 4: Exclude INFO Logs

```bash
grep -v 'INFO' /tmp/grep-lab/logs/application.log
```

### Step 5: Invert Case-Insensitive Search

```bash
grep -vi 'error' /tmp/grep-lab/logs/application.log
```

### Step 6: Compare Results

| Command | Result |
|---|---|
| `grep 'ERROR' file` | Menampilkan baris yang mengandung ERROR |
| `grep -v 'ERROR' file` | Menampilkan baris yang tidak mengandung ERROR |
| `grep -vi 'error' file` | Mengabaikan case dan mengecualikan baris yang cocok |

### Analisis

Option `-v` membalik hasil pencarian. Ini berguna ketika administrator ingin mengecualikan jenis log tertentu dari investigation.

### Checkpoint

- [ ] Berhasil mencari baris ERROR.
- [ ] Berhasil mengecualikan baris ERROR.
- [ ] Berhasil mengecualikan baris INFO.
- [ ] Berhasil menggabungkan `-v` dan `-i`.
- [ ] Memahami fungsi invert search.

---

# 11. Task 7 — Match Whole Words Using Grep -w

## Objective

Mencari kata secara utuh dan membedakannya dari substring yang merupakan bagian dari kata lain.

### Step 1: Create Word Matching File

```bash
cat <<'EOF' > /tmp/grep-lab/config/word-test.conf
password
passwords
PasswordAuthentication
without-password
database-password
password-policy
EOF
```

### Step 2: Search Without Whole Word Option

```bash
grep -i 'password' /tmp/grep-lab/config/word-test.conf
```

Expected output:

```text
password
passwords
PasswordAuthentication
without-password
database-password
password-policy
```

### Step 3: Search Using Whole Word Option

```bash
grep -wi 'password' /tmp/grep-lab/config/word-test.conf
```

Expected output:

```text
password
without-password
```

### Step 4: Understand the Difference

| Text | Matched by `grep -wi 'password'`? | Explanation |
|---|---|---|
| `password` | Yes | Exact word |
| `passwords` | No | Diikuti huruf tambahan |
| `PasswordAuthentication` | No | Bagian dari kata lebih panjang |
| `without-password` | Yes | Hyphen merupakan batas kata |
| `database-password` | Yes | Hyphen merupakan batas kata |
| `password-policy` | Yes | Hyphen merupakan batas kata |

### Step 5: Test Another Whole Word Search

```bash
grep -w 'INFO' /tmp/grep-lab/logs/application.log
```

Expected output:

```text
2026-12-01 08:00:00 INFO Application started
2026-12-01 08:05:00 INFO Database connection established
2026-12-01 08:20:00 INFO Application health check passed
2026-12-01 08:30:00 INFO Application shutdown completed
```

### Analisis

Option `-w` membatasi pencarian pada whole word.

Perhatikan bahwa tanda baca seperti hyphen dapat menjadi batas kata. Karena itu, `without-password` masih dapat cocok dengan pencarian whole word `password`.

### Checkpoint

- [ ] Berhasil mencari substring tanpa `-w`.
- [ ] Berhasil mencari whole word dengan `-w`.
- [ ] Memahami perbedaan kata utuh dan substring.
- [ ] Memahami perilaku hyphen sebagai batas kata.

---

# 12. Task 8 — Display Only Matching Portions Using Grep -o

## Objective

Menampilkan hanya bagian text yang cocok dengan pattern menggunakan option `-o`.

### Step 1: Search Password Normally

```bash
grep -i 'password' /tmp/grep-lab/config/security.conf
```

Secara default, grep menampilkan seluruh baris yang cocok.

### Step 2: Display Only Matching Text

```bash
grep -oi 'password' /tmp/grep-lab/config/security.conf
```

Expected output:

```text
password
Password
```

### Step 3: Extract ERROR Keyword

```bash
grep -o 'ERROR' /tmp/grep-lab/logs/application.log
```

Expected output:

```text
ERROR
ERROR
```

### Step 4: Extract INFO Keyword

```bash
grep -o 'INFO' /tmp/grep-lab/logs/application.log
```

Expected output:

```text
INFO
INFO
INFO
INFO
```

### Step 5: Extract Matching Text from Recursive Search

```bash
grep -rio 'password' /tmp/grep-lab/config/
```

### Step 6: Compare Normal Search and Only Matching

Normal search:

```bash
grep -i 'password' /tmp/grep-lab/config/security.conf
```

Only matching:

```bash
grep -oi 'password' /tmp/grep-lab/config/security.conf
```

### Analisis

| Option | Output |
|---|---|
| Default | Seluruh baris yang cocok |
| `-o` | Hanya bagian yang cocok |
| `-oi` | Hanya bagian yang cocok tanpa membedakan uppercase dan lowercase |

Option `-o` berguna ketika hasil pencarian akan diproses lebih lanjut oleh command lain.

### Checkpoint

- [ ] Berhasil menampilkan seluruh matched line.
- [ ] Berhasil menampilkan hanya matched text.
- [ ] Berhasil mengekstrak keyword ERROR.
- [ ] Berhasil mengekstrak keyword INFO.
- [ ] Memahami fungsi option `-o`.

---

# 13. Task 9 — Negative Test: Grep Investigation

## Objective

Melakukan troubleshooting ketika pencarian tidak memberikan hasil sesuai ekspektasi.

### Scenario

Developer melaporkan bahwa konfigurasi `PasswordAuthentication` tidak ditemukan.

Sebagai administrator, kamu diminta melakukan investigation tanpa mengubah file konfigurasi.

### Step 1: Inspect Configuration File

```bash
cat /tmp/grep-lab/config/security.conf
```

### Step 2: Perform Incorrect Case-Sensitive Search

```bash
grep 'passwordauthentication' /tmp/grep-lab/config/security.conf
```

Perhatikan hasilnya.

### Step 3: Investigate the Case Difference

```bash
grep -i 'passwordauthentication' /tmp/grep-lab/config/security.conf
```

Expected output:

```text
PasswordAuthentication=yes
```

### Step 4: Test Whole Word Matching

```bash
grep -wi 'password' /tmp/grep-lab/config/security.conf
```

Bandingkan dengan:

```bash
grep -i 'password' /tmp/grep-lab/config/security.conf
```

### Step 5: Investigate Recursive Search

Cari keyword `MFA` pada seluruh configuration directory:

```bash
grep -r 'MFA' /tmp/grep-lab/config/
```

Expected output:

```text
/tmp/grep-lab/config/security.conf:MFA_ENABLED=true
```

### Step 6: Investigate Restricted File

Coba:

```bash
grep -r 'ADMIN_USER' /tmp/grep-lab/restricted/
```

Jika muncul `Permission denied`, lakukan:

```bash
sudo grep -ri --color 'ADMIN_USER' /tmp/grep-lab/restricted/
```

### Step 7: Record Investigation Result

Simpan hasil pencarian ke report file:

```bash
grep -ri 'password' /tmp/grep-lab/config/ > /tmp/grep-lab/reports/investigation.txt
```

Periksa hasilnya:

```bash
cat /tmp/grep-lab/reports/investigation.txt
```

### Expected Result

File report berisi baris konfigurasi yang cocok dengan keyword `password`.

### Step 8: Investigate an Empty Result

Jalankan:

```bash
grep 'NOT_EXISTING_KEYWORD' /tmp/grep-lab/config/application.conf
```

Tidak ada output karena pattern tidak ditemukan.

Periksa exit status:

```bash
echo $?
```

Expected output:

```text
1
```

Exit status `1` menunjukkan tidak ada baris yang cocok. Exit status `0` menunjukkan terdapat hasil yang cocok.

### Checkpoint

- [ ] Berhasil menemukan masalah case-sensitive search.
- [ ] Berhasil memperbaiki pencarian menggunakan `-i`.
- [ ] Berhasil membandingkan whole word dan substring.
- [ ] Berhasil melakukan recursive search.
- [ ] Berhasil menangani permission denied.
- [ ] Berhasil menyimpan hasil pencarian ke report.
- [ ] Memahami hasil pencarian kosong.

---

# 14. Task 10 — Final Investigation Challenge

## Objective

Menggabungkan seluruh kemampuan `grep` untuk melakukan investigation sederhana seperti seorang Linux System Administrator.

### Scenario

Senior Engineer meminta kamu menyelidiki beberapa hal pada server:

1. Cari seluruh konfigurasi yang berkaitan dengan password.
2. Cari semua application errors.
3. Cari semua baris yang tidak mengandung ERROR.
4. Cari konfigurasi authentication tanpa memperhatikan uppercase atau lowercase.
5. Tampilkan hanya keyword ERROR.
6. Cari konfigurasi administrator pada restricted directory.
7. Simpan hasil investigation ke dalam report.

### Investigation 1: Find Password Configuration

```bash
grep -ri 'password' /tmp/grep-lab/config/
```

### Investigation 2: Find All Application Errors

```bash
grep -r 'ERROR' /tmp/grep-lab/logs/
```

### Investigation 3: Exclude Error Messages

```bash
grep -v 'ERROR' /tmp/grep-lab/logs/application.log
```

### Investigation 4: Find Authentication Configuration

```bash
grep -ri 'authentication' /tmp/grep-lab/config/
```

### Investigation 5: Extract Error Keywords

```bash
grep -ro 'ERROR' /tmp/grep-lab/logs/
```

### Investigation 6: Search Restricted Administrator Configuration

```bash
sudo grep -ri --color 'ADMIN' /tmp/grep-lab/restricted/
```

### Investigation 7: Save Password Investigation

```bash
grep -ri 'password' /tmp/grep-lab/config/ > /tmp/grep-lab/reports/password-report.txt
```

### Investigation 8: Save Error Investigation

```bash
grep -r 'ERROR' /tmp/grep-lab/logs/ > /tmp/grep-lab/reports/error-report.txt
```

### Investigation 9: Inspect Reports

```bash
ls -l /tmp/grep-lab/reports/
```

Periksa hasilnya:

```bash
cat /tmp/grep-lab/reports/password-report.txt
cat /tmp/grep-lab/reports/error-report.txt
```

### Final Verification

```bash
find /tmp/grep-lab -maxdepth 3 -type f
```

### Checkpoint

- [ ] Password configuration berhasil ditemukan.
- [ ] Application errors berhasil ditemukan.
- [ ] Baris selain ERROR berhasil ditampilkan.
- [ ] Authentication configuration berhasil ditemukan.
- [ ] Keyword ERROR berhasil diekstrak.
- [ ] Restricted administrator configuration berhasil ditemukan.
- [ ] Password report berhasil dibuat.
- [ ] Error report berhasil dibuat.
- [ ] Final investigation selesai.

---

# 15. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Tidak ada output | Pattern tidak ditemukan | Periksa keyword dan isi file |
| Hasil pencarian tidak lengkap | Case-sensitive search | Gunakan `-i` |
| Permission denied | User tidak dapat membaca file | Gunakan `sudo` jika diperlukan |
| Terlalu banyak hasil | Recursive search pada directory besar | Batasi target directory |
| Substring ikut ditemukan | Pencarian tanpa whole word | Gunakan `-w` |
| Output terlalu panjang | Seluruh matched line ditampilkan | Gunakan `-o` jika hanya perlu bagian yang cocok |
| Warna tidak muncul | Output tidak menggunakan color | Gunakan `--color` |
| Hasil berbeda dari ekspektasi | Pattern atau kapitalisasi tidak sesuai | Periksa kembali pattern |

### Useful Investigation Commands

```bash
cat /path/to/file
```

```bash
grep 'keyword' /path/to/file
```

```bash
grep -i 'keyword' /path/to/file
```

```bash
grep -ri 'keyword' /path/to/directory/
```

```bash
sudo grep -ri --color 'keyword' /etc/
```

```bash
grep -v 'keyword' /path/to/file
```

```bash
grep -wi 'keyword' /path/to/file
```

```bash
grep -oi 'keyword' /path/to/file
```

---

# 16. Cheat Sheet

| Command | Fungsi |
|---|---|
| `grep 'text' file` | Mencari text |
| `grep -i 'text' file` | Case-insensitive search |
| `grep -r 'text' directory/` | Recursive search |
| `grep -ri 'text' directory/` | Recursive dan case-insensitive |
| `sudo grep -ri 'text' /etc/` | Mencari restricted system files |
| `grep --color 'text' file` | Highlight hasil pencarian |
| `grep -v 'text' file` | Menampilkan baris yang tidak cocok |
| `grep -w 'text' file` | Whole word matching |
| `grep -o 'text' file` | Menampilkan hanya bagian yang cocok |
| `grep -oi 'text' file` | Only matching dan case-insensitive |

### Important Concepts

| Concept | Penjelasan |
|---|---|
| Pattern | Text yang ingin dicari |
| Case-sensitive | Membedakan uppercase dan lowercase |
| Recursive | Pencarian pada directory dan subdirectory |
| Invert search | Menampilkan baris yang tidak cocok |
| Whole word | Mencocokkan kata secara utuh |
| Only matching | Menampilkan bagian yang cocok saja |
| Permission denied | User tidak mempunyai akses untuk membaca file |

---

# 17. Additional Challenge

## Challenge 1 — Find All Security Events

Cari semua baris yang mengandung keyword `security` tanpa memperhatikan huruf besar dan kecil.

**Hint:**

Gunakan option untuk case-insensitive search.

<details>
<summary>Show Solution</summary>

```bash
grep -ri 'security' /tmp/grep-lab/
```

</details>

## Challenge 2 — Exclude INFO Events

Tampilkan seluruh baris application log selain INFO.

<details>
<summary>Show Solution</summary>

```bash
grep -v 'INFO' /tmp/grep-lab/logs/application.log
```

</details>

## Challenge 3 — Extract Only Warning Events

Tampilkan hanya keyword WARNING dari seluruh log files.

<details>
<summary>Show Solution</summary>

```bash
grep -ro 'WARNING' /tmp/grep-lab/logs/
```

</details>

## Challenge 4 — Search Exact Password Word

Cari whole word `password` tanpa membedakan uppercase dan lowercase.

<details>
<summary>Show Solution</summary>

```bash
grep -wi 'password' /tmp/grep-lab/config/security.conf
```

</details>

## Challenge 5 — Search Restricted Files

Cari semua konfigurasi yang mengandung keyword `ADMIN` pada restricted directory.

<details>
<summary>Show Solution</summary>

```bash
sudo grep -ri --color 'ADMIN' /tmp/grep-lab/restricted/
```

</details>

---

# 18. Cleanup

## Objective

Menghapus seluruh file dan directory yang dibuat selama lab setelah semua hasil berhasil diverifikasi.

> [!WARNING]
> Pastikan path yang akan dihapus benar. Jangan menjalankan command cleanup pada directory lain atau directory sistem.

### Step 1: Inspect Lab Directory

```bash
find /tmp/grep-lab -maxdepth 3 -print
```

### Step 2: Remove Lab Directory

```bash
sudo rm -r /tmp/grep-lab
```

### Step 3: Verify Cleanup

```bash
ls -ld /tmp/grep-lab
```

Expected result:

```text
No such file or directory
```

### Checkpoint

- [ ] Hasil investigation sudah diperiksa.
- [ ] Report sudah diperiksa.
- [ ] Lab directory berhasil dihapus.
- [ ] Cleanup berhasil diverifikasi.

---

# 19. Screenshot Documentation Guide

Screenshot harus diambil dari terminal setelah command berhasil dijalankan.

Pastikan screenshot menampilkan command dan output yang relevan. Hindari screenshot yang hanya menampilkan terminal kosong atau output yang terpotong.

| No. | Screenshot | Command / Aktivitas | Bagian yang Harus Terlihat |
|---|---|---|---|
| 1 | Environment Check | `whoami`, `hostname`, `uname -a` | User, hostname, dan informasi OS |
| 2 | Lab Directory | `find /tmp/grep-lab -maxdepth 3 -type f` | Struktur file lab |
| 3 | Basic Grep | `grep 'ERROR' application.log` | Command dan hasil pencarian ERROR |
| 4 | Case-Insensitive Search | `grep -i 'password' security.conf` | Hasil pencarian password |
| 5 | Recursive Search | `grep -ri 'password' /tmp/grep-lab/` | Filename dan matched lines |
| 6 | Restricted Search | Percobaan tanpa sudo dan dengan sudo | Permission denied dan hasil pencarian administrator |
| 7 | Invert Search | `grep -v 'ERROR' application.log` | Baris yang tidak mengandung ERROR |
| 8 | Whole Word | `grep -wi 'password' word-test.conf` | Hasil whole word matching |
| 9 | Only Matching | `grep -oi 'password' security.conf` | Hanya bagian text yang cocok |
| 10 | Final Investigation | Seluruh command final investigation | Hasil pencarian utama |
| 11 | Investigation Reports | `cat` report files | Isi password dan error report |
| 12 | Cleanup | `ls -ld /tmp/grep-lab` | Konfirmasi directory sudah dihapus |

### Screenshot Naming Convention

```text
screenshots/
│
├── 01-environment-check.png
├── 02-lab-directory.png
├── 03-basic-grep.png
├── 04-case-insensitive-search.png
├── 05-recursive-search.png
├── 06-restricted-file-search.png
├── 07-invert-search.png
├── 08-whole-word-search.png
├── 09-only-matching.png
├── 10-final-investigation.png
├── 11-investigation-reports.png
└── 12-cleanup.png
```

---

# 20. Production Relevance

`grep` merupakan salah satu command penting dalam pekerjaan Linux System Administrator, DevOps Engineer, dan Site Reliability Engineer.

### 1. Application Troubleshooting

Mencari error pada application logs:

```bash
grep 'ERROR' /var/log/application.log
```

### 2. Security Investigation

Mencari aktivitas authentication:

```bash
sudo grep -ri 'password' /etc/ssh/
```

### 3. Configuration Investigation

Mencari konfigurasi tertentu:

```bash
grep -i 'port' /etc/ssh/sshd_config
```

### 4. Recursive Configuration Search

Mencari konfigurasi di dalam directory:

```bash
grep -ri 'timeout' /etc/
```

### 5. Log Filtering

Mengecualikan pesan tertentu:

```bash
grep -v 'INFO' /var/log/application.log
```

> **Security Note:** Berhati-hatilah ketika mencari keyword seperti `password`, `token`, atau `secret` pada system files dan application logs. Hasil pencarian dapat mengandung sensitive information. Jangan menyalin hasil tersebut ke dokumentasi publik.

---

# 21. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan lab.

1. Apa fungsi utama command `grep`?
2. Apa syntax dasar command `grep`?
3. Mengapa search pattern disarankan menggunakan single quotes?
4. Apa perbedaan case-sensitive dan case-insensitive search?
5. Apa fungsi option `-i`?
6. Apa fungsi option `-r`?
7. Mengapa recursive search dapat menghasilkan `Permission denied`?
8. Mengapa kita menggunakan `sudo` untuk restricted files?
9. Apa fungsi option `-v`?
10. Apa perbedaan `grep -i` dan `grep -wi`?
11. Mengapa `without-password` masih dapat cocok dengan `grep -w 'password'`?
12. Apa fungsi option `-o`?
13. Kapan `grep -ri` berguna dalam pekerjaan DevOps?
14. Bagaimana `grep` membantu proses troubleshooting application logs?

---

# 22. Completion Checklist

## Environment

- [ ] Linux environment berhasil diperiksa.
- [ ] Sudo access berhasil diverifikasi.
- [ ] Lab directory berhasil dibuat.

## Basic Grep

- [ ] Basic search berhasil dilakukan.
- [ ] Case-sensitive search berhasil dilakukan.
- [ ] Case-insensitive search berhasil dilakukan.
- [ ] Recursive search berhasil dilakukan.
- [ ] Restricted file search berhasil dilakukan.

## Grep Options

- [ ] Option `-i` dipahami.
- [ ] Option `-r` dipahami.
- [ ] Option `-v` dipahami.
- [ ] Option `-w` dipahami.
- [ ] Option `-o` dipahami.
- [ ] Option `--color` dipahami.

## Investigation

- [ ] Negative test berhasil dilakukan.
- [ ] Permission denied berhasil diinvestigasi.
- [ ] Application errors berhasil ditemukan.
- [ ] Password configuration berhasil ditemukan.
- [ ] Investigation reports berhasil dibuat.

## Documentation

- [ ] Screenshot environment sudah diambil.
- [ ] Screenshot setiap fitur utama sudah diambil.
- [ ] Screenshot final investigation sudah diambil.
- [ ] Screenshot cleanup sudah diambil.
- [ ] Reflection questions sudah dijawab.

---

# 23. Final Notes

Pada lab ini saya mempelajari penggunaan `grep` untuk mencari dan memfilter text pada Linux.

Saya memahami bahwa `grep` dapat digunakan untuk:

- Mencari keyword di dalam file.
- Melakukan pencarian tanpa membedakan uppercase dan lowercase.
- Melakukan pencarian recursive pada directory.
- Membaca restricted files menggunakan administrator privileges.
- Menampilkan baris yang tidak cocok dengan pattern.
- Mencocokkan whole word.
- Mengekstrak hanya bagian text yang cocok.

Kemampuan ini sangat berguna untuk melakukan troubleshooting, configuration investigation, dan log analysis pada Linux server.

## Source Notes

**Primary Source:** KodeKloud — Linux Foundation Certified System Administrator (LFCS)

**Lesson:** Search File Using Grep

**Topics Covered:**

- Basic Grep Usage
- Case Sensitivity
- Recursive Search in Directories
- Using Sudo for Restricted Files
- Inverting the Search
- Matching Whole Words
- Displaying Only the Matched Portions

**Documentation:** KodeKloud lesson documentation.

**Video Transcript:** KodeKloud lesson transcript.

**Additional Lab Scenario:** Application configuration and log investigation created for hands-on practice.

**Note:** Expected outputs in this lab are examples. Hasil aktual dapat berbeda sesuai environment dan isi file.