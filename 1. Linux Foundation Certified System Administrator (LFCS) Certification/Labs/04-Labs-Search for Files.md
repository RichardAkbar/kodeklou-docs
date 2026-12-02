# Lab: Search for Files

> **Level:** Beginner – Intermediate  
> **Category:** Linux Administration / Filesystem Management  
> **Duration:** 60–90 minutes  
> **Environment:** KodeKloud Linux Playground / Ubuntu Linux  
> **Source:** KodeKloud — Linux Foundation Certified System Administrator (LFCS)  
> **Related Topic:** Linux File Searching and Filesystem Administration

---

## 1. Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Memahami fungsi command `find` pada Linux.
2. Mencari file dan directory berdasarkan nama.
3. Menggunakan `-name` dan `-iname`.
4. Menggunakan wildcard untuk pencarian file.
5. Mencari file berdasarkan ukuran menggunakan `-size`.
6. Mencari file berdasarkan waktu modifikasi menggunakan `-mtime` dan `-mmin`.
7. Memahami perbedaan `mtime` dan `ctime`.
8. Menggabungkan beberapa kondisi pencarian.
9. Menggunakan operator AND, OR, dan NOT.
10. Mencari file berdasarkan permissions menggunakan `-perm`.
11. Melakukan troubleshooting ketika file tidak ditemukan.
12. Melakukan filesystem audit menggunakan `find`.
13. Menggunakan `find` untuk kebutuhan Linux System Administration dan DevOps.

## 2. Skenario

Kamu bekerja sebagai Junior Linux System Administrator di sebuah perusahaan yang menjalankan aplikasi internal pada Linux Server.

Seiring berjalannya waktu, server menyimpan banyak file seperti:

- Application configuration.
- Application logs.
- Backup files.
- Deployment scripts.
- Temporary files.
- User documents.

Senior Engineer meminta kamu melakukan filesystem investigation karena beberapa file perlu ditemukan dan diperiksa.

Tugas kamu adalah mencari file berdasarkan nama, ukuran, waktu modifikasi, dan permissions tanpa harus memeriksa setiap directory secara manual.

Sebagai administrator, kamu harus mampu menggunakan `find` untuk melakukan pencarian secara efektif.

### Target Akhir

Kamu harus mampu:

- Menemukan file konfigurasi aplikasi.
- Menemukan file log berdasarkan nama.
- Menemukan file berukuran besar.
- Menemukan file yang baru dimodifikasi.
- Menemukan file dengan permissions tertentu.
- Menggabungkan beberapa kondisi pencarian.
- Menghasilkan laporan hasil pencarian.

Working directory:

```text
/tmp/find-lab
```

Target directory structure:

```text
/tmp/find-lab/
│
├── application/
│   ├── application.conf
│   ├── database.conf
│   ├── deployment.sh
│   └── backup/
│       ├── app-backup.tar
│       └── database-backup.sql
│
├── logs/
│   ├── application.log
│   ├── error.log
│   └── access.log
│
├── documents/
│   ├── report.txt
│   ├── notes.txt
│   └── README.md
│
├── scripts/
│   ├── deploy.sh
│   └── cleanup.sh
│
└── temporary/
    ├── temp1.tmp
    └── temp2.tmp
```

---

## 3. Prasyarat

Sebelum memulai, pastikan:

- Linux Playground sudah tersedia.
- Terminal dapat digunakan.
- Memahami command dasar Linux.
- Memahami filesystem hierarchy.
- Memiliki akses untuk membuat file dan directory.

### 3.1 Periksa Environment

```bash
whoami
hostname
pwd
uname -a
```

Periksa versi `find`:

```bash
find --version
```

Periksa filesystem:

```bash
df -T /tmp
```

### 3.2 Command yang Digunakan

| Command / Option | Fungsi |
|---|---|
| `find` | Mencari file dan directory |
| `-name` | Mencari berdasarkan nama |
| `-iname` | Mencari nama tanpa membedakan huruf besar dan kecil |
| `-type` | Membatasi jenis file |
| `-size` | Mencari berdasarkan ukuran |
| `-mtime` | Mencari berdasarkan waktu modifikasi dalam hari |
| `-mmin` | Mencari berdasarkan waktu modifikasi dalam menit |
| `-ctime` | Mencari berdasarkan waktu perubahan metadata |
| `-perm` | Mencari berdasarkan permissions |
| `-o` | Operator OR |
| `-not` | Operator NOT |
| `-maxdepth` | Membatasi kedalaman pencarian |
| `-exec` | Menjalankan command terhadap hasil pencarian |
| `mkdir` | Membuat directory |
| `touch` | Membuat file |
| `dd` | Membuat file dengan ukuran tertentu |
| `ls` | Melihat file dan directory |
| `stat` | Melihat metadata file |
| `du` | Memeriksa ukuran file dan directory |
| `date` | Memeriksa waktu sistem |

---

## 4. Arsitektur Lab

### 4.1 Filesystem Architecture

```mermaid
flowchart TD
    A["Linux Server"] --> B["/tmp/find-lab"]
    B --> C["application/"]
    B --> D["logs/"]
    B --> E["documents/"]
    B --> F["scripts/"]
    B --> G["temporary/"]

    C --> H["Configuration Files"]
    C --> I["Backup Files"]
    D --> J["Log Files"]
    E --> K["Document Files"]
    F --> L["Shell Scripts"]
    G --> M["Temporary Files"]
```

### 4.2 Search Workflow

```mermaid
flowchart TD
    A["Start Investigation"] --> B["Select Search Path"]
    B --> C["Choose Search Criteria"]
    C --> D{"Search Type"}
    D --> E["Filename"]
    D --> F["File Size"]
    D --> G["Modification Time"]
    D --> H["Permissions"]
    E --> I["Review Results"]
    F --> I
    G --> I
    H --> I
    I --> J["Verify with ls or stat"]
    J --> K["End"]
```

### 4.3 Target Directory Structure

```text
/tmp/find-lab/
├── application/
│   ├── application.conf
│   ├── database.conf
│   ├── deployment.sh
│   └── backup/
│       ├── app-backup.tar
│       └── database-backup.sql
├── logs/
│   ├── application.log
│   ├── error.log
│   └── access.log
├── documents/
│   ├── report.txt
│   ├── notes.txt
│   └── README.md
├── scripts/
│   ├── deploy.sh
│   └── cleanup.sh
└── temporary/
    ├── temp1.tmp
    └── temp2.tmp
```

---

# 5. Task 1 — Prepare Environment and Create Lab Directory

## Objective

