
# Lab - Create, Delete and Modify Local User Accounts

## 1. Lab Information

| Item | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Module | User and Account Management |
| Topic | Create, Delete and Modify Local User Accounts |
| Level | Beginner - Intermediate |
| Environment | KodeKloud Linux Playground / Ubuntu VM |
| Estimated Duration | 60-90 minutes |
| Lab Type | Hands-on System Administration |

---

## 2. Lab Overview

### Scenario

Kamu bekerja sebagai Linux System Administrator di sebuah perusahaan.

Perusahaan memiliki beberapa kebutuhan pengelolaan akun:

1. Membuat akun untuk karyawan baru.
2. Mengatur password akun.
3. Memastikan UID, GID, dan home directory sesuai.
4. Membuat system account untuk service.
5. Mengubah username dan konfigurasi akun.
6. Mengunci akun sementara.
7. Mengatur account expiration.
8. Mengatur password aging.
9. Menghapus akun percobaan setelah pekerjaan selesai.

Kamu harus menyelesaikan seluruh pekerjaan tanpa mengganggu akun sistem yang sudah tersedia.

### Lab Architecture

```text
Linux Server
│
├── Regular Users
│   ├── devops01
│   └── developer01
│
├── System Account
│   └── appsvc
│
└── User Management
    ├── /etc/passwd
    ├── /etc/shadow
    ├── /etc/group
    ├── /etc/skel
    └── /home/
```

---

## 3. Learning Objectives

Setelah menyelesaikan lab, kamu mampu:

- Membuat dan menghapus local user.
- Mengatur password menggunakan `passwd`.
- Memeriksa UID dan GID.
- Memahami `/etc/passwd`.
- Membuat system account.
- Memodifikasi akun dengan `usermod`.
- Mengubah username dan home directory.
- Mengubah login shell.
- Melakukan account locking dan unlocking.
- Mengatur account expiration.
- Mengatur password aging dengan `chage`.
- Melakukan troubleshooting user account.

---

## 4. Prerequisites

Pastikan tersedia:

- Linux VM atau KodeKloud Linux Playground.
- Akun yang memiliki akses `sudo`.
- Terminal Linux.
- Basic Linux command knowledge.

Periksa akses administrator:

```bash
sudo -v
```

Jika command berhasil tanpa error, kamu dapat menggunakan sudo.

**Safety rules:**

- Jangan mengubah akun root atau akun sistem yang sudah ada.
- Jangan menghapus user yang bukan dibuat dalam lab.
- Jangan mengubah konfigurasi `/etc/passwd` secara manual.
- Gunakan akun percobaan yang ditentukan.
- Jangan menggunakan password asli atau password penting.
- Periksa kembali target sebelum menjalankan command penghapusan.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Linux server sebelum melakukan perubahan akun.

## Step 1 - Periksa user saat ini

```bash
whoami
```

## Step 2 - Periksa UID, GID, dan group membership

```bash
id
```

## Step 3 - Periksa hostname

```bash
hostname
```

## Step 4 - Periksa informasi OS

```bash
cat /etc/os-release
```

## Step 5 - Periksa privilege sudo

```bash
sudo -l
```

## Expected Output

Contoh:

```text
root
```

atau:

```text
uid=1000(user) gid=1000(user) groups=1000(user),27(sudo)
```

Output aktual akan bergantung pada environment.

## Verification

Pastikan:

- [ ] Mengetahui username yang sedang digunakan.
- [ ] Mengetahui UID dan GID.
- [ ] Memiliki akses sudo.
- [ ] Mengetahui distribusi Linux.

## Checkpoint

Catat username dan UID akun yang sedang digunakan.

---

# TASK 2 - Inspect Existing User Accounts

## Objective

Memahami informasi akun yang sudah tersedia di Linux.

## Step 1 - Lihat daftar user

```bash
cat /etc/passwd
```

## Step 2 - Tampilkan beberapa informasi user

