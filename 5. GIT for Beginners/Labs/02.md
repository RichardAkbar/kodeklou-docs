
# Lab: Git Local and Remote Repository Workflow

> **Level:** Pemula  
> **Durasi:** 45–60 menit  
> **Lingkungan:** Git Bash / Linux Terminal / WSL + GitHub  
> **Topik terkait:** Local Repository, Remote Repository, Working Directory, Staging Area, Commit, Push, Pull, Clone

## Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Membuat dan mengelola Local Repository menggunakan Git.
2. Memahami alur Working Directory, Staging Area, dan Commit History.
3. Melakukan staging dan commit terhadap perubahan file.
4. Menghubungkan Local Repository dengan Remote Repository di GitHub.
5. Mengirim perubahan menggunakan `git push`.
6. Mengambil perubahan dari Remote Repository menggunakan `git pull`.
7. Melakukan clone repository ke direktori lokal lain.
8. Memahami dan menganalisis error sederhana dalam workflow Git.

## Skenario

Saya berperan sebagai Junior DevOps Engineer yang sedang mengembangkan dokumentasi sederhana untuk sebuah aplikasi internal perusahaan bernama **Company Web Portal**.

Tim membutuhkan repository Git agar:

- Developer dapat mengelola source code secara lokal.
- Setiap perubahan memiliki riwayat melalui commit.
- Source code memiliki backup di GitHub.
- Anggota tim dapat mengambil perubahan terbaru dari remote repository.
- Repository dapat di-clone ke mesin kerja lain.

Saya akan membuat project secara lokal, melakukan commit, menghubungkannya ke GitHub, lalu mensimulasikan workflow kolaborasi menggunakan dua direktori lokal.

## Prasyarat

Pastikan tools berikut sudah tersedia:

| Tools | Keterangan |
|---|---|
| Git | Version 2.x atau lebih baru |
| GitHub Account | Untuk membuat remote repository |
| Terminal | Git Bash, Linux Terminal, atau WSL |
| Text Editor | VS Code atau editor lainnya |

### 1. Periksa instalasi Git

```bash
git --version
```

Contoh output:

```text
git version 2.x.x
```

### 2. Konfigurasi identitas Git

Jika belum pernah mengatur identitas Git:

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@example.com"
```

Verifikasi konfigurasi:

```bash
git config --global --list
```

Contoh output:

```text
user.name=Nama Kamu
user.email=email@example.com
```

> [!NOTE]
> Gunakan email yang sesuai dengan konfigurasi GitHub jika ingin commit terhubung dengan akun GitHub.

### 3. Buat Remote Repository di GitHub

Buat repository baru dengan konfigurasi berikut:

| Pengaturan | Nilai |
|---|---|
| Repository name | company-web-portal |
| Visibility | Public atau Private |
| Initialize README | Jangan dicentang |
| Add .gitignore | None |
| License | None |

Repository dibuat kosong agar riwayat GitHub tidak bertabrakan dengan riwayat Local Repository yang akan dibuat.

Simpan URL repository yang diberikan GitHub. Contoh:

```text
https://github.com/USERNAME/company-web-portal.git
```

Ganti `USERNAME` dengan username GitHub milikmu.

## Arsitektur

```mermaid
flowchart TD
    A["Developer Workstation"] --> B["Working Directory"]
    B -->|"git add"| C["Staging Area"]
    C -->|"git commit"| D["Local Repository"]
    D -->|"git push"| E["Remote Repository - GitHub"]
    E -->|"git pull"| F["Local Repository"]
    E -->|"git clone"| G["Workstation / Directory Lain"]
```

### Penjelasan alur

1. **Working Directory:** tempat developer membuat dan mengubah file.
2. **Staging Area:** tempat memilih perubahan yang akan dimasukkan ke commit.
3. **Local Repository:** menyimpan commit history di komputer lokal.
4. **Remote Repository:** repository yang di-host di server seperti GitHub.
5. **Push:** mengirim commit lokal ke remote repository.
6. **Pull:** mengambil dan mengintegrasikan perubahan dari remote repository.
7. **Clone:** membuat salinan repository remote ke direktori lokal.

## Task 1 — Membuat Local Repository

### Tujuan

Membuat project Company Web Portal dan menginisialisasi Git repository secara lokal.

### Langkah 1: Buat direktori project

```bash
mkdir company-web-portal
cd company-web-portal
```

Verifikasi lokasi:

```bash
pwd
```

### Langkah 2: Inisialisasi Git

```bash
git init
```

Perintah ini membuat repository Git baru di dalam direktori project.

### Langkah 3: Periksa status repository

```bash
git status
```

Contoh output:

```text
On branch main

