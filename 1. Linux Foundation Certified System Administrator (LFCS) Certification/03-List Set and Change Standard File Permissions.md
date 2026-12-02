# List, Set and Change Standard File Permissions

> **Level:** Beginner  
> **Category:** Linux Administration / Filesystem Management  
> **Source:** KodeKloud — Linux Foundation Certified System Administrator (LFCS)  
> **Lesson:** List, Set and Change Standard File Permissions

## 1. TL;DR

- `ls -l` digunakan untuk melihat file permissions, user owner, dan group owner.
- Setiap file dan directory Linux memiliki user owner dan group owner.
- `chgrp` digunakan untuk mengubah group ownership.
- `chown` digunakan untuk mengubah user ownership dan group ownership.
- `chmod` digunakan untuk mengubah file dan directory permissions.
- Linux menggunakan tiga jenis permission utama: Read (`r`), Write (`w`), dan Execute (`x`).
- Permissions dibagi menjadi tiga kelompok: User, Group, dan Others.
- Permission pada regular file dan directory memiliki fungsi yang berbeda.
- `chmod` mendukung symbolic notation menggunakan `+`, `-`, dan `=`.
- `chmod` juga mendukung octal notation seperti `640`, `755`, dan `777`.
- `stat` digunakan untuk melihat metadata dan permission file.

## 2. Prasyarat

Sebelum mempelajari Linux File Permissions, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Linux Filesystem | Struktur penyimpanan file dan directory di Linux |
| User | Identitas pengguna pada sistem Linux |
| Group | Kumpulan user yang dapat memiliki hak akses bersama |
| File Ownership | Informasi pemilik file dan group |
| File Permissions | Hak akses terhadap file dan directory |
| Root User | User dengan hak administratif tertinggi |
| Regular File | File yang menyimpan data |
| Directory | Tempat menyimpan file dan subdirectory |
| Linux Command Line | Interface untuk menjalankan command Linux |

Pastikan kamu memahami penggunaan terminal Linux dan command dasar seperti `ls`, `cat`, `mkdir`, dan `sudo`.

## 3. Konsep Inti

### 3.1 Understanding File Ownership

[Dokumentasi] Setiap file dan directory di Linux dimiliki oleh user tertentu dan memiliki group yang terkait.

Untuk melihat informasi ownership dan permissions, gunakan:

```bash
ls -l
```

Contoh output:

```text
-rw-r----- 1 aaron family 49 Oct 27 14:41 family_dog.jpg
```

Informasi yang ditampilkan:

| Component | Penjelasan |
|---|---|
| Permissions | Hak akses file |
| Link Count | Jumlah hard links |
| User Owner | User pemilik file |
| Group Owner | Group yang terkait dengan file |
| Size | Ukuran file |
| Date | Waktu modifikasi |
| Filename | Nama file |

Dalam contoh tersebut:

- User owner adalah `aaron`.
- Group owner adalah `family`.
- File memiliki permission `rw-r-----`.

### 3.2 Changing Group Ownership with chgrp

[Dokumentasi] Command `chgrp` digunakan untuk mengubah group owner sebuah file atau directory.

Syntax:

```bash
chgrp GROUP_NAME FILE_OR_DIRECTORY
```

Contoh:

```bash
chgrp sudo family_dog.jpg
```

Command tersebut mengubah group owner `family_dog.jpg` menjadi `sudo`.

Untuk melihat group yang dimiliki user saat ini, gunakan:

```bash
groups
```

Contoh output:

```text
aaron sudo family
```

Artinya user `aaron` merupakan anggota group:

- `aaron`
- `sudo`
- `family`

[Dokumentasi] User biasa hanya dapat mengubah group file ke group yang menjadi anggotanya. Root dapat mengubah group file ke group lain yang tersedia pada sistem.

### 3.3 Changing User Ownership with chown

[Dokumentasi] Command `chown` digunakan untuk mengubah user owner file atau directory.

Syntax:

```bash
sudo chown NEW_OWNER FILE_OR_DIRECTORY
```

Contoh:

```bash
sudo chown jane family_dog.jpg
```

Command tersebut mengubah user owner file menjadi `jane`.

Untuk mengubah user owner dan group owner sekaligus:

```bash
sudo chown aaron:family family_dog.jpg
```

