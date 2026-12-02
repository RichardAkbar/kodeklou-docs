# Theory: Git Staging and Committing Changes

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux / Version Control  
> **Level:** Beginner  
> **Topic:** Git Staging and Committing Changes  
> **Source:** KodeKloud Documentation & Video Transcript  
> **Status:** Theory

---

## 1. TL;DR

Git Staging and Committing Changes merupakan proses untuk mengelola perubahan file sebelum menyimpannya ke dalam riwayat repository.

Proses ini terdiri dari tiga tahapan utama:

1. **Working Area:** Tempat developer membuat, mengubah, atau menghapus file.
2. **Staging Area:** Tempat memilih perubahan yang akan dimasukkan ke commit berikutnya.
3. **Committing Changes:** Proses menyimpan snapshot dari perubahan yang sudah berada di staging area.

Command penting:

| Command | Fungsi |
|---|---|
| `git status` | Memeriksa status perubahan file |
| `git add` | Memasukkan perubahan ke staging area |
| `git reset` | Mengeluarkan perubahan dari staging area |
| `git commit` | Menyimpan snapshot perubahan |
| `git diff` | Membandingkan perubahan file |
| `git rm` | Menghapus file sekaligus menyiapkan penghapusan untuk commit |

Git memungkinkan developer memilih perubahan yang ingin disimpan, sehingga setiap commit dapat merepresentasikan satu perubahan yang terstruktur dan memiliki tujuan jelas.

---

## 2. Tujuan Pembelajaran

Setelah mempelajari materi ini, saya diharapkan mampu:

1. Memahami konsep Working Area.
2. Memahami konsep Staging Area.
3. Memahami proses Git Commit.
4. Memahami tiga tahapan utama tracking changes.
5. Memeriksa perubahan menggunakan `git status`.
6. Memasukkan file ke staging area menggunakan `git add`.
7. Mengeluarkan file dari staging area menggunakan `git reset`.
8. Melakukan staging beberapa file menggunakan pattern.
9. Memahami penggunaan wildcard `*` pada Git command.
10. Melakukan commit menggunakan `git commit -m`.
11. Memahami fungsi commit message.
12. Memahami snapshot dan riwayat perubahan Git.
13. Memahami fungsi `git diff`.
14. Menghapus file menggunakan `git rm`.
15. Memahami bagaimana Git mengelola penambahan dan penghapusan file.

---

## 3. Prasyarat

Sebelum mempelajari materi ini, beberapa pengetahuan dasar yang diperlukan:

- Memahami dasar penggunaan Linux Terminal.
- Memahami konsep Git Repository.
- Memahami Git username dan email configuration.
- Memahami command `git init`.
- Memahami cara membuat file menggunakan `echo`.
- Memahami command `ls` dan `cat`.

### Tools yang Digunakan

| Tools | Fungsi |
|---|---|
| Linux Terminal | Menjalankan Git command |
| Git | Mengelola version control |
| Ubuntu / Debian | Linux Environment |
| Git Repository | Tempat mengelola perubahan project |

### Materi Sebelumnya

Lesson ini melanjutkan materi Git Basic Operations.

Konsep yang sudah dipelajari:

- Git Repository.
- Working Directory.
- Local Repository.
- Remote Repository.
- Git Configuration.
- Git Initialization.
- Tracking File Changes.

---

## 4. Konsep Inti

### 4.1 Git Change Tracking Process

[Dokumentasi]

Git menggunakan tiga tahapan utama untuk mengelola perubahan project.

1. Modifying files in the Working Area.
2. Staging Changes.
3. Committing Changes.

Ketiga tahapan tersebut membantu developer menentukan perubahan mana yang akan disimpan ke dalam riwayat repository.

### Git Change Tracking Workflow

```mermaid
flowchart TD
    A[Working Area]
    B[Staging Area]
    C[Local Repository]

    A -->|git add| B
    B -->|git commit| C

    A -.->|git status| D[Review Changes]
    B -.->|git status| D
    C -.->|git log| D
```

