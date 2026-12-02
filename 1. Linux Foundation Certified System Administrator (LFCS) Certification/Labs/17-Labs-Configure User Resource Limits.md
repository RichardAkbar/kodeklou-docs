
# Lab - Configure User Resource Limits

## 1. Lab Information

| Item | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Topic | Configure User Resource Limits |
| Level | Beginner - Intermediate |
| Environment | KodeKloud Linux Playground / Ubuntu VM |
| Estimated Duration | 60-90 minutes |
| Main Configuration | `/etc/security/limits.conf` |
| Main Command | `ulimit` |

---

## 2. Lab Overview

### Scenario

Kamu bekerja sebagai Linux System Administrator pada sebuah perusahaan.

Satu Linux server digunakan oleh beberapa developer. Administrator ingin memastikan setiap user menggunakan resource secara wajar.

Kebutuhan perusahaan:

1. Membatasi jumlah process user tertentu.
2. Memberikan batas resource kepada anggota group.
3. Memahami perbedaan soft dan hard limit.
4. Mengatur combined limit.
5. Membatasi ukuran maksimum file.
6. Memahami CPU time limit.
7. Memeriksa resource limits menggunakan `ulimit`.
8. Menguji apakah process limit benar-benar diterapkan.

### Lab Architecture

```text
Linux Server
│
├── /etc/security/limits.conf
│
├── Users
│   └── trinity
│
├── Groups
│   └── developers
│
└── Resource Limits
    ├── nproc
    ├── fsize
    └── cpu
```

---

## 3. Learning Objectives

Setelah menyelesaikan lab, kamu mampu:

- Memeriksa resource limits.
- Membaca konfigurasi `limits.conf`.
- Mengatur limit berdasarkan user.
- Mengatur limit berdasarkan group.
- Mengatur default limit.
- Membedakan soft dan hard limit.
- Menggunakan combined limit.
- Membatasi jumlah process dengan `nproc`.
- Membatasi ukuran file dengan `fsize`.
- Memahami CPU time limit.
- Menggunakan `ulimit -a`.
- Mengubah resource limit pada shell session.
- Melakukan negative testing.

---

## 4. Prerequisites

Pastikan tersedia:

- Linux VM atau KodeKloud Linux Playground.
- Akun dengan akses sudo.
- Terminal Linux.
- Editor teks seperti `vim` atau `nano`.

### Safety Rules

- Jangan mengubah limit akun root.
- Gunakan user percobaan `trinity`.
- Simpan backup konfigurasi sebelum mengubahnya.
- Jangan menggunakan process bomb atau fork bomb.
- Jangan menggunakan limit ekstrem pada akun administrator.
- Pulihkan konfigurasi setelah lab selesai.
- Jangan menghapus konfigurasi bawaan yang tidak terkait dengan lab.

**Catatan:** Resource limits dari `limits.conf` umumnya diterapkan melalui PAM ketika login session dibuat. Perubahan konfigurasi tidak otomatis mengubah session yang sudah berjalan.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Linux server dan memastikan akses administrator tersedia.

## Step 1 - Periksa user saat ini

```bash
whoami
```

## Step 2 - Periksa UID dan GID

```bash
id
```

## Step 3 - Periksa hostname

```bash
hostname
```

## Step 4 - Periksa OS

```bash
cat /etc/os-release
```

## Step 5 - Periksa sudo privilege

```bash
sudo -l
```

## Expected Output

Contoh:

```text
uid=1000(user) gid=1000(user) groups=1000(user),27(sudo)
```

## Verification

- [ ] Mengetahui username saat ini.
- [ ] Mengetahui UID dan GID.
- [ ] Memiliki akses sudo.
- [ ] Mengetahui distribusi Linux.

---

# TASK 2 - Inspect Current Resource Limits

## Objective

Melihat resource limits yang berlaku pada shell session saat ini.

## Step 1 - Tampilkan seluruh resource limits

```bash
ulimit -a
```

## Step 2 - Periksa maximum user processes

```bash
ulimit -u
```

## Step 3 - Periksa maximum file size

```bash
ulimit -f
```

## Step 4 - Periksa CPU time limit

```bash
ulimit -t
```

## Step 5 - Periksa soft limit process

