
# HANDS-ON LAB — ADVANCED FILESYSTEM PERMISSIONS

## 1. Lab Information

- Course: Linux Foundation Certified System Administrator (LFCS)
- Category: Linux Permissions and Security
- Topic: Create, Manage and Diagnose Advanced Filesystem Permissions
- Level: Beginner – Intermediate
- Environment: Ubuntu Linux / KodeKloud Playground
- Tools: chmod, setfacl, getfacl, chattr, lsattr, sudo
- Estimated Duration: 90–120 menit
- Lab Type: Individual Hands-on Practice
- Status: Ready to Start

---

## 2. Project Overview

### Scenario

Kamu bekerja sebagai Linux System Administrator pada sebuah server Linux yang digunakan oleh beberapa tim.

Tim aplikasi memiliki kebutuhan akses file yang berbeda:

1. User aplikasi membutuhkan read dan write pada file tertentu.
2. User lain hanya membutuhkan read access.
3. Sebagian directory perlu memiliki ACL secara recursive.
4. File log tertentu harus hanya dapat ditambahkan isinya.
5. File konfigurasi penting harus dilindungi dari perubahan yang tidak disengaja.

Tugasmu adalah mengelola kebutuhan tersebut menggunakan ACL dan file attributes tanpa mengubah ownership secara sembarangan.

### Lab Architecture

```text
Linux Server
│
└── $HOME/lfcs-acl-lab/
    │
    ├── shared/
    │   ├── file1.txt
    │   ├── file2.txt
    │   └── file3.txt
    │
    ├── recursive/
    │   ├── file1.txt
    │   ├── file2.txt
    │   └── subdir/
    │       └── file3.txt
    │
    ├── logs/
    │   └── application.log
    │
    └── config/
        └── application.conf
```

### Main Investigation Flow

```text
Standard Permissions
        |
        v
      ACL
        |
        +---- setfacl
        |
        +---- getfacl
        |
        +---- ACL Mask
        |
        +---- Recursive ACL
        |
        v
  File Attributes
        |
        +---- chattr +a
        |
        +---- chattr +i
        |
        +---- lsattr
        |
        v
    Verification
        |
        v
     Cleanup
```

---

## 3. Lab Safety Rules

1. Semua file eksperimen dibuat di `$HOME/lfcs-acl-lab`.
2. Jangan mengubah ACL file sistem seperti `/etc/passwd` atau `/etc/shadow`.
3. Jangan menggunakan `chattr +i` pada file sistem.
4. Jangan menghapus user atau group yang sudah ada.
5. Jika membuat user khusus lab, gunakan nama yang sudah ditentukan dan periksa terlebih dahulu apakah nama tersebut telah digunakan.
6. Sebelum cleanup, lepaskan immutable dan append-only attribute.
7. Jangan mengasumsikan semua filesystem mendukung seluruh file attributes.
8. Jika command gagal, kirimkan output error sebelum mencoba perubahan lain.

---

# TASK 01 — Environment Inspection

## Objective

Memeriksa environment Linux dan memastikan tools yang dibutuhkan tersedia.

### Step 1 — Periksa identitas sistem

```bash
whoami
hostname
cat /etc/os-release
uname -r
```

### Step 2 — Periksa hak akses sudo

```bash
sudo -l
```

### Step 3 — Periksa tools ACL dan file attributes

```bash
command -v setfacl
command -v getfacl
command -v chattr
command -v lsattr
```

### Step 4 — Periksa filesystem home directory

```bash
df -hT "$HOME"
findmnt -T "$HOME"
```

### Step 5 — Periksa apakah direktori lab sudah ada

```bash
ls -ld "$HOME/lfcs-acl-lab"
```

Jika belum ada, pesan bahwa direktori tidak ditemukan adalah kondisi normal.

## Expected Result

Kamu berhasil mengetahui:
- Username dan hostname.
- Distribution Linux.
- Hak akses sudo.
- Ketersediaan ACL utilities.
- Filesystem yang digunakan home directory.

## Checkpoint

Jangan lanjut sebelum hasil pemeriksaan environment diketahui.

