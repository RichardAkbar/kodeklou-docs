# Hands-on Lab: Git Basic Operations

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux / Version Control  
> **Level:** Beginner  
> **Topic:** Git Basic Operations  
> **Environment:** KodeKloud Linux Playground  
> **Duration:** 45–60 Minutes  
> **Status:** In Progress

---

## 1. Project Overview

### 1.1 Deskripsi Lab

Pada lab ini, saya akan mempraktikkan dasar penggunaan Git pada Linux Environment.

Git merupakan Distributed Version Control System yang digunakan untuk mengelola dan melacak perubahan file dalam sebuah project.

Praktik ini mencakup instalasi Git, konfigurasi identitas developer, inisialisasi repository, pemeriksaan direktori internal `.git`, serta pembuatan file project.

### 1.2 Skenario Production

Saya berperan sebagai Junior DevOps Engineer yang baru bergabung dengan sebuah software development team.

Tim menggunakan Git untuk mengelola source code aplikasi dan configuration files.

Sebelum mulai bekerja, saya diminta untuk:

1. Memastikan Git tersedia pada Linux server.
2. Mengatur identitas developer.
3. Membuat project directory.
4. Menginisialisasi Git Repository.
5. Memeriksa struktur internal repository.
6. Membuat beberapa file project.
7. Memastikan file dan konfigurasi dapat diperiksa.

### 1.3 Lab Objectives

Setelah menyelesaikan lab ini, saya mampu:

- Memeriksa instalasi Git.
- Menginstal Git jika belum tersedia.
- Mengatur Git username dan email.
- Memahami Global dan Local Configuration.
- Membuat project directory.
- Menginisialisasi repository menggunakan `git init`.
- Memeriksa direktori `.git`.
- Memeriksa konfigurasi repository.
- Membuat file di dalam repository.
- Memverifikasi isi file.
- Memahami bahwa Git tidak otomatis memasukkan semua perubahan ke dalam riwayat repository.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Linux | Operating System |
| Git | Version Control System |
| Bash | Command Line Interface |
| KodeKloud Playground | Hands-on Lab Environment |

---

## 3. Prerequisites

Sebelum memulai lab, pastikan:

- Memiliki akses ke Linux Terminal.
- Memahami command dasar Linux.
- Memiliki akses sudo jika instalasi Git diperlukan.
- Memiliki koneksi internet jika Git perlu diinstal.

### Basic Linux Commands

| Command | Fungsi |
|---|---|
| `whoami` | Menampilkan user aktif |
| `hostname` | Menampilkan hostname |
| `pwd` | Menampilkan direktori saat ini |
| `ls` | Menampilkan isi direktori |
| `mkdir` | Membuat direktori |
| `cd` | Berpindah direktori |
| `cat` | Menampilkan isi file |
| `which` | Menampilkan lokasi binary |

---

## 4. Target Directory Structure

Pada akhir lab, struktur project yang dibuat:

```text
~/git-basic-operations-lab/
│
├── .git/
│   ├── branches/
│   ├── config
│   ├── description
│   ├── HEAD
│   ├── hooks/
│   ├── info/
│   ├── objects/
│   └── refs/
│
├── file1
└── file2
```

Catatan:

Direktori `.git` dibuat secara otomatis ketika menjalankan `git init`.

Struktur internal dapat memiliki perbedaan sesuai versi Git.

---

# 5. Hands-on Tasks

## Task 1 — Check Git Installation

### Objective

Memastikan Git sudah terinstal pada Linux server dan mengetahui versi Git yang digunakan.

### Step 1 — Check Git Version

```bash
git --version
```

### Step 2 — Check Git Binary Location

```bash
which git
```

### Step 3 — Check User and Hostname

```bash
whoami
hostname
```

### Expected Output

Contoh:

```text
git version 2.x.x
/usr/bin/git
kodekloud
```

Versi Git dan hostname dapat berbeda sesuai environment.

### Verification

