# Hands-on Lab: Git Staging and Committing Changes

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux / Version Control  
> **Level:** Beginner  
> **Topic:** Git Staging and Committing Changes  
> **Environment:** KodeKloud Linux Playground  
> **Duration:** 60–90 Minutes  
> **Status:** In Progress

---

## 1. Project Overview

### 1.1 Deskripsi Lab

Pada lab ini, saya akan mempraktikkan proses mengelola perubahan file menggunakan Git.

Praktik berfokus pada tiga tahapan utama:

1. Working Area.
2. Staging Area.
3. Committing Changes.

Saya akan mempelajari cara memeriksa perubahan, memilih file yang ingin disimpan, melakukan commit, serta menghapus file dari repository.

### 1.2 Skenario Production

Saya berperan sebagai Junior DevOps Engineer dalam sebuah software development team.

Tim sedang mengembangkan aplikasi dan menggunakan Git untuk mengelola perubahan source code.

Saya mendapatkan tugas untuk:

- Memeriksa perubahan file project.
- Memilih file yang akan dimasukkan ke staging area.
- Mengeluarkan file yang tidak ingin di-commit.
- Membuat commit dengan pesan yang jelas.
- Memeriksa perubahan menggunakan Git.
- Menghapus file yang sudah tidak diperlukan.
- Menyimpan penghapusan tersebut ke repository history.

### 1.3 Lab Objectives

Setelah menyelesaikan lab ini, saya mampu:

- Memahami Working Area dan Staging Area.
- Memeriksa perubahan menggunakan `git status`.
- Memasukkan file menggunakan `git add`.
- Mengeluarkan file menggunakan `git reset`.
- Melakukan staging menggunakan wildcard.
- Melakukan commit menggunakan `git commit`.
- Memahami commit message.
- Memahami snapshot perubahan.
- Membandingkan perubahan menggunakan `git diff`.
- Menghapus file menggunakan `git rm`.
- Memeriksa repository setelah commit.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Linux | Operating System |
| Git | Version Control System |
| Bash | Command Line Interface |
| KodeKloud Playground | Lab Environment |

---

## 3. Prerequisites

Sebelum memulai lab, pastikan:

- Git sudah terinstal.
- Git username sudah dikonfigurasi.
- Git email sudah dikonfigurasi.
- Memiliki akses ke Linux Terminal.
- Memiliki Git Repository dari lesson sebelumnya.

### Previous Lesson

Project yang digunakan:

```text
git-basic-operations-lab/
├── .git/
├── file1
└── file2
```

Jika project sebelumnya sudah tersedia, gunakan repository tersebut.

Jika belum tersedia, buat repository baru:

```bash
mkdir -p ~/git-basic-operations-lab
cd ~/git-basic-operations-lab
git init
```

Konfigurasikan identitas Git jika belum tersedia:

```bash
git config --global user.name "Richard Akbar"
git config --global user.email "your-email@example.com"
```

Ganti email dengan email yang digunakan untuk Git.

---

## 4. Git Change Tracking Workflow

Git menggunakan tiga tahapan utama:

```text
Working Area
     |
     | git add
     v
Staging Area
     |
     | git commit
     v
Repository History
```

### Penjelasan

| Component | Fungsi |
|---|---|
| Working Area | Tempat membuat dan mengubah file |
| Staging Area | Tempat memilih perubahan yang akan di-commit |
| Repository History | Tempat menyimpan commit |

### Target Directory Structure

Pada akhir lab, struktur project yang diharapkan:

```text
git-basic-operations-lab/
│
├── .git/
│
├── file1
├── file2
└── file3 (sudah dihapus pada akhir lab)
```

File `file3` akan dibuat, di-commit, kemudian dihapus sebagai bagian dari praktik.

---

# 5. Hands-on Tasks

## Task 1 — Inspect Existing Git Repository

### Objective

Memeriksa kondisi repository dari lesson sebelumnya sebelum melakukan staging dan committing.

### Step 1 — Navigate to Project Directory

```bash
cd ~/git-basic-operations-lab
```

### Step 2 — Check Current Directory

```bash
pwd
```

### Step 3 — Check Repository Status

```bash
git status
```

### Step 4 — List Project Files

```bash
ls -la
```

