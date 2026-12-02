
# Lab: Manage User Privileges

> **Course:** Linux Foundation Certified System Administrator (LFCS)
>
> **Category:** Linux User and Access Management
>
> **Level:** Beginner - Intermediate
>
> **Topic:** Manage User Privileges
>
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground
>
> **Tools:** Linux, sudo, visudo, sudoers, OpenSSH
>
> **Estimated Duration:** 90–120 minutes
>
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan pengelolaan hak akses user menggunakan `sudo`, group membership, dan konfigurasi sudoers.

Kita akan membuat user percobaan bernama Trinity dan group developers untuk mensimulasikan lingkungan kerja perusahaan.

Praktik meliputi pemberian dan pencabutan sudo privileges, konfigurasi sudoers, pembatasan command, pengaturan Run As User dan Run As Group, serta penggunaan NOPASSWD.

Seluruh konfigurasi akan diuji untuk memastikan akses berjalan sesuai kebijakan administrator.

## 2. Scenario

Kamu bekerja sebagai Linux System Administrator.

Perusahaan memiliki beberapa developer yang membutuhkan akses administratif untuk tugas tertentu. Namun, perusahaan tidak ingin seluruh developer mendapatkan akses root tanpa batas.

Kebutuhan perusahaan:

1. Memeriksa user dan group yang memiliki sudo privileges.
2. Membuat user percobaan Trinity.
3. Memberikan sudo privileges melalui group sudo.
4. Menghapus Trinity dari group sudo.
5. Memberikan sudo privileges melalui konfigurasi sudoers.
6. Membuat kebijakan untuk group developers.
7. Membatasi command yang dapat dijalankan Trinity.
8. Mengatur Run As User dan Run As Group.
9. Menguji akses yang diizinkan dan ditolak.
10. Mengonfigurasi NOPASSWD untuk command tertentu.
11. Memvalidasi seluruh konfigurasi.
12. Mengembalikan konfigurasi sistem setelah lab selesai.

### Lab Architecture

```text
Linux Server
│
├── Administrator
│   └── sudo privileges
│
├── Users
│   ├── trinity
│   └── john
│
├── Groups
│   ├── sudo
│   └── developers
│
└── Sudo Configuration
    ├── /etc/sudoers
    └── /etc/sudoers.d/
        ├── trinity-lab
        └── developers-lab
```

## 3. Learning Objectives

Setelah menyelesaikan lab, kamu mampu:

- Memeriksa sudo privileges.
- Mengelola sudo group membership.
- Menggunakan `gpasswd`.
- Memahami sudoers syntax.
- Menggunakan `visudo`.
- Membuat user-specific sudo policy.
- Membuat group-specific sudo policy.
- Membatasi command menggunakan sudoers.
- Mengatur Run As User dan Run As Group.
- Menguji command yang diizinkan dan ditolak.
- Mengonfigurasi NOPASSWD.
- Memvalidasi konfigurasi sudoers.

## 4. Prerequisites

Pastikan tersedia:

- Linux VM atau KodeKloud Playground.
- User administrator dengan sudo privileges.
- Terminal Linux.
- Command `sudo` dan `visudo`.

### Safety Rules

- Jangan menghapus akses sudo dari administrator utama.
- Jangan mengedit `/etc/sudoers` menggunakan editor biasa.
- Selalu gunakan `visudo`.
- Jangan menutup administrator session selama pengujian.
- Jangan mengubah konfigurasi sudo bawaan yang tidak berkaitan dengan lab.
- Jangan menggunakan `NOPASSWD: ALL` pada administrator utama.
- Gunakan user percobaan dan lakukan cleanup setelah lab.

**Penting:** Jika user `trinity` atau group `developers` sudah ada sebelum lab, jangan menghapusnya saat cleanup. Catat resource mana yang memang dibuat oleh lab.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Linux server dan memastikan administrator memiliki akses sudo.

## Steps

### Step 1 - Periksa user saat ini

```bash
whoami
```