No commits yet

nothing to commit
```

Nama branch awal dapat berbeda tergantung konfigurasi Git.

Jika ingin menggunakan branch `main`:

```bash
git branch -M main
```

### Langkah 4: Buat file aplikasi

Buat file `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Company Web Portal</title>
</head>
<body>
    <h1>Welcome to Company Web Portal</h1>
    <p>Internal company application.</p>
</body>
</html>
```

### Langkah 5: Periksa perubahan

```bash
git status
```

Contoh output:

```text
Untracked files:
  index.html
```

### Verifikasi

- [ ] Direktori project berhasil dibuat.
- [ ] Git repository berhasil diinisialisasi.
- [ ] File `index.html` berhasil dibuat.
- [ ] Git mendeteksi file sebagai untracked.

### Expected Output

Git mendeteksi `index.html` sebagai file baru yang belum dimasukkan ke dalam Staging Area.

### Hint dan Solusi

<details>
<summary>Hint 1 — Bagaimana cara membuat repository?</summary>

Gunakan `git init` dari dalam direktori project.
</details>

<details>
<summary>Solusi Task 1</summary>

```bash
mkdir company-web-portal
cd company-web-portal
git init
git branch -M main
```

Kemudian buat file `index.html` menggunakan text editor.
</details>

## Task 2 — Memahami Working Directory, Staging Area, dan Commit

### Tujuan

Memahami bagaimana perubahan file berpindah dari Working Directory ke Staging Area, kemudian disimpan sebagai commit.

### Langkah 1: Periksa status file

```bash
git status
```

Pastikan `index.html` terdeteksi sebagai untracked file.

### Langkah 2: Tambahkan file ke Staging Area

```bash
git add index.html
```

Perintah `git add` memasukkan perubahan file ke Staging Area.

### Langkah 3: Periksa status kembali

```bash
git status
```

Contoh output:

```text
Changes to be committed:
  new file: index.html
```

### Langkah 4: Buat commit pertama

```bash
git commit -m "Initial commit: add company web portal"
```

Commit menyimpan snapshot perubahan ke dalam Local Repository.

### Langkah 5: Periksa commit history

```bash
git log --oneline
```

Contoh output:

```text
<commit-hash> Initial commit: add company web portal
```

Hash commit akan berbeda pada setiap repository.

### Langkah 6: Ubah file aplikasi

Tambahkan bagian berikut ke dalam `index.html`:

```html
<section>
    <h2>Company Services</h2>
    <p>Access internal company services.</p>
</section>
```

### Langkah 7: Periksa perubahan

```bash
git status
git diff
```

`git diff` menampilkan perubahan pada Working Directory yang belum di-stage.

### Langkah 8: Stage dan commit perubahan

```bash
git add index.html
git commit -m "Add company services section"
```

### Langkah 9: Periksa riwayat commit

```bash
git log --oneline
```

### Verifikasi

- [ ] File berhasil dimasukkan ke Staging Area.
- [ ] Commit pertama berhasil dibuat.
- [ ] Perubahan kedua berhasil dideteksi.
- [ ] Commit kedua berhasil dibuat.
- [ ] Git menampilkan dua commit pada history.

### Expected Output

Contoh:

```text
<hash-2> Add company services section
<hash-1> Initial commit: add company web portal
```

### Hint dan Solusi

<details>
<summary>Hint 1 — Bagaimana memindahkan file ke Staging Area?</summary>

Gunakan `git add`.
</details>

<details>
<summary>Hint 2 — Bagaimana menyimpan perubahan ke repository?</summary>

Gunakan `git commit` dengan pesan yang menjelaskan perubahan.
</details>

<details>
<summary>Solusi Task 2</summary>

```bash
git add index.html
git commit -m "Initial commit: add company web portal"

git status
git diff

git add index.html
git commit -m "Add company services section"