```bash
getent passwd
```

## Step 3 - Periksa struktur entry user

```bash
grep -E '^(root|nobody):' /etc/passwd
```

## Step 4 - Periksa skeleton directory

```bash
ls -la /etc/skel
```

## Step 5 - Periksa home directory

```bash
ls -lah /home/
```

## Step 6 - Periksa numeric ownership

```bash
ls -ln /home/
```

## Expected Output

Contoh format `/etc/passwd`:

```text
username:x:UID:GID:comment:home_directory:login_shell
```

Contoh:

```text
root:x:0:0:root:/root:/bin/bash
```

## Verification

Pastikan kamu memahami:

- [ ] Username.
- [ ] UID.
- [ ] GID.
- [ ] Home directory.
- [ ] Login shell.
- [ ] Fungsi `/etc/skel`.

---

# TASK 3 - Create Regular User Accounts

## Objective

Membuat dua akun karyawan baru.

Akun yang akan dibuat:

| Username | Purpose |
|---|---|
| devops01 | DevOps Engineer |
| developer01 | Application Developer |

## Step 1 - Buat user devops01

```bash
sudo adduser devops01
```

Ikuti prompt pembuatan akun.

Masukkan password sementara khusus lab. Informasi tambahan dapat dilewati dengan menekan Enter.

## Step 2 - Buat user developer01

```bash
sudo adduser developer01
```

Ikuti proses yang sama.

## Step 3 - Periksa kedua akun

```bash
id devops01
id developer01
```

## Step 4 - Periksa home directory

```bash
ls -ld /home/devops01 /home/developer01
```

## Step 5 - Periksa isi home directory

```bash
ls -la /home/devops01
ls -la /home/developer01
```

## Expected Output

Contoh:

```text
uid=1001(devops01) gid=1001(devops01) groups=1001(devops01)
```

UID dan GID aktual dapat berbeda.

## Verification

```bash
getent passwd devops01
getent passwd developer01
```

Pastikan kedua akun memiliki home directory masing-masing.

## Checkpoint

- [ ] devops01 berhasil dibuat.
- [ ] developer01 berhasil dibuat.
- [ ] Kedua akun memiliki primary group.
- [ ] Home directory tersedia.

---

# TASK 4 - Configure User Passwords

## Objective

Mengatur password untuk kedua user.

## Step 1 - Atur password devops01

```bash
sudo passwd devops01
```

## Step 2 - Atur password developer01

```bash
sudo passwd developer01
```

## Step 3 - Periksa status password

```bash
sudo passwd -S devops01
sudo passwd -S developer01
```

## Expected Output

Contoh:

```text
devops01 P ...
```

Keterangan umum:

- `P`: password tersedia.
- `L`: password terkunci.
- `NP`: tidak memiliki password.

## Verification

Pastikan kedua akun memiliki password yang telah diatur.

**Security note:** Jangan memasukkan password ke dalam dokumentasi, screenshot, atau GitHub repository.

---

# TASK 5 - Inspect UID, GID, and File Ownership

## Objective

Memahami hubungan antara user account, group, dan file ownership.

## Step 1 - Periksa UID dan GID

```bash
id devops01
id developer01
```

## Step 2 - Periksa informasi passwd

```bash
grep -E '^(devops01|developer01):' /etc/passwd
```

## Step 3 - Buat file percobaan

```bash
sudo touch /home/devops01/test-file.txt
```

## Step 4 - Ubah ownership

```bash
sudo chown devops01:devops01 /home/devops01/test-file.txt
```

## Step 5 - Periksa ownership berdasarkan nama

```bash
ls -l /home/devops01/test-file.txt
```

## Step 6 - Periksa ownership berdasarkan angka

```bash
ls -ln /home/devops01/test-file.txt
```

## Expected Output

Contoh:

```text
-rw-r--r-- 1 devops01 devops01 0 ... test-file.txt
```

