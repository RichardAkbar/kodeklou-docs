
# Lab: Git Introduction — Version Control dan Production Hotfix

> **Level:** Pemula  
> **Durasi:** 45–60 menit  
> **Lingkungan:** Git Bash / Linux Terminal / WSL  
> **Topik terkait:** Git, Version Control System, Distributed Version Control, Repository, Commit History, Branch, Hotfix

## Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Menginisialisasi Local Repository menggunakan Git.
2. Menyimpan beberapa versi project menggunakan commit.
3. Memahami bagaimana Git mencatat perubahan melalui commit history.
4. Memisahkan pekerjaan development dan production menggunakan branch.
5. Memperbaiki bug pada production tanpa menghilangkan perubahan development.
6. Mengintegrasikan hotfix kembali ke development.
7. Memahami penerapan Git dalam workflow DevOps.

## Skenario

Saya berperan sebagai Junior DevOps Engineer di sebuah perusahaan yang mengelola aplikasi **Company Web Portal**.

Website sudah berjalan di production. Namun, developer sedang mengembangkan perubahan baru:

- Mengganti background halaman utama.
- Menambahkan subtitle pada landing page.

Perubahan tersebut belum siap dirilis.

Tiba-tiba ditemukan bug pada navigation bar. Tombol `About` salah ditulis menjadi `BAbout`.

Tim meminta saya memperbaiki typo tersebut secepat mungkin tanpa membawa perubahan development yang belum selesai ke production.

Saya akan menggunakan Git untuk:

1. Membuat baseline versi production.
2. Mengembangkan perubahan pada branch terpisah.
3. Kembali ke versi production.
4. Membuat hotfix.
5. Kembali melanjutkan development.
6. Mengintegrasikan hotfix ke development.

> [!NOTE]
> Materi utama membahas konsep Version Control dan Distributed Version Control. Penggunaan branch, `git switch`, dan `git merge` merupakan praktik tambahan untuk mendemonstrasikan skenario production hotfix.

## Prasyarat

### Tools

| Tools | Keterangan |
|---|---|
| Git | Version 2.x atau lebih baru |
| Git Bash / Linux Terminal / WSL | Terminal untuk menjalankan command |
| VS Code | Opsional untuk mengedit file |
| GitHub | Tidak wajib untuk task utama |

### 1. Periksa instalasi Git

```bash
git --version
```

Contoh output:

```text
git version 2.x.x
```

### 2. Konfigurasi identitas Git

Jika belum pernah mengatur identitas:

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@example.com"
```

Verifikasi:

```bash
git config --global --list
```

### 3. Siapkan direktori lab

```bash
mkdir git-introduction-lab
cd git-introduction-lab
```

## Arsitektur

```mermaid
flowchart TD
    A["Company Web Portal"]
    A --> B["main - Production"]
    A --> C["feature/landing-page - Development"]

    B --> D["Stable Website Version"]
    D --> E["Fix Navigation Typo"]
    E --> F["Hotfix Commit"]

    C --> G["Change Background"]
    G --> H["Add Subtitle"]
    H --> I["Unreleased Changes"]

    F --> J["Merge Hotfix into Development"]
    I --> J
    J --> K["Development with Hotfix"]
```

### Penjelasan

| Komponen | Fungsi |
|---|---|
| `main` | Branch untuk baseline versi production |
| `feature/landing-page` | Branch untuk perubahan development |
| Commit | Snapshot perubahan yang disimpan Git |
| Hotfix | Perbaikan bug yang membutuhkan penanganan segera |
| Commit History | Riwayat perubahan project |
| Merge | Mengintegrasikan perubahan dari satu branch ke branch lain |

## Task 1 — Membuat Repository dan Production Baseline

### Tujuan

Membuat website sederhana dan menyimpan versi awal sebagai baseline production.

### Langkah 1: Buat file website

Buat file `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Company Web Portal</title>
</head>
<body>
    <header>
        <h1>Company Web Portal</h1>

        <nav>
            <a href="/">Home</a>
            <a href="/about">BAbout</a>
        </nav>
    </header>

    <main>
        <h2>Welcome to Our Website</h2>
        <p>Official company portal.</p>
    </main>
