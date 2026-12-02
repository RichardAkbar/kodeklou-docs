
# Demo: Initialize a Git Repository — Git File States & Commit Management

> **Level:** Beginner  
> **Category:** Version Control / Git  
> **Source:** KodeKloud — Git for Beginners  
> **Material:** Demo Initialize a GIT Repository

## 1. TL;DR

- Git memiliki beberapa file states: Untracked, Modified, dan Staged.
- `git add` memasukkan perubahan ke Staging Area.
- `git restore` dapat membuang perubahan pada Working Directory dengan mengembalikan isi file dari Staging Area.
- `git restore --staged` mengeluarkan perubahan dari Staging Area.
- Atomic commits membantu menjaga riwayat perubahan tetap terorganisasi.
- `.gitignore` digunakan untuk mencegah file tertentu dimasukkan ke tracking Git.
- `git rm --cached` menghapus file dari Git index tanpa menghapus file lokal.

## 2. Prasyarat

Sebelum mempelajari materi ini, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Repository | Tempat Git mengelola riwayat project |
| Working Directory | Direktori tempat kita membuat dan mengubah file |
| Staging Area | Area untuk mempersiapkan perubahan sebelum commit |
| Commit | Snapshot perubahan yang disimpan dalam repository |
| Tracked File | File yang sudah diketahui dan dikelola Git |
| Untracked File | File yang belum dimasukkan ke tracking Git |

Perintah dasar yang sudah dipelajari:

```bash
git init
git status
git add
git commit
```

## 3. Konsep Inti

### 3.1 Git File States

[Dokumentasi] Git mengidentifikasi kondisi file berdasarkan hubungan file dengan repository dan Staging Area.

Ada beberapa kondisi utama yang perlu dipahami.

| File State | Penjelasan |
|---|---|
| Untracked | File baru yang belum dikelola Git |
| Modified | File tracked yang mengalami perubahan di Working Directory |
| Staged | Perubahan yang sudah dimasukkan ke Staging Area |
| Committed | Perubahan yang sudah disimpan dalam commit |

Perhatikan bahwa `Committed` bukan status yang ditampilkan sebagai kategori terpisah oleh `git status`. Istilah ini menggambarkan perubahan yang sudah tersimpan dalam riwayat repository.

### 3.2 Untracked File

[Dokumentasi] Ketika membuat file baru di dalam repository, Git mendeteksinya sebagai Untracked File.

Contoh:

```bash
echo "line1" > story1.txt
git status
```

Output:

```text
Untracked files:
  story1.txt
```

Artinya:

- File sudah ada di Working Directory.
- Git mengetahui keberadaan file tersebut.
- File belum dimasukkan ke Staging Area.
- File belum menjadi bagian dari commit.

Untuk mulai melacaknya:

```bash
git add story1.txt
```

### 3.3 Modified File

[Dokumentasi] Setelah file berhasil di-commit, kemudian isinya diubah, Git akan mendeteksi perubahan tersebut sebagai Modified.

Contoh:

```bash
echo "line2" >> story1.txt
git status
```

Output:

```text
Changes not staged for commit:
  modified: story1.txt
```

Artinya file sudah tracked, tetapi perubahan terbarunya belum dimasukkan ke Staging Area.

Periksa perubahannya:

```bash
git diff
```

`git diff` menampilkan perbedaan antara Working Directory dan Staging Area.

### 3.4 Staged Changes

[Dokumentasi] File masuk ke Staging Area setelah menjalankan `git add`.

```bash
git add story1.txt
git status
```

Output:

```text
Changes to be committed:
  modified: story1.txt
```

Artinya perubahan sudah dipersiapkan untuk commit.

Untuk melihat perubahan yang sudah di-stage:

```bash
git diff --cached
```

### 3.5 Commit

[Dokumentasi] Commit menyimpan snapshot perubahan yang sudah berada di Staging Area.

Contoh:

```bash
git commit -m "Updated first story"
```

Setelah commit berhasil, Git mencatat perubahan dalam riwayat repository.

Periksa:

```bash
git log --oneline
git status
```

Output status yang diharapkan:

```text
nothing to commit, working tree clean
```

> [!IMPORTANT]
> Commit tidak otomatis menyimpan seluruh perubahan di Working Directory. Hanya perubahan yang berada di Staging Area yang dimasukkan ke commit.

## 4. Diagram

### 4.1 Git File Lifecycle

```mermaid
flowchart TD
    A["Create New File"] --> B["Untracked"]
    B -->|git add| C["Staged"]
    C -->|git commit| D["Committed"]
    D -->|Modify File| E["Modified"]
    E -->|git add| C
    E -->|git restore| D
```

Diagram ini menggambarkan alur dasar file baru sampai menjadi bagian dari commit.