Artinya:

- User owner menjadi `aaron`.
- Group owner menjadi `family`.

Contoh alur perubahan ownership:

```bash
ls -l family_dog.jpg

chgrp sudo family_dog.jpg

ls -l family_dog.jpg

sudo chown jane family_dog.jpg

ls -l family_dog.jpg

sudo chown aaron:family family_dog.jpg

ls -l family_dog.jpg
```

Hasil perubahan:

| Tahapan | User Owner | Group Owner |
|---|---|---|
| Kondisi awal | aaron | family |
| Setelah `chgrp sudo` | aaron | sudo |
| Setelah `chown jane` | jane | sudo |
| Setelah `chown aaron:family` | aaron | family |

### 3.4 Understanding ls -l Output and Permissions

[Dokumentasi] Command `ls -l` menampilkan informasi permissions pada bagian awal output.

Contoh:

```text
-rwxrwxrwx. 1 aaron family 49 Oct 27 14:41 family_dog.jpg
```

Karakter pertama menunjukkan jenis filesystem entry:

| Character | File Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |

Sembilan karakter berikutnya menunjukkan permissions.

Strukturnya:

```text
-rwx rwx rwx
 │   │   │
 │   │   └── Others
 │   └────── Group
 └────────── User / Owner
```

Tiga kelompok permission:

| Group | Symbol | Keterangan |
|---|---|---|
| User | `u` | Pemilik file |
| Group | `g` | Group pemilik file |
| Others | `o` | User selain owner dan anggota group |

Contoh:

```text
-rwxr-x---
```

Artinya:

- Owner memiliki read, write, dan execute.
- Group memiliki read dan execute.
- Others tidak memiliki permission.

### 3.5 Understanding Read, Write, Execute

[Dokumentasi] Linux menggunakan tiga jenis permission utama:

| Permission | Symbol | Fungsi |
|---|---|---|
| Read | `r` | Membaca |
| Write | `w` | Mengubah |
| Execute | `x` | Menjalankan atau mengakses |

Arti permission berbeda antara regular file dan directory.

#### A. Permissions for Files

| Permission | Fungsi |
|---|---|
| `r` | Membaca isi file |
| `w` | Mengubah isi file |
| `x` | Menjalankan file sebagai program atau script |

Contoh:

```text
-rwxr-xr--
```

- Owner dapat membaca, mengubah, dan menjalankan file.
- Group dapat membaca dan menjalankan file.
- Others hanya dapat membaca file.

#### B. Permissions for Directories

| Permission | Fungsi |
|---|---|
| `r` | Melihat daftar isi directory |
| `w` | Membuat atau menghapus entry dalam directory |
| `x` | Memasuki atau mengakses directory |

Contoh command:

```bash
ls Pictures/
```

Command tersebut digunakan untuk melihat isi directory.

Untuk membuat subdirectory:

```bash
mkdir Pictures/Family
```

Untuk masuk ke directory:

```bash
cd Pictures/
```

Penting:

- `r` diperlukan untuk membaca daftar isi directory.
- `w` diperlukan untuk mengubah entry directory.
- `x` diperlukan untuk mengakses directory dan menelusuri isinya.

### 3.6 How Linux Evaluates Permissions

[Dokumentasi] Linux menentukan permission berdasarkan identitas user yang sedang mengakses file.

Urutan evaluasinya:

1. Jika user merupakan owner file, permission User berlaku.
2. Jika bukan owner tetapi anggota group file, permission Group berlaku.
3. Jika bukan owner dan bukan anggota group, permission Others berlaku.

Contoh:

```text
-r--rw---- 1 aaron family 49 family_dog.jpg
```

Kondisi:

- Owner: `aaron`.
- Group: `family`.
- Owner permission: `r--`.
- Group permission: `rw-`.
- Others permission: `---`.

Apakah Aaron dapat menulis ke file tersebut?

Jawabannya: Tidak.

Meskipun Aaron anggota group `family`, permission yang berlaku adalah permission owner karena Aaron merupakan pemilik file.

Contoh command:

```bash
echo "Add this content to file" >> family_dog.jpg
```

Contoh error:

```text
bash: family_dog.jpg: Permission denied
```

Jika user `jane` bukan owner tetapi anggota group `family`, maka permission group dapat berlaku untuk Jane.

