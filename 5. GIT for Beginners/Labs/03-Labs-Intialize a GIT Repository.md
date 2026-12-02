
# Lab: Initialize a Git Repository

> **Level:** Beginner  
> **Durasi:** 30–45 menit  
> **Environment:** Windows PowerShell + Git  
> **Related Topic:** Git for Beginners — Initialize a Git Repository

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Menginisialisasi local Git repository menggunakan `git init`.
- Memahami fungsi direktori `.git`.
- Memeriksa kondisi repository menggunakan `git status`.
- Membedakan Untracked Files dan Staged Changes.
- Memasukkan file ke Staging Area menggunakan `git add`.
- Membuat commit pertama menggunakan `git commit`.
- Memahami alur Working Directory → Staging Area → Local Repository.

## 2. Skenario

Kamu adalah Junior DevOps Engineer yang sedang memulai project dokumentasi infrastructure.

Tim ingin menyimpan file konfigurasi dan dokumentasi project menggunakan Git agar setiap perubahan dapat dilacak.

Kamu diminta menyiapkan repository lokal bernama:

`devops-infrastructure-docs`

Repository tersebut akan berisi:

- `README.md` — dokumentasi utama project.
- `architecture.md` — dokumentasi arsitektur infrastructure.
- `deployment.md` — prosedur deployment.

Sebelum project dikembangkan lebih jauh, kamu harus menginisialisasi repository dan membuat commit pertama.

## 3. Prasyarat

Pastikan Git sudah terinstall.

Periksa instalasi:

```bash
git --version
```

Contoh output:

```text
git version 2.x.x
```

Periksa konfigurasi identitas Git:

```bash
git config --global user.name
git config --global user.email
```

Jika belum dikonfigurasi, jalankan:

```bash
git config --global user.name "Richard Akbar"
git config --global user.email "email-kamu@example.com"
```

> [!NOTE]
> Ganti email dengan email GitHub yang ingin kamu gunakan. Konfigurasi identitas ini digunakan Git untuk mencatat author pada commit.

**Terminal yang digunakan:** Windows PowerShell.

Perintah `mkdir`, `cd`, dan `New-Item` digunakan untuk membuat direktori dan file. Jika menggunakan Git Bash, kamu juga bisa menggunakan `touch`.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Project Directory"] --> B["git init"]
    B --> C["Local Git Repository"]
    C --> D["Working Directory"]
    D --> E["Create Project Files"]
    E --> F["git status"]
    F --> G["Untracked Files"]
    G --> H["git add"]
    H --> I["Staging Area"]
    I --> J["git commit"]
    J --> K["Local Repository"]
```

Alur yang perlu dipahami:

1. `git init` menginisialisasi repository.
2. File dibuat di Working Directory.
3. `git status` memeriksa kondisi file.
4. `git add` memasukkan file ke Staging Area.
5. `git commit` menyimpan snapshot perubahan ke Local Repository.

---

## 5. Task 1 — Membuat Project Directory

### Objective

Membuat direktori project yang akan dikelola menggunakan Git.

### Steps

1. Buka Windows PowerShell.
2. Masuk ke direktori tempat kamu menyimpan latihan.

Contoh:

```powershell
cd $HOME\Documents
```

3. Buat direktori project:

```powershell
mkdir devops-infrastructure-docs
```

4. Masuk ke direktori tersebut:

```powershell
cd devops-infrastructure-docs
```

5. Periksa lokasi saat ini:

```powershell
Get-Location
```

### Verification

Jalankan:

```powershell
Get-ChildItem -Force
```

### Expected Output

Direktori masih kosong.

```text
Directory: ...\devops-infrastructure-docs

Mode                 Name
----                 ----
```

### Checkpoint

- [ ] Direktori project berhasil dibuat.
- [ ] Terminal berada di dalam direktori project.

---

## 6. Task 2 — Initialize Git Repository

### Objective

Menginisialisasi Git repository pada direktori project.

### Steps

1. Pastikan terminal berada di dalam direktori `devops-infrastructure-docs`.
2. Jalankan:

```bash
git init
```

### Expected Output

Contoh output:

```text
Initialized empty Git repository in .../devops-infrastructure-docs/.git/
```

Pesan dapat sedikit berbeda tergantung versi Git dan sistem operasi.

3. Periksa isi direktori, termasuk hidden files:

```powershell
Get-ChildItem -Force
```

### Verification

Pastikan terdapat direktori:

```text
.git
```

Periksa juga status repository:

```bash
git status
```

### Expected Output

Contoh:

```text
On branch master

