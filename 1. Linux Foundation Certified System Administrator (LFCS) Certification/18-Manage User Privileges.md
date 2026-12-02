
# Theory: Manage User Privileges

> **Course:** Linux Foundation Certified System Administrator (LFCS)
>
> **Category:** Linux User and Access Management
>
> **Level:** Beginner
>
> **Topic:** Manage User Privileges
>
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground
>
> **Tools:** Linux, sudo, visudo, sudoers
>
> **Learning Duration:** 45–60 minutes
>
> **Status:** Not Started

---

## 1. Learning Overview

Pada materi ini, kita akan mempelajari cara mengelola hak akses user pada sistem Linux menggunakan `sudo` dan group membership.

Dalam Linux, tidak semua user memiliki izin untuk melakukan perubahan terhadap sistem. Operasi penting seperti mengelola konfigurasi sistem, menginstal package, dan mengubah konfigurasi administrator memerlukan hak akses khusus.

Kita akan mempelajari bagaimana `sudo` memberikan hak akses administratif sementara, bagaimana group digunakan untuk mengelola privilege, serta bagaimana administrator dapat mengatur kebijakan akses secara lebih spesifik melalui file `/etc/sudoers`.

Materi ini juga membahas penggunaan `visudo`, pembatasan command, Run As User, Run As Group, dan konfigurasi sudo tanpa password.

## 2. Learning Objectives

Setelah menyelesaikan materi ini, diharapkan mampu:

1. Memahami fungsi dan cara kerja sudo.
2. Memeriksa group membership user.
3. Memberikan sudo privileges melalui sudo group.
4. Menghapus sudo privileges dari user.
5. Memahami fungsi file `/etc/sudoers`.
6. Menggunakan `visudo` untuk mengedit sudoers.
7. Memahami struktur konfigurasi sudoers.
8. Memberikan privilege kepada user dan group.
9. Membatasi command yang dapat dijalankan user.
10. Mengatur Run As User dan Run As Group.
11. Memahami sudo password prompt.
12. Mengonfigurasi NOPASSWD.

---

## 3. Understanding sudo

### 3.1 What is sudo?

`sudo` merupakan command Linux yang digunakan untuk menjalankan command dengan hak akses administratif sesuai kebijakan yang telah ditentukan.

Dalam Linux, root merupakan superuser yang memiliki hak akses untuk melakukan perubahan pada bagian penting sistem operasi.

User biasa tidak secara otomatis memiliki izin tersebut.

Dengan menggunakan `sudo`, user yang memiliki izin dapat menjalankan command tertentu dengan privilege yang lebih tinggi.

Contoh:

```bash
sudo apt update
```

```bash
sudo systemctl restart nginx
```

```bash
sudo useradd trinity
```

Pada contoh tersebut, command dijalankan menggunakan privilege yang diberikan oleh konfigurasi sudo.

### 3.2 Why Do We Need sudo?

Penggunaan sudo memungkinkan administrator memberikan hak akses administratif tanpa harus memberikan password root kepada setiap user.

Contohnya:

- Administrator dapat mengelola sistem.
- Developer dapat diberikan akses untuk menjalankan command tertentu.
- User biasa tetap menggunakan akun masing-masing.
- Hak akses dapat dikontrol melalui kebijakan sudoers.

Dengan demikian, administrator dapat mengelola akses sistem secara lebih terstruktur.

---

## 4. Understanding Sudo Group

### 4.1 What is Sudo Group?

Sudo group merupakan group yang digunakan untuk memberikan hak akses sudo kepada anggotanya berdasarkan konfigurasi sudoers.

Pada Ubuntu, user yang menjadi anggota group `sudo` biasanya dapat menjalankan command administratif.

### 4.2 Check Group Membership

Untuk melihat group yang dimiliki user saat ini:

```bash
groups
```

Contoh output:

```text
aaron family sudo
```

Penjelasan:

- `aaron`: primary group user.
- `family`: supplementary group.
- `sudo`: group yang memberikan hak akses administratif berdasarkan kebijakan sistem.

### 4.3 Add User to Sudo Group

Untuk memberikan sudo privileges kepada user Trinity:

```bash
sudo gpasswd -a trinity sudo
```

Penjelasan:

| Component | Description |
|---|---|
| `gpasswd` | Mengelola group |
| `-a` | Menambahkan anggota |
| `trinity` | Username |
| `sudo` | Group tujuan |

Setelah ditambahkan ke group sudo, Trinity dapat menggunakan sudo sesuai aturan yang berlaku.

### 4.4 Remove User from Sudo Group

Untuk menghapus Trinity dari group sudo:

```bash
sudo gpasswd -d trinity sudo
```