[Tambahan] Pemilihan kelas permission dasar tersebut dapat dipengaruhi mekanisme akses tambahan seperti ACL dan security modules.

### 3.7 Changing File Permissions with chmod

[Dokumentasi] Command `chmod` digunakan untuk mengubah permissions file atau directory.

Syntax:

```bash
chmod PERMISSIONS FILE_OR_DIRECTORY
```

Terdapat dua metode utama:

1. Symbolic notation.
2. Octal notation.

#### A. Symbolic Notation

Symbolic notation menggunakan huruf untuk menentukan kelompok user dan operator untuk mengubah permission.

| Symbol | Meaning |
|---|---|
| `u` | User / Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |

Operator yang digunakan:

| Operator | Fungsi |
|---|---|
| `+` | Menambahkan permission |
| `-` | Menghapus permission |
| `=` | Menetapkan permission secara tepat |

**Menambahkan permission dengan `+`**

Contoh:

```bash
chmod u+w family_dog.jpg
```

Command tersebut menambahkan write permission untuk owner.

Sebelum:

```text
-r--rw---- 1 aaron family 49 family_dog.jpg
```

Sesudah:

```text
-rw-rw---- 1 aaron family 49 family_dog.jpg
```

**Menghapus permission dengan `-`**

Contoh:

```bash
chmod o-r family_dog.jpg
```

Command tersebut menghapus read permission untuk others.

Contoh lain:

```bash
chmod u-x script.sh
chmod g-w report.txt
chmod o-rwx private.txt
```

**Menetapkan permission dengan `=`**

Contoh:

```bash
chmod g=r family_dog.jpg
```

Command tersebut menetapkan group permission menjadi read-only.

Jika sebelumnya group memiliki `rw-`, hasilnya menjadi `r--`.

Untuk menghapus semua permission group:

```bash
chmod g= family_dog.jpg
```

**Menggabungkan beberapa perubahan**

Contoh:

```bash
chmod u+rw,g=r,o= family_dog.jpg
```

Artinya:

- Owner mendapatkan read dan write.
- Group hanya mendapatkan read.
- Others tidak memiliki permission.

Hasil:

```text
-rw-r-----
```

### 3.8 Setting Permissions with Octal Notation

[Dokumentasi] Selain symbolic notation, `chmod` dapat menggunakan octal notation.

Nilai dasar permission:

| Permission | Nilai |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

Nilai tersebut dijumlahkan untuk mendapatkan permission masing-masing kelompok.

#### A. Permission 640

Contoh:

```text
-rw-r-----
```

Perhitungannya:

| Group | Permission | Calculation | Octal |
|---|---|---|---:|
| Owner | `rw-` | 4 + 2 | 6 |
| Group | `r--` | 4 | 4 |
| Others | `---` | 0 | 0 |

Hasil:

```text
640
```

Command:

```bash
chmod 640 family_dog.jpg
```

#### B. Permission 755

Contoh:

```text
-rwxr-xr-x
```

Perhitungannya:

| Group | Permission | Calculation | Octal |
|---|---|---|---:|
| Owner | `rwx` | 4 + 2 + 1 | 7 |
| Group | `r-x` | 4 + 1 | 5 |
| Others | `r-x` | 4 + 1 | 5 |

Hasil:

```text
755
```

Command:

```bash
chmod 755 script.sh
```

#### C. Permission 777

Contoh:

```text
-rwxrwxrwx
```

Perhitungannya:

| Group | Permission | Calculation | Octal |
|---|---|---|---:|
| Owner | `rwx` | 4 + 2 + 1 | 7 |
| Group | `rwx` | 4 + 2 + 1 | 7 |
| Others | `rwx` | 4 + 2 + 1 | 7 |

Hasil:

```text
777
```

Command:

```bash
chmod 777 file.txt
```

> [!WARNING]
> Permission `777` memberikan read, write, dan execute kepada semua kelompok. Penggunaan permission ini harus dipertimbangkan dengan hati-hati pada production environment.

### 3.9 Understanding Binary and Octal Conversion

[Dokumentasi] Setiap kelompok permission terdiri dari tiga bit binary.

