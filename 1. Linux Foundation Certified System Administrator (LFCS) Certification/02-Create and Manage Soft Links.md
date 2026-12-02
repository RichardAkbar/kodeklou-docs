# Create and Manage Soft Links

> **Level:** Beginner
> **Kategori:** Linux Administration
> **Course:** Linux Foundation Certified System Administrator (LFCS)
> **Topik:** Linux Filesystem Management
> **Materi:** Create and Manage Soft Links
> **Sumber:** KodeKloud

---

## TL;DR

- Soft link atau symbolic link adalah file khusus yang menyimpan path menuju file atau directory lain.
- Soft link bekerja seperti shortcut pada Windows.
- Command `ln -s TARGET LINK_NAME` digunakan untuk membuat soft link.
- Soft link mempunyai inode sendiri dan tidak menggunakan inode yang sama dengan target.
- Command `ls -l` digunakan untuk melihat symbolic link dan target path.
- Command `readlink` digunakan untuk mengetahui path tujuan soft link.
- Permissions pada target menentukan akses terhadap file melalui soft link.
- Soft link dapat menggunakan absolute path maupun relative path.
- Jika target dihapus atau dipindahkan, soft link dapat menjadi broken link.
- Soft link dapat dibuat untuk file, directory, dan target pada filesystem berbeda.

## Prasyarat

Sebelum mempelajari soft links, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Linux Filesystem | Sistem yang mengatur penyimpanan file dan directory |
| File | Objek yang menyimpan data |
| Directory | Tempat menyimpan dan mengorganisasi file |
| Inode | Struktur data yang menyimpan metadata file |
| Hard Link | Nama tambahan yang menunjuk inode yang sama |
| File Permissions | Hak akses terhadap file dan directory |
| Absolute Path | Path lengkap yang dimulai dari root directory |
| Relative Path | Path yang dihitung relatif terhadap lokasi tertentu |
| Linux Command Line | Interface untuk menjalankan command Linux |

## Konsep Inti

### 1. Apa Itu Soft Link?

Soft link atau symbolic link adalah file khusus yang menyimpan path menuju file atau directory lain.

Soft link bekerja seperti shortcut pada Windows.

Contoh:

Sebuah aplikasi Windows tersimpan pada:

```text
C:\Program Files\MyCoolApp\application.exe
```

Namun, pengguna dapat membuat shortcut di desktop yang mengarah ke executable tersebut.

Ketika shortcut dibuka, sistem mengarahkan pengguna ke lokasi aplikasi sebenarnya.

Konsep yang sama diterapkan pada Linux menggunakan symbolic link.

Contoh skenario:

- Aaron memiliki file `family_dog.jpg`.
- File tersebut tersimpan di `/home/aaron/Pictures/`.
- Aaron ingin membuat shortcut menuju file tersebut.
- Administrator dapat membuat soft link menggunakan command `ln -s`.

### 2. Cara Kerja Soft Link

Berbeda dengan hard link yang menunjuk inode yang sama, soft link menyimpan path menuju target.

Struktur hubungan:

```text
Soft Link
    |
    v
Target Path
    |
    v
Target File or Directory
    |
    v
Target Inode
    |
    v
Data Blocks
```

Penjelasan:

1. Soft link merupakan file khusus yang memiliki inode sendiri.
2. Soft link menyimpan path menuju target.
3. Ketika soft link diakses, Linux menggunakan path tersebut untuk menemukan target.
4. Akses terhadap data ditentukan oleh keberadaan target dan permissions yang berlaku.

### 3. Membuat Soft Link

Untuk membuat soft link, Linux menggunakan command `ln` dengan option `-s`.

Syntax:

```bash
ln -s TARGET LINK_NAME
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| `ln` | Command untuk membuat link |
| `-s` | Option untuk membuat symbolic link |
| `TARGET` | Path file atau directory yang akan dirujuk |
| `LINK_NAME` | Nama dan lokasi soft link yang dibuat |

Contoh:

```bash
ln -s /home/aaron/Pictures/family_dog.jpg family_dog_shortcut.jpg
```

Command tersebut membuat soft link bernama `family_dog_shortcut.jpg` yang mengarah ke file `family_dog.jpg`.

### 4. Memverifikasi Soft Link

Gunakan command:

```bash
ls -l
```

Contoh output:

```text
lrwxrwxrwx 1 aaron aaron family_dog_shortcut.jpg -> /home/aaron/Pictures/family_dog.jpg
```

Informasi penting:

| Bagian | Penjelasan |
|---|---|
| `l` | Menunjukkan bahwa file merupakan symbolic link |
| `rwxrwxrwx` | Permission bits yang ditampilkan pada symbolic link |
| `family_dog_shortcut.jpg` | Nama symbolic link |
| `->` | Menunjukkan arah tujuan link |
| `/home/aaron/Pictures/family_dog.jpg` | Target path |

Huruf `l` pada awal output `ls -l` membedakan symbolic link dari file regular.

### 5. Menggunakan readlink

Ketika target path terlalu panjang, output `ls -l` mungkin tidak menampilkan seluruh path dengan jelas.

Gunakan command:

```bash
readlink family_dog_shortcut.jpg
```

Contoh output:

```text
/home/aaron/Pictures/family_dog.jpg
```

Fungsi `readlink`:

- Menampilkan target path symbolic link.
- Memeriksa lokasi tujuan soft link.
- Membantu troubleshooting ketika link mengarah ke lokasi yang salah.

Perbedaan command:

| Command | Fungsi |
|---|---|
| `ls -l` | Menampilkan symbolic link dan target path |
| `readlink` | Menampilkan target path |
| `stat` | Menampilkan metadata file atau symbolic link |

### 6. Mengelola Permissions pada Soft Link

Soft link biasanya ditampilkan dengan permission seperti:

```text
lrwxrwxrwx
```

Meskipun terlihat memiliki permission read, write, dan execute, permission bits pada symbolic link di Linux umumnya tidak digunakan untuk menentukan akses terhadap target.

Akses ditentukan oleh permissions file atau directory tujuan.

Contoh:

Sebuah symbolic link mengarah ke file:

```text
/etc/fstab
```

User biasa tidak memiliki permission untuk mengubah file tersebut.

Ketika mencoba menambahkan data melalui symbolic link, operasi dapat ditolak:

```bash
echo "Test" >> fstab_shortcut
```

Contoh error:

```text
bash: fstab_shortcut: Permission denied
```

Kesimpulan:

- Soft link tidak memberikan permission tambahan.
- Akses tetap mengikuti permissions target.
- User harus memiliki hak akses yang sesuai terhadap file atau directory tujuan.

### 7. Absolute Path dan Relative Path

Saat membuat soft link, terdapat dua jenis path yang dapat digunakan:

1. Absolute Path.
2. Relative Path.

#### A. Absolute Path

Absolute path merupakan path lengkap yang dimulai dari root directory `/`.

Contoh:

```bash
ln -s /home/aaron/Pictures/family_dog.jpg family_dog_shortcut.jpg
```

Target path:

```text
/home/aaron/Pictures/family_dog.jpg
```

Kelebihan:

- Menunjukkan lokasi target secara lengkap.
- Tidak bergantung pada current working directory ketika link dibuat.

Kekurangan:

Jika directory `aaron` berubah nama, target path lama tidak lagi valid.

Akibatnya, soft link dapat menjadi broken link.

#### B. Relative Path

Relative path menggunakan lokasi relatif terhadap directory tempat symbolic link berada.

Contoh struktur:

```text
/home/aaron/
├── Pictures/
│   └── family_dog.jpg
└── family_dog_shortcut.jpg
```

Jika sedang berada di directory:

```text
/home/aaron
```

Buat soft link menggunakan:

```bash
ln -s Pictures/family_dog.jpg family_dog_shortcut.jpg
```

Target path yang disimpan:

```text
Pictures/family_dog.jpg
```

Kelebihan:

- Tidak perlu menuliskan absolute path.
- Dapat lebih fleksibel ketika struktur directory dipindahkan secara bersama-sama.

Catatan penting:

Relative path pada symbolic link dihitung berdasarkan directory tempat symbolic link berada, bukan berdasarkan current working directory pengguna ketika link diakses.

### Perbandingan Absolute Path dan Relative Path

| Aspek | Absolute Path | Relative Path |
|---|---|---|
| Format | Path lengkap | Path relatif |
| Awal path | `/` | Tidak harus `/` |
| Referensi | Root directory | Directory tempat symlink berada |
| Penggunaan | Lokasi target yang jelas | Struktur directory yang saling berkaitan |
| Contoh | `/home/aaron/file.txt` | `Pictures/file.txt` |

### 8. Broken Soft Links

Broken soft link terjadi ketika symbolic link masih tersedia, tetapi target path yang dirujuk tidak dapat ditemukan.

Contoh:

Awalnya target tersedia:

```text
/home/aaron/Pictures/family_dog.jpg
```

Kemudian file target dihapus atau directory `aaron` diubah nama.

Soft link masih ada, tetapi target tidak ditemukan.

Inilah yang disebut broken symbolic link.

#### Cara mengenali broken link

Gunakan:

```bash
ls -l
```

Pada beberapa terminal, broken link ditampilkan dengan warna merah.

Namun, warna tergantung konfigurasi terminal.

Untuk melihat target path:

```bash
readlink family_dog_shortcut.jpg
```

Untuk memeriksa apakah target tersedia:

```bash
test -e family_dog_shortcut.jpg \
&& echo "Target exists" \
|| echo "Broken link"
```

Contoh output jika target tidak tersedia:

```text
Broken link
```

### 9. Soft Links untuk Directory

Berbeda dengan hard links, soft links dapat dibuat untuk directory.

Contoh:

```bash
ln -s /var/log /tmp/log-shortcut
```

Command tersebut membuat symbolic link bernama `log-shortcut` yang mengarah ke directory `/var/log`.

Verifikasi:

```bash
ls -ld /tmp/log-shortcut
```

Contoh output:

```text
lrwxrwxrwx ... /tmp/log-shortcut -> /var/log
```

Directory dapat diakses melalui symbolic link:

```bash
ls /tmp/log-shortcut
```

Hal ini memungkinkan administrator menyediakan shortcut menuju directory yang berada di lokasi berbeda.

### 10. Soft Links Across Different Filesystems

Soft link dapat mengarah ke file atau directory yang berada pada filesystem berbeda.

Contoh:

```text
Filesystem A:
/home/aaron/file.txt

