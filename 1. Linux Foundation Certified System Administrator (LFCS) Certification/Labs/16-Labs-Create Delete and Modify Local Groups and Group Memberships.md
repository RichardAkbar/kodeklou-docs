
# Lab - Create, Delete and Modify Local Groups and Group Memberships

## 1. Lab Information

| Item | Detail |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Topic | Local Groups and Group Memberships |
| Level | Beginner - Intermediate |
| Environment | KodeKloud Linux Playground / Ubuntu VM |
| Estimated Duration | 45-75 minutes |
| Lab Type | Hands-on System Administration |

---

## 2. Scenario

Kamu bekerja sebagai Linux System Administrator di sebuah perusahaan.

Tim developer membutuhkan akses bersama ke project directory. Administrator memutuskan membuat group bernama `developers`.

Kebutuhan pekerjaan:

1. Memeriksa user dan group yang tersedia.
2. Membuat group `developers`.
3. Menambahkan beberapa user ke group tersebut.
4. Memeriksa primary dan supplementary groups.
5. Menghapus user dari supplementary group.
6. Mengubah primary group user.
7. Memahami perbedaan `-g`, `-G`, dan `-aG`.
8. Mengubah nama group menjadi `programmers`.
9. Menguji kegagalan penghapusan primary group.
10. Menghapus group dengan aman.

## 3. Lab Architecture

```text
Linux Server
│
├── Users
│   ├── john
│   ├── jack
│   └── jane
│
├── Groups
│   ├── john
│   ├── jack
│   ├── jane
│   └── developers
│
└── Group Management
    ├── Primary Group
    └── Supplementary Group
```

## 4. Safety Rules

- Gunakan hanya akun percobaan yang dibuat dalam lab.
- Jangan mengubah primary group akun administrator.
- Jangan menghapus group sistem.
- Jangan menggunakan `usermod -G` tanpa memahami dampaknya.
- Jangan menghapus group sebelum memeriksa apakah group tersebut menjadi primary group user.
- Jika user sudah tersedia, periksa dahulu sebelum membuatnya kembali.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Linux server, user, dan group sebelum melakukan perubahan.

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

## Step 4 - Periksa distribusi Linux

```bash
cat /etc/os-release
```

## Step 5 - Periksa privilege administrator

```bash
sudo -l
```

## Step 6 - Periksa daftar group

```bash
getent group
```

## Step 7 - Periksa daftar user

```bash
getent passwd
```

## Expected Output

Contoh:

```text
uid=1000(user) gid=1000(user) groups=1000(user),27(sudo)
```

Output aktual bergantung pada environment.

## Verification

- [ ] Mengetahui username yang sedang digunakan.
- [ ] Mengetahui UID dan GID.
- [ ] Memiliki akses sudo.
- [ ] Dapat melihat daftar user.
- [ ] Dapat melihat daftar group.

## Checkpoint

Catat username dan primary group dari akun yang sedang digunakan.

---

# TASK 2 - Inspect Existing Users and Groups

## Objective

Memastikan user dan group percobaan belum tersedia atau mengetahui kondisinya jika sudah tersedia.

User yang akan digunakan:

| Username | Role |
|---|---|
| john | Developer |
| jack | Developer |
| jane | Developer |

## Step 1 - Periksa user john

```bash
id john
```

## Step 2 - Periksa user jack

```bash
id jack
```

## Step 3 - Periksa user jane

```bash
id jane
```

## Step 4 - Periksa group developers

```bash
getent group developers
```

## Step 5 - Periksa group masing-masing user

```bash
getent group john
getent group jack
getent group jane
```

## Expected Output

Jika user belum tersedia, `id` akan memberikan pesan user tidak ditemukan.

Jika group belum tersedia, `getent group` tidak menampilkan output.

## Verification

- [ ] Mengetahui user mana yang sudah tersedia.
- [ ] Mengetahui group mana yang sudah tersedia.
- [ ] Tidak membuat akun duplikat.

---

# TASK 3 - Create Local User Accounts

## Objective

Menyiapkan tiga akun developer untuk simulasi pengelolaan group.

## Step 1 - Buat john jika belum tersedia

```bash
sudo adduser john
```

