
# Create, Delete and Modify Local User Accounts

## 1. Informasi Materi

- **Course:** Linux Foundation Certified System Administrator (LFCS)
- **Topic:** Create, Delete and Modify Local User Accounts
- **Category:** Linux User and Account Management
- **Level:** Beginner – Intermediate

---

## 2. TL;DR

Linux memungkinkan administrator membuat dan mengelola akun pengguna secara terpisah untuk menjaga keamanan sistem dan membatasi hak akses berdasarkan kebutuhan pekerjaan.

Perintah utama yang dipelajari:

| Command | Fungsi |
|---|---|
| `adduser` | Membuat user baru |
| `passwd` | Mengatur password user |
| `deluser` | Menghapus user |
| `usermod` | Memodifikasi akun user |
| `whoami` | Menampilkan username saat ini |
| `id` | Menampilkan UID, GID, dan group |
| `chage` | Mengatur password aging |
| `cat /etc/passwd` | Melihat informasi akun user |

---

## 3. Learning Objectives

Setelah mempelajari materi ini, kamu diharapkan mampu:

1. Membuat local user account.
2. Mengatur password user.
3. Menghapus user account.
4. Memahami informasi akun dalam `/etc/passwd`.
5. Memahami UID dan GID.
6. Membuat system account.
7. Mengubah username, home directory, dan login shell.
8. Mengunci dan membuka kembali akun.
9. Mengatur account expiration.
10. Mengatur password expiration menggunakan `chage`.

---

## 4. Core Concepts

### 4.1 Local User Account

[Documentation] [Transcript]

Setiap orang yang membutuhkan akses login ke Linux server sebaiknya memiliki akun tersendiri.

User account memberikan beberapa manfaat:

- Melindungi personal files menggunakan permissions.
- Memungkinkan setiap pengguna memiliki konfigurasi sendiri.
- Membantu administrator mengatur privilege berdasarkan job role.
- Mengurangi risiko kerusakan akibat kesalahan penggunaan command.
- Meningkatkan keamanan sistem.

**Contoh situasi production:**

Sebuah server digunakan oleh tiga orang:

- Administrator: mengelola konfigurasi server.
- Developer: mengakses direktori aplikasi.
- Auditor: hanya membutuhkan akses untuk membaca log.

Dengan akun terpisah, administrator dapat memberikan permission sesuai kebutuhan masing-masing pengguna.

### 4.2 User Account dan System Account

Linux memiliki akun yang digunakan oleh manusia dan akun yang digunakan oleh program atau service.

| Jenis Account | Tujuan |
|---|---|
| Regular User | Digunakan manusia untuk login dan bekerja |
| System User | Digunakan program, service, atau daemon |

[Documentation]

System account biasanya menggunakan UID di bawah 1000 dan umumnya tidak membutuhkan home directory.

Contoh penggunaan system account:

- Database service.
- Web server daemon.
- Background service.

**Catatan:** System account tidak selalu berarti akun tersebut mustahil digunakan untuk login. Pengaturan login bergantung pada shell dan konfigurasi akun.

---

## 5. Creating a New Local User Account

### 5.1 Membuat User dengan adduser

[Documentation] [Transcript]

Gunakan command:

```bash
sudo adduser john
```

Proses yang terjadi:

1. Linux membuat user bernama `john`.
2. Linux membuat group bernama `john`.
3. Group tersebut menjadi primary group user.
4. Home directory dibuat di `/home/john`.
5. Default login shell menggunakan `/bin/bash`.
6. File dari `/etc/skel` disalin ke home directory.
7. Akun secara default tidak memiliki tanggal expiration.

Ketika menjalankan command, sistem akan meminta:

- Password.
- Konfirmasi password.
- Informasi tambahan seperti nama lengkap dan nomor telepon.
- Konfirmasi pembuatan akun.

Informasi tambahan dapat dilewati dengan menekan Enter.

### 5.2 Memeriksa Skeleton Directory

[Documentation]

Directory `/etc/skel` berisi file default yang akan disalin ke home directory user baru.

Periksa dengan:

```bash
ls -a /etc/skel
```

Contohnya, file konfigurasi default dapat disalin ke:

```text
/home/john/
```

### 5.3 Mengatur Password User

[Documentation]

Jika user belum memiliki password, gunakan:

```bash
sudo passwd john
```

Sistem akan meminta password baru dan konfirmasi password.

### 5.4 Menentukan UID secara Manual

[Documentation]

Secara default, `adduser` memilih UID berikutnya yang tersedia.