Filesystem B:
/mnt/backup/file.txt
```

Soft link dapat dibuat menggunakan:

```bash
ln -s /mnt/backup/file.txt /home/aaron/backup-file.txt
```

Hal ini dimungkinkan karena soft link menyimpan path menuju target, bukan menunjuk langsung ke inode target seperti hard link.

Pastikan filesystem tujuan sedang mounted dan target path tersedia agar soft link dapat digunakan.

## Diagram

### 1. Struktur Soft Link

```mermaid
flowchart TD
    A["Soft Link"] --> B["Target Path"]
    B --> C["Target File"]
    C --> D["Target Inode"]
    D --> E["Data Blocks"]
```

Soft link menyimpan path menuju target file. Target memiliki inode dan data blocks sendiri.

### 2. Absolute Path

```mermaid
flowchart TD
    A["Soft Link"] --> B["/home/aaron/Pictures/family_dog.jpg"]
    B --> C["Target File"]
```

Absolute path menunjukkan lokasi target secara lengkap dari root directory.

### 3. Relative Path

```mermaid
flowchart TD
    A["/home/aaron/family_dog_shortcut.jpg"] --> B["Pictures/family_dog.jpg"]
    B --> C["Target File"]
```

Relative path diselesaikan berdasarkan directory tempat symbolic link berada.

### 4. Broken Soft Link

```mermaid
flowchart TD
    A["Soft Link"] --> B["Target Path"]
    B --> C{"Target Exists?"}
    C -->|Yes| D["Target Accessible"]
    C -->|No| E["Broken Soft Link"]