```bash
ulimit -Su
```

## Step 6 - Periksa hard limit process

```bash
ulimit -Hu
```

## Expected Output

Contoh:

```text
max user processes              (-u) 14722
file size                       (-f) unlimited
cpu time                        (-t) unlimited
```

Nilai aktual dapat berbeda.

## Verification

- [ ] Berhasil menampilkan seluruh resource limits.
- [ ] Mengetahui nilai `nproc`.
- [ ] Mengetahui nilai `fsize`.
- [ ] Mengetahui nilai CPU time.
- [ ] Dapat membedakan soft dan hard limit.

---

# TASK 3 - Inspect limits.conf

## Objective

Memahami konfigurasi resource limits yang sudah tersedia.

## Step 1 - Periksa file konfigurasi

```bash
sudo ls -l /etc/security/limits.conf
```

## Step 2 - Lihat isi file

```bash
sudo cat /etc/security/limits.conf
```

## Step 3 - Tampilkan baris aktif

```bash
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/security/limits.conf
```

Jika tidak ada output, kemungkinan belum ada konfigurasi aktif di file tersebut.

## Step 4 - Periksa dokumentasi

```bash
man limits.conf
```

Jika manual tidak tersedia, jangan memaksakan instalasi. Kita tetap dapat melanjutkan menggunakan materi lesson.

## Expected Output

Struktur konfigurasi:

```text
<domain> <type> <item> <value>
```

Contoh:

```conf
trinity hard nproc 10
@developers soft nproc 20
* soft cpu 5
```

## Verification

- [ ] File limits.conf tersedia.
- [ ] Memahami empat field konfigurasi.
- [ ] Mengetahui baris konfigurasi aktif.
- [ ] Mengetahui konfigurasi bawaan sebelum perubahan.

---

# TASK 4 - Create Backup Configuration

## Objective

Membuat backup agar konfigurasi awal dapat dipulihkan.

## Step 1 - Buat backup

```bash
sudo cp -a /etc/security/limits.conf /etc/security/limits.conf.lab-backup
```

## Step 2 - Verifikasi backup

```bash
sudo ls -l /etc/security/limits.conf*
```

## Step 3 - Bandingkan file

```bash
sudo diff -u /etc/security/limits.conf.lab-backup /etc/security/limits.conf
```

Expected: tidak ada perbedaan.

## Verification

- [ ] Backup berhasil dibuat.
- [ ] File backup tersedia.
- [ ] Isi backup sama dengan konfigurasi awal.

---

# TASK 5 - Create Test User and Group

## Objective

Membuat user dan group khusus untuk pengujian.

User:

```text
trinity
```

Group:

```text
developers
```

## Step 1 - Periksa apakah user sudah tersedia

```bash
id trinity
```

Jika belum tersedia, buat user:

```bash
sudo adduser trinity
```

Jika sudah tersedia, jangan membuat duplikat. Gunakan hanya jika kamu yakin akun tersebut khusus untuk lab.

## Step 2 - Periksa group

```bash
getent group developers
```

Jika belum tersedia:

```bash
sudo groupadd developers
```

## Step 3 - Tambahkan trinity ke developers

```bash
sudo gpasswd --add trinity developers
```

## Step 4 - Verifikasi

```bash
id trinity
groups trinity
getent group developers
```

## Expected Output

Contoh:

```text
trinity: trinity developers
```

## Verification

- [ ] User trinity tersedia.
- [ ] Group developers tersedia.
- [ ] Trinity menjadi anggota developers.

---

# TASK 6 - Configure User-Specific Resource Limit

## Objective

Memberikan batas process khusus untuk user trinity.

Skenario:

Trinity hanya boleh menjalankan maksimal 10 process.

## Step 1 - Edit limits.conf

```bash
sudo vim /etc/security/limits.conf
```

Tambahkan baris berikut di bagian akhir:

```conf
trinity hard nproc 10
```

Simpan file.

Jika menggunakan nano:

```bash
sudo nano /etc/security/limits.conf
```

## Step 2 - Verifikasi konfigurasi

```bash
sudo grep -n '^trinity' /etc/security/limits.conf
```

Expected:

```text
trinity hard nproc 10
```

## Step 3 - Buat login session baru

