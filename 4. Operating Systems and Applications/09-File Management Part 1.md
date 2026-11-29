# Lesson 04 — File Management Part 1

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu memahami:

- Pengertian file, folder, dan struktur direktori.
- Perbedaan absolute path dan relative path.
- Cara sistem operasi menghubungkan nama file dengan lokasi data di media penyimpanan.
- Fungsi file system serta karakteristik FAT32, ExFAT, ext4, dan NTFS.
- Konsep journaling dan mounting.
- Pertimbangan dalam memilih file system untuk kebutuhan tertentu.

> **Catatan sumber:** Dokumentasi yang tersedia membahas *File Management Part 1*. Transkrip video yang terlampir justru membahas CPU scheduling, concurrency, dan context switching (materi Resource Management), bukan File Management. Karena itu, README ini disusun berdasarkan dokumentasi File Management dan tidak mencampurkan isi transkrip yang tidak sesuai.

## 2. Dasar-Dasar File, Folder, dan Path

### 2.1 File dan Folder

- **File** adalah kumpulan data digital, misalnya gambar, dokumen, atau executable.
- **Folder/directory** adalah entri dalam struktur direktori sistem operasi yang digunakan untuk mengelompokkan file secara hierarkis.
- Folder bukan wadah fisik pada hard drive. Folder merupakan struktur metadata yang membantu OS mengatur dan menemukan file.

Direktori paling atas disebut **root directory**:

| Sistem Operasi | Contoh root directory |
|---|---|
| Windows | `C:\` |
| macOS / Linux | `/` |

### 2.2 Struktur Direktori

Dari root directory, sistem operasi membentuk hierarki direktori. File dapat berada di dalam beberapa folder bertingkat.

Contoh sederhana:

```text
/
└── Users/
    └── alan/
        └── Pictures/
            └── kody.png
```

### 2.3 Absolute Path dan Relative Path

| Jenis Path | Pengertian | Contoh |
|---|---|---|
| Absolute path | Menunjukkan lokasi lengkap file dari root directory | `/Users/alan/Pictures/kody.png` |
| Relative path | Menunjukkan lokasi file berdasarkan direktori kerja saat ini | `Pictures/kody.png` |

Relative path bergantung pada lokasi direktori kerja saat perintah dijalankan.

### 2.4 Perintah Dasar untuk Menjelajahi File

Contoh perintah macOS/Linux:

```bash
# Berpindah ke direktori Pictures
cd ~/Pictures

# Menampilkan direktori kerja saat ini
pwd

# Menampilkan daftar file dan folder
ls