```

Broken link terjadi ketika target tidak dapat ditemukan melalui path yang disimpan.

## Cara Kerja / Workflow

### 1. Menentukan Target

Tentukan file atau directory yang akan dijadikan target.

Contoh:

```text
/home/aaron/Pictures/family_dog.jpg
```

### 2. Menentukan Lokasi Soft Link

Tentukan nama dan lokasi symbolic link yang akan dibuat.

Contoh:

```text
/home/aaron/family_dog_shortcut.jpg
```

### 3. Membuat Soft Link

```bash
ln -s /home/aaron/Pictures/family_dog.jpg \
/home/aaron/family_dog_shortcut.jpg
```

### 4. Memverifikasi Soft Link

```bash
ls -l /home/aaron/family_dog_shortcut.jpg
```

### 5. Memeriksa Target Path

```bash
readlink /home/aaron/family_dog_shortcut.jpg
```

### 6. Memastikan Target Tersedia

```bash
test -e /home/aaron/family_dog_shortcut.jpg \
&& echo "Target exists" \
|| echo "Broken link"
```

## Command Cheat Sheet

```bash
# Membuat symbolic link
ln -s TARGET LINK_NAME

# Membuat symbolic link ke file
ln -s /home/aaron/file.txt shortcut.txt

# Membuat symbolic link ke directory
ln -s /var/log log-shortcut

# Membuat symbolic link menggunakan relative path
ln -s Pictures/family_dog.jpg family_dog_shortcut.jpg

# Melihat symbolic link
ls -l shortcut.txt

# Melihat informasi symbolic link itu sendiri
ls -ld shortcut.txt

# Melihat target path
readlink shortcut.txt

# Melihat metadata symbolic link
stat shortcut.txt

# Melihat metadata target
stat -L shortcut.txt

# Memeriksa apakah path merupakan symbolic link
test -L shortcut.txt && echo "Symbolic link exists"

# Memeriksa apakah target tersedia
test -e shortcut.txt && echo "Target exists"