## Step 2 - Buat jack jika belum tersedia

```bash
sudo adduser jack
```

## Step 3 - Buat jane jika belum tersedia

```bash
sudo adduser jane
```

Ikuti prompt pembuatan user. Gunakan password sementara khusus lab dan jangan gunakan password penting.

Jika user sudah tersedia, jangan jalankan ulang command pembuatan akun.

## Step 4 - Verifikasi user

```bash
id john
id jack
id jane
```

## Step 5 - Periksa home directory

```bash
ls -ld /home/john /home/jack /home/jane
```

## Expected Output

Setiap user memiliki UID, primary GID, dan home directory sendiri.

## Verification

- [ ] john tersedia.
- [ ] jack tersedia.
- [ ] jane tersedia.
- [ ] Setiap user memiliki primary group.

---

# TASK 4 - Create Developers Group

## Objective

Membuat group untuk mengelola akses tim developer.

## Step 1 - Buat group

```bash
sudo groupadd developers
```

## Step 2 - Periksa group

```bash
getent group developers
```

## Step 3 - Periksa GID

```bash
grep '^developers:' /etc/group
```

## Expected Output

Contoh:

```text
developers:x:1003:
```

GID aktual bergantung pada sistem.

## Verification

- [ ] Group developers berhasil dibuat.
- [ ] Group memiliki GID.
- [ ] Group dapat ditemukan menggunakan `getent`.

---

# TASK 5 - Add Users to Supplementary Group

## Objective

Menambahkan john, jack, dan jane sebagai anggota supplementary group `developers`.

## Step 1 - Tambahkan john

```bash
sudo gpasswd --add john developers
```

## Step 2 - Tambahkan jack

```bash
sudo gpasswd --add jack developers
```

## Step 3 - Tambahkan jane

```bash
sudo gpasswd --add jane developers
```

## Step 4 - Periksa membership john

```bash
groups john
```

## Step 5 - Periksa membership jack

```bash
groups jack
```

## Step 6 - Periksa membership jane

```bash
groups jane
```

## Step 7 - Periksa seluruh anggota group

```bash
getent group developers
```

## Expected Output

Contoh:

```text
john: john developers
jack: jack developers
jane: jane developers
```

Contoh entry group:

```text
developers:x:1003:john,jack,jane
```

## Verification

- [ ] john menjadi anggota developers.
- [ ] jack menjadi anggota developers.
- [ ] jane menjadi anggota developers.
- [ ] Primary group masing-masing masih group awalnya.

---

# TASK 6 - Remove User from Supplementary Group

## Objective

Menghapus jane dari supplementary group `developers`.

Skenario: Jane sementara dipindahkan dari tim developer.

## Step 1 - Periksa membership awal

```bash
groups jane
```

## Step 2 - Hapus jane dari developers

```bash
sudo gpasswd --delete jane developers
```

## Step 3 - Verifikasi

```bash
groups jane
```

## Step 4 - Periksa group developers

```bash
getent group developers
```

## Expected Output

Jane tidak lagi muncul sebagai anggota supplementary group developers.

## Verification

- [ ] jane berhasil dihapus dari developers.
- [ ] john tetap menjadi anggota developers.
- [ ] jack tetap menjadi anggota developers.
- [ ] Akun jane tidak ikut terhapus.

---

# TASK 7 - Change Primary Group

## Objective

Mengubah primary group john menjadi `developers`.

## Step 1 - Periksa primary group awal

```bash
id john
```

## Step 2 - Ubah primary group

```bash
sudo usermod --gid developers john
```

## Step 3 - Verifikasi

```bash
id john
```

## Step 4 - Periksa group membership

```bash
groups john
```

## Step 5 - Periksa informasi passwd

```bash
getent passwd john
```

## Expected Output

Primary GID john sekarang sama dengan GID developers.

Contoh:

```text
john: developers
```

## Verification

- [ ] Primary group john berubah menjadi developers.
- [ ] UID john tetap sama.
- [ ] Primary GID john sesuai dengan GID developers.

---

# TASK 8 - Understand -g, -G, and -aG

## Objective

Memahami perbedaan opsi primary dan supplementary group pada `usermod`.