git log --oneline
```
</details>

## Task 3 — Menghubungkan Local Repository dengan Remote Repository

### Tujuan

Menghubungkan Local Repository dengan repository GitHub dan mengirimkan commit menggunakan `git push`.

### Langkah 1: Periksa branch aktif

```bash
git branch --show-current
```

Pastikan branch yang digunakan adalah `main`.

Jika belum:

```bash
git branch -M main
```

### Langkah 2: Tambahkan remote repository

Ganti URL berikut dengan URL repository GitHub milikmu.

```bash
git remote add origin https://github.com/USERNAME/company-web-portal.git
```

Keterangan:

| Bagian | Fungsi |
|---|---|
| `git remote add` | Menambahkan remote repository |
| `origin` | Nama alias remote |
| URL | Alamat repository GitHub |

### Langkah 3: Periksa konfigurasi remote

```bash
git remote -v
```

Contoh output:

```text
origin  https://github.com/USERNAME/company-web-portal.git (fetch)
origin  https://github.com/USERNAME/company-web-portal.git (push)
```

### Langkah 4: Push commit ke GitHub

```bash
git push -u origin main
```

Keterangan:

- `git push`: mengirim commit ke remote.
- `-u`: mengatur upstream branch.
- `origin`: nama remote.
- `main`: branch tujuan.

Autentikasi GitHub dapat menggunakan Git Credential Manager atau SSH. Jangan memasukkan password atau token secara langsung ke command.

### Langkah 5: Verifikasi di GitHub

Buka repository GitHub yang sudah dibuat.

Pastikan file berikut tersedia:

```text
company-web-portal/
└── index.html
```

Periksa juga commit history pada halaman repository.

### Verifikasi

- [ ] Remote `origin` berhasil ditambahkan.
- [ ] URL remote dapat dilihat dengan `git remote -v`.
- [ ] Push berhasil dilakukan.
- [ ] File `index.html` muncul di GitHub.
- [ ] Commit history terlihat di GitHub.

### Expected Output

Contoh proses push:

```text
Enumerating objects: ...
Counting objects: ...
Writing objects: ...
To https://github.com/USERNAME/company-web-portal.git
 * [new branch]      main -> main
```

Output aktual dapat berbeda.

### Hint dan Solusi

<details>
<summary>Hint 1 — Bagaimana menghubungkan repository?</summary>

Gunakan `git remote add origin` dengan URL repository GitHub.
</details>

<details>
<summary>Hint 2 — Bagaimana mengirim commit?</summary>

Pastikan sudah ada commit dan branch yang benar, kemudian gunakan `git push`.
</details>

<details>
<summary>Solusi Task 3</summary>

```bash
git branch -M main

git remote add origin https://github.com/USERNAME/company-web-portal.git

git remote -v

git push -u origin main
```

Jika remote `origin` sudah terdaftar, periksa URL-nya menggunakan `git remote -v` sebelum menambahkan remote lagi.
</details>

## Task 4 — Negative Test dan Troubleshooting Git

### Tujuan

Memahami error yang umum terjadi saat mengelola Remote Repository.

### Negative Test 1: Push ke remote yang tidak tersedia

Jalankan:

```bash
git push invalid-remote main
```

### Expected Error

Contoh:

```text
fatal: 'invalid-remote' does not appear to be a git repository
```

### Analisis

Git tidak menemukan remote dengan nama `invalid-remote`.

Periksa remote yang tersedia:

```bash
git remote -v
```

### Negative Test 2: Menambahkan remote dengan nama yang sudah digunakan

Jalankan:

```bash
git remote add origin https://github.com/USERNAME/company-web-portal.git
```

Jika `origin` sudah terdaftar, Git akan menampilkan error seperti:

```text
error: remote origin already exists.
```

### Analisis

Nama remote `origin` sudah digunakan.

Periksa konfigurasi:

```bash
git remote -v
```

Jika URL salah dan memang ingin menggantinya:

```bash
git remote set-url origin https://github.com/USERNAME/company-web-portal.git
```

### Negative Test 3: Memahami perubahan yang belum di-stage

Ubah `index.html`, misalnya tambahkan:

```html
<footer>
    <p>Company Web Portal</p>
