
# Understanding Git

> **Level:** Beginner – Intermediate  
> **Category:** Git Fundamentals – Git Internals  
> **Course:** KodeKloud – Git for Beginners  
> **Video:** [Understanding Git](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/a25d9a1e-73bc-4b61-ba23-4fdab8247957)

---

## TL;DR

- Git menggunakan model penyimpanan **Key-Value Store** untuk menyimpan data secara internal.
- Git menggunakan algoritma SHA-1 untuk menghasilkan hash dari object.
- Git memiliki dua kategori command: Porcelain Commands dan Plumbing Commands.
- Git memiliki tiga jenis object utama: Blob, Tree, dan Commit.
- Blob menyimpan konten file, Tree menyimpan struktur direktori, dan Commit menyimpan informasi snapshot serta referensi ke Tree dan parent commit.
- Commit saling terhubung melalui parent commit sehingga Git dapat menyimpan riwayat perubahan project.

## Prasyarat

Sebelum mempelajari internal Git, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat Git menyimpan file dan riwayat perubahan. |
| Commit | Snapshot perubahan project yang disimpan dalam Git. |
| SHA-1 | Algoritma hashing yang digunakan dalam materi untuk menghasilkan identifier object. |
| Hash | Nilai unik yang digunakan sebagai identifier object. |
| Directory | Folder yang berisi file dan subfolder. |
| `.git` | Direktori internal yang dibuat ketika menjalankan `git init`. |

## Konsep Inti

### 1. Git sebagai Key-Value Store

Git menggunakan model penyimpanan **Key-Value Store**.

Artinya, Git menyimpan data menggunakan pasangan:

- **Key:** Identifier berupa hash.
- **Value:** Data atau konten yang disimpan.

Ketika sebuah file dimasukkan ke dalam Git, Git akan menghasilkan hash berdasarkan konten file tersebut.

Hash tersebut digunakan sebagai identifier untuk menemukan object yang tersimpan dalam repository.

Contoh:

File `first_story.txt` berisi:

```text
This is my first story
```

Git dapat menghasilkan hash menggunakan:

```bash
git hash-object first_story.txt
```

Contoh hasil:

```text
bea8d7fee8e7b11c2235ca623935e6ccccd8bac3
```

Hash tersebut menjadi identifier object yang menyimpan konten file.

### 2. SHA-1 Hashing

Dalam materi ini, Git menggunakan algoritma SHA-1 untuk menghasilkan hash dari konten file.

SHA-1 menghasilkan nilai hash sepanjang 40 karakter hexadecimal.

Contoh:

```text
bea8d7fee8e7b11c2235ca623935e6ccccd8bac3
```

Dua karakter pertama dari hash digunakan sebagai nama subfolder pada penyimpanan object Git.

Contohnya:

```text
Hash:
bea8d7fee8e7b11c2235ca623935e6ccccd8bac3

Folder:
be

Nama object:
a8d7fee8e7b11c2235ca623935e6ccccd8bac3
```

Struktur penyimpanannya:

```text
.git/
└── objects/
    └── be/
        └── a8d7fee8e7b11c2235ca623935e6ccccd8bac3
```

Dengan demikian, Git dapat menemukan konten berdasarkan hash yang dihasilkan.

### 3. Porcelain Commands

Porcelain Commands merupakan perintah Git yang lebih mudah digunakan oleh developer.

Perintah ini menyediakan antarmuka yang lebih sederhana untuk melakukan operasi Git sehari-hari.

Contoh:

```bash
git add
git status
git commit
git stash
```

Penjelasan:

| Command | Fungsi |
|---|---|
| `git add` | Memasukkan perubahan ke staging area. |
| `git status` | Melihat kondisi repository. |
| `git commit` | Menyimpan perubahan sebagai commit. |
| `git stash` | Menyimpan perubahan sementara. |

Developer umumnya menggunakan Porcelain Commands dalam pekerjaan sehari-hari.

### 4. Plumbing Commands

Plumbing Commands merupakan perintah yang memungkinkan developer berinteraksi lebih langsung dengan mekanisme internal Git.

Dalam materi ini, terdapat dua command penting:

```bash
git hash-object
git cat-file
```

Penjelasan:

| Command | Fungsi |
|---|---|
| `git hash-object` | Menghasilkan hash berdasarkan konten object. |
| `git cat-file` | Memeriksa informasi dan konten object Git. |

Plumbing Commands membantu developer memahami bagaimana Git menyimpan dan membaca data secara internal.

### 5. Git Hash-Object

Perintah:

```bash
git hash-object first_story.txt
```

Digunakan untuk menghasilkan hash dari konten file.

Contoh:

```bash
echo "This is my first story" >> first_story.txt

git hash-object first_story.txt
```

Contoh output:

```text
bea8d7fee8e7b11c2235ca623935e6ccccd8bac3
```

Hash tersebut merupakan identifier dari konten file yang diproses oleh Git.

### 6. Git Cat-File

Perintah `git cat-file` digunakan untuk memeriksa object yang tersimpan dalam repository Git.

Untuk menampilkan isi object dengan format yang lebih mudah dibaca, gunakan flag `-p`.

Contoh:

```bash
git cat-file -p bea8d7
```

Output:

```text
This is my first story
```

Git menampilkan konten object berdasarkan hash yang diberikan.

Perintah ini juga dapat digunakan untuk memeriksa object commit dan tree.

### 7. Struktur Internal Direktori .git

Ketika menjalankan:

```bash
git init
```

Git membuat direktori tersembunyi bernama `.git`.

Direktori tersebut menyimpan berbagai informasi internal repository, termasuk object database.

Salah satu bagian penting adalah:

```text
.git/
└── objects/
```

Di dalam `objects`, Git menyimpan object berdasarkan hash.

Contoh struktur:

```text
.git/
└── objects/
    ├── 26/
    ├── be/
    ├── a0/
    ├── info/
    └── pack/
```

Folder dengan dua karakter awal hash digunakan untuk mengelompokkan object.

### 8. Tiga Jenis Git Objects

Git memiliki tiga jenis object utama:

1. Commit
2. Tree
3. Blob

Ketiganya bekerja sama untuk menyimpan snapshot project dan riwayat perubahan.

#### A. Blob Object

Blob merupakan object yang menyimpan konten file.

Contohnya:

```text
first_story.txt
```

Jika file tersebut dimasukkan ke Git, Git menyimpan kontennya sebagai Blob Object.

Blob tidak menyimpan nama file atau struktur direktori. Blob berisi data file.

Contoh:

```text
Blob
└── This is my first story
```

#### B. Tree Object

Tree merupakan object yang merepresentasikan struktur direktori repository.

Tree menyimpan referensi ke Blob dan Tree lainnya.

Contohnya:

```text
Project/
├── first_story.txt
├── second_story.txt
└── third_story.txt
```

Tree membantu Git mengetahui hubungan antara direktori dan file yang berada di dalamnya.

#### C. Commit Object

Commit merupakan object yang merepresentasikan snapshot repository pada waktu tertentu.

Commit menyimpan informasi seperti:

- Referensi ke Tree.
- Parent commit.
- Author.
- Committer.
- Commit message.

Contoh hasil pemeriksaan commit:

```text
tree 2ea7de7ff3bd48cbb020b215b36feb67ee7f9a30
parent f4e830485cc852686cf115e75a79cbb41a0de713
author Lydia Hallie <e@mail.com> 1594547678 +0200
committer Lydia Hallie <e@mail.com> 1594547678 +0200

First story
```

Penjelasan:

| Informasi | Fungsi |
|---|---|
| Tree | Menunjuk ke struktur direktori snapshot. |
| Parent | Menunjuk ke commit sebelumnya. |
| Author | Identitas orang yang membuat perubahan. |
| Committer | Identitas orang yang membuat commit. |
| Commit Message | Keterangan mengenai perubahan yang disimpan. |

### 9. Perbedaan Author dan Committer

Dalam Commit Object terdapat informasi Author dan Committer.

- **Author:** Orang yang membuat perubahan.
- **Committer:** Orang yang melakukan commit terhadap perubahan tersebut.

Keduanya dapat merupakan orang yang berbeda.

Contohnya, seseorang dapat membuat perubahan, lalu developer lain melakukan commit terhadap perubahan tersebut.

### 10. Hubungan Commit, Tree, dan Blob

Ketiga object tersebut saling terhubung.

Contoh project memiliki tiga file:

```text
first_story.md
second_story.md
third_story.md
```

Git menyimpan konten file sebagai Blob.

Tree menyimpan struktur direktori dan referensi ke Blob.

Commit menyimpan referensi ke Tree dan parent commit.

Contoh hubungan:

```text
Commit C
   |
   v
 Tree C
   |
   +------ Blob: first_story.md
   |
   +------ Blob: second_story.md
   |
   +------ Blob: third_story.md
```

Ketika membuat commit baru, Git membuat snapshot baru yang mereferensikan struktur Tree dan Blob yang sesuai.

Commit berikutnya juga menunjuk ke parent commit sebelumnya.

Inilah yang memungkinkan Git melacak perubahan project dari waktu ke waktu.

## Diagram

### 1. Git Object Model

```mermaid
flowchart TD
    A["Commit Object"] --> B["Tree Object"]
    A --> C["Parent Commit"]
    B --> D["Blob: first_story.md"]
    B --> E["Blob: second_story.md"]
    B --> F["Blob: third_story.md"]
    B --> G["Subtree"]
    G --> H["Blob: other_file.md"]
```