---

# TASK 02 — Install ACL Utilities

## Objective

Menginstal dan memverifikasi package ACL.

### Step 1 — Periksa command

```bash
command -v setfacl
command -v getfacl
```

Jika kedua command sudah tersedia, instalasi tidak perlu dilakukan.

### Step 2 — Update repository

```bash
sudo apt update
```

### Step 3 — Install ACL

```bash
sudo apt install acl -y
```

### Step 4 — Verifikasi

```bash
setfacl --version
getfacl --version
```

## Expected Result

- Package ACL terinstal.
- `setfacl` dapat dijalankan.
- `getfacl` dapat dijalankan.

## Verification

```bash
dpkg -l acl
```

## Checkpoint

Pastikan ACL utilities sudah tersedia.

---

# TASK 03 — Prepare Lab Workspace

## Objective

Membuat struktur directory dan file khusus untuk seluruh eksperimen.

### Step 1 — Buat direktori utama

```bash
mkdir -p "$HOME/lfcs-acl-lab"
cd "$HOME/lfcs-acl-lab"
```

### Step 2 — Buat subdirectory

```bash
mkdir -p shared recursive/subdir logs config
```

### Step 3 — Buat file pengujian

```bash
echo "Shared file 1" > shared/file1.txt
echo "Shared file 2" > shared/file2.txt
echo "Shared file 3" > shared/file3.txt

echo "Recursive file 1" > recursive/file1.txt
echo "Recursive file 2" > recursive/file2.txt
echo "Recursive file 3" > recursive/subdir/file3.txt

echo "Initial application log" > logs/application.log
echo "APP_MODE=development" > config/application.conf
```

### Step 4 — Periksa struktur

```bash
find "$HOME/lfcs-acl-lab" -maxdepth 3 -type f -print
```

### Step 5 — Periksa permissions

```bash
ls -lR "$HOME/lfcs-acl-lab"
```

## Expected Result

Directory dan file eksperimen berhasil dibuat.

## Verification

Pastikan seluruh file berikut tersedia:

- shared/file1.txt
- shared/file2.txt
- shared/file3.txt
- recursive/file1.txt
- recursive/file2.txt
- recursive/subdir/file3.txt
- logs/application.log
- config/application.conf

## Checkpoint

Pastikan workspace sudah siap sebelum mengubah ACL.

---

# TASK 04 — Understand Standard Permissions

## Objective

Memahami keterbatasan standard permissions sebelum menggunakan ACL.

### Step 1 — Periksa file3

```bash
ls -l shared/file3.txt
```

### Step 2 — Atur permission file

```bash
chmod 640 shared/file3.txt
```

### Step 3 — Periksa kembali

```bash
ls -l shared/file3.txt
```

### Step 4 — Baca isi file

```bash
cat shared/file3.txt
```

### Step 5 — Periksa owner dan group

```bash
stat shared/file3.txt
```

## Expected Result

Permission file menunjukkan:

```text
-rw-r-----
```

Artinya:
- Owner: read dan write.
- Group: read.
- Others: tidak memiliki permission.

## Verification

Pastikan kamu dapat mengidentifikasi owner, group, dan permission pada file.

## Checkpoint

Pahami mengapa standard permissions saja mungkin belum cukup untuk memberikan akses kepada user tertentu.

---

# TASK 05 — Create Dedicated Lab Users

## Objective

Mempersiapkan user khusus agar ACL dapat diuji menggunakan identitas yang berbeda.

User yang akan digunakan:

- `lfcs_jeremy`
- `lfcs_jane`

### Step 1 — Periksa apakah user sudah tersedia

```bash
getent passwd lfcs_jeremy
getent passwd lfcs_jane
```

Jika salah satu nama sudah digunakan, jangan mengubah atau menghapus akun tersebut. Hentikan task dan laporkan hasilnya agar kita dapat memilih nama alternatif.

### Step 2 — Buat user lab

Jika kedua nama belum digunakan:

```bash
sudo useradd -m -s /bin/bash lfcs_jeremy
sudo useradd -m -s /bin/bash lfcs_jane
```