Mempersiapkan Linux environment dan membuat working directory untuk seluruh praktik pencarian file.

### Step 1: Check Current User

```bash
whoami
id
groups
```

### Step 2: Check Hostname and Working Directory

```bash
hostname
pwd
uname -a
```

### Step 3: Check find Command

```bash
find --version
```

### Step 4: Create Working Directory

```bash
mkdir -p ~/find-lab
cd ~/find-lab
```

### Step 5: Verify Working Directory

```bash
pwd
ls -ld ~/find-lab
```

### Expected Result

Working directory berada di:

```text
/home/USER/find-lab
```

Nama user dan lokasi home dapat berbeda sesuai environment.

### Verification

```bash
test -d ~/find-lab && echo "Lab directory is ready"
```

Expected output:

```text
Lab directory is ready
```

### Checkpoint

- [ ] Environment berhasil diperiksa.
- [ ] User dan hostname berhasil diketahui.
- [ ] Command `find` tersedia.
- [ ] Working directory berhasil dibuat.
- [ ] Working directory berhasil diverifikasi.

---

# 6. Task 2 — Create Sample Files and Directory Structure

## Objective

Membuat file dan directory untuk digunakan sebagai objek pencarian pada task berikutnya.

### Step 1: Create Application Directories

```bash
mkdir -p ~/find-lab/application/backup
mkdir -p ~/find-lab/logs
mkdir -p ~/find-lab/documents
mkdir -p ~/find-lab/scripts
mkdir -p ~/find-lab/temporary
```

### Step 2: Create Application Configuration Files

```bash
touch ~/find-lab/application/application.conf
touch ~/find-lab/application/database.conf
```

Tambahkan isi konfigurasi:

```bash
cat > ~/find-lab/application/application.conf <<'EOF'
APP_NAME=InternalApplication
APP_ENV=production
APP_PORT=8080
EOF
```

```bash
cat > ~/find-lab/application/database.conf <<'EOF'
DB_HOST=localhost
DB_PORT=3306
DB_NAME=application_db
EOF
```

### Step 3: Create Backup Files

```bash
touch ~/find-lab/application/backup/app-backup.tar
touch ~/find-lab/application/backup/database-backup.sql
```

### Step 4: Create Log Files

```bash
touch ~/find-lab/logs/application.log
touch ~/find-lab/logs/error.log
touch ~/find-lab/logs/access.log
```

Tambahkan contoh isi log:

```bash
echo "Application started" > ~/find-lab/logs/application.log
echo "Database connection failed" > ~/find-lab/logs/error.log
echo "GET /health HTTP/1.1" > ~/find-lab/logs/access.log
```

### Step 5: Create Document Files

```bash
touch ~/find-lab/documents/report.txt
touch ~/find-lab/documents/notes.txt
touch ~/find-lab/documents/README.md
```

### Step 6: Create Shell Scripts

```bash
touch ~/find-lab/scripts/deploy.sh
touch ~/find-lab/scripts/cleanup.sh
touch ~/find-lab/application/deployment.sh
```

### Step 7: Create Temporary Files

```bash
touch ~/find-lab/temporary/temp1.tmp
touch ~/find-lab/temporary/temp2.tmp
```

### Step 8: Inspect Directory Structure

```bash
find ~/find-lab -print
```

### Expected Result

```text
/home/USER/find-lab
/home/USER/find-lab/application
/home/USER/find-lab/application/application.conf
/home/USER/find-lab/application/database.conf
/home/USER/find-lab/application/deployment.sh
/home/USER/find-lab/application/backup
/home/USER/find-lab/application/backup/app-backup.tar
/home/USER/find-lab/application/backup/database-backup.sql
/home/USER/find-lab/logs
/home/USER/find-lab/logs/application.log
/home/USER/find-lab/logs/error.log
/home/USER/find-lab/logs/access.log
/home/USER/find-lab/documents
/home/USER/find-lab/documents/report.txt
/home/USER/find-lab/documents/notes.txt
/home/USER/find-lab/documents/README.md
/home/USER/find-lab/scripts
/home/USER/find-lab/scripts/deploy.sh
/home/USER/find-lab/scripts/cleanup.sh
/home/USER/find-lab/temporary
/home/USER/find-lab/temporary/temp1.tmp
/home/USER/find-lab/temporary/temp2.tmp
```

### Verification

```bash
ls -R ~/find-lab
```

### Checkpoint

- [ ] Application directory berhasil dibuat.
- [ ] Backup directory berhasil dibuat.
- [ ] Logs directory berhasil dibuat.
- [ ] Documents directory berhasil dibuat.
- [ ] Scripts directory berhasil dibuat.
- [ ] Temporary directory berhasil dibuat.
- [ ] Seluruh sample files berhasil dibuat.

---

# 7. Task 3 — Search Files by Name Using -name

## Objective

Mencari file berdasarkan nama menggunakan `find` dan option `-name`.

### Step 1: Search for application.conf

```bash
find ~/find-lab -name "application.conf"
```

Expected output:

```text
/home/USER/find-lab/application/application.conf
```

### Step 2: Search for database.conf

```bash
find ~/find-lab -name "database.conf"
```

Expected output:

```text
/home/USER/find-lab/application/database.conf
```

### Step 3: Search for deployment.sh

```bash
find ~/find-lab -name "deployment.sh"
```

Expected output:

```text
/home/USER/find-lab/application/deployment.sh
```

### Step 4: Search for error.log

```bash
find ~/find-lab -name "error.log"
```

Expected output:

```text
/home/USER/find-lab/logs/error.log
```

### Step 5: Search Only Files

Gunakan `-type f` agar pencarian hanya menampilkan regular files.

```bash
find ~/find-lab -type f -name "application.conf"
```

### Step 6: Search Only Directories

Gunakan `-type d` untuk mencari directory.

```bash
find ~/find-lab -type d -name "backup"
```

Expected output:

```text
/home/USER/find-lab/application/backup
```

### Step 7: Search from a Specific Directory

```bash
find ~/find-lab/logs -name "*.log"
```

Expected output:

```text
/home/USER/find-lab/logs/application.log
/home/USER/find-lab/logs/error.log
/home/USER/find-lab/logs/access.log
```

Urutan hasil dapat berbeda.

### Verification

```bash
find ~/find-lab -type f -name "*.conf"
```

Expected result:

```text
application.conf
database.conf
```

Keduanya ditemukan pada application directory.

### Checkpoint

- [ ] Berhasil mencari file menggunakan `-name`.
- [ ] Berhasil mencari file berdasarkan nama lengkap.
- [ ] Berhasil mencari regular file menggunakan `-type f`.
- [ ] Berhasil mencari directory menggunakan `-type d`.
- [ ] Berhasil membatasi lokasi pencarian.