### Step 2 - Periksa UID dan GID

```bash
id
```

### Step 3 - Periksa group membership

```bash
groups
```

### Step 4 - Periksa sudo privileges

```bash
sudo -l
```

### Step 5 - Periksa hostname

```bash
hostname
```

### Step 6 - Periksa OS

```bash
cat /etc/os-release
```

## Expected Output

Contoh:

```text
uid=1000(aaron) gid=1000(aaron) groups=1000(aaron),27(sudo)
```

Hasil aktual dapat berbeda.

## Verification

- [ ] Mengetahui user administrator.
- [ ] Mengetahui UID dan GID.
- [ ] Mengetahui group membership.
- [ ] Memastikan sudo dapat digunakan.
- [ ] Mengetahui distribusi Linux.

## Checkpoint

Pastikan administrator memiliki akses sudo sebelum melanjutkan.

---

# TASK 2 - Inspect Existing Users and Groups

## Objective

Memeriksa keberadaan user dan group yang akan digunakan untuk pengujian.

## Steps

### Step 1 - Periksa user Trinity

```bash
id trinity
```

### Step 2 - Periksa user John

```bash
id john
```

### Step 3 - Periksa group sudo

```bash
getent group sudo
```

### Step 4 - Periksa group developers

```bash
getent group developers
```

### Step 5 - Periksa konfigurasi sudoers

```bash
sudo visudo -c
```

## Verification

- [ ] Mengetahui apakah Trinity sudah tersedia.
- [ ] Mengetahui apakah John sudah tersedia.
- [ ] Mengetahui apakah developers sudah tersedia.
- [ ] Memastikan konfigurasi sudoers awal valid.

## Checkpoint

Catat user dan group yang sudah ada. Jangan menimpa akun atau group yang digunakan sistem.

---

# TASK 3 - Create Test User

## Objective

Membuat user Trinity untuk pengujian pengelolaan sudo privileges.

## Steps

### Step 1 - Buat user jika belum tersedia

```bash
sudo adduser trinity
```

Ikuti instruksi untuk membuat password.

Jika user sudah tersedia, jangan membuat duplikat.

### Step 2 - Periksa identitas user

```bash
id trinity
```

### Step 3 - Periksa home directory

```bash
ls -ld /home/trinity
```

### Step 4 - Periksa shell

```bash
getent passwd trinity
```

## Expected Output

Contoh:

```text
uid=1001(trinity) gid=1001(trinity) groups=1001(trinity)
```

## Verification

- [ ] Trinity tersedia.
- [ ] Home directory tersedia.
- [ ] User memiliki identitas UID dan GID.
- [ ] Password telah dikonfigurasi jika user baru dibuat.

---

# TASK 4 - Grant Sudo Privileges Using Group

## Objective

Memberikan sudo privileges kepada Trinity melalui group sudo.

## Steps

### Step 1 - Periksa group membership Trinity

```bash
groups trinity
```

### Step 2 - Tambahkan Trinity ke sudo group

```bash
sudo gpasswd -a trinity sudo
```

### Step 3 - Verifikasi perubahan

```bash
id trinity
```

### Step 4 - Periksa sudo policy Trinity

```bash
sudo -l -U trinity
```

### Step 5 - Buat session baru sebagai Trinity

```bash
sudo -iu trinity
```

### Step 6 - Periksa identitas

```bash
whoami
```

### Step 7 - Uji sudo

```bash
sudo whoami
```

Jika diminta password, masukkan password Trinity.

## Expected Output

```text
trinity
root
```

Perintah pertama menunjukkan user saat ini, sedangkan perintah kedua menunjukkan identitas ketika menggunakan sudo.

## Verification

- [ ] Trinity menjadi anggota group sudo.
- [ ] Sudo privileges berhasil diberikan.
- [ ] Trinity dapat menjalankan command menggunakan sudo.

Keluar dari session:

```bash
exit
```

---

# TASK 5 - Remove Sudo Privileges from Group

## Objective