### 2. Hubungan Antar Commit

```mermaid
flowchart LR
    A["Commit 1"] --> B["Commit 2"]
    B --> C["Commit 3"]
    A --> D["Tree 1"]
    B --> E["Tree 2"]
    C --> F["Tree 3"]
    D --> G["Blob 1"]
    E --> H["Blob 1 + Blob 2"]
    F --> I["Blob 1 + Blob 2 + Blob 3"]
```

### 3. Porcelain dan Plumbing Commands

```mermaid
flowchart TD
    A["Git Commands"] --> B["Porcelain Commands"]
    A --> C["Plumbing Commands"]
    B --> D["git add"]
    B --> E["git status"]
    B --> F["git commit"]
    B --> G["git stash"]
    C --> H["git hash-object"]
    C --> I["git cat-file"]
```

## Cara Kerja / Alur

### A. Menyimpan File sebagai Git Object

1. Developer membuat file.
2. Developer menjalankan `git hash-object`.
3. Git menghitung hash dari konten file.
4. Hash menjadi identifier object.
5. Git dapat menyimpan object tersebut di object database.

### B. Memeriksa Konten Object

1. Developer memperoleh hash object.
2. Developer menjalankan `git cat-file -p`.
3. Git membaca object berdasarkan hash.
4. Git menampilkan konten object.

### C. Membuat Commit

1. Developer mengubah file.
2. Developer menjalankan `git add`.
3. Git menyiapkan perubahan untuk commit.
4. Git menyimpan informasi file sebagai object.
5. Git membentuk struktur Tree.
6. Git membuat Commit Object yang menunjuk ke Tree dan parent commit.
7. Riwayat commit terbentuk.

## Cheat Sheet Command

```bash
# Melihat status repository
git status

# Menambahkan file ke staging area
git add first_story.txt

# Membuat commit
git commit -m "First story"

# Menghasilkan hash dari file
git hash-object first_story.txt

# Menampilkan konten object berdasarkan hash
git cat-file -p <hash>

# Menampilkan tipe object
git cat-file -t <hash>

# Menampilkan ukuran object
git cat-file -s <hash>

# Melihat struktur internal object database
ls .git/objects

# Melihat isi direktori object
ls .git/objects/<dua-karakter-awal-hash>

# Memeriksa struktur repository
git log --oneline
```

## Penerapan di Production

### 1. Memahami Git Object Database

Pemahaman terhadap Blob, Tree, dan Commit membantu developer memahami bagaimana Git menyimpan data dan snapshot project.

Hal ini berguna ketika melakukan troubleshooting repository.

### 2. Memeriksa Object Git

Plumbing Commands dapat digunakan untuk memeriksa object secara langsung.

Misalnya, ketika ingin mengetahui tipe object atau memeriksa isi object tertentu.

### 3. Memahami Efisiensi Penyimpanan

Git menggunakan hash sebagai identifier object. Konten yang sama dapat merujuk ke object yang sama sehingga Git tidak perlu menyimpan salinan konten identik untuk setiap perubahan.

### 4. Memahami Commit History

Commit menyimpan referensi ke Tree dan parent commit. Dengan struktur ini, Git dapat menelusuri snapshot project dari satu commit ke commit lainnya.

## Perbandingan dengan Alternatif

| Kategori | Kelebihan | Kekurangan | Penggunaan |
|---|---|---|---|
| Porcelain Commands | Mudah digunakan dan dipahami. | Tidak berfokus pada akses internal Git. | Aktivitas Git sehari-hari. |
| Plumbing Commands | Memberikan akses lebih langsung ke object database. | Lebih teknis dan membutuhkan pemahaman internal Git. | Troubleshooting dan eksplorasi Git internals. |
| Blob Object | Menyimpan konten file. | Tidak menyimpan struktur direktori atau metadata commit. | Penyimpanan konten file. |
| Tree Object | Merepresentasikan struktur direktori. | Tidak menyimpan riwayat commit secara langsung. | Mengorganisasi file dan subdirektori. |
| Commit Object | Menyimpan snapshot dan metadata riwayat. | Bergantung pada referensi Tree dan parent. | Version history. |

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Object tidak ditemukan | Hash salah atau object belum tersedia dalam repository. | Periksa hash menggunakan `git hash-object` atau `git log`. |
| `git cat-file` gagal | Hash object tidak valid. | Periksa kembali hash yang digunakan. |
| Folder `.git` tidak ditemukan | Direktori saat ini bukan repository Git. | Jalankan `git status` atau `git init` pada folder yang sesuai. |
| Hash berbeda | Konten file berbeda atau jenis object yang dihitung berbeda. | Periksa isi file dan command yang digunakan. |
| Tidak memahami output commit | Belum mengenali bagian Tree, Parent, Author, dan Committer. | Gunakan `git cat-file -p <commit-hash>`. |