```bash
sudo -iu trinity
```

## Step 4 - Periksa hard limit

```bash
ulimit -Hu
```

## Step 5 - Periksa seluruh limits

```bash
ulimit -a
```

## Expected Output

Hard limit process seharusnya menunjukkan:

```text
10
```

Jika tidak sesuai, jangan lanjut ke pengujian process. Periksa PAM dan konfigurasi limits terlebih dahulu.

## Verification

- [ ] Konfigurasi user-specific berhasil ditulis.
- [ ] Login session baru berhasil dibuat.
- [ ] Hard limit trinity sesuai konfigurasi.

Keluar dari session setelah selesai:

```bash
logout
```

---

# TASK 7 - Configure Group-Specific Resource Limit

## Objective

Memberikan soft process limit kepada anggota group developers.

Skenario:

Anggota group developers mendapatkan soft limit 20 process.

## Step 1 - Tambahkan konfigurasi

```bash
sudo vim /etc/security/limits.conf
```

Tambahkan:

```conf
@developers soft nproc 20
```

## Step 2 - Verifikasi

```bash
sudo grep -n '^@developers' /etc/security/limits.conf
```

Expected:

```text
@developers soft nproc 20
```

## Step 3 - Buat login session baru

```bash
sudo -iu trinity
```

## Step 4 - Periksa soft limit

```bash
ulimit -Su
```

## Step 5 - Periksa hard limit

```bash
ulimit -Hu
```

## Important Note

Pada lab ini, user trinity memiliki dua aturan:

```conf
trinity hard nproc 10
@developers soft nproc 20
```

Jangan mengasumsikan nilai efektif hanya dari satu baris. Periksa hasil aktual melalui `ulimit`.

Jika kombinasi aturan tidak memberikan hasil yang diharapkan, catat hasilnya dan periksa konfigurasi yang berlaku. Jangan menambahkan aturan lain secara acak.

## Verification

- [ ] Group-specific limit berhasil ditulis.
- [ ] Session baru berhasil dibuat.
- [ ] Soft dan hard limit berhasil diperiksa.

Keluar:

```bash
logout
```

---

# TASK 8 - Understand Soft and Hard Limits

## Objective

Memahami hubungan soft limit dan hard limit.

## Step 1 - Buat konfigurasi khusus untuk pengujian

Gunakan user trinity dan atur:

```conf
trinity soft nproc 10
trinity hard nproc 20
```

Untuk pengujian ini, nonaktifkan sementara aturan `@developers soft nproc 20` dengan menambahkan `#` di depannya:

```conf
#@developers soft nproc 20
```

Pastikan tidak ada aturan `nproc` lain untuk trinity yang bertentangan.

## Step 2 - Buat login session baru

```bash
sudo -iu trinity
```

## Step 3 - Periksa soft limit

```bash
ulimit -Su
```

Expected:

```text
10
```

## Step 4 - Periksa hard limit

```bash
ulimit -Hu
```

Expected:

```text
20
```

## Step 5 - Naikkan soft limit

```bash
ulimit -Su 15
```

## Step 6 - Verifikasi

```bash
ulimit -Su
ulimit -Hu
```

Expected:

```text
15
20
```

## Step 7 - Coba melewati hard limit

```bash
ulimit -Su 21
```

Expected: command gagal karena soft limit tidak dapat dinaikkan melebihi hard limit.

## Verification

- [ ] Soft limit awal adalah 10.
- [ ] Hard limit adalah 20.
- [ ] Soft limit dapat dinaikkan menjadi 15.
- [ ] Soft limit tidak dapat dinaikkan menjadi 21.

Keluar:

```bash
logout
```

---

# TASK 9 - Configure Combined Limit

## Objective

Menerapkan nilai yang sama untuk soft dan hard limit.

Skenario:

Trinity mendapatkan maksimum 20 process.

## Step 1 - Edit konfigurasi

Nonaktifkan aturan soft dan hard terpisah untuk trinity:

```conf
#trinity soft nproc 10
#trinity hard nproc 20
```

Tambahkan:

```conf
trinity - nproc 20
```

Pastikan aturan group yang bertentangan tetap dinonaktifkan selama pengujian.

## Step 2 - Verifikasi