| Binary | Permission | Octal |
|---|---|---:|
| `000` | `---` | 0 |
| `001` | `--x` | 1 |
| `010` | `-w-` | 2 |
| `011` | `-wx` | 3 |
| `100` | `r--` | 4 |
| `101` | `r-x` | 5 |
| `110` | `rw-` | 6 |
| `111` | `rwx` | 7 |

Contoh:

```text
rw-r-----
```

Konversi:

```text
Owner: 110 = 6
Group: 100 = 4
Others: 000 = 0
```

Hasil:

```text
640
```

Cara cepat menghitung:

- Read = 4
- Write = 2
- Execute = 1

Jumlahkan nilai permission yang aktif pada setiap kelompok.

### 3.10 Understanding stat Command

[Dokumentasi] Command `stat` digunakan untuk melihat metadata file secara lebih detail.

Command:

```bash
stat family_dog.jpg
```

Contoh output:

```text
File: family_dog.jpg
Size: 49            Blocks: 8          IO Block: 4096   regular file
Device: fd00h/64768d Inode: 52946177    Links: 1
Access: (0640/-rw-r-----)  Uid: ( 1000/ aaron)   Gid: (  27/ sudo)
```

Informasi penting:

| Field | Penjelasan |
|---|---|
| File | Nama file |
| Size | Ukuran file |
| Inode | Nomor inode |
| Links | Jumlah hard links |
| Access | Permission dalam octal dan symbolic notation |
| Uid | User ID pemilik file |
| Gid | Group ID pemilik file |

Contoh:

```text
Access: (0640/-rw-r-----)
```

Artinya:

- `0640` adalah octal permission.
- `-rw-r-----` adalah symbolic permission.

## 4. Diagram

### 4.1 File Ownership Structure

```mermaid
flowchart TD
    A["Linux File"] --> B["User Owner"]
    A --> C["Group Owner"]
    A --> D["Permissions"]
    D --> E["User"]
    D --> F["Group"]
    D --> G["Others"]
```

Diagram menunjukkan bahwa sebuah file memiliki user owner, group owner, dan permission untuk tiga kelompok akses.

### 4.2 Permission Structure

```mermaid
flowchart TD
    A["File Permissions"] --> B["User / Owner"]
    A --> C["Group"]
    A --> D["Others"]
    B --> E["Read Write Execute"]
    C --> F["Read Write Execute"]
    D --> G["Read Write Execute"]
```

### 4.3 Permission Evaluation

```mermaid
flowchart TD
    A["User Accesses File"] --> B{"Is User the Owner?"}
    B -->|Yes| C["Apply User Permissions"]
    B -->|No| D{"Is User in File Group?"}
    D -->|Yes| E["Apply Group Permissions"]
    D -->|No| F["Apply Others Permissions"]
```

### 4.4 chmod Workflow

```mermaid
flowchart TD
    A["Identify File"] --> B["Check Current Permissions"]
    B --> C["Choose Symbolic or Octal"]
    C --> D["Run chmod"]
    D --> E["Verify with ls -l"]
    E --> F["Verify with stat"]
```

## 5. Cara Kerja / Alur

### 5.1 Inspect File Ownership and Permissions

Pertama, periksa file:

```bash
ls -l family_dog.jpg
```

Identifikasi:

- User owner.
- Group owner.
- User permissions.
- Group permissions.
- Others permissions.

### 5.2 Check User Groups

Gunakan:

```bash
groups
```

Command tersebut menampilkan group yang menjadi anggota user saat ini.

### 5.3 Change Group Ownership

Jika group owner perlu diubah:

```bash
chgrp sudo family_dog.jpg
```

### 5.4 Change User Ownership

Jika user owner perlu diubah:

```bash
sudo chown jane family_dog.jpg
```

Untuk mengubah user dan group sekaligus:

```bash
sudo chown aaron:family family_dog.jpg
```

### 5.5 Change Permissions

Gunakan symbolic notation:

```bash
chmod u+w family_dog.jpg
```

Atau octal notation:

```bash
chmod 640 family_dog.jpg
```

### 5.6 Verify Changes

Periksa hasil:

```bash
ls -l family_dog.jpg
```

Kemudian:

```bash
stat family_dog.jpg
```

Pastikan ownership dan permissions sudah sesuai kebutuhan.

## 6. Cheat Sheet Command