</footer>
```

Kemudian jalankan:

```bash
git status
```

Pastikan file muncul dalam bagian:

```text
Changes not staged for commit
```

Jalankan:

```bash
git diff
```

Perhatikan perubahan yang belum dimasukkan ke Staging Area.

Kemudian stage perubahan:

```bash
git add index.html
```

Verifikasi:

```bash
git status
```

### Verifikasi

- [ ] Berhasil mengenali error remote yang tidak tersedia.
- [ ] Memahami penyebab remote `origin` sudah ada.
- [ ] Mampu memeriksa URL remote.
- [ ] Mampu membedakan perubahan yang belum di-stage dan sudah di-stage.

### Hint dan Solusi

<details>
<summary>Solusi Negative Test 1</summary>

Gunakan nama remote yang benar:

```bash
git remote -v
git push origin main
```
</details>

<details>
<summary>Solusi Negative Test 2</summary>

Periksa remote terlebih dahulu:

```bash
git remote -v
```

Jika URL perlu diperbaiki:

```bash
git remote set-url origin https://github.com/USERNAME/company-web-portal.git
```
</details>

<details>
<summary>Solusi Negative Test 3</summary>

```bash
git status
git diff
git add index.html
git status
```
</details>

## Task 5 — Simulasi Kolaborasi dengan Remote Repository

### Tujuan

Mensimulasikan dua workstation yang bekerja menggunakan Remote Repository yang sama.

Dalam skenario ini:

- Workstation A adalah developer pertama.
- Workstation B adalah developer kedua.
- GitHub menjadi Remote Repository bersama.

### Langkah 1: Clone repository ke direktori lain

Pastikan kamu berada di luar direktori project pertama.

```bash
cd ..
```

Clone repository:

```bash
git clone https://github.com/USERNAME/company-web-portal.git workstation-b
```

Perintah `git clone` akan membuat direktori baru dan mengambil repository beserta riwayat commit-nya.

### Langkah 2: Masuk ke workstation kedua

```bash
cd workstation-b
```

Periksa status:

```bash
git status
```

Periksa remote:

```bash
git remote -v
```

### Langkah 3: Buat perubahan dari Workstation B

Edit `index.html` dan tambahkan:

```html
<section>
    <h2>IT Support</h2>
    <p>Contact the IT support team for assistance.</p>
</section>
```

### Langkah 4: Commit perubahan

```bash
git add index.html
git commit -m "Add IT support section"
```

### Langkah 5: Push ke Remote Repository

```bash
git push origin main
```

Sekarang perubahan Workstation B sudah dikirim ke GitHub.

### Langkah 6: Kembali ke Workstation A

Masuk kembali ke direktori project pertama.

```bash
cd ../company-web-portal
```

Periksa status:

```bash
git status
```

### Langkah 7: Ambil perubahan terbaru

```bash
git pull origin main
```

Git akan mengambil perubahan terbaru dari remote dan mengintegrasikannya ke branch lokal.

### Langkah 8: Verifikasi perubahan

```bash
git log --oneline
```

Periksa isi file:

```bash
cat index.html
```

Pastikan bagian `IT Support` sudah tersedia.

### Verifikasi

- [ ] Repository berhasil di-clone ke Workstation B.
- [ ] Workstation B memiliki remote `origin`.
- [ ] Perubahan berhasil dibuat dan di-commit.
- [ ] Perubahan berhasil di-push ke GitHub.
- [ ] Workstation A berhasil menjalankan `git pull`.
- [ ] Perubahan dari Workstation B muncul di Workstation A.

### Expected Output

Contoh commit history setelah sinkronisasi:

```text
<hash-3> Add IT support section
<hash-2> Add company services section
<hash-1> Initial commit: add company web portal
```

Contoh bagian file setelah pull:

```html
<section>
    <h2>IT Support</h2>
    <p>Contact the IT support team for assistance.</p>
</section>
```

### Hint dan Solusi

<details>
<summary>Hint 1 — Bagaimana membuat salinan remote repository?</summary>

Gunakan `git clone` dengan URL repository.
</details>

<details>
<summary>Hint 2 — Bagaimana mengirim perubahan dari Workstation B?</summary>

Gunakan urutan `git add`, `git commit`, dan `git push`.
</details>

<details>
<summary>Hint 3 — Bagaimana Workstation A mengambil perubahan?</summary>

Gunakan `git pull origin main`.
</details>

<details>
<summary>Solusi Task 5</summary>

Workstation B:

```bash
git clone https://github.com/USERNAME/company-web-portal.git workstation-b
cd workstation-b

