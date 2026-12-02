
# Create, Delete and Modify Local Groups and Group Memberships

## 1. Informasi Materi

- **Course:** Linux Foundation Certified System Administrator (LFCS)
- **Topic:** Create, Delete and Modify Local Groups and Group Memberships
- **Category:** Linux User and Group Management
- **Level:** Beginner – Intermediate

---

## 2. TL;DR

Linux Groups digunakan untuk mengelola akses dan permission beberapa user secara bersamaan.

Daripada memberikan permission satu per satu kepada setiap user, administrator dapat membuat group, mengatur permission untuk group tersebut, kemudian memasukkan user yang membutuhkan akses ke dalamnya.

Contoh command utama:

| Command | Fungsi |
|---|---|
| `groupadd` | Membuat group |
| `gpasswd` | Menambah atau menghapus anggota group |
| `groups` | Melihat group membership |
| `usermod --gid` | Mengubah primary group |
| `groupmod` | Mengubah nama group |
| `groupdel` | Menghapus group |

---

## 3. Learning Objectives

Setelah mempelajari materi ini, kamu diharapkan mampu:

1. Memahami konsep Linux Groups.
2. Memahami primary group dan supplementary group.
3. Membuat local group.
4. Menambahkan user ke dalam group.
5. Menghapus user dari group.
6. Mengubah primary group user.
7. Memahami perbedaan `gpasswd` dan `usermod`.
8. Mengubah nama group.
9. Menghapus group dengan aman.
10. Memahami hubungan group dengan file permissions.

---

## 4. Core Concepts

### 4.1 What Are Linux Groups?

[Documentation] [Transcript]

Linux Groups merupakan mekanisme untuk mengelompokkan beberapa user berdasarkan kebutuhan akses atau pekerjaan mereka.

Contoh skenario:

Sebuah perusahaan memiliki tiga developer:

- John
- Jack
- Jane

Ketiganya membutuhkan akses read dan write ke direktori project yang sama.

Tanpa group, administrator perlu mengatur permission setiap user secara terpisah.

Dengan group, administrator cukup:

1. Membuat group `developers`.
2. Mengatur permission direktori untuk group tersebut.
3. Menambahkan John, Jack, dan Jane ke group `developers`.

Jika developer baru bergabung, administrator cukup menambahkan user tersebut ke group.

Jika seseorang pindah posisi atau meninggalkan tim, administrator dapat menghapusnya dari group.

**Analogi sederhana:**

Group seperti tim dalam perusahaan.

Daripada memberikan akses kepada setiap karyawan satu per satu, administrator memberikan akses kepada tim. Setiap orang yang menjadi anggota tim mendapatkan akses sesuai permission yang diberikan kepada tim tersebut.

### 4.2 Benefits of Linux Groups

[Documentation] [Transcript]

Manfaat Linux Groups:

- Mempermudah pengelolaan permission.
- Mempermudah pengaturan akses file dan directory.
- Mengurangi konfigurasi permission secara individual.
- Memudahkan onboarding dan offboarding user.
- Mengelompokkan user berdasarkan role atau pekerjaan.
- Dapat memberikan privilege khusus pada sistem.

Contoh:

| Group | Fungsi |
|---|---|
| developers | Akses file project developer |
| administrators | Administrasi sistem |
| sudo / wheel | Menjalankan command dengan privilege root |
| docker | Mengelola Docker containers |

**Catatan keamanan:** Keanggotaan group `sudo` atau `wheel` memberikan privilege tinggi. Keanggotaan group `docker` juga dapat memberikan kemampuan yang setara dengan akses root pada banyak konfigurasi Docker. Berikan akses tersebut secara hati-hati.

---

## 5. Primary Group vs Supplementary Group

[Documentation] [Transcript]

Setiap user memiliki satu primary group dan dapat menjadi anggota beberapa supplementary groups.

### 5.1 Primary Group

Primary group juga disebut login group.

Primary group merupakan group utama yang digunakan oleh user ketika login.

