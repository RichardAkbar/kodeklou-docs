
# LINUX FOUNDATION CERTIFIED SYSTEM ADMINISTRATOR (LFCS)
# THEORY — CREATE, MANAGE AND DIAGNOSE ADVANCED FILESYSTEM PERMISSIONS

## 1. Lesson Information

- Course: Linux Foundation Certified System Administrator (LFCS)
- Category: Linux Permissions and Security
- Topic: Create, Manage and Diagnose Advanced Filesystem Permissions
- Level: Beginner – Intermediate
- Environment: Ubuntu Linux
- Main Tools: chmod, setfacl, getfacl, chattr, lsattr
- Status: Ready to Study

## 2. Overview

Linux memiliki standard file permissions yang mengatur hak akses berdasarkan tiga kategori:

1. Owner
2. Group
3. Others

Namun, standard permissions memiliki keterbatasan ketika administrator perlu memberikan akses khusus kepada beberapa user tanpa mengubah ownership atau keanggotaan group.

Contoh kasus:

Sebuah file dimiliki oleh user Alex dan group staff. User Jeremy perlu mendapatkan akses read dan write hanya pada satu file tertentu.

Jika Jeremy dimasukkan ke group staff, ia mungkin mendapatkan akses ke file lain yang dimiliki group tersebut.

Jika ownership file diubah menjadi Jeremy, hak akses Alex dapat terganggu.

Solusinya adalah menggunakan:

- Access Control Lists (ACL)
- File Attributes

ACL memberikan kontrol akses lebih granular, sedangkan file attributes memungkinkan administrator mengubah perilaku file pada level filesystem.

## 3. Learning Objectives

Setelah mempelajari materi ini, kamu diharapkan mampu:

1. Memahami keterbatasan standard Linux permissions.
2. Memahami konsep Access Control Lists.
3. Menggunakan setfacl untuk menambahkan dan mengubah ACL.
4. Menggunakan getfacl untuk memeriksa ACL.
5. Mengatur ACL untuk user dan group.
6. Menghapus ACL tertentu maupun seluruh ACL.
7. Menerapkan ACL secara recursive.
8. Memahami ACL mask dan effective permissions.
9. Menggunakan append-only attribute.
10. Menggunakan immutable attribute.
11. Memeriksa file attributes menggunakan lsattr.
12. Mengelola file attributes menggunakan chattr.

---

# PART 1 — STANDARD FILE PERMISSIONS

## 4. Understanding Standard File Permissions

Ketika menjalankan:

```bash
ls -l
```

Contoh output:

```text
-rw-rw-r-- 1 alex staff 0 May 23 05:56 file1
-rw-rw-r-- 1 alex staff 0 May 23 05:56 file2
-rw-rw-r-- 1 alex staff 0 May 23 05:56 file3
```

File tersebut dimiliki oleh:
- User: alex
- Group: staff

Permission string:

```text
-rw-rw-r--
```

Terbagi menjadi beberapa bagian:

| Permission | Keterangan |
|---|---|
| rw- | Owner dapat read dan write |
| rw- | Group dapat read dan write |
| r-- | Others hanya dapat read |

### Tiga kategori permission

**Owner**

User yang memiliki file atau directory.

**Group**

User yang termasuk dalam group pemilik file.

**Others**

Semua user lain yang tidak termasuk owner atau group pemilik file.

## 5. Limitations of Standard Permissions

Misalnya:
- Alex adalah owner.
- staff adalah group.
- Jeremy bukan owner dan bukan anggota group staff.

Jeremy hanya memperoleh permission dari kategori Others.

Jika Others hanya memiliki read permission, Jeremy tidak dapat mengubah isi file.

Masalahnya, administrator ingin memberikan Jeremy akses read dan write hanya untuk `file3`, tanpa memberikan akses tambahan ke `file1` dan `file2`.

Mengubah group membership dapat memberikan akses terlalu luas.

Mengubah ownership juga dapat mengganggu hak akses owner sebelumnya.

Solusi: Access Control Lists.

---

# PART 2 — ACCESS CONTROL LISTS (ACL)

## 6. Understanding ACL

ACL adalah mekanisme untuk memberikan permission tambahan kepada user dan group tertentu.