```bash
# Melihat ownership dan permissions
ls -l

# Melihat group user
groups

# Melihat identitas dan group user
id aaron

# Mengubah group owner
chgrp sudo family_dog.jpg

# Mengubah user owner
sudo chown jane family_dog.jpg

# Mengubah user dan group sekaligus
sudo chown aaron:family family_dog.jpg

# Menambahkan write permission untuk owner
chmod u+w family_dog.jpg

# Menghapus read permission untuk others
chmod o-r family_dog.jpg

# Menetapkan group hanya read
chmod g=r family_dog.jpg

# Menghapus seluruh permission group
chmod g= family_dog.jpg

# Menggabungkan perubahan permission
chmod u+rw,g=r,o= family_dog.jpg

# Mengatur permission 640
chmod 640 family_dog.jpg

# Mengatur permission 755
chmod 755 script.sh

# Melihat metadata file
stat family_dog.jpg
```

## 7. Hands-on Lab

### Objective

Mempraktikkan penggunaan `ls -l`, `chgrp`, `chown`, `chmod`, dan `stat` untuk mengelola ownership dan permissions.

### Prasyarat

- Linux Playground atau Linux environment.
- Terminal Linux.
- User yang dapat membuat file dan directory.
- `sudo` jika diperlukan untuk perubahan ownership.

### Task 1 — Create a Test File

Buat directory latihan:

```bash
mkdir -p /tmp/permission-lab
cd /tmp/permission-lab
```

Buat file:

```bash
echo "Linux permissions practice" > document.txt
```

Periksa:

```bash
ls -l document.txt
```

### Task 2 — Inspect File Ownership

Jalankan:

```bash
ls -l document.txt
```

Kemudian:

```bash
stat document.txt
```

Identifikasi:

- User owner.
- Group owner.
- Permission string.
- Octal permission.

### Task 3 — Change File Permissions

Atur permission:

```bash
chmod 640 document.txt
```

Verifikasi:

```bash
ls -l document.txt
stat document.txt
```

Expected permission:

```text
-rw-r-----
```

### Task 4 — Modify Symbolic Permissions

Tambahkan write permission untuk owner:

```bash
chmod u+w document.txt
```

Hapus read permission untuk others:

```bash
chmod o-r document.txt
```

Verifikasi:

```bash
ls -l document.txt
```

### Task 5 — Change Group Ownership

Periksa group:

```bash
groups
```

Pilih salah satu group yang menjadi anggota user, kemudian gunakan:

```bash
chgrp GROUP_NAME document.txt
```

Verifikasi:

```bash
ls -l document.txt
```

### Task 6 — Analyze Permissions

Jawab pertanyaan:

1. Siapa user owner file?
2. Apa group owner file?
3. Apa permission file saat ini?
4. Apa arti permission `640`?
5. Apa perbedaan permission file dan directory?

### Expected Result

- File berhasil dibuat.
- Ownership dapat diperiksa.
- Permission berhasil diubah.
- Group owner dapat diperiksa dan diubah sesuai hak akses.
- Metadata dapat diverifikasi menggunakan `stat`.

## 8. Penerapan di Production

### 8.1 Application Security

Administrator dapat membatasi akses terhadap file aplikasi.

Contoh:

```bash
sudo chown appuser:appgroup application.conf
chmod 640 application.conf
```

File hanya memberikan read dan write kepada owner serta read kepada group.

### 8.2 Shared Directory

Group ownership dapat digunakan untuk mengelola akses bersama dalam sebuah tim.

Contoh:

```bash
sudo chgrp developers /srv/project
```

### 8.3 Script Execution

Script automation memerlukan execute permission agar dapat dijalankan.

Contoh:

```bash
chmod u+x deploy.sh
```

### 8.4 Configuration Management

File konfigurasi yang sensitif dapat dibatasi aksesnya.

Contoh:

```bash
chmod 600 database.conf
```

### 8.5 Linux Troubleshooting

Ketika aplikasi mengalami `Permission denied`, administrator dapat memeriksa:

- User yang menjalankan aplikasi.
- Group user.
- Ownership file.
- Permissions file.
- Permissions parent directory.

