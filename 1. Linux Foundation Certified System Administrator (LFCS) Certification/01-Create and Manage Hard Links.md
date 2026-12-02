
# Create and Manage Hard Links

> **Level:** Beginner  
> **Kategori:** Linux Administration  
> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Topik:** Linux Filesystem Management  
> **Materi:** Create and Manage Hard Links  
> **Sumber:** KodeKloud

---

## TL;DR

- Hard link memungkinkan beberapa nama file menunjuk ke inode yang sama tanpa menggandakan data.
- Inode menyimpan metadata file dan informasi lokasi data blocks.
- Command `ln TARGET LINK_NAME` digunakan untuk membuat hard link.
- Menghapus salah satu hard link tidak menghapus data selama masih ada hard link lain.
- Hard link hanya dapat dibuat dalam filesystem yang sama dan tidak digunakan untuk directory dalam penggunaan normal Linux.

## Prasyarat

Sebelum mempelajari hard links, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Linux Filesystem | Sistem yang mengatur penyimpanan file dan directory |
| File | Objek yang menyimpan data |
| Directory | Tempat menyimpan dan mengorganisasi file |
| Inode | Struktur data yang menyimpan metadata file |
| File Permissions | Hak akses terhadap file |
| Linux Command Line | Interface untuk menjalankan command Linux |

## Konsep Inti

### 1. Apa Itu Hard Link?

Hard link adalah nama file tambahan yang menunjuk ke inode yang sama dengan file asli.

Dengan hard link, satu data file dapat diakses melalui beberapa nama atau lokasi berbeda tanpa membuat duplikasi data.

Contoh skenario:

- Aaron memiliki file `family_dog.jpg`.
- Jane ingin mengakses file yang sama.
- Daripada menyalin file, administrator dapat membuat hard link.
- Kedua pengguna dapat mengakses data melalui nama file masing-masing.

### 2. Memahami Inode

Inode merupakan struktur data dalam Linux filesystem yang menyimpan informasi tentang file.

Informasi yang disimpan antara lain:

- File permissions.
- User ownership.
- Group ownership.
- File size.
- Timestamps.
- Informasi lokasi data blocks.

Filesystem seperti ext4 dan XFS menggunakan inode untuk mengelola informasi file.

### Struktur Hubungan File, Inode, dan Data Blocks

```text
Directory Entry
      |
      v
  Filename
      |
      v
     Inode
      |
      v
  Data Blocks
      |
      v
  File Content
```

Penjelasan:

1. Directory entry menghubungkan nama file dengan inode.
2. Inode menyimpan metadata dan informasi lokasi data blocks.
3. Data blocks menyimpan isi file sebenarnya.

### 3. Inode Number dan Link Count

Setiap file mempunyai inode number dalam filesystem.

Contoh output `stat`:

```text
File: family_dog.jpg
Size: 49
Blocks: 8
IO Block: 4096
Inode: 52946177
Links: 1
Access: (0640/-rw-r-----)
Uid: (1000/aaron)
Gid: (1005/family)
```

Informasi penting:

| Field | Fungsi |
|---|---|
| File | Nama file |
| Size | Ukuran file |
| Inode | Nomor inode |
| Links | Jumlah hard links |
| Access | File permissions |
| Uid | User ID pemilik |
| Gid | Group ID pemilik |

`Links: 1` menunjukkan bahwa inode tersebut memiliki satu hard link.

## Diagram

### 1. Sebelum Membuat Hard Link

```mermaid
flowchart TD
    A["family_dog.jpg"] --> B["Inode 52946177"]
    B --> C["Data Blocks"]
    C --> D["File Content"]
```

File hanya memiliki satu directory entry yang menunjuk ke inode tersebut.

### 2. Setelah Membuat Hard Link

```mermaid
flowchart TD
    A["Aaron/family_dog.jpg"] --> C["Inode 52946177"]
    B["Jane/family_dog.jpg"] --> C
    C --> D["Data Blocks"]
    D --> E["Same File Content"]
```

Kedua nama file menunjuk ke inode yang sama. Data tidak perlu diduplikasi.

### 3. Ketika Salah Satu Hard Link Dihapus

```mermaid
flowchart TD
    A["Aaron/family_dog.jpg"] --> B["Delete Link"]
    C["Jane/family_dog.jpg"] --> D["Inode 52946177"]
    D --> E["Data Blocks"]
```

Menghapus hard link Aaron tidak menghilangkan akses Jane terhadap data.

## Cara Kerja / Alur

### 1. Membuat File

Contoh membuat file:

```bash
echo "Picture of Milo the dog" > family_dog.jpg
```

Command tersebut membuat file dan mengisi konten sederhana.

### 2. Memeriksa Metadata File

```bash
stat family_dog.jpg
```

Periksa informasi inode dan link count.

Contoh:

```text
Inode: 52946177
Links: 1
```

### 3. Membuat Hard Link

Sintaks:

```bash
ln TARGET LINK_NAME
```

Contoh:

```bash
ln /home/aaron/Pictures/family_dog.jpg \
   /home/jane/Pictures/family_dog.jpg
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| `ln` | Command untuk membuat link |
| `TARGET` | File sumber |
| `LINK_NAME` | Nama dan lokasi hard link baru |

### 4. Memverifikasi Hard Link

```bash
stat /home/aaron/Pictures/family_dog.jpg

stat /home/jane/Pictures/family_dog.jpg
```

Contoh output:

```text
Aaron:
Inode: 52946177
Links: 2

Jane:
Inode: 52946177
Links: 2
```

Kedua file mempunyai inode number yang sama.

### 5. Menghapus Hard Link

Menghapus hard link Aaron:

```bash
rm /home/aaron/Pictures/family_dog.jpg
```

Hard link Jane tetap dapat digunakan.

Menghapus hard link Jane:

```bash
rm /home/jane/Pictures/family_dog.jpg
```

Ketika tidak ada hard link atau referensi lain yang mempertahankan file, filesystem dapat membebaskan inode dan data blocks.

> [!IMPORTANT]
> Menghapus satu hard link tidak otomatis menghapus data file. Data dapat dibebaskan ketika jumlah hard link menjadi nol dan tidak ada referensi lain, seperti open file descriptor, yang masih menggunakannya.

## Mengelola File Permissions

Hard links menunjuk inode yang sama. Oleh karena itu, perubahan metadata seperti file permissions akan terlihat melalui semua hard links.

### 1. Mengatur Group

Contoh menggunakan group `family`:

```bash
usermod -a -G family aaron
usermod -a -G family jane
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| `usermod` | Mengubah konfigurasi user |
| `-a` | Menambahkan tanpa menghapus supplementary groups yang sudah ada |
| `-G` | Menentukan supplementary groups |
| `family` | Nama group |
| `aaron`, `jane` | Username |

### 2. Mengatur Permissions

```bash
chmod 660 /home/aaron/Pictures/family_dog.jpg
```

Arti permission `660`:

| Identitas | Permission |
|---|---|
| Owner | Read + Write |
| Group | Read + Write |
| Others | No Permission |

Perubahan permission akan berlaku pada seluruh hard links yang menunjuk inode tersebut.

> [!NOTE]
> Keanggotaan group saja tidak menjamin akses. Pastikan parent directory juga memiliki permissions yang sesuai. User mungkin perlu memulai session baru agar perubahan supplementary groups diterapkan.

## Limitations of Hard Links

Hard links memiliki beberapa keterbatasan.

### 1. Tidak Dapat Digunakan untuk Directory

Hard links tidak dapat dibuat untuk directory dalam penggunaan normal Linux.

### 2. Harus Berada dalam Filesystem yang Sama

Hard links hanya dapat dibuat jika source dan destination berada dalam filesystem yang sama.

Contoh:

```text
Filesystem A:
/home/aaron/file.txt

Filesystem B:
/mnt/backup/file.txt
```

Kedua path berada pada filesystem berbeda sehingga hard link tidak dapat dibuat.

### Memeriksa Filesystem

```bash
df -T /home/aaron/file.txt
df -T /mnt/backup/file.txt
```

Command tersebut menampilkan filesystem type dan mount point.

## Cheat Sheet Command

```bash
# Membuat file
echo "Hello Linux" > file.txt

# Melihat metadata file
stat file.txt

# Membuat hard link
ln file.txt hardlink.txt

# Melihat inode dan link count
stat hardlink.txt

# Melihat inode untuk beberapa file
ls -li file.txt hardlink.txt

# Memeriksa filesystem
df -T file.txt

# Mengubah file permissions
chmod 660 file.txt

# Menghapus hard link
rm hardlink.txt

# Memeriksa group user
id aaron
id jane
```

## Penerapan di Production

Hard links dapat digunakan dalam pengelolaan Linux server, khususnya untuk kebutuhan storage management dan backup.

### 1. Backup Management

Hard links dapat digunakan untuk menghindari duplikasi file yang tidak berubah pada beberapa generasi backup.

Contoh pendekatan:

`rsync --link-dest`

Pendekatan ini memungkinkan file yang tidak berubah menggunakan hard link ke data backup sebelumnya.

### 2. Storage Optimization

Hard links dapat membantu menghemat penggunaan storage karena beberapa directory entry mengakses data yang sama.

### 3. File Management

Administrator dapat menyediakan beberapa nama atau lokasi akses untuk file yang sama tanpa membuat duplikasi konten.

> [!NOTE]
> Penggunaan hard links dalam production harus mempertimbangkan filesystem, permissions, ownership, dan proses backup atau recovery.

## Perbandingan dengan Alternatif

| Aspek | Hard Link | Soft Link | Copy |
|---|---|---|---|
| Inode | Sama | Berbeda | Berbeda |
| Data | Sama | Mengakses target | Disalin |
| Storage tambahan | Minimal | Kecil | Sesuai ukuran file |
| Target dihapus | Link lain tetap berfungsi | Dapat menjadi broken link | Copy tetap tersedia |
| Lintas filesystem | Tidak | Bisa | Bisa |
| Directory | Tidak dalam penggunaan normal | Bisa | Bisa |

### Perbedaan Utama

- Hard Link: menunjuk inode yang sama.
- Soft Link: menyimpan referensi path menuju target.
- Copy: membuat duplikasi data file.

## Troubleshooting

| Gejala | Kemungkinan Penyebab | Solusi |
|---|---|---|
| `File exists` | Nama link tujuan sudah ada | Periksa menggunakan `ls -l` |
| `No such file or directory` | Path tidak ditemukan | Periksa menggunakan `ls -ld` |
| `Permission denied` | Tidak mempunyai permission yang diperlukan | Periksa menggunakan `namei -l` |
| `Invalid cross-device link` | Berbeda filesystem | Periksa menggunakan `df -T` |
| Link count tidak sesuai | Ada hard link tambahan atau telah dihapus | Periksa menggunakan `stat` |

## Glossary

| Istilah | Arti |
|---|---|
| Filesystem | Sistem untuk mengatur penyimpanan file |
| Inode | Struktur data metadata file |
| Inode Number | Identitas inode |
| Directory Entry | Pemetaan nama file ke inode |
| Data Blocks | Tempat penyimpanan isi file |
| Hard Link | Nama tambahan untuk inode yang sama |
| Link Count | Jumlah hard links |
| Metadata | Informasi tentang file |
| `stat` | Command untuk melihat metadata |
| `ln` | Command untuk membuat link |
| `chmod` | Command untuk mengubah permissions |
| `usermod` | Command untuk mengubah konfigurasi user |
| Mount Point | Directory tempat filesystem dipasang |

## Yang Saya Pelajari

1. Saya memahami bahwa inode merupakan bagian penting dari Linux filesystem yang menyimpan metadata dan informasi lokasi data blocks.
2. Saya memahami bahwa hard link memungkinkan beberapa nama file mengakses data yang sama tanpa membuat duplikasi.
3. Saya mempelajari penggunaan command `ln` untuk membuat hard link dan `stat` untuk memeriksa inode.
4. Saya memahami bahwa menghapus salah satu hard link tidak langsung menghapus data selama masih ada referensi lain.
5. Saya memahami keterbatasan hard links, yaitu tidak dapat dibuat lintas filesystem dan tidak digunakan untuk directory dalam penggunaan normal Linux.

## Checklist

- [ ] Memahami konsep Linux filesystem dan inode.
- [ ] Memahami hubungan filename, inode, dan data blocks.
- [ ] Memahami fungsi hard link.
- [ ] Memahami penggunaan command `ln`.
- [ ] Memeriksa inode menggunakan `stat`.
- [ ] Memeriksa inode menggunakan `ls -li`.
- [ ] Memahami link count.
- [ ] Memahami perilaku hard link ketika salah satu link dihapus.
- [ ] Memahami permissions pada hard links.
- [ ] Memahami limitations of hard links.
- [ ] Memahami perbedaan hard link, soft link, dan copy.

## Referensi

1. [KodeKloud - Linux Foundation Certified System Administrator (LFCS)](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs)
2. [KodeKloud - Create and Manage Hard Links](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs/module/115b1db7-7970-4cc8-91d4-0ac4892fed9f/lesson/c07f386a-b03d-48fa-b11b-474d1cfa4cc0)
3. [Linux Foundation - Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)

---

**Course:** Linux Foundation Certified System Administrator (LFCS)  
**Module:** Linux Filesystem Management  
**Lesson:** Create and Manage Hard Links