Dengan ACL, administrator dapat membuat aturan yang lebih spesifik daripada model standar:

- Owner
- Group
- Others

Contoh kebutuhan:

| User | Permission |
|---|---|
| Alex | Read, Write |
| Jeremy | Read, Write |
| Jane | Read |
| John | No Access |

Tanpa harus mengubah ownership file, ACL dapat memberikan hak akses berbeda kepada beberapa user.

### ACL Utilities

| Command | Fungsi |
|---|---|
| setfacl | Menambahkan, mengubah, dan menghapus ACL |
| getfacl | Melihat ACL pada file atau directory |

## 7. Installing ACL Package

Pada beberapa versi Ubuntu, ACL mungkin belum terinstal secara default.

Install menggunakan:

```bash
sudo apt install acl
```

Verifikasi command:

```bash
command -v setfacl
command -v getfacl
```

Jika keduanya tersedia, utilities ACL dapat digunakan.

## 8. Adding Permissions Using setfacl

Sintaks dasar:

```bash
setfacl --modify user:USERNAME:PERMISSION FILE
```

Contoh:

```bash
sudo setfacl --modify user:jeremy:rw file3
```

Penjelasan:

| Bagian | Fungsi |
|---|---|
| setfacl | Mengelola ACL |
| --modify | Menambahkan atau mengubah ACL |
| user | Menentukan bahwa ACL diberikan kepada user |
| jeremy | Username target |
| rw | Read dan write |
| file3 | File yang akan diubah ACL-nya |

Jeremy sekarang memiliki ACL read dan write pada file3.

### Permission yang dapat diberikan

| Permission | Fungsi |
|---|---|
| r | Read |
| w | Write |
| x | Execute |
| rw | Read dan write |
| rx | Read dan execute |
| rwx | Read, write, dan execute |
| --- | Tidak memiliki permission |

Catatan:
`sudo` diperlukan apabila user yang menjalankan command bukan owner file atau tidak memiliki hak untuk mengubah ACL tersebut.

## 9. Identifying Files with ACL

Setelah ACL ditambahkan, output `ls -l` dapat menampilkan tanda plus (`+`).

Contoh:

```text
-rw-rw-r--+ 1 alex staff 25 May 23 06:18 file3
```

Tanda `+` menunjukkan adanya extended access control information, seperti ACL.

Tanda tersebut bukan representasi detail permission. Untuk melihat aturan ACL, gunakan `getfacl`.

## 10. Inspecting ACL with getfacl

Command:

```bash
getfacl file3
```

Contoh output:

```text
# file: file3
# owner: alex
# group: staff
user::rw-
user:jeremy:rw-
group::rw-
mask::rw-
other::r--
```

Penjelasan:

| Entry | Keterangan |
|---|---|
| user::rw- | Permission owner |
| user:jeremy:rw- | ACL untuk Jeremy |
| group::rw- | Permission group pemilik |
| mask::rw- | Batas maksimum effective permission |
| other::r-- | Permission untuk others |

Entry `user:jeremy:rw-` merupakan ACL tambahan untuk Jeremy.

## 11. Understanding ACL Mask

ACL mask menentukan batas maksimum effective permissions untuk ACL entries yang relevan.

Mask dapat membatasi permission yang tertulis pada ACL.

Contoh:

```text
user:jeremy:rw-
mask::r--
```

Walaupun ACL Jeremy menyatakan read dan write, mask membatasi effective permission menjadi read-only.

Secara konseptual:

- ACL entry: rw-
- ACL mask: r--
- Effective permission: r--

Dengan demikian, permission yang tertulis pada ACL tidak selalu sama dengan permission efektif.

Gunakan:

```bash
getfacl file3
```

Untuk memeriksa ACL dan informasi effective permission.

Catatan dari materi: ketika ACL ditambahkan menggunakan setfacl, mask dapat disesuaikan secara otomatis untuk memenuhi permission yang diminta. Mask juga dapat digunakan untuk membatasi effective permissions yang sudah ada.

## 12. Granting ACL to Groups

ACL tidak hanya berlaku untuk user individual. ACL juga dapat diberikan kepada group.

Contoh:

```bash
sudo setfacl --modify group:sudo:rw file3
```

Artinya:
- Target: group
- Group name: sudo
- Permission: read dan write
- File: file3

Dengan cara ini, anggota group sudo memperoleh permission sesuai ACL dan batas mask yang berlaku.

## 13. Denying Permissions Using ACL

Untuk menghilangkan seluruh permission ACL dari user tertentu, gunakan:

```bash
sudo setfacl --modify user:jeremy:--- file3
```

Perintah ini mengubah ACL Jeremy menjadi tanpa permission.

Penting:
Ini bukan mekanisme deny rule terpisah seperti pada beberapa sistem access control. Ini adalah ACL entry yang memberikan permission kosong kepada user tersebut.

## 14. Removing ACL Entries

### A. Menghapus ACL untuk user tertentu

```bash
sudo setfacl --remove user:jeremy file3
```

### B. Menghapus ACL untuk group tertentu

```bash
sudo setfacl --remove group:sudo file3
```

### C. Menghapus seluruh extended ACL

```bash
sudo setfacl --remove-all file3
```

Perbedaan:

| Command | Fungsi |
|---|---|
| --remove user:jeremy | Menghapus ACL user Jeremy |
| --remove group:sudo | Menghapus ACL group sudo |
| --remove-all | Menghapus seluruh extended ACL entries |

Perintah `--remove-all` tidak dimaksudkan untuk menghapus file. Perintah tersebut menghapus extended ACL, sementara standard file permissions tetap ada.

---

# PART 3 — RECURSIVE ACL

## 15. Applying ACL Recursively

Terkadang administrator perlu menerapkan ACL ke seluruh isi directory.

Contoh struktur:

```text
dir1/
├── file1
├── file2
└── subdir/
    └── file3
```

Untuk memberikan ACL secara recursive:

### Step 1 — Membuat directory

```bash
mkdir dir1
```

### Step 2 — Menerapkan ACL