## Step 1 - Periksa group membership jack

```bash
id jack
```

## Step 2 - Tambahkan jack ke group tambahan

```bash
sudo groupadd qa-team
```

Jika group sudah tersedia, jangan buat ulang.

## Step 3 - Tambahkan jack ke qa-team tanpa menghapus membership sebelumnya

```bash
sudo usermod -aG qa-team jack
```

## Step 4 - Verifikasi

```bash
id jack
```

jack seharusnya tetap menjadi anggota developers dan juga menjadi anggota qa-team.

## Step 5 - Periksa perbedaan command

Primary group:

```bash
sudo usermod --gid developers jack
```

Supplementary group:

```bash
sudo usermod -aG qa-team jack
```

## Important Note

Jangan menjalankan `usermod -G` tanpa `-a` pada akun yang memiliki supplementary groups penting.

Contoh:

```bash
sudo usermod -G qa-team jack
```

Command tersebut mengganti daftar supplementary groups jack dengan daftar yang diberikan.

## Verification

- [ ] Memahami fungsi `-g`.
- [ ] Memahami fungsi `-G`.
- [ ] Memahami fungsi `-aG`.
- [ ] Memastikan membership jack sesuai konfigurasi yang diinginkan.

---

# TASK 9 - Rename Group with groupmod

## Objective

Mengubah nama group `developers` menjadi `programmers`.

## Step 1 - Periksa group awal

```bash
getent group developers
```

## Step 2 - Ubah nama group

```bash
sudo groupmod --new-name programmers developers
```

## Step 3 - Periksa group baru

```bash
getent group programmers
```

## Step 4 - Pastikan nama lama tidak tersedia

```bash
getent group developers
```

## Step 5 - Periksa membership john

```bash
id john
```

## Expected Output

Group dengan nama `programmers` tersedia.

User yang sebelumnya menggunakan group developers akan merujuk ke group yang sama setelah namanya berubah.

## Verification

- [ ] Group berhasil diubah namanya.
- [ ] programmers tersedia.
- [ ] developers tidak lagi tersedia.
- [ ] GID group tidak berubah hanya karena nama group berubah.

---

# TASK 10 - Test Group Deletion Restriction

## Objective

Menguji mengapa group tidak dapat dihapus ketika masih digunakan sebagai primary group user.

## Step 1 - Pastikan john menggunakan programmers

```bash
id john
```

## Step 2 - Coba hapus programmers

```bash
sudo groupdel programmers
```

## Expected Output

Command seharusnya gagal jika programmers masih menjadi primary group john.

Contoh:

```text
groupdel: cannot remove the primary group of user 'john'
```

## Step 3 - Analisis error

Penyebab:

Group programmers masih menjadi primary group john.

Linux mencegah penghapusan group yang masih digunakan sebagai primary group user.

## Verification

- [ ] Memahami alasan penghapusan gagal.
- [ ] Tidak memaksa penghapusan group.
- [ ] Mengetahui user yang masih menggunakan group tersebut.

---

# TASK 11 - Resolve Primary Group Dependency

## Objective

Mengubah primary group john sebelum menghapus programmers.

## Step 1 - Periksa group john

```bash
id john
```

## Step 2 - Ubah primary group john kembali menjadi john

```bash
sudo usermod --gid john john
```

## Step 3 - Verifikasi

```bash
id john
```

## Step 4 - Hapus programmers

```bash
sudo groupdel programmers
```

## Step 5 - Periksa group

```bash
getent group programmers
```

## Expected Output

Group programmers tidak lagi tersedia setelah berhasil dihapus.

## Verification

- [ ] Primary group john kembali menjadi john.
- [ ] Group programmers berhasil dihapus.
- [ ] Tidak ada user yang menggunakan programmers sebagai primary group.

---

# TASK 12 - Delete a Supplementary Group

## Objective

Menghapus group `qa-team` setelah tidak lagi dibutuhkan.

## Step 1 - Periksa membership

```bash
id jack
```

## Step 2 - Hapus jack dari qa-team

```bash
sudo gpasswd --delete jack qa-team
```

## Step 3 - Periksa membership kembali

```bash
id jack
```