### 4.2 Working Directory, Staging Area, dan Repository

```mermaid
flowchart LR
    A["Working Directory"] -->|"git add"| B["Staging Area"]
    B -->|"git commit"| C["Local Repository"]
    A -->|"git restore"| A
    B -->|"git restore --staged"| A
```

Penjelasan:

- Working Directory: tempat perubahan dilakukan.
- Staging Area: tempat perubahan dipersiapkan.
- Local Repository: tempat commit disimpan.

## 5. Cara Kerja / Alur

### 5.1 Mengembalikan Perubahan yang Tidak Disengaja

[Dokumentasi] Jika perubahan pada file tracked tidak disengaja dan belum di-stage, gunakan:

```bash
git restore story1.txt
```

Perintah tersebut mengembalikan isi file Working Directory berdasarkan versi yang ada di Staging Area.

Jika belum ada perubahan staged sebelumnya, biasanya versi tersebut sama dengan versi pada commit terakhir.

> [!WARNING]
> `git restore` dapat menghapus perubahan lokal yang belum di-stage. Pastikan perubahan tersebut memang tidak diperlukan sebelum menjalankannya.

### 5.2 Mengubah dan Commit File

Jika perubahan memang disengaja:

```bash
echo "line2" >> story1.txt
git status
git add story1.txt
git commit -m "Updated first story"
```

Alurnya:

1. Mengubah file.
2. Memeriksa status.
3. Memasukkan perubahan ke Staging Area.
4. Membuat commit.

### 5.3 Mengelola Multiple Changes

[Dokumentasi] Git memungkinkan kita mengubah beberapa file sekaligus.

Contoh:

```bash
echo "line3" >> story1.txt
echo "line1" > story2.txt
git status
```

Hasilnya:

- `story1.txt` berstatus Modified.
- `story2.txt` berstatus Untracked.

Untuk memasukkan keduanya ke Staging Area:

```bash
git add .
```

Kemudian:

```bash
git commit -m "Updated first story and added second story"
```

`git add .` menambahkan perubahan yang relevan di direktori saat ini dan subdirektorinya.

### 5.4 Atomic Commit

[Dokumentasi] Atomic commit berarti satu commit berisi satu kelompok perubahan yang saling berkaitan dan memiliki tujuan yang jelas.

Contoh commit yang baik:

```text
Add login page
Fix navigation button
Update homepage subtitle
```

Contoh commit yang kurang baik:

```text
Updated website and fixed some bugs
```

Mengapa atomic commits penting?

- Riwayat project lebih mudah dibaca.
- Perubahan lebih mudah ditinjau.
- Debugging lebih terarah.
- Revert perubahan tertentu lebih mudah dilakukan.
- Kolaborasi antar-developer lebih terorganisasi.

Atomic commit tidak berarti satu commit hanya boleh berisi satu file. Beberapa file boleh berada dalam satu commit jika perubahan tersebut merupakan satu kesatuan pekerjaan.

Contoh: memperbaiki satu bug yang membutuhkan perubahan pada file JavaScript dan CSS dapat disimpan dalam satu commit.

### 5.5 Memisahkan Commit Berdasarkan File

[Dokumentasi] Tidak semua perubahan harus dimasukkan ke satu commit.

Misalnya:

- `story1.txt` berisi perubahan pertama.
- `story2.txt` berisi perubahan kedua.

Kita bisa memasukkan file satu per satu:

```bash
git add story1.txt
git commit -m "Update first story"

git add story2.txt
git commit -m "Update second story"
```

Dengan cara ini, setiap commit memiliki tujuan yang lebih spesifik.

### 5.6 Mengeluarkan File dari Staging Area

[Dokumentasi] Jika file sudah di-stage tetapi belum ingin di-commit, gunakan:

```bash
git restore --staged story1.txt
```

Perintah ini mengeluarkan perubahan dari Staging Area.

Perubahan pada file lokal tetap ada dan akan terlihat sebagai Modified jika file tersebut sebelumnya sudah tracked.

Perbedaan penting:

| Command | Fungsi |
|---|---|
| `git restore file` | Mengembalikan perubahan Working Directory dari index |
| `git restore --staged file` | Mengeluarkan perubahan dari Staging Area |
| `git restore --staged --worktree file` | Mengembalikan index dan Working Directory berdasarkan sumber restore yang digunakan |

### 5.7 File Staged dan Modified Secara Bersamaan

[Dokumentasi] Satu file dapat memiliki perubahan staged sekaligus perubahan unstaged.

Contoh:

```bash
echo "line4" >> story1.txt
git add story1.txt

echo "line5" >> story1.txt
git status
```

Git akan menampilkan:

```text
Changes to be committed:
  modified: story1.txt

Changes not staged for commit:
  modified: story1.txt
```

Mengapa?

1. `git add` mengambil kondisi file pada saat perintah dijalankan dan menyimpannya di index.
2. Setelah itu, file kembali diubah.
3. Perubahan terbaru belum di-stage.

Artinya, commit berikutnya akan memasukkan versi yang sudah di-stage, bukan otomatis memasukkan perubahan terbaru.

Untuk mengembalikan Working Directory ke versi staged:

```bash
git restore story1.txt
```

### 5.8 Mengelola File Personal dengan git rm --cached

[Dokumentasi] Terkadang ada file personal yang tidak ingin dimasukkan ke repository.

Contoh:

```bash
echo "My personal ideas" > notes.txt
git add .
```

Jika `notes.txt` ikut di-stage secara tidak sengaja, keluarkan dari Git index menggunakan:

```bash
git rm --cached notes.txt
```

Perbedaan:

| Command | Efek |
|---|---|
| `git rm file` | Menghapus file dari Working Directory dan index |
| `git rm --cached file` | Menghapus file dari index, tetapi mempertahankan file lokal |

### 5.9 Menggunakan .gitignore

[Dokumentasi] Agar file tertentu tidak terus-menerus terdeteksi sebagai file yang perlu ditambahkan, gunakan `.gitignore`.

Buat file:

```bash
touch .gitignore
```

Tambahkan nama file:

```bash
echo "notes.txt" >> .gitignore
```

Periksa:

```bash
cat .gitignore
git status
```

Sekarang `notes.txt` akan diabaikan oleh Git selama belum tracked dan tidak ada aturan lain yang mengubah perilakunya.

Contoh isi `.gitignore`:

```gitignore
# Personal files
notes.txt

# Log files
*.log

# Temporary files
*.tmp

# Build artifacts
build/
target/

# Environment secrets
.env
```

> [!IMPORTANT]
> `.gitignore` tidak otomatis menghentikan tracking file yang sudah masuk ke repository. Jika file sudah tracked, kamu perlu menghapusnya dari index terlebih dahulu, misalnya menggunakan `git rm --cached`.

## 6. Cheat Sheet Command

```bash
# Memeriksa status repository
git status

# Melihat perubahan yang belum di-stage
git diff

# Melihat perubahan yang sudah di-stage
git diff --cached

# Menambahkan satu file ke Staging Area
git add story1.txt

# Menambahkan semua perubahan dari direktori saat ini
git add .

# Membuat commit dengan pesan
git commit -m "Update first story"

# Melihat riwayat commit
git log --oneline

# Mengembalikan perubahan unstaged dari index
git restore story1.txt

# Mengeluarkan file dari Staging Area
git restore --staged story1.txt

# Menghapus file dari index tetapi mempertahankan file lokal
git rm --cached notes.txt

# Melihat isi .gitignore
cat .gitignore
```

## 7. Hands-on Lab

### Objective

Membangun pemahaman tentang file states dan pengelolaan commit menggunakan skenario dokumentasi infrastructure.

### Skenario

Kamu sedang mengembangkan dokumentasi DevOps project. Ada beberapa perubahan yang harus dikelola:

- Menambahkan dokumentasi monitoring.
- Memperbarui dokumentasi architecture.
- Memisahkan perubahan yang tidak berkaitan.
- Mengabaikan file personal.

### Task 1 — Membuat File

```bash
mkdir git-state-demo
cd git-state-demo
git init

echo "# Infrastructure Documentation" > README.md
git add README.md
git commit -m "Add initial documentation"
```

### Task 2 — Membuat Modified File

```bash
echo "Monitoring architecture" >> README.md
git status
git diff
```

Amati status Modified.

### Task 3 — Menggunakan Staging Area

```bash
git add README.md
git status
git diff --cached
```

Amati perubahan yang sudah di-stage.

### Task 4 — Negative Test: Staged dan Modified

```bash
echo "Additional monitoring details" >> README.md
git status
```

Perhatikan apakah file muncul pada dua bagian status Git.

### Task 5 — Memisahkan Perubahan

```bash
git restore README.md
git status
```

Amati bahwa perubahan unstaged dihapus, tetapi versi yang sudah di-stage tetap tersedia.

Buat commit:

```bash
git commit -m "Add monitoring architecture"
```

### Task 6 — Menggunakan .gitignore

```bash
echo "personal notes" > notes.txt
echo "notes.txt" > .gitignore
git status
```

Periksa apakah `notes.txt` masih ditampilkan sebagai Untracked File.

### Task 7 — Memeriksa Riwayat

```bash
git log --oneline
git status
```

Pastikan riwayat commit dapat dibaca dan Working Tree bersih.

## 8. Penerapan di Production

