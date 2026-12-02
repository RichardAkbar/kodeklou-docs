
# Cloning Remote Repositories

> **Level:** Beginner  
> **Category:** Version Control / Git  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** Cloning Remote Repositories  
> **Course:** [Git for Beginners](https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/ccf54d0a-57ff-4001-a710-d4129f1708c7)

---

## 1. TL;DR

- `git clone` digunakan untuk mengambil salinan repository remote ke komputer lokal.
- Cloning merupakan cara standar bagi anggota tim baru untuk mendapatkan project yang sudah ada.
- Materi ini menggunakan SSH URL dari GitHub sebagai contoh alamat repository.
- Git secara default membuat folder lokal dengan nama yang sama seperti repository remote.
- Setelah cloning, masuk ke folder menggunakan `cd`.
- `git log` dapat digunakan untuk melihat riwayat commit project yang sudah di-clone.
- Repository hasil clone dapat digunakan untuk melanjutkan pengembangan dan berinteraksi dengan remote repository.

## 2. Prasyarat

Sebelum mempelajari Git Clone, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git | Distributed Version Control System |
| Git Repository | Tempat Git menyimpan riwayat perubahan |
| Local Repository | Repository yang berada di komputer lokal |
| Remote Repository | Repository yang di-host pada platform seperti GitHub |
| SSH | Protokol untuk komunikasi aman dengan remote server |
| Commit | Snapshot perubahan yang disimpan Git |
| Git Log | Command untuk melihat riwayat commit |
| GitHub | Platform hosting repository Git |

Materi sebelumnya yang perlu dipahami:

- Initialize a Git Repository
- Git Commit
- Git Log
- Git Branches
- Git Merging Branches
- Initialize Remote Repositories
- Pushing to Remote Repositories

## 3. Konsep Inti

### 3.1 What is Git Clone?

[Dokumentasi] Git Clone merupakan command yang digunakan untuk mendapatkan salinan repository remote ke komputer lokal.

[Transcript] Ketika anggota tim baru bergabung dalam sebuah project, anggota tersebut dapat melakukan cloning agar mendapatkan seluruh data project yang tersedia pada remote repository.

Contohnya, sebuah tim memiliki repository aplikasi di GitHub:

```text
GitHub
└── ecommerce-application
```

Developer baru belum memiliki project tersebut di komputer lokal.

Dengan menjalankan:

```bash
git clone <SSH-URL>
```

Git akan mengambil repository tersebut dan membuat salinan lokal.

**Mengapa Git Clone diperlukan?**

Tanpa cloning, developer baru harus mendapatkan source code dan riwayat project dengan cara lain.

Dengan Git Clone, developer dapat memperoleh repository yang sudah ada, termasuk riwayat commit, sehingga bisa langsung mulai bekerja.

### 3.2 Git Clone Command

[Dokumentasi] Struktur dasar command:

```bash
git clone <repository-url>
```

Contoh:

```bash
git clone git@github.com:account/remote-repo.git
```

Penjelasan:

| Component | Fungsi |
|---|---|
| `git` | Menjalankan Git |
| `clone` | Mengambil salinan repository |
| SSH URL | Alamat remote repository |

[Transcript] Video menggunakan SSH link dari GitHub sebagai alamat repository yang akan di-clone.

### 3.3 What is SSH URL?

[Dokumentasi] SSH URL merupakan alamat repository yang digunakan untuk mengakses remote melalui SSH.

Contoh:

```text
git@github.com:account/remote-repo.git
```

Format umum SSH URL GitHub:

```text
git@github.com:USERNAME/REPOSITORY.git
```

Berbeda dengan HTTPS URL:

```text
https://github.com/USERNAME/REPOSITORY.git
```

Keduanya dapat digunakan untuk cloning, tetapi materi KodeKloud ini berfokus pada SSH.

**Persiapan SSH:**

[Tambahan] Untuk menggunakan SSH, komputer perlu memiliki SSH key yang sudah dikonfigurasi dan public key yang terdaftar pada akun GitHub.

Jika SSH belum dikonfigurasi, proses cloning melalui SSH dapat gagal karena autentikasi.

Dokumentasi resmi:

https://docs.github.com/en/authentication/connecting-to-github-with-ssh

### 3.4 GitHub Clone Interface

[Dokumentasi] Untuk mendapatkan SSH URL dari GitHub:

1. Buka repository yang ingin di-clone.
2. Cari tombol hijau `Code` (dalam video disebut Clone).
3. Klik tombol tersebut.
4. Pilih tab `SSH`.
5. Salin SSH URL.