Untuk menentukan UID secara manual:

```bash
sudo adduser --uid 1100 smith
```

User `smith` akan dibuat menggunakan UID 1100.

---

## 6. Understanding /etc/passwd

### 6.1 Fungsi /etc/passwd

[Documentation] [Transcript]

File `/etc/passwd` menyimpan informasi dasar setiap user account di Linux.

Periksa dengan:

```bash
cat /etc/passwd
```

Contoh entry:

```text
john:x:1001:1001::/home/otherdirectory:/bin/othershell
```

Struktur field:

```text
username:password:UID:GID:comment:home_directory:login_shell
```

Penjelasan:

| Field | Keterangan |
|---|---|
| username | Nama akun |
| password | Placeholder `x`, password tersimpan di `/etc/shadow` |
| UID | User ID |
| GID | Primary Group ID |
| comment | Informasi tambahan |
| home_directory | Lokasi home directory |
| login_shell | Default shell user |

Contoh:

```text
john:x:1001:1001::/home/john:/bin/bash
```

Artinya:

- Username: john
- UID: 1001
- GID: 1001
- Home directory: `/home/john`
- Login shell: `/bin/bash`

### 6.2 Memeriksa File Ownership

[Documentation]

Melihat ownership menggunakan nama user dan group:

```bash
ls -l /home/
```

Melihat ownership menggunakan angka UID dan GID:

```bash
ls -ln /home/
```

Perbedaan:

- `ls -l`: menampilkan nama user dan group.
- `ls -ln`: menampilkan numeric UID dan GID.

---

## 7. Checking the Current User

### 7.1 Menggunakan whoami

[Documentation]

Untuk melihat username yang sedang digunakan:

```bash
whoami
```

Contoh output:

```text
aaron
```

### 7.2 Menggunakan id

[Documentation]

Untuk melihat UID, GID, dan group membership:

```bash
id
```

Contoh output:

```text
uid=1000(aaron) gid=1000(aaron) groups=1000(aaron),27(sudo),1005(family)
```

Penjelasan:

- UID 1000: User ID.
- GID 1000: Primary Group ID.
- Group 27: Keanggotaan group sudo.
- Group 1005: Keanggotaan group tambahan.

---

## 8. Creating a System Account

[Documentation] [Transcript]

System account biasanya digunakan oleh program dan daemon, bukan untuk aktivitas login interaktif manusia.

Buat system account:

```bash
sudo adduser --system --no-create-home sysacc
```

Penjelasan:

- `--system`: membuat system account.
- `--no-create-home`: tidak membuat home directory.
- `sysacc`: nama akun.

System account biasanya memiliki UID di bawah 1000.

Contoh penggunaan:

Sebuah database service dapat berjalan menggunakan system account khusus sehingga tidak perlu dijalankan menggunakan akun administrator.

---

## 9. Deleting a User Account

### 9.1 Menghapus User Tanpa Home Directory

[Documentation]

```bash
sudo deluser john
```

Command tersebut menghapus akun user, tetapi home directory tetap dipertahankan.

Contoh:

```text
/home/john
```

Directory tersebut masih dapat tersedia setelah akun dihapus.

Group dengan nama yang sama mungkin ikut dihapus apabila tidak memiliki anggota lain.

### 9.2 Menghapus User Beserta Home Directory

[Documentation]

```bash
sudo deluser --remove-home john
```

Command ini menghapus user sekaligus home directory dan mail spool miliknya.

**Perhatian:** Pastikan data user memang tidak lagi dibutuhkan sebelum menggunakan `--remove-home`.

---

## 10. Modifying User Accounts with usermod

[Documentation] [Transcript]

Command `usermod` digunakan untuk mengubah konfigurasi akun user yang sudah ada.

### 10.1 Mengubah Home Directory

Mengubah home directory sekaligus memindahkan file:

```bash
sudo usermod --home /home/otherdirectory --move-home john
```

Penjelasan:

- `--home`: menentukan home directory baru.
- `--move-home`: memindahkan isi home directory lama ke lokasi baru.

Contoh perubahan:

```text
/home/john
```

Menjadi:

```text
/home/otherdirectory
```

### 10.2 Mengubah Username

Mengubah username `john` menjadi `jane`:

```bash
sudo usermod --login jane john
```

Bentuk singkat:

```bash
sudo usermod -l jane john
```

### 10.3 Mengubah Login Shell

Mengubah login shell user:

```bash
sudo usermod --shell /bin/othershell jane
```

Bentuk singkat:

```bash
sudo usermod -s /bin/othershell jane
```

Login shell menentukan program shell yang digunakan ketika user memulai login session.

### 10.4 Locking an Account

Mengunci akun:

```bash
sudo usermod --lock jane
```

Bentuk singkat:

```bash
sudo usermod -L jane
```

Tujuannya adalah menonaktifkan autentikasi password akun tersebut tanpa menghapus user.

**Catatan penting dari transcript:**

Mengunci password tidak selalu memblokir semua metode login. User masih mungkin dapat login menggunakan SSH key apabila metode tersebut telah dikonfigurasi sebelumnya.

### 10.5 Unlocking an Account

Membuka kembali akun:

```bash
sudo usermod --unlock jane
```

Bentuk singkat:

```bash
sudo usermod -U jane
```

### 10.6 Setting Account Expiration

Menentukan tanggal expiration:

```bash
sudo usermod --expiredate 2028-12-10 jane
```

Format tanggal:

```text
YYYY-MM-DD
```

Jika tanggal expiration telah tercapai, user tidak dapat login.

Mengatur expiration agar langsung berlaku dapat dilakukan menggunakan tanggal di masa lalu.

Menghapus tanggal expiration:

```bash
sudo usermod --expiredate "" jane
```

---

## 11. Managing Password Expiration with chage

### 11.1 Perbedaan Account Expiration dan Password Expiration

[Documentation] [Transcript]

Keduanya memiliki fungsi berbeda.

| Account Expiration | Password Expiration |
|---|---|
| Menonaktifkan login akun | Memaksa user mengganti password |
| Akun tidak dapat digunakan untuk login setelah expired | Akun tetap ada dan dapat digunakan setelah password diperbarui |
| Dikelola melalui `usermod --expiredate` | Dikelola melalui `chage` |

### 11.2 Memaksa Password Diganti pada Login Berikutnya

```bash
sudo chage --lastday 0 jane
```

Bentuk singkat:

```bash
sudo chage -d 0 jane
```

Ketika user login berikutnya, sistem akan meminta penggantian password.

### 11.3 Mengatur Maximum Password Age

Memaksa password diperbarui setiap 30 hari:

```bash
sudo chage --maxdays 30 jane
```

### 11.4 Membuat Password Tidak Expire

```bash
sudo chage --maxdays -1 jane
```

### 11.5 Melihat Password Aging Configuration

```bash
sudo chage --list jane
```

Command tersebut menampilkan informasi password aging dan expiration akun.

---

## 12. Command Cheat Sheet

| Kebutuhan | Command |
|---|---|
| Membuat user | `sudo adduser john` |
| Membuat user dengan UID tertentu | `sudo adduser --uid 1100 smith` |
| Mengatur password | `sudo passwd john` |
| Menghapus user | `sudo deluser john` |
| Menghapus user dan home | `sudo deluser --remove-home john` |
| Melihat user saat ini | `whoami` |
| Melihat UID dan GID | `id` |
| Melihat daftar akun | `cat /etc/passwd` |
| Melihat ownership | `ls -l /home/` |
| Melihat numeric ownership | `ls -ln /home/` |
| Membuat system account | `sudo adduser --system --no-create-home sysacc` |
| Mengubah home directory | `sudo usermod --home /home/newhome --move-home john` |
| Mengubah username | `sudo usermod -l jane john` |
| Mengubah login shell | `sudo usermod -s /bin/bash jane` |
| Mengunci akun | `sudo usermod --lock jane` |
| Membuka akun | `sudo usermod --unlock jane` |
| Mengatur account expiration | `sudo usermod --expiredate 2028-12-10 jane` |
| Memaksa password change | `sudo chage -d 0 jane` |
| Password berlaku 30 hari | `sudo chage --maxdays 30 jane` |
| Password tidak expire | `sudo chage --maxdays -1 jane` |
| Melihat password aging | `sudo chage --list jane` |

---

## 13. Production Relevance

Materi ini sangat penting dalam pekerjaan Linux System Administrator, Cloud Engineer, DevOps Engineer, dan SRE.

Contoh penerapan:

### A. Employee Account Management

Ketika karyawan baru bergabung, administrator membuat akun Linux sesuai role dan kebutuhan aksesnya.

### B. Temporary Access

Jika seseorang hanya membutuhkan akses sampai tanggal tertentu, administrator dapat mengatur account expiration.

### C. Service Account

Service seperti database atau web server dapat dijalankan menggunakan system account tersendiri.

### D. Security Incident

