# Lab: Create and Manage Soft Links

> **Level:** Beginner – Intermediate
> **Durasi:** 45–60 menit
> **Environment:** KodeKloud Linux Playground (Ubuntu/Linux)
> **Related Topic:** LFCS — Linux Filesystem Management — Create and Manage Soft Links

## 1. Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Memahami konsep soft link atau symbolic link.
2. Membuat symbolic link menggunakan `ln -s`.
3. Memverifikasi symbolic link menggunakan `ls -l`.
4. Memeriksa target path menggunakan `readlink`.
5. Memahami perbedaan absolute path dan relative path.
6. Mengidentifikasi broken symbolic links.
7. Membuat symbolic link untuk file dan directory.
8. Memahami permission pada symbolic link.
9. Membuat symbolic link menuju target pada filesystem berbeda.
10. Menggunakan symbolic link dalam skenario Linux administration.

## 2. Skenario

Kamu adalah Junior Linux System Administrator yang bertugas mengelola server aplikasi internal perusahaan.

Server memiliki beberapa directory:

1. Directory aplikasi untuk menyimpan configuration files.
2. Directory data untuk menyimpan dokumen perusahaan.
3. Directory shortcuts untuk menyediakan akses alternatif ke file dan directory.

Senior Engineer meminta kamu membuat symbolic links agar administrator dapat mengakses file dan directory melalui lokasi yang lebih mudah.

Selain itu, kamu harus memastikan:

- Symbolic link mengarah ke target yang benar.
- Target dapat diakses melalui symbolic link.
- Absolute path dan relative path bekerja sesuai lokasinya.
- Broken symbolic link dapat diidentifikasi.
- Symbolic link tetap dapat dibuat ketika target berada pada filesystem berbeda.

Semua aktivitas lab dilakukan dalam:

`/tmp/softlink-lab`

## 3. Prasyarat

Pastikan Linux environment sudah tersedia.

Periksa versi Linux:

```bash
uname -a
```

Periksa user:

```bash
whoami
```

Periksa hostname:

```bash
hostname
```

Periksa filesystem:

```bash
df -T /tmp
```

Pastikan kamu mempunyai permission untuk membuat file dan directory pada `/tmp`.

Command yang digunakan:

| Command | Fungsi |
|---|---|
| `ln -s` | Membuat symbolic link |
| `ls -l` | Melihat symbolic link |
| `ls -ld` | Melihat informasi link atau directory |
| `readlink` | Membaca target path |
| `stat` | Melihat metadata file |
| `stat -L` | Melihat metadata target |
| `cat` | Membaca isi file |
| `find` | Mencari file dan directory |
| `test` | Memeriksa kondisi file |
| `rm` | Menghapus file atau symbolic link |
| `df -T` | Memeriksa filesystem |
| `findmnt` | Memeriksa mount point |

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Create Lab Environment"] --> B["Create Original Files"]
    B --> C["Create Absolute Soft Link"]
    C --> D["Verify using ls -l and readlink"]
    D --> E["Create Relative Soft Link"]
    E --> F["Verify Relative Path"]
    F --> G["Test Shared File Access"]
    G --> H["Test Broken Soft Link"]
    H --> I["Create Directory Soft Link"]
    I --> J["Test Cross-Filesystem Soft Link"]
    J --> K["Final Investigation"]