- [ ] Git version berhasil ditampilkan.
- [ ] Lokasi binary Git berhasil ditemukan.
- [ ] User Linux berhasil diketahui.
- [ ] Hostname berhasil diketahui.

---

## Task 2 — Install Git

### Objective

Menginstal Git apabila belum tersedia pada Linux server.

### Step 1 — Check Git Availability

```bash
git --version
```

Jika Git sudah tersedia, instalasi tidak perlu dilakukan lagi.

Jika Git belum tersedia, lanjutkan ke langkah berikutnya.

### Step 2 — Update Package Repository

Untuk Ubuntu atau Debian:

```bash
sudo apt update
```

### Step 3 — Install Git

```bash
sudo apt install git -y
```

### Step 4 — Verify Installation

```bash
git --version
```

### Expected Output

Contoh:

```text
git version 2.x.x
```

Versi yang ditampilkan bergantung pada package repository dan versi distribusi Linux.

### Verification

- [ ] Package repository berhasil diperbarui.
- [ ] Git berhasil diinstal jika sebelumnya belum tersedia.
- [ ] Git version berhasil ditampilkan.

---

## Task 3 — Configure Git Username and Email

### Objective

Mengatur identitas developer yang akan digunakan sebagai author pada Git commit.

### Step 1 — Configure Global Username

```bash
git config --global user.name "Richard Akbar"
```

### Step 2 — Configure Global Email

Gunakan email yang ingin dikaitkan dengan commit Git.

```bash
git config --global user.email "your-email@example.com"
```

Ganti `your-email@example.com` dengan email yang digunakan untuk Git.

### Step 3 — Verify Username

```bash
git config --global user.name
```

### Step 4 — Verify Email

```bash
git config --global user.email
```

### Expected Output

Contoh:

```text
Richard Akbar
your-email@example.com
```

### Important Notes

Git username dan email merupakan identitas author.

Informasi tersebut bukan password atau credential login GitHub.

### Verification

- [ ] Global username berhasil dikonfigurasi.
- [ ] Global email berhasil dikonfigurasi.
- [ ] Username berhasil ditampilkan.
- [ ] Email berhasil ditampilkan.

---

## Task 4 — Verify Git Configuration

### Objective

Memeriksa konfigurasi Git dan memahami perbedaan Global Configuration dengan Local Configuration.

### Step 1 — Display All Git Configuration

```bash
git config --list
```

### Step 2 — Display Global Username

```bash
git config --global user.name
```

### Step 3 — Display Global Email

```bash
git config --global user.email
```

### Step 4 — Display Configuration Files

```bash
git config --list --show-origin
```

Command tersebut membantu melihat sumber file konfigurasi yang digunakan Git.

### Understanding Global and Local Configuration

**Global Configuration**

```bash
git config --global user.name "Richard Akbar"
git config --global user.email "your-email@example.com"
```

Berlaku untuk seluruh repository pengguna pada mesin tersebut, kecuali jika ditimpa oleh konfigurasi dengan prioritas lebih tinggi.

**Local Configuration**

Konfigurasi local akan dibuat pada repository di Task 8.

```bash
git config user.name "Richard Akbar"
git config user.email "your-email@example.com"
```

Konfigurasi local hanya berlaku pada repository tersebut.

### Verification

- [ ] Seluruh konfigurasi Git berhasil ditampilkan.
- [ ] Global username sesuai.
- [ ] Global email sesuai.
- [ ] Memahami perbedaan Global dan Local Configuration.

---

## Task 5 — Create Project Directory

### Objective

Membuat direktori project yang akan digunakan sebagai tempat penyimpanan repository Git.

### Step 1 — Check Current Directory

```bash
pwd
```

### Step 2 — Create Project Directory

```bash
mkdir -p ~/git-basic-operations-lab
```

### Step 3 — Navigate to Project Directory

```bash
cd ~/git-basic-operations-lab
```

### Step 4 — Verify Current Directory