</body>
</html>
```

Perhatikan typo `BAbout`. Bug ini sengaja dibuat untuk simulasi hotfix.

### Langkah 2: Inisialisasi Git

```bash
git init
```

Atur branch utama:

```bash
git branch -M main
```

### Langkah 3: Periksa status repository

```bash
git status
```

Contoh output:

```text
On branch main

No commits yet

Untracked files:
  index.html
```

### Langkah 4: Simpan file ke Staging Area

```bash
git add index.html
```

### Langkah 5: Buat commit pertama

```bash
git commit -m "Initial production version of company portal"
```

### Langkah 6: Periksa commit history

```bash
git log --oneline
```

Contoh output:

```text
<commit-hash> Initial production version of company portal
```

Hash commit aktual akan berbeda.

### Verifikasi

```bash
git status
git branch --show-current
git log --oneline
```

Contoh status akhir:

```text
On branch main
nothing to commit, working tree clean
```

### Checklist

- [ ] Direktori project berhasil dibuat.
- [ ] Git repository berhasil diinisialisasi.
- [ ] Branch utama bernama `main`.
- [ ] File `index.html` berhasil dibuat.
- [ ] Commit pertama berhasil dibuat.

### Hint dan Solusi

<details>
<summary>Hint 1 — Bagaimana membuat repository?</summary>

Gunakan `git init` dari dalam direktori project.
</details>

<details>
<summary>Hint 2 — Bagaimana menyimpan versi pertama?</summary>

Gunakan `git add` untuk staging dan `git commit` untuk menyimpan snapshot.
</details>

<details>
<summary>Solusi Task 1</summary>

```bash
git init
git branch -M main

git add index.html

git commit -m "Initial production version of company portal"

git status
git log --oneline
```
</details>

## Task 2 — Mengembangkan Draft pada Development Branch

### Tujuan

Membuat perubahan website tanpa mengubah baseline production.

### Langkah 1: Buat development branch

```bash
git switch -c feature/landing-page
```

Periksa branch:

```bash
git branch
```

Contoh output:

```text
* feature/landing-page
  main
```

Tanda `*` menunjukkan branch aktif.

### Langkah 2: Ubah background website

Edit file `index.html`.

Tambahkan CSS berikut di dalam bagian `<head>`:

```html
<style>
    body {
        background-color: #e8f0fe;
        font-family: Arial, sans-serif;
    }
</style>
```

### Langkah 3: Tambahkan subtitle

Tambahkan bagian berikut di dalam `<main>`:

```html
<p class="subtitle">
    Building better digital experiences.
</p>
```

### Langkah 4: Periksa perubahan

```bash
git status
```

Lihat detail perubahan:

```bash
git diff
```

### Langkah 5: Simpan perubahan development

```bash
git add index.html

git commit -m "Update landing page background and subtitle"
```

### Langkah 6: Periksa commit history

```bash
git log --oneline
```

Contoh output:

```text
<hash-2> Update landing page background and subtitle
<hash-1> Initial production version of company portal
```

### Verifikasi

- [ ] Branch `feature/landing-page` berhasil dibuat.
- [ ] Background berhasil diubah.
- [ ] Subtitle berhasil ditambahkan.
- [ ] Perubahan berhasil di-commit.
- [ ] Commit history menunjukkan perubahan development.

### Expected Output

Branch aktif:

```text
feature/landing-page
```

File `index.html` pada branch development sudah memiliki background dan subtitle baru.

### Hint dan Solusi

<details>
<summary>Hint 1 — Bagaimana membuat branch baru?</summary>

Gunakan `git switch -c` untuk membuat branch sekaligus berpindah ke branch tersebut.
</details>

<details>
<summary>Hint 2 — Bagaimana menyimpan perubahan?</summary>

Gunakan `git add` kemudian `git commit`.
</details>

<details>
<summary>Solusi Task 2</summary>

```bash
git switch -c feature/landing-page