```

### Directory Structure

```text
/tmp/softlink-lab/
├── application/
│   ├── app.conf
│   └── config/
│       └── database.conf
├── data/
│   └── document.txt
├── shortcuts/
└── archive/
```

## 5. Task 1 — Initialize Lab Environment

### Objective

Membuat directory structure dan file awal yang akan digunakan untuk praktik symbolic links.

### Steps

1. Buat working directory:

```bash
mkdir -p /tmp/softlink-lab
```

2. Buat directory aplikasi:

```bash
mkdir -p /tmp/softlink-lab/application/config
```

3. Buat directory shortcuts:

```bash
mkdir -p /tmp/softlink-lab/shortcuts
```

4. Buat directory data:

```bash
mkdir -p /tmp/softlink-lab/data
```

5. Buat directory archive:

```bash
mkdir -p /tmp/softlink-lab/archive
```

6. Buat file konfigurasi aplikasi:

```bash
echo "Application configuration v1" \
> /tmp/softlink-lab/application/app.conf
```

7. Buat file konfigurasi database:

```bash
echo "Database configuration" \
> /tmp/softlink-lab/application/config/database.conf
```

8. Buat file dokumen:

```bash
echo "Company internal document" \
> /tmp/softlink-lab/data/document.txt
```

9. Periksa struktur directory:

```bash
find /tmp/softlink-lab -maxdepth 3 -print
```

### Expected Output

```text
/tmp/softlink-lab
/tmp/softlink-lab/application
/tmp/softlink-lab/application/app.conf
/tmp/softlink-lab/application/config
/tmp/softlink-lab/application/config/database.conf
/tmp/softlink-lab/shortcuts
/tmp/softlink-lab/data
/tmp/softlink-lab/data/document.txt
/tmp/softlink-lab/archive
```

### Verification

Periksa isi file:

```bash
cat /tmp/softlink-lab/application/app.conf
cat /tmp/softlink-lab/application/config/database.conf
cat /tmp/softlink-lab/data/document.txt
```

Expected output:

```text
Application configuration v1
Database configuration
Company internal document
```

### Checkpoint

- [ ] Directory lab berhasil dibuat.
- [ ] Directory application berhasil dibuat.
- [ ] Directory shortcuts berhasil dibuat.
- [ ] Directory data berhasil dibuat.
- [ ] Directory archive berhasil dibuat.
- [ ] File konfigurasi berhasil dibuat.
- [ ] File dokumen berhasil dibuat.

---

## 6. Task 2 — Create and Verify an Absolute Soft Link

### Objective

Membuat symbolic link menggunakan absolute path dan memverifikasi target yang dirujuk.

### Steps

1. Masuk ke directory shortcuts:

```bash
cd /tmp/softlink-lab/shortcuts
```

2. Buat symbolic link menuju file konfigurasi aplikasi:

```bash
ln -s /tmp/softlink-lab/application/app.conf app-shortcut.conf
```

3. Periksa symbolic link:

```bash
ls -l app-shortcut.conf
```

### Expected Output

```text
lrwxrwxrwx ... app-shortcut.conf -> /tmp/softlink-lab/application/app.conf
```

Huruf `l` pada bagian awal menunjukkan bahwa file tersebut merupakan symbolic link.

4. Periksa target path:

```bash
readlink app-shortcut.conf
```

Expected output:

```text
/tmp/softlink-lab/application/app.conf
```

5. Baca isi file melalui symbolic link:

```bash
cat app-shortcut.conf
```

Expected output:

```text
Application configuration v1
```

### Verification

Jalankan:

```bash
test -L app-shortcut.conf \
&& echo "Symbolic link exists" \
|| echo "Symbolic link not found"
```

Periksa target:

```bash
test -e app-shortcut.conf \
&& echo "Target exists" \
|| echo "Target not found"
```

Expected output:

```text
Symbolic link exists
Target exists
```

### Checkpoint

- [ ] Absolute symbolic link berhasil dibuat.
- [ ] Output `ls -l` menunjukkan huruf `l`.
- [ ] Target path berhasil diperiksa menggunakan `readlink`.
- [ ] File dapat dibaca melalui symbolic link.
- [ ] Target berhasil diverifikasi.

---

## 7. Task 3 — Create and Verify a Relative Soft Link

### Objective

Memahami penggunaan relative path ketika membuat symbolic link.

### Steps

1. Pastikan berada pada directory:

```bash
cd /tmp/softlink-lab/shortcuts
```

2. Buat symbolic link menggunakan relative path:

```bash
ln -s ../application/config/database.conf database-shortcut.conf
```

3. Periksa symbolic link:

```bash
ls -l database-shortcut.conf
```

### Expected Output

```text
lrwxrwxrwx ... database-shortcut.conf -> ../application/config/database.conf
```

4. Periksa target path:

```bash
readlink database-shortcut.conf
```

Expected output:

```text
../application/config/database.conf
```

5. Baca isi file:

```bash
cat database-shortcut.conf
```

Expected output:

```text
Database configuration
```

### Verification

```bash
test -e database-shortcut.conf \
&& echo "Relative link works" \
|| echo "Relative link is broken"
```

Expected output:

```text
Relative link works
```

### Analisis

Perhatikan perbedaan target path:

Absolute path:

```text
/tmp/softlink-lab/application/app.conf
```

Relative path:

```text
../application/config/database.conf
```

Relative path diselesaikan berdasarkan directory tempat symbolic link berada.

### Checkpoint

- [ ] Relative symbolic link berhasil dibuat.
- [ ] Target path sesuai.
- [ ] File dapat dibaca melalui symbolic link.
- [ ] Memahami perbedaan absolute dan relative path.

---

## 8. Task 4 — Verify Shared File Access Through Soft Links

### Objective

Membuktikan bahwa perubahan isi target dapat dilihat melalui symbolic link.

### Steps

1. Baca file original:

```bash
cat /tmp/softlink-lab/application/app.conf
```

Expected output:

```text
Application configuration v1
```

2. Tambahkan informasi melalui file original:

```bash
echo "Updated configuration v2" \
>> /tmp/softlink-lab/application/app.conf
```

3. Baca file melalui symbolic link:

```bash
cat /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