### 4.2 Working Area

[Dokumentasi]

Working Area atau Working Directory merupakan direktori project lokal tempat developer melakukan perubahan.

Semua aktivitas perubahan file dilakukan pada area ini.

Contohnya:

- Membuat file baru.
- Mengubah isi file.
- Menghapus file.
- Menambahkan source code.
- Memodifikasi configuration files.

Setiap kali developer mengubah sesuatu di dalam direktori project, Working Area akan mengalami perubahan.

### Contoh

Membuat dua file:

```bash
echo "This is the ORIGINAL line of code in file1" > file1
echo "This is the ORIGINAL line of code in file2" > file2
```

Kedua file tersebut dibuat di dalam Working Area.

### 4.3 Staging Area

[Dokumentasi]

Staging Area merupakan tempat untuk memilih perubahan yang ingin dimasukkan ke dalam commit berikutnya.

Git tidak langsung memasukkan seluruh perubahan Working Area ke dalam commit.

Developer harus menentukan file atau perubahan mana yang ingin disimpan.

Hal ini memberikan fleksibilitas dalam mengelola perubahan project.

### Mengapa Staging Area Dibutuhkan?

[Transcript]

Ada beberapa alasan mengapa Git menggunakan Staging Area.

**1. Menghindari Commit Perubahan yang Belum Selesai**

Misalnya developer menambahkan 50 baris kode hari ini dan berencana menambahkan 50 baris lagi besok.

Developer mungkin belum ingin menyimpan perubahan tersebut sebagai commit karena pekerjaan belum selesai.

**2. Mengelompokkan Perubahan yang Berkaitan**

Misalnya developer mengubah 10 file untuk menambahkan satu fitur baru.

Meskipun terdapat 10 file yang berubah, developer dapat memasukkan semuanya ke dalam satu commit karena perubahan tersebut memiliki satu tujuan.

**3. Memilih Perubahan yang Akan Disimpan**

Developer dapat menentukan file mana yang sudah siap dimasukkan ke dalam commit dan file mana yang masih dalam proses pengerjaan.

### Analogi Staging Area

[Transcript]

Staging Area dapat dianalogikan seperti kamera smartphone.

- Working Area: Objek yang sedang dilihat.
- Staging Area: Mengarahkan kamera dan menentukan objek yang ingin diambil.
- Commit: Menekan tombol kamera untuk mengambil dan menyimpan gambar.

Dengan kata lain, staging merupakan proses memilih perubahan, sedangkan commit merupakan proses menyimpan snapshot perubahan tersebut.

### 4.4 Git Status

[Dokumentasi]

`git status` digunakan untuk melihat kondisi repository dan perubahan yang terjadi pada Working Area maupun Staging Area.

Command:

```bash
git status
```

Git dapat menampilkan informasi seperti:

- Current branch.
- Untracked files.
- Changes not staged for commit.
- Changes to be committed.
- Repository status.

### Contoh Sebelum Staging

```bash
git status
```

Contoh output:

```text
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        file1
        file2

nothing added to commit but untracked files present
```

Penjelasan:

- `On branch master`: Repository sedang berada pada branch master.
- `No commits yet`: Belum ada commit yang dibuat.
- `Untracked files`: File belum dimasukkan ke staging area.
- `nothing added to commit`: Belum ada perubahan yang siap di-commit.

### 4.5 Git Add

[Dokumentasi]

`git add` digunakan untuk memasukkan file atau perubahan dari Working Area ke Staging Area.

Contoh:

```bash
git add file1 file2
```

Command tersebut memasukkan `file1` dan `file2` ke staging area.

### Verify Staging Changes

Setelah menjalankan `git add`, periksa kembali status repository:

```bash
git status
```

Contoh output:

```text
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   file1
        new file:   file2
```

Penjelasan:

- `Changes to be committed`: Perubahan sudah berada di staging area.
- `new file`: File baru siap dimasukkan ke commit berikutnya.

Penting:

Staging belum berarti perubahan sudah disimpan dalam commit history.

Perubahan baru akan menjadi commit ketika developer menjalankan `git commit`.

### 4.6 Unstage Changes Using Git Reset

[Dokumentasi]

Terkadang developer memasukkan file ke staging area secara tidak sengaja.

Git menyediakan command `git reset` untuk mengeluarkan file dari staging area.

Contoh:

```bash
git reset file2
```

Command tersebut mengeluarkan `file2` dari staging area.

Namun, file tetap berada di Working Area.

### Sebelum Git Reset

```text
Changes to be committed:
    new file: file1
    new file: file2
```

### Setelah Git Reset

```text
Changes to be committed:
    new file: file1

Untracked files:
    file2
```

Penjelasan:

- `file1` tetap berada di staging area.
- `file2` kembali menjadi untracked file.
- File `file2` tidak dihapus dari direktori project.

### 4.7 Staging Multiple Files with Patterns

[Dokumentasi]

Dalam project yang besar, developer mungkin perlu memasukkan banyak file ke staging area.

Git menyediakan pattern untuk mempermudah proses tersebut.

### A. Stage HTML Files from Current Directory

```bash
git add "*.html"
```

Command tersebut digunakan untuk memasukkan file dengan ekstensi `.html` dari current directory.

Gunakan tanda kutip agar wildcard `*` tidak diproses terlebih dahulu oleh Bash shell.

### B. Stage an Entire Subdirectory

```bash
git add products/
```

Command tersebut memasukkan seluruh file dan subdirectory di dalam direktori `products/` ke staging area.

### C. Stage Only HTML Files from a Subdirectory

```bash
git add "products/*.html"
```

Command tersebut digunakan untuk memasukkan file HTML yang berada di dalam direktori `products/`.

### D. Unstage Multiple Files with a Pattern

```bash
git reset "products/*.html"
```

Command tersebut digunakan untuk mengeluarkan file HTML yang sesuai dengan pattern dari staging area.

### Summary of Git Staging Patterns

| Command | Fungsi |
|---|---|
| `git add "*.html"` | Stage file HTML dari current directory |
| `git add products/` | Stage seluruh isi direktori products |
| `git add "products/*.html"` | Stage file HTML dari direktori products |
| `git reset "products/*.html"` | Unstage file HTML sesuai pattern |

### Important Notes

[Transcript]

Ketika menggunakan wildcard `*`, gunakan tanda kutip untuk mencegah Bash shell melakukan expansion sebelum command diterima oleh Git.

Selalu periksa perubahan menggunakan:

```bash
git status
```

sebelum melakukan commit.

### 4.8 Git Commit

[Dokumentasi]

`git commit` digunakan untuk menyimpan snapshot dari perubahan yang sudah berada di Staging Area.

Commit merupakan proses ketika Git menyimpan kondisi file yang telah dipilih ke dalam repository history.

Contoh:

```bash
git commit -m "Added our first two files to get the project started"
```

Penjelasan:

- `git commit`: Menyimpan perubahan ke repository history.
- `-m`: Menambahkan commit message.
- `"Added our first two files to get the project started"`: Pesan yang menjelaskan perubahan.

### Contoh Output

```text
[master (root-commit) e354e75] Added our first two files to get the project started
 2 files changed, 2 insertions(+)
 create mode 100644 file1
 create mode 100644 file2
```

Output dapat berbeda sesuai repository dan commit yang dibuat.

### 4.9 Commit Message

[Transcript]

Commit message merupakan pesan singkat yang menjelaskan alasan atau tujuan perubahan yang dilakukan.

Commit message membantu anggota tim memahami perubahan yang disimpan.

Contoh:

```bash
git commit -m "Add initial project files"
```