## Glossary

| Istilah | Penjelasan |
|---|---|
| Key-Value Store | Model penyimpanan data berdasarkan pasangan key dan value. |
| SHA-1 | Algoritma hashing yang digunakan dalam materi. |
| Hash | Identifier hasil proses hashing. |
| Porcelain | Kumpulan command Git yang mudah digunakan pengguna. |
| Plumbing | Kumpulan command Git untuk mengakses mekanisme internal. |
| Blob | Object yang menyimpan konten file. |
| Tree | Object yang merepresentasikan struktur direktori. |
| Commit | Object yang menyimpan snapshot dan metadata commit. |
| Parent Commit | Commit sebelumnya yang menjadi induk dari commit saat ini. |
| Object Database | Tempat Git menyimpan object internal repository. |
| Author | Orang yang membuat perubahan. |
| Committer | Orang yang melakukan commit. |

## Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git menyimpan data menggunakan model Key-Value Store.
2. Hash digunakan sebagai identifier object dalam Git.
3. Porcelain Commands digunakan untuk aktivitas Git sehari-hari, sedangkan Plumbing Commands digunakan untuk berinteraksi dengan internal Git.
4. Blob menyimpan konten file, Tree menyimpan struktur direktori, dan Commit menyimpan snapshot serta metadata.
5. Git menghubungkan commit melalui parent commit sehingga riwayat project dapat ditelusuri.

## Checklist

- [ ] Memahami konsep Key-Value Store.
- [ ] Memahami fungsi SHA-1 dalam materi.
- [ ] Memahami Porcelain Commands.
- [ ] Memahami Plumbing Commands.
- [ ] Memahami fungsi `git hash-object`.
- [ ] Memahami fungsi `git cat-file`.
- [ ] Memahami direktori `.git/objects`.
- [ ] Memahami Blob Object.
- [ ] Memahami Tree Object.
- [ ] Memahami Commit Object.
- [ ] Memahami hubungan Commit, Tree, dan Blob.
- [ ] Memahami perbedaan Author dan Committer.

## Referensi

- [KodeKloud – Understanding Git](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/a25d9a1e-73bc-4b61-ba23-4fdab8247957)
- [Git Documentation](https://git-scm.com/docs)
- [Git Documentation – git hash-object](https://git-scm.com/docs/git-hash-object)
- [Git Documentation – git cat-file](https://git-scm.com/docs/git-cat-file)

## Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali penjelasan di atas.

1. Apa yang dimaksud dengan Key-Value Store dalam Git?
2. Apa perbedaan Porcelain Commands dan Plumbing Commands?
3. Apa fungsi `git hash-object` dan `git cat-file`?
4. Apa perbedaan Blob, Tree, dan Commit Object?
5. Bagaimana Commit Object, Tree Object, dan Blob Object saling berhubungan ketika Git membuat snapshot project?

## Technical Interview Simulation

Bayangkan kamu sedang mengikuti interview untuk posisi Junior DevOps Engineer.

**Pertanyaan 1:** Jelaskan bagaimana Git menyimpan file secara internal menggunakan hash dan object database.

**Pertanyaan 2:** Apa perbedaan Porcelain Commands dan Plumbing Commands? Berikan contoh masing-masing.

**Pertanyaan 3:** Jelaskan hubungan antara Blob, Tree, dan Commit dalam struktur internal Git.

## Mini Lab

**Skenario:** Kamu ingin memahami bagaimana Git menyimpan file di dalam object database.

Praktikkan hal berikut:

1. Buat sebuah repository Git.
2. Buat file `first_story.txt`.
3. Gunakan `git hash-object` untuk menghasilkan hash.
4. Gunakan `git add` dan `git commit`.
5. Periksa object menggunakan `git cat-file`.
6. Periksa struktur direktori `.git/objects`.
7. Periksa object commit dan tree.

**Petunjuk:** Bandingkan hash yang dihasilkan sebelum dan sesudah file ditambahkan ke repository. Gunakan `git cat-file -t` untuk mengetahui tipe object.

## Important Notes

- Git menggunakan model Key-Value Store.
- SHA-1 menghasilkan hash yang digunakan sebagai identifier object dalam materi.
- Dua karakter pertama hash digunakan sebagai nama subfolder object.
- Blob menyimpan konten file.
- Tree menyimpan struktur direktori dan referensi ke Blob atau Tree lain.
- Commit menyimpan referensi Tree, parent commit, author, committer, dan commit message.
- Porcelain Commands lebih mudah digunakan untuk aktivitas sehari-hari.
- Plumbing Commands memberikan akses lebih langsung ke mekanisme internal Git.
- Git menyimpan snapshot melalui hubungan antara Commit, Tree, dan Blob.