Expected output:

```text
Application configuration v1
Updated configuration v2
```

4. Tambahkan informasi melalui symbolic link:

```bash
echo "Updated through symbolic link" \
>> /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

5. Periksa file original:

```bash
cat /tmp/softlink-lab/application/app.conf
```

Expected output:

```text
Application configuration v1
Updated configuration v2
Updated through symbolic link
```

### Verification

Periksa metadata symbolic link:

```bash
stat /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

Periksa metadata target:

```bash
stat -L /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

Perhatikan perbedaan informasi inode.

- `stat` tanpa `-L` menampilkan metadata symbolic link.
- `stat -L` mengikuti symbolic link dan menampilkan metadata target.

### Checkpoint

- [ ] Perubahan file original terlihat melalui symbolic link.
- [ ] Perubahan melalui symbolic link terlihat pada file original.
- [ ] Memahami perbedaan `stat` dan `stat -L`.

---

## 9. Task 5 — Understand Broken Soft Links

### Objective

Menguji kondisi ketika target symbolic link dihapus sehingga link menjadi broken.

### Steps

1. Periksa symbolic link:

```bash
ls -l /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

2. Pastikan target tersedia:

```bash
test -e /tmp/softlink-lab/shortcuts/app-shortcut.conf \
&& echo "Target exists" \
|| echo "Broken link"
```

Expected output:

```text
Target exists
```

3. Hapus file target:

```bash
rm /tmp/softlink-lab/application/app.conf
```

4. Periksa symbolic link:

```bash
ls -l /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

5. Periksa apakah target tersedia:

```bash
test -e /tmp/softlink-lab/shortcuts/app-shortcut.conf \
&& echo "Target exists" \
|| echo "Broken link"
```

Expected output:

```text
Broken link
```

6. Periksa apakah symbolic link itu sendiri masih tersedia:

```bash
test -L /tmp/softlink-lab/shortcuts/app-shortcut.conf \
&& echo "Symbolic link still exists" \
|| echo "Symbolic link not found"
```

Expected output:

```text
Symbolic link still exists
```

7. Periksa target path:

```bash
readlink /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

Expected output:

```text
/tmp/softlink-lab/application/app.conf
```

### Analisis

Perhatikan bahwa:

- Symbolic link masih ada.
- Target file sudah tidak tersedia.
- `test -L` tetap berhasil.
- `test -e` gagal karena target tidak ditemukan.

### Checkpoint

- [ ] Target file berhasil dihapus.
- [ ] Symbolic link masih tersedia.
- [ ] Broken link berhasil diidentifikasi.
- [ ] Memahami perbedaan `test -L` dan `test -e`.