---

# 8. Task 4 — Search Files Using Wildcards and -iname

## Objective

Memahami penggunaan wildcard dan perbedaan `-name` dengan `-iname`.

### Step 1: Search All Log Files

```bash
find ~/find-lab -name "*.log"
```

Expected output:

```text
/home/USER/find-lab/logs/application.log
/home/USER/find-lab/logs/error.log
/home/USER/find-lab/logs/access.log
```

### Step 2: Search All Configuration Files

```bash
find ~/find-lab -name "*.conf"
```

### Step 3: Search All Shell Scripts

```bash
find ~/find-lab -name "*.sh"
```

### Step 4: Search All Text Files

```bash
find ~/find-lab -name "*.txt"
```

### Step 5: Create Uppercase Filename

```bash
touch ~/find-lab/documents/REPORT.TXT
```

### Step 6: Search Using -name

```bash
find ~/find-lab -name "*.txt"
```

Hasil pencarian `-name` bersifat case-sensitive.

File `REPORT.TXT` tidak cocok dengan pola `*.txt`.

### Step 7: Search Using -iname

```bash
find ~/find-lab -iname "*.txt"
```

`-iname` tidak membedakan huruf besar dan kecil.

Expected result mencakup:

```text
report.txt
notes.txt
REPORT.TXT
```

### Step 8: Search Names Containing a Keyword

```bash
find ~/find-lab -type f -name "*backup*"
```

Expected result:

```text
app-backup.tar
database-backup.sql
```

### Step 9: Search Files Starting with a Specific Prefix

```bash
find ~/find-lab -type f -name "app*"
```

### Step 10: Search Files with a Specific Extension

```bash
find ~/find-lab -type f -name "*.sh"
```

### Checkpoint

- [ ] Memahami wildcard `*`.
- [ ] Berhasil mencari file berdasarkan extension.
- [ ] Berhasil mencari nama dengan keyword tertentu.
- [ ] Memahami perbedaan `-name` dan `-iname`.
- [ ] Berhasil melakukan case-insensitive search.

---

# 9. Task 5 — Search Files Based on Size Using -size

## Objective

Mencari file berdasarkan ukuran menggunakan option `-size`.

### Step 1: Create Sample Files with Different Sizes

Buat file 1 MB:

```bash
dd if=/dev/zero of=~/find-lab/documents/small-file.dat bs=1M count=1
```

Buat file 5 MB:

```bash
dd if=/dev/zero of=~/find-lab/documents/medium-file.dat bs=1M count=5
```

Buat file 10 MB:

```bash
dd if=/dev/zero of=~/find-lab/documents/large-file.dat bs=1M count=10
```

### Step 2: Verify File Sizes

```bash
du -h ~/find-lab/documents/*.dat
```

### Step 3: Search Files Larger Than 1 MB

```bash
find ~/find-lab -type f -size +1M
```

Expected result mencakup:

```text
medium-file.dat
large-file.dat
```

### Step 4: Search Files Smaller Than 5 MB

```bash
find ~/find-lab -type f -size -5M
```

### Step 5: Search Files Equal to a Size Unit

```bash
find ~/find-lab -type f -size 1M
```

Catatan: `find -size` menggunakan satuan blok ukuran sesuai aturan implementasi `find`. Untuk GNU find, ukuran dalam satuan `M` dihitung dalam unit 1 MiB dan dibulatkan ke atas.

### Step 6: Search Files Larger Than 5 MB

```bash
find ~/find-lab -type f -size +5M
```

Expected result:

```text
large-file.dat
```

### Step 7: Search Files Larger Than 1 GB

```bash
find ~/find-lab -type f -size +1G
```

Tidak harus menghasilkan file karena sample lab tidak membuat file sebesar 1 GB.

### Step 8: Inspect Search Results

```bash
find ~/find-lab -type f -size +1M -exec ls -lh {} \;
```

### Verification

```bash
find ~/find-lab -type f -size +5M
```

Pastikan file berukuran lebih dari 5 MB ditemukan.

### Checkpoint

- [ ] Berhasil membuat sample files dengan ukuran berbeda.
- [ ] Memahami suffix `k`, `M`, dan `G`.
- [ ] Berhasil mencari file lebih besar dari ukuran tertentu.
- [ ] Berhasil mencari file lebih kecil dari ukuran tertentu.
- [ ] Memahami penggunaan `+` dan `-`.
- [ ] Berhasil memverifikasi ukuran hasil pencarian.

---

# 10. Task 6 — Search Files Based on Modification Time

## Objective

Mencari file berdasarkan waktu modifikasi menggunakan `-mtime` dan `-mmin`.

### Step 1: Create Test Files

```bash
touch ~/find-lab/documents/recent-file.txt
touch ~/find-lab/documents/old-file.txt
```

### Step 2: Inspect Modification Time

```bash
stat ~/find-lab/documents/recent-file.txt
```

Perhatikan bagian:

```text
Modify:
Change:
Access:
```

### Step 3: Search Files Modified Within the Last 24 Hours

```bash
find ~/find-lab -type f -mtime 0
```

`-mtime 0` mencari file dengan usia modifikasi kurang dari 24 jam berdasarkan periode 24 jam yang digunakan GNU find.

### Step 4: Search Files Modified More Than 24 Hours Ago

```bash
find ~/find-lab -type f -mtime +0
```

Hasil dapat kosong karena file lab baru dibuat.

### Step 5: Search Files Modified Within the Last 60 Minutes

```bash
find ~/find-lab -type f -mmin -60
```

### Step 6: Search Files Modified More Than 60 Minutes Ago

```bash
find ~/find-lab -type f -mmin +60
```

### Step 7: Update Modification Time

```bash
touch ~/find-lab/documents/recent-file.txt
```

### Step 8: Search Recently Modified File

```bash
find ~/find-lab -type f -mmin -5
```

Expected result mencakup:

```text
recent-file.txt
```

### Step 9: Verify Modification Time

```bash
stat ~/find-lab/documents/recent-file.txt
```

### Important Notes

| Option | Fungsi |
|---|---|
| `-mtime 0` | Usia modifikasi kurang dari 24 jam |
| `-mtime +0` | Usia modifikasi lebih dari satu periode 24 jam |
| `-mtime -1` | Usia modifikasi kurang dari satu periode 24 jam |
| `-mmin -5` | Dimodifikasi kurang dari sekitar 5 menit |
| `-mmin +60` | Usia modifikasi lebih dari satu periode 60 menit |