## 9. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| `chmod` Symbolic | Mudah mengubah permission tertentu | Perlu memahami operator | Perubahan permission bertahap |
| `chmod` Octal | Ringkas dan langsung menetapkan permission | Perlu memahami perhitungan angka | Standardisasi permissions |
| `chown` | Mengubah user ownership | Memerlukan privileges yang sesuai | Ownership management |
| `chgrp` | Mengubah group ownership | User biasa terbatas pada group membership | Shared access management |
| `stat` | Menampilkan metadata detail | Tidak mengubah permission | Verification dan troubleshooting |

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `Permission denied` | User tidak memiliki permission yang diperlukan | Periksa menggunakan `ls -l` |
| Tidak dapat mengubah ownership | Tidak memiliki root privileges | Gunakan `sudo` jika berwenang |
| Tidak dapat mengubah group | User bukan anggota group tujuan | Periksa menggunakan `groups` |
| Script tidak dapat dijalankan | Execute permission belum tersedia | Periksa menggunakan `ls -l` |
| File tidak dapat dibaca | Read permission tidak tersedia | Periksa permission file |
| Directory tidak dapat diakses | Execute permission directory tidak tersedia | Periksa permission directory |
| Permission tidak sesuai | Command `chmod` salah | Periksa symbolic atau octal notation |
| Ownership tidak sesuai | User atau group owner salah | Periksa menggunakan `ls -l` |

## 11. Glossary

| Term | Meaning |
|---|---|
| File Ownership | Informasi kepemilikan file |
| User Owner | User pemilik file |
| Group Owner | Group yang terkait dengan file |
| File Permissions | Hak akses file |
| Read | Hak membaca |
| Write | Hak mengubah |
| Execute | Hak menjalankan |
| User | Pemilik file dalam permission model |
| Group | Kelompok user |
| Others | User selain owner dan group |
| `chmod` | Command untuk mengubah permissions |
| `chown` | Command untuk mengubah user ownership |
| `chgrp` | Command untuk mengubah group ownership |
| Symbolic Notation | Representasi permission menggunakan huruf |
| Octal Notation | Representasi permission menggunakan angka |
| `stat` | Command untuk melihat metadata file |

## 12. Yang Saya Pelajari

- Saya memahami cara melihat ownership dan permissions menggunakan `ls -l`.
- Saya memahami perbedaan user owner dan group owner.
- Saya dapat menggunakan `chgrp` untuk mengubah group ownership.
- Saya dapat menggunakan `chown` untuk mengubah user ownership.
- Saya memahami perbedaan permission pada regular file dan directory.
- Saya memahami cara Linux mengevaluasi User, Group, dan Others permissions.
- Saya dapat menggunakan `chmod` dengan symbolic notation.
- Saya dapat menggunakan `chmod` dengan octal notation.
- Saya memahami perhitungan permission menggunakan nilai 4, 2, dan 1.
- Saya dapat memeriksa metadata file menggunakan `stat`.

## 13. Checklist

- [ ] Memahami File Ownership.
- [ ] Memahami User Owner.
- [ ] Memahami Group Owner.
- [ ] Memahami penggunaan `ls -l`.
- [ ] Memahami penggunaan `groups`.
- [ ] Memahami penggunaan `chgrp`.
- [ ] Memahami penggunaan `chown`.
- [ ] Memahami struktur permission `rwx`.
- [ ] Memahami permission regular file.
- [ ] Memahami permission directory.
- [ ] Memahami permission evaluation.
- [ ] Memahami symbolic notation.
- [ ] Memahami operator `+`, `-`, dan `=`.
- [ ] Memahami octal notation.
- [ ] Memahami permission `640`, `755`, dan `777`.
- [ ] Memahami penggunaan `stat`.
- [ ] Memahami penerapan file permissions dalam production.

## 14. Referensi

- [KodeKloud — Linux Foundation Certified System Administrator (LFCS)](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs)
- KodeKloud — List, Set and Change Standard File Permissions.
- Linux Manual — [chmod](https://man7.org/linux/man-pages/man1/chmod.1.html)
- Linux Manual — [chown](https://man7.org/linux/man-pages/man1/chown.1.html)
- Linux Manual — [chgrp](https://man7.org/linux/man-pages/man1/chgrp.1.html)
- Linux Manual — [stat](https://man7.org/linux/man-pages/man1/stat.1.html)