### Expected Output

Contoh:

```text
On branch master

No commits yet

Untracked files:
  file1
  file2
```

Output dapat berbeda jika sebelumnya sudah pernah membuat commit.

### Verification

- [ ] Berhasil masuk ke project directory.
- [ ] Repository berhasil ditemukan.
- [ ] Git status berhasil ditampilkan.
- [ ] Memahami kondisi awal repository.

---

## Task 2 — Understand Working Area and Untracked Files

### Objective

Memahami bagaimana Git mendeteksi file yang dibuat di Working Area.

### Step 1 — Check Existing Files

```bash
ls -l
```

### Step 2 — Create Two Project Files

```bash
echo "This is the ORIGINAL line of code in file1" > file1
echo "This is the ORIGINAL line of code in file2" > file2
```

### Step 3 — Check File Contents

```bash
cat file1
cat file2
```

### Step 4 — Check Git Status

```bash
git status
```

### Expected Output

Jika kedua file belum pernah di-commit:

```text
Untracked files:
  file1
  file2
```

Jika file sudah pernah di-commit, Git mungkin menampilkan perubahan sebagai modified files apabila isinya berbeda dari commit terakhir.

### Explanation

Git mendeteksi perubahan pada Working Area.

Namun, perubahan tersebut belum otomatis dimasukkan ke Staging Area.

### Verification

- [ ] File berhasil dibuat.
- [ ] Isi file berhasil diperiksa.
- [ ] Git status berhasil dijalankan.
- [ ] Memahami kondisi untracked atau modified files.

---

## Task 3 — Stage Files Using Git Add

### Objective

Memasukkan beberapa file dari Working Area ke Staging Area.

### Step 1 — Add file1 and file2

```bash
git add file1 file2
```

### Step 2 — Check Git Status

```bash
git status
```

### Expected Output

Contoh jika kedua file merupakan file baru:

```text
Changes to be committed:
  new file:   file1
  new file:   file2
```

### Explanation

Command `git add` memasukkan perubahan file ke Staging Area.

Pada tahap ini, perubahan belum disimpan sebagai commit.

### Verification

- [ ] `git add` berhasil dijalankan.
- [ ] `file1` berada di Staging Area.
- [ ] `file2` berada di Staging Area.
- [ ] Git status menampilkan Changes to be committed.

---

## Task 4 — Unstage Files Using Git Reset

### Objective

Mengeluarkan salah satu file dari Staging Area tanpa menghapus file dari Working Area.

### Step 1 — Check Current Staging Area

```bash
git status
```

### Step 2 — Unstage file2

```bash
git reset file2
```

### Step 3 — Check Git Status Again

```bash
git status
```

### Expected Output

Contoh:

```text
Changes to be committed:
  new file:   file1

Untracked files:
  file2
```

Status dapat berbeda jika file sebelumnya sudah pernah di-commit.

### Step 4 — Verify file2 Still Exists

```bash
ls -l file2
```

### Step 5 — Verify file2 Contents

```bash
cat file2
```

### Explanation

`git reset file2` mengeluarkan file dari Staging Area.

File tetap berada di Working Area dan tidak dihapus dari direktori project.

### Verification

- [ ] `file2` berhasil dikeluarkan dari staging.
- [ ] `file2` masih tersedia di project directory.
- [ ] `file1` tetap berada di staging.
- [ ] Memahami perbedaan unstaging dan deleting.

---

## Task 5 — Stage Multiple Files Using Patterns

### Objective

Memahami cara memasukkan beberapa file ke Staging Area menggunakan wildcard dan directory pattern.

### Step 1 — Create HTML Files

```bash
mkdir -p products
touch index.html about.html
touch products/product1.html products/product2.html
```

### Step 2 — Check Directory Structure

```bash
find . -maxdepth 2 -type f
```

### Expected Output

Contoh:

```text
./file1
./file2
./index.html
./about.html
./products/product1.html
./products/product2.html
```

### Step 3 — Stage HTML Files from Current Directory

```bash
git add "*.html"
```

### Step 4 — Check Git Status

```bash
git status
```

### Step 5 — Stage Entire Subdirectory

```bash
git add products/
```

### Step 6 — Check Git Status Again

```bash
git status
```