### Step 3 — Verifikasi

```bash
id lfcs_jeremy
id lfcs_jane
```

### Step 4 — Periksa account

```bash
getent passwd lfcs_jeremy
getent passwd lfcs_jane
```

## Expected Result

Kedua user lab berhasil dibuat dan memiliki UID masing-masing.

## Checkpoint

Pastikan kedua user tersedia sebelum memberikan ACL.

Catatan: user lab ini hanya digunakan untuk eksperimen dan akan dihapus pada tahap cleanup jika memang dibuat oleh lab.

---

# TASK 06 — Grant User-Specific ACL

## Objective

Memberikan akses read dan write kepada user tertentu tanpa mengubah ownership file.

### Step 1 — Periksa permission awal

```bash
ls -l shared/file3.txt
```

### Step 2 — Tambahkan ACL untuk Jeremy

```bash
sudo setfacl --modify user:lfcs_jeremy:rw shared/file3.txt
```

### Step 3 — Periksa ACL

```bash
getfacl shared/file3.txt
```

### Step 4 — Periksa tanda ACL

```bash
ls -l shared/file3.txt
```

Perhatikan apakah muncul tanda `+`.

### Step 5 — Verifikasi sebagai Jeremy

```bash
sudo -u lfcs_jeremy cat shared/file3.txt
```

### Step 6 — Uji write access

```bash
sudo -u lfcs_jeremy sh -c 'echo "Written by Jeremy" >> "$HOME/lfcs-acl-lab/shared/file3.txt"'
```

Jika ekspresi `$HOME` di atas mengarah ke home user Jeremy, gunakan path absolut direktori lab milik user yang sedang menjalankan lab:

```bash
sudo -u lfcs_jeremy sh -c 'echo "Written by Jeremy" >> /PATH/TO/YOUR/LFCS-ACL-LAB/shared/file3.txt'
```

Ganti `/PATH/TO/YOUR/LFCS-ACL-LAB` dengan path aktual yang kamu peroleh dari:

```bash
echo "$HOME/lfcs-acl-lab"
```

## Expected Result

- ACL untuk Jeremy tersedia.
- Jeremy dapat membaca file.
- Jeremy dapat menambahkan isi file.
- Ownership file tidak berubah.

## Verification

```bash
getfacl shared/file3.txt
cat shared/file3.txt
```

## Checkpoint

Pastikan akses Jeremy berhasil tanpa mengubah owner file.

---

# TASK 07 — Grant Read-Only ACL to Another User

## Objective

Memberikan read-only access kepada Jane.

### Step 1 — Tambahkan ACL Jane

```bash
sudo setfacl --modify user:lfcs_jane:r shared/file3.txt
```

### Step 2 — Periksa ACL

```bash
getfacl shared/file3.txt
```

### Step 3 — Uji read access

```bash
sudo -u lfcs_jane cat shared/file3.txt
```

### Step 4 — Uji write access

```bash
sudo -u lfcs_jane sh -c 'echo "Jane write test" >> /PATH/TO/YOUR/LFCS-ACL-LAB/shared/file3.txt'
```

Ganti path dengan path aktual workspace kamu.

## Expected Result

- Jane dapat membaca file.
- Jane tidak dapat menulis ke file.
- Jeremy tetap memiliki read dan write sesuai ACL-nya.

## Verification

```bash
getfacl shared/file3.txt
ls -l shared/file3.txt
```

## Checkpoint

Bandingkan permission Jeremy dan Jane.

---

# TASK 08 — Understand ACL Mask

## Objective

Memahami bagaimana ACL mask membatasi effective permissions.

### Step 1 — Periksa ACL saat ini

```bash
getfacl shared/file3.txt
```

### Step 2 — Batasi ACL mask menjadi read-only

```bash
sudo setfacl --modify mask::r-- shared/file3.txt
```

### Step 3 — Periksa kembali ACL

```bash
getfacl shared/file3.txt
```

Perhatikan apakah terdapat informasi `effective`.

### Step 4 — Uji akses Jeremy