Contoh lainnya:

```bash
git commit -m "Fix application configuration"
```

Gunakan tanda kutip pada commit message yang terdiri dari beberapa kata agar Bash memperlakukannya sebagai satu command-line argument.

### Mengapa Commit Message Penting?

- Membantu developer memahami riwayat perubahan.
- Memudahkan kolaborasi tim.
- Menjelaskan tujuan perubahan.
- Mempermudah proses troubleshooting.
- Membantu memahami perkembangan project.

### 4.10 Git Diff

[Dokumentasi]

`git diff` digunakan untuk membandingkan perubahan pada file.

Git diff membantu developer melihat baris kode yang ditambahkan atau dihapus.

Contoh perubahan:

```diff
- array = kmap_atomic(folio_page(folio, 0));
+ array = kmap_local_folio(folio, 0);
```

Penjelasan:

- Baris dengan tanda `-` menunjukkan kode lama yang dihapus.
- Baris dengan tanda `+` menunjukkan kode baru yang ditambahkan.

Dalam tampilan diff:

- Merah biasanya menunjukkan baris yang dihapus.
- Hijau biasanya menunjukkan baris yang ditambahkan.

Diff membantu anggota tim memahami secara detail perubahan yang dilakukan.

### 4.11 Reviewing Project History

[Dokumentasi]

Setiap commit menjadi bagian dari riwayat project.

Commit menyimpan snapshot kondisi project pada waktu tertentu.

Riwayat ini membantu developer mengetahui bagaimana project berkembang dari waktu ke waktu.

Commit message yang jelas membantu anggota tim memahami tujuan setiap perubahan.

### 4.12 Removing Files Using Git RM

[Dokumentasi]

Git juga dapat mengelola penghapusan file dari project.

Contoh skenario:

Developer menambahkan sebuah fitur melalui file `file3`, tetapi kemudian menemukan bug pada fitur tersebut dan memutuskan untuk menghapusnya.

### Step 1 — Create file3

```bash
echo "this feature is buggy" > file3
```

### Step 2 — Add file3 to Staging Area

```bash
git add file3
```

### Step 3 — Commit file3

```bash
git commit -m "Added new feature"
```

### Step 4 — Remove file3

```bash
git rm file3
```

Command tersebut melakukan dua hal:

1. Menghapus file dari Working Tree.
2. Memasukkan perubahan penghapusan ke Staging Area.

### Step 5 — Verify File Removal

```bash
ls
```

Contoh output:

```text
file1  file2
```

### Step 6 — Commit File Removal

```bash
git commit -m "Removed buggy feature file3"
```

Setelah commit berhasil, penghapusan file tersebut tercatat dalam repository history.

### 4.13 Types of Changes Tracked by Git

[Transcript]

Dalam materi ini, terdapat dua jenis perubahan yang dijelaskan secara langsung melalui demo:

**1. Adding New Files**

Developer menambahkan file baru ke project.

Contoh:

```bash
git add file1 file2
git commit -m "Add initial project files"
```

**2. Removing Files**

Developer menghapus file dari project.

Contoh:

```bash
git rm file3
git commit -m "Remove buggy feature"
```

Transcript juga menjelaskan bahwa Git dapat melacak perubahan pada file yang sudah ada, termasuk perubahan baris kode.

---

## 5. Git Staging and Committing Workflow

[Dokumentasi]

Proses tracking changes pada Git terdiri dari tiga tahapan utama.

### Workflow Diagram

```mermaid
flowchart TD
    A[Modify Files]
    B[Working Area]
    C[Review Changes]
    D[git status]
    E[Stage Changes]
    F[Staging Area]
    G[Review Staged Changes]
    H[git status]
    I[Commit Changes]
    J[git commit]
    K[Repository History]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
```

### Penjelasan Workflow