## Step 4 - Hapus group

```bash
sudo groupdel qa-team
```

## Step 5 - Verifikasi

```bash
getent group qa-team
```

## Verification

- [ ] jack tidak lagi menjadi anggota qa-team.
- [ ] qa-team berhasil dihapus.
- [ ] Group lain tidak terdampak.

---

# TASK 13 - Negative Testing

## Objective

Menguji respons Linux terhadap group dan user yang tidak tersedia.

## Test 1 - Group yang tidak tersedia

```bash
getent group unknown-group-123
```

Expected: tidak ada output.

## Test 2 - User yang tidak tersedia

```bash
groups unknown-user-123
```

Expected: pesan bahwa user tidak ditemukan.

## Test 3 - Menghapus group yang tidak tersedia

```bash
sudo groupdel unknown-group-123
```

Expected: command gagal karena group tidak tersedia.

## Test 4 - Menambahkan user yang tidak tersedia

```bash
sudo gpasswd --add unknown-user-123 developers
```

Expected: command gagal karena user tidak tersedia atau tidak dapat ditambahkan.

## Verification

- [ ] Memahami error group tidak ditemukan.
- [ ] Memahami error user tidak ditemukan.
- [ ] Tidak ada group atau user valid yang berubah.

---

# TASK 14 - Final Group Audit

## Objective

Melakukan pemeriksaan akhir sebelum cleanup.

## Step 1 - Periksa user

```bash
id john
id jack
id jane
```

## Step 2 - Periksa group

```bash
getent group john
getent group jack
getent group jane
getent group developers
```

## Step 3 - Periksa supplementary groups

```bash
groups john
groups jack
groups jane
```

## Step 4 - Periksa seluruh group lokal

```bash
cat /etc/group
```

## Step 5 - Periksa primary GID melalui passwd

```bash
getent passwd john
getent passwd jack
getent passwd jane
```

## Verification

- [ ] Primary group setiap user sesuai.
- [ ] Supplementary group sesuai konfigurasi.
- [ ] programmers sudah dihapus.
- [ ] qa-team sudah dihapus.
- [ ] Tidak ada perubahan pada group sistem.

---

# TASK 15 - Cleanup Lab

## Objective

Menghapus seluruh user dan group percobaan.

**Perhatian:** Jalankan cleanup hanya jika semua task telah selesai dan kamu yakin akun tersebut dibuat khusus untuk lab ini.

## Step 1 - Periksa user

```bash
id john
id jack
id jane
```

## Step 2 - Pastikan tidak ada primary group dependency

Pastikan primary group setiap user bukan group yang akan dihapus.

Jika diperlukan, kembalikan primary group:

```bash
sudo usermod --gid john john
sudo usermod --gid jack jack
sudo usermod --gid jane jane
```

## Step 3 - Hapus user percobaan

```bash
sudo deluser --remove-home john
sudo deluser --remove-home jack
sudo deluser --remove-home jane
```

## Step 4 - Hapus group percobaan yang masih tersedia

Periksa dahulu:

```bash
getent group developers
getent group programmers
getent group qa-team
```

Hapus hanya group percobaan yang masih ada:

```bash
sudo groupdel developers
sudo groupdel programmers
sudo groupdel qa-team
```

Jika group sudah tidak ditemukan, tidak perlu menjalankan penghapusan ulang.

## Step 5 - Verifikasi cleanup

```bash
id john
id jack
id jane
```

Periksa group:

```bash
getent group developers
getent group programmers
getent group qa-team
```

## Verification

- [ ] User percobaan sudah dihapus.
- [ ] Home directory percobaan sudah dibersihkan.
- [ ] Group percobaan sudah dihapus.
- [ ] Akun sistem tidak terdampak.

---

# 5. Troubleshooting Guide

## Error: Group Already Exists

Periksa:

```bash
getent group developers
```

Jika group sudah tersedia, jangan membuat duplikat.

## Error: User Not Found

Periksa:

```bash
id john
```

Pastikan user tersedia.

## User Tidak Masuk ke Supplementary Group

Periksa:

```bash
groups john
id john
getent group developers
```

Jika membership baru belum terlihat dalam login session, user mungkin perlu logout dan login kembali.

