# Lab: List, Set and Change Standard File Permissions

> **Level:** Beginner – Intermediate  
> **Category:** Linux Administration / Filesystem Management  
> **Duration:** 60–90 minutes  
> **Environment:** KodeKloud Linux Playground / Ubuntu Linux  
> **Source:** KodeKloud — Linux Foundation Certified System Administrator (LFCS)  
> **Related Topic:** Linux File Ownership and Standard Permissions

---

## 1. Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Memeriksa file ownership menggunakan `ls -l`.
2. Memahami user owner dan group owner.
3. Mengelola group ownership menggunakan `chgrp`.
4. Mengelola user ownership menggunakan `chown`.
5. Memahami permission Read, Write, dan Execute.
6. Membedakan permissions pada regular file dan directory.
7. Memahami cara Linux mengevaluasi User, Group, dan Others.
8. Mengubah permissions menggunakan symbolic notation.
9. Mengubah permissions menggunakan octal notation.
10. Memverifikasi permissions menggunakan `stat`.
11. Melakukan troubleshooting masalah `Permission denied`.
12. Menerapkan least privilege pada file konfigurasi aplikasi.

## 2. Skenario

Kamu bekerja sebagai Junior Linux System Administrator di sebuah perusahaan yang memiliki aplikasi internal.

Aplikasi tersebut menyimpan file konfigurasi pada server Linux. File konfigurasi hanya boleh dikelola oleh application owner dan dibaca oleh anggota tim aplikasi.

Senior Engineer memberikan tugas untuk membuat struktur akses berikut:

| User | Role | Access Requirement |
|---|---|---|
| `appowner` | Application Owner | Membaca dan mengubah konfigurasi |
| `developer` | Developer | Membaca konfigurasi |
| `outsider` | External User | Tidak boleh membaca konfigurasi |

Ketentuan:

- File konfigurasi harus dimiliki oleh `appowner`.
- Group owner harus `appteam`.
- Group `appteam` hanya mendapatkan read permission.
- User di luar group tidak boleh membaca konfigurasi.
- Directory aplikasi harus mempunyai ownership dan permission yang sesuai.
- Semua perubahan harus diverifikasi.

Sebagai administrator, kamu harus memastikan setiap user hanya mendapatkan akses sesuai tanggung jawabnya.

**Target akhir:**

```text
Application Directory
        |
        v
   appteam Group
        |
        +----------------------+
        |                      |
        v                      v
    appowner                developer
    Read/Write                Read
        |
        v
  application.conf

  outsider
  No Access
```

Working directory:

```text
/tmp/permission-lab
```

## 3. Prasyarat

Sebelum memulai, pastikan:

- Linux Playground sudah tersedia.
- Terminal dapat digunakan.
- User memiliki akses `sudo`.
- Command dasar Linux sudah dipahami.

### Periksa environment

```bash
whoami
hostname
uname -a
```

Periksa privileges:

```bash
sudo -v
```

Periksa filesystem:

```bash
df -T /tmp
```

### Command yang Digunakan

| Command | Fungsi |
|---|---|
| `ls -l` | Melihat ownership dan permissions |
| `ls -ld` | Melihat permission directory |
| `groups` | Melihat group user |
| `id` | Melihat UID dan GID |
| `groupadd` | Membuat group |
| `useradd` | Membuat user |
| `usermod` | Mengubah group membership |
| `chgrp` | Mengubah group owner |
| `chown` | Mengubah user owner |
| `chmod` | Mengubah permissions |
| `stat` | Melihat metadata file |
| `cat` | Membaca file |
| `mkdir` | Membuat directory |
| `touch` | Membuat file kosong |
| `sudo -u` | Menjalankan command sebagai user lain |
| `find` | Mencari file dan directory |

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Linux Server"] --> B["Application Directory"]
    B --> C["application.conf"]
    C --> D["Owner: appowner"]
    C --> E["Group: appteam"]
    E --> F["developer"]
    D --> G["Read and Write"]
    F --> H["Read Only"]
    I["outsider"] --> J["Access Denied"]
```

### User and Group Architecture

```text
Linux Server
│
├── Group: appteam
│   │
│   ├── appowner
│   │   └── Owner of application.conf
│   │
│   └── developer
│       └── Group member
│
└── outsider
    └── Not a member of appteam
```

### Target Directory Structure

```text
/tmp/permission-lab/
│
├── application/
│   ├── application.conf
│   ├── deployment.sh
│   └── private/
│       └── credentials.txt
│
└── reports/
    └── access-report.txt