Contoh:

```text
git@github.com:account/remote-repo.git
```

[Transcript] Video memperlihatkan proses mengambil SSH link melalui tampilan repository GitHub sebelum menjalankan Git Clone.

### 3.5 Default Clone Directory

[Dokumentasi] Secara default, Git akan membuat folder lokal dengan nama yang sama seperti repository remote.

Contoh command:

```bash
git clone git@github.com:account/remote-repo.git
```

Git membuat folder:

```text
remote-repo/
```

Struktur sederhananya:

```text
Current Directory/
└── remote-repo/
    ├── .git/
    ├── README.md
    ├── src/
    └── ...
```

Nama dan isi file bergantung pada repository yang di-clone.

[Transcript] Setelah cloning selesai, developer masuk ke folder yang baru dibuat menggunakan command `cd`.

```bash
cd remote-repo
```

### 3.6 Navigating the Cloned Repository

Setelah repository berhasil di-clone, masuk ke direktori project:

```bash
cd remote-repo
```

Kemudian periksa isi repository:

```bash
ls
```

Untuk memeriksa riwayat commit:

```bash
git log
```

[Dokumentasi] Git Log menampilkan riwayat commit project.

[Transcript] Video menunjukkan bahwa setelah cloning, developer dapat melihat seluruh riwayat commit repository menggunakan `git log`.

### 3.7 Git Clone and Repository History

[Dokumentasi] Repository hasil cloning tidak hanya berisi file project, tetapi juga riwayat Git yang tersedia pada repository remote.

Contoh:

```bash
git log
```

Contoh informasi yang ditampilkan:

```text
commit 67c833e3...
Author: John Doe <john@doe>
Date: Sun Jun 14 14:45:07 2020

    Added first story
```

Informasi tersebut memperlihatkan:

- Commit hash.
- Author.
- Tanggal commit.
- Commit message.

Dengan riwayat tersebut, developer dapat memahami perubahan yang pernah dilakukan pada project.

---

## 4. Diagram

### 4.1 Git Clone Workflow

```mermaid
flowchart TD
    A["GitHub Remote Repository"] --> B["Copy SSH URL"]
    B --> C["Developer Runs git clone"]
    C --> D["Git Downloads Repository"]
    D --> E["Local Repository Created"]
    E --> F["cd into Repository"]
    F --> G["git log"]
    G --> H["Review Project History"]
    H --> I["Start Local Development"]
```

Cara membaca:

1. Developer membuka repository GitHub.
2. Developer mengambil SSH URL.
3. Developer menjalankan `git clone`.
4. Git mengambil repository ke komputer lokal.
5. Git membuat folder project.
6. Developer masuk ke folder.
7. Developer memeriksa commit history.
8. Developer dapat mulai bekerja pada project.

### 4.2 Local and Remote Repository After Clone

```mermaid
flowchart LR
    A["GitHub Remote Repository"] -->|"git clone"| B["Local Repository"]
    B --> C["Project Files"]
    B --> D["Git Commit History"]
    B --> E["Remote Configuration"]
```

Setelah cloning, developer memiliki salinan project lokal beserta informasi Git yang diperlukan untuk bekerja dengan remote repository.

---

## 5. Cara Kerja / Alur

Berikut urutan cloning repository dari GitHub.

### Step 1 — Open GitHub Repository

Buka repository GitHub yang ingin di-clone.

Contoh:

```text
https://github.com/account/remote-repo
```

### Step 2 — Copy SSH URL

Klik tombol `Code`.

Pilih tab `SSH`.

Salin URL:

```text
git@github.com:account/remote-repo.git
```

### Step 3 — Open Local Terminal

Buka PowerShell, Git Bash, atau Linux Terminal.

Masuk ke direktori tempat repository akan disimpan.

Contoh:

```bash
cd ~/projects
```

### Step 4 — Clone Repository

Jalankan:

```bash
git clone git@github.com:account/remote-repo.git
```

Git akan mengambil repository dari GitHub dan membuat folder lokal.

### Step 5 — Navigate to Repository

Masuk ke folder hasil cloning:

```bash
cd remote-repo
```

### Step 6 — Review Commit History

Jalankan:

```bash
git log
```

Periksa commit history yang tersedia.

### Step 7 — Start Working

Setelah repository berhasil di-clone, developer dapat mulai mengembangkan project secara lokal.

---

## 6. Cheat Sheet Command