---

## 10. Task 6 — Create a Soft Link for a Directory

### Objective

Membuat symbolic link menuju directory dan mengakses isi directory melalui link tersebut.

### Steps

1. Pastikan directory data tersedia:

```bash
ls -ld /tmp/softlink-lab/data
```

2. Buat symbolic link menuju directory data:

```bash
ln -s /tmp/softlink-lab/data \
/tmp/softlink-lab/shortcuts/data-shortcut
```

3. Periksa symbolic link:

```bash
ls -ld /tmp/softlink-lab/shortcuts/data-shortcut
```

Expected output:

```text
lrwxrwxrwx ... /tmp/softlink-lab/shortcuts/data-shortcut -> /tmp/softlink-lab/data
```

4. Baca isi directory melalui symbolic link:

```bash
ls -l /tmp/softlink-lab/shortcuts/data-shortcut
```

Expected output:

```text
document.txt
```

5. Baca isi file melalui symbolic link directory:

```bash
cat /tmp/softlink-lab/shortcuts/data-shortcut/document.txt
```

Expected output:

```text
Company internal document
```

### Verification

```bash
readlink /tmp/softlink-lab/shortcuts/data-shortcut
```

Expected output:

```text
/tmp/softlink-lab/data
```

### Checkpoint

- [ ] Symbolic link directory berhasil dibuat.
- [ ] Target directory berhasil diverifikasi.
- [ ] Isi directory dapat diakses melalui symbolic link.
- [ ] File di dalam directory dapat dibaca melalui symbolic link.

---

## 11. Task 7 — Understand Soft Link Permissions

### Objective

Memahami bahwa akses melalui symbolic link tetap mengikuti permissions target.

### Steps

1. Buat file protected:

```bash
echo "Protected configuration" \
> /tmp/softlink-lab/application/protected.conf
```

2. Atur permission file:

```bash
chmod 600 /tmp/softlink-lab/application/protected.conf
```

3. Buat symbolic link:

```bash
ln -s /tmp/softlink-lab/application/protected.conf \
/tmp/softlink-lab/shortcuts/protected-shortcut.conf
```

4. Periksa symbolic link:

```bash
ls -l /tmp/softlink-lab/shortcuts/protected-shortcut.conf
```

5. Periksa permission target:

```bash
ls -l /tmp/softlink-lab/application/protected.conf
```

Expected permission target:

```text
-rw-------
```

6. Periksa isi file melalui symbolic link:

```bash
cat /tmp/softlink-lab/shortcuts/protected-shortcut.conf
```

### Verification

Periksa metadata symbolic link:

```bash
stat /tmp/softlink-lab/shortcuts/protected-shortcut.conf
```

Periksa metadata target:

```bash
stat -L /tmp/softlink-lab/shortcuts/protected-shortcut.conf
```

### Analisis

Pada Linux, symbolic link biasanya ditampilkan dengan permission bits `rwxrwxrwx`.

Namun, akses terhadap target tetap ditentukan oleh permissions file tujuan dan hak akses pada parent directories.

**Catatan:** Karena lab ini mungkin dijalankan menggunakan user dengan privileges tinggi, hasil `cat` tidak selalu menghasilkan `Permission denied`. Fokus task ini adalah memeriksa perbedaan metadata symbolic link dan target.

### Checkpoint

- [ ] File protected berhasil dibuat.
- [ ] Permission `600` berhasil diterapkan.
- [ ] Symbolic link berhasil dibuat.
- [ ] Memahami bahwa permissions target menentukan akses.

---

## 12. Task 8 — Negative Test: Cross-Filesystem Soft Link

### Objective

Menguji kemampuan symbolic link untuk mengarah ke target pada filesystem berbeda.

### Steps

1. Periksa filesystem `/tmp` dan `/dev/shm`:

```bash
df -T /tmp /dev/shm
```

2. Periksa mount point:

```bash
findmnt /tmp
findmnt /dev/shm
```