GNU `find` membulatkan usia file ke periode 24 jam atau 1 menit. Hasil pada implementasi lain dapat memiliki perbedaan.

### Checkpoint

- [ ] Memahami penggunaan `-mtime`.
- [ ] Memahami penggunaan `-mmin`.
- [ ] Berhasil mencari file yang baru dimodifikasi.
- [ ] Berhasil memeriksa modification time dengan `stat`.
- [ ] Memahami periode waktu yang digunakan oleh `find`.

---

# 11. Task 7 — Understand mtime and ctime

## Objective

Memahami perbedaan modification time (`mtime`) dan change time (`ctime`).

### Step 1: Inspect File Metadata

```bash
stat ~/find-lab/application/application.conf
```

Perhatikan:

```text
Access:
Modify:
Change:
Birth:
```

Tidak semua filesystem menampilkan Birth time.

### Step 2: Modify File Content

```bash
echo "APP_VERSION=1.0" >> ~/find-lab/application/application.conf
```

Periksa kembali:

```bash
stat ~/find-lab/application/application.conf
```

Perhatikan perubahan pada `Modify` dan `Change`.

### Step 3: Change File Permissions

```bash
chmod 600 ~/find-lab/application/application.conf
```

Periksa kembali:

```bash
stat ~/find-lab/application/application.conf
```

Perubahan permissions memperbarui metadata change time.

### Step 4: Search by Modification Time

```bash
find ~/find-lab -type f -mmin -5
```

### Step 5: Search by Change Time

```bash
find ~/find-lab -type f -cmin -5
```

### Perbedaan mtime dan ctime

| Timestamp | Arti |
|---|---|
| `mtime` | Waktu terakhir isi file dimodifikasi |
| `ctime` | Waktu terakhir metadata atau status inode berubah |
| `atime` | Waktu terakhir file diakses |

**Catatan:** `ctime` bukan creation time. Perubahan permission, ownership, atau metadata lainnya dapat memperbarui `ctime`.

### Verification

```bash
stat ~/find-lab/application/application.conf
```

### Checkpoint

- [ ] Memahami `mtime`.
- [ ] Memahami `ctime`.
- [ ] Memahami `atime`.
- [ ] Berhasil melihat timestamp menggunakan `stat`.
- [ ] Memahami bahwa `ctime` bukan creation time.

---

# 12. Task 8 — Search Files Using Multiple Conditions

## Objective

Menggabungkan beberapa kondisi pencarian menggunakan operator AND, OR, dan NOT.

### Step 1: Search Configuration Files

```bash
find ~/find-lab -type f -name "*.conf"
```

### Step 2: Search Log Files

```bash
find ~/find-lab -type f -name "*.log"
```

### Step 3: Combine Conditions Using AND

Secara default, beberapa expression pada `find` digabungkan menggunakan AND.

```bash
find ~/find-lab -type f -name "*.log" -size +0c
```

Artinya:

- File harus berupa regular file.
- Nama harus berakhiran `.log`.
- Ukurannya harus lebih besar dari 0 byte.

### Step 4: Combine Conditions Using OR

Gunakan `-o` untuk operator OR.

```bash
find ~/find-lab -type f \( -name "*.log" -o -name "*.conf" \)
```

Artinya mencari file yang:

- Berakhiran `.log`, atau
- Berakhiran `.conf`.

### Step 5: Search Files Excluding a Pattern

Gunakan `-not`.

```bash
find ~/find-lab -type f -not -name "*.log"
```

File yang memiliki extension `.log` tidak akan ditampilkan.

### Step 6: Use NOT with a Directory Name

```bash
find ~/find-lab -type f -not -path "*/backup/*"
```

Command tersebut mencari file tanpa memasukkan file yang berada di dalam directory `backup`.

### Step 7: Combine Multiple Conditions

```bash
find ~/find-lab -type f \
  \( -name "*.log" -o -name "*.conf" \) \
  -size +0c
```

### Verification

```bash
find ~/find-lab -type f \
  \( -name "*.log" -o -name "*.conf" \) \
  -size +0c
```

Pastikan hasil hanya berisi regular files yang memenuhi kondisi.

### Checkpoint

- [ ] Memahami AND pada `find`.
- [ ] Memahami operator OR menggunakan `-o`.
- [ ] Memahami operator NOT menggunakan `-not`.
- [ ] Berhasil menggabungkan beberapa kondisi.
- [ ] Memahami penggunaan tanda kurung dan escaping `\(` serta `\)`.

---

# 13. Task 9 — Search Files Based on Permissions Using -perm

## Objective

Mencari file berdasarkan permissions menggunakan option `-perm`.

### Step 1: Create Permission Test Files

```bash
touch ~/find-lab/scripts/script-600.sh
touch ~/find-lab/scripts/script-640.sh
touch ~/find-lab/scripts/script-755.sh
touch ~/find-lab/scripts/script-777.sh
```

### Step 2: Set Different Permissions

```bash
chmod 600 ~/find-lab/scripts/script-600.sh
chmod 640 ~/find-lab/scripts/script-640.sh
chmod 755 ~/find-lab/scripts/script-755.sh
chmod 777 ~/find-lab/scripts/script-777.sh
```

### Step 3: Verify Permissions

```bash
ls -l ~/find-lab/scripts/
```

### Step 4: Search Exact Permission 640

```bash
find ~/find-lab -type f -perm 640
```

`-perm 640` mencari file yang permissions-nya cocok secara exact.

### Step 5: Search Files with at Least Specified Permissions

```bash
find ~/find-lab -type f -perm -640
```

`-perm -640` mencari file yang memiliki seluruh permission bits yang ditentukan.

### Step 6: Search Files with Any Specified Permission Bits

```bash
find ~/find-lab -type f -perm /111
```

`-perm /111` mencari file yang memiliki setidaknya satu execute bit.

### Step 7: Search Files with World-Writable Permission

```bash
find ~/find-lab -type f -perm -0002
```

Command tersebut mencari file yang memiliki write permission untuk Others.

### Step 8: Search Files with World-Readable Permission

```bash
find ~/find-lab -type f -perm -0004
```

### Step 9: Inspect Results

```bash
find ~/find-lab -type f -perm /111 -exec ls -l {} \;
```

### Important Notes

| Expression | Fungsi |
|---|---|
| `-perm 640` | Exact permission match |
| `-perm -640` | Semua permission bits yang ditentukan harus tersedia |
| `-perm /111` | Salah satu execute bit tersedia |
| `-perm -0002` | Others memiliki write permission |
| `-perm -0004` | Others memiliki read permission |