1. Developer membuat atau mengubah file di Working Area.
2. Developer memeriksa perubahan menggunakan `git status`.
3. Developer memilih perubahan yang ingin dimasukkan ke staging area.
4. Developer menjalankan `git add`.
5. Developer memeriksa kembali staging area menggunakan `git status`.
6. Developer menyimpan perubahan menggunakan `git commit`.
7. Git membuat snapshot dan menyimpan perubahan ke repository history.

### Mental Model

Ingat tiga konsep utama:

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

**Working Area:** Tempat melakukan perubahan.

**Staging Area:** Tempat memilih perubahan yang akan disimpan.

**Commit:** Proses menyimpan snapshot perubahan.

---

## 6. Git Commands and Practical Examples

### 6.1 Create Project Files

```bash
echo "This is the ORIGINAL line of code in file1" > file1
echo "This is the ORIGINAL line of code in file2" > file2
```

### 6.2 Check Repository Status

```bash
git status
```

### 6.3 Add Files to Staging Area

```bash
git add file1 file2
```

### 6.4 Unstage a File

```bash
git reset file2
```

### 6.5 Stage HTML Files

```bash
git add "*.html"
```

### 6.6 Stage an Entire Directory

```bash
git add products/
```

### 6.7 Stage HTML Files from a Directory

```bash
git add "products/*.html"
```

### 6.8 Unstage Multiple HTML Files

```bash
git reset "products/*.html"
```

### 6.9 Commit Changes

```bash
git commit -m "Added our first two files to get the project started"
```

### 6.10 Create a New File

```bash
echo "this feature is buggy" > file3
```

### 6.11 Stage and Commit New File

```bash
git add file3
git commit -m "Added new feature"
```

### 6.12 Remove a File

```bash
git rm file3
```

### 6.13 Commit File Removal

```bash
git commit -m "Removed buggy feature file3"
```

---

## 7. Cheat Sheet Command

| Command | Fungsi |
|---|---|
| `git status` | Memeriksa status repository |
| `git add file1` | Memasukkan file ke staging area |
| `git add file1 file2` | Memasukkan beberapa file |
| `git add .` | Memasukkan perubahan dalam current directory |
| `git add "*.html"` | Stage file HTML sesuai pattern |
| `git add products/` | Stage seluruh direktori products |
| `git add "products/*.html"` | Stage file HTML dalam products |
| `git reset file2` | Mengeluarkan file dari staging area |
| `git reset "products/*.html"` | Unstage file sesuai pattern |
| `git commit -m "message"` | Menyimpan snapshot perubahan |
| `git diff` | Membandingkan perubahan |
| `git rm file3` | Menghapus file dan men-stage penghapusannya |

---

## 8. Penerapan di Production

[Tambahan]

Git Staging and Committing Changes merupakan bagian penting dalam workflow DevOps dan software development.

### 8.1 Source Code Management

Developer dapat memilih perubahan source code yang sudah siap sebelum membuat commit.

Contohnya:

- Menambahkan fitur baru.
- Memperbaiki bug.
- Mengubah application configuration.
- Menghapus file yang tidak diperlukan.

### 8.2 Infrastructure as Code

File infrastructure dapat dikelola melalui Git.

Contohnya:

- Terraform configuration.
- Ansible Playbook.
- Kubernetes manifests.
- Dockerfile.
- Helm charts.

Staging membantu developer memilih perubahan infrastructure yang ingin disimpan dalam satu commit.

### 8.3 CI/CD Pipeline

Git commit dapat menjadi bagian dari workflow yang digunakan oleh CI/CD tools seperti Jenkins dan GitHub Actions.

Commit membantu tim mengidentifikasi perubahan yang menjadi bagian dari proses pengembangan aplikasi.

### 8.4 Team Collaboration

Commit message dan diff membantu anggota tim memahami perubahan yang dilakukan developer lain.

### 8.5 Change Tracking and Troubleshooting

Git menyimpan snapshot perubahan sehingga tim dapat meninjau perubahan project dari waktu ke waktu.