### Step 7 — Understand Specific Directory Pattern

Contoh command:

```bash
git add "products/*.html"
```

Command tersebut digunakan untuk memasukkan file HTML dari direktori `products`.

### Important Notes

Wildcard `*` digunakan untuk mencocokkan nama file.

Gunakan tanda kutip pada pattern seperti `"*.html"` agar Bash tidak melakukan expansion terlebih dahulu.

### Verification

- [ ] File HTML berhasil dibuat.
- [ ] Pattern `*.html` berhasil dipahami.
- [ ] Direktori `products/` berhasil di-stage.
- [ ] Memahami penggunaan tanda kutip pada wildcard.

---

## Task 6 — Unstage Multiple Files Using Patterns

### Objective

Memahami cara mengeluarkan beberapa file dari Staging Area menggunakan pattern.

### Step 1 — Check Current Staging Area

```bash
git status
```

### Step 2 — Unstage HTML Files from products Directory

```bash
git reset "products/*.html"
```

### Step 3 — Check Git Status Again

```bash
git status
```

### Expected Result

File HTML di dalam `products/` yang sesuai dengan pattern akan dikeluarkan dari Staging Area.

File tetap berada di Working Area.

### Step 4 — Verify Files Still Exist

```bash
ls products/
```

### Explanation

`git reset` pada contoh ini hanya mengubah status staging file.

File tidak dihapus dari direktori project.

### Verification

- [ ] Pattern berhasil dijalankan.
- [ ] File tidak lagi berada di staging.
- [ ] File tetap tersedia di Working Area.
- [ ] Git status berhasil diverifikasi.

---

## Task 7 — Commit Changes

### Objective

Menyimpan perubahan yang sudah dipilih di Staging Area ke dalam repository history.

### Step 1 — Check Git Status

```bash
git status
```

### Step 2 — Stage the Intended Files

Untuk memastikan seluruh file yang dibuat pada praktik ini masuk ke staging:

```bash
git add file1 file2 index.html about.html products/
```

### Step 3 — Verify Staging Area

```bash
git status
```

Pastikan file yang ingin disimpan sudah berada pada bagian:

```text
Changes to be committed
```

### Step 4 — Create Commit

```bash
git commit -m "Add initial project files"
```

### Expected Output

Contoh:

```text
[master abc1234] Add initial project files
 6 files changed
```

Jumlah file dan commit ID akan berbeda sesuai perubahan yang benar-benar disimpan.

### Step 5 — Verify Repository Status

```bash
git status
```

### Expected Output

```text
nothing to commit, working tree clean
```

Jika tidak ada perubahan lain yang belum disimpan, repository akan menunjukkan kondisi clean.

### Explanation

`git commit` menyimpan snapshot dari perubahan yang berada di Staging Area.

Commit message digunakan untuk menjelaskan tujuan perubahan.

### Verification

- [ ] File sudah berada di Staging Area.
- [ ] Commit berhasil dibuat.
- [ ] Commit message berhasil disimpan.
- [ ] Repository status berhasil diperiksa.

---

## Task 8 — Understand Git Diff

### Objective

Memahami bagaimana Git menampilkan perbedaan antara isi file sebelum dan sesudah perubahan.

### Step 1 — Modify file1

```bash
echo "This is a NEW line of code in file1" >> file1
```

### Step 2 — Check File Contents

```bash
cat file1
```

### Step 3 — Check Git Status

```bash
git status
```

### Step 4 — Compare Changes

```bash
git diff
```

### Expected Output

Contoh:

```diff
+This is a NEW line of code in file1
```

### Explanation

`git diff` membantu developer melihat perubahan pada file.

Dalam tampilan diff:

- `-` menunjukkan baris yang dihapus.
- `+` menunjukkan baris yang ditambahkan.

### Step 5 — Stage the Modified File

```bash
git add file1
```

### Step 6 — Verify Staged Changes

```bash
git status
```

### Step 7 — Commit the Modification

```bash
git commit -m "Update file1 content"
```

### Verification

- [ ] File berhasil dimodifikasi.
- [ ] Perubahan berhasil dilihat menggunakan `git diff`.
- [ ] File berhasil di-stage.
- [ ] Commit perubahan berhasil dibuat.

