# Lab: Create and Manage Hard Links

> Praktik Linux Filesystem Management untuk membuat, memverifikasi, mengelola, dan menghapus hard links menggunakan Linux command line.

## Lab Information

| Item | Description |
|---|---|
| Level | Beginner |
| Category | Linux Administration |
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Topic | Linux Filesystem Management |
| Lesson | Create and Manage Hard Links |
| Environment | KodeKloud Linux Playground / Ubuntu Linux |
| Estimated Duration | 45–60 Minutes |
| Difficulty | Beginner – Intermediate |

---

## 1. Lab Objectives

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Membuat file dan directory pada Linux.
- Memeriksa inode number menggunakan `stat` dan `ls -li`.
- Membuat hard link menggunakan command `ln`.
- Membuktikan bahwa dua file menggunakan inode yang sama.
- Memahami hubungan antara inode dan link count.
- Membuktikan bahwa perubahan isi file melalui satu hard link terlihat melalui hard link lainnya.
- Mengelola file permissions pada hard links.
- Memahami efek penghapusan hard link.
- Menguji keterbatasan hard links pada directory dan filesystem berbeda.

## 2. Lab Scenario

### Real-World Scenario: Shared File Management

Sebuah perusahaan memiliki dua user Linux, yaitu Aaron dan Jane.

Aaron menyimpan file gambar perusahaan pada directory:

`/tmp/hardlink-lab/aaron/pictures/family_dog.jpg`

Jane membutuhkan akses ke file yang sama melalui directory miliknya:

`/tmp/hardlink-lab/jane/pictures/family_dog.jpg`

Sebagai Linux System Administrator, kamu diminta menyediakan akses ke file tersebut tanpa membuat duplikasi data.

Kamu harus memastikan bahwa:

1. Kedua path menggunakan inode yang sama.
2. File hanya memiliki satu salinan data.
3. Perubahan file dapat diakses melalui kedua path.
4. Penghapusan satu hard link tidak menghilangkan data.
5. File permissions berlaku konsisten pada seluruh hard links.
6. Batasan hard links dapat dibuktikan melalui negative testing.

## 3. Architecture

```mermaid
flowchart TD
    A["Aaron Directory"] --> B["family_dog.jpg"]
    C["Jane Directory"] --> D["family_dog.jpg"]
    B --> E["Same Inode"]
    D --> E
    E --> F["Shared Data Blocks"]
```

### Expected Architecture

- Aaron mempunyai original file.
- Jane mempunyai hard link ke file yang sama.
- Kedua filename mengarah ke inode yang sama.
- Link count menunjukkan jumlah directory entries yang merujuk inode tersebut.

## 4. Prerequisites

Sebelum memulai lab, pastikan:

- Memiliki akses ke Linux terminal.
- Memiliki basic knowledge tentang Linux commands.
- Filesystem mendukung hard links.
- Memiliki permission untuk membuat file dan directory pada `/tmp`.

### Verify Environment

```bash
whoami
hostname
uname -a
```

Periksa filesystem:

```bash
df -T /tmp
```

Buat working directory untuk lab:

```bash
mkdir -p /tmp/hardlink-lab
```

> **Note:** Semua aktivitas lab menggunakan `/tmp/hardlink-lab` agar tidak mengubah file sistem atau directory home pengguna.

---

# 5. Hands-on Tasks

## Task 1 — Create Lab Directory Structure

### Objective

Membuat directory structure yang akan digunakan untuk mensimulasikan file sharing antara Aaron dan Jane.

### Step 1: Create Aaron Directory

```bash
mkdir -p /tmp/hardlink-lab/aaron/pictures
```

### Step 2: Create Jane Directory

```bash
mkdir -p /tmp/hardlink-lab/jane/pictures
```

### Step 3: Verify Directory Structure

Jika command `tree` tersedia:

```bash
tree /tmp/hardlink-lab
```