Pada output `ls -ln`, owner dan group akan tampil sebagai angka UID dan GID.

## Verification

- [ ] File dimiliki oleh devops01.
- [ ] Group file adalah devops01.
- [ ] Kamu dapat membedakan numeric ownership dan symbolic ownership.

---

# TASK 6 - Create a System Account

## Objective

Membuat system account untuk menjalankan aplikasi.

Nama akun:

```text
appsvc
```

## Step 1 - Buat system account

```bash
sudo adduser --system --no-create-home appsvc
```

## Step 2 - Periksa akun

```bash
id appsvc
```

## Step 3 - Periksa informasi akun

```bash
getent passwd appsvc
```

## Step 4 - Pastikan home directory tidak dibuat

```bash
ls -ld /home/appsvc
```

Jika directory tidak ditemukan, hal tersebut sesuai dengan konfigurasi `--no-create-home`.

## Expected Output

Informasi UID system account umumnya menggunakan rentang UID sistem.

Contoh entry:

```text
appsvc:x:...:...::/nonexistent:/usr/sbin/nologin
```

Nilai aktual bergantung pada distribusi Linux.

## Verification

- [ ] appsvc berhasil dibuat.
- [ ] Akun merupakan system account.
- [ ] Home directory tidak dibuat.

---

# TASK 7 - Modify User Home Directory

## Objective

Memindahkan home directory devops01 tanpa kehilangan file di dalamnya.

Lokasi baru:

```text
/home/devops-engineer
```

## Step 1 - Pastikan file percobaan tersedia

```bash
ls -la /home/devops01/
```

## Step 2 - Ubah home directory

```bash
sudo usermod --home /home/devops-engineer --move-home devops01
```

## Step 3 - Periksa home directory baru

```bash
ls -la /home/devops-engineer/
```

## Step 4 - Periksa informasi user

```bash
getent passwd devops01
```

## Expected Output

Entry passwd seharusnya menunjukkan:

```text
/home/devops-engineer
```

## Verification

```bash
test -d /home/devops-engineer && echo "Home directory exists"
test -f /home/devops-engineer/test-file.txt && echo "Test file preserved"
```

## Checkpoint

- [ ] Home directory lama telah dipindahkan.
- [ ] Home directory baru tersedia.
- [ ] File percobaan tetap tersedia.
- [ ] Informasi passwd sudah diperbarui.

---

# TASK 8 - Rename User Account

## Objective

Mengubah username devops01 menjadi devops-engineer.

## Step 1 - Ubah username

```bash
sudo usermod --login devops-engineer devops01
```

## Step 2 - Periksa user baru

```bash
id devops-engineer
```

## Step 3 - Pastikan username lama tidak ditemukan

```bash
id devops01
```

Command tersebut seharusnya tidak menemukan user lama.

## Step 4 - Periksa informasi passwd

```bash
getent passwd devops-engineer
```

## Important Note

Mengubah login name dengan `usermod -l` tidak otomatis mengubah home directory.

Dalam lab ini, home directory telah diubah sebelumnya menjadi:

```text
/home/devops-engineer
```

## Verification

- [ ] Username baru tersedia.
- [ ] Username lama tidak lagi tersedia.
- [ ] Home directory tetap benar.
- [ ] UID user tidak berubah hanya karena username diganti.

---

# TASK 9 - Change Login Shell

## Objective

Mengubah login shell developer01.

## Step 1 - Periksa shell saat ini

```bash
getent passwd developer01
```

## Step 2 - Periksa shell yang tersedia

```bash
cat /etc/shells
```

## Step 3 - Ubah shell menjadi Bash

```bash
sudo usermod --shell /bin/bash developer01
```

## Step 4 - Verifikasi perubahan

```bash
getent passwd developer01
```

## Expected Output

Entry user seharusnya berakhir dengan:

```text
/bin/bash
```

## Verification

- [ ] Login shell berhasil diubah.
- [ ] `/bin/bash` tersedia pada `/etc/shells`.