# Edit index.html untuk menambahkan CSS dan subtitle.

git status
git diff

git add index.html
git commit -m "Update landing page background and subtitle"

git log --oneline
```
</details>

## Task 3 — Kembali ke Production Version

### Tujuan

Mengakses kembali baseline production tanpa membawa perubahan draft development.

### Langkah 1: Periksa branch aktif

```bash
git branch --show-current
```

Contoh output:

```text
feature/landing-page
```

### Langkah 2: Berpindah ke production branch

```bash
git switch main
```

### Langkah 3: Periksa isi website

```bash
cat index.html
```

Pastikan file kembali ke versi awal:

- Belum ada background baru.
- Belum ada subtitle baru.
- Typo `BAbout` masih ada.

### Langkah 4: Periksa status repository

```bash
git status
```

### Langkah 5: Lihat seluruh commit history

```bash
git log --oneline --all --graph
```

Contoh output:

```text
* <hash-2> Update landing page background and subtitle
* <hash-1> Initial production version of company portal
```

Tampilan graph dapat berbeda bergantung pada posisi commit dan branch.

### Verifikasi

- [ ] Berhasil berpindah ke `main`.
- [ ] Background kembali ke versi awal.
- [ ] Subtitle development tidak terlihat.
- [ ] Perubahan development tetap tersimpan.
- [ ] Git history masih mencatat commit development.

### Expected Output

Branch aktif:

```text
main
```

Navigation masih memiliki typo:

```html
<a href="/about">BAbout</a>
```

Perubahan development tidak hilang. Perubahan tersebut tetap berada pada branch `feature/landing-page`.

### Hint dan Solusi

<details>
<summary>Hint — Bagaimana kembali ke production version?</summary>

Gunakan `git switch main`.
</details>

<details>
<summary>Solusi Task 3</summary>

```bash
git switch main

git branch --show-current

cat index.html

git log --oneline --all --graph
```
</details>

## Task 4 — Memperbaiki Bug dengan Production Hotfix

### Tujuan

Memperbaiki typo pada versi production tanpa memasukkan perubahan development yang belum siap dirilis.

### Langkah 1: Pastikan berada di branch main

```bash
git branch --show-current
```

Pastikan hasilnya:

```text
main
```

### Langkah 2: Perbaiki typo

Edit `index.html`.

Ubah:

```html
<a href="/about">BAbout</a>
```

Menjadi:

```html
<a href="/about">About</a>
```

Jangan menambahkan perubahan background atau subtitle.

### Langkah 3: Periksa perubahan

```bash
git status
git diff
```

Contoh diff:

```diff
- <a href="/about">BAbout</a>
+ <a href="/about">About</a>
```

### Langkah 4: Simpan hotfix

```bash
git add index.html

git commit -m "Hotfix: correct About navigation typo"
```

### Langkah 5: Periksa commit history

```bash
git log --oneline
```

Contoh output:

```text
<hash-3> Hotfix: correct About navigation typo
<hash-1> Initial production version of company portal
```

### Langkah 6: Periksa hasil perbaikan

```bash
cat index.html
```

Pastikan:

- Navigation sudah benar.
- Background masih versi awal.
- Subtitle development belum masuk ke `main`.

### Verifikasi

- [ ] Typo berhasil diperbaiki.
- [ ] Hotfix disimpan sebagai commit baru.
- [ ] Commit hotfix berada di `main`.
- [ ] Perubahan development tidak masuk ke production.
- [ ] Commit history mencatat hotfix.

### Expected Output

Bagian navigation:

```html
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>
```

### Hint dan Solusi

<details>
<summary>Hint 1 — Apa yang harus diperbaiki?</summary>

Perbaiki hanya typo navigation bar pada branch `main`.
</details>

<details>
<summary>Hint 2 — Bagaimana menyimpan hotfix?</summary>

Buat commit baru dengan pesan yang menjelaskan perbaikannya.
</details>

<details>
<summary>Solusi Task 4</summary>

```bash
git switch main