Jika belum tersedia, gunakan:

```bash
find /tmp/hardlink-lab -type d
```

### Expected Output

```text
/tmp/hardlink-lab
/tmp/hardlink-lab/aaron
/tmp/hardlink-lab/aaron/pictures
/tmp/hardlink-lab/jane
/tmp/hardlink-lab/jane/pictures
```

### Verification

Pastikan kedua directory tersedia:

```bash
ls -ld /tmp/hardlink-lab/aaron/pictures
ls -ld /tmp/hardlink-lab/jane/pictures
```

### Screenshot Guidance

Ambil screenshot yang memperlihatkan:

- Command pembuatan directory.
- Output `find` atau `tree`.
- Struktur directory Aaron dan Jane.

---

## Task 2 — Create the Original File

### Objective

Membuat file original milik Aaron yang nantinya akan dibagikan menggunakan hard link.

### Step 1: Create the File

```bash
echo "Picture of Milo the dog" > /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

### Step 2: Verify File Content

```bash
cat /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

Expected output:

```text
Picture of Milo the dog
```

### Step 3: Inspect File Metadata

```bash
stat /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

Perhatikan informasi berikut:

```text
File: family_dog.jpg
Size: ...
Inode: ...
Links: 1
Access: (0644/-rw-r--r--)
```

> Nomor inode, timestamps, dan ukuran file mengikuti hasil environment masing-masing.

### Step 4: Inspect Inode Using ls

```bash
ls -li /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

### Expected Result

File original memiliki:

- Satu inode.
- Link count `1`.
- Permission awal `644`.

### Verification

```bash
stat -c 'File: %n | Inode: %i | Links: %h' \
/tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

Expected output (inode number akan berbeda):

```text
File: /tmp/hardlink-lab/aaron/pictures/family_dog.jpg | Inode: 123456 | Links: 1
```

### Screenshot Guidance

Ambil screenshot:

- Command pembuatan file.
- Output `cat`.
- Output `stat` yang memperlihatkan `Inode` dan `Links: 1`.

---

## Task 3 — Create a Hard Link

### Objective

Membuat hard link dari file Aaron ke directory Jane menggunakan command `ln`.

### Step 1: Create the Hard Link

```bash
ln /tmp/hardlink-lab/aaron/pictures/family_dog.jpg \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Step 2: Verify Both Files

```bash
ls -li \
/tmp/hardlink-lab/aaron/pictures/family_dog.jpg \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Expected Output

```text
123456 -rw-r--r-- 2 user user ... /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
123456 -rw-r--r-- 2 user user ... /tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

> Inode number dan ownership akan berbeda sesuai environment. Hal yang harus sama adalah inode number dan link count.

### Step 3: Verify Using stat

```bash
stat -c '%n | Inode: %i | Links: %h' \
/tmp/hardlink-lab/aaron/pictures/family_dog.jpg \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Expected Result

Kedua path menunjukkan:

- Inode number yang sama.
- Link count `2`.

### Verification

```bash
test "$(stat -c %i /tmp/hardlink-lab/aaron/pictures/family_dog.jpg)" = \
"$(stat -c %i /tmp/hardlink-lab/jane/pictures/family_dog.jpg)" \
&& echo "SUCCESS: Both paths share the same inode" \
|| echo "FAILED: Inode numbers are different"
```

Expected output:

```text
SUCCESS: Both paths share the same inode
```

### Screenshot Guidance

Ambil screenshot:

- Command `ln`.
- Output `ls -li`.
- Output `stat` kedua file.
- Hasil verifikasi `SUCCESS`.

---

## Task 4 — Verify Shared File Content

### Objective

Membuktikan bahwa kedua hard links mengakses data yang sama tanpa membuat salinan file baru.

### Step 1: Read File Through Aaron's Path

```bash
cat /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

### Step 2: Modify File Through Jane's Path