---

# TASK 10 - Lock and Unlock User Account

## Objective

Melakukan simulasi penonaktifan sementara akun karyawan.

Dalam skenario ini, akun developer01 perlu dikunci sementara.

## Step 1 - Lock account

```bash
sudo usermod --lock developer01
```

## Step 2 - Periksa status password

```bash
sudo passwd -S developer01
```

## Step 3 - Unlock account

```bash
sudo usermod --unlock developer01
```

## Step 4 - Periksa kembali status password

```bash
sudo passwd -S developer01
```

## Expected Output

Setelah account dikunci, status password biasanya menunjukkan:

```text
L
```

Setelah dibuka kembali, status kembali menunjukkan password aktif jika sebelumnya memiliki password.

## Important Note

`usermod --lock` mengunci password account.

Ini tidak selalu memblokir autentikasi menggunakan SSH key atau metode autentikasi lainnya.

Untuk kebijakan keamanan production, periksa juga konfigurasi SSH dan metode autentikasi yang digunakan.

## Verification

- [ ] Account berhasil dikunci.
- [ ] Status password menunjukkan locked.
- [ ] Account berhasil dibuka kembali.
- [ ] Status password kembali aktif.

---

# TASK 11 - Configure Account Expiration

## Objective

Mengatur masa berlaku akun developer01.

Skenario:

Akun developer01 merupakan akun kontraktor yang masa aksesnya berakhir pada 10 Desember 2028.

## Step 1 - Atur account expiration

```bash
sudo usermod --expiredate 2028-12-10 developer01
```

## Step 2 - Periksa expiration

```bash
sudo chage --list developer01
```

## Step 3 - Hapus expiration date setelah pengujian

```bash
sudo usermod --expiredate "" developer01
```

## Step 4 - Verifikasi

```bash
sudo chage --list developer01
```

## Expected Output

Informasi account expiration akan menunjukkan tanggal yang telah dikonfigurasi.

Setelah expiration dihapus, tanggal tersebut tidak lagi ditetapkan.

## Verification

- [ ] Tanggal expiration berhasil dikonfigurasi.
- [ ] Tanggal expiration dapat diperiksa.
- [ ] Expiration berhasil dihapus kembali.

---

# TASK 12 - Configure Password Aging with chage

## Objective

Menerapkan kebijakan password aging untuk developer01.

Skenario:

Perusahaan mengharuskan password diperbarui setiap 30 hari.

## Step 1 - Atur maximum password age

```bash
sudo chage --maxdays 30 developer01
```

## Step 2 - Periksa konfigurasi

```bash
sudo chage --list developer01
```

## Step 3 - Periksa nilai maximum days

```bash
sudo chage -l developer01
```

## Step 4 - Simulasikan pengaturan password harus diganti saat login berikutnya

```bash
sudo chage --lastday 0 developer01
```

## Step 5 - Periksa kembali konfigurasi

```bash
sudo chage --list developer01
```

## Step 6 - Kembalikan konfigurasi password aging

Untuk mengembalikan konfigurasi lab agar password tidak langsung expired:

```bash
sudo chage --lastday -1 developer01
sudo chage --maxdays -1 developer01
```

## Expected Output

Informasi `chage --list` akan menunjukkan pengaturan:

- Last password change.
- Password expires.
- Password inactive.
- Account expires.
- Minimum number of days.
- Maximum number of days.

## Verification

- [ ] Maximum password age berhasil diatur.
- [ ] Password aging dapat diperiksa.
- [ ] Immediate password expiration berhasil disimulasikan.
- [ ] Konfigurasi dikembalikan setelah pengujian.

**Catatan:** Jangan melakukan login interaktif sebagai user percobaan jika kamu belum memahami dampak perubahan password aging.

---

# TASK 13 - Negative Testing

## Objective

Memahami bagaimana Linux menangani operasi terhadap user yang tidak tersedia.