# Menghapus symbolic link
rm shortcut.txt
```

## Penerapan di Production

Soft links banyak digunakan dalam Linux System Administration, DevOps, dan Infrastructure Management.

### 1. Application Deployment

Symbolic link dapat digunakan untuk mengarahkan aplikasi ke release tertentu.

Contoh struktur:

```text
/opt/myapp/
├── releases/
│   ├── v1/
│   └── v2/
└── current -> releases/v2
```

Aplikasi dapat menggunakan path `/opt/myapp/current` tanpa harus mengubah konfigurasi setiap kali versi aplikasi diperbarui.

### 2. Configuration Management

Administrator dapat menggunakan symbolic link untuk menyediakan referensi ke file konfigurasi yang berada di lokasi berbeda.

### 3. Log Management

Symbolic link dapat digunakan untuk menyediakan shortcut menuju directory log.

Contoh:

```bash
ln -s /var/log /opt/application/logs
```

### 4. Web Server Deployment

Symbolic link dapat digunakan untuk mengarahkan document root atau application directory ke release yang aktif, selama konfigurasi web server dan security policy mengizinkannya.

## Perbandingan dengan Alternatif

| Aspek | Hard Link | Soft Link | Copy |
|---|---|---|---|
| Referensi | Inode yang sama | Path target | Salinan data |
| Inode | Sama dengan original | Inode sendiri | Inode baru |
| Data | Data yang sama | Mengakses target | Data diduplikasi |
| Target dihapus | Link lain tetap berfungsi | Dapat menjadi broken link | Copy tetap tersedia |
| Directory | Tidak dalam penggunaan normal | Bisa | Bisa |
| Cross-filesystem | Tidak | Bisa | Bisa |
| Permission | Metadata inode yang sama | Mengikuti target | Metadata sendiri |
| Command | `ln` | `ln -s` | `cp` |

### Perbedaan Utama

- Hard Link: beberapa directory entries menunjuk inode yang sama.
- Soft Link: file khusus yang menyimpan path menuju target.
- Copy: membuat file baru dengan data yang diduplikasi.

## Troubleshooting

| Gejala | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Broken symbolic link | Target dihapus atau dipindahkan | Periksa menggunakan `readlink` |
| Permission denied | Permissions target tidak mengizinkan akses | Periksa menggunakan `ls -l` |
| Target tidak ditemukan | Path salah | Periksa absolute atau relative path |
| Link menunjuk lokasi salah | Relative path tidak sesuai | Periksa menggunakan `readlink` |
| Link tidak dapat digunakan | Filesystem target belum mounted | Periksa menggunakan `findmnt` |
| File sudah ada | Destination link name sudah digunakan | Periksa menggunakan `ls -l` |

## Glossary

| Istilah | Arti |
|---|---|
| Soft Link | Link yang menyimpan path menuju target |
| Symbolic Link | Nama lain untuk soft link |
| Target | File atau directory yang dirujuk |
| Shortcut | Referensi menuju lokasi lain |
| Absolute Path | Path lengkap dari root directory |
| Relative Path | Path relatif terhadap directory tempat symlink berada |
| Broken Link | Symbolic link yang targetnya tidak tersedia |
| Inode | Struktur data metadata file |
| `ln -s` | Command untuk membuat symbolic link |
| `readlink` | Command untuk membaca target path |
| Cross-filesystem | Lokasi yang berada pada filesystem berbeda |

## Yang Saya Pelajari

1. Saya memahami bahwa soft link atau symbolic link merupakan file khusus yang menyimpan path menuju file atau directory lain.
2. Saya mempelajari penggunaan command `ln -s` untuk membuat symbolic link.
3. Saya memahami cara memeriksa symbolic link menggunakan `ls -l` dan `readlink`.
4. Saya memahami bahwa soft link memiliki inode sendiri dan tidak menggunakan inode yang sama dengan target.
5. Saya mempelajari bahwa permissions pada target menentukan akses melalui symbolic link.
6. Saya memahami perbedaan absolute path dan relative path.
7. Saya memahami kondisi broken symbolic link ketika target tidak tersedia.
8. Saya memahami bahwa soft link dapat digunakan untuk file, directory, dan target pada filesystem berbeda.
9. Saya mempelajari penggunaan symbolic link dalam application deployment dan Linux administration.

## Checklist

- [ ] Memahami konsep soft link.
- [ ] Memahami perbedaan hard link dan soft link.
- [ ] Memahami hubungan soft link dengan target path.
- [ ] Memahami penggunaan command `ln -s`.
- [ ] Memeriksa symbolic link menggunakan `ls -l`.
- [ ] Memeriksa target menggunakan `readlink`.
- [ ] Memahami permissions pada symbolic link.
- [ ] Memahami absolute path.
- [ ] Memahami relative path.
- [ ] Memahami broken symbolic link.
- [ ] Memahami symbolic link untuk directory.
- [ ] Memahami symbolic link lintas filesystem.
- [ ] Memahami penerapan soft link dalam production.

## Referensi

1. [KodeKloud - Linux Foundation Certified System Administrator (LFCS)](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs)
2. [KodeKloud - Create and Manage Soft Links](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs/module/115b1db7-7970-4cc8-91d4-0ac4892fed9f/lesson/a4c5ddb8-e9dc-41f4-865c-51f49e995f33)
3. Linux Manual - `man ln`
4. Linux Manual - `man readlink`
5. Linux Manual - `man symlink`

---

**Course:** Linux Foundation Certified System Administrator (LFCS)  
**Module:** Linux Filesystem Management  
**Lesson:** Create and Manage Soft Links