```bash
sudo -u lfcs_jeremy cat shared/file3.txt
```

Kemudian coba write:

```bash
sudo -u lfcs_jeremy sh -c 'echo "Mask test" >> /PATH/TO/YOUR/LFCS-ACL-LAB/shared/file3.txt'
```

### Step 5 — Pulihkan mask

```bash
sudo setfacl --modify mask::rw- shared/file3.txt
```

### Step 6 — Verifikasi

```bash
getfacl shared/file3.txt
```

## Expected Result

Ketika mask dibatasi menjadi `r--`, ACL yang sebelumnya memiliki write permission dapat kehilangan effective write access.

Setelah mask dipulihkan, effective permission kembali mengikuti ACL entries dan mask yang berlaku.

## Checkpoint

Pastikan kamu memahami perbedaan ACL entry dan effective permission.

---

# TASK 09 — Grant ACL to a Group

## Objective

Memberikan akses berdasarkan group.

### Step 1 — Periksa group yang akan digunakan

```bash
getent group sudo
```

### Step 2 — Tambahkan ACL group

```bash
sudo setfacl --modify group:sudo:rw shared/file2.txt
```

### Step 3 — Periksa ACL

```bash
getfacl shared/file2.txt
```

### Step 4 — Periksa permission

```bash
ls -l shared/file2.txt
```

## Expected Result

ACL entry untuk group sudo muncul pada file.

Catatan:
Akses aktual seorang user tetap dipengaruhi oleh keanggotaan group, ACL mask, dan aturan permission lain yang berlaku.

## Checkpoint

Pastikan entry group ACL dapat dilihat melalui getfacl.

---

# TASK 10 — Remove ACL Entries

## Objective

Menghapus ACL tertentu tanpa menghapus seluruh ACL pada file.

### Step 1 — Periksa ACL

```bash
getfacl shared/file3.txt
```

### Step 2 — Hapus ACL Jeremy

```bash
sudo setfacl --remove user:lfcs_jeremy shared/file3.txt
```

### Step 3 — Verifikasi

```bash
getfacl shared/file3.txt
```

### Step 4 — Hapus ACL Jane

```bash
sudo setfacl --remove user:lfcs_jane shared/file3.txt
```

### Step 5 — Hapus ACL group dari file2

```bash
sudo setfacl --remove group:sudo shared/file2.txt
```

### Step 6 — Verifikasi

```bash
getfacl shared/file2.txt
getfacl shared/file3.txt
```

## Expected Result

ACL entries yang ditargetkan sudah tidak muncul.

## Checkpoint

Pastikan kamu memahami perbedaan menghapus satu ACL entry dan menghapus seluruh ACL.

---

# TASK 11 — Remove All Extended ACLs

## Objective

Menghapus seluruh extended ACL dari satu file.

### Step 1 — Tambahkan beberapa ACL sementara

```bash
sudo setfacl --modify user:lfcs_jeremy:rw shared/file1.txt
sudo setfacl --modify user:lfcs_jane:r shared/file1.txt
```

### Step 2 — Periksa ACL

```bash
getfacl shared/file1.txt
```

### Step 3 — Hapus seluruh extended ACL

```bash
sudo setfacl --remove-all shared/file1.txt
```

Alternatif bentuk singkat:

```bash
sudo setfacl -b shared/file1.txt
```

### Step 4 — Verifikasi

```bash
getfacl shared/file1.txt
ls -l shared/file1.txt
```

## Expected Result

Extended ACL entries telah dihapus, sedangkan standard permissions file tetap berlaku.

## Checkpoint

Pastikan tidak ada ACL user atau group tambahan pada file1.

---

# TASK 12 — Apply ACL Recursively

## Objective

Menerapkan ACL pada directory dan file di dalamnya secara recursive.

### Step 1 — Periksa struktur directory

```bash
find recursive -print
```

### Step 2 — Terapkan ACL Jeremy

```bash
sudo setfacl --recursive --modify user:lfcs_jeremy:rwx recursive/
```

### Step 3 — Periksa ACL pada directory

```bash
getfacl recursive/
```

### Step 4 — Periksa ACL pada file