No commits yet

nothing to commit
```

Nama branch awal bisa `master` atau `main`, bergantung konfigurasi Git.

### Checkpoint

- [ ] `git init` berhasil dijalankan.
- [ ] Direktori `.git` berhasil dibuat.
- [ ] `git status` dapat membaca kondisi repository.

### Pertanyaan Pemahaman

Apa fungsi direktori `.git`?

<details>
<summary>Petunjuk</summary>

Direktori ini menyimpan metadata dan informasi internal yang dibutuhkan Git untuk mengelola repository, termasuk konfigurasi, object, references, dan index.

</details>

---

## 7. Task 3 — Membuat Project Files

### Objective

Membuat beberapa file dokumentasi sebagai bagian dari project.

### Steps

1. Buat file utama:

```powershell
New-Item README.md -ItemType File
```

2. Buat file arsitektur:

```powershell
New-Item architecture.md -ItemType File
```

3. Buat file deployment:

```powershell
New-Item deployment.md -ItemType File
```

4. Isi file `README.md`:

```powershell
Set-Content README.md "# DevOps Infrastructure Documentation"
Add-Content README.md ""
Add-Content README.md "Documentation for infrastructure operations."
```

5. Isi file `architecture.md`:

```powershell
Set-Content architecture.md "# Infrastructure Architecture"
Add-Content architecture.md ""
Add-Content architecture.md "This document describes the infrastructure architecture."
```

6. Isi file `deployment.md`:

```powershell
Set-Content deployment.md "# Deployment Guide"
Add-Content deployment.md ""
Add-Content deployment.md "This document describes the deployment procedure."
```

7. Periksa seluruh file:

```powershell
Get-ChildItem
```

### Verification

Periksa isi README:

```powershell
Get-Content README.md
```

Periksa kondisi repository:

```bash
git status
```

### Expected Output

Git akan menampilkan tiga file sebagai Untracked Files.

Contoh:

```text
Untracked files:
  README.md
  architecture.md
  deployment.md
```

### Checkpoint

- [ ] Ketiga file berhasil dibuat.
- [ ] File memiliki konten.
- [ ] Git mendeteksi ketiga file sebagai Untracked Files.

---

## 8. Task 4 — Negative Test: Commit Without Staging

### Objective

Memahami mengapa file yang belum dimasukkan ke Staging Area tidak otomatis masuk ke commit.

### Steps

Coba jalankan:

```bash
git commit -m "Initial infrastructure documentation"
```

### Expected Output

Contoh:

```text
On branch master

Initial commit

Untracked files:
  README.md
  architecture.md
  deployment.md

nothing added to commit but untracked files present
```

Output dapat berbeda sedikit sesuai versi Git.

### Analisis

Perintah commit tidak otomatis memasukkan seluruh file yang ada di Working Directory.

Git hanya membuat commit dari perubahan yang sudah berada di Staging Area.

Dengan demikian, kamu harus menjalankan `git add` terlebih dahulu.

### Checkpoint

- [ ] Berhasil melakukan negative test.
- [ ] Memahami alasan commit tidak berhasil.
- [ ] Memahami perbedaan Working Directory dan Staging Area.

<details>
<summary>Hint: Mengapa commit gagal?</summary>

Karena ketiga file masih berstatus Untracked dan belum dimasukkan ke Staging Area.

Perintah yang diperlukan untuk tahap berikutnya adalah `git add`.

</details>

---

## 9. Task 5 — Memasukkan File ke Staging Area

### Objective

Memasukkan seluruh file dokumentasi ke Staging Area.

### Steps

1. Jalankan:

```bash
git add README.md architecture.md deployment.md
```

Alternatif untuk menambahkan seluruh perubahan dalam direktori repository:

```bash
git add .
```

2. Periksa status:

```bash
git status
```

### Expected Output

Contoh:

```text
Changes to be committed:
  new file:   README.md
  new file:   architecture.md
  new file:   deployment.md