git add index.html
git commit -m "Add IT support section"
git push origin main
```

Workstation A:

```bash
cd ../company-web-portal

git pull origin main

git log --oneline
cat index.html
```

Sesuaikan lokasi direktori jika struktur folder di komputer berbeda.
</details>

## Challenge Tambahan

### Challenge 1 — Mengamati Perbedaan Status Git

Buat perubahan baru pada `index.html`, tetapi jangan langsung melakukan commit.

Jalankan perintah berikut secara berurutan:

```bash
git status
git diff
git add index.html
git status
git diff --staged
```

Pertanyaan:

1. Apa perbedaan output `git diff` dan `git diff --staged`?
2. Mengapa file perlu masuk Staging Area sebelum commit?
3. Apa yang terjadi jika file diubah setelah menjalankan `git add`?

### Challenge 2 — Mengambil Perubahan Tanpa Clone Ulang

Setelah Workstation B melakukan push, coba ambil perubahan terbaru di Workstation A menggunakan:

```bash
git fetch origin
```

Kemudian periksa:

```bash
git log --oneline --all --graph
```

Bandingkan dengan:

```bash
git pull origin main
```

Pertanyaan:

1. Apa perbedaan `git fetch` dan `git pull`?
2. Mengapa engineer perlu memahami perbedaan keduanya?
3. Dalam situasi apa `git fetch` lebih tepat digunakan sebelum integrasi perubahan?

### Challenge 3 — Simulasi Konflik

> [!WARNING]
> Lakukan challenge ini hanya setelah Task 5 berhasil. Simulasi konflik mengubah file yang sama pada dua direktori. Jangan melakukan `git reset --hard` atau menghapus perubahan yang belum disimpan.

1. Pada Workstation A, ubah satu baris di `index.html`, lalu commit secara lokal tanpa push.
2. Pada Workstation B, ubah baris yang sama dengan isi berbeda, lalu commit dan push.
3. Kembali ke Workstation A dan jalankan:

```bash
git pull origin main
```

4. Amati apakah Git menolak integrasi karena riwayat atau perubahan yang bertentangan.
5. Jika terjadi merge conflict, periksa file yang bertanda conflict, selesaikan secara manual, lalu:

```bash
git add index.html
git commit
```

6. Setelah konflik selesai dan branch sudah terintegrasi, push hasilnya:

```bash
git push origin main
```

> [!NOTE]
> Hasil challenge bergantung pada urutan perubahan dan kondisi repository. Jika Git dapat melakukan fast-forward atau tidak menemukan konflik, ulangi dengan memastikan kedua workstation mengubah baris yang sama dari commit dasar yang sama.

## Cleanup

### 1. Periksa lokasi direktori

```bash
pwd
```

### 2. Kembali ke direktori induk

```bash
cd ..
```

### 3. Hapus direktori lab jika sudah tidak diperlukan

Untuk Linux atau macOS:

```bash
rm -rf company-web-portal workstation-b
```

Untuk PowerShell:

```powershell
Remove-Item -Recurse -Force company-web-portal, workstation-b
```

> [!WARNING]
> Perintah penghapusan di atas bersifat permanen untuk direktori yang dituju. Pastikan kamu berada di direktori induk yang benar dan tidak memiliki file penting di dalamnya sebelum menjalankannya.

### 4. Remote Repository

Repository GitHub tidak ikut terhapus ketika direktori lokal dihapus.

Jika repository GitHub masih ingin digunakan sebagai portfolio, biarkan tetap tersedia.

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `git: command not found` | Git belum terinstal atau tidak ada di PATH | Instal Git dan buka ulang terminal |
| `Author identity unknown` | Identitas Git belum dikonfigurasi | Atur `user.name` dan `user.email` |
| `nothing to commit` | Tidak ada perubahan baru untuk di-commit | Periksa `git status` |
| `remote origin already exists` | Remote bernama origin sudah terdaftar | Periksa `git remote -v` |
| `repository not found` | URL salah atau akses repository tidak tersedia | Periksa URL dan permission GitHub |
| `Authentication failed` | Autentikasi GitHub gagal | Periksa Git Credential Manager atau SSH |
| `src refspec main does not match any` | Branch main belum tersedia atau belum ada commit | Buat commit dan periksa nama branch |
| `non-fast-forward` | Remote memiliki commit yang belum ada di lokal | Ambil dan integrasikan perubahan remote sebelum push |
| `CONFLICT (content)` | Perubahan pada bagian file yang sama bertentangan | Selesaikan conflict secara manual |

### Command Diagnostik

```bash
# Melihat status repository
git status