---

## Task 9 — Create and Commit a New Feature File

### Objective

Mensimulasikan penambahan fitur baru menggunakan file `file3`.

### Step 1 — Create file3

```bash
echo "this feature is buggy" > file3
```

### Step 2 — Verify File

```bash
cat file3
```

### Step 3 — Stage file3

```bash
git add file3
```

### Step 4 — Check Git Status

```bash
git status
```

### Step 5 — Commit New Feature

```bash
git commit -m "Added new feature"
```

### Expected Output

Contoh:

```text
[master abc1234] Added new feature
 1 file changed, 1 insertion(+)
 create mode 100644 file3
```

### Explanation

Pada tahap ini, `file3` sudah disimpan dalam repository history.

### Verification

- [ ] `file3` berhasil dibuat.
- [ ] `file3` berhasil di-stage.
- [ ] Commit berhasil dibuat.
- [ ] File sudah tercatat dalam repository history.

---

## Task 10 — Remove Files Using Git RM

### Objective

Menghapus file dari project sekaligus memasukkan perubahan penghapusan ke Staging Area.

### Step 1 — Check Current Files

```bash
ls
```

Pastikan `file3` masih tersedia.

### Step 2 — Remove file3

```bash
git rm file3
```

### Step 3 — Verify File Removal

```bash
ls
```

### Expected Output

`file3` tidak lagi muncul pada daftar file.

### Step 4 — Check Git Status

```bash
git status
```

### Expected Output

Contoh:

```text
Changes to be committed:
  deleted:    file3
```

### Step 5 — Commit File Removal

```bash
git commit -m "Removed buggy feature file3"
```

### Step 6 — Verify Repository Status

```bash
git status
```

### Explanation

`git rm file3` melakukan dua hal:

1. Menghapus file dari Working Tree.
2. Memasukkan perubahan penghapusan ke Staging Area.

Setelah commit, penghapusan file tercatat dalam repository history.

### Verification

- [ ] `file3` berhasil dihapus.
- [ ] Git status menampilkan penghapusan file.
- [ ] Penghapusan berhasil di-commit.
- [ ] Repository status berhasil diperiksa.

---

## Task 11 — Negative Test and Troubleshooting

### Objective

Melakukan pengujian untuk memahami perilaku Git ketika staging dan commit dilakukan dengan kondisi yang tidak sesuai.

### Negative Test 1 — Commit Without Staging Changes

#### Step 1 — Modify file2

```bash
echo "This is an additional line" >> file2
```

#### Step 2 — Check Git Status

```bash
git status
```

Pastikan file2 menunjukkan perubahan yang belum di-stage.

#### Step 3 — Attempt Commit

```bash
git commit -m "Update file2"
```

### Expected Result

Jika tidak ada perubahan lain di staging area, Git akan menampilkan pesan bahwa tidak ada perubahan yang dapat di-commit.

Contoh:

```text
nothing to commit, working tree clean
```

Pesan aktual dapat berbeda sesuai kondisi repository.

### Explanation

Git hanya menyimpan perubahan yang berada di Staging Area.

Perubahan pada Working Area belum otomatis masuk ke commit.

#### Step 4 — Stage file2

```bash
git add file2
```

#### Step 5 — Commit Again

```bash
git commit -m "Update file2"
```

### Negative Test 2 — Unstage Without Removing the File

#### Step 1 — Create a test file

```bash
echo "Temporary test file" > test-file
```

#### Step 2 — Stage the File

```bash
git add test-file
```

#### Step 3 — Unstage the File

```bash
git reset test-file
```

#### Step 4 — Verify the File Still Exists

```bash
ls -l test-file
```

#### Step 5 — Check Git Status

```bash
git status
```

### Explanation

`git reset test-file` mengeluarkan file dari staging area, tetapi tidak menghapus file dari Working Area.

### Troubleshooting Reference