---

## 9. Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| File tidak masuk staging | Belum menjalankan `git add` | Jalankan `git status` |
| File masih untracked | Belum dimasukkan ke staging area | Jalankan `git add` |
| File tidak muncul sebagai staged | Salah memilih file atau pattern | Periksa `git status` |
| File tidak sengaja masuk staging | Salah menjalankan `git add` | Gunakan `git reset` |
| Commit gagal karena identity | Username atau email belum dikonfigurasi | Periksa `git config --list` |
| Commit tidak menyimpan file | File belum masuk staging area | Jalankan `git add` lalu commit |
| File terhapus dari project | Menggunakan `git rm` | Periksa status dan repository |

### Useful Investigation Commands

**Memeriksa repository:**

```bash
git status
```

**Memeriksa perubahan:**

```bash
git diff
```

**Memeriksa konfigurasi:**

```bash
git config --list
```

**Memeriksa file:**

```bash
ls -la
```

**Memeriksa isi file:**

```bash
cat file1
```

---

## 10. Glossary

| Term | Definition |
|---|---|
| Working Area | Direktori project tempat developer melakukan perubahan |
| Working Directory | Area kerja lokal project |
| Staging Area | Tempat memilih perubahan sebelum commit |
| Staging | Proses memasukkan perubahan ke staging area |
| Commit | Proses menyimpan snapshot perubahan |
| Commit Message | Pesan yang menjelaskan tujuan perubahan |
| Snapshot | Gambaran kondisi file yang disimpan pada suatu commit |
| Untracked Files | File yang belum dikelola dalam tracking Git |
| `git status` | Command untuk memeriksa status repository |
| `git add` | Command untuk memasukkan perubahan ke staging area |
| `git reset` | Command untuk mengeluarkan perubahan dari staging area |
| `git commit` | Command untuk menyimpan snapshot perubahan |
| `git diff` | Command untuk membandingkan perubahan |
| `git rm` | Command untuk menghapus file dan men-stage penghapusannya |
| Wildcard | Karakter pattern seperti `*` untuk mencocokkan nama file |
| Repository History | Riwayat perubahan yang tersimpan dalam Git |

---

## 11. Knowledge Check

Jawab pertanyaan berikut setelah mempelajari materi.

1. Apa yang dimaksud dengan Working Area?
2. Apa yang dimaksud dengan Staging Area?
3. Apa fungsi utama Staging Area?
4. Apa saja tiga tahapan utama Git Change Tracking?
5. Apa fungsi `git status`?
6. Apa fungsi `git add`?
7. Apa perbedaan Working Area dan Staging Area?
8. Mengapa Git tidak otomatis memasukkan semua perubahan ke dalam commit?
9. Bagaimana cara memasukkan dua file ke staging area?
10. Apa fungsi `git reset file2`?
11. Apa perbedaan `git reset` dan `git rm` dalam contoh materi ini?
12. Mengapa wildcard `*` perlu menggunakan tanda kutip?
13. Apa fungsi `git commit -m`?
14. Mengapa commit message penting?
15. Apa yang dimaksud dengan snapshot dalam Git?
16. Apa fungsi `git diff`?
17. Apa fungsi `git rm file3`?
18. Mengapa perubahan penghapusan file perlu di-commit?
19. Apa perbedaan file yang berstatus untracked dan staged?
20. Mengapa staging dan committing penting dalam workflow DevOps?

---

