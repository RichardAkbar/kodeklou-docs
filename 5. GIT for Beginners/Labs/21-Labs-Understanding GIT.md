
# Lab: Understanding Git Internals

> **Level:** Beginner – Intermediate  
> **Estimasi waktu:** 45–60 menit  
> **Environment:** Windows PowerShell + Git  
> **Related Topic:** Git for Beginners – Understanding Git

## Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Memahami bagaimana Git menghasilkan hash dari konten file.
2. Menggunakan `git hash-object` untuk menghasilkan hash.
3. Memahami struktur direktori `.git/objects`.
4. Menggunakan `git cat-file` untuk membaca object Git.
5. Mengidentifikasi tipe object menggunakan `git cat-file -t`.
6. Memahami hubungan Blob, Tree, dan Commit Object.
7. Membedakan Porcelain Commands dan Plumbing Commands.

## Skenario

Kamu adalah seorang Junior DevOps Engineer yang ingin memahami bagaimana Git menyimpan data secara internal.

Kamu akan membuat repository berisi beberapa file cerita, kemudian mengeksplorasi object database Git.

Kamu akan memeriksa:

- Hash dari sebuah file.
- Blob Object.
- Tree Object.
- Commit Object.
- Hubungan antar-object dalam repository.

## Prasyarat

- Windows PowerShell.
- Git sudah terinstall.
- Memahami Git Repository dan Commit.
- Memahami konsep SHA-1 secara umum.

## Arsitektur

```mermaid
flowchart TD
    A["Git Repository"] --> B[".git/objects"]
    B --> C["Blob Object"]
    B --> D["Tree Object"]
    B --> E["Commit Object"]
    E --> D
    E --> F["Parent Commit"]
    D --> C
    D --> G["Subtree"]
```

---

## Task 1 — Setup Repository

**Objective:** Membuat repository untuk mengeksplorasi internal Git.

### Steps

1. Buka PowerShell.
2. Masuk ke folder Documents.
3. Buat folder lab.
4. Inisialisasi repository.
5. Periksa direktori `.git`.

### Commands

```powershell
# Masuk ke Documents
cd $HOME\Documents

# Membuat folder lab
mkdir git-internals-lab

# Masuk ke folder lab
cd git-internals-lab

# Inisialisasi repository
git init

# Mengubah nama branch menjadi main
git branch -M main

# Melihat branch aktif
git branch --show-current

# Memeriksa isi folder repository
Get-ChildItem -Force

# Memeriksa isi direktori .git
Get-ChildItem .git -Force
```

### Expected Output

- Repository berhasil diinisialisasi.
- Branch aktif bernama `main`.
- Direktori `.git` tersedia.
- Repository belum memiliki commit.

### Verification

```powershell
git status
```

### Screenshot Guidance

Ambil screenshot terminal yang memperlihatkan:
- Hasil `git init`.
- Struktur direktori `.git`.
- Hasil `git status`.

---

## Task 2 — Membuat File dan Menghasilkan Hash

**Objective:** Memahami bagaimana Git menghasilkan hash dari konten file.

### Steps

1. Buat file `first_story.txt`.
2. Isi file dengan kalimat sederhana.
3. Periksa isi file.
4. Jalankan `git hash-object`.

### Commands

```powershell
# Membuat file cerita pertama
Set-Content first_story.txt "This is my first story"

# Melihat isi file
Get-Content first_story.txt

# Menghasilkan hash object
git hash-object first_story.txt
```

### Expected Output

Git menampilkan hash sepanjang 40 karakter hexadecimal.

Contoh:

```text
bea8d7fee8e7b11c2235ca623935e6ccccd8bac3
```

Hash aktual di repository kamu mungkin berbeda.

### Verification

Jalankan kembali:

```powershell
git hash-object first_story.txt
```

Pastikan konten file belum berubah sehingga hash yang dihasilkan tetap sama.

---

## Task 3 — Memahami Object Storage

**Objective:** Memeriksa bagaimana Git menyimpan object berdasarkan hash.

### Steps

1. Simpan hash yang dihasilkan pada Task 2.
2. Ambil dua karakter pertama hash.
3. Periksa direktori `.git/objects`.

### Commands

```powershell
# Memeriksa seluruh direktori objects
Get-ChildItem .git\objects -Force

# Memeriksa tipe object berdasarkan hash
git cat-file -t <hash>
```

Ganti `<hash>` dengan hash aktual dari Task 2.

### Expected Output

Pada tahap ini, command `git hash-object` tanpa opsi `-w` hanya menghitung hash. Object belum disimpan ke object database.

Karena itu, `git cat-file -t` mungkin menampilkan error object tidak ditemukan.