# Edit index.html: BAbout menjadi About.

git diff

git add index.html

git commit -m "Hotfix: correct About navigation typo"

git log --oneline
```
</details>

## Task 5 — Mengintegrasikan Hotfix ke Development

### Tujuan

Memastikan perubahan hotfix pada production juga tersedia pada development agar bug yang sama tidak muncul lagi pada versi berikutnya.

### Langkah 1: Kembali ke development branch

```bash
git switch feature/landing-page
```

### Langkah 2: Periksa kondisi file

```bash
cat index.html
```

Pada tahap ini, development masih memiliki:

- Background baru.
- Subtitle baru.
- Typo `BAbout`.

### Langkah 3: Integrasikan perubahan dari main

```bash
git merge main
```

Karena kedua branch mengubah bagian file yang berbeda, Git pada skenario ini seharusnya dapat menggabungkan perubahan secara otomatis.

### Langkah 4: Periksa hasil merge

```bash
git status
```

### Langkah 5: Periksa isi website

```bash
cat index.html
```

Pastikan ketiga kondisi berikut terpenuhi:

1. Background baru tetap tersedia.
2. Subtitle tetap tersedia.
3. Navigation sudah menggunakan `About`.

### Langkah 6: Periksa seluruh commit history

```bash
git log --oneline --all --graph
```

Contoh output:

```text
*   <hash-4> Merge branch 'main' into feature/landing-page
|\
| * <hash-3> Hotfix: correct About navigation typo
* | <hash-2> Update landing page background and subtitle
|/
* <hash-1> Initial production version of company portal
```

Bentuk graph aktual dapat berbeda jika Git melakukan fast-forward atau kondisi riwayat berubah.

### Verifikasi

- [ ] Berhasil kembali ke development branch.
- [ ] Hotfix berhasil diintegrasikan.
- [ ] Background tetap tersedia.
- [ ] Subtitle tetap tersedia.
- [ ] Typo sudah diperbaiki.
- [ ] Git history menunjukkan perubahan yang sudah terintegrasi.

### Hint dan Solusi

<details>
<summary>Hint 1 — Bagaimana membawa perubahan dari main?</summary>

Pastikan branch aktif adalah `feature/landing-page`, kemudian jalankan `git merge main`.
</details>

<details>
<summary>Hint 2 — Bagaimana memeriksa hasilnya?</summary>

Gunakan `cat index.html` dan `git log --oneline --all --graph`.
</details>

<details>
<summary>Solusi Task 5</summary>

```bash
git switch feature/landing-page

git merge main

git status
cat index.html