Menghapus Trinity dari group sudo untuk mempersiapkan kebijakan sudo khusus.

## Steps

### Step 1 - Hapus Trinity dari sudo group

```bash
sudo gpasswd -d trinity sudo
```

### Step 2 - Verifikasi membership

```bash
id trinity
```

### Step 3 - Periksa sudo privileges

```bash
sudo -l -U trinity
```

### Step 4 - Buat session baru

```bash
sudo -iu trinity
```

### Step 5 - Uji sudo

```bash
sudo whoami
```

## Expected Output

Jika Trinity tidak memiliki kebijakan sudo lainnya, command akan ditolak.

Contoh:

```text
trinity is not allowed to run sudo on this host.
```

Pesan aktual dapat berbeda.

## Verification

- [ ] Trinity sudah tidak menjadi anggota group sudo.
- [ ] Sudo privileges melalui group sudo sudah dicabut.
- [ ] Akses sudo Trinity sudah diuji kembali.

Keluar:

```bash
exit
```

---

# TASK 6 - Inspect and Backup Sudoers Configuration

## Objective

Memeriksa file sudoers dan membuat backup sebelum melakukan perubahan.

## Steps

### Step 1 - Periksa file sudoers

```bash
sudo ls -l /etc/sudoers
```

### Step 2 - Periksa konfigurasi

```bash
sudo cat /etc/sudoers
```

### Step 3 - Periksa direktori sudoers.d

```bash
sudo ls -la /etc/sudoers.d/
```

### Step 4 - Buat backup

```bash
sudo cp -a /etc/sudoers /etc/sudoers.lab-backup
```

### Step 5 - Validasi konfigurasi

```bash
sudo visudo -c
```

## Expected Output

```text
/etc/sudoers: parsed OK
```

## Verification

- [ ] File sudoers tersedia.
- [ ] Direktori sudoers.d tersedia.
- [ ] Backup berhasil dibuat.
- [ ] Syntax awal valid.

---

# TASK 7 - Understand and Inspect Sudoers Syntax

## Objective

Memahami struktur konfigurasi sudoers sebelum membuat policy.

## Steps

### Step 1 - Buka sudoers

```bash
sudo visudo
```

### Step 2 - Temukan aturan group sudo

```sudoers
%sudo ALL=(ALL:ALL) ALL
```

### Step 3 - Identifikasi lima bagian konfigurasi

| Field | Function |
|---|---|
| User/Group | Penerima kebijakan |
| Host | Host tempat aturan berlaku |
| Run As User | User target |
| Run As Group | Group target |
| Command List | Command yang diizinkan |

### Step 4 - Keluar tanpa mengubah konfigurasi

Jangan mengubah aturan default pada task ini.

## Verification

- [ ] Memahami tanda `%`.
- [ ] Memahami Host field.
- [ ] Memahami Run As User.
- [ ] Memahami Run As Group.
- [ ] Memahami Command List.

---

# TASK 8 - Configure User-Specific Sudo Policy

## Objective

Memberikan sudo privileges secara langsung kepada Trinity menggunakan file konfigurasi khusus.

## Steps

### Step 1 - Buat file policy

```bash
sudo visudo -f /etc/sudoers.d/trinity-lab
```

### Step 2 - Tambahkan aturan

```sudoers
trinity ALL=(ALL) ALL
```

### Step 3 - Simpan konfigurasi

Simpan dan keluar dari editor.

### Step 4 - Periksa file

```bash
sudo cat /etc/sudoers.d/trinity-lab
```

### Step 5 - Validasi syntax

```bash
sudo visudo -c
```

## Expected Output

```text
/etc/sudoers: parsed OK
/etc/sudoers.d/trinity-lab: parsed OK
```

## Verification

- [ ] File trinity-lab tersedia.
- [ ] User-specific policy berhasil dibuat.
- [ ] Syntax sudoers valid.

---

# TASK 9 - Test User-Specific Sudo Policy

## Objective

Membuktikan Trinity dapat menggunakan sudo berdasarkan aturan khusus.