Perilaku sintaks `-perm` dapat bergantung pada implementasi `find`. Contoh di atas mengikuti GNU find.

### Checkpoint

- [ ] Berhasil membuat file dengan permissions berbeda.
- [ ] Memahami exact permission.
- [ ] Memahami `-perm -MODE`.
- [ ] Memahami `-perm /MODE`.
- [ ] Berhasil mencari file dengan execute permission.
- [ ] Berhasil mencari file dengan world-writable permission.

---

# 14. Task 10 — Limit Search Depth and Execute Commands

## Objective

Mengontrol kedalaman pencarian dan menjalankan command terhadap hasil pencarian.

### Step 1: Search All Files

```bash
find ~/find-lab -type f
```

### Step 2: Limit Search to One Directory Level

```bash
find ~/find-lab -maxdepth 1 -type f
```

Hasil hanya mencakup file pada level teratas `find-lab`.

### Step 3: Limit Search to Two Levels

```bash
find ~/find-lab -maxdepth 2 -type f
```

### Step 4: Search Backup Directory

```bash
find ~/find-lab/application/backup -type f
```

### Step 5: Execute ls Against Search Results

```bash
find ~/find-lab -type f -name "*.log" -exec ls -lh {} \;
```

### Step 6: Execute stat Against Search Results

```bash
find ~/find-lab -type f -name "*.conf" -exec stat {} \;
```

### Step 7: Count Search Results

```bash
find ~/find-lab -type f -name "*.log" | wc -l
```

### Step 8: Save Search Results to a Report

```bash
find ~/find-lab -type f -name "*.log" > ~/find-lab/log-search-report.txt
```

Periksa hasil:

```bash
cat ~/find-lab/log-search-report.txt
```

### Verification

```bash
find ~/find-lab -maxdepth 2 -type f
```

### Checkpoint

- [ ] Memahami `-maxdepth`.
- [ ] Berhasil membatasi kedalaman pencarian.
- [ ] Berhasil menggunakan `-exec`.
- [ ] Berhasil memeriksa hasil menggunakan `ls`.
- [ ] Berhasil memeriksa metadata menggunakan `stat`.
- [ ] Berhasil menyimpan hasil pencarian ke file laporan.

---

# 15. Task 11 — Negative Test: Troubleshoot Missing Files

## Objective

Melakukan troubleshooting ketika file tidak ditemukan menggunakan `find`.

### Scenario

Senior Engineer melaporkan bahwa file `application.conf` tidak ditemukan pada saat proses investigation.

Kamu diminta mencari penyebabnya tanpa mengasumsikan file tersebut hilang.

### Step 1: Search with Incorrect Filename

Jalankan:

```bash
find ~/find-lab -name "Application.conf"
```

Expected result:

Tidak ada output karena pencarian menggunakan `-name` yang case-sensitive.

### Step 2: Investigate Using Case-Insensitive Search

```bash
find ~/find-lab -iname "Application.conf"
```

Expected result:

```text
/home/USER/find-lab/application/application.conf
```

### Step 3: Investigate Search Path

Coba pencarian dari directory yang salah:

```bash
find ~/find-lab/logs -name "application.conf"
```

Expected result:

Tidak ada output karena file tidak berada di `logs`.

### Step 4: Search from Correct Directory

```bash
find ~/find-lab -name "application.conf"
```

### Step 5: Investigate File Type

```bash
find ~/find-lab -type d -name "application.conf"
```

Expected result:

Tidak ada output karena `application.conf` merupakan regular file, bukan directory.

### Step 6: Search with Correct File Type

```bash
find ~/find-lab -type f -name "application.conf"
```

### Step 7: Investigate Using ls

```bash
ls -l ~/find-lab/application/
```

### Investigation Result

| Check | Result |
|---|---|
| Filename | application.conf |
| Case-sensitive search | Tidak menemukan file |
| Case-insensitive search | File ditemukan |
| Search path | Harus menggunakan parent directory yang tepat |
| File type | Regular file |
| Root cause | Search criteria tidak sesuai |
| Resolution | Perbaiki nama, path, dan file type |

### Checkpoint

- [ ] Negative test berhasil dilakukan.
- [ ] Memahami case-sensitive search.
- [ ] Berhasil mengidentifikasi path yang salah.
- [ ] Berhasil mengidentifikasi file type yang salah.
- [ ] Berhasil memperbaiki pencarian.
- [ ] File berhasil ditemukan kembali.

---

# 16. Task 12 — Production Scenario: Find Large and Recently Modified Logs

## Objective

Melakukan filesystem investigation seperti yang dilakukan Linux System Administrator dalam production environment.

### Scenario

Server aplikasi mengalami masalah disk usage.

Senior Engineer meminta kamu:

1. Mencari file log.
2. Mengidentifikasi file log berukuran besar.
3. Menemukan file yang baru dimodifikasi.
4. Memeriksa metadata file.
5. Menyimpan hasil investigation.

### Step 1: Search All Log Files

```bash
find ~/find-lab -type f -name "*.log"
```

### Step 2: Create a Large Log File

```bash
dd if=/dev/zero of=~/find-lab/logs/large-application.log bs=1M count=8
```

### Step 3: Search Log Files Larger Than 5 MB

```bash
find ~/find-lab -type f -name "*.log" -size +5M
```

Expected result:

```text
/home/USER/find-lab/logs/large-application.log
```

### Step 4: Search Recently Modified Log Files

```bash
find ~/find-lab -type f -name "*.log" -mmin -60
```

### Step 5: Inspect Large Log Files

```bash
find ~/find-lab -type f -name "*.log" -size +5M -exec ls -lh {} \;
```

### Step 6: Inspect Metadata

```bash
stat ~/find-lab/logs/large-application.log
```

### Step 7: Generate Investigation Report

```bash
find ~/find-lab -type f -name "*.log" -size +5M \
  > ~/find-lab/large-log-report.txt
```

### Step 8: Review Report

```bash
cat ~/find-lab/large-log-report.txt
```

### Step 9: Check Disk Usage

```bash
du -sh ~/find-lab/logs
```

### Investigation Result

| Investigation | Command |
|---|---|
| Find log files | `find -name "*.log"` |
| Find large logs | `find -size +5M` |
| Find recent logs | `find -mmin -60` |
| Inspect metadata | `stat FILE` |
| Check directory size | `du -sh DIRECTORY` |
| Generate report | `find ... > report.txt` |

### Checkpoint

- [ ] Berhasil mencari seluruh log files.
- [ ] Berhasil membuat sample large log.
- [ ] Berhasil menemukan log lebih besar dari 5 MB.
- [ ] Berhasil menemukan file yang baru dimodifikasi.
- [ ] Berhasil memeriksa metadata.
- [ ] Berhasil membuat investigation report.