```bash
pwd
```

### Step 5 — List Directory Contents

```bash
ls -la
```

### Expected Output

Contoh:

```text
/home/user/git-basic-operations-lab
```

Direktori masih kosong sebelum Git Repository diinisialisasi.

### Verification

- [ ] Project directory berhasil dibuat.
- [ ] Berhasil masuk ke project directory.
- [ ] Lokasi direktori berhasil diverifikasi.

---

## Task 6 — Initialize Git Repository

### Objective

Menginisialisasi direktori project menjadi Git Repository menggunakan `git init`.

### Step 1 — Ensure You Are Inside the Project Directory

```bash
pwd
```

Pastikan berada di:

```text
/home/user/git-basic-operations-lab
```

Path aktual dapat berbeda sesuai Linux user.

### Step 2 — Initialize Git Repository

```bash
git init
```

### Expected Output

Contoh:

```text
Initialized empty Git repository in /home/user/git-basic-operations-lab/.git/
```

### Step 3 — Verify Hidden Git Directory

```bash
ls -la
```

Contoh:

```text
.
..
.git
```

### Understanding

Command `git init` membuat direktori tersembunyi `.git`.

Direktori tersebut digunakan untuk menyimpan informasi internal repository.

### Verification

- [ ] `git init` berhasil dijalankan.
- [ ] Direktori `.git` berhasil dibuat.
- [ ] Project directory sudah menjadi Git Repository.

---

## Task 7 — Inspect the `.git` Directory

### Objective

Memahami struktur direktori internal Git Repository.

### Step 1 — List `.git` Directory

```bash
ls .git
```

### Expected Output

Contoh:

```text
branches
config
description
HEAD
hooks
info
objects
refs
```

### Step 2 — Display Detailed Directory Contents

```bash
ls -la .git
```

### Step 3 — Inspect Important Git Components

Periksa konfigurasi:

```bash
cat .git/config
```

Periksa HEAD:

```bash
cat .git/HEAD
```

### Understanding `.git` Components

| Component | Fungsi |
|---|---|
| `config` | Menyimpan konfigurasi repository |
| `HEAD` | Menunjukkan referensi posisi kerja saat ini |
| `objects` | Menyimpan objek dan data Git |
| `refs` | Menyimpan referensi seperti branch dan tag |
| `hooks` | Menyimpan script hook Git |
| `description` | Menyimpan deskripsi repository |
| `branches` | Direktori untuk informasi branch |
| `info` | Menyimpan informasi tambahan repository |

### Verification

- [ ] Isi direktori `.git` berhasil ditampilkan.
- [ ] Memahami fungsi file `config`.
- [ ] Memahami fungsi file `HEAD`.
- [ ] Memahami fungsi direktori `objects` dan `refs`.

---

## Task 8 — Inspect and Configure Repository Configuration

### Objective

Memeriksa konfigurasi repository dan menerapkan Local Git Configuration.

### Step 1 — Inspect Repository Configuration

```bash
cat .git/config
```

### Step 2 — Configure Local Username

```bash
git config user.name "Richard Akbar"
```

### Step 3 — Configure Local Email

```bash
git config user.email "your-email@example.com"
```

### Step 4 — Verify Local Username

```bash
git config --local user.name
```

### Step 5 — Verify Local Email

```bash
git config --local user.email
```

### Step 6 — Inspect Updated Configuration

```bash
cat .git/config
```

### Expected Output

Contoh:

```text
[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true

[user]
        name = Richard Akbar
        email = your-email@example.com
```

### Important Notes

Local Configuration disimpan pada file `.git/config`.

Local Configuration memiliki prioritas lebih tinggi daripada Global Configuration untuk repository tersebut.

### Verification

- [ ] Local username berhasil dikonfigurasi.
- [ ] Local email berhasil dikonfigurasi.
- [ ] Konfigurasi berhasil ditampilkan.
- [ ] Memahami lokasi konfigurasi repository.