## Error: Cannot Remove Primary Group

Periksa:

```bash
id john
```

Ubah primary group user ke group lain yang valid sebelum menghapus group.

## Supplementary Group Hilang Setelah usermod

Periksa apakah kamu menggunakan `-G` tanpa `-a`.

Untuk menambahkan supplementary group tanpa mengganti daftar sebelumnya:

```bash
sudo usermod -aG developers john
```

---

# 6. Production Relevance

| Aktivitas | Contoh Penggunaan |
|---|---|
| Team access management | Group developers |
| Onboarding | Menambahkan user baru ke group |
| Offboarding | Menghapus user dari group |
| Project collaboration | Shared directory |
| Privileged access | sudo / wheel |
| Container management | docker group |
| Access auditing | `id`, `groups`, `getent group` |

Prinsip utama:

**Least Privilege:** berikan group membership sesuai kebutuhan pekerjaan. Jangan memberikan akses privileged tanpa alasan yang jelas.

---

# 7. Screenshot Documentation Guide

Ambil screenshot setelah output berhasil diverifikasi.

| No. | Screenshot | Bagian yang Ditampilkan |
|---|---|---|
| 01 | Initial Inspection | `whoami`, `id`, OS |
| 02 | Existing Users and Groups | Hasil pemeriksaan user dan group |
| 03 | Create Group | `groupadd developers` |
| 04 | Add Group Members | `gpasswd --add` |
| 05 | Group Membership | `groups` dan `getent group` |
| 06 | Remove Membership | Hasil penghapusan jane |
| 07 | Primary Group | Hasil `usermod --gid` |
| 08 | Supplementary Groups | Hasil `usermod -aG` |
| 09 | Rename Group | `groupmod` |
| 10 | Group Deletion Error | Error primary group |
| 11 | Resolve Dependency | Primary group dan penghapusan berhasil |
| 12 | Negative Testing | Error user/group tidak ditemukan |
| 13 | Final Audit | Pemeriksaan seluruh user dan group |
| 14 | Cleanup | User dan group sudah tidak ditemukan |

Saran nama file:

```text
screenshots/
├── 01-initial-inspection.png
├── 02-existing-users-groups.png
├── 03-create-group.png
├── 04-add-group-members.png
├── 05-group-membership.png
├── 06-remove-membership.png
├── 07-primary-group.png
├── 08-supplementary-groups.png
├── 09-rename-group.png
├── 10-group-deletion-error.png
├── 11-resolve-primary-group.png
├── 12-negative-testing.png
├── 13-final-audit.png
└── 14-cleanup.png
```

Jangan menampilkan password atau informasi sensitif pada screenshot.

---

# 8. Knowledge Check

1. Apa fungsi Linux Groups?
2. Apa perbedaan primary dan supplementary group?
3. Apa fungsi `groupadd`?
4. Bagaimana cara menambahkan user ke supplementary group?
5. Apa perbedaan `gpasswd --add` dan `usermod --gid`?
6. Apa perbedaan `usermod -G` dan `usermod -aG`?
7. Apa fungsi `groupmod -n`?
8. Mengapa group tidak dapat dihapus jika masih menjadi primary group user?
9. Bagaimana cara mengatasi error `cannot remove the primary group`?
10. Mengapa group membership perlu diperiksa sebelum menghapus group?

---

# 9. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Inspect existing users and groups.
- [ ] Create local users.
- [ ] Create developers group.
- [ ] Add supplementary group members.
- [ ] Remove supplementary group member.
- [ ] Change primary group.
- [ ] Understand `-g`, `-G`, and `-aG`.
- [ ] Rename group.
- [ ] Test group deletion restriction.
- [ ] Resolve primary group dependency.
- [ ] Delete supplementary group.
- [ ] Perform negative testing.
- [ ] Final group audit.
- [ ] Cleanup.
- [ ] Capture screenshots.
- [ ] Answer knowledge check.

---

# 10. Lab Status

**Status:** Not Started

**Current Task:** Task 1 - Initial System Inspection.

Jalankan task secara berurutan. Jangan lanjut sebelum output task saat ini diperiksa.