---

# 17. Final Investigation

## Objective

Melakukan final audit menggunakan kombinasi kondisi pencarian `find`.

### Scenario

Senior Engineer meminta laporan akhir mengenai file dan directory yang terdapat di application server.

### Investigation Tasks

1. Temukan seluruh configuration files.
2. Temukan seluruh log files.
3. Temukan seluruh shell scripts.
4. Temukan file berukuran lebih dari 5 MB.
5. Temukan file yang baru dimodifikasi.
6. Temukan file yang memiliki execute permission.
7. Temukan file yang memiliki Others write permission.
8. Simpan hasil investigation ke dalam laporan.

### Step 1: Find Configuration Files

```bash
find ~/find-lab -type f -name "*.conf"
```

### Step 2: Find Log Files

```bash
find ~/find-lab -type f -name "*.log"
```

### Step 3: Find Shell Scripts

```bash
find ~/find-lab -type f -name "*.sh"
```

### Step 4: Find Large Files

```bash
find ~/find-lab -type f -size +5M
```

### Step 5: Find Recently Modified Files

```bash
find ~/find-lab -type f -mmin -60
```

### Step 6: Find Executable Files

```bash
find ~/find-lab -type f -perm /111
```

### Step 7: Find World-Writable Files

```bash
find ~/find-lab -type f -perm -0002
```

### Step 8: Generate Final Report

```bash
{
  echo "=== CONFIGURATION FILES ==="
  find ~/find-lab -type f -name "*.conf"

  echo "=== LOG FILES ==="
  find ~/find-lab -type f -name "*.log"

  echo "=== SHELL SCRIPTS ==="
  find ~/find-lab -type f -name "*.sh"

  echo "=== LARGE FILES ==="
  find ~/find-lab -type f -size +5M

  echo "=== EXECUTABLE FILES ==="
  find ~/find-lab -type f -perm /111

  echo "=== WORLD-WRITABLE FILES ==="
  find ~/find-lab -type f -perm -0002
} > ~/find-lab/final-investigation-report.txt
```

### Step 9: Review Final Report

```bash
cat ~/find-lab/final-investigation-report.txt
```

### Final Result

| Investigation | Expected Result |
|---|---|
| Configuration files | File `.conf` ditemukan |
| Log files | File `.log` ditemukan |
| Shell scripts | File `.sh` ditemukan |
| Large files | File lebih dari 5 MB ditemukan |
| Recently modified files | File yang memenuhi periode waktu ditemukan |
| Executable files | File dengan execute bit ditemukan |
| World-writable files | File dengan Others write permission ditemukan |
| Final report | Report berhasil dibuat |

### Checkpoint

- [ ] Seluruh configuration files berhasil ditemukan.
- [ ] Seluruh log files berhasil ditemukan.
- [ ] Seluruh shell scripts berhasil ditemukan.
- [ ] Large files berhasil ditemukan.
- [ ] Recently modified files berhasil ditemukan.
- [ ] Executable files berhasil ditemukan.
- [ ] World-writable files berhasil diperiksa.
- [ ] Final investigation report berhasil dibuat.

---

# 18. Cheat Sheet Command

```bash
# Mencari file berdasarkan nama
find /path -name "filename"

# Mencari file tanpa membedakan huruf besar dan kecil
find /path -iname "filename"

# Mencari seluruh file
find /path -type f

# Mencari seluruh directory
find /path -type d

# Mencari file dengan extension .log
find /path -type f -name "*.log"

# Mencari file yang namanya mengandung backup
find /path -type f -name "*backup*"

# Mencari file lebih besar dari 100 MB
find /path -type f -size +100M

# Mencari file lebih kecil dari 10 MB
find /path -type f -size -10M

# Mencari file berdasarkan ukuran 1 MiB
find /path -type f -size 1M

# Mencari file yang dimodifikasi kurang dari 24 jam
find /path -type f -mtime 0

# Mencari file yang dimodifikasi lebih dari satu periode 24 jam
find /path -type f -mtime +0

# Mencari file yang dimodifikasi kurang dari 60 menit
find /path -type f -mmin -60

# Mencari file yang dimodifikasi lebih dari satu periode 60 menit
find /path -type f -mmin +60

# Mencari file yang metadata-nya berubah kurang dari 60 menit
find /path -type f -cmin -60

# Menggabungkan kondisi menggunakan AND
find /path -type f -name "*.log" -size +1M

# Menggabungkan kondisi menggunakan OR
find /path -type f \( -name "*.log" -o -name "*.conf" \)

# Menggunakan NOT
find /path -type f -not -name "*.log"

# Mencari exact permission 640
find /path -type f -perm 640

# Mencari permission yang memiliki seluruh bit tertentu
find /path -type f -perm -640

# Mencari permission yang memiliki salah satu bit tertentu
find /path -type f -perm /111

# Mencari file dengan Others write permission
find /path -type f -perm -0002

# Membatasi kedalaman pencarian
find /path -maxdepth 2 -type f

# Menjalankan ls terhadap hasil pencarian
find /path -type f -exec ls -lh {} \;

# Menjalankan stat terhadap hasil pencarian
find /path -type f -exec stat {} \;

# Menyimpan hasil pencarian ke file
find /path -type f -name "*.log" > report.txt
```

---

# 19. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| File tidak ditemukan | Search path salah | Periksa lokasi pencarian |
| File tidak ditemukan | Filename salah | Periksa nama file |
| File tidak ditemukan | Case-sensitive mismatch | Gunakan `-iname` |
| Hasil terlalu banyak | Search path terlalu luas | Batasi path dan gunakan kriteria |
| Directory tidak muncul | Menggunakan `-type f` | Gunakan `-type d` |
| File tidak muncul | Menggunakan `-type d` | Gunakan `-type f` |
| File size tidak sesuai | Salah menggunakan suffix ukuran | Periksa `-size` dan satuannya |
| File lama tidak ditemukan | Periode `-mtime` tidak sesuai | Periksa penggunaan `+`, `-`, dan periode 24 jam |
| Permission denied | User tidak memiliki akses ke directory | Periksa permissions dan gunakan hak akses yang sesuai |
| Hasil OR tidak sesuai | Kurung atau operator salah | Gunakan `\( ... -o ... \)` |
| Hasil `-perm` tidak sesuai | Mode permission tidak sesuai | Periksa menggunakan `stat` |
| Hasil terlalu dalam | Directory memiliki banyak nested folders | Gunakan `-maxdepth` |