# Melihat commit history
git log --oneline --graph --all

# Melihat branch aktif
git branch --show-current

# Melihat daftar remote
git remote -v

# Melihat perubahan yang belum di-stage
git diff

# Melihat perubahan yang sudah di-stage
git diff --staged

# Mengambil informasi terbaru dari remote tanpa mengintegrasikan
git fetch origin
```

## Refleksi

Jawab pertanyaan berikut setelah menyelesaikan seluruh task.

1. Apa perbedaan Local Repository dan Remote Repository?
2. Mengapa Git menggunakan Working Directory, Staging Area, dan Commit History?
3. Apa perbedaan `git add`, `git commit`, dan `git push`?
4. Apa perbedaan `git clone`, `git pull`, dan `git fetch`?
5. Mengapa remote repository penting dalam kolaborasi tim?
6. Apa yang terjadi jika dua developer mengubah bagian file yang sama?
7. Dalam pekerjaan DevOps, bagaimana Git mendukung source code management dan CI/CD pipeline?

## Checklist Penyelesaian

### Local Repository

- [ ] Memahami fungsi Local Repository.
- [ ] Berhasil menjalankan `git init`.
- [ ] Memahami Working Directory.
- [ ] Memahami Staging Area.
- [ ] Berhasil membuat commit.
- [ ] Berhasil memeriksa commit history.

### Remote Repository

- [ ] Memahami fungsi Remote Repository.
- [ ] Berhasil membuat repository GitHub.
- [ ] Berhasil menghubungkan remote dengan `git remote add`.
- [ ] Berhasil melakukan `git push`.
- [ ] Berhasil melakukan `git clone`.
- [ ] Berhasil melakukan `git pull`.

### Troubleshooting dan Praktik

- [ ] Berhasil menjalankan negative test.
- [ ] Memahami cara membaca error Git.
- [ ] Memahami perbedaan `git fetch` dan `git pull`.
- [ ] Mampu menjelaskan workflow Git dari lokal ke remote.
- [ ] Menyelesaikan challenge tambahan.

## Penerapan di Industri

Dalam lingkungan kerja nyata, Git digunakan sebagai bagian dari Software Development Lifecycle dan DevOps workflow.

Contoh workflow tim:

```mermaid
flowchart TD
    A["Developer"] --> B["Local Repository"]
    B --> C["Commit Changes"]
    C --> D["Push Feature Branch"]
    D --> E["Remote Repository"]
    E --> F["Pull Request"]
    F --> G["Code Review"]
    G --> H["Merge to Main"]
    H --> I["CI/CD Pipeline"]
    I --> J["Build, Test, Deploy"]
```

Praktik yang umum dilakukan engineer:

1. Developer membuat perubahan pada local branch.
2. Perubahan disimpan dalam commit dengan pesan yang jelas.
3. Developer mengirim branch ke remote repository.
4. Developer membuat Pull Request untuk code review.
5. Tim melakukan review dan mengintegrasikan perubahan ke branch utama.
6. CI/CD pipeline menjalankan build, test, dan deployment sesuai konfigurasi.

> [!IMPORTANT]
> Lab ini menggunakan satu repository GitHub dan dua direktori lokal untuk mensimulasikan kolaborasi. Dalam industri, masing-masing developer biasanya bekerja dari workstation atau environment yang berbeda. Proses Pull Request, branch protection, dan CI/CD merupakan pengembangan workflow yang belum dibahas secara mendalam dalam materi ini.

## Referensi

1. KodeKloud — Git for Beginners: Local and Remote Repositories  
   https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/d8fabd78-ff09-44c3-8024-2a4539d523d3

2. Git Documentation — Getting a Git Repository  
   https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository

3. Git Documentation — Recording Changes to the Repository  
   https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

4. Git Documentation — Working with Remotes  
   https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes

5. GitHub Docs — About Remote Repositories  
   https://docs.github.com/en/repositories