---

## Task 9 — Create Project Files

### Objective

Membuat file di dalam Git Repository sebagai simulasi source code project.

### Step 1 — Create file1

```bash
echo "This is the ORIGINAL line of code in file1" > file1
```

### Step 2 — Create file2

```bash
echo "This is the ORIGINAL line of code in file2" > file2
```

### Step 3 — List Project Files

```bash
ls
```

### Step 4 — Display Detailed File Information

```bash
ls -l
```

### Expected Output

Contoh:

```text
file1
file2
```

### Verification

- [ ] `file1` berhasil dibuat.
- [ ] `file2` berhasil dibuat.
- [ ] Kedua file terlihat di project directory.

---

## Task 10 — Verify File Contents

### Objective

Memastikan file yang dibuat memiliki isi sesuai dengan perintah yang dijalankan.

### Step 1 — Display file1

```bash
cat file1
```

### Expected Output

```text
This is the ORIGINAL line of code in file1
```

### Step 2 — Display file2

```bash
cat file2
```

### Expected Output

```text
This is the ORIGINAL line of code in file2
```

### Step 3 — Verify Both Files

```bash
ls -l file1 file2
```

### Step 4 — Inspect Project Directory

```bash
ls -la
```

### Step 5 — Inspect Git Repository Status

```bash
git status
```

### Understanding

File yang baru dibuat belum otomatis masuk ke dalam riwayat repository.

Git dapat mendeteksi file yang belum dikelola sebagai untracked files.

Pada lesson ini, fokus praktik adalah membuat dan memeriksa file.

Proses staging menggunakan `git add` dan penyimpanan perubahan menggunakan `git commit` akan dipelajari pada lesson berikutnya.

### Verification

- [ ] Isi `file1` sesuai.
- [ ] Isi `file2` sesuai.
- [ ] Kedua file berhasil diverifikasi.
- [ ] Memahami bahwa file baru belum otomatis masuk ke commit history.

---

## Task 11 — Negative Test and Troubleshooting

### Objective

Melakukan pengujian sederhana untuk memahami perilaku Git ketika command dijalankan di luar repository.

### Negative Test 1 — Run Local Configuration Outside a Repository

#### Step 1 — Move Outside the Repository

```bash
cd /tmp
```

#### Step 2 — Attempt Local Configuration

```bash
git config --local user.name "Test User"
```

### Expected Output

Contoh:

```text
fatal: --local can only be used inside a git repository
```

Pesan error dapat sedikit berbeda sesuai versi Git.

### Explanation

Git tidak dapat menyimpan Local Configuration jika command dijalankan di luar Git Repository.

#### Step 3 — Return to the Project Directory

```bash
cd ~/git-basic-operations-lab
```

### Negative Test 2 — Check Repository Directory

#### Step 1 — Verify Current Directory

```bash
pwd
```

#### Step 2 — Verify `.git` Directory

```bash
ls -la .git
```

Jika direktori `.git` tidak ditemukan, periksa apakah berada di project directory yang benar atau repository belum diinisialisasi.

### Troubleshooting Reference

| Problem | Possible Cause | Solution |
|---|---|---|
| `git: command not found` | Git belum terinstal | Install Git |
| Git identity unknown | Username atau email belum dikonfigurasi | Jalankan `git config` |
| `.git` not found | Repository belum diinisialisasi | Jalankan `git init` |
| Local configuration failed | Command dijalankan di luar repository | Masuk ke repository |
| Wrong Git identity | Konfigurasi local atau global tidak sesuai | Periksa konfigurasi Git |

### Useful Investigation Commands

```bash
git --version
```

```bash
git config --list
```

```bash
git config --list --show-origin
```

```bash
pwd
```

```bash
ls -la
```

```bash
ls .git
```

```bash
cat .git/config
```

### Verification