# Menampilkan detail sebuah file
ls -l kody.png
```

Output `ls -l` dapat menampilkan informasi seperti:

- Permission atau hak akses.
- Jumlah hard link.
- Owner/pemilik.
- Group.
- Ukuran file.
- Waktu modifikasi.
- Nama file.

Contoh:

```text
-rw-------@ 1 alan staff 1210528 Jan 14 15:22 kody.png
```

## 3. Bagaimana OS Menemukan File?

Sistem operasi tidak hanya mengandalkan nama file yang terlihat oleh pengguna. OS menggunakan entri direktori dan metadata untuk menemukan data pada media penyimpanan.

Dokumentasi menjelaskan alur sederhananya:

1. Aplikasi meminta OS membuka sebuah file.
2. OS mencari entri direktori berdasarkan nama dan path.
3. OS menemukan informasi lokasi blok atau *extents* tempat isi file disimpan.
4. OS membaca blok data dari storage ke memory agar dapat digunakan aplikasi.

Contoh sederhana informasi direktori:

| File Name | Path | Type | Size (bytes) | Permissions |
|---|---|---|---:|---|
| `filename.txt` | `/home/user/...` | regular | 4096 | `rw-r--r--` |
| `dir1` | `/home/user/...` | dir | - | `rwxr-xr-x` |
| `script.sh` | `/home/user/...` | regular | 532 | `rwxr-xr--` |

Representasi tabel di atas disederhanakan untuk pembelajaran. Implementasi metadata sebenarnya bergantung pada file system yang digunakan.

## 4. File System

### 4.1 Pengertian File System

**File system** adalah aturan dan mekanisme yang digunakan OS untuk:

- Memberi nama file.
- Mengatur penempatan data pada media penyimpanan.
- Menyimpan dan mengelola metadata seperti owner, permission, dan timestamp.
- Menemukan kembali data ketika file dibuka.

Perangkat penyimpanan yang terhubung secara fisik belum tentu dapat dibaca. OS harus memahami file system yang digunakan perangkat tersebut agar dapat menafsirkan data di dalamnya.

### 4.2 Perbandingan File System

| File System | Penggunaan Umum | Kelebihan | Kekurangan |
|---|---|---|---|
| FAT32 | USB dan SD card yang membutuhkan kompatibilitas luas | Didukung banyak perangkat dan OS | Ukuran maksimum satu file sekitar 4 GB; tidak memiliki journaling atau permission yang kaya |
| ExFAT | Media removable untuk file berukuran besar | Mendukung file lebih dari 4 GB dan kompatibilitas modern yang luas | Tidak menyediakan journaling atau permission yang kaya |
| ext4 | Disk internal Linux dan server | Journaling, performa, dan fitur native Linux | Tidak didukung secara native oleh Windows/macOS tanpa driver atau tools tambahan |
| NTFS | Drive internal Windows | Permission berbasis ACL, encryption, compression, dan journaling | macOS secara default memasangnya dalam mode read-only; dukungan tulis pada OS lain dapat memerlukan driver |

### 4.3 FAT32

FAT32 mengatur penyimpanan dengan membagi media menjadi **clusters**.

- File dapat disimpan dalam beberapa cluster yang tidak berurutan.
- Entri direktori menunjuk ke cluster awal file.
- File Allocation Table (FAT) diikuti untuk menemukan cluster berikutnya.
- FAT32 memiliki batas ukuran satu file sekitar 4 GB.

Contoh rantai cluster:

```text
17 → 23 → 45 → END
```

OS mengikuti rantai tersebut untuk membaca bagian-bagian file.

### 4.4 ExFAT

ExFAT dirancang untuk mengatasi batas ukuran file FAT32 sekaligus tetap cocok untuk media removable lintas platform.

- Cocok untuk file media berukuran besar.
- Mendukung file lebih dari 4 GB.
- Tidak menyediakan fitur metadata yang lebih kaya seperti permission dan journaling sebagaimana file system modern untuk disk internal.

### 4.5 ext4

ext4 merupakan file system yang umum digunakan pada Linux.

- Menggunakan **inode** untuk menyimpan metadata dan pointer menuju data blocks.
- Untuk file besar, inode dapat menggunakan indirect pointers.
- Mendukung journaling untuk mengurangi risiko kerusakan setelah crash.
- Memiliki performa dan fitur yang sesuai untuk penggunaan Linux.

### 4.6 NTFS

NTFS merupakan file system default Windows.

- Menggunakan **Master File Table (MFT)** sebagai indeks terpusat.
- MFT mencatat nama file, metadata, dan pointer lokasi penyimpanan.
- Mendukung permission berbasis ACL, encryption, compression, dan journaling.
- Cocok untuk drive sistem Windows.

## 5. Journaling

**Journaling** adalah mekanisme pencatatan operasi file system yang akan dilakukan ke dalam transaction log.

Ketika terjadi crash atau sistem mati secara tidak normal:

1. File system memeriksa catatan journal.
2. Operasi yang tercatat dapat diputar ulang (*replay*) atau dibatalkan (*rollback*) sesuai mekanismenya.
3. Proses pemulihan membantu mengembalikan konsistensi file system.

Journaling dapat mengurangi kemungkinan kerusakan metadata dan mempercepat proses recovery. Namun, journaling bukan jaminan bahwa semua data file yang sedang ditulis pasti aman dari kehilangan.

## 6. Mounting

**Mounting** adalah proses menghubungkan file system pada sebuah perangkat ke dalam struktur direktori OS agar isinya dapat diakses melalui path biasa.

Contoh mount point:

| Sistem Operasi | Contoh |
|---|---|
| Linux | `/mnt/usb` |
| macOS | `/Volumes/USB` |
| Windows | `D:\` |

Setelah perangkat berhasil di-mount, pengguna dapat menelusuri isinya melalui direktori atau drive tersebut.

Perlu dibedakan:

- **Perangkat terhubung:** media penyimpanan sudah terpasang secara fisik.
- **File system dikenali:** OS memahami format penyimpanannya.
- **Perangkat di-mount:** file system dihubungkan ke struktur direktori agar dapat diakses.

### 6.1 Formatting

Formatting adalah proses menyiapkan media penyimpanan dengan file system tertentu. **Formatting dapat menghapus data yang sudah ada.** Karena itu, backup file penting sebelum melakukan format ulang atau mengganti file system.

## 7. Panduan Memilih File System

| Kebutuhan | Pilihan yang disarankan dalam lesson |
|---|---|
| Memindahkan video 10 GB antara macOS dan Windows | ExFAT |
| Disk server Linux yang membutuhkan journaling dan permission | ext4 |
| Kompatibilitas dengan kamera atau perangkat lama | FAT32 |
| Drive sistem Windows atau penggunaan ACL/encryption | NTFS |

Contoh pertimbangan:

- FAT32 tidak sesuai untuk video 10 GB karena batas ukuran file sekitar 4 GB.
- ExFAT lebih sesuai untuk USB yang digunakan memindahkan file besar antara macOS dan Windows.
- ext4 sesuai untuk disk server Linux.
- NTFS sesuai untuk drive Windows yang memerlukan fitur permission dan encryption.

## 8. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep lesson, bukan tambahan materi yang diklaim berasal dari dokumentasi.

### 8.1 DevOps Engineer

- Memahami path membantu saat menulis script deployment dan konfigurasi aplikasi.
- Memahami permission membantu menganalisis kegagalan akses file oleh proses atau service.
- Memilih file system yang tepat penting ketika menyiapkan disk untuk aplikasi dan artefak build.

### 8.2 Cloud Engineer

- Saat membuat atau mengelola volume penyimpanan VM, engineer perlu memahami file system yang digunakan.
- Proses mounting diperlukan agar volume tambahan dapat diakses oleh sistem operasi.
- Pemilihan file system perlu mempertimbangkan OS, kebutuhan ukuran file, permission, dan recovery.

### 8.3 SRE / System Administrator

- Memahami journaling membantu menjelaskan salah satu mekanisme pemulihan konsistensi file system setelah crash.
- Memahami metadata dan permission membantu troubleshooting masalah akses.
- Memeriksa path, mount point, dan file system merupakan bagian penting ketika menganalisis storage yang tidak dapat diakses.

## 9. Poin yang Wajib Diingat

1. File berisi data digital, sedangkan folder merupakan entri direktori untuk mengorganisasi file.
2. Absolute path menunjukkan lokasi lengkap dari root; relative path bergantung pada direktori kerja.
3. OS menggunakan entri direktori dan metadata untuk menemukan lokasi data file.
4. File system menentukan cara file dinamai, disimpan, dan dikelola.
5. FAT32 memiliki batas ukuran file sekitar 4 GB.
6. ExFAT cocok untuk media removable yang menyimpan file besar.
7. ext4 umum digunakan pada Linux dan mendukung journaling serta inode.
8. NTFS menggunakan MFT dan mendukung fitur seperti ACL, encryption, compression, serta journaling.
9. Journaling membantu pemulihan konsistensi file system setelah crash.
10. Mounting menghubungkan file system perangkat ke struktur direktori OS.
11. Formatting dapat menghapus data, sehingga backup harus dilakukan terlebih dahulu.

## 10. Knowledge Check

Coba jawab pertanyaan berikut tanpa melihat kunci jawaban.

1. Apa perbedaan file dan folder menurut dokumentasi lesson?
2. Apa perbedaan absolute path dan relative path?
3. Informasi apa saja yang dapat ditampilkan oleh perintah `ls -l`?
4. Bagaimana OS menemukan data ketika sebuah aplikasi meminta file dibuka?
5. Mengapa OS harus memahami file system pada sebuah perangkat?
6. Apa batas ukuran satu file pada FAT32?
7. File system apa yang disarankan untuk memindahkan video 10 GB antara macOS dan Windows?
8. Apa fungsi inode pada ext4?
9. Apa fungsi Master File Table (MFT) pada NTFS?
10. Apa tujuan journaling?
11. Apa yang dimaksud dengan mounting?
12. Mengapa data penting harus di-backup sebelum formatting?

## 11. Kunci Jawaban

1. File adalah kumpulan data digital; folder adalah entri direktori yang mengelompokkan file dalam struktur hierarkis.
2. Absolute path menunjukkan lokasi lengkap dari root directory, sedangkan relative path menunjukkan lokasi berdasarkan direktori kerja saat ini.
3. Permission, owner, group, ukuran file, timestamp, dan nama file.
4. OS mencari entri direktori, menemukan lokasi blok atau extents, lalu membaca data dari storage ke memory.
5. Karena file system menentukan cara OS menafsirkan dan mengelola data pada perangkat.
6. Sekitar 4 GB per file.
7. ExFAT.
8. Inode menyimpan metadata dan pointer menuju data blocks file.
9. MFT merupakan indeks terpusat yang mencatat nama file, metadata, dan pointer lokasi penyimpanan.
10. Mencatat operasi file system agar konsistensi dapat dipulihkan setelah crash melalui replay atau rollback.
11. Proses menghubungkan file system perangkat ke struktur direktori OS agar isinya dapat diakses melalui path.
12. Karena formatting dapat menghapus data yang sudah tersimpan.

## 12. Referensi

- KodeKloud — Operating Systems and Applications: **File Management Part 1**.
- Dokumentasi lesson yang diberikan pada materi pembelajaran.

---

**Selesai — Lesson 04: File Management Part 1.**