Penjelasan:

- `gpasswd`: command untuk mengelola group.
- `-d`: menghapus anggota.
- `trinity`: user yang akan dihapus.
- `sudo`: group yang ditinggalkan.

**Important:** Perubahan group membership dapat memerlukan login session baru agar terlihat pada session user.

---

## 5. Understanding sudoers

### 5.1 What is sudoers?

`sudoers` merupakan konfigurasi yang menentukan siapa yang boleh menggunakan sudo dan command apa saja yang boleh dijalankan.

File konfigurasi utama berada di:

```text
/etc/sudoers
```

Melalui file ini, administrator dapat mengatur:

- User yang memperoleh sudo privileges.
- Group yang memperoleh sudo privileges.
- Host tempat aturan berlaku.
- User target untuk menjalankan command.
- Group target untuk menjalankan command.
- Daftar command yang diperbolehkan.

### 5.2 Why Use visudo?

Untuk mengubah konfigurasi sudoers, gunakan utility:

```bash
sudo visudo
```

Jangan mengedit `/etc/sudoers` secara langsung menggunakan editor biasa.

`visudo` digunakan karena dapat memeriksa syntax konfigurasi sebelum perubahan disimpan.

Hal ini membantu mencegah kesalahan konfigurasi yang dapat menyebabkan administrator kehilangan akses sudo.

### 5.3 Remove Trinity from Sudo Group

Sebelum membuat kebijakan sudo khusus untuk Trinity, dokumentasi KodeKloud menunjukkan penghapusan Trinity dari group sudo:

```bash
sudo gpasswd -d trinity sudo
```

Kemudian buka konfigurasi sudoers:

```bash
sudo visudo
```

Tujuannya adalah agar Trinity tidak lagi memperoleh akses administratif penuh melalui group sudo dan dapat diberikan kebijakan yang lebih spesifik.

---

## 6. Understanding sudoers Syntax

### 6.1 General Syntax

Format umum konfigurasi sudoers:

```text
user_or_group host=(run_as_user:run_as_group) command_list
```

Terdapat lima bagian konfigurasi:

| Field | Description |
|---|---|
| User or Group | User atau group yang mendapatkan izin |
| Host | Host tempat kebijakan berlaku |
| Run As User | User yang menjadi target eksekusi |
| Run As Group | Group yang menjadi target eksekusi |
| Command List | Daftar command yang boleh dijalankan |

### 6.2 Understanding Each Field

**1. User or Group**

Menentukan siapa yang mendapatkan privilege.

Contoh:

```sudoers
trinity ALL=(ALL) ALL
```

Pada contoh tersebut, kebijakan diberikan kepada user Trinity.

Untuk group, gunakan tanda `%`:

```sudoers
%developers ALL=(ALL) ALL
```

**2. Host**

Menentukan host tempat kebijakan berlaku.

Contoh:

```sudoers
trinity ALL=(ALL) ALL
```

`ALL` berarti aturan berlaku pada semua host.

**3. Run As User**

Menentukan user yang digunakan ketika command dijalankan.

Secara default, sudo menjalankan command sebagai root.

Namun, administrator dapat menentukan user lain sebagai target.

**4. Run As Group**

Menentukan group yang digunakan ketika command dijalankan.

Jika menggunakan `ALL`, kebijakan dapat mengizinkan eksekusi menggunakan group apa pun.

**5. Command List**

Menentukan command yang boleh dijalankan oleh user.

Contoh:

```sudoers
trinity ALL=(ALL) ALL
```

`ALL` terakhir berarti semua command diperbolehkan berdasarkan aturan tersebut.

---

## 7. Grant Sudo Privileges to a Specific User

Administrator dapat memberikan sudo privileges secara langsung kepada user tanpa harus memasukkannya ke group sudo.

Contoh:

```sudoers
trinity ALL=(ALL) ALL
```

Penjelasan:

| Configuration | Meaning |
|---|---|
| `trinity` | User penerima privilege |
| `ALL` | Semua host |
| `(ALL)` | Dapat menjalankan command sebagai user mana pun |
| `ALL` | Semua command |

Dengan konfigurasi tersebut, Trinity dapat menjalankan command menggunakan sudo sebagai user mana pun.

Contoh ini memberikan akses yang sangat luas.

---

## 8. Grant Sudo Privileges to a Group

Selain user individual, sudo privileges dapat diberikan kepada seluruh anggota group.

Contoh:

```sudoers
%developers ALL=(ALL) ALL
```

Penjelasan:

- `%developers`: semua anggota group developers.
- `ALL`: semua host.
- `(ALL)`: dapat menjalankan command sebagai user mana pun.
- `ALL`: semua command.