- [ ] Negative test berhasil dilakukan.
- [ ] Memahami alasan Local Configuration gagal di luar repository.
- [ ] Berhasil kembali ke project directory.
- [ ] Memahami cara memeriksa repository ketika terjadi masalah.

---

# 6. Final Verification

Setelah seluruh task selesai, jalankan command berikut dari dalam project directory.

### Step 1 — Check Git Version

```bash
git --version
```

### Step 2 — Check Current Directory

```bash
pwd
```

### Step 3 — Check Repository

```bash
ls -la
```

### Step 4 — Check Git Configuration

```bash
git config --list
```

### Step 5 — Check Repository Configuration

```bash
cat .git/config
```

### Step 6 — Check Project Files

```bash
ls -l
```

### Step 7 — Check File Contents

```bash
cat file1
cat file2
```

### Step 8 — Check Repository Status

```bash
git status
```

### Final Expected Directory Structure

```text
git-basic-operations-lab/
│
├── .git/
│   ├── branches/
│   ├── config
│   ├── description
│   ├── HEAD
│   ├── hooks/
│   ├── info/
│   ├── objects/
│   └── refs/
│
├── file1
└── file2
```

---

# 7. Screenshot Documentation Guide

Screenshot digunakan sebagai bukti bahwa setiap tahap lab berhasil dilakukan.

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Git Installation | Output `git --version` |
| 2 | Git Configuration | Username dan email Git |
| 3 | Project Directory | Output `pwd` dan `ls -la` |
| 4 | Git Initialization | Output `git init` |
| 5 | `.git` Directory | Isi direktori `.git` |
| 6 | Repository Configuration | Isi `.git/config` |
| 7 | Project Files | Output `ls -l` |
| 8 | File Contents | Isi `file1` dan `file2` |
| 9 | Git Status | Output `git status` |
| 10 | Negative Test | Pesan error Local Configuration di luar repository |

### Screenshot Checklist

- [ ] Screenshot Git Installation.
- [ ] Screenshot Git Configuration.
- [ ] Screenshot Project Directory.
- [ ] Screenshot Git Initialization.
- [ ] Screenshot `.git` Directory.
- [ ] Screenshot Repository Configuration.
- [ ] Screenshot Project Files.
- [ ] Screenshot File Contents.
- [ ] Screenshot Git Status.
- [ ] Screenshot Negative Test.

---

# 8. Git Basic Operations Cheat Sheet

| Command | Fungsi |
|---|---|
| `git --version` | Memeriksa versi Git |
| `sudo apt update` | Memperbarui package repository |
| `sudo apt install git -y` | Menginstal Git |
| `git config --global user.name "Name"` | Mengatur global username |
| `git config --global user.email "Email"` | Mengatur global email |
| `git config --list` | Memeriksa konfigurasi Git |
| `git config --list --show-origin` | Melihat konfigurasi dan sumbernya |
| `mkdir -p directory` | Membuat direktori |
| `cd directory` | Berpindah direktori |
| `git init` | Menginisialisasi repository |
| `ls -la` | Melihat seluruh isi direktori |
| `ls .git` | Melihat isi direktori internal Git |
| `cat .git/config` | Melihat konfigurasi repository |
| `git config --local user.name "Name"` | Mengatur local username |
| `git config --local user.email "Email"` | Mengatur local email |
| `git status` | Melihat status perubahan repository |
| `cat file1` | Melihat isi file1 |

---

# 9. Production Relevance

Git Basic Operations merupakan fondasi dalam pekerjaan DevOps Engineer, Cloud Engineer, dan Site Reliability Engineer.

### 9.1 Source Code Management

Git digunakan untuk mengelola source code aplikasi dan menyimpan riwayat perubahan.

### 9.2 Infrastructure as Code

Git dapat digunakan untuk menyimpan dan mengelola:

- Terraform configuration.
- Ansible Playbook.
- Kubernetes manifests.
- Dockerfile.
- Helm charts.

### 9.3 CI/CD Pipeline