## Test 1 - Periksa user yang tidak ada

```bash
id unknownuser123
```

Expected:

```text
id: ‘unknownuser123’: no such user
```

## Test 2 - Periksa passwd entry yang tidak ada

```bash
getent passwd unknownuser123
```

Expected:

Tidak ada output.

## Test 3 - Coba memodifikasi user yang tidak ada

```bash
sudo usermod --lock unknownuser123
```

Expected:

Command gagal karena user tidak ditemukan.

## Test 4 - Coba menghapus user yang tidak ada

```bash
sudo deluser unknownuser123
```

Expected:

Command memberikan pesan bahwa user tidak tersedia.

## Verification

- [ ] Memahami error user tidak ditemukan.
- [ ] Tidak ada akun valid yang berubah akibat pengujian.
- [ ] Dapat membedakan error dengan operasi yang berhasil.

---

# TASK 14 - Final Account Audit

## Objective

Melakukan pemeriksaan akhir terhadap seluruh akun yang dibuat.

## Step 1 - Periksa user DevOps

```bash
id devops-engineer
```

## Step 2 - Periksa user Developer

```bash
id developer01
```

## Step 3 - Periksa system account

```bash
id appsvc
```

## Step 4 - Periksa informasi akun

```bash
getent passwd devops-engineer
getent passwd developer01
getent passwd appsvc
```

## Step 5 - Periksa password aging

```bash
sudo chage --list developer01
```

## Step 6 - Periksa home directory

```bash
ls -lah /home/
```

## Step 7 - Periksa ownership

```bash
ls -ln /home/
```

## Verification

Pastikan konfigurasi sesuai dengan yang telah dilakukan:

- [ ] devops-engineer tersedia.
- [ ] developer01 tersedia.
- [ ] appsvc tersedia.
- [ ] Home directory devops-engineer tersedia.
- [ ] Home directory developer01 tersedia.
- [ ] Password aging sudah dikembalikan.
- [ ] Tidak ada akun sistem yang diubah.

---

# TASK 15 - Cleanup Lab

## Objective

Menghapus akun percobaan setelah seluruh pengujian selesai.

**Perhatian:** Task ini akan menghapus akun dan home directory percobaan.

Jangan menjalankan command ini sebelum memastikan seluruh task sebelumnya selesai.

## Step 1 - Periksa user yang akan dihapus

```bash
id devops-engineer
id developer01
id appsvc
```

## Step 2 - Hapus regular user beserta home directory

```bash
sudo deluser --remove-home devops-engineer
sudo deluser --remove-home developer01
```

## Step 3 - Hapus system account

```bash
sudo deluser appsvc
```

## Step 4 - Periksa kembali akun

```bash
id devops-engineer
id developer01
id appsvc
```

Ketiga akun seharusnya sudah tidak ditemukan.

## Step 5 - Periksa home directory

```bash
ls -lah /home/
```

## Verification

- [ ] devops-engineer berhasil dihapus.
- [ ] developer01 berhasil dihapus.
- [ ] appsvc berhasil dihapus.
- [ ] Home directory percobaan sudah dibersihkan.
- [ ] Tidak ada akun lain yang terhapus.

---

# 5. Troubleshooting Guide

## Error: Permission Denied

Penyebab:
- Tidak menggunakan privilege administrator.
- User tidak memiliki permission yang diperlukan.

Solusi:

```bash
sudo -v
```

Jalankan kembali command menggunakan `sudo` jika diperlukan.

## Error: User Already Exists

Periksa:

```bash
id username
```

Jika user sudah tersedia, jangan membuat akun duplikat.

## Error: User Does Not Exist

Periksa:

```bash
getent passwd username
```

Pastikan username benar.

## Home Directory Tidak Berpindah

Periksa:

```bash
getent passwd username
ls -lah /home/
```

Pastikan `usermod --move-home` berhasil.

## Account Tidak Bisa Login

Periksa:

```bash
sudo passwd -S username
sudo chage --list username
```

Perhatikan password lock dan account expiration.

---

# 6. Production Relevance

Materi ini digunakan dalam pekerjaan sehari-hari Linux Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

Contoh penerapan:

| Aktivitas | Penerapan |
|---|---|
| Employee onboarding | Membuat akun karyawan baru |
| Employee offboarding | Menghapus atau menonaktifkan akun |
| Service deployment | Membuat service account |
| Access management | Mengelola UID, GID, dan shell |
| Security management | Lock account |
| Temporary access | Account expiration |
| Password policy | Password aging |
| Auditing | Memeriksa `/etc/passwd` dan informasi akun |

Prinsip utama:

**Least Privilege:** berikan akses minimum yang dibutuhkan oleh setiap user atau service.

---

# 7. Screenshot Documentation Guide

Ambil screenshot setelah command berhasil dan output sudah diverifikasi.

| No. | Screenshot | Bagian yang Ditampilkan |
|---|---|---|
| 01 | Initial System Inspection | `whoami`, `id`, OS |
| 02 | Existing User Inspection | `/etc/passwd`, `/etc/skel` |
| 03 | Create User | Proses atau hasil `adduser` |
| 04 | User Identity | UID, GID, home directory |
| 05 | File Ownership | Output `ls -l` dan `ls -ln` |
| 06 | System Account | Informasi `appsvc` |
| 07 | Modify Home Directory | Home directory baru |
| 08 | Rename User | Username baru |
| 09 | Change Shell | Entry passwd yang menunjukkan shell |
| 10 | Lock and Unlock | Status `passwd -S` |
| 11 | Account Expiration | Output `chage --list` |
| 12 | Password Aging | Maximum days dan last password change |
| 13 | Negative Testing | Error user tidak ditemukan |
| 14 | Final Audit | Hasil pemeriksaan akun |
| 15 | Cleanup | Akun percobaan sudah tidak ditemukan |

Saran nama file:

```text
screenshots/
├── 01-initial-inspection.png
├── 02-existing-users.png
├── 03-create-users.png
├── 04-user-identity.png
├── 05-file-ownership.png
├── 06-system-account.png
├── 07-home-directory.png
├── 08-rename-user.png
├── 09-login-shell.png
├── 10-lock-unlock.png
├── 11-account-expiration.png
├── 12-password-aging.png
├── 13-negative-testing.png
├── 14-final-audit.png
└── 15-cleanup.png
```

Jangan menampilkan password dalam screenshot.

---

# 8. Knowledge Check

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa perbedaan `adduser` dan `usermod`?
2. Mengapa setiap user sebaiknya memiliki akun sendiri?
3. Apa fungsi UID dan GID?
4. Apa perbedaan `/etc/passwd` dan `/etc/shadow`?
5. Mengapa service sebaiknya menggunakan system account?
6. Apa fungsi `--move-home`?
7. Apakah `usermod -l` otomatis mengubah home directory?
8. Apa dampak `usermod --lock`?
9. Apa perbedaan account expiration dan password expiration?
10. Bagaimana cara memeriksa password aging?

---

# 9. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Existing user inspection.
- [ ] Create regular users.
- [ ] Configure passwords.
- [ ] Inspect UID and GID.
- [ ] Inspect file ownership.
- [ ] Create system account.
- [ ] Modify home directory.
- [ ] Rename user.
- [ ] Change login shell.
- [ ] Lock and unlock account.
- [ ] Configure account expiration.
- [ ] Configure password aging.
- [ ] Perform negative testing.
- [ ] Final account audit.
- [ ] Cleanup lab.
- [ ] Capture screenshots.
- [ ] Answer knowledge check.

---

# 10. Lab Status

**Status:** Not Started

**Next Step:** Execute Task 1 - Initial System Inspection.

Jangan lanjut ke task berikutnya sebelum output task saat ini diperiksa.