```bash
echo "Shared file accessed by Jane" >> \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Step 3: Read File Through Aaron's Path Again

```bash
cat /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

Expected output:

```text
Picture of Milo the dog
Shared file accessed by Jane
```

### Step 4: Verify Through Jane's Path

```bash
cat /tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

Expected output:

```text
Picture of Milo the dog
Shared file accessed by Jane
```

### Step 5: Verify Inode and Link Count

```bash
stat -c '%n | Inode: %i | Links: %h | Size: %s' \
/tmp/hardlink-lab/aaron/pictures/family_dog.jpg \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Expected Result

- Kedua path mempunyai isi yang sama.
- Inode number tetap sama.
- Link count tetap `2`.
- File size bertambah setelah konten ditambahkan.

### Screenshot Guidance

Ambil screenshot:

- Command penambahan konten melalui path Jane.
- Output `cat` melalui path Aaron.
- Output verifikasi inode kedua path.

---

## Task 5 — Manage File Permissions

### Objective

Membuktikan bahwa perubahan file permissions pada satu hard link berlaku pada hard links lainnya.

### Step 1: Inspect Initial Permissions

```bash
ls -li \
/tmp/hardlink-lab/aaron/pictures/family_dog.jpg \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Step 2: Change Permissions Through Aaron's Path

```bash
chmod 660 /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

### Step 3: Verify Both Paths

```bash
ls -li \
/tmp/hardlink-lab/aaron/pictures/family_dog.jpg \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

Expected permission:

```text
-rw-rw----
```

### Step 4: Verify Using stat

```bash
stat -c '%n | Permissions: %a | Inode: %i' \
/tmp/hardlink-lab/aaron/pictures/family_dog.jpg \
/tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Expected Result

Kedua path menunjukkan:

- Permission `660`.
- Inode number yang sama.

### Explanation

File permissions disimpan sebagai metadata inode. Karena kedua hard links mengarah ke inode yang sama, perubahan permission melalui satu path terlihat melalui path lainnya.

> **Note:** Task ini memverifikasi metadata permissions, bukan menguji akses dua user yang berbeda. Untuk menguji shared group access dengan user Aaron dan Jane sungguhan, diperlukan konfigurasi user, group, dan parent directory permissions tambahan.

### Screenshot Guidance

Ambil screenshot output `ls -li` atau `stat` setelah perubahan permission.

---

## Task 6 — Delete One Hard Link

### Objective

Memahami bahwa menghapus salah satu hard link tidak langsung menghapus data file selama masih ada hard link lain.

### Step 1: Remove Aaron's Hard Link

```bash
rm /tmp/hardlink-lab/aaron/pictures/family_dog.jpg
```

### Step 2: Verify Jane's File

```bash
ls -li /tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Step 3: Read the Remaining File

```bash
cat /tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

Expected output:

```text
Picture of Milo the dog
Shared file accessed by Jane
```

### Step 4: Verify Link Count