### Troubleshooting Commands

```bash
# Periksa lokasi saat ini
pwd

# Periksa directory
ls -ld /path

# Periksa file
ls -l /path/file

# Periksa metadata
stat /path/file

# Periksa ukuran
du -h /path/file

# Periksa permissions
find /path -type f -perm /111

# Batasi pencarian
find /path -maxdepth 2 -type f
```

---

# 20. Challenge Tambahan

## Scenario: Production Filesystem Audit

Senior Engineer meminta kamu melakukan audit pada directory aplikasi.

Target directory:

```text
/tmp/production-audit/
├── config/
│   ├── app.conf
│   └── database.conf
├── logs/
│   ├── app.log
│   ├── error.log
│   └── archive.log
├── backup/
│   ├── backup.tar
│   └── database.sql
└── scripts/
    ├── deploy.sh
    └── cleanup.sh
```

### Tugas

1. Buat seluruh directory dan sample files.
2. Temukan seluruh file konfigurasi.
3. Temukan seluruh file log.
4. Temukan file yang mengandung kata `backup`.
5. Buat satu file berukuran 15 MB.
6. Temukan file yang lebih besar dari 10 MB.
7. Temukan file yang dimodifikasi dalam 30 menit terakhir.
8. Temukan file dengan execute permission.
9. Temukan file yang memiliki Others write permission.
10. Gabungkan beberapa kondisi pencarian.
11. Simpan seluruh hasil audit dalam satu report.

<details>
<summary>Hint 1 — Create Directory Structure</summary>

```bash
mkdir -p /tmp/production-audit/{config,logs,backup,scripts}

touch /tmp/production-audit/config/app.conf
touch /tmp/production-audit/config/database.conf

touch /tmp/production-audit/logs/app.log
touch /tmp/production-audit/logs/error.log
touch /tmp/production-audit/logs/archive.log

touch /tmp/production-audit/backup/backup.tar
touch /tmp/production-audit/backup/database.sql

touch /tmp/production-audit/scripts/deploy.sh
touch /tmp/production-audit/scripts/cleanup.sh
```

</details>

<details>
<summary>Hint 2 — Create Large File</summary>

Gunakan `dd`:

```bash
dd if=/dev/zero \
  of=/tmp/production-audit/backup/large-backup.dat \
  bs=1M count=15
```

</details>

<details>
<summary>Hint 3 — Search by Name and Size</summary>

```bash
find /tmp/production-audit -type f -name "*.conf"

find /tmp/production-audit -type f -name "*.log"

find /tmp/production-audit -type f -name "*backup*"

find /tmp/production-audit -type f -size +10M
```

</details>

<details>
<summary>Hint 4 — Search by Time and Permissions</summary>

```bash
find /tmp/production-audit -type f -mmin -30

find /tmp/production-audit -type f -perm /111

find /tmp/production-audit -type f -perm -0002
```

</details>

<details>
<summary>Solution — Example Commands</summary>

```bash
# Create directories
mkdir -p /tmp/production-audit/{config,logs,backup,scripts}

# Create sample files
touch /tmp/production-audit/config/app.conf
touch /tmp/production-audit/config/database.conf

touch /tmp/production-audit/logs/app.log
touch /tmp/production-audit/logs/error.log
touch /tmp/production-audit/logs/archive.log

touch /tmp/production-audit/backup/backup.tar
touch /tmp/production-audit/backup/database.sql

touch /tmp/production-audit/scripts/deploy.sh
touch /tmp/production-audit/scripts/cleanup.sh

# Create large file
dd if=/dev/zero \
  of=/tmp/production-audit/backup/large-backup.dat \
  bs=1M count=15

# Set executable permissions
chmod 755 /tmp/production-audit/scripts/deploy.sh
chmod 755 /tmp/production-audit/scripts/cleanup.sh

# Set world-writable permission for audit testing
chmod 666 /tmp/production-audit/logs/archive.log

# Search configuration files
find /tmp/production-audit -type f -name "*.conf"

# Search log files
find /tmp/production-audit -type f -name "*.log"

# Search backup files
find /tmp/production-audit -type f -name "*backup*"

# Search large files
find /tmp/production-audit -type f -size +10M

# Search recently modified files
find /tmp/production-audit -type f -mmin -30

# Search executable files
find /tmp/production-audit -type f -perm /111

# Search world-writable files
find /tmp/production-audit -type f -perm -0002

# Generate audit report
{
  echo "=== CONFIGURATION FILES ==="
  find /tmp/production-audit -type f -name "*.conf"

  echo "=== LOG FILES ==="
  find /tmp/production-audit -type f -name "*.log"

  echo "=== BACKUP FILES ==="
  find /tmp/production-audit -type f -name "*backup*"

  echo "=== LARGE FILES ==="
  find /tmp/production-audit -type f -size +10M

  echo "=== RECENT FILES ==="
  find /tmp/production-audit -type f -mmin -30

  echo "=== EXECUTABLE FILES ==="
  find /tmp/production-audit -type f -perm /111

  echo "=== WORLD-WRITABLE FILES ==="
  find /tmp/production-audit -type f -perm -0002
} > /tmp/production-audit/audit-report.txt

# Review report
cat /tmp/production-audit/audit-report.txt
```

Expected result:

- Configuration files ditemukan.
- Log files ditemukan.
- Backup files ditemukan.
- File lebih besar dari 10 MB ditemukan.
- Executable files ditemukan.
- World-writable file berhasil diidentifikasi.
- Audit report berhasil dibuat.

</details>

---

# 21. Cleanup

Setelah seluruh praktik selesai, lakukan cleanup.

> [!WARNING]
> Cleanup akan menghapus directory latihan dan seluruh sample files di dalamnya. Pastikan path yang dihapus benar-benar merupakan directory lab, bukan directory aplikasi atau data production.

### Step 1: Remove Main Lab Directory

```bash
rm -rf ~/find-lab
```

### Step 2: Remove Challenge Directory

Jika challenge tambahan sudah dibuat:

```bash
sudo rm -rf /tmp/production-audit
```

### Step 3: Verify Cleanup

```bash
test -d ~/find-lab \
  && echo "Lab directory still exists" \
  || echo "Lab directory removed"
```

Periksa challenge directory:

```bash
test -d /tmp/production-audit \
  && echo "Challenge directory still exists" \
  || echo "Challenge directory removed"
```

### Checkpoint

- [ ] Main lab directory berhasil dihapus.
- [ ] Challenge directory berhasil dihapus.
- [ ] Cleanup berhasil diverifikasi.

---