```

### Target Permissions

| Resource | Owner | Group | Others | Permission |
|---|---|---|---|---|
| `application/` | appowner | appteam | Others | 750 |
| `application.conf` | appowner | appteam | Others | 640 |
| `deployment.sh` | appowner | appteam | Others | 750 |
| `private/` | appowner | appteam | Others | 700 |
| `credentials.txt` | appowner | appteam | Others | 600 |

---

# 5. Task 1 — Prepare Users and Groups

## Objective

Membuat user dan group yang akan digunakan untuk menguji Linux file permissions.

### Step 1: Check Current User

```bash
whoami
id
groups
```

### Step 2: Create Application Group

Buat group bernama `appteam`:

```bash
sudo groupadd appteam
```

Jika group sudah tersedia, periksa menggunakan:

```bash
getent group appteam
```

### Step 3: Create Application Users

Buat user `appowner`:

```bash
sudo useradd -M -s /bin/bash -g appteam appowner
```

Buat user `developer`:

```bash
sudo useradd -M -s /bin/bash -g appteam developer
```

Buat user `outsider`:

```bash
sudo useradd -M -s /bin/bash outsider
```

> Jika user sudah tersedia di environment, jangan membuatnya kembali. Periksa menggunakan `id USERNAME` dan pastikan group membership-nya sesuai.

### Step 4: Verify User Accounts

```bash
id appowner
id developer
id outsider
```

### Expected Result

Output akan menunjukkan:

- `appowner` merupakan anggota `appteam`.
- `developer` merupakan anggota `appteam`.
- `outsider` bukan anggota `appteam`.

Contoh:

```text
uid=1001(appowner) gid=1001(appteam) groups=1001(appteam)
uid=1002(developer) gid=1001(appteam) groups=1001(appteam)
uid=1003(outsider) gid=1003(outsider) groups=1003(outsider)
```

UID dan GID dapat berbeda tergantung environment.

### Verification

```bash
getent group appteam
id appowner
id developer
id outsider
```

### Checkpoint

- [ ] Group `appteam` tersedia.
- [ ] User `appowner` tersedia.
- [ ] User `developer` tersedia.
- [ ] User `outsider` tersedia.
- [ ] `appowner` merupakan anggota `appteam`.
- [ ] `developer` merupakan anggota `appteam`.
- [ ] `outsider` bukan anggota `appteam`.

---

# 6. Task 2 — Create Application Directory and Files

## Objective

Membuat directory structure dan file konfigurasi aplikasi.

### Step 1: Create Working Directory

```bash
sudo mkdir -p /tmp/permission-lab/application/private
sudo mkdir -p /tmp/permission-lab/reports
```

### Step 2: Create Application Configuration

```bash
sudo touch /tmp/permission-lab/application/application.conf
```

Tambahkan konfigurasi:

```bash
sudo sh -c 'echo "APP_NAME=InternalApplication" > /tmp/permission-lab/application/application.conf'
sudo sh -c 'echo "APP_ENV=production" >> /tmp/permission-lab/application/application.conf'
sudo sh -c 'echo "APP_PORT=8080" >> /tmp/permission-lab/application/application.conf'
```

### Step 3: Create Deployment Script

```bash
sudo sh -c 'echo "#!/bin/bash" > /tmp/permission-lab/application/deployment.sh'
sudo sh -c 'echo "echo Application deployment started" >> /tmp/permission-lab/application/deployment.sh'
```

### Step 4: Create Private Credentials File

```bash
sudo sh -c 'echo "DB_USER=appuser" > /tmp/permission-lab/application/private/credentials.txt'
sudo sh -c 'echo "DB_PASSWORD=example-placeholder" >> /tmp/permission-lab/application/private/credentials.txt'
```

> [!WARNING]
> Nilai credential pada lab hanya placeholder. Jangan menggunakan password production atau memasukkan credential asli ke GitHub.

### Step 5: Create Report File

```bash
sudo touch /tmp/permission-lab/reports/access-report.txt
```

### Step 6: Inspect Directory Structure

```bash
find /tmp/permission-lab -maxdepth 3 -print
```

### Expected Output

```text
/tmp/permission-lab
/tmp/permission-lab/application
/tmp/permission-lab/application/application.conf
/tmp/permission-lab/application/deployment.sh
/tmp/permission-lab/application/private
/tmp/permission-lab/application/private/credentials.txt
/tmp/permission-lab/reports
/tmp/permission-lab/reports/access-report.txt
```

### Verification

```bash
sudo cat /tmp/permission-lab/application/application.conf
```

Expected output:

```text
APP_NAME=InternalApplication
APP_ENV=production
APP_PORT=8080
```

### Checkpoint

- [ ] Working directory berhasil dibuat.
- [ ] Application directory berhasil dibuat.
- [ ] Configuration file berhasil dibuat.
- [ ] Deployment script berhasil dibuat.
- [ ] Private directory berhasil dibuat.
- [ ] Credentials file berhasil dibuat.
- [ ] Report file berhasil dibuat.

---

# 7. Task 3 — Manage File Ownership with chown and chgrp

## Objective

Mengubah user owner dan group owner sesuai kebutuhan aplikasi.

### Step 1: Inspect Initial Ownership

```bash
ls -l /tmp/permission-lab/application/
```

Periksa metadata:

```bash
stat /tmp/permission-lab/application/application.conf
```

File yang baru dibuat menggunakan `sudo` biasanya dimiliki oleh root.

### Step 2: Change Group Ownership

Ubah group owner:

```bash
sudo chgrp appteam /tmp/permission-lab/application/application.conf
```

Verifikasi:

```bash
ls -l /tmp/permission-lab/application/application.conf
```

### Step 3: Change User Ownership

Ubah user owner:

```bash
sudo chown appowner /tmp/permission-lab/application/application.conf
```

Verifikasi:

```bash
ls -l /tmp/permission-lab/application/application.conf
```

### Step 4: Change User and Group Together

Gunakan:

```bash
sudo chown appowner:appteam /tmp/permission-lab/application/application.conf
```

### Step 5: Apply Ownership to Application Directory

```bash
sudo chown -R appowner:appteam /tmp/permission-lab/application
```

### Step 6: Verify Ownership

```bash
ls -l /tmp/permission-lab/application/
```

Periksa detail:

```bash
stat /tmp/permission-lab/application/application.conf
```

### Expected Result

File konfigurasi memiliki:

```text
Owner: appowner
Group: appteam
```

Contoh output:

```text
-rw-r--r-- 1 appowner appteam ... application.conf
```

Permission masih dapat berbeda sebelum task berikutnya.

### Checkpoint

- [ ] Group owner berhasil diubah menggunakan `chgrp`.
- [ ] User owner berhasil diubah menggunakan `chown`.
- [ ] User dan group owner berhasil diubah sekaligus.
- [ ] Ownership application directory berhasil diatur.
- [ ] Perubahan berhasil diverifikasi.

---

# 8. Task 4 — Set Permissions Using Octal Notation

## Objective

Mengatur permissions file dan directory menggunakan octal notation.

### Step 1: Set Application Directory Ownership

```bash
sudo chown appowner:appteam /tmp/permission-lab/application
```

### Step 2: Set Application Directory Permission

```bash
sudo chmod 750 /tmp/permission-lab/application
```

Artinya:

| Group | Permission | Meaning |
|---|---|---|
| Owner | 7 (`rwx`) | Full access |
| Group | 5 (`r-x`) | Read and execute |
| Others | 0 (`---`) | No access |

### Step 3: Set Configuration File Permission

```bash
sudo chmod 640 /tmp/permission-lab/application/application.conf
```

Artinya:

| Group | Permission | Meaning |
|---|---|---|
| Owner | 6 (`rw-`) | Read and write |
| Group | 4 (`r--`) | Read only |
| Others | 0 (`---`) | No access |

### Step 4: Set Deployment Script Permission

```bash
sudo chmod 750 /tmp/permission-lab/application/deployment.sh
```

### Step 5: Set Private Directory Permission

```bash
sudo chown appowner:appteam /tmp/permission-lab/application/private
sudo chmod 700 /tmp/permission-lab/application/private
```

### Step 6: Set Credentials File Permission

```bash
sudo chown appowner:appteam /tmp/permission-lab/application/private/credentials.txt
sudo chmod 600 /tmp/permission-lab/application/private/credentials.txt
```

### Step 7: Verify Permissions

```bash
ls -ld /tmp/permission-lab/application
ls -l /tmp/permission-lab/application/
ls -ld /tmp/permission-lab/application/private
ls -l /tmp/permission-lab/application/private/
```

### Expected Permission

```text
application/            drwxr-x---
application.conf        -rw-r-----
deployment.sh           -rwxr-x---
private/                drwx------
credentials.txt         -rw-------
```

### Verification

```bash
stat /tmp/permission-lab/application/application.conf
stat /tmp/permission-lab/application/deployment.sh
stat /tmp/permission-lab/application/private/credentials.txt
```

### Checkpoint

- [ ] Directory permission berhasil diatur menjadi `750`.
- [ ] Configuration file berhasil diatur menjadi `640`.
- [ ] Deployment script berhasil diatur menjadi `750`.
- [ ] Private directory berhasil diatur menjadi `700`.
- [ ] Credentials file berhasil diatur menjadi `600`.
- [ ] Permissions berhasil diverifikasi.

---

# 9. Task 5 — Modify Permissions Using Symbolic Notation

## Objective

Memahami penggunaan operator `+`, `-`, dan `=` pada command `chmod`.

### Step 1: Inspect Current Permissions

```bash
ls -l /tmp/permission-lab/application/application.conf
```

Expected permission:

```text
-rw-r-----
```

### Step 2: Add Permission Using `+`

Tambahkan execute permission untuk owner:

```bash
sudo chmod u+x /tmp/permission-lab/application/application.conf
```

Verifikasi:

```bash
ls -l /tmp/permission-lab/application/application.conf
```

Expected permission:

```text
-rwxr-----
```

### Step 3: Remove Permission Using `-`

Hapus execute permission owner:

```bash
sudo chmod u-x /tmp/permission-lab/application/application.conf
```

Hapus read permission group:

```bash
sudo chmod g-r /tmp/permission-lab/application/application.conf
```

Verifikasi:

```bash
ls -l /tmp/permission-lab/application/application.conf
```

Expected permission:

```text
-rw-------
```

### Step 4: Set Permission Using `=`

Tetapkan permission group menjadi read-only:

```bash
sudo chmod g=r /tmp/permission-lab/application/application.conf
```

Verifikasi:

```bash
ls -l /tmp/permission-lab/application/application.conf
```

Expected permission:

```text
-rw-r-----
```

### Step 5: Combine Multiple Changes

Gunakan satu command:

```bash
sudo chmod u+rw,g=r,o= /tmp/permission-lab/application/application.conf
```

Verifikasi:

```bash
stat /tmp/permission-lab/application/application.conf
```

Expected permission:

```text
0640/-rw-r-----
```

### Checkpoint

- [ ] Memahami operator `+`.
- [ ] Memahami operator `-`.
- [ ] Memahami operator `=`.
- [ ] Berhasil menambahkan permission.
- [ ] Berhasil menghapus permission.
- [ ] Berhasil menetapkan permission secara tepat.
- [ ] Memahami cara menggabungkan perubahan symbolic notation.

---

# 10. Task 6 — Understand User, Group, and Others Permission Evaluation

## Objective

Menguji bagaimana Linux menentukan permission yang berlaku berdasarkan identitas user.

### Step 1: Verify Group Membership

```bash
id appowner
id developer
id outsider
```

Pastikan:

- `appowner` adalah owner dan anggota `appteam`.
- `developer` merupakan anggota `appteam`.
- `outsider` bukan anggota `appteam`.

### Step 2: Verify File Ownership

```bash
ls -l /tmp/permission-lab/application/application.conf
```

Expected:

```text
-rw-r----- 1 appowner appteam ... application.conf
```

### Step 3: Test Owner Access

Jalankan:

```bash
sudo -u appowner cat /tmp/permission-lab/application/application.conf
```

Expected output:

```text
APP_NAME=InternalApplication
APP_ENV=production
APP_PORT=8080
```

Owner memiliki read permission.

### Step 4: Test Group Access

Jalankan:

```bash
sudo -u developer cat /tmp/permission-lab/application/application.conf
```

Expected output:

```text
APP_NAME=InternalApplication
APP_ENV=production
APP_PORT=8080
```

Developer dapat membaca file karena menjadi anggota group `appteam`.

### Step 5: Test Others Access

Jalankan:

```bash
sudo -u outsider cat /tmp/permission-lab/application/application.conf
```

Expected result:

```text
Permission denied
```

Outsider tidak dapat membaca file karena tidak mempunyai permission pada kelas Others.

### Step 6: Test Owner Permission Precedence

Ini merupakan pengujian penting untuk memahami cara Linux mengevaluasi permissions.

Ubah permission file menjadi:

```bash
sudo chmod 040 /tmp/permission-lab/application/application.conf
```

Sekarang permission-nya:

```text
----r-----
```

Owner tidak memiliki read permission, tetapi group memiliki read permission.

Coba sebagai owner:

```bash
sudo -u appowner cat /tmp/permission-lab/application/application.conf
```

Expected result:

```text
Permission denied
```

Coba sebagai developer:

```bash
sudo -u developer cat /tmp/permission-lab/application/application.conf
```

Expected output:

```text
APP_NAME=InternalApplication
APP_ENV=production
APP_PORT=8080
```

### Analisis

Mengapa `appowner` tidak dapat membaca file meskipun menjadi anggota `appteam`?

Karena Linux memilih kelas permission owner ketika user merupakan pemilik file.

Permission group tidak digunakan sebagai tambahan permission bagi owner.

### Step 7: Restore Original Permission

```bash
sudo chmod 640 /tmp/permission-lab/application/application.conf
```

### Checkpoint

- [ ] Owner berhasil membaca file.
- [ ] Group member berhasil membaca file.
- [ ] Outsider tidak dapat membaca file.
- [ ] Owner permission precedence berhasil diuji.
- [ ] Memahami perbedaan User, Group, dan Others.

---

# 11. Task 7 — Understand File and Directory Permissions

## Objective

Menguji perbedaan permission Read, Write, dan Execute pada regular file dan directory.

### Step 1: Verify Directory Permission

```bash
ls -ld /tmp/permission-lab/application
```

Target permission:

```text
drwxr-x---
```

### Step 2: Test Directory Access for Developer

```bash
sudo -u developer ls /tmp/permission-lab/application
```

Developer merupakan anggota group `appteam` dan mempunyai read serta execute pada directory.

Expected: daftar file dapat ditampilkan.

### Step 3: Test Directory Access for Outsider

```bash
sudo -u outsider ls /tmp/permission-lab/application
```

Expected:

```text
Permission denied
```

Outsider tidak memiliki execute permission pada directory.

### Step 4: Test Private Directory

Periksa:

```bash
ls -ld /tmp/permission-lab/application/private
```

Expected:

```text
drwx------
```

Coba akses sebagai developer:

```bash
sudo -u developer ls /tmp/permission-lab/application/private
```

Expected:

```text
Permission denied
```

Developer tidak memiliki permission untuk menelusuri private directory.

### Step 5: Understand Directory Execute Permission

Directory membutuhkan execute permission agar user dapat menelusuri atau mengakses entry di dalamnya.

Ubah permission directory untuk demonstrasi:

```bash
sudo chmod 740 /tmp/permission-lab/application
```

Sekarang group mempunyai read permission tetapi tidak mempunyai execute permission.

Coba:

```bash
sudo -u developer ls /tmp/permission-lab/application
```

Expected: akses untuk membaca nama entry dapat dibatasi karena tidak memiliki execute permission.

### Step 6: Restore Directory Permission

```bash
sudo chmod 750 /tmp/permission-lab/application
```

### Checkpoint

- [ ] Memahami read permission pada directory.
- [ ] Memahami write permission pada directory.
- [ ] Memahami execute permission pada directory.
- [ ] Developer dapat mengakses directory sesuai permission.
- [ ] Outsider tidak dapat mengakses directory.
- [ ] Memahami pentingnya execute permission.

---

# 12. Task 8 — Negative Test: Permission Denied Investigation

## Objective

Melakukan troubleshooting ketika user tidak dapat membaca atau mengubah file karena permissions yang tidak sesuai.

### Scenario

Developer melaporkan bahwa aplikasi tidak dapat membaca file konfigurasi.

Senior Engineer meminta kamu melakukan investigation tanpa langsung memberikan permission `777`.

### Step 1: Inspect File

```bash
ls -l /tmp/permission-lab/application/application.conf
```

### Step 2: Check Ownership

```bash
stat /tmp/permission-lab/application/application.conf
```

Pastikan:

```text
Uid: appowner
Gid: appteam
```

### Step 3: Check Developer Group Membership

```bash
id developer
```

Pastikan developer termasuk anggota `appteam`.

### Step 4: Create a Negative Test

Hilangkan read permission group:

```bash
sudo chmod 600 /tmp/permission-lab/application/application.conf
```

Sekarang file memiliki:

```text
-rw-------
```

### Step 5: Test Developer Access

```bash
sudo -u developer cat /tmp/permission-lab/application/application.conf
```

Expected:

```text
Permission denied
```

### Step 6: Investigate the Problem

Periksa:

```bash
ls -l /tmp/permission-lab/application/application.conf
```

Temukan penyebab:

- Developer bukan owner.
- Developer merupakan anggota `appteam`.
- Group tidak memiliki read permission.

### Step 7: Apply Correct Permission

Jangan menggunakan `777`.

Gunakan:

```bash
sudo chmod 640 /tmp/permission-lab/application/application.conf
```

### Step 8: Verify Recovery

```bash
sudo -u developer cat /tmp/permission-lab/application/application.conf
```

Expected output:

```text
APP_NAME=InternalApplication
APP_ENV=production
APP_PORT=8080
```

### Investigation Result

| Check | Result |
|---|---|
| File owner | appowner |
| Group owner | appteam |
| Developer membership | appteam |
| Initial group permission | None |
| Root cause | Missing group read permission |
| Resolution | `chmod 640` |
| Final result | Developer can read file |

### Checkpoint

- [ ] Negative test berhasil dilakukan.
- [ ] `Permission denied` berhasil direproduksi.
- [ ] Root cause berhasil ditemukan.
- [ ] Permission diperbaiki tanpa menggunakan `777`.
- [ ] Developer berhasil membaca file kembali.

---

# 13. Task 9 — Verify Metadata with stat

## Objective

Memverifikasi seluruh ownership dan permissions menggunakan `stat`.

### Step 1: Check Configuration File

```bash
stat /tmp/permission-lab/application/application.conf
```

Pastikan:

```text
Access: (0640/-rw-r-----)
```

### Step 2: Check Deployment Script

```bash
stat /tmp/permission-lab/application/deployment.sh
```

Target:

```text
Access: (0750/-rwxr-x---)
```

### Step 3: Check Private Credentials

```bash
stat /tmp/permission-lab/application/private/credentials.txt
```

Target:

```text
Access: (0600/-rw-------)
```

### Step 4: Check All Permissions

```bash
find /tmp/permission-lab -maxdepth 3 -exec ls -ld {} \;
```

### Final Permission Table

| Resource | Owner | Group | Octal |
|---|---|---|---:|
| application/ | appowner | appteam | 750 |
| application.conf | appowner | appteam | 640 |
| deployment.sh | appowner | appteam | 750 |
| private/ | appowner | appteam | 700 |
| credentials.txt | appowner | appteam | 600 |

### Checkpoint

- [ ] Metadata file konfigurasi berhasil diperiksa.
- [ ] Metadata deployment script berhasil diperiksa.
- [ ] Metadata credentials berhasil diperiksa.
- [ ] Ownership sesuai target.
- [ ] Permissions sesuai target.

---

# 14. Final Investigation

## Objective

Melakukan final audit terhadap file ownership dan permissions pada application directory.

### Scenario

Senior Engineer meminta laporan akhir mengenai konfigurasi access control aplikasi.

### Investigation Tasks

1. Identifikasi seluruh file dan directory.
2. Periksa user owner.
3. Periksa group owner.
4. Periksa octal permissions.
5. Pastikan developer dapat membaca konfigurasi.
6. Pastikan outsider tidak dapat membaca konfigurasi.
7. Pastikan credentials hanya dapat diakses owner.

### Step 1: Inspect Entire Directory

```bash
sudo find /tmp/permission-lab -maxdepth 3 -exec ls -ld {} \;
```

### Step 2: Inspect Application Configuration

```bash
stat /tmp/permission-lab/application/application.conf
```

### Step 3: Test Developer

```bash
sudo -u developer cat /tmp/permission-lab/application/application.conf
```

### Step 4: Test Outsider

```bash
sudo -u outsider cat /tmp/permission-lab/application/application.conf
```

Expected:

```text
Permission denied
```

### Step 5: Test Credentials Access

Sebagai developer:

```bash
sudo -u developer cat /tmp/permission-lab/application/private/credentials.txt
```

Expected:

```text
Permission denied
```

### Final Result

| User | application.conf | credentials.txt |
|---|---|---|
| appowner | Read/Write | Read/Write |
| developer | Read | No Access |
| outsider | No Access | No Access |

### Checkpoint

- [ ] Seluruh ownership berhasil diperiksa.
- [ ] Seluruh permissions sesuai target.
- [ ] Developer hanya memiliki akses yang dibutuhkan.
- [ ] Outsider tidak dapat membaca konfigurasi.
- [ ] Credentials tidak dapat diakses developer.
- [ ] Final investigation selesai.

---

# 15. Cheat Sheet Command

```bash
# Melihat ownership dan permissions
ls -l