```bash
# Clone repository menggunakan SSH URL
git clone git@github.com:USERNAME/REPOSITORY.git

# Clone repository menggunakan HTTPS URL
# [Tambahan] Alternatif selain SSH
git clone https://github.com/USERNAME/REPOSITORY.git

# Masuk ke folder repository hasil clone
cd REPOSITORY

# Melihat isi folder
ls

# Memeriksa status repository
git status

# Melihat daftar branch lokal
git branch

# Melihat riwayat commit
git log

# Melihat riwayat commit dalam format ringkas
git log --oneline

# Melihat konfigurasi remote
git remote -v
```

### Penjelasan Command

| Command | Fungsi |
|---|---|
| `git clone <URL>` | Mengambil salinan repository remote |
| `cd <folder>` | Masuk ke direktori repository |
| `ls` | Melihat isi direktori |
| `git status` | Memeriksa kondisi repository |
| `git branch` | Melihat branch lokal |
| `git log` | Melihat riwayat commit |
| `git remote -v` | Memeriksa remote yang terkonfigurasi |

---

## 7. Hands-on Lab

### Lab Objective

Melakukan cloning repository GitHub ke komputer lokal dan memeriksa project serta riwayat commit.

### Environment

- Windows / Linux
- Git
- GitHub Account
- SSH Key GitHub atau HTTPS URL
- PowerShell / Git Bash

### Scenario

Seorang developer baru bergabung dengan tim yang mengembangkan aplikasi e-commerce.

Tim sudah memiliki repository di GitHub.

Developer tersebut perlu mendapatkan source code dan riwayat project agar dapat mulai bekerja.

Tugas kamu adalah melakukan cloning repository ke komputer lokal.

### Step 1 — Prepare Working Directory

Buat folder tempat menyimpan project:

```bash
mkdir git-clone-lab
cd git-clone-lab
```

### Step 2 — Obtain GitHub Repository URL

Buka repository GitHub yang akan digunakan.

Klik:

```text
Code → SSH
```

Salin SSH URL repository.

Contoh:

```text
git@github.com:USERNAME/REPOSITORY.git
```

### Step 3 — Clone Repository

Jalankan:

```bash
git clone git@github.com:USERNAME/REPOSITORY.git
```

Ganti URL dengan repository yang benar-benar dapat kamu akses.

### Step 4 — Navigate into Cloned Repository

Masuk ke folder hasil cloning:

```bash
cd REPOSITORY
```

### Step 5 — Inspect Repository

Periksa isi folder:

```bash
ls
```

Periksa status:

```bash
git status
```

Periksa branch:

```bash
git branch
```

### Step 6 — Review Commit History

Jalankan:

```bash
git log
```

Kemudian:

```bash
git log --oneline
```

### Step 7 — Verify Remote Configuration

Jalankan:

```bash
git remote -v
```

Pastikan repository hasil cloning sudah memiliki remote yang sesuai.

### Expected Result

- Repository berhasil di-clone.
- Folder lokal terbentuk.
- File project tersedia.
- Commit history dapat dilihat.
- Remote repository sudah terkonfigurasi.

---

## 8. Penerapan di Production

Git Clone sangat penting dalam workflow pengembangan software dan DevOps.

### Contoh Skenario Onboarding Developer

Sebuah perusahaan memiliki repository aplikasi pada GitHub.

Developer baru bergabung dan perlu mendapatkan source code.

Workflow:

1. Administrator atau tim memberikan akses ke repository.
2. Developer membuka repository GitHub.
3. Developer mengambil SSH URL.
4. Developer menjalankan Git Clone.
5. Developer memeriksa commit history.
6. Developer mulai bekerja pada branch yang sesuai.

### Penerapan dalam DevOps

[Tambahan] Git Clone juga digunakan dalam berbagai workflow automation.

Contohnya:

- Developer meng-clone repository untuk pengembangan lokal.
- Jenkins mengambil source code dari repository untuk proses build.
- Automation tools mengambil repository konfigurasi.
- Engineer mengambil repository infrastructure-as-code untuk menjalankan Terraform.

Contoh penggunaan:

```bash
git clone git@github.com:organization/infrastructure-code.git
```

Setelah cloning, engineer dapat mengakses file konfigurasi Terraform, Ansible, Kubernetes manifest, atau source code lainnya.

---