## 12. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git Change Tracking terdiri dari tiga tahapan utama.
2. Working Area merupakan tempat developer membuat atau mengubah file.
3. Staging Area digunakan untuk memilih perubahan yang akan di-commit.
4. Git tidak otomatis memasukkan semua perubahan ke staging area.
5. `git status` digunakan untuk memeriksa kondisi repository.
6. `git add` digunakan untuk memasukkan perubahan ke staging area.
7. `git reset` digunakan untuk mengeluarkan file dari staging area.
8. Git mendukung staging beberapa file menggunakan pattern.
9. Wildcard `*` perlu menggunakan tanda kutip dalam contoh pattern yang diberikan.
10. `git commit` digunakan untuk menyimpan snapshot perubahan.
11. Commit message membantu menjelaskan tujuan perubahan.
12. `git diff` digunakan untuk membandingkan perubahan file.
13. Git dapat mencatat penambahan dan penghapusan file.
14. `git rm` menghapus file dari Working Tree sekaligus men-stage penghapusannya.
15. Commit history membantu developer memahami perubahan project dari waktu ke waktu.

---

## 13. Checklist Pembelajaran

### Git Change Tracking

- Memahami Working Area.
- Memahami Staging Area.
- Memahami Commit.
- Memahami tiga tahapan Git Change Tracking.
- Memahami fungsi `git status`.

### Git Staging

- Memahami fungsi `git add`.
- Memasukkan satu file ke staging area.
- Memasukkan beberapa file ke staging area.
- Memahami penggunaan wildcard.
- Memasukkan seluruh subdirectory ke staging area.
- Mengeluarkan file dari staging area menggunakan `git reset`.
- Memeriksa perubahan menggunakan `git status`.

### Git Committing

- Memahami fungsi `git commit`.
- Membuat commit message.
- Memahami snapshot.
- Memahami repository history.
- Memahami fungsi `git diff`.

### Git File Removal

- Membuat file baru.
- Menambahkan file ke staging area.
- Melakukan commit.
- Menghapus file menggunakan `git rm`.
- Memeriksa penghapusan file.
- Melakukan commit penghapusan file.

---

## 14. Hands-on Lab

> **Status:** Belum dikerjakan.

Hands-on Lab akan dibuat setelah seluruh materi Theory selesai dipelajari.

### Rencana Praktik

1. Memeriksa kondisi repository menggunakan `git status`.
2. Membuat dua file project.
3. Memeriksa status untracked files.
4. Memasukkan file ke staging area menggunakan `git add`.
5. Memverifikasi staging area.
6. Mengeluarkan salah satu file dari staging area menggunakan `git reset`.
7. Melakukan staging beberapa file menggunakan pattern.
8. Memahami penggunaan wildcard dengan tanda kutip.
9. Membuat commit pertama.
10. Memeriksa hasil commit.
11. Membuat file baru bernama `file3`.
12. Melakukan staging dan commit file3.
13. Menghapus file3 menggunakan `git rm`.
14. Memeriksa perubahan penghapusan file.
15. Melakukan commit penghapusan file.
16. Melakukan negative test dan troubleshooting.

---

## 15. Referensi

**Primary Source:**

KodeKloud — Linux Foundation Certified System Administrator (LFCS)

**Lesson:** Git Staging and Committing Changes

**Documentation Topics:**

- Modifying Files in the Working Area
- Staging Changes
- Git Status
- Git Add
- Unstaging Changes
- Staging Multiple Files with Patterns
- Committing Changes
- Reviewing Project History
- Removing Files

**Course:**

Linux Foundation Certified System Administrator (LFCS)

---

## 16. Source Notes

- **[Dokumentasi]** Menjadi sumber utama penjelasan Working Area, Staging Area, Git Add, Git Reset, Git Commit, Git Diff, dan Git RM.
- **[Transcript]** Digunakan untuk memperjelas alasan penggunaan Staging Area, analogi kamera, penggunaan wildcard, commit message, dan proses tracking changes.
- **[Tambahan]** Penerapan Git Staging and Committing dalam Source Code Management, Infrastructure as Code, CI/CD, dan troubleshooting diberikan sebagai konteks pekerjaan DevOps, Cloud, dan SRE.
- **Catatan:** Materi ini berfokus pada proses staging dan committing perubahan. Materi selanjutnya akan membahas pengelolaan perubahan project yang lebih lanjut. 