Pastikan kedua lokasi berada pada filesystem atau mount yang berbeda.

3. Buat file target:

```bash
echo "Cross filesystem symbolic link test" \
> /tmp/softlink-lab/cross-filesystem.txt
```

4. Buat symbolic link pada `/dev/shm`:

```bash
ln -s /tmp/softlink-lab/cross-filesystem.txt \
/dev/shm/cross-filesystem-shortcut.txt
```

5. Periksa symbolic link:

```bash
ls -l /dev/shm/cross-filesystem-shortcut.txt
```

6. Baca target melalui symbolic link:

```bash
cat /dev/shm/cross-filesystem-shortcut.txt
```

Expected output:

```text
Cross filesystem symbolic link test
```

### Verification

```bash
readlink /dev/shm/cross-filesystem-shortcut.txt
```

Expected output:

```text
/tmp/softlink-lab/cross-filesystem.txt
```

### Analisis

Soft link dapat dibuat lintas filesystem karena symbolic link menyimpan path menuju target, bukan menunjuk langsung ke inode target.

### Checkpoint

- [ ] Filesystem kedua lokasi berhasil diperiksa.
- [ ] Symbolic link lintas filesystem berhasil dibuat.
- [ ] Target dapat dibaca melalui symbolic link.
- [ ] Memahami perbedaan hard link dan soft link lintas filesystem.

---

## 13. Task 9 — Final Investigation

### Objective

Melakukan investigasi terhadap symbolic links yang telah dibuat selama lab.

### Scenario

Senior Engineer bertanya:

"Apakah seluruh symbolic link aplikasi masih mengarah ke target yang benar? Apakah terdapat broken link? Dan apakah shortcut directory dapat digunakan?"

### Steps

1. Periksa seluruh symbolic links pada lab:

```bash
find /tmp/softlink-lab -type l -ls
```

2. Periksa target absolute link:

```bash
readlink /tmp/softlink-lab/shortcuts/app-shortcut.conf
```

3. Periksa target relative link:

```bash
readlink /tmp/softlink-lab/shortcuts/database-shortcut.conf
```

4. Periksa symbolic link directory:

```bash
ls -ld /tmp/softlink-lab/shortcuts/data-shortcut
```

5. Periksa broken link:

```bash
find /tmp/softlink-lab -xtype l -print
```

6. Periksa symbolic link cross-filesystem:

```bash
ls -l /dev/shm/cross-filesystem-shortcut.txt
```

### Expected Result

- `app-shortcut.conf` merupakan broken link karena target sebelumnya sudah dihapus.
- `database-shortcut.conf` masih mengarah ke database configuration.
- `data-shortcut` masih mengarah ke directory data.
- `cross-filesystem-shortcut.txt` masih mengarah ke target pada `/tmp`.

### Verification

Jawab pertanyaan berikut:

1. Symbolic link mana yang menjadi broken link?
2. Apa target path dari `database-shortcut.conf`?
3. Apakah directory shortcut masih dapat digunakan?
4. Mengapa cross-filesystem symbolic link berhasil dibuat?
5. Apa perbedaan hasil `test -L` dan `test -e` pada broken link?

### Checkpoint

- [ ] Seluruh symbolic links berhasil diidentifikasi.
- [ ] Broken link berhasil ditemukan.
- [ ] Absolute dan relative path berhasil diperiksa.
- [ ] Directory symbolic link berhasil diperiksa.
- [ ] Cross-filesystem symbolic link berhasil diperiksa.

---

## 14. Cheat Sheet Command

```bash
# Membuat symbolic link
ln -s TARGET LINK_NAME

# Membuat symbolic link ke file
ln -s /path/to/file shortcut.txt

# Membuat symbolic link ke directory
ln -s /var/log log-shortcut

# Membuat symbolic link menggunakan relative path
ln -s ../application/app.conf app-shortcut.conf

# Melihat symbolic link
ls -l shortcut.txt

# Melihat symbolic link directory
ls -ld log-shortcut

# Membaca target path
readlink shortcut.txt

# Memeriksa metadata symbolic link
stat shortcut.txt

# Memeriksa metadata target
stat -L shortcut.txt

# Memeriksa symbolic link
test -L shortcut.txt

# Memeriksa keberadaan target
test -e shortcut.txt

# Menemukan symbolic links
find /path -type l -ls

# Menemukan broken symbolic links
find /path -xtype l -print

# Menghapus symbolic link
rm shortcut.txt

# Memeriksa filesystem
df -T /path

# Memeriksa mount point
findmnt /path
```