Git Repository dapat digunakan sebagai sumber perubahan untuk menjalankan pipeline Jenkins atau GitHub Actions.

### 9.4 Team Collaboration

Developer dapat berbagi perubahan melalui Remote Repository.

### 9.5 Troubleshooting

Riwayat perubahan membantu tim mengidentifikasi perubahan yang menyebabkan masalah pada aplikasi atau infrastructure.

---

# 10. Cleanup

Jika ingin menghapus direktori lab setelah seluruh praktik selesai:

**Pastikan berada di luar direktori lab terlebih dahulu.**

```bash
cd ~
```

Kemudian:

```bash
rm -rf ~/git-basic-operations-lab
```

Periksa:

```bash
ls -la ~
```

**Warning:** Command `rm -rf` menghapus direktori beserta seluruh isinya secara permanen. Pastikan path yang digunakan sudah benar.

Jika ingin mempertahankan hasil praktik untuk dokumentasi GitHub, jangan jalankan cleanup.

---

# 11. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan lab.

1. Apa fungsi Git dalam software development?
2. Apa perbedaan Local Repository dan Remote Repository?
3. Apa fungsi `git init`?
4. Apa yang terjadi ketika menjalankan `git init`?
5. Apa fungsi direktori `.git`?
6. Apa fungsi file `.git/config`?
7. Apa perbedaan Global dan Local Configuration?
8. Mengapa Git membutuhkan username dan email?
9. Apakah Git otomatis memasukkan semua file ke dalam commit history?
10. Mengapa Git penting dalam workflow DevOps?
11. Apa yang terjadi ketika Local Configuration dijalankan di luar repository?

---

# 12. Completion Checklist

### Git Installation

- [ ] Memeriksa versi Git.
- [ ] Memeriksa lokasi binary Git.
- [ ] Menginstal Git jika belum tersedia.

### Git Configuration

- [ ] Mengatur Git username.
- [ ] Mengatur Git email.
- [ ] Memeriksa Global Configuration.
- [ ] Mengatur Local Configuration.
- [ ] Memeriksa konfigurasi repository.

### Git Repository

- [ ] Membuat project directory.
- [ ] Menginisialisasi repository.
- [ ] Memeriksa direktori `.git`.
- [ ] Memeriksa file `.git/config`.
- [ ] Memahami struktur internal repository.

### File Management

- [ ] Membuat `file1`.
- [ ] Membuat `file2`.
- [ ] Memeriksa isi file.
- [ ] Memeriksa repository status.
- [ ] Memahami konsep untracked files.

### Troubleshooting

- [ ] Melakukan negative test.
- [ ] Memahami error Local Configuration.
- [ ] Memverifikasi kembali repository.

### Documentation

- [ ] Mengambil screenshot setiap tahap penting.
- [ ] Menyimpan hasil output terminal.
- [ ] Menyiapkan dokumentasi untuk GitHub.

---

# 13. Lab Completion Summary

**Lab:** Git Basic Operations

**Status:** In Progress

**Tasks:** 11

**Main Skills Practiced:**

- Git Installation.
- Git Configuration.
- Global and Local Configuration.
- Git Initialization.
- Repository Inspection.
- File Creation.
- Git Status.
- Basic Troubleshooting.

**Next Lesson:**

Git Staging and Committing Changes.

---

# 14. Source Notes

- **[Dokumentasi]** Menjadi sumber utama untuk konsep Git, Local Repository, Remote Repository, Git Push, Git Pull, instalasi, konfigurasi, dan inisialisasi repository.
- **[Transcript]** Digunakan untuk memperjelas penggunaan Git Configuration, direktori `.git`, dan pembuatan file.
- **[Tambahan]** Negative test, verification, screenshot guide, troubleshooting, dan production relevance ditambahkan sebagai latihan praktik.
- **Catatan:** Lab ini berfokus pada Git Basic Operations. Proses staging dan committing akan dibahas lebih lanjut pada lesson berikutnya.