```

Ketiga file sekarang berada di Staging Area dan siap dimasukkan ke commit.

### Verification

Periksa perubahan yang sudah di-stage:

```bash
git diff --cached
```

Perintah ini menampilkan perubahan yang sudah masuk ke Staging Area.

### Checkpoint

- [ ] Semua file berhasil di-stage.
- [ ] `git status` menampilkan Changes to be committed.
- [ ] `git diff --cached` menampilkan isi perubahan.

---

## 10. Task 6 — Membuat First Commit

### Objective

Menyimpan snapshot pertama project ke dalam Local Git Repository.

### Steps

1. Jalankan:

```bash
git commit -m "Initial infrastructure documentation"
```

2. Periksa status repository:

```bash
git status
```

3. Periksa riwayat commit:

```bash
git log --oneline
```

### Expected Output

Contoh hasil commit:

```text
[master (root-commit) abc1234] Initial infrastructure documentation
 3 files changed, 9 insertions(+)
 create mode 100644 README.md
 create mode 100644 architecture.md
 create mode 100644 deployment.md
```

Hash commit dan jumlah baris dapat berbeda.

Contoh hasil `git status`:

```text
On branch master
nothing to commit, working tree clean
```

Contoh hasil `git log --oneline`:

```text
abc1234 Initial infrastructure documentation
```

### Verification

Pastikan:

- Commit pertama sudah tercatat.
- Ketiga file masuk ke commit.
- Working Tree sudah clean.

### Checkpoint

- [ ] First commit berhasil dibuat.
- [ ] `git log --oneline` menampilkan commit.
- [ ] `git status` menunjukkan working tree clean.

---

## 11. Task 7 — Memahami Perubahan Setelah Commit

### Objective

Memahami bagaimana Git mendeteksi perubahan setelah commit pertama.

### Steps

1. Tambahkan informasi baru ke README:

```powershell
Add-Content README.md ""
Add-Content README.md "## Technology Stack"
Add-Content README.md "- Linux"
Add-Content README.md "- Git"
Add-Content README.md "- Docker"
```

2. Periksa status:

```bash
git status
```

### Expected Output

Contoh:

```text
Changes not staged for commit:
  modified: README.md