```bash
sudo grep -n 'trinity.*nproc' /etc/security/limits.conf
```

## Step 3 - Buat login session baru

```bash
sudo -iu trinity
```

## Step 4 - Periksa soft dan hard limit

```bash
ulimit -Su
ulimit -Hu
```

Expected:

```text
20
20
```

## Verification

- [ ] Combined limit berhasil diterapkan.
- [ ] Soft limit bernilai 20.
- [ ] Hard limit bernilai 20.

Keluar:

```bash
logout
```

---

# TASK 10 - Configure Default Resource Limit

## Objective

Memahami penggunaan asterisk untuk default user limit.

Skenario:

Administrator ingin memberikan default soft CPU time limit 5 menit.

## Step 1 - Tambahkan konfigurasi

```bash
sudo vim /etc/security/limits.conf
```

Tambahkan:

```conf
* soft cpu 5
```

## Step 2 - Verifikasi

```bash
sudo grep -n '^\*' /etc/security/limits.conf
```

## Step 3 - Periksa user session baru

Gunakan akun percobaan yang tidak memiliki aturan CPU khusus.

Contoh:

```bash
sudo -iu jack
```

Jika user jack belum tersedia, jangan membuatnya hanya untuk langkah ini tanpa memeriksa kondisi sistem terlebih dahulu.

## Step 4 - Periksa CPU time limit

```bash
ulimit -St
```

Nilai ditampilkan dalam detik oleh shell.

## Verification

- [ ] Memahami fungsi domain `*`.
- [ ] Memahami bahwa aturan user-specific dapat memengaruhi hasil efektif.
- [ ] Memahami bahwa CPU limit pada limits.conf menggunakan menit.

Keluar:

```bash
logout
```

---

# TASK 11 - Configure fsize Limit

## Objective

Memahami konfigurasi batas ukuran file.

Skenario:

Trinity tidak boleh membuat file lebih besar dari 1024 KB.

## Step 1 - Tambahkan konfigurasi

```conf
trinity hard fsize 1024
```

Pastikan aturan ini tidak menggandakan atau bertentangan dengan konfigurasi lain untuk item `fsize`.

## Step 2 - Buat login session baru

```bash
sudo -iu trinity
```

## Step 3 - Periksa file size limit

```bash
ulimit -Hf
```

Expected:

```text
1024
```

## Step 4 - Keluar dari session

```bash
logout
```

## Verification

- [ ] fsize limit berhasil dikonfigurasi.
- [ ] Hard file size limit dapat diperiksa.
- [ ] Memahami bahwa nilai fsize menggunakan KB.

---

# TASK 12 - Inspect and Adjust Limits with ulimit

## Objective

Mengubah limit pada shell session tanpa mengubah konfigurasi permanen.

## Step 1 - Periksa limit user saat ini

```bash
ulimit -a
```

## Step 2 - Periksa process limit

```bash
ulimit -u
```

## Step 3 - Turunkan soft process limit

Pilih nilai yang lebih rendah dari hard limit aktual.

Contoh:

```bash
ulimit -Su 500
```

## Step 4 - Periksa perubahan

```bash
ulimit -Su
ulimit -Hu
```

## Step 5 - Coba menaikkan melebihi hard limit

Gunakan nilai yang lebih tinggi daripada hard limit aktual hanya jika aman untuk diuji.

Contoh:

```bash
ulimit -Su 999999
```

Expected: command gagal jika nilai tersebut melebihi hard limit.

## Important Note

Perubahan menggunakan `ulimit` hanya memengaruhi shell session saat ini dan process turunannya.

Keluar dari session akan mengakhiri perubahan session tersebut.

## Verification

- [ ] Berhasil menampilkan limit.
- [ ] Berhasil menurunkan soft limit.
- [ ] Memahami batas hard limit.

---

# TASK 13 - Negative Testing

## Objective

Menguji perilaku sistem ketika user mencoba melampaui hard limit.

## Test 1 - Soft limit melebihi hard limit

```bash
ulimit -Su 999999
```

Expected: gagal.

## Test 2 - Memeriksa hard limit

```bash
ulimit -Hu
```

Pastikan nilai tetap sesuai konfigurasi.