Ini adalah perilaku yang memang ingin kita amati.

---

## Task 4 — Menyimpan Blob Object ke Git

**Objective:** Menyimpan object ke dalam database Git.

### Steps

1. Jalankan `git hash-object` dengan opsi `-w`.
2. Periksa kembali direktori `.git/objects`.
3. Periksa tipe object.

### Commands

```powershell
# Menghasilkan hash sekaligus menyimpan object
git hash-object -w first_story.txt

# Memeriksa struktur object database
Get-ChildItem .git\objects -Force

# Memeriksa tipe object
git cat-file -t <hash>
```

### Expected Output

Tipe object:

```text
blob
```

Object sekarang tersimpan di database Git.

### Analisis

Git menggunakan dua karakter awal hash sebagai nama subfolder.

Contoh:

```text
Hash:
bea8d7fee8e7b11c2235ca623935e6ccccd8bac3

Struktur:
.git/
└── objects/
    └── be/
        └── a8d7fee8e7b11c2235ca623935e6ccccd8bac3
```

---

## Task 5 — Membaca Blob Object

**Objective:** Menggunakan plumbing command `git cat-file` untuk membaca isi object.

### Commands

```powershell
# Membaca konten blob
git cat-file -p <hash>

# Melihat tipe object
git cat-file -t <hash>

# Melihat ukuran object
git cat-file -s <hash>
```

### Expected Output

```text
This is my first story
```

Tipe object:

```text
blob
```

### Analisis

- `-p`: Menampilkan konten object.
- `-t`: Menampilkan tipe object.
- `-s`: Menampilkan ukuran object dalam byte.

---

## Task 6 — Membuat Initial Commit

**Objective:** Membuat commit agar dapat mengeksplorasi Commit Object dan Tree Object.

### Commands

```powershell
# Menambahkan file ke staging area
git add first_story.txt

# Membuat initial commit
git commit -m "First story"

# Melihat riwayat commit
git log --oneline
```

### Expected Output

Repository memiliki satu commit bernama:

```text
First story
```

### Verification

```powershell
git status
git log --oneline
```

---

## Task 7 — Memeriksa Commit Object

**Objective:** Melihat metadata yang tersimpan dalam Commit Object.

### Steps

1. Ambil hash commit terbaru.
2. Gunakan `git cat-file -t`.
3. Tampilkan isi commit menggunakan `git cat-file -p`.

### Commands

```powershell
# Mengambil hash commit terbaru
git rev-parse HEAD

# Memeriksa tipe object commit
git cat-file -t HEAD

# Membaca isi Commit Object
git cat-file -p HEAD
```

### Expected Output

Tipe object:

```text
commit
```

Isi commit akan menampilkan informasi seperti:

```text
tree <tree-hash>
author <author-information>
committer <committer-information>

First story
```

Karena ini merupakan commit pertama, bagian `parent` tidak tersedia.

### Analisis

Perhatikan informasi berikut:

| Informasi | Fungsi |
|---|---|
| tree | Referensi ke Tree Object. |
| parent | Referensi ke commit sebelumnya, jika ada. |
| author | Identitas pembuat perubahan. |
| committer | Identitas pembuat commit. |
| commit message | Deskripsi perubahan. |

---

## Task 8 — Memeriksa Tree Object

**Objective:** Melihat bagaimana Git menyimpan struktur direktori dan referensi file.

### Steps

1. Ambil Tree Object dari commit terbaru.
2. Periksa tipe object.
3. Tampilkan isi Tree Object.

### Commands

```powershell
# Mengambil hash tree dari commit
git cat-file -p HEAD

# Memeriksa isi tree dari commit
git cat-file -p "HEAD^{tree}"

# Memeriksa tipe tree
git cat-file -t "HEAD^{tree}"
```

### Expected Output

Contoh:

```text
100644 blob <blob-hash>    first_story.txt
```

Tipe object:

```text
tree
```

### Analisis

Output tersebut memperlihatkan:

- `100644`: Mode file.
- `blob`: Tipe object yang dirujuk.
- `<blob-hash>`: Hash konten file.
- `first_story.txt`: Nama file.

Tree Object menghubungkan nama file dengan Blob Object yang menyimpan kontennya.

---

## Task 9 — Membuat Commit Kedua

**Objective:** Mengamati bagaimana struktur Git berubah ketika file baru ditambahkan.

### Commands

```powershell
# Membuat file cerita kedua
Set-Content second_story.txt "This is my second story"

# Menambahkan file ke staging area
git add second_story.txt

# Membuat commit kedua
git commit -m "Second story"

# Melihat riwayat commit
git log --oneline
```