Primary group memengaruhi kepemilikan group pada file yang dibuat oleh user.

Contoh:

User `john` memiliki:

```text
john:x:1001:1001::/home/john:/bin/bash
```

UID: 1001

GID: 1001

Ketika John membuat file, file tersebut secara default akan memiliki:

- Owner: john
- Group: group primary milik john

### 5.2 Supplementary Group

Supplementary group merupakan group tambahan yang diikuti oleh user.

Contoh:

User John memiliki:

```text
Primary Group:
john

Supplementary Group:
developers
```

Artinya John tetap memiliki primary group `john`, tetapi juga menjadi anggota group `developers`.

### 5.3 Perbedaan Primary dan Supplementary Group

| Primary Group | Supplementary Group |
|---|---|
| Group utama user | Group tambahan user |
| Hanya satu primary group pada satu waktu | Dapat memiliki beberapa group |
| Digunakan sebagai login group | Memberikan akses tambahan |
| Memengaruhi group ownership file yang dibuat | Dapat memberikan akses ke file berdasarkan group permission |

---

## 6. Creating a New Group

### 6.1 Membuat User John

[Documentation]

Sebelum mengikuti contoh, pastikan user John tersedia.

```bash
sudo adduser john
```

Jika John sudah tersedia, tidak perlu membuatnya kembali.

### 6.2 Membuat Group Developers

[Documentation]

Gunakan command:

```bash
sudo groupadd developers
```

Command tersebut membuat local group bernama `developers`.

### 6.3 Memeriksa Group

Gunakan:

```bash
getent group developers
```

Contoh format output:

```text
developers:x:1002:
```

Penjelasan:

- `developers`: nama group.
- `x`: placeholder password.
- `1002`: GID.
- Field terakhir: daftar anggota supplementary group.

---

## 7. Adding a User to a Group with gpasswd

[Documentation] [Transcript]

Command `gpasswd` dapat digunakan untuk mengelola group membership.

Meskipun namanya berasal dari istilah group password, penggunaan yang dibahas dalam materi ini adalah untuk menambahkan atau menghapus anggota group.

### 7.1 Menambahkan John ke Developers

```bash
sudo gpasswd --add john developers
```

Urutan argument:

```text
gpasswd USERNAME GROUPNAME
```

### 7.2 Memeriksa Group Membership

```bash
groups john
```

Contoh output:

```text
john: john developers
```

Penjelasan:

- `john`: primary group.
- `developers`: supplementary group.

### 7.3 Menghapus John dari Developers

```bash
sudo gpasswd --delete john developers
```

Bentuk singkat:

```bash
sudo gpasswd -d john developers
```

Perintah tersebut menghapus John dari supplementary group `developers`.

**Penting:** Jangan tertukar dengan penghapusan user. Command ini hanya mengubah group membership.

---

## 8. Changing a User's Primary Group

[Documentation] [Transcript]

Untuk mengubah primary group user, gunakan command `usermod`.

Contoh mengubah primary group John menjadi `developers`:

```bash
sudo usermod --gid developers john
```

Struktur command:

```text
usermod --gid GROUPNAME USERNAME
```

Verifikasi:

```bash
groups john
```

Contoh output:

```text
john: developers
```

Sekarang `developers` menjadi primary group John.

### 8.1 Perbedaan -g dan -G

Materi menekankan agar tidak tertukar antara opsi untuk primary group dan supplementary groups.

| Option | Fungsi |
|---|---|
| `-g` / `--gid` | Mengubah primary group |
| `-G` | Mengatur supplementary groups |

Contoh:

Mengubah primary group:

```bash
sudo usermod --gid developers john
```

Mengatur supplementary group:

```bash
sudo usermod -G developers john
```

**Peringatan penting:** `usermod -G` tanpa `-a` akan mengganti daftar supplementary groups yang sudah ada. Untuk menambahkan group tanpa menghapus supplementary groups lain, gunakan `-aG`.

Contoh:

```bash
sudo usermod -aG developers john
```

---