```bash
stat /tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

Expected result:

```text
Links: 1
```

### Verification

- File Aaron sudah tidak tersedia.
- File Jane masih dapat dibaca.
- Link count berubah dari `2` menjadi `1`.

### Screenshot Guidance

Ambil screenshot:

- Command penghapusan file Aaron.
- File Jane yang masih tersedia.
- Output `stat` dengan `Links: 1`.

---

## Task 7 — Delete the Last Hard Link

### Objective

Memahami kondisi ketika hard link terakhir dihapus dan filesystem dapat membebaskan data file.

### Step 1: Remove Jane's Hard Link

```bash
rm /tmp/hardlink-lab/jane/pictures/family_dog.jpg
```

### Step 2: Verify File Removal

```bash
test -e /tmp/hardlink-lab/jane/pictures/family_dog.jpg \
&& echo "File exists" \
|| echo "File not found"
```

Expected output:

```text
File not found
```

### Step 3: Verify Directory

```bash
ls -la /tmp/hardlink-lab/jane/pictures/
```

### Explanation

Ketika link count menjadi nol dan tidak ada open file descriptor atau referensi lain yang mempertahankan file, filesystem dapat membebaskan inode dan data blocks.

### Verification

- [ ] Hard link Jane sudah dihapus.
- [ ] File tidak lagi tersedia melalui kedua path.
- [ ] Memahami hubungan link count dan file deletion.

### Screenshot Guidance

Ambil screenshot hasil verifikasi `File not found` dan directory yang sudah kosong.

---

## Task 8 — Negative Testing: Hard Link Limitations

### Objective

Menguji dua batasan hard links:

1. Hard link tidak dapat dibuat untuk directory dalam penggunaan normal Linux.
2. Hard link tidak dapat dibuat lintas filesystem.

### Test 1: Attempt to Create a Hard Link to a Directory

Buat directory:

```bash
mkdir -p /tmp/hardlink-lab/test-directory
```

Coba membuat hard link:

```bash
ln /tmp/hardlink-lab/test-directory \
/tmp/hardlink-lab/test-directory-link
```

### Expected Result

Command gagal dan menghasilkan pesan error. Contohnya:

```text
ln: ... hard link not allowed for directory
```

Pesan error dapat berbeda tergantung distribusi Linux.

### Test 2: Check Filesystem

Periksa filesystem `/tmp` dan `/dev/shm`:

```bash
df -T /tmp /dev/shm
```

Pastikan keduanya berada pada filesystem yang berbeda sebelum melanjutkan pengujian.

### Test 3: Create a Test File

```bash
echo "Cross filesystem hard link test" \
> /tmp/hardlink-lab/cross-filesystem.txt
```

### Test 4: Attempt Cross-Filesystem Hard Link

```bash
ln /tmp/hardlink-lab/cross-filesystem.txt \
/dev/shm/cross-filesystem-link.txt
```

### Expected Result

Jika `/tmp` dan `/dev/shm` berada pada filesystem berbeda, command akan gagal dengan pesan seperti:

```text
ln: failed to create hard link: Invalid cross-device link
```

> **Important:** Jangan menganggap `/tmp` dan `/dev/shm` selalu berada pada filesystem berbeda. Periksa hasil `df -T` terlebih dahulu. Jika sama, gunakan dua mount point yang terbukti berbeda filesystem.

### Verification

- [ ] Hard link directory gagal dibuat.
- [ ] Filesystem kedua lokasi sudah diperiksa.
- [ ] Percobaan lintas filesystem menghasilkan error ketika filesystem berbeda.

### Screenshot Guidance

Ambil screenshot:

- Error hard link directory.
- Output `df -T`.
- Error cross-filesystem hard link.

---

# 6. Additional Challenge

Selesaikan tantangan berikut tanpa melihat solusi terlebih dahulu.

### Challenge: Multiple Hard Links

Buat sebuah file bernama `report.txt` dan tiga hard links yang mengarah ke inode yang sama.

Persyaratan:

1. Buat file original.
2. Buat tiga hard links dengan nama berbeda.
3. Verifikasi inode number seluruh file.
4. Verifikasi link count.
5. Ubah permission melalui salah satu hard link.
6. Hapus satu hard link.
7. Periksa kembali link count.

### Expected Result

Jika terdapat satu file original dan tiga hard links:

| Condition | Expected Link Count |
|---|---:|
| Setelah membuat file original | 1 |
| Setelah membuat hard link pertama | 2 |
| Setelah membuat hard link kedua | 3 |
| Setelah membuat hard link ketiga | 4 |
| Setelah menghapus satu hard link | 3 |

Semua path yang masih tersedia harus menunjukkan inode number yang sama.

---

# 7. Cleanup

> [!WARNING]
> Perintah berikut menghapus seluruh directory dan file yang dibuat selama lab. Pastikan hanya directory lab yang dihapus.

### Step 1: Remove Lab Directory

```bash
rm -rf /tmp/hardlink-lab
```

### Step 2: Remove Cross-Filesystem Test File If Created

```bash
rm -f /dev/shm/cross-filesystem-link.txt
```

### Step 3: Verify Cleanup

```bash
test -d /tmp/hardlink-lab \
&& echo "Lab directory still exists" \
|| echo "Cleanup completed"
```

Expected output:

```text
Cleanup completed
```

---

# 8. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `File exists` | Destination filename sudah digunakan | Periksa destination dengan `ls -l` |
| `No such file or directory` | Source atau destination path salah | Periksa menggunakan `ls -ld` |
| `Permission denied` | Tidak memiliki permission pada parent directory | Periksa menggunakan `namei -l` |
| `Invalid cross-device link` | Source dan destination berbeda filesystem | Periksa dengan `df -T` |
| Link count tidak sesuai | Hard link belum berhasil dibuat atau terdapat link lain | Periksa menggunakan `stat` |
| File masih tersedia setelah satu link dihapus | Masih ada hard link lain | Periksa link count |

---

# 9. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa fungsi inode dalam Linux filesystem?
2. Apa perbedaan filename dengan inode number?
3. Mengapa dua hard links dapat mempunyai inode number yang sama?
4. Apa fungsi link count?
5. Apa yang terjadi ketika satu hard link dihapus?
6. Kapan filesystem dapat membebaskan data blocks?
7. Mengapa perubahan permissions melalui satu hard link terlihat pada hard link lainnya?
8. Mengapa hard links tidak dapat dibuat lintas filesystem?
9. Apa perbedaan hard link dan soft link?
10. Dalam situasi apa hard links dapat membantu menghemat storage?

---

# 10. Lab Completion Checklist

- [ ] Membuat directory structure.
- [ ] Membuat original file.
- [ ] Memeriksa metadata menggunakan `stat`.
- [ ] Memeriksa inode menggunakan `ls -li`.
- [ ] Membuat hard link menggunakan `ln`.
- [ ] Memverifikasi inode number yang sama.
- [ ] Memverifikasi link count.
- [ ] Membuktikan shared file content.
- [ ] Mengubah file permissions.
- [ ] Menghapus salah satu hard link.
- [ ] Menghapus hard link terakhir.
- [ ] Melakukan negative testing.
- [ ] Menyelesaikan additional challenge.
- [ ] Melakukan cleanup.

---

# 11. Industry Relevance

Konsep hard links relevan dalam pekerjaan Linux System Administrator, DevOps Engineer, dan Infrastructure Engineer.

Beberapa penerapannya:

### 1. Backup Management

Hard links dapat digunakan dalam pendekatan incremental backup untuk menggunakan kembali file yang tidak berubah.

Contoh:

```bash
rsync --link-dest
```

### 2. Storage Optimization

Hard links memungkinkan beberapa directory entries menggunakan data file yang sama tanpa membuat duplikasi konten.

### 3. Linux Filesystem Administration

Pemahaman inode dan link count membantu administrator melakukan filesystem troubleshooting dan memahami perilaku file deletion.

### 4. Production Troubleshooting

Pemahaman hard links membantu mengidentifikasi mengapa sebuah file masih dapat diakses melalui path lain setelah salah satu nama file dihapus.

---

# 12. References

1. KodeKloud — Linux Foundation Certified System Administrator (LFCS).
2. Lesson — Create and Manage Hard Links.
3. Linux Manual — `man ln`.
4. Linux Manual — `man stat`.
5. Linux Manual — `man inode`.
6. Linux Manual — `man link`.
7. Linux Manual — `man unlink`.

---

**Course:** Linux Foundation Certified System Administrator (LFCS)  
**Module:** Linux Filesystem Management  
**Lesson:** Create and Manage Hard Links  
**Lab Type:** Hands-on Practice