```bash
getfacl recursive/file1.txt
getfacl recursive/file2.txt
getfacl recursive/subdir/file3.txt
```

### Step 5 — Periksa seluruh struktur

```bash
getfacl -R recursive/
```

## Expected Result

ACL Jeremy diterapkan pada directory dan file yang sudah ada di dalam struktur recursive.

## Verification

Pastikan ACL Jeremy muncul pada:
- recursive/
- recursive/file1.txt
- recursive/file2.txt
- recursive/subdir/
- recursive/subdir/file3.txt

### Remove Recursive ACL

```bash
sudo setfacl --recursive --remove user:lfcs_jeremy recursive/
```

Verifikasi:

```bash
getfacl -R recursive/
```

## Checkpoint

Pastikan kamu dapat menambahkan dan menghapus ACL secara recursive.

---

# TASK 13 — Configure Append-Only Attribute

## Objective

Membuat file yang hanya mengizinkan penambahan data.

### Step 1 — Periksa file log

```bash
cat logs/application.log
```

### Step 2 — Aktifkan append-only

```bash
sudo chattr +a logs/application.log
```

### Step 3 — Periksa attribute

```bash
lsattr logs/application.log
```

### Step 4 — Uji append

```bash
echo "New application event" >> logs/application.log
```

### Step 5 — Periksa isi file

```bash
cat logs/application.log
```

### Step 6 — Uji overwrite

```bash
echo "Replace all log content" > logs/application.log
```

Operasi overwrite seharusnya gagal ketika append-only aktif.

### Step 7 — Lepaskan append-only

```bash
sudo chattr -a logs/application.log
```

### Step 8 — Verifikasi

```bash
lsattr logs/application.log
```

## Expected Result

- Append berhasil.
- Overwrite gagal.
- Attribute dapat dilepaskan kembali.

Catatan:
Perilaku attribute bergantung pada dukungan filesystem dan hak akses. Jika `chattr +a` gagal, catat error-nya dan jangan mencoba memindahkan file ke lokasi sistem.

## Checkpoint

Pastikan file kembali tidak memiliki append-only attribute.

---

# TASK 14 — Configure Immutable Attribute

## Objective

Melindungi file konfigurasi dari perubahan dan penghapusan.

### Step 1 — Periksa file konfigurasi

```bash
cat config/application.conf
```

### Step 2 — Aktifkan immutable

```bash
sudo chattr +i config/application.conf
```

### Step 3 — Periksa attribute

```bash
lsattr config/application.conf
```

### Step 4 — Uji overwrite

```bash
echo "APP_MODE=production" > config/application.conf
```

Operasi seharusnya gagal.

### Step 5 — Uji penghapusan

```bash
rm config/application.conf
```

Operasi seharusnya gagal ketika immutable aktif.

### Step 6 — Lepaskan immutable

```bash
sudo chattr -i config/application.conf
```

### Step 7 — Verifikasi

```bash
lsattr config/application.conf
```

### Step 8 — Uji perubahan setelah attribute dilepas

```bash
echo "APP_MODE=production" > config/application.conf
cat config/application.conf
```

## Expected Result

- File tidak dapat diubah ketika immutable aktif.
- File tidak dapat dihapus ketika immutable aktif.
- Setelah immutable dilepas, file dapat dimodifikasi sesuai permission yang berlaku.

## Checkpoint

Pastikan kamu dapat mengaktifkan dan melepaskan immutable attribute.

---

# TASK 15 — Troubleshooting and Negative Testing

## Objective

Mengenali masalah permission dan attribute melalui pengujian yang disengaja.

### Test 1 — User tidak memiliki ACL write

```bash
sudo setfacl --modify user:lfcs_jane:r shared/file3.txt
getfacl shared/file3.txt
```

Coba write sebagai Jane:

```bash
sudo -u lfcs_jane sh -c 'echo "Negative test" >> /PATH/TO/YOUR/LFCS-ACL-LAB/shared/file3.txt'
```

Expected: permission denied.

### Test 2 — ACL mask membatasi write