```

3. Periksa perubahan yang belum di-stage:

```bash
git diff
```

4. Masukkan perubahan ke Staging Area:

```bash
git add README.md
```

5. Periksa status kembali:

```bash
git status
```

6. Buat commit kedua:

```bash
git commit -m "Add technology stack to README"
```

7. Periksa riwayat:

```bash
git log --oneline
```

### Expected Output

Contoh:

```text
def4567 Add technology stack to README
abc1234 Initial infrastructure documentation
```

### Checkpoint

- [ ] Git mendeteksi perubahan README.
- [ ] Memahami status Modified.
- [ ] Perubahan berhasil di-stage.
- [ ] Commit kedua berhasil dibuat.
- [ ] Riwayat menunjukkan dua commit.

---

## 12. Cheat Sheet Command

| Command | Fungsi |
|---|---|
| `git --version` | Memeriksa versi Git |
| `git init` | Menginisialisasi repository |
| `git status` | Memeriksa status repository |
| `git add file` | Menambahkan file ke Staging Area |
| `git add .` | Menambahkan seluruh perubahan yang relevan |
| `git diff` | Melihat perubahan yang belum di-stage |
| `git diff --cached` | Melihat perubahan yang sudah di-stage |
| `git commit -m "message"` | Membuat commit |
| `git log --oneline` | Melihat riwayat commit |

## 13. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `git is not recognized` | Git belum terinstall atau PATH belum benar | Install Git dan periksa PATH |
| `Author identity unknown` | Git identity belum dikonfigurasi | Jalankan `git config --global user.name` dan `user.email` |
| `nothing added to commit` | File belum di-stage | Jalankan `git add` |
| `nothing to commit, working tree clean` | Tidak ada perubahan baru | Periksa status dan file |
| `.git` tidak terlihat | Hidden directory tidak ditampilkan | Gunakan `Get-ChildItem -Force` |
| `fatal: not a git repository` | Terminal berada di luar repository | Masuk ke direktori project yang benar |

## 14. Challenge Tambahan

Coba kerjakan tantangan berikut tanpa melihat petunjuk.

1. Buat file baru bernama `monitoring.md`.
2. Tambahkan konten yang menjelaskan rencana monitoring infrastructure.
3. Periksa status repository.
4. Masukkan hanya `monitoring.md` ke Staging Area.
5. Pastikan file lain tidak ikut berubah status menjadi staged.
6. Buat commit dengan pesan `Add infrastructure monitoring documentation`.
7. Periksa seluruh riwayat commit.

<details>
<summary>Hint Challenge</summary>

Gunakan:

```bash
git status
git add monitoring.md
git diff --cached
git commit -m "Add infrastructure monitoring documentation"
git log --oneline
```

</details>

## 15. Cleanup

Jika ingin menghapus lab setelah selesai, keluar dari direktori project terlebih dahulu:

```powershell
cd ..
```

Kemudian:

```powershell
Remove-Item -Recurse -Force .\devops-infrastructure-docs
```

> [!WARNING]
> Perintah tersebut menghapus seluruh direktori project beserta `.git` dan riwayat commit lokalnya. Jangan jalankan jika ingin mempertahankan hasil latihan.

## 16. Refleksi

Jawab pertanyaan berikut dengan pemahamanmu sendiri:

1. Apa perbedaan `git init` dan `git add`?
2. Apa fungsi direktori `.git`?
3. Apa perbedaan Untracked Files dan Staged Changes?
4. Mengapa `git commit` tidak otomatis memasukkan semua file?
5. Apa yang dimaksud dengan Working Tree Clean?
6. Apa fungsi commit dalam proses version control?

## 17. Checklist Penyelesaian

- [ ] Git berhasil diperiksa dan dikonfigurasi.
- [ ] Project directory berhasil dibuat.
- [ ] Local repository berhasil diinisialisasi.
- [ ] Direktori `.git` berhasil ditemukan.
- [ ] File dokumentasi berhasil dibuat.
- [ ] Negative test berhasil diamati.
- [ ] File berhasil dimasukkan ke Staging Area.
- [ ] First commit berhasil dibuat.
- [ ] Perubahan kedua berhasil di-commit.
- [ ] Riwayat commit berhasil diperiksa.
- [ ] Challenge tambahan selesai.
- [ ] Pertanyaan refleksi sudah dijawab.

## 18. Dokumentasi GitHub dan Screenshot

Jika ingin menyimpan lab ini sebagai portfolio, gunakan nama folder:

`02-Initialize-Git-Repository`

Rekomendasi screenshot:

| No. | Screenshot | Bagian yang harus terlihat |
|---|---|---|
| 1 | Git Version | Terminal dan output `git --version` |
| 2 | Git Initialization | Perintah `git init` dan output berhasil |
| 3 | Git Directory | Direktori `.git` pada hasil `Get-ChildItem -Force` |
| 4 | Untracked Files | Output `git status` sebelum staging |
| 5 | Negative Test | Percobaan commit tanpa staging dan pesan error/informasi Git |
| 6 | Staging Area | Output `git status` setelah `git add` |
| 7 | First Commit | Perintah commit dan output berhasil |
| 8 | Commit History | Output `git log --oneline` |

Pastikan screenshot menampilkan perintah dan hasilnya secara jelas. Jangan menampilkan credential, token, atau informasi rahasia.

## 19. Referensi

- [KodeKloud — Git for Beginners: Initialize a Git Repository](https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/ded2276b-64a8-4a63-b52c-3f4bf363d8b6)
- [Git Documentation — git init](https://git-scm.com/docs/git-init)
- [Git Documentation — git status](https://git-scm.com/docs/git-status)
- [Git Documentation — git add](https://git-scm.com/docs/git-add)
- [Git Documentation — git commit](https://git-scm.com/docs/git-commit)