## Test 3 - Membaca konfigurasi user yang tidak ada

```bash
sudo grep '^unknownuser' /etc/security/limits.conf
```

Expected: tidak ada output jika aturan tersebut tidak tersedia.

## Test 4 - Memeriksa konfigurasi yang dikomentari

```bash
sudo grep '^#' /etc/security/limits.conf
```

Pastikan kamu dapat membedakan baris aktif dan baris komentar.

## Verification

- [ ] Memahami kegagalan ketika melewati hard limit.
- [ ] Memahami komentar konfigurasi.
- [ ] Tidak mengubah akun administrator.

---

# TASK 14 - Final Audit

## Objective

Memeriksa seluruh konfigurasi dan resource limits sebelum cleanup.

## Step 1 - Periksa konfigurasi aktif

```bash
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/security/limits.conf
```

## Step 2 - Periksa user

```bash
id trinity
```

## Step 3 - Periksa group

```bash
getent group developers
```

## Step 4 - Periksa resource limits session baru

```bash
sudo -iu trinity
```

Kemudian:

```bash
ulimit -a
```

## Step 5 - Keluar dari session

```bash
logout
```

## Verification

- [ ] Memahami seluruh konfigurasi aktif.
- [ ] Mengetahui user dan group yang digunakan.
- [ ] Memeriksa hasil resource limits.
- [ ] Tidak ada konfigurasi percobaan yang terlupakan.

---

# TASK 15 - Cleanup and Restore Configuration

## Objective

Mengembalikan konfigurasi awal dan menghapus resource percobaan.

## Step 1 - Pulihkan konfigurasi

```bash
sudo cp -a /etc/security/limits.conf.lab-backup /etc/security/limits.conf
```

## Step 2 - Verifikasi pemulihan

```bash
sudo diff -u /etc/security/limits.conf.lab-backup /etc/security/limits.conf
```

Expected: tidak ada perbedaan.

## Step 3 - Hapus backup

Hanya setelah yakin konfigurasi berhasil dipulihkan:

```bash
sudo rm /etc/security/limits.conf.lab-backup
```

## Step 4 - Hapus user percobaan

Jika user trinity memang dibuat khusus untuk lab:

```bash
sudo deluser --remove-home trinity
```

## Step 5 - Hapus group percobaan

Jika group developers memang dibuat khusus untuk lab:

```bash
sudo groupdel developers
```

Jangan hapus group jika masih digunakan oleh user lain.

## Step 6 - Verifikasi

```bash
id trinity
getent group developers
```

Expected: user dan group tidak ditemukan jika keduanya memang dibuat khusus untuk lab.

## Verification

- [ ] Konfigurasi awal berhasil dipulihkan.
- [ ] Backup sudah dibersihkan.
- [ ] User percobaan dihapus jika dibuat khusus untuk lab.
- [ ] Group percobaan dihapus jika dibuat khusus untuk lab.
- [ ] Tidak ada konfigurasi sistem lain yang berubah.

---

# 5. Troubleshooting Guide

## Problem 1: limits.conf Tidak Berlaku

Periksa konfigurasi PAM:

```bash
grep -R "pam_limits.so" /etc/pam.d/
```

Pastikan konfigurasi PAM yang sesuai dengan login method menggunakan `pam_limits.so`.

Jangan mengubah konfigurasi PAM sembarangan pada server production.

## Problem 2: ulimit Tidak Sesuai

Periksa:

```bash
ulimit -a
ulimit -Su
ulimit -Hu
```

Pastikan menggunakan login session baru setelah mengubah limits.conf.

## Problem 3: Soft Limit Tidak Bisa Dinaikkan

Periksa hard limit:

```bash
ulimit -Hu
```

Soft limit tidak dapat dinaikkan melewati hard limit.

## Problem 4: Process Limit Tidak Berlaku

Periksa:

```bash
id trinity
sudo grep -n 'trinity.*nproc' /etc/security/limits.conf
```

Pastikan user dan konfigurasi sesuai.

## Problem 5: Resource Temporarily Unavailable

Contoh:

```text
bash: fork: retry: Resource temporarily unavailable.
```

Dalam konteks lab, ini dapat menunjukkan bahwa process limit telah tercapai.