## 9. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| Git Clone | Mengambil repository beserta riwayatnya dalam satu proses | Memerlukan akses ke remote | Developer baru bergabung dengan project |
| Git Init | Membuat repository Git baru secara lokal | Tidak otomatis mengambil project remote | Memulai project baru |
| Download ZIP | Mudah mendapatkan snapshot file | Tidak membawa Git history atau konfigurasi repository hasil clone | Hanya membutuhkan source code tanpa workflow Git |
| Git Pull | Memperbarui repository lokal yang sudah ada | Memerlukan repository lokal yang sudah dikonfigurasi | Mengambil perubahan terbaru |

> [!NOTE]
> Perbandingan Git Init, Download ZIP, dan Git Pull merupakan tambahan di luar pembahasan utama lesson.

### Git Clone vs Git Pull

Keduanya memiliki tujuan berbeda:

| Git Clone | Git Pull |
|---|---|
| Mengambil repository untuk pertama kali | Memperbarui repository lokal yang sudah ada |
| Membuat folder repository lokal | Bekerja pada repository lokal yang sudah tersedia |
| Mengambil riwayat repository | Mengambil dan mengintegrasikan perubahan remote |

---

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `Permission denied (publickey)` | SSH key belum dikonfigurasi atau tidak terdaftar di GitHub | Periksa SSH key dan konfigurasi GitHub |
| `Repository not found` | URL salah atau tidak memiliki akses | Periksa URL dan permission |
| `Could not resolve hostname` | Masalah DNS atau koneksi internet | Periksa koneksi jaringan |
| `destination path already exists` | Folder tujuan sudah tersedia dan tidak kosong | Gunakan folder tujuan yang berbeda |
| `fatal: not a git repository` | Berada di luar folder repository | Masuk ke folder hasil cloning |
| `git: command not found` | Git belum terinstal atau PATH belum dikonfigurasi | Instal Git dan periksa PATH |

### Additional Troubleshooting Commands

```bash
# Memeriksa versi Git
git --version

# Memeriksa koneksi SSH ke GitHub
ssh -T git@github.com

# Memeriksa remote repository
git remote -v

# Memeriksa status repository
git status

# Memeriksa commit history
git log --oneline
```

> [!IMPORTANT]
> Perintah `ssh -T git@github.com` merupakan tambahan untuk memeriksa autentikasi SSH. Jika SSH key belum dikonfigurasi, perintah tersebut mungkin gagal.

---

## 11. Glossary

| Term | Definition |
|---|---|
| Git Clone | Command untuk mengambil salinan repository remote |
| Remote Repository | Repository Git yang di-host secara remote |
| Local Repository | Repository Git pada komputer lokal |
| SSH | Protokol komunikasi aman untuk mengakses remote server |
| SSH URL | Alamat repository yang menggunakan SSH |
| HTTPS URL | Alamat repository yang menggunakan HTTPS |
| GitHub | Platform hosting repository Git |
| Commit History | Riwayat perubahan yang disimpan dalam Git |
| Clone Directory | Folder lokal hasil cloning |
| Git Log | Command untuk melihat riwayat commit |

---

## 12. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git Clone digunakan untuk mendapatkan salinan repository remote ke komputer lokal.
2. Git Clone merupakan metode standar untuk mendapatkan project yang sudah tersedia di remote repository.
3. SSH URL dapat digunakan untuk melakukan cloning repository GitHub.
4. Git secara default membuat folder lokal dengan nama repository.
5. Setelah cloning, developer dapat masuk ke folder project menggunakan `cd`.
6. Git Log digunakan untuk melihat riwayat commit repository hasil cloning.
7. Repository hasil cloning dapat digunakan untuk melanjutkan pengembangan dan kolaborasi tim.

---

## 13. Checklist

- [ ] Memahami fungsi Git Clone.
- [ ] Memahami perbedaan Local Repository dan Remote Repository.
- [ ] Memahami SSH URL.
- [ ] Mengetahui cara mengambil SSH URL dari GitHub.
- [ ] Memahami command `git clone`.
- [ ] Memahami folder yang dibuat setelah cloning.
- [ ] Memahami penggunaan `cd`.
- [ ] Memeriksa commit history menggunakan `git log`.
- [ ] Memeriksa remote configuration.
- [ ] Mempraktikkan cloning repository GitHub.

---

## 14. Referensi

### KodeKloud

- [Cloning Remote Repositories — Video Lesson](https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/ccf54d0a-57ff-4001-a710-d4129f1708c7)
- [Cloning Remote Repositories — Practice Lab](https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/98603f2e-51a0-4029-bea4-5f53c7a1cd42)

### Official Documentation

- [Git Clone Documentation](https://git-scm.com/docs/git-clone)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub — Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