git log --oneline --all --graph
```
</details>

## Challenge Tambahan

### Challenge 1 — Memeriksa Commit History

Jalankan:

```bash
git log
```

Kemudian:

```bash
git log --oneline
```

Terakhir:

```bash
git log --oneline --all --graph
```

Jawab:

1. Apa perbedaan ketiga tampilan tersebut?
2. Informasi apa saja yang disimpan Git dalam commit history?
3. Bagaimana cara mengetahui author dari suatu commit?

### Challenge 2 — Membandingkan Dua Branch

Jalankan:

```bash
git diff main feature/landing-page
```

Jawab:

1. Apa perbedaan isi kedua branch?
2. Mengapa development dan production perlu dipisahkan?
3. Bagaimana Git membantu mencegah perubahan draft langsung masuk ke production?

### Challenge 3 — Mengamati Distribusi Repository

> [!NOTE]
> Challenge ini merupakan tambahan untuk menghubungkan konsep Distributed Version Control dengan praktik Remote Repository.

Jika memiliki akun GitHub:

1. Buat repository kosong bernama `git-introduction-lab`.
2. Tambahkan remote ke Local Repository:

```bash
git remote add origin https://github.com/USERNAME/git-introduction-lab.git
```

3. Periksa remote:

```bash
git remote -v
```

4. Push branch utama:

```bash
git push -u origin main
```

5. Push development branch:

```bash
git push -u origin feature/landing-page
```

Ganti `USERNAME` dengan username GitHub milikmu.

Jawab:

1. Apa perbedaan Local Repository dan Remote Repository?
2. Mengapa Git disebut distributed?
3. Apakah Git tetap dapat digunakan ketika tidak terhubung ke internet?

> [!WARNING]
> Pastikan repository GitHub yang dibuat kosong agar riwayat lokal dan remote tidak berbeda sejak awal. Jangan memasukkan token GitHub langsung ke command atau menyimpan credential dalam file project.

## Cleanup

### 1. Periksa status repository

```bash
git status
```

Pastikan tidak ada perubahan yang belum disimpan.

### 2. Periksa branch

```bash
git branch
```

### 3. Kembali ke main

```bash
git switch main
```

### 4. Kembali ke direktori induk

```bash
cd ..
```

### 5. Hapus direktori lab jika sudah tidak diperlukan

Linux / macOS:

```bash
rm -rf git-introduction-lab
```

PowerShell:

```powershell
Remove-Item -Recurse -Force git-introduction-lab
```

> [!WARNING]
> Perintah di atas menghapus seluruh direktori lab, termasuk repository dan commit history lokal. Pastikan tidak ada file penting yang ingin disimpan sebelum menjalankannya.

Jika sudah melakukan Challenge 3, repository GitHub tidak ikut terhapus ketika direktori lokal dihapus.

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `git: command not found` | Git belum terinstal atau PATH belum benar | Instal Git dan buka ulang terminal |
| `Author identity unknown` | Identitas Git belum dikonfigurasi | Atur `user.name` dan `user.email` |
| `nothing to commit` | Tidak ada perubahan baru | Periksa `git status` |
| `pathspec did not match` | Nama branch atau file tidak ditemukan | Periksa `git branch` atau nama file |
| Perubahan tidak terlihat setelah switch | Berada di branch berbeda | Periksa `git branch --show-current` |
| `Your local changes would be overwritten` | Ada perubahan belum disimpan yang akan tertimpa | Amankan perubahan sebelum berpindah branch |
| Draft tidak terlihat di main | Commit draft berada di development branch | Periksa `git log --all` |
| Merge conflict | Perubahan pada bagian yang sama bertentangan | Selesaikan konflik secara manual |
| `remote origin already exists` | Remote origin sudah terdaftar | Periksa `git remote -v` |
| `Authentication failed` | Autentikasi GitHub gagal | Periksa credential atau SSH configuration |

### Command Diagnostik

```bash
# Melihat status repository
git status

# Melihat branch yang tersedia
git branch

# Melihat branch aktif
git branch --show-current

# Melihat semua commit history
git log --oneline --all --graph

# Melihat detail commit terakhir
git show

# Melihat perubahan file
git diff

# Membandingkan dua branch
git diff main feature/landing-page