# Melihat permission directory
ls -ld DIRECTORY

# Melihat group user
groups

# Melihat UID dan GID
id USER

# Membuat group
sudo groupadd appteam

# Membuat user
sudo useradd -M -s /bin/bash USER

# Mengubah group owner
sudo chgrp GROUP FILE

# Mengubah user owner
sudo chown USER FILE

# Mengubah user dan group owner
sudo chown USER:GROUP FILE

# Mengubah ownership secara recursive
sudo chown -R USER:GROUP DIRECTORY

# Menambahkan permission
sudo chmod u+w FILE

# Menghapus permission
sudo chmod o-r FILE

# Menetapkan permission
sudo chmod g=r FILE

# Menggabungkan symbolic permissions
sudo chmod u+rw,g=r,o= FILE

# Mengatur permission 640
sudo chmod 640 FILE

# Mengatur permission 755
sudo chmod 755 FILE

# Mengatur permission 600
sudo chmod 600 FILE

# Melihat metadata
stat FILE

# Menjalankan command sebagai user lain
sudo -u USER COMMAND
```

## 16. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `Permission denied` | User tidak memiliki permission | Periksa `ls -l` |
| `Operation not permitted` | Tidak memiliki privileges yang diperlukan | Periksa penggunaan `sudo` |
| `invalid group` | Group belum tersedia | Periksa `getent group` |
| `user does not exist` | User belum dibuat | Periksa menggunakan `id` |
| Developer tidak dapat membaca file | Group tidak memiliki read permission | Gunakan permission yang sesuai |
| User tidak dapat masuk directory | Execute permission tidak tersedia | Periksa permission directory |
| Ownership salah | User atau group owner tidak sesuai | Gunakan `chown` atau `chgrp` |
| Script tidak dapat dijalankan | Execute permission belum tersedia | Gunakan `chmod u+x` |
| Permission tidak berubah | Command salah atau tidak memiliki privileges | Periksa command dan privileges |
| Metadata tidak sesuai | Permission belum diterapkan dengan benar | Verifikasi menggunakan `stat` |

## 17. Challenge Tambahan

### Scenario: Secure Deployment Directory

Senior Engineer ingin membuat deployment directory yang hanya dapat dikelola oleh application owner dan dapat dibaca oleh developer.

Target structure:

```text
/opt/company-app/
├── releases/
│   ├── v1/
│   └── v2/
├── current/
└── logs/
```

### Tugas

1. Buat directory `/opt/company-app`.
2. Buat subdirectory `releases`, `v1`, `v2`, dan `logs`.
3. Atur ownership menjadi `appowner:appteam`.
4. Atur permission parent directory menjadi `750`.
5. Atur permission release directory menjadi `750`.
6. Buat file `version.txt` pada release v1 dan v2.
7. Atur file permission menjadi `640`.
8. Verifikasi bahwa developer dapat membaca file release.
9. Verifikasi bahwa outsider tidak dapat mengakses directory.

<details>
<summary>Hint 1 — Create Directory Structure</summary>

Gunakan:

```bash
mkdir -p /opt/company-app/releases/v1
mkdir -p /opt/company-app/releases/v2
mkdir -p /opt/company-app/logs
```

</details>

<details>
<summary>Hint 2 — Change Ownership</summary>

Gunakan:

```bash
sudo chown -R appowner:appteam /opt/company-app
```

</details>

<details>
<summary>Hint 3 — Set Permissions</summary>

Gunakan:

```bash
sudo chmod 750 /opt/company-app
sudo chmod 750 /opt/company-app/releases
sudo chmod 640 /opt/company-app/releases/v1/version.txt
```

</details>

<details>
<summary>Solution — Example Commands</summary>

```bash
sudo mkdir -p /opt/company-app/releases/v1
sudo mkdir -p /opt/company-app/releases/v2
sudo mkdir -p /opt/company-app/logs