## Steps

### Step 1 - Periksa sudo privileges

```bash
sudo -l -U trinity
```

### Step 2 - Login sebagai Trinity

```bash
sudo -iu trinity
```

### Step 3 - Periksa identitas

```bash
whoami
```

### Step 4 - Jalankan command sebagai root

```bash
sudo whoami
```

### Step 5 - Keluar

```bash
exit
```

## Expected Output

```text
trinity
root
```

## Verification

- [ ] Trinity mendapatkan sudo privileges.
- [ ] Policy berlaku meskipun Trinity tidak berada di group sudo.
- [ ] Command berhasil dijalankan sebagai root.

---

# TASK 10 - Create Developers Group Policy

## Objective

Memberikan sudo privileges kepada anggota group developers.

## Steps

### Step 1 - Periksa group

```bash
getent group developers
```

Jika belum tersedia:

```bash
sudo groupadd developers
```

### Step 2 - Tambahkan Trinity ke developers

```bash
sudo gpasswd -a trinity developers
```

### Step 3 - Periksa membership

```bash
id trinity
```

### Step 4 - Buat file policy group

```bash
sudo visudo -f /etc/sudoers.d/developers-lab
```

### Step 5 - Tambahkan aturan

```sudoers
%developers ALL=(ALL) ALL
```

### Step 6 - Validasi

```bash
sudo visudo -c
```

## Verification

- [ ] Group developers tersedia.
- [ ] Trinity menjadi anggota developers.
- [ ] Group policy berhasil dibuat.
- [ ] Syntax valid.

**Catatan:** Pada tahap ini Trinity dapat memperoleh izin dari dua aturan. Kita akan menonaktifkan aturan yang tidak diperlukan saat menguji pembatasan command.

---

# TASK 11 - Restrict Sudo Commands

## Objective

Membatasi Trinity agar hanya dapat menjalankan command tertentu.

Skenario:

Trinity hanya boleh menjalankan:

- `/usr/bin/ls`
- `/usr/bin/stat`

## Steps

### Step 1 - Nonaktifkan policy yang memberikan akses penuh

Untuk pengujian ini, buka:

```bash
sudo visudo -f /etc/sudoers.d/developers-lab
```

Komentari aturan group:

```sudoers
# %developers ALL=(ALL) ALL
```

Buka policy Trinity:

```bash
sudo visudo -f /etc/sudoers.d/trinity-lab
```

Ganti isi aturan menjadi:

```sudoers
trinity ALL=(root) /usr/bin/ls, /usr/bin/stat
```

### Step 2 - Validasi konfigurasi

```bash
sudo visudo -c
```

### Step 3 - Periksa lokasi binary

```bash
command -v ls
command -v stat
```

Jika lokasi binary berbeda, gunakan path aktual pada aturan sudoers.

### Step 4 - Periksa policy Trinity

```bash
sudo -l -U trinity
```

### Step 5 - Uji command yang diizinkan

```bash
sudo -u trinity sudo /usr/bin/ls /home/trinity
```

### Step 6 - Uji command yang tidak diizinkan

```bash
sudo -u trinity sudo /usr/bin/id
```

## Expected Output

Command `ls` seharusnya diizinkan.

Command `id` seharusnya ditolak sebagai command sudo karena tidak tercantum dalam policy.

## Verification

- [ ] Command ls diizinkan.
- [ ] Command stat diizinkan.
- [ ] Command id ditolak melalui sudo.
- [ ] Policy berhasil divalidasi.

---

# TASK 12 - Configure Run As User

## Objective

Membatasi Trinity agar hanya dapat menjalankan command sebagai user tertentu.

Skenario:

Trinity hanya boleh menjalankan command yang diizinkan sebagai user John.

## Steps

### Step 1 - Pastikan John tersedia

```bash
id john
```

Jika belum tersedia, buat user:

```bash
sudo adduser john
```

### Step 2 - Ubah policy Trinity

```bash
sudo visudo -f /etc/sudoers.d/trinity-lab
```