## 15. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `File exists` | Nama symbolic link sudah digunakan | Periksa menggunakan `ls -l` |
| `No such file or directory` | Target path salah atau tidak tersedia | Periksa menggunakan `readlink` |
| Broken symbolic link | Target dihapus atau dipindahkan | Periksa menggunakan `test -e` |
| Permission denied | Permissions target tidak mengizinkan akses | Periksa menggunakan `stat` dan `ls -l` |
| Link mengarah ke lokasi salah | Relative path tidak sesuai | Periksa target menggunakan `readlink` |
| Directory tidak dapat diakses | Target directory tidak tersedia | Periksa menggunakan `ls -ld` |
| Cross-filesystem link gagal | Path target tidak valid atau destination tidak dapat ditulis | Periksa mount dan permissions |

## 16. Challenge Tambahan

### Scenario: Application Release Management

Sebuah aplikasi memiliki dua release:

```text
/opt/demo-app/
├── releases/
│   ├── v1/
│   │   └── version.txt
│   └── v2/
│       └── version.txt
```

Senior Engineer meminta kamu membuat symbolic link bernama `current` yang mengarah ke release aktif.

### Tugas

1. Buat directory `releases/v1`.
2. Buat directory `releases/v2`.
3. Buat file `version.txt` pada masing-masing release.
4. Buat symbolic link `current` yang mengarah ke `releases/v1`.
5. Verifikasi isi file melalui `current/version.txt`.
6. Ubah symbolic link agar mengarah ke `releases/v2`.
7. Verifikasi bahwa versi aplikasi yang aktif berubah.

<details>
<summary>Hint 1 — Membuat directory dan file</summary>

Gunakan `mkdir -p` dan `echo`.

</details>

<details>
<summary>Hint 2 — Membuat symbolic link</summary>

Gunakan:

```bash
ln -s TARGET LINK_NAME
```

</details>

<details>
<summary>Hint 3 — Mengubah target symbolic link</summary>

Kamu dapat menghapus symbolic link lama dan membuat symbolic link baru.

Perhatikan bahwa `rm` harus diarahkan ke symbolic link, bukan directory target.

</details>

<details>
<summary>Solution — Example Commands</summary>

```bash
mkdir -p /opt/demo-app/releases/v1
mkdir -p /opt/demo-app/releases/v2

echo "Application Version 1" \
> /opt/demo-app/releases/v1/version.txt

echo "Application Version 2" \
> /opt/demo-app/releases/v2/version.txt

ln -s releases/v1 /opt/demo-app/current

cat /opt/demo-app/current/version.txt

rm /opt/demo-app/current

ln -s releases/v2 /opt/demo-app/current

cat /opt/demo-app/current/version.txt
```

Expected output awal:

```text
Application Version 1
```

Expected output setelah perubahan:

```text
Application Version 2
```

</details>

## 17. Cleanup

Jika seluruh praktik selesai, hapus directory lab.

### Step 1: Remove Lab Directory

```bash
rm -rf /tmp/softlink-lab
```

### Step 2: Remove Cross-Filesystem Test Link

```bash
rm -f /dev/shm/cross-filesystem-shortcut.txt
```

### Step 3: Verify Cleanup

```bash
test -d /tmp/softlink-lab \
&& echo "Lab directory still exists" \
|| echo "Cleanup completed"
```

Expected output:

```text
Cleanup completed
```

> [!WARNING]
> Pastikan path yang dihapus benar. Jangan menjalankan `rm -rf` terhadap directory di luar working directory lab.