Jangan menjalankan fork bomb untuk menguji kondisi tersebut.

---

# 6. Production Relevance

| Area | Contoh Penerapan |
|---|---|
| Shared server | Membatasi resource setiap user |
| Developer environment | Mengontrol jumlah process |
| Multi-user Linux | Memberikan limit berdasarkan group |
| File management | Membatasi ukuran file |
| System stability | Mencegah penggunaan resource berlebihan |
| Troubleshooting | Memeriksa limit dengan ulimit |

Prinsip penting:

Resource limits merupakan salah satu mekanisme pengendalian resource. Untuk kebutuhan isolasi dan pengelolaan workload yang lebih kompleks, administrator juga perlu memahami mekanisme seperti cgroups dan systemd resource control.

---

# 7. Screenshot Documentation Guide

Ambil screenshot setelah setiap konfigurasi berhasil diverifikasi.

| No. | Screenshot | Bagian yang Ditampilkan |
|---|---|---|
| 01 | Initial Inspection | `whoami`, `id`, OS |
| 02 | Current Resource Limits | Output `ulimit -a` |
| 03 | Inspect limits.conf | Isi konfigurasi awal |
| 04 | Backup Configuration | File backup |
| 05 | Test User and Group | User trinity dan developers |
| 06 | User-Specific Limit | Konfigurasi nproc trinity |
| 07 | Group-Specific Limit | Konfigurasi developers |
| 08 | Soft and Hard Limits | Output `ulimit -Su` dan `ulimit -Hu` |
| 09 | Combined Limit | Soft dan hard sama |
| 10 | Default Limit | Konfigurasi asterisk |
| 11 | fsize Limit | Output `ulimit -Hf` |
| 12 | ulimit Adjustment | Perubahan soft limit |
| 13 | Negative Testing | Error saat melewati hard limit |
| 14 | Final Audit | Konfigurasi akhir |
| 15 | Cleanup | Verifikasi pemulihan |

Saran struktur:

```text
screenshots/
├── 01-initial-inspection.png
├── 02-current-resource-limits.png
├── 03-inspect-limits-conf.png
├── 04-backup-configuration.png
├── 05-test-user-group.png
├── 06-user-specific-limit.png
├── 07-group-specific-limit.png
├── 08-soft-hard-limit.png
├── 09-combined-limit.png
├── 10-default-limit.png
├── 11-fsize-limit.png
├── 12-ulimit-adjustment.png
├── 13-negative-testing.png
├── 14-final-audit.png
└── 15-cleanup.png
```

Jangan menampilkan password atau informasi sensitif.

---

# 8. Knowledge Check

1. Apa fungsi `/etc/security/limits.conf`?
2. Apa saja empat field konfigurasi resource limit?
3. Apa fungsi domain `*`?
4. Bagaimana cara memberikan limit kepada group?
5. Apa perbedaan soft dan hard limit?
6. Apa fungsi combined limit?
7. Apa fungsi `nproc`?
8. Apa fungsi `fsize`?
9. Dalam unit apa CPU time pada limits.conf ditentukan?
10. Apa fungsi `ulimit -a`?
11. Apa fungsi `ulimit -u`?
12. Mengapa user tidak dapat menaikkan soft limit melebihi hard limit?
13. Mengapa perubahan limits.conf membutuhkan login session baru?
14. Apa fungsi `pam_limits.so`?

---

# 9. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Inspect current resource limits.
- [ ] Inspect limits.conf.
- [ ] Create configuration backup.
- [ ] Create test user and group.
- [ ] Configure user-specific limit.
- [ ] Configure group-specific limit.
- [ ] Understand soft and hard limits.
- [ ] Configure combined limit.
- [ ] Configure default limit.
- [ ] Configure fsize.
- [ ] Inspect and adjust limits with ulimit.
- [ ] Perform negative testing.
- [ ] Final audit.
- [ ] Restore configuration.
- [ ] Cleanup test user and group.
- [ ] Capture screenshots.
- [ ] Complete knowledge check.

---

# 10. Lab Status

**Status:** Not Started

**Current Task:** Task 1 - Initial System Inspection.

Jalankan satu task pada satu waktu. Jangan lanjut sebelum output task saat ini diperiksa.