# 22. Refleksi

Jawab pertanyaan berikut berdasarkan praktik yang sudah dilakukan:

1. Apa fungsi utama command `find`?
2. Apa perbedaan `-name` dan `-iname`?
3. Apa fungsi wildcard `*`?
4. Apa perbedaan `-type f` dan `-type d`?
5. Bagaimana cara mencari file lebih besar dari 100 MB?
6. Apa perbedaan `-mtime` dan `-mmin`?
7. Apa perbedaan `mtime` dan `ctime`?
8. Apa fungsi operator `-o`?
9. Apa fungsi `-not`?
10. Apa perbedaan `-perm 640` dan `-perm -640`?
11. Apa fungsi `-perm /111`?
12. Mengapa penggunaan `-maxdepth` dapat membantu pencarian?
13. Apa fungsi `-exec`?
14. Bagaimana cara mencari file yang memiliki Others write permission?
15. Bagaimana `find` membantu administrator dalam production troubleshooting?

---

# 23. Checklist Penyelesaian

- [ ] Task 1 — Prepare Environment
- [ ] Task 2 — Create Sample Files and Directories
- [ ] Task 3 — Search Files by Name
- [ ] Task 4 — Search Using Wildcards and -iname
- [ ] Task 5 — Search Files Based on Size
- [ ] Task 6 — Search Files Based on Modification Time
- [ ] Task 7 — Understand mtime and ctime
- [ ] Task 8 — Search Using Multiple Conditions
- [ ] Task 9 — Search Files Based on Permissions
- [ ] Task 10 — Limit Search Depth and Execute Commands
- [ ] Task 11 — Negative Test: Missing Files
- [ ] Task 12 — Production Scenario
- [ ] Final Investigation
- [ ] Challenge Tambahan
- [ ] Cleanup
- [ ] Refleksi

---

# 24. Dokumentasi GitHub dan Screenshot

Nama folder yang disarankan:

```text
Linux-Search-for-Files
```

Struktur dokumentasi:

```text
Linux-Search-for-Files/
│
├── README.md
│
└── screenshots/
    ├── 01-environment-preparation.png
    ├── 02-directory-structure.png
    ├── 03-search-by-name.png
    ├── 04-wildcard-search.png
    ├── 05-search-by-size.png
    ├── 06-search-by-time.png
    ├── 07-mtime-ctime.png
    ├── 08-multiple-conditions.png
    ├── 09-permission-search.png
    ├── 10-exec-search.png
    ├── 11-negative-test.png
    ├── 12-production-investigation.png
    └── 13-final-report.png
```

### Screenshot Checklist

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Environment Preparation | Output `whoami`, `hostname`, dan `find --version` |
| 2 | Directory Structure | Output `find ~/find-lab -print` |
| 3 | Search by Name | Command `find -name` dan hasil file |
| 4 | Wildcard Search | Hasil pencarian `*.log`, `*.conf`, dan `-iname` |
| 5 | Search by Size | Command `-size` dan hasil file besar |
| 6 | Search by Time | Hasil `-mtime` dan `-mmin` |
| 7 | mtime and ctime | Output `stat` sebelum dan sesudah perubahan |
| 8 | Multiple Conditions | Penggunaan `-o`, `-not`, dan beberapa kriteria |
| 9 | Permission Search | Hasil pencarian menggunakan `-perm` |
| 10 | Execute Search | Penggunaan `-exec ls` atau `-exec stat` |
| 11 | Negative Test | Pencarian yang tidak menemukan file dan perbaikannya |
| 12 | Production Investigation | Hasil pencarian large log dan recent log |
| 13 | Final Report | Isi `final-investigation-report.txt` |

### Panduan Mengambil Screenshot

1. Jalankan command yang menjadi bukti task.
2. Pastikan command dan output terlihat dalam satu tampilan terminal.
3. Jangan memotong bagian output yang penting.
4. Gunakan terminal dengan ukuran cukup besar agar teks terbaca.
5. Simpan screenshot sesuai nama yang sudah ditentukan.
6. Jangan menampilkan password atau informasi sensitif.
7. Gunakan hasil aktual dari lab, bukan contoh expected output.

---

# 25. Industry Relevance

### 25.1 Linux System Administration

Administrator menggunakan `find` untuk menemukan file konfigurasi, log, backup, dan file lain dalam filesystem server.

### 25.2 DevOps Engineering

Dalam DevOps, `find` berguna untuk:

- Menemukan deployment scripts.
- Memeriksa application configuration.
- Mengidentifikasi temporary files.
- Mencari file yang perlu diproses dalam automation scripts.

### 25.3 Cloud Infrastructure

Linux instances pada AWS, Azure, dan Google Cloud menggunakan filesystem Linux yang dapat diinvestigasi menggunakan `find`.

Contoh kebutuhan:

- Mencari file log pada EC2.
- Mengidentifikasi file besar pada VM.
- Menemukan konfigurasi aplikasi.
- Melakukan pemeriksaan file pada server.

### 25.4 Site Reliability Engineering (SRE)

SRE dapat menggunakan `find` untuk:

- Melakukan investigation terhadap disk usage.
- Menemukan log yang baru dimodifikasi.
- Mengidentifikasi file dengan permissions berisiko.
- Membantu proses troubleshooting filesystem.

### 25.5 Production Troubleshooting

Kemampuan menggabungkan `find` dengan `stat`, `ls`, `du`, dan `-exec` membantu engineer melakukan investigation dengan lebih terstruktur.

---

# 26. Referensi

- KodeKloud — Linux Foundation Certified System Administrator (LFCS).
- KodeKloud — Search for Files.
- [GNU Findutils Documentation](https://www.gnu.org/software/findutils/manual/html_mono/find.html)
- [Linux Manual — find](https://man7.org/linux/man-pages/man1/find.1.html)
- [Linux Manual — stat](https://man7.org/linux/man-pages/man1/stat.1.html)

---

# 27. Source Notes

- Materi utama: KodeKloud — Search for Files.
- Command dan option mengikuti pembahasan pencarian file pada materi.
- Contoh directory, file, dan skenario merupakan latihan tambahan untuk praktik.
- Expected output merupakan ilustrasi; hasil aktual dapat berbeda berdasarkan environment.
- Catatan teknis mengenai pembulatan waktu dan permission mengikuti perilaku GNU find.

---

**Course:** Linux Foundation Certified System Administrator (LFCS)  
**Module:** Linux Filesystem Management  
**Lesson:** Search for Files  
**Lab Type:** Hands-on Practice  
**Focus:** Linux File Search, File Metadata, Size, Modification Time, and Permissions