```bash
sudo setfacl --modify user:lfcs_jeremy:rw shared/file3.txt
sudo setfacl --modify mask::r-- shared/file3.txt
getfacl shared/file3.txt
```

Periksa effective permissions Jeremy.

### Test 3 — Append-only menolak overwrite

```bash
sudo chattr +a logs/application.log
echo "Overwrite test" > logs/application.log
```

Expected: operasi overwrite gagal.

Lepaskan attribute:

```bash
sudo chattr -a logs/application.log
```

### Test 4 — Immutable menolak perubahan

```bash
sudo chattr +i config/application.conf
echo "Immutable test" > config/application.conf
```

Expected: operasi write gagal.

Lepaskan attribute:

```bash
sudo chattr -i config/application.conf
```

### Step 5 — Periksa kembali seluruh kondisi

```bash
getfacl shared/file3.txt
lsattr logs/application.log
lsattr config/application.conf
```

## Checkpoint

Jelaskan penyebab setiap operasi yang gagal.

---

# TASK 16 — Final Verification and Cleanup

## Objective

Memastikan seluruh eksperimen selesai dan mengembalikan workspace ke kondisi aman.

### Step 1 — Pastikan tidak ada immutable attribute

```bash
sudo chattr -i config/application.conf
```

### Step 2 — Pastikan tidak ada append-only attribute

```bash
sudo chattr -a logs/application.log
```

### Step 3 — Hapus extended ACL dari workspace

```bash
sudo setfacl -R -b "$HOME/lfcs-acl-lab"
```

### Step 4 — Periksa attributes

```bash
lsattr -R "$HOME/lfcs-acl-lab"
```

### Step 5 — Periksa ACL

```bash
getfacl -R "$HOME/lfcs-acl-lab"
```

### Step 6 — Hapus workspace setelah verifikasi

Pastikan path benar:

```bash
echo "$HOME/lfcs-acl-lab"
```

Jika benar dan seluruh file memang dibuat oleh lab ini:

```bash
rm -r "$HOME/lfcs-acl-lab"
```

### Step 7 — Verifikasi cleanup

```bash
ls -ld "$HOME/lfcs-acl-lab"
```

Direktori seharusnya sudah tidak ditemukan.

### Step 8 — Hapus user lab

Hanya jika user `lfcs_jeremy` dan `lfcs_jane` memang dibuat oleh lab ini dan tidak digunakan untuk keperluan lain:

```bash
sudo userdel -r lfcs_jeremy
sudo userdel -r lfcs_jane
```

Verifikasi:

```bash
getent passwd lfcs_jeremy
getent passwd lfcs_jane
```

## Expected Result

- Workspace berhasil dibersihkan.
- Immutable dan append-only sudah dilepas.
- Extended ACL pada workspace sudah dibersihkan.
- User lab dihapus jika memang dibuat khusus untuk eksperimen ini.

---

# 4. Troubleshooting Guide

## Problem 1 — setfacl: command not found

Solusi:

```bash
sudo apt update
sudo apt install acl -y
```

## Problem 2 — Operation not permitted ketika menggunakan chattr

Kemungkinan:
- Filesystem tidak mendukung attribute tersebut.
- Environment menggunakan filesystem virtual atau overlay.
- User tidak memiliki privilege yang diperlukan.

Periksa:

```bash
df -hT "$HOME"
findmnt -T "$HOME"
```

Catat error aktual. Jangan memindahkan file ke direktori sistem untuk mencoba memaksakan attribute.

## Problem 3 — File tetap tidak dapat ditulis setelah ACL diberikan

Periksa:

```bash
getfacl FILE
```

Perhatikan:
- ACL entry.
- ACL mask.
- Effective permissions.
- Standard permissions.

## Problem 4 — File tidak dapat dihapus

Periksa:

```bash
lsattr FILE
```

Jika terdapat immutable attribute, lepaskan hanya jika memang file tersebut milik eksperimen dan kamu berwenang:

```bash
sudo chattr -i FILE
```

## Problem 5 — ACL recursive tidak muncul pada file baru