| Problem | Possible Cause | Solution |
|---|---|---|
| File tidak masuk staging | Belum menjalankan `git add` | Jalankan `git add` |
| File masih untracked | File belum di-stage | Periksa `git status` |
| File tidak sengaja di-stage | Salah memilih file | Gunakan `git reset` |
| Commit tidak menyimpan perubahan | Perubahan belum di-stage | Jalankan `git add` |
| Wildcard tidak sesuai | Pattern atau quoting tidak tepat | Periksa pattern dan gunakan tanda kutip |
| File hilang setelah `git rm` | File memang dihapus dari Working Tree | Periksa status dan commit history |
| Commit gagal karena identity | Username atau email belum dikonfigurasi | Periksa `git config --list` |

### Verification

- [ ] Negative test commit dilakukan.
- [ ] Memahami mengapa perubahan belum tersimpan.
- [ ] File berhasil di-stage dan di-commit setelahnya.
- [ ] Memahami perbedaan `git reset` dan `git rm`.

---

# 6. Final Verification

Setelah seluruh Task selesai, jalankan command berikut.

### Step 1 — Check Repository Status

```bash
git status
```

### Step 2 — Check Current Files

```bash
ls -la
```

### Step 3 — Check Recent Commit History

```bash
git log --oneline
```

### Step 4 — Check Commit Information

```bash
git log -1
```

### Step 5 — Check Git Configuration

```bash
git config --list
```

### Step 6 — Verify File Contents

```bash
cat file1
cat file2
```

### Expected Final Condition

- Repository memiliki beberapa commit.
- `file1` dan `file2` masih tersedia.
- `file3` sudah dihapus.
- Perubahan yang sudah di-stage dan di-commit tercatat dalam repository history.
- Repository berada dalam kondisi clean jika tidak ada perubahan yang belum disimpan.

---

# 7. Screenshot Documentation Guide

Screenshot digunakan sebagai bukti bahwa setiap tahap praktik berhasil dilakukan.

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Initial Git Status | Kondisi awal repository |
| 2 | Untracked Files | Output `git status` sebelum staging |
| 3 | Git Add | Command `git add` dan hasil status |
| 4 | Git Reset | Status file setelah unstaging |
| 5 | Git Pattern | Penggunaan wildcard dan directory pattern |
| 6 | Git Commit | Commit command dan output |
| 7 | Git Diff | Baris yang ditambahkan atau dihapus |
| 8 | New Feature Commit | Commit `file3` |
| 9 | Git RM | Penghapusan `file3` |
| 10 | Removal Commit | Commit penghapusan file |
| 11 | Final Verification | Git status dan commit history |

### Screenshot Checklist

- [ ] Screenshot Initial Git Status.
- [ ] Screenshot Untracked Files.
- [ ] Screenshot Git Add.
- [ ] Screenshot Git Reset.
- [ ] Screenshot Git Pattern.
- [ ] Screenshot Git Commit.
- [ ] Screenshot Git Diff.
- [ ] Screenshot New Feature Commit.
- [ ] Screenshot Git RM.
- [ ] Screenshot Removal Commit.
- [ ] Screenshot Final Verification.

---

# 8. Git Staging and Committing Cheat Sheet

| Command | Fungsi |
|---|---|
| `git status` | Memeriksa status repository |
| `git add file1` | Memasukkan file ke staging |
| `git add file1 file2` | Memasukkan beberapa file |
| `git add "*.html"` | Stage file HTML sesuai pattern |
| `git add products/` | Stage seluruh direktori |
| `git add "products/*.html"` | Stage file HTML dari subdirectory |
| `git reset file2` | Mengeluarkan file dari staging |
| `git reset "products/*.html"` | Unstage file berdasarkan pattern |
| `git commit -m "message"` | Menyimpan snapshot perubahan |
| `git diff` | Membandingkan perubahan |
| `git rm file3` | Menghapus file dan men-stage penghapusannya |
| `git log --oneline` | Melihat ringkasan commit history |

---

# 9. Production Relevance

Git Staging and Committing Changes merupakan bagian penting dalam pekerjaan DevOps Engineer, Cloud Engineer, dan Site Reliability Engineer.

### 9.1 Source Code Management

Developer dapat memilih perubahan source code yang sudah siap sebelum membuat commit.

### 9.2 Infrastructure as Code

File Terraform, Ansible, Kubernetes YAML, dan Dockerfile dapat dikelola melalui Git.

Staging membantu memilih perubahan infrastructure yang akan disimpan dalam satu commit.

### 9.3 CI/CD Pipeline