## 9. Difference Between gpasswd and usermod

[Documentation] [Transcript]

Keduanya dapat digunakan untuk mengelola group membership, tetapi memiliki penggunaan yang berbeda.

| Command | Penggunaan |
|---|---|
| `gpasswd --add` | Menambahkan user ke supplementary group |
| `gpasswd --delete` | Menghapus user dari supplementary group |
| `usermod --gid` | Mengubah primary group |
| `usermod -G` | Mengatur supplementary groups |
| `usermod -aG` | Menambahkan supplementary group tanpa mengganti daftar sebelumnya |

Perhatikan urutan argument:

`gpasswd`:

```bash
sudo gpasswd --add john developers
```

`usermod`:

```bash
sudo usermod --gid developers john
```

Urutannya berbeda.

---

## 10. Renaming a Group with groupmod

[Documentation] [Transcript]

Untuk mengubah nama group, gunakan command `groupmod`.

Contoh mengubah nama `developers` menjadi `programmers`:

```bash
sudo groupmod --new-name programmers developers
```

Bentuk singkat:

```bash
sudo groupmod -n programmers developers
```

Verifikasi:

```bash
getent group programmers
```

Perubahan nama group tidak dimaksudkan untuk membuat group baru. Group yang sama mendapatkan nama baru.

---

## 11. Deleting a Group with groupdel

[Documentation] [Transcript]

Untuk menghapus group, gunakan:

```bash
sudo groupdel programmers
```

Namun, ada kondisi penting yang perlu dipahami.

### 11.1 Menghapus Group yang Digunakan sebagai Primary Group

Jika John masih menggunakan `programmers` sebagai primary group, penghapusan dapat gagal.

Contoh error:

```text
groupdel: cannot remove the primary group of user 'john'
```

Penyebab:

Group tersebut masih menjadi primary group user.

### 11.2 Solusi

Ubah primary group John kembali ke group `john`:

```bash
sudo usermod --gid john john
```

Kemudian hapus group:

```bash
sudo groupdel programmers
```

### 11.3 Menghapus Supplementary Group

Jika group hanya digunakan sebagai supplementary group dan tidak menjadi primary group user, group dapat dihapus.

Sebelum menghapus, pastikan group tersebut memang tidak lagi dibutuhkan.

---

## 12. Command Cheat Sheet

| Kebutuhan | Command |
|---|---|
| Membuat group | `sudo groupadd developers` |
| Memeriksa group | `getent group developers` |
| Menambahkan user ke group | `sudo gpasswd --add john developers` |
| Memeriksa membership | `groups john` |
| Menghapus user dari group | `sudo gpasswd --delete john developers` |
| Mengubah primary group | `sudo usermod --gid developers john` |
| Menambahkan supplementary group | `sudo usermod -aG developers john` |
| Mengubah nama group | `sudo groupmod -n programmers developers` |
| Menghapus group | `sudo groupdel programmers` |
| Melihat group user saat ini | `groups` |
| Melihat detail user dan group | `id john` |

---

## 13. Production Relevance

Materi ini sangat penting untuk pekerjaan Linux System Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

### A. Shared Project Directory

Beberapa developer membutuhkan akses ke direktori project yang sama.

Administrator dapat mengelola akses melalui group `developers`.

### B. Team-Based Access Control

Akses dapat diberikan berdasarkan role:

- Developers.
- Administrators.
- Database operators.
- Monitoring team.

### C. Employee Onboarding

Ketika developer baru bergabung, administrator cukup menambahkan user ke group yang sesuai.

### D. Employee Offboarding

Ketika developer meninggalkan tim, administrator dapat menghapus keanggotaannya dari group yang memberikan akses ke resource project.

### E. Privileged Access Management

Group seperti `sudo` dan `wheel` dapat memberikan akses administratif.

Pemberian privilege harus mengikuti prinsip:

**Least Privilege:** setiap user hanya memperoleh akses yang benar-benar diperlukan.

---

## 14. Troubleshooting

### Problem 1: Group Already Exists