Jika akun dicurigai mengalami compromise, administrator dapat mengunci akun untuk menghentikan autentikasi password.

### E. Password Policy

Administrator dapat mengatur masa berlaku password dan mewajibkan penggantian password ketika diperlukan.

**Prinsip yang perlu dipahami:**

- Setiap user harus menggunakan akun masing-masing.
- Berikan akses sesuai kebutuhan pekerjaan.
- Hindari menggunakan akun root untuk aktivitas sehari-hari.
- Jangan menghapus home directory sebelum memastikan data tidak dibutuhkan.
- Bedakan penguncian password, account expiration, dan password expiration.

---

## 14. Troubleshooting

### Problem 1: User Already Exists

Periksa apakah user sudah tersedia:

```bash
id john
```

Jika user sudah ada, jangan membuat akun duplikat.

### Problem 2: User Tidak Ditemukan

Periksa informasi akun:

```bash
grep '^john:' /etc/passwd
```

### Problem 3: Tidak Bisa Mengubah User

Pastikan command dijalankan menggunakan privilege administrator:

```bash
sudo usermod -l jane john
```

### Problem 4: Home Directory Tidak Berpindah

Periksa konfigurasi home directory:

```bash
getent passwd john
```

Periksa juga direktori:

```bash
ls -ld /home/john /home/otherdirectory
```

### Problem 5: Akun Tidak Bisa Login

Periksa informasi akun:

```bash
sudo chage --list jane
```

Periksa status password account:

```bash
sudo passwd -S jane
```

Perhatikan kemungkinan account expiration atau password locking.

---

## 15. Important Glossary

| Term | Penjelasan |
|---|---|
| User Account | Akun pengguna Linux |
| UID | User ID, identitas numerik user |
| GID | Group ID, identitas numerik group |
| Primary Group | Group utama milik user |
| Supplementary Group | Group tambahan yang diikuti user |
| Home Directory | Direktori personal user |
| Login Shell | Shell yang digunakan ketika login |
| System Account | Akun yang digunakan program atau service |
| Daemon | Program yang berjalan sebagai background service |
| Skeleton Directory | `/etc/skel`, sumber file default untuk home user baru |
| Account Expiration | Masa berlaku akun |
| Password Expiration | Masa berlaku password |
| Password Aging | Pengaturan umur dan masa berlaku password |

---

## 16. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman.

1. Apa fungsi `adduser`?
2. Apa perbedaan `deluser john` dan `deluser --remove-home john`?
3. Apa fungsi UID dan GID?
4. Apa isi utama file `/etc/passwd`?
5. Apa fungsi `/etc/skel`?
6. Apa perbedaan regular user dan system account?
7. Apa fungsi `usermod --move-home`?
8. Apa perbedaan `usermod --lock` dan `usermod --expiredate`?
9. Apa perbedaan account expiration dan password expiration?
10. Apa fungsi `chage --maxdays 30`?

---

## 17. Learning Checklist

- [ ] Memahami local user account.
- [ ] Memahami regular user dan system account.
- [ ] Bisa membuat user dengan `adduser`.
- [ ] Bisa mengatur password menggunakan `passwd`.
- [ ] Memahami `/etc/passwd`.
- [ ] Memahami UID dan GID.
- [ ] Bisa memeriksa akun menggunakan `whoami` dan `id`.
- [ ] Bisa menghapus user dengan `deluser`.
- [ ] Bisa mengubah akun dengan `usermod`.
- [ ] Bisa lock dan unlock user.
- [ ] Bisa mengatur account expiration.
- [ ] Bisa mengatur password expiration menggunakan `chage`.

---

## 18. Planned Hands-on Lab

Setelah mempelajari teori, materi ini akan dilanjutkan dengan hands-on lab yang mencakup:

1. Inspect existing user accounts.
2. Create regular user accounts.
3. Configure password.
4. Inspect `/etc/passwd`, UID, and GID.
5. Create system account.
6. Modify home directory.
7. Rename user.
8. Change login shell.
9. Lock and unlock user.
10. Configure account expiration.
11. Configure password aging.
12. Perform negative testing.
13. Cleanup test accounts.

---

## 19. Source Notes

- [Documentation] KodeKloud — Create Delete and Modify Local User Accounts.
- [Transcript] KodeKloud lesson video — Create, Delete and Modify Local User Accounts.
- Penjelasan tambahan ditandai sebagai [Tambahan] apabila berasal dari konteks Linux administration di luar materi utama.

**Status:** Theory completed. Hands-on Lab belum dimulai.