### 8.1 Application Development

Developer mengelola perubahan source code dengan commit yang terpisah berdasarkan fitur atau bug fix.

Contoh:

```text
Add user authentication
Fix login validation
Update API response handling
```

### 8.2 Infrastructure as Code

Dalam project Terraform, perubahan sebaiknya dipisahkan berdasarkan tujuan.

Contoh:

```text
Add VPC networking module
Configure public subnet
Update EC2 security group
```

### 8.3 Kubernetes

Perubahan manifest Kubernetes juga dapat dikelola dengan atomic commits.

Contoh:

```text
Add nginx deployment manifest
Configure service exposure
Update resource limits
```

### 8.4 CI/CD Pipeline

Git commit dapat menjadi pemicu pipeline CI/CD.

Contoh alur:

```mermaid
flowchart TD
    A["Developer Changes Code"] --> B["git add"]
    B --> C["git commit"]
    C --> D["Push to Remote Repository"]
    D --> E["CI/CD Pipeline"]
    E --> F["Build and Test"]
    F --> G["Deploy"]
```

## 9. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| `git add .` | Cepat memasukkan banyak perubahan | Bisa memasukkan file yang tidak diinginkan | Perubahan yang memang saling berkaitan |
| `git add file` | Kontrol staging lebih spesifik | Memerlukan pemilihan file satu per satu | Memisahkan perubahan |
| Atomic commits | History lebih jelas | Membutuhkan disiplin saat commit | Tim development dan production |
| `.gitignore` | Mencegah file tertentu masuk tracking | Tidak menghapus file yang sudah tracked | Log, cache, temporary files |
| `git rm --cached` | File lokal tetap tersedia | File masih terlihat sebagai Untracked jika tidak di-ignore | Menghentikan tracking file lokal |

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| File tetap Modified | Perubahan belum di-stage | Jalankan `git add` |
| File tetap Untracked | File belum ditambahkan ke index | Jalankan `git add` atau masukkan ke `.gitignore` |
| Commit berisi perubahan yang tidak diinginkan | Terlalu banyak file masuk staging | Periksa `git status` dan gunakan `git restore --staged` |
| Perubahan hilang setelah restore | `git restore` membuang perubahan unstaged | Periksa perubahan dengan `git diff` sebelum restore |
| File di `.gitignore` masih muncul | File sudah tracked atau aturan ignore tidak cocok | Periksa tracking dan pola `.gitignore` |
| Commit message editor terbuka | `git commit` dijalankan tanpa `-m` | Isi pesan lalu simpan dan keluar dari editor |

## 11. Glossary

| Term | Meaning |
|---|---|
| Untracked | File belum dimasukkan ke tracking Git |
| Modified | File tracked mengalami perubahan |
| Staged | Perubahan sudah masuk ke index |
| Index | Struktur data Git yang merepresentasikan Staging Area |
| Atomic Commit | Commit dengan satu tujuan perubahan yang jelas |
| Working Tree | Kondisi file yang sedang digunakan |
| `.gitignore` | File aturan untuk mengabaikan file tertentu |
| `git restore` | Perintah untuk mengembalikan isi file |
| `git rm --cached` | Menghapus file dari index tanpa menghapus file lokal |
| Commit History | Riwayat commit repository |

## 12. Yang Saya Pelajari

- Saya memahami perbedaan Untracked, Modified, Staged, dan Committed.
- Saya memahami hubungan Working Directory, Staging Area, dan Local Repository.
- Saya dapat memisahkan perubahan menggunakan staging per file.
- Saya memahami pentingnya atomic commits untuk menjaga riwayat project.
- Saya dapat mengelola file yang tidak perlu masuk repository menggunakan `.gitignore`.

## 13. Checklist

- [ ] Memahami Untracked File.
- [ ] Memahami Modified File.
- [ ] Memahami Staged Changes.
- [ ] Memahami fungsi `git diff`.
- [ ] Memahami fungsi `git restore`.
- [ ] Memahami fungsi `git restore --staged`.
- [ ] Memahami atomic commits.
- [ ] Memahami `git rm --cached`.
- [ ] Memahami `.gitignore`.
- [ ] Memahami cara memisahkan perubahan dalam beberapa commit.

## 14. Referensi

- [KodeKloud — Demo Initialize a GIT Repository](https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/d50761b6-2b8d-4848-b7eb-363622d91975)
- [Git Documentation — git status](https://git-scm.com/docs/git-status)
- [Git Documentation — git add](https://git-scm.com/docs/git-add)
- [Git Documentation — git restore](https://git-scm.com/docs/git-restore)
- [Git Documentation — git rm](https://git-scm.com/docs/git-rm)
- [Git Documentation — gitignore](https://git-scm.com/docs/gitignore)