ACL recursive biasa menerapkan perubahan pada directory dan isi yang sudah ada. Untuk inheritance pada file atau directory baru, pelajari default ACL.

---

# 5. Production Relevance

| Use Case | Tools | Tujuan |
|---|---|---|
| Memberikan akses khusus ke developer | setfacl | Granular access |
| Memeriksa akses file | getfacl | Permission auditing |
| Mengatur akses directory | setfacl -R | Recursive ACL |
| Melindungi file agar hanya dapat ditambahkan | chattr +a | Append-only behavior |
| Mencegah perubahan file tertentu | chattr +i | Immutable protection |
| Troubleshooting file tidak dapat diubah | lsattr | Attribute inspection |

Catatan: immutable dan append-only bukan pengganti backup, access control, atau change management.

---

# 6. Screenshot Documentation Guide

Ambil screenshot berdasarkan hasil praktik aktual.

| No. | Screenshot | Konten yang harus terlihat | Filename |
|---|---|---|---|
| 1 | Environment Inspection | OS, username, filesystem | 01-environment-inspection.png |
| 2 | ACL Installation | Instalasi dan verifikasi ACL tools | 02-acl-installation.png |
| 3 | Workspace | Struktur directory dan file | 03-lab-workspace.png |
| 4 | Standard Permissions | Output ls -l | 04-standard-permissions.png |
| 5 | User Creation | id kedua user lab | 05-lab-users.png |
| 6 | User ACL | ACL Jeremy dan getfacl | 06-user-acl.png |
| 7 | Read-only ACL | ACL Jane dan hasil pengujian | 07-readonly-acl.png |
| 8 | ACL Mask | Mask dan effective permissions | 08-acl-mask.png |
| 9 | Recursive ACL | getfacl -R | 09-recursive-acl.png |
| 10 | Append-only | lsattr dan hasil append/overwrite | 10-append-only.png |
| 11 | Immutable | lsattr dan hasil pengujian | 11-immutable.png |
| 12 | Cleanup | Verifikasi workspace dan user lab | 12-cleanup.png |

---

# 7. Knowledge Check

1. Apa perbedaan standard permissions dengan ACL?
2. Apa fungsi setfacl dan getfacl?
3. Apa arti tanda plus (+) pada output ls -l?
4. Apa fungsi ACL mask?
5. Bagaimana cara memberikan read-only access kepada user?
6. Bagaimana cara menghapus ACL untuk satu user?
7. Apa perbedaan --remove dengan --remove-all?
8. Apa fungsi recursive ACL?
9. Apa perbedaan append-only dengan immutable?
10. Apa fungsi chattr dan lsattr?
11. Mengapa immutable dapat mencegah root menghapus file?
12. Mengapa kita harus memeriksa dukungan filesystem sebelum menggunakan file attributes?

---

# 8. Lab Completion Checklist

- [ ] Task 01 — Environment Inspection
- [ ] Task 02 — Install ACL Utilities
- [ ] Task 03 — Prepare Lab Workspace
- [ ] Task 04 — Understand Standard Permissions
- [ ] Task 05 — Create Dedicated Lab Users
- [ ] Task 06 — Grant User-Specific ACL
- [ ] Task 07 — Grant Read-Only ACL
- [ ] Task 08 — Understand ACL Mask
- [ ] Task 09 — Grant ACL to a Group
- [ ] Task 10 — Remove ACL Entries
- [ ] Task 11 — Remove All Extended ACLs
- [ ] Task 12 — Apply ACL Recursively
- [ ] Task 13 — Configure Append-Only
- [ ] Task 14 — Configure Immutable
- [ ] Task 15 — Troubleshooting and Negative Testing
- [ ] Task 16 — Final Verification and Cleanup
- [ ] Screenshot Documentation
- [ ] Knowledge Check

## Final Status

LAB: ADVANCED FILESYSTEM PERMISSIONS

Status: NOT STARTED

Target:
Mampu mengelola ACL dan file attributes pada Linux secara aman.

GitHub README:
Belum dibuat. README akan disusun setelah praktik selesai dan hasil terminal aktual diverifikasi.