Perbedaan konfigurasi:

**User-specific policy:**

```sudoers
trinity ALL=(ALL) ALL
```

Hanya berlaku untuk Trinity.

**Group-specific policy:**

```sudoers
%developers ALL=(ALL) ALL
```

Berlaku untuk semua anggota developers.

Pendekatan group memudahkan administrator mengelola privilege beberapa user sekaligus.

---

## 9. Restrict Sudo Commands

### 9.1 Why Restrict Commands?

Tidak semua user membutuhkan akses untuk menjalankan seluruh command administratif.

Administrator dapat membatasi command yang boleh dijalankan melalui sudoers.

Contohnya, Trinity hanya diperbolehkan menggunakan `ls` dan `stat`.

### 9.2 Configure Restricted Commands

Contoh konfigurasi:

```sudoers
trinity ALL=(ALL) /bin/ls, /usr/bin/stat
```

Artinya Trinity hanya diperbolehkan menjalankan command yang terdaftar dalam kebijakan tersebut.

### 9.3 Execute Command as Trinity

Contoh:

```bash
sudo -u trinity ls /home/trinity
```

Penjelasan:

| Component | Function |
|---|---|
| `sudo` | Menjalankan command sesuai kebijakan |
| `-u` | Menentukan user target |
| `trinity` | User target |
| `ls` | Command yang dijalankan |

### 9.4 Unauthorized Command

Jika Trinity mencoba menjalankan command yang tidak diizinkan:

```bash
sudo echo "Test passed?"
```

Sistem dapat menampilkan pesan:

```text
Sorry, user trinity is not allowed to execute
'/bin/echo Test passed?' as root on kodekloud.
```

Artinya command tersebut tidak diizinkan oleh kebijakan sudoers.

---

## 10. Run As User

Secara default, sudo menjalankan command sebagai root.

Namun, administrator dapat menentukan user lain sebagai target eksekusi menggunakan opsi `-u`.

Contoh:

```bash
sudo -u trinity ls /home/trinity
```

Command tersebut menjalankan `ls` sebagai Trinity.

Contoh lainnya:

```bash
sudo -u jane whoami
```

Output:

```text
jane
```

### 10.1 Restrict Run As User

Administrator dapat menentukan user tertentu yang boleh menjadi target eksekusi.

Contoh:

```sudoers
trinity ALL=(aaron,jane) ALL
```

Artinya Trinity hanya dapat menjalankan command sebagai Aaron atau Jane berdasarkan aturan tersebut.

Trinity tidak otomatis memperoleh izin menjalankan command sebagai root.

Jika ingin menentukan beberapa user, nama user dipisahkan menggunakan koma.

---

## 11. Run As Group

Run As Group merupakan bagian konfigurasi sudoers yang menentukan group target ketika command dijalankan.

Contoh:

```sudoers
%sudo ALL=(ALL:ALL) ALL
```

Penjelasan:

- `ALL` pertama di dalam tanda kurung: user target.
- `ALL` kedua: group target.

Jika group target ditentukan secara spesifik, user hanya dapat menjalankan command menggunakan group yang diizinkan.

Pada materi KodeKloud, bagian Run As Group bersifat opsional.

Contoh:

```sudoers
trinity ALL=(ALL) ALL
```

Konfigurasi tersebut juga merupakan bentuk yang valid tanpa menuliskan Run As Group secara eksplisit.

---

## 12. Sudo Password Prompt

### 12.1 Default Sudo Password Behavior

Secara default, sudo meminta password user saat pertama kali menjalankan command sudo dalam suatu session.

Contoh:

```bash
sudo apt update
```

Sistem akan meminta password dari user yang sedang login.

Password yang diminta bukan otomatis password root.

### 12.2 NOPASSWD Configuration

Sudoers menyediakan opsi `NOPASSWD` untuk menonaktifkan password prompt pada kebijakan tertentu.

Contoh:

```sudoers
trinity ALL=(ALL) NOPASSWD: ALL
```

Artinya Trinity dapat menjalankan semua command yang diizinkan oleh aturan tersebut tanpa memasukkan password.

### 12.3 Security Consideration

Konfigurasi `NOPASSWD: ALL` memberikan akses yang sangat luas.

Dalam lingkungan production, administrator harus mempertimbangkan risiko keamanan sebelum memberikan akses tersebut.

Gunakan hak akses minimum sesuai kebutuhan user.

---

## 13. Backup and Validate sudoers

Sebelum mengubah konfigurasi sudoers, dokumentasi KodeKloud menyarankan membuat backup.

### 13.1 Backup Configuration

```bash
sudo cp -a /etc/sudoers /etc/sudoers.backup
```