Gunakan aturan:

```sudoers
trinity ALL=(john) /usr/bin/whoami
```

### Step 3 - Validasi

```bash
sudo visudo -c
```

### Step 4 - Periksa policy

```bash
sudo -l -U trinity
```

### Step 5 - Uji sebagai John

```bash
sudo -u trinity sudo -u john /usr/bin/whoami
```

### Step 6 - Uji sebagai root

```bash
sudo -u trinity sudo -u root /usr/bin/whoami
```

## Expected Output

Command pertama:

```text
john
```

Command kedua seharusnya ditolak karena policy hanya mengizinkan Run As User John.

## Verification

- [ ] Trinity dapat menjalankan command sebagai John.
- [ ] Trinity tidak dapat menjalankan command sebagai root menggunakan policy tersebut.
- [ ] Run As User dipahami.

---

# TASK 13 - Configure Run As Group

## Objective

Memahami dan menguji Run As Group pada sudoers.

## Steps

### Step 1 - Periksa group John

```bash
id john
```

Catat primary group John.

### Step 2 - Periksa konfigurasi sudoers

```bash
sudo visudo -f /etc/sudoers.d/trinity-lab
```

Contoh konfigurasi jika primary group John adalah `john`:

```sudoers
trinity ALL=(john:john) /usr/bin/id
```

### Step 3 - Validasi

```bash
sudo visudo -c
```

### Step 4 - Jalankan command

```bash
sudo -u trinity sudo -u john -g john /usr/bin/id
```

### Step 5 - Periksa hasil

```text
uid=... (john) gid=... (john)
```

Hasil aktual bergantung pada UID dan GID sistem.

## Verification

- [ ] Memahami Run As Group.
- [ ] Memahami format `(user:group)`.
- [ ] Command berjalan menggunakan user dan group yang ditentukan.

---

# TASK 14 - Configure NOPASSWD

## Objective

Mengatur kebijakan agar Trinity dapat menjalankan command tertentu tanpa password prompt.

Skenario:

Trinity boleh menjalankan `/usr/bin/stat` tanpa password.

## Steps

### Step 1 - Ubah konfigurasi Trinity

```bash
sudo visudo -f /etc/sudoers.d/trinity-lab
```

Gunakan aturan:

```sudoers
trinity ALL=(root) NOPASSWD: /usr/bin/stat
```

### Step 2 - Validasi

```bash
sudo visudo -c
```

### Step 3 - Periksa policy

```bash
sudo -l -U trinity
```

### Step 4 - Hapus sudo timestamp Trinity

```bash
sudo -u trinity sudo -k
```

### Step 5 - Uji command

```bash
sudo -u trinity sudo /usr/bin/stat /etc/passwd
```

### Step 6 - Uji command yang tidak diizinkan

```bash
sudo -u trinity sudo /usr/bin/id
```

## Expected Output

- `stat` dapat dijalankan tanpa password prompt.
- `id` ditolak sebagai command sudo.

## Verification

- [ ] NOPASSWD berhasil diterapkan.
- [ ] Command stat berhasil dijalankan.
- [ ] Command yang tidak diizinkan ditolak.

---

# TASK 15 - Negative Testing

## Objective

Menguji perilaku sudo ketika user mencoba menjalankan command di luar kebijakan.

## Test 1 - Command tidak diizinkan

```bash
sudo -u trinity sudo /usr/bin/id
```

Expected: ditolak jika tidak tercantum dalam policy.

## Test 2 - Run As User tidak diizinkan

```bash
sudo -u trinity sudo -u root /usr/bin/whoami
```

Expected: ditolak jika policy hanya mengizinkan user John.

## Test 3 - Periksa sudo privileges

```bash
sudo -l -U trinity
```

Expected: hanya menampilkan hak akses yang memang diberikan.

## Test 4 - Validasi syntax

```bash
sudo visudo -c
```

Expected:

```text
parsed OK
```

## Verification