```bash
setfacl --recursive -m user:jeremy:rwx dir1/
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| --recursive | Menerapkan perubahan secara recursive |
| -m | Modify ACL |
| user:jeremy:rwx | ACL untuk Jeremy |
| dir1/ | Target directory |

Perintah ini menerapkan ACL pada directory dan isi yang sudah ada di dalamnya.

### Menghapus ACL secara recursive

```bash
setfacl --recursive --remove user:jeremy dir1/
```

Perintah ini menghapus ACL Jeremy dari directory dan isi yang tercakup.

Catatan:
Recursive ACL yang diterapkan dengan cara ini tidak otomatis berarti file baru di masa mendatang akan mewarisi ACL tersebut. Untuk kebutuhan inheritance, terdapat konsep default ACL yang perlu dipelajari secara terpisah.

---

# PART 4 — FILE AND DIRECTORY ATTRIBUTES

## 16. Understanding File Attributes

Selain standard permissions dan ACL, Linux memiliki file attributes.

File attributes mengubah perilaku file pada level filesystem.

Materi ini berfokus pada dua attribute:

1. Append-only (`a`)
2. Immutable (`i`)

Utilities yang digunakan:

| Command | Fungsi |
|---|---|
| chattr | Mengubah file attributes |
| lsattr | Melihat file attributes |

Perlu diingat:
File attributes berbeda dari standard permissions dan ACL.

## 17. Append-Only Attribute

Append-only attribute menggunakan huruf:

```text
a
```

Ketika attribute ini aktif, file hanya dapat ditambahkan data baru pada bagian akhir.

Existing content tidak dapat di-overwrite atau diubah dengan operasi write biasa.

### A. Membuat file

```bash
echo "This is old content" > newfile
```

### B. Mengaktifkan append-only

```bash
sudo chattr +a newfile
```

### C. Membaca isi file

```bash
cat newfile
```

Output:

```text
This is old content
```

### D. Mencoba overwrite

```bash
echo "Replace with this content" > newfile
```

Operasi ini akan gagal karena file memiliki append-only attribute.

### E. Menambahkan data

```bash
echo "This is NEW content" >> newfile
```

Operasi append diperbolehkan.

Isi file:

```text
This is old content
This is NEW content
```

### F. Menghapus append-only attribute

```bash
sudo chattr -a newfile
```

Perbedaan operator:

| Command | Fungsi |
|---|---|
| chattr +a | Mengaktifkan append-only |
| chattr -a | Menghapus append-only |

Catatan:
Menurut materi, hanya root yang dapat mengaktifkan atau menonaktifkan attribute ini.

---

## 18. Immutable Attribute

Immutable attribute menggunakan huruf:

```text
i
```

Ketika attribute ini aktif, file menjadi tidak dapat dimodifikasi.

File tidak dapat:
- Diubah isinya.
- Di-rename.
- Dihapus.
- Dimodifikasi melalui operasi filesystem biasa.

Bahkan root tidak dapat melakukan operasi tersebut sampai immutable attribute dilepas.

### A. Mengaktifkan immutable

```bash
sudo chattr +i newfile
```

### B. Memeriksa attribute

```bash
lsattr newfile
```

Contoh output:

```text
----i-------- newfile
```

Huruf `i` menunjukkan immutable attribute aktif.

### C. Menghapus immutable

```bash
sudo chattr -i newfile
```

Setelah attribute dilepas, file kembali dapat dimodifikasi sesuai standard permissions dan ACL yang berlaku.

## 19. Checking Attributes with lsattr

Command:

```bash
lsattr newfile
```

Fungsi:
- Menampilkan attribute file.
- Membantu mengetahui mengapa file tidak dapat diubah atau dihapus.
- Membantu melakukan troubleshooting file permissions dan attributes.

`lsattr` juga dapat digunakan untuk memeriksa directory.

## 20. Other File Attributes

Linux memiliki attribute lain, misalnya:

```text
c
```

Dalam materi, `c` dikaitkan dengan compression.

Namun, dukungan attribute bergantung pada filesystem.

Contohnya, materi menyebutkan bahwa ext4 tidak mendukung on-the-fly compression melalui attribute tersebut.

Untuk mempelajari attribute lain:

```bash
man chattr
man lsattr
```

Jangan menganggap semua attribute memiliki efek yang sama pada semua filesystem.

---

# PART 5 — TROUBLESHOOTING

## 21. Troubleshooting Workflow

### Case 1 — User tidak dapat mengedit file

Periksa standard permissions:

```bash
ls -l file3
```

Periksa ACL:

```bash
getfacl file3
```

Perhatikan:
- Owner.
- Group.
- User-specific ACL.
- Group ACL.
- ACL mask.
- Effective permissions.

### Case 2 — File memiliki tanda plus (+)

Contoh:

```text
-rw-rw-r--+ 1 alex staff 25 file3
```

Tanda tersebut menunjukkan extended ACL information.

Periksa menggunakan:

```bash
getfacl file3
```

### Case 3 — File tidak dapat di-overwrite

Periksa apakah file menggunakan append-only:

```bash
lsattr file3
```

Jika terdapat `a`, file mungkin hanya mengizinkan operasi append.

### Case 4 — File tidak dapat diubah atau dihapus

Periksa immutable attribute:

```bash
lsattr file3
```

Jika terdapat `i`, attribute immutable aktif.

Jika memang berwenang dan perubahan diperlukan:

```bash
sudo chattr -i file3
```

### Case 5 — ACL tidak memberikan permission yang diharapkan

Periksa ACL mask:

```bash
getfacl file3
```

Perhatikan nilai `mask` dan `effective` permissions.

---

# PART 6 — PRODUCTION RELEVANCE

## 22. Relevance to DevOps, Cloud and SRE

Advanced filesystem permissions sering digunakan untuk menjaga keamanan file dan directory pada server Linux.

### Use Case 1 — Shared Application Files

Sebuah aplikasi memiliki file konfigurasi yang dimiliki user deployment.

Developer tertentu hanya perlu read access tanpa harus menjadi anggota group pemilik.

ACL dapat memberikan akses spesifik kepada developer tersebut.

### Use Case 2 — Log Management

Tim operasi perlu menambahkan data ke file tertentu tanpa mengubah isi sebelumnya.

Append-only attribute dapat digunakan untuk membatasi operasi file, sesuai kebutuhan dan dukungan filesystem.

Namun, append-only bukan pengganti centralized logging atau backup.

### Use Case 3 — Protecting Critical Files

Administrator ingin mencegah file konfigurasi tertentu diubah atau dihapus secara tidak sengaja.

Immutable attribute dapat memberikan perlindungan tambahan.

Tetapi attribute ini bukan pengganti:
- Proper access control.
- Backup.
- Change management.
- Configuration management.
- Security monitoring.

### Use Case 4 — Multi-user Server

Dalam server yang digunakan beberapa user atau tim, ACL membantu memberikan akses file secara granular tanpa mengubah ownership dan group membership yang sudah ada.

---

# PART 7 — COMMAND SUMMARY

## 23. Important Commands

| Command | Fungsi |
|---|---|
| ls -l | Melihat standard permissions |
| sudo apt install acl | Install ACL utilities |
| setfacl -m user:NAME:rw FILE | Memberikan ACL kepada user |
| setfacl -m group:NAME:rw FILE | Memberikan ACL kepada group |
| getfacl FILE | Melihat ACL |
| setfacl -m user:NAME:--- FILE | Mengatur ACL user tanpa permission |
| setfacl -x user:NAME FILE | Menghapus ACL user |
| setfacl -b FILE | Menghapus seluruh extended ACL |
| setfacl -R -m ... DIR | Menerapkan ACL secara recursive |
| setfacl -R -x ... DIR | Menghapus ACL secara recursive |
| chattr +a FILE | Mengaktifkan append-only |
| chattr -a FILE | Menonaktifkan append-only |
| chattr +i FILE | Mengaktifkan immutable |
| chattr -i FILE | Menonaktifkan immutable |
| lsattr FILE | Memeriksa file attributes |
| man chattr | Manual file attributes |
| man setfacl | Manual ACL |

Catatan:
Opsi pendek dan panjang yang digunakan dalam materi:
- `-m` setara dengan `--modify`.
- `-x` digunakan untuk menghapus ACL entry tertentu.
- `-b` menghapus seluruh extended ACL.
- `-R` setara dengan `--recursive`.

---

# PART 8 — KNOWLEDGE CHECK

## 24. Questions

Jawab pertanyaan berikut setelah mempelajari materi.

1. Apa keterbatasan standard Linux permissions?
2. Apa fungsi Access Control Lists?
3. Mengapa ACL lebih sesuai ketika hanya satu user membutuhkan akses ke satu file tertentu?
4. Apa fungsi setfacl?
5. Apa fungsi getfacl?
6. Apa arti tanda plus (+) pada output ls -l?
7. Apa fungsi ACL mask?
8. Apa perbedaan menghapus satu ACL entry dengan menghapus seluruh ACL?
9. Apa fungsi opsi recursive pada setfacl?
10. Apa perbedaan append-only dan immutable?
11. Apa fungsi chattr?
12. Apa fungsi lsattr?
13. Mengapa file dengan immutable attribute tidak dapat dihapus meskipun dijalankan oleh root?
14. Mengapa dukungan file attributes dapat berbeda antar-filesystem?
15. Dalam kondisi apa ACL lebih tepat digunakan dibanding mengubah ownership?

---

# 25. Completion Checklist

- [ ] Memahami standard Linux permissions.
- [ ] Memahami keterbatasan owner-group-others.
- [ ] Memahami konsep ACL.
- [ ] Memahami penggunaan setfacl.
- [ ] Memahami penggunaan getfacl.
- [ ] Memahami ACL mask.
- [ ] Memahami ACL untuk user dan group.
- [ ] Memahami recursive ACL.
- [ ] Memahami append-only attribute.
- [ ] Memahami immutable attribute.
- [ ] Memahami chattr dan lsattr.
- [ ] Memahami troubleshooting advanced permissions.
- [ ] Menyelesaikan Knowledge Check.

# 26. Learning Status

Status: THEORY — READY TO STUDY

Pelajari materi ini terlebih dahulu.

Setelah selesai, beri tahu instruktur dengan mengatakan:

"Sudah selesai, lanjut Lab."

Tahap berikutnya adalah hands-on lab menggunakan file dan directory khusus agar praktik ACL, append-only, dan immutable tidak mengubah file sistem.