Periksa:

```bash
getent group developers
```

Jika group sudah tersedia, tidak perlu membuatnya kembali.

### Problem 2: User Tidak Ditemukan

Periksa:

```bash
id john
```

Pastikan user sudah tersedia.

### Problem 3: User Tidak Masuk ke Group

Periksa:

```bash
groups john
id john
```

Periksa juga:

```bash
getent group developers
```

### Problem 4: Tidak Bisa Menghapus Group

Periksa primary group user:

```bash
id john
```

Jika group yang akan dihapus masih menjadi primary group, ubah primary group user terlebih dahulu.

### Problem 5: Permission Belum Berubah pada Session User

Perubahan group membership mungkin belum terlihat pada session login yang sedang berjalan.

User dapat logout dan login kembali untuk mendapatkan supplementary group membership terbaru.

Untuk memeriksa group pada proses atau session saat ini:

```bash
id
```

---

## 15. Important Glossary

| Term | Penjelasan |
|---|---|
| Group | Kumpulan user untuk pengelolaan akses |
| GID | Group ID |
| Primary Group | Group utama user |
| Login Group | Nama lain primary group |
| Supplementary Group | Group tambahan user |
| Group Membership | Keanggotaan user dalam group |
| Group Ownership | Kepemilikan group pada file atau directory |
| Privilege | Hak akses atau kemampuan melakukan operasi tertentu |
| Least Privilege | Memberikan hak akses minimum yang diperlukan |
| Onboarding | Proses menambahkan anggota baru |
| Offboarding | Proses menghapus atau mencabut akses anggota |

---

## 16. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman.

1. Apa fungsi Linux Groups?
2. Mengapa administrator menggunakan group daripada memberikan permission kepada setiap user satu per satu?
3. Apa perbedaan primary group dan supplementary group?
4. Apa fungsi `groupadd`?
5. Bagaimana cara menambahkan John ke group developers?
6. Apa fungsi `gpasswd --delete`?
7. Apa perbedaan `usermod --gid` dan `usermod -G`?
8. Mengapa `usermod -aG` lebih aman untuk menambahkan supplementary group tanpa mengganti daftar group lainnya?
9. Apa fungsi `groupmod -n`?
10. Mengapa `groupdel` dapat gagal ketika group masih menjadi primary group user?

---

## 17. Learning Checklist

- [ ] Memahami fungsi Linux Groups.
- [ ] Memahami primary group.
- [ ] Memahami supplementary group.
- [ ] Memahami GID.
- [ ] Bisa membuat group dengan `groupadd`.
- [ ] Bisa menambahkan user menggunakan `gpasswd`.
- [ ] Bisa menghapus user dari group.
- [ ] Bisa memeriksa group membership.
- [ ] Bisa mengubah primary group dengan `usermod --gid`.
- [ ] Memahami perbedaan `-g` dan `-G`.
- [ ] Memahami penggunaan `-aG`.
- [ ] Bisa mengubah nama group dengan `groupmod`.
- [ ] Bisa menghapus group dengan `groupdel`.

---

## 18. Planned Hands-on Lab

Setelah mempelajari teori, hands-on lab akan mencakup:

1. Inspect existing users and groups.
2. Create local groups.
3. Add users to supplementary groups.
4. Verify group membership.
5. Remove users from supplementary groups.
6. Change primary group.
7. Understand `-g`, `-G`, and `-aG`.
8. Rename a group.
9. Test group deletion restrictions.
10. Resolve primary group dependency.
11. Perform negative testing.
12. Cleanup lab.

---

## 19. Source Notes

- [Documentation] KodeKloud — Create, Delete and Modify Local Groups and Group Memberships.
- [Transcript] KodeKloud lesson video — Create, Delete and Modify Local Groups and Group Memberships.
- [Tambahan] Penjelasan `usermod -aG` dan dampak perubahan group membership untuk memperjelas praktik administrasi Linux.

**Status:** Theory completed. Hands-on Lab belum dimulai.