sudo sh -c 'echo "Application Version 1" > /opt/company-app/releases/v1/version.txt'
sudo sh -c 'echo "Application Version 2" > /opt/company-app/releases/v2/version.txt'

sudo chown -R appowner:appteam /opt/company-app

sudo chmod 750 /opt/company-app
sudo chmod 750 /opt/company-app/releases
sudo chmod 750 /opt/company-app/releases/v1
sudo chmod 750 /opt/company-app/releases/v2
sudo chmod 750 /opt/company-app/logs

sudo chmod 640 /opt/company-app/releases/v1/version.txt
sudo chmod 640 /opt/company-app/releases/v2/version.txt

sudo -u developer cat /opt/company-app/releases/v1/version.txt
sudo -u outsider cat /opt/company-app/releases/v1/version.txt
```

Expected output untuk developer:

```text
Application Version 1
```

Expected result untuk outsider:

```text
Permission denied
```

</details>

## 18. Cleanup

Setelah seluruh praktik selesai, lakukan cleanup.

> [!WARNING]
> Cleanup akan menghapus user, group, dan file latihan. Pastikan nama resource yang dihapus hanya resource yang dibuat khusus untuk lab ini. Jangan menghapus user atau group yang sudah digunakan oleh sistem atau project lain.

### Step 1: Remove Working Directory

```bash
sudo rm -rf /tmp/permission-lab
```

Jika challenge sudah dibuat:

```bash
sudo rm -rf /opt/company-app
```

### Step 2: Remove Test Users

```bash
sudo userdel appowner
sudo userdel developer
sudo userdel outsider
```

Hanya lakukan jika user tersebut memang dibuat khusus untuk lab ini.

### Step 3: Remove Test Group

```bash
sudo groupdel appteam
```

Pastikan group tidak sedang digunakan oleh resource lain.

### Step 4: Verify Cleanup

```bash
test -d /tmp/permission-lab \
&& echo "Lab directory still exists" \
|| echo "Lab directory removed"
```

Periksa user:

```bash
id appowner
```

Jika sudah dihapus, command akan menunjukkan bahwa user tidak ditemukan.

## 19. Refleksi

Jawab pertanyaan berikut berdasarkan praktik yang sudah dilakukan:

1. Apa perbedaan user owner dan group owner?
2. Apa fungsi `chown` dan `chgrp`?
3. Apa perbedaan permission `r`, `w`, dan `x` pada file dan directory?
4. Bagaimana Linux menentukan permission yang berlaku untuk user?
5. Mengapa owner tidak mendapatkan permission group ketika permission owner tidak mengizinkan akses?
6. Apa perbedaan symbolic notation dan octal notation?
7. Bagaimana cara menghitung permission `640`?
8. Apa perbedaan `chmod u+w file` dan `chmod u=w file`?
9. Mengapa permission `777` tidak disarankan untuk konfigurasi production?
10. Bagaimana `stat` membantu administrator melakukan troubleshooting?

## 20. Checklist Penyelesaian

- [ ] Task 1 — Prepare Users and Groups
- [ ] Task 2 — Create Application Directory and Files
- [ ] Task 3 — Manage File Ownership
- [ ] Task 4 — Set Permissions Using Octal Notation
- [ ] Task 5 — Modify Permissions Using Symbolic Notation
- [ ] Task 6 — Understand Permission Evaluation
- [ ] Task 7 — Understand File and Directory Permissions
- [ ] Task 8 — Negative Test: Permission Denied
- [ ] Task 9 — Verify Metadata with stat
- [ ] Final Investigation
- [ ] Challenge Tambahan
- [ ] Cleanup
- [ ] Refleksi

## 21. Dokumentasi GitHub dan Screenshot

Nama folder yang disarankan:

```text
Linux-File-Permissions-Management
```

Rekomendasi screenshot:

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Environment Preparation | Output `whoami`, `hostname`, dan `id` |
| 2 | User and Group Setup | Output `id appowner`, `id developer`, dan `id outsider` |
| 3 | Directory Structure | Output `find /tmp/permission-lab` |
| 4 | File Ownership | Output `ls -l` setelah `chown` dan `chgrp` |
| 5 | Octal Permissions | Output `chmod 640` dan `stat` |
| 6 | Symbolic Permissions | Perubahan permission menggunakan `+`, `-`, dan `=` |
| 7 | User Access Test | Developer berhasil membaca konfigurasi |
| 8 | Permission Evaluation | Owner dan group access test |
| 9 | Directory Permissions | Developer dan outsider mengakses directory |
| 10 | Negative Test | Error `Permission denied` |
| 11 | Troubleshooting | Permission diperbaiki dan akses kembali berhasil |
| 12 | Final Investigation | Ownership dan permission akhir |

Pastikan screenshot memperlihatkan command dan output terminal secara jelas.

Jangan menampilkan credential, password, atau informasi sensitif.

## 22. Industry Relevance

### 22.1 Linux System Administration

Administrator perlu mengatur ownership dan permissions agar file serta directory hanya dapat diakses user yang berwenang.

### 22.2 DevOps Engineering

Dalam environment DevOps, file permissions berpengaruh terhadap deployment scripts, configuration files, dan application directories.

### 22.3 Cloud Infrastructure

Linux instances pada AWS, Azure, dan Google Cloud menggunakan mekanisme file ownership dan permissions yang sama.

### 22.4 Application Security

Permissions dapat membantu menerapkan prinsip least privilege sehingga setiap user hanya mendapatkan akses sesuai kebutuhannya.

### 22.5 Production Troubleshooting

Pemahaman `chmod`, `chown`, `chgrp`, dan `stat` membantu engineer menyelesaikan masalah `Permission denied` pada server.

## 23. Referensi

- [KodeKloud — Linux Foundation Certified System Administrator (LFCS)](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs)
- KodeKloud — List, Set and Change Standard File Permissions.
- [Linux Manual — chmod](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [Linux Manual — chown](https://man7.org/linux/man-pages/man1/chown.1.html)
- [Linux Manual — chgrp](https://man7.org/linux/man-pages/man1/chgrp.1.html)
- [Linux Manual — stat](https://man7.org/linux/man-pages/man1/stat.1.html)

---

**Course:** Linux Foundation Certified System Administrator (LFCS)  
**Module:** Linux Filesystem Management  
**Lesson:** List, Set and Change Standard File Permissions  
**Lab Type:** Hands-on Practice  
**Focus:** Linux File Ownership, Permissions, and Access Control