## 18. Refleksi

Jawab dengan pemahamanmu sendiri:

1. Apa perbedaan hard link dan soft link?
2. Apa fungsi option `-s` pada command `ln`?
3. Apa perbedaan `ls -l` dan `readlink`?
4. Mengapa symbolic link dapat menjadi broken link?
5. Apa perbedaan absolute path dan relative path?
6. Mengapa permissions target menentukan akses melalui symbolic link?
7. Mengapa symbolic link dapat digunakan untuk directory?
8. Mengapa symbolic link dapat dibuat lintas filesystem?
9. Apa perbedaan `test -L` dan `test -e`?
10. Bagaimana symbolic link dapat membantu proses application deployment?

## 19. Checklist Penyelesaian

- [ ] Task 1 — Initialize Lab Environment
- [ ] Task 2 — Create Absolute Soft Link
- [ ] Task 3 — Create Relative Soft Link
- [ ] Task 4 — Verify Shared File Access
- [ ] Task 5 — Understand Broken Soft Links
- [ ] Task 6 — Create a Soft Link for a Directory
- [ ] Task 7 — Understand Soft Link Permissions
- [ ] Task 8 — Cross-Filesystem Soft Link
- [ ] Task 9 — Final Investigation
- [ ] Challenge — Application Release Management
- [ ] Cleanup
- [ ] Refleksi selesai

## 20. Dokumentasi GitHub dan Screenshot

Nama folder yang disarankan:

`Linux-Create-and-Manage-Soft-Links`

Rekomendasi screenshot:

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Lab Environment | Struktur directory dan file |
| 2 | Absolute Soft Link | Command `ln -s` dan output `ls -l` |
| 3 | Relative Soft Link | Target path dari `readlink` |
| 4 | Shared File Access | Perubahan isi file melalui symbolic link |
| 5 | Broken Soft Link | Hasil `test -L` dan `test -e` |
| 6 | Directory Soft Link | Output `ls -ld` dan akses directory |
| 7 | Soft Link Permissions | Output `stat` dan `stat -L` |
| 8 | Cross-Filesystem | Output `df -T` dan symbolic link |
| 9 | Final Investigation | Output `find -type l` dan `find -xtype l` |
| 10 | Additional Challenge | Perubahan active release dari v1 ke v2 |

Pastikan screenshot memperlihatkan command dan output terminal secara jelas.

Jangan menampilkan credential atau informasi sensitif.

## 21. Industry Relevance

Konsep symbolic links digunakan dalam berbagai pekerjaan Linux Administration dan DevOps.

### 1. Application Deployment

Menggunakan symbolic link untuk mengarahkan aplikasi ke release aktif.

### 2. Configuration Management

Menyediakan referensi menuju configuration files yang berada pada lokasi berbeda.

### 3. Log Management

Membuat shortcut menuju directory log untuk mempermudah administrasi.

### 4. Linux Filesystem Management

Memahami symbolic links membantu administrator mengelola file references dan melakukan troubleshooting broken links.

### 5. DevOps Infrastructure

Symbolic links dapat digunakan dalam pengelolaan deployment directory dan release management.

## 22. Referensi

- [KodeKloud — Linux Foundation Certified System Administrator (LFCS)](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs)
- [KodeKloud — Create and Manage Soft Links](https://learn.kodekloud.com/user/courses/linux-foundation-certified-system-administrator-lfcs/module/115b1db7-7970-4cc8-91d4-0ac4892fed9f/lesson/a4c5ddb8-e9dc-41f4-865c-51f49e995f33)
- [Linux Manual — ln](https://man7.org/linux/man-pages/man1/ln.1.html)
- [Linux Manual — readlink](https://man7.org/linux/man-pages/man1/readlink.1.html)
- [Linux Manual — symlink](https://man7.org/linux/man-pages/man7/symlink.7.html)

---

**Course:** Linux Foundation Certified System Administrator (LFCS)  
**Module:** Linux Filesystem Management  
**Lesson:** Create and Manage Soft Links  
**Lab Type:** Hands-on Practice