- [ ] Unauthorized command ditolak.
- [ ] Run As User dibatasi.
- [ ] Hak akses sesuai policy.
- [ ] Syntax sudoers valid.

---

# TASK 16 - Final Audit

## Objective

Melakukan audit terhadap konfigurasi sudo yang sudah dibuat.

## Steps

### Step 1 - Periksa konfigurasi utama

```bash
sudo visudo -c
```

### Step 2 - Periksa file konfigurasi lab

```bash
sudo ls -l /etc/sudoers.d/
```

### Step 3 - Periksa isi policy Trinity

```bash
sudo cat /etc/sudoers.d/trinity-lab
```

### Step 4 - Periksa policy developers

```bash
sudo cat /etc/sudoers.d/developers-lab
```

### Step 5 - Periksa membership Trinity

```bash
id trinity
```

### Step 6 - Periksa effective sudo privileges

```bash
sudo -l -U trinity
```

## Verification

- [ ] Seluruh konfigurasi dapat dibaca.
- [ ] Tidak ada syntax error.
- [ ] Policy user dan group dipahami.
- [ ] Hak akses efektif sudah diperiksa.

---

# TASK 17 - Cleanup and Restore

## Objective

Menghapus konfigurasi percobaan dan mengembalikan sistem ke kondisi sebelum lab.

## Steps

### Step 1 - Hapus file policy lab

```bash
sudo rm -f /etc/sudoers.d/trinity-lab
sudo rm -f /etc/sudoers.d/developers-lab
```

### Step 2 - Validasi konfigurasi

```bash
sudo visudo -c
```

### Step 3 - Periksa backup

```bash
sudo ls -l /etc/sudoers.lab-backup
```

Jangan menimpa `/etc/sudoers` dengan backup jika file utama tidak pernah diubah selama lab.

### Step 4 - Hapus backup

Jika sudah yakin tidak diperlukan:

```bash
sudo rm -f /etc/sudoers.lab-backup
```

### Step 5 - Kembalikan group membership

Jika Trinity merupakan user yang sudah ada sebelum lab, kembalikan membership sesuai kondisi awal.

Jika Trinity dibuat khusus untuk lab, hapus setelah semua konfigurasi lab dibersihkan:

```bash
sudo deluser --remove-home trinity
```

Hanya lakukan jika user tersebut memang dibuat oleh lab.

### Step 6 - Hapus group developers

Jika group dibuat khusus untuk lab dan tidak digunakan user lain:

```bash
sudo groupdel developers
```

### Step 7 - Verifikasi akhir

```bash
sudo visudo -c
id trinity
getent group developers
```

## Verification

- [ ] File policy lab dihapus.
- [ ] Syntax sudoers valid.
- [ ] User percobaan ditangani sesuai kondisi awal.
- [ ] Group percobaan ditangani sesuai kondisi awal.
- [ ] Administrator masih memiliki akses sudo.

---

## 5. Troubleshooting Guide

### Problem 1 - User Cannot Execute sudo

Periksa:

```bash
groups trinity
sudo -l -U trinity
```

Pastikan user memiliki group membership atau policy yang benar.

### Problem 2 - sudoers Syntax Error

Jalankan:

```bash
sudo visudo -c
```

Perbaiki konfigurasi menggunakan `visudo`.

### Problem 3 - Command Is Not Allowed

Periksa:

```bash
sudo -l -U trinity
```

Pastikan path command sesuai dengan aturan sudoers.

### Problem 4 - Group Membership Has Not Changed

Periksa:

```bash
id trinity
```

Buat login session baru setelah perubahan group membership.

### Problem 5 - NOPASSWD Still Requests Password

Periksa:

```bash
sudo -l -U trinity
```

Pastikan aturan NOPASSWD sesuai dengan user, Run As User, dan command yang diuji.

---

## 6. Production Relevance

| Area | Implementation |
|---|---|
| Linux Administration | Mengelola akses administratif |
| Developer Environment | Memberikan command access terbatas |
| Deployment | Mengatur akses deployment user |
| Production Server | Menerapkan least privilege |
| Security | Mengurangi risiko akses root yang tidak diperlukan |