### Verification

```powershell
# Memeriksa commit terbaru
git cat-file -p HEAD

# Memeriksa tree terbaru
git cat-file -p "HEAD^{tree}"

# Memeriksa tree commit sebelumnya
git cat-file -p "HEAD~1^{tree}"
```

### Expected Output

Tree pada commit kedua akan memiliki referensi ke:

- `first_story.txt`
- `second_story.txt`

Sedangkan tree commit pertama hanya memiliki `first_story.txt`.

Hal ini memperlihatkan bagaimana setiap commit merepresentasikan snapshot repository.

---

## Task 10 — Mengidentifikasi Porcelain dan Plumbing Commands

**Objective:** Membedakan command yang digunakan sehari-hari dan command untuk mengeksplorasi internal Git.

### Commands

```powershell
# Porcelain: memeriksa status repository
git status

# Porcelain: menambahkan file
git add first_story.txt

# Porcelain: melihat riwayat commit
git log --oneline

# Plumbing: menghasilkan hash
git hash-object first_story.txt

# Plumbing: membaca object
git cat-file -p HEAD

# Plumbing: melihat tipe object
git cat-file -t HEAD
```

### Expected Analysis

| Porcelain Commands | Plumbing Commands |
|---|---|
| `git status` | `git hash-object` |
| `git add` | `git cat-file` |
| `git commit` | |
| `git stash` | |

---

## Challenge Tambahan

**Objective:** Menguji pemahaman tentang Git Object Database.

Coba lakukan sendiri:

1. Buat file `third_story.txt`.
2. Hasilkan hash menggunakan `git hash-object`.
3. Simpan object menggunakan `git hash-object -w`.
4. Periksa tipe object.
5. Baca isi object menggunakan `git cat-file -p`.
6. Tambahkan file ke staging area.
7. Buat commit baru.
8. Periksa Tree Object terbaru.

Pertanyaan:

1. Mengapa `git hash-object` tanpa `-w` belum menyimpan object?
2. Apa perbedaan Blob Object dan Tree Object?
3. Mengapa Commit Object memiliki referensi ke Tree Object?
4. Apa yang berubah pada Tree setelah file baru ditambahkan?

---

## Cleanup

Setelah lab selesai, repository dapat dihapus jika tidak diperlukan lagi.

> [!WARNING]
> Perintah berikut menghapus seluruh folder latihan.

```powershell
# Kembali ke Documents
cd $HOME\Documents

# Menghapus repository latihan
Remove-Item -Recurse -Force .\git-internals-lab
```

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| `Not a valid object name` | Hash atau referensi object tidak valid. | Periksa hash dan repository aktif. |
| `Not a valid object` | Object belum tersimpan. | Jalankan `git hash-object -w`. |
| `.git/objects` tidak ditemukan | Repository belum diinisialisasi atau berada di folder yang salah. | Jalankan `git status`. |
| `git cat-file` gagal | Hash object salah atau object belum ada. | Periksa hash dan simpan object menggunakan `-w`. |
| Tidak menemukan parent pada commit pertama | Commit pertama memang tidak memiliki parent. | Periksa commit kedua untuk melihat referensi parent. |

## Refleksi

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa fungsi SHA-1 dalam penyimpanan object Git?
2. Apa perbedaan `git hash-object` dan `git hash-object -w`?
3. Apa fungsi Blob Object?
4. Apa fungsi Tree Object?
5. Apa informasi yang disimpan dalam Commit Object?
6. Bagaimana ketiga object tersebut saling terhubung?

## Checklist Penyelesaian

- [ ] Membuat repository Git.
- [ ] Membuat file pertama.
- [ ] Menghasilkan hash menggunakan `git hash-object`.
- [ ] Memahami penyimpanan object menggunakan `-w`.
- [ ] Memeriksa Blob Object.
- [ ] Membaca Blob Object dengan `git cat-file`.
- [ ] Membuat initial commit.
- [ ] Memeriksa Commit Object.
- [ ] Memeriksa Tree Object.
- [ ] Membuat commit kedua.
- [ ] Membandingkan struktur Tree.
- [ ] Memahami Porcelain dan Plumbing Commands.
- [ ] Menyelesaikan challenge tambahan.
- [ ] Mengambil screenshot dokumentasi.

## Referensi

- [KodeKloud – Understanding Git](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/a25d9a1e-73bc-4b61-ba23-4fdab8247957)
- [Git Documentation – git hash-object](https://git-scm.com/docs/git-hash-object)
- [Git Documentation – git cat-file](https://git-scm.com/docs/git-cat-file)
- [Git Documentation](https://git-scm.com/docs)