### 13.2 Edit Using visudo

```bash
sudo visudo
```

### 13.3 Validate Configuration

Untuk memeriksa syntax sudoers:

```bash
sudo visudo -c
```

Contoh output:

```text
/etc/sudoers: parsed OK
```

Validasi syntax penting dilakukan agar kesalahan konfigurasi tidak mengganggu akses administratif.

---

## 14. Command Reference

| Command | Function |
|---|---|
| `sudo command` | Menjalankan command dengan sudo |
| `groups` | Melihat group membership |
| `id username` | Melihat UID, GID, dan group |
| `sudo gpasswd -a user sudo` | Menambahkan user ke sudo group |
| `sudo gpasswd -d user sudo` | Menghapus user dari sudo group |
| `sudo visudo` | Mengedit sudoers dengan pemeriksaan syntax |
| `sudo visudo -c` | Memeriksa konfigurasi sudoers |
| `sudo -u user command` | Menjalankan command sebagai user lain |
| `sudo -l` | Melihat sudo privileges user saat ini |

---

## 15. Troubleshooting

### Problem 1 - User Cannot Execute sudo

Periksa group membership:

```bash
groups username
```

Periksa izin sudo:

```bash
sudo -l -U username
```

Pastikan user termasuk dalam group atau memiliki aturan sudoers yang sesuai.

### Problem 2 - sudoers Syntax Error

Gunakan:

```bash
sudo visudo -c
```

Periksa baris konfigurasi yang bermasalah.

Jangan mengubah file sudoers secara langsung menggunakan editor biasa.

### Problem 3 - User Is Not Allowed to Execute Command

Periksa kebijakan sudo user:

```bash
sudo -l -U trinity
```

Pastikan command yang ingin dijalankan tercantum dalam kebijakan sudoers.

### Problem 4 - Group Membership Has Not Changed

Periksa:

```bash
id trinity
```

Jika session lama masih digunakan, lakukan login ulang agar group membership terbaru diterapkan pada session.

---

## 16. Real-World Production Relevance

Pengelolaan sudo privileges merupakan bagian penting dari Linux System Administration, DevOps, dan Cloud Infrastructure.

Contoh penerapan:

| Role | Access Management |
|---|---|
| Linux Administrator | Akses administratif sesuai tanggung jawab |
| Developer | Akses terbatas untuk kebutuhan development |
| Deployment User | Hanya command deployment yang diperlukan |
| Operations Team | Hak akses dikelola melalui group |
| Production Server | Menghindari pemberian akses root secara luas |

### Principle of Least Privilege

Setiap user sebaiknya hanya mendapatkan permission minimum yang dibutuhkan untuk menjalankan pekerjaannya.

Prinsip ini membantu mengurangi risiko kesalahan konfigurasi dan penyalahgunaan hak akses.

---

## 17. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman materi.

1. Apa fungsi utama `sudo` pada Linux?
2. Mengapa user biasa tidak dapat langsung mengubah konfigurasi sistem?
3. Bagaimana cara memeriksa group membership?
4. Bagaimana cara menambahkan user ke sudo group?
5. Bagaimana cara menghapus user dari sudo group?
6. Apa fungsi file `/etc/sudoers`?
7. Mengapa harus menggunakan `visudo`?
8. Apa arti `%` pada konfigurasi sudoers?
9. Apa fungsi field Host?
10. Apa fungsi Run As User?
11. Apa fungsi Run As Group?
12. Bagaimana cara membatasi command yang boleh dijalankan user?
13. Apa fungsi opsi `-u` pada sudo?
14. Apa fungsi `NOPASSWD`?
15. Apa risiko memberikan `NOPASSWD: ALL` kepada user?

---

## 18. Learning Completion Checklist

- [ ] Memahami sudo.
- [ ] Memahami sudo group.
- [ ] Memahami group membership.
- [ ] Memahami sudoers.
- [ ] Memahami penggunaan visudo.
- [ ] Memahami sudoers syntax.
- [ ] Memahami user-specific policy.
- [ ] Memahami group-specific policy.
- [ ] Memahami command restriction.
- [ ] Memahami Run As User.
- [ ] Memahami Run As Group.
- [ ] Memahami password prompt.
- [ ] Memahami NOPASSWD.
- [ ] Memahami validasi sudoers.
- [ ] Menyelesaikan knowledge check.

---

## 19. Learning Status

**Topic:** Manage User Privileges

**Status:** Theory - Not Started

**Next Step:** Study the theory and complete the knowledge check.

Setelah selesai mempelajari materi ini, lanjutkan dengan hands-on lab untuk mempraktikkan pengelolaan sudo privileges pada Linux server.