# Melihat remote repository
git remote -v
```

## Refleksi

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa fungsi Git sebagai Version Control System?
2. Mengapa Git disebut Distributed Version Control System?
3. Apa perbedaan Local Repository dan Remote Repository?
4. Mengapa setiap perubahan penting sebaiknya disimpan melalui commit?
5. Bagaimana Git membantu mengetahui siapa yang mengubah source code?
6. Mengapa developer perlu memisahkan development dan production?
7. Bagaimana Git membantu memperbaiki bug production tanpa kehilangan pekerjaan development?
8. Apa manfaat commit history ketika melakukan troubleshooting?
9. Bagaimana Git digunakan dalam workflow CI/CD?

## Checklist Penyelesaian

### Git Fundamentals

- [ ] Memahami pengertian Git.
- [ ] Memahami Version Control System.
- [ ] Memahami Distributed Version Control.
- [ ] Memahami Local Repository.
- [ ] Memahami Remote Repository.
- [ ] Memahami commit dan commit history.

### Hands-on Practice

- [ ] Berhasil membuat Local Repository.
- [ ] Berhasil membuat commit pertama.
- [ ] Berhasil membuat development branch.
- [ ] Berhasil menyimpan perubahan development.
- [ ] Berhasil kembali ke production branch.
- [ ] Berhasil membuat production hotfix.
- [ ] Berhasil mengintegrasikan hotfix ke development.
- [ ] Berhasil memeriksa commit history.
- [ ] Berhasil membandingkan kondisi dua branch.

### Industry Understanding

- [ ] Memahami skenario production hotfix.
- [ ] Memahami pentingnya pemisahan development dan production.
- [ ] Memahami penggunaan Git untuk troubleshooting.
- [ ] Memahami hubungan Git dengan CI/CD.

## Penerapan di Industri

Git merupakan fondasi penting dalam Software Development Lifecycle dan DevOps workflow.

### Contoh penggunaan di perusahaan

| Situasi | Penggunaan Git |
|---|---|
| Developer membuat fitur baru | Mengelola perubahan melalui branch dan commit |
| Production mengalami bug | Membuat hotfix pada versi stabil |
| Tim ingin menelusuri perubahan | Memeriksa commit history |
| Terjadi masalah setelah perubahan | Mengidentifikasi commit yang berkaitan |
| Beberapa developer bekerja bersama | Menggunakan Remote Repository |
| Perubahan siap dirilis | Mengintegrasikan perubahan melalui proses review dan release |

### Contoh workflow industri

```mermaid
flowchart TD
    A["Developer"] --> B["Local Repository"]
    B --> C["Feature Branch"]
    C --> D["Commit Changes"]
    D --> E["Remote Repository"]
    E --> F["Pull Request"]
    F --> G["Code Review"]
    G --> H["CI/CD Pipeline"]
    H --> I["Testing"]
    I --> J["Deployment"]

    K["Production Bug"] --> L["Hotfix Branch"]
    L --> M["Fix and Commit"]
    M --> N["Review and Deploy"]
    N --> O["Integrate Hotfix into Development"]
```

### Praktik yang dilakukan engineer

1. Menyimpan perubahan menggunakan commit message yang jelas.
2. Memisahkan pekerjaan berdasarkan fitur atau kebutuhan perbaikan.
3. Tidak memasukkan perubahan development yang belum diuji ke production.
4. Memeriksa commit history saat melakukan investigasi.
5. Menggunakan Pull Request dan Code Review sebelum integrasi.
6. Menghubungkan Git dengan CI/CD pipeline.

> [!IMPORTANT]
> Lab ini menggunakan satu repository lokal dengan beberapa branch untuk simulasi. Dalam industri, developer biasanya bekerja dari workstation masing-masing dan berbagi perubahan melalui Remote Repository. Deployment, Pull Request, Code Review, dan CI/CD merupakan proses lanjutan yang belum dipraktikkan secara penuh di lab ini.

## Referensi

1. KodeKloud — Git for Beginners: Git Introduction  
   https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/14f370af-d43e-4ca0-ba61-50420385f92f

2. Git Documentation — About Version Control  
   https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

3. Git Documentation — Recording Changes to the Repository  
   https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

4. Git Documentation — Branches in a Nutshell  
   https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell

5. Git Documentation — git switch  
   https://git-scm.com/docs/git-switch

6. Git Documentation — git merge  
   https://git-scm.com/docs/git-merge