Prinsip utama yang harus diterapkan adalah **Principle of Least Privilege**.

Setiap user hanya diberikan permission minimum yang dibutuhkan untuk menjalankan pekerjaannya.

---

## 7. Screenshot Documentation Guide

Ambil screenshot setelah task berhasil diverifikasi.

| No. | Screenshot | Output yang Ditampilkan |
|---|---|---|
| 01 | Initial Inspection | whoami, id, sudo -l |
| 02 | User and Group Inspection | id trinity dan getent group |
| 03 | Create Test User | Identitas Trinity |
| 04 | Grant Sudo Group | Trinity menjadi anggota sudo |
| 05 | Remove Sudo Group | Trinity tidak lagi menjadi anggota sudo |
| 06 | Sudoers Backup | File backup dan visudo -c |
| 07 | Sudoers Syntax | Aturan sudo group |
| 08 | User-Specific Policy | Konfigurasi Trinity |
| 09 | Sudo Policy Test | sudo whoami |
| 10 | Developers Group Policy | Konfigurasi developers |
| 11 | Restricted Commands | Command diizinkan dan ditolak |
| 12 | Run As User | Output whoami sebagai John |
| 13 | Run As Group | Output UID dan GID |
| 14 | NOPASSWD | Pengujian stat tanpa password |
| 15 | Negative Testing | Unauthorized command |
| 16 | Final Audit | visudo -c dan sudo -l |
| 17 | Cleanup | Verifikasi konfigurasi akhir |

Simpan screenshot dengan struktur:

```text
screenshots/
├── 01-initial-inspection.png
├── 02-user-group-inspection.png
├── 03-create-test-user.png
├── 04-grant-sudo-group.png
├── 05-remove-sudo-group.png
├── 06-sudoers-backup.png
├── 07-sudoers-syntax.png
├── 08-user-specific-policy.png
├── 09-sudo-policy-test.png
├── 10-developers-group-policy.png
├── 11-restricted-commands.png
├── 12-run-as-user.png
├── 13-run-as-group.png
├── 14-nopasswd.png
├── 15-negative-testing.png
├── 16-final-audit.png
└── 17-cleanup.png
```

Jangan tampilkan password atau informasi sensitif dalam screenshot.

---

## 8. Knowledge Check

1. Apa fungsi sudo?
2. Apa perbedaan sudo group dan user-specific sudo policy?
3. Mengapa kita menggunakan visudo?
4. Apa fungsi tanda `%` pada sudoers?
5. Apa fungsi Run As User?
6. Apa fungsi Run As Group?
7. Bagaimana cara membatasi command?
8. Apa fungsi `sudo -u`?
9. Apa fungsi NOPASSWD?
10. Mengapa akses sudo harus dibatasi?
11. Apa yang terjadi jika syntax sudoers salah?
12. Mengapa perlu melakukan validasi menggunakan `visudo -c`?

---

## 9. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Inspect users and groups.
- [ ] Create test user.
- [ ] Grant sudo privileges using group.
- [ ] Remove sudo privileges from group.
- [ ] Inspect and backup sudoers.
- [ ] Understand sudoers syntax.
- [ ] Configure user-specific policy.
- [ ] Test user-specific policy.
- [ ] Configure group-specific policy.
- [ ] Restrict sudo commands.
- [ ] Configure Run As User.
- [ ] Configure Run As Group.
- [ ] Configure NOPASSWD.
- [ ] Perform negative testing.
- [ ] Final audit.
- [ ] Cleanup and restore.
- [ ] Capture screenshots.
- [ ] Complete knowledge check.

---

## 10. Lab Status

**Topic:** Manage User Privileges

**Status:** Not Started

**Current Task:** Task 1 - Initial System Inspection.

Kerjakan satu task pada satu waktu. Kirimkan output terminal untuk diperiksa sebelum melanjutkan ke task berikutnya.