Commit dapat digunakan sebagai bagian dari workflow CI/CD.

Tools seperti Jenkins dan GitHub Actions dapat memanfaatkan perubahan repository untuk menjalankan pipeline.

### 9.4 Team Collaboration

Commit message dan diff membantu anggota tim memahami perubahan yang dilakukan developer lain.

### 9.5 Change Tracking

Commit history membantu tim meninjau perubahan project dari waktu ke waktu.

---

# 10. Cleanup

Jika ingin menghapus project lab setelah praktik selesai:

Pastikan berada di luar direktori repository.

```bash
cd ~
```

Kemudian jalankan:

```bash
rm -rf ~/git-basic-operations-lab
```

**Warning:** Command `rm -rf` menghapus direktori beserta seluruh isinya secara permanen.

Jika ingin mempertahankan hasil praktik untuk dokumentasi GitHub, jangan menjalankan cleanup.

---

# 11. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan lab.

1. Apa perbedaan Working Area dan Staging Area?
2. Mengapa Git membutuhkan Staging Area?
3. Apa fungsi `git status`?
4. Apa fungsi `git add`?
5. Apa fungsi `git reset`?
6. Apa perbedaan `git reset` dan `git rm`?
7. Mengapa wildcard perlu menggunakan tanda kutip?
8. Apa fungsi `git commit -m`?
9. Mengapa commit message harus jelas?
10. Apa yang dimaksud dengan snapshot?
11. Apa fungsi `git diff`?
12. Apa yang terjadi ketika menjalankan `git rm file3`?
13. Mengapa penghapusan file perlu di-commit?
14. Mengapa staging dan committing penting dalam workflow DevOps?

---

# 12. Completion Checklist

### Git Change Tracking

- [ ] Memahami Working Area.
- [ ] Memahami Staging Area.
- [ ] Memahami Repository History.
- [ ] Memahami tiga tahapan Git Change Tracking.

### Git Staging

- [ ] Memeriksa status repository.
- [ ] Memasukkan file menggunakan `git add`.
- [ ] Memasukkan beberapa file.
- [ ] Mengeluarkan file menggunakan `git reset`.
- [ ] Menggunakan wildcard.
- [ ] Melakukan staging directory.

### Git Committing

- [ ] Membuat commit pertama.
- [ ] Menulis commit message.
- [ ] Memahami snapshot.
- [ ] Memeriksa hasil commit.
- [ ] Memahami fungsi `git diff`.

### Git File Removal

- [ ] Membuat file3.
- [ ] Melakukan staging file3.
- [ ] Melakukan commit file3.
- [ ] Menghapus file3 menggunakan `git rm`.
- [ ] Memeriksa penghapusan file.
- [ ] Melakukan commit penghapusan file.

### Troubleshooting

- [ ] Melakukan negative test.
- [ ] Memahami commit tanpa staging.
- [ ] Memahami unstaging tanpa menghapus file.
- [ ] Memeriksa repository setelah troubleshooting.

### Documentation

- [ ] Mengambil screenshot setiap tahap penting.
- [ ] Menyimpan output terminal.
- [ ] Menyiapkan dokumentasi untuk GitHub.

---

# 13. Lab Completion Summary

**Lab:** Git Staging and Committing Changes

**Status:** In Progress

**Total Tasks:** 11

**Main Skills Practiced:**

- Working Area.
- Staging Area.
- Git Status.
- Git Add.
- Git Reset.
- Git Commit.
- Git Diff.
- Git RM.
- Commit History.
- Git Troubleshooting.

**Next Lesson:**

Git Branching and Merging.

---

# 14. Source Notes

- **[Dokumentasi]** Menjadi sumber utama penjelasan Working Area, Staging Area, Git Status, Git Add, Git Reset, Git Commit, Git Diff, dan Git RM.
- **[Transcript]** Digunakan untuk memperjelas alasan penggunaan Staging Area, analogi kamera, penggunaan wildcard, commit message, dan proses tracking changes.
- **[Tambahan]** Negative test, verification, screenshot guide, troubleshooting, dan production relevance ditambahkan sebagai konteks praktik DevOps.
- **Catatan:** Expected output merupakan contoh. Hasil aktual harus diambil dari terminal saat praktik.