
# Git Introduction

> **Level:** Pemula  
> **Kategori:** Version Control / DevOps Fundamentals  
> **Tanggal:** 30 November 2026  
> **Sumber:** [KodeKloud — Git for Beginners: Git Introduction](https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/14f370af-d43e-4ca0-ba61-50420385f92f)

## TL;DR

- Git adalah **Distributed Version Control System (DVCS)** yang digunakan untuk melacak, menyimpan, dan mengelola perubahan pada source code.
- Version Control memungkinkan developer melihat riwayat perubahan dan kembali ke versi sebelumnya.
- Git menyimpan informasi perubahan melalui commit history, termasuk author, waktu, dan perubahan yang dilakukan.
- Distributed berarti setiap developer memiliki salinan repository beserta riwayatnya secara lokal.
- Git membantu developer memperbaiki bug pada production tanpa harus kehilangan pekerjaan development yang belum selesai.

## Prasyarat

Sebelum mempelajari Git Introduction, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Source Code | Kumpulan instruksi yang digunakan untuk membangun aplikasi |
| Software Development | Proses membangun, menguji, dan memelihara aplikasi |
| Repository | Tempat Git menyimpan data dan riwayat perubahan project |
| Local Environment | Lingkungan kerja developer pada komputer sendiri |
| Production | Environment tempat aplikasi digunakan oleh pengguna sebenarnya |

### Konsep dasar yang perlu dipahami

**1. Source Code**

Source code merupakan file yang digunakan untuk membangun aplikasi, misalnya:

- HTML
- CSS
- JavaScript
- Python
- Java
- YAML
- Dockerfile

**2. Production Environment**

Production merupakan environment tempat aplikasi sudah digunakan oleh pengguna.

Contohnya, website perusahaan yang dapat diakses melalui domain publik.

**3. Development Environment**

Development merupakan environment tempat developer mengembangkan fitur, memperbaiki bug, dan melakukan pengujian sebelum perubahan dirilis.

> [!NOTE]
> Perbedaan Development dan Production penting karena perubahan yang sedang dikembangkan belum tentu aman untuk langsung dirilis kepada pengguna.

## Konsep Inti

### 1. Apa Itu Git?

Git adalah open-source Distributed Version Control System yang digunakan untuk melacak perubahan pada file dan mengelola berbagai versi project.

Git membantu developer mengetahui:

- Perubahan apa yang dilakukan.
- Siapa yang melakukan perubahan.
- Kapan perubahan dilakukan.
- Bagaimana kondisi project pada versi sebelumnya.
- Bagaimana kembali ke kondisi sebelumnya jika terjadi masalah.

**Analogi sederhana:**

Bayangkan kamu sedang mengerjakan dokumen penting.

Setiap kali menyelesaikan bagian pekerjaan, kamu menyimpan versi dokumen tersebut:

- Versi 1: Dokumen awal.
- Versi 2: Menambahkan informasi.
- Versi 3: Memperbaiki kesalahan.
- Versi 4: Menyelesaikan dokumen.

Jika versi terbaru mengalami kesalahan, kamu dapat melihat atau mengambil kembali versi sebelumnya.

Git bekerja dengan konsep serupa, tetapi dirancang khusus untuk mengelola perubahan project dan source code.

### 2. Version Control System (VCS)

Version Control System adalah sistem yang digunakan untuk mencatat dan mengelola perubahan pada file dari waktu ke waktu.

Masalah yang diselesaikan oleh Version Control:

- Kehilangan perubahan source code.
- Kesulitan mengetahui perubahan sebelumnya.
- Tidak mengetahui siapa yang mengubah suatu file.
- Kesulitan mengembalikan aplikasi ke versi sebelumnya.
- Konflik ketika beberapa developer bekerja pada project yang sama.

Contoh sederhana tanpa Version Control:

```text
website-final/
website-final-revisi/
website-final-revisi-fix/
website-final-benar/
website-final-benar-terbaru/
```

Cara tersebut tidak efisien karena developer harus mengelola banyak salinan file secara manual.

Dengan Git, perubahan dapat dikelola melalui satu repository dan commit history.

### 3. Distributed Version Control System (DVCS)

Git termasuk Distributed Version Control System.

Artinya, setiap developer memiliki salinan repository secara lokal, termasuk riwayat perubahan project.

Contoh:

```text
Developer A
    |
    +-- Local Repository
    |
    +-- Project History

Developer B
    |
    +-- Local Repository
    |
    +-- Project History

        |
        v

Remote Repository
```

Setiap developer dapat bekerja secara lokal tanpa harus terus-menerus terhubung ke server remote.

Perubahan kemudian dapat dibagikan melalui Remote Repository.

**Mengapa disebut Distributed?**

Karena repository tidak hanya bergantung pada satu salinan pusat. Setiap developer memiliki salinan repository lengkap yang dapat digunakan untuk bekerja dan melihat history.

> [!IMPORTANT]
> Git tetap dapat digunakan tanpa Remote Repository. Remote Repository biasanya digunakan untuk kolaborasi dan berbagi perubahan, bukan sebagai syarat agar Git dapat bekerja.

### 4. Git sebagai Content Tracker

Git juga berfungsi sebagai content tracker.

Git mencatat perubahan pada file sehingga developer dapat melihat bagaimana sebuah project berkembang.

Contoh perubahan website:

| Versi | Perubahan |
|---|---|
| Version 1 | Website awal |
| Version 2 | Mengganti background |
| Version 3 | Menambahkan subtitle |
| Version 4 | Memperbaiki typo navigation |
| Version 5 | Menambahkan fitur baru |

Setiap perubahan yang disimpan melalui commit dapat menjadi bagian dari riwayat repository.

### 5. Commit History

Commit History merupakan catatan commit yang pernah dibuat dalam repository.

Informasi yang dapat ditemukan pada commit antara lain:

- Commit ID atau hash.
- Author.
- Tanggal dan waktu.
- Commit message.
- Snapshot perubahan yang disimpan.

Contoh:

```text
a12bc34 Fix navigation typo
b23cd45 Update landing page subtitle
c34de56 Change website background
d45ef67 Initial website version
```

Hash di atas hanya contoh format, bukan hash dari repository sebenarnya.

Dengan commit history, developer dapat menelusuri kapan perubahan diperkenalkan dan menginvestigasi penyebab masalah.

### 6. Mengelola Beberapa Versi Project

Salah satu manfaat utama Git adalah memungkinkan developer mengelola beberapa versi project.

Contoh kasus pada materi:

Developer sudah memiliki website yang berjalan di production.

Kemudian developer mengerjakan:

- Mengubah background image.
- Menambahkan subtitle baru.

Namun, perubahan tersebut belum siap dirilis.

Tiba-tiba ditemukan typo pada tombol About di navigation bar.

Developer harus memperbaiki typo pada versi production tanpa membawa perubahan background dan subtitle yang belum selesai.

Git memungkinkan developer berpindah ke versi sebelumnya dan bekerja menggunakan branch yang sesuai.

> [!NOTE]
> Materi ini menjelaskan kemampuan mengakses versi sebelumnya dan menyebutkan branches sebagai konsep yang akan dibahas lebih lanjut. Implementasi branch secara teknis belum dibahas secara lengkap di materi ini.

## Diagram

### 1. Git sebagai Distributed Version Control System

```mermaid
flowchart TD
    R["Remote Repository"]

    R <--> A["Developer A"]
    R <--> B["Developer B"]
    R <--> C["Developer C"]

    A --> A1["Local Repository"]
    B --> B1["Local Repository"]
    C --> C1["Local Repository"]

    A1 --> A2["Project History"]
    B1 --> B2["Project History"]
    C1 --> C2["Project History"]
```

**Cara membaca diagram:**

1. Remote Repository menjadi tempat berbagi perubahan.
2. Developer A, B, dan C memiliki Local Repository masing-masing.
3. Setiap developer mempunyai salinan repository dan history.
4. Perubahan dapat dibagikan melalui Remote Repository.

### 2. Skenario Production dan Development

```mermaid
flowchart TD
    A["Website Production Version"]
    B["Local Development Version"]

    A --> C["Website Stable"]
    B --> D["Draft Changes"]

    D --> E["Change Background"]
    D --> F["Add Subtitle"]

    C --> G["Bug Found: BAbout"]
    G --> H["Fix Navigation Typo"]

    H --> I["Updated Production"]
    I --> J["Continue Development"]
```

Diagram menggambarkan bahwa developer dapat memperbaiki masalah pada versi stabil tanpa harus membuang pekerjaan development.

### 3. Peran Git dalam Version Control

```mermaid
flowchart LR
    A["Project Files"] --> B["Git Tracking"]
    B --> C["Changes"]
    C --> D["Commit History"]
    D --> E["Version Comparison"]
    E --> F["Restore Previous State"]
```

Git menyimpan riwayat perubahan sehingga developer dapat membandingkan dan mengakses kondisi project sebelumnya.

## Cara Kerja / Alur

Berikut alur konseptual Git berdasarkan skenario website pada materi.

### Step 1 — Membuat Website

Developer membuat website dan menyimpan source code pada komputer lokal.

### Step 2 — Deploy Website

Website yang sudah siap dirilis ditempatkan di Production Environment.

Pengguna dapat mengakses website melalui domain publik.

### Step 3 — Mengembangkan Perubahan Baru

Developer membuat perubahan pada versi lokal:

- Mengganti background.
- Menambahkan subtitle.

Namun, perubahan tersebut masih berupa draft dan belum siap masuk production.

### Step 4 — Menemukan Bug

Ditemukan kesalahan penulisan pada navigation bar:

```text
BAbout
```

Seharusnya:

```text
About
```

### Step 5 — Mengakses Versi Sebelumnya

Developer menggunakan kemampuan version control Git untuk kembali bekerja dengan versi website saat terakhir kali dirilis.

Tujuannya adalah memperbaiki typo tanpa membawa perubahan draft.

### Step 6 — Memperbaiki Bug

Developer memperbaiki typo pada versi yang sesuai dengan production.

Perbaikan kemudian disimpan sebagai perubahan tersendiri.

### Step 7 — Kembali Melanjutkan Development

Setelah hotfix selesai dan dirilis, developer dapat kembali melanjutkan perubahan background dan subtitle.

> [!IMPORTANT]
> Ini adalah alur konseptual yang dijelaskan dalam materi. Detail command, branch management, deployment, dan strategi hotfix akan dipelajari pada materi berikutnya.

## Cheat Sheet Command

Bagian ini merupakan tambahan untuk memperkenalkan command Git yang berkaitan dengan konsep pada materi. Sintaks command tidak dijelaskan secara rinci dalam dokumentasi dan transcript yang diberikan.

### 1. Memeriksa Git

```bash
# Memeriksa versi Git
git --version

# Memeriksa konfigurasi Git
git config --global --list
```

### 2. Membuat Repository

```bash
# Menginisialisasi repository baru
git init

# Melihat status repository
git status
```

### 3. Menyimpan Perubahan

```bash
# Memasukkan perubahan ke Staging Area
git add .

# Menyimpan perubahan sebagai commit
git commit -m "Initial commit"
```

### 4. Melihat Riwayat

```bash
# Melihat commit history lengkap
git log

# Melihat commit history secara ringkas
git log --oneline

# Melihat perubahan pada commit terakhir
git show
```

### 5. Mengelola Versi

```bash
# Melihat daftar branch
git branch

# Berpindah branch
git switch main

# Membuat branch baru sekaligus berpindah
git switch -c feature/new-feature

# Membandingkan perubahan
git diff
```

### 6. Mengelola Remote Repository

```bash
# Melihat remote repository
git remote -v

# Mengambil perubahan remote dan mengintegrasikannya
git pull

# Mengirim commit lokal ke remote
git push
```

> [!WARNING]
> `git switch`, `git add`, `git commit`, `git push`, dan `git pull` diperkenalkan sebagai tambahan praktis. Pastikan memahami kondisi repository dan branch sebelum menjalankan command yang mengubah riwayat atau isi project.

## Hands-on Lab

### Tujuan

Memahami cara Git menyimpan perubahan dan melihat riwayat project melalui repository lokal.

### Langkah 1 — Membuat Repository

```bash
mkdir git-introduction
cd git-introduction

git init
```

### Langkah 2 — Membuat File

Buat file `index.html`:

```html
<html>
  <body>
    <h1>My Website!</h1>
  </body>
</html>
```

### Langkah 3 — Simpan Versi Pertama

```bash
git add index.html

git commit -m "Initial website version"
```

### Langkah 4 — Mengubah Website

Ubah bagian heading:

```html
<h1>Welcome to My Website!</h1>
```

### Langkah 5 — Simpan Versi Kedua

```bash
git add index.html

git commit -m "Update website heading"
```

### Langkah 6 — Periksa Riwayat

```bash
git log --oneline
```

Contoh expected output:

```text
<hash-2> Update website heading
<hash-1> Initial website version
```

Hash commit aktual akan berbeda.

### Langkah 7 — Periksa Perubahan

```bash
git show
```

Perintah tersebut menampilkan detail commit terakhir.

### Verifikasi

- [ ] Repository berhasil dibuat.
- [ ] File website berhasil dibuat.
- [ ] Commit pertama berhasil dibuat.
- [ ] Perubahan kedua berhasil disimpan.
- [ ] Git menampilkan dua commit dalam history.

## Penerapan di Production

Git merupakan salah satu fondasi utama dalam Software Development Lifecycle dan DevOps workflow.

### 1. Source Code Management

Developer menggunakan Git untuk mengelola source code aplikasi.

Contoh:

- Backend application.
- Frontend application.
- Infrastructure as Code.
- Kubernetes manifest.
- Terraform configuration.
- Ansible playbook.
- Dockerfile.

### 2. Bug Fixing

Ketika aplikasi production mengalami masalah, engineer dapat memeriksa commit history untuk mencari perubahan yang berkaitan dengan masalah tersebut.

Contoh:

Sebuah deployment menyebabkan API tidak dapat diakses.

Engineer dapat menelusuri commit terbaru untuk mengetahui perubahan konfigurasi atau source code yang berpotensi menyebabkan masalah.

### 3. Team Collaboration

Dalam tim engineering, beberapa developer dapat mengerjakan project yang sama.

Setiap developer memiliki Local Repository masing-masing dan dapat membagikan perubahan melalui Remote Repository.

### 4. CI/CD Integration

Git juga menjadi sumber perubahan untuk CI/CD pipeline.

Contoh arsitektur:

```mermaid
flowchart TD
    A["Developer"] --> B["Git Repository"]
    B --> C["CI Pipeline"]
    C --> D["Build"]
    D --> E["Automated Testing"]
    E --> F["Security Scanning"]
    F --> G["Deployment"]
    G --> H["Production Environment"]
```

Ketika perubahan masuk ke repository, pipeline dapat menjalankan proses build, testing, security scanning, dan deployment sesuai konfigurasi.

### 5. Peran Git Berdasarkan Posisi Pekerjaan

| Role | Penggunaan Git |
|---|---|
| Software Developer | Mengelola source code dan commit |
| DevOps Engineer | Mengintegrasikan Git dengan CI/CD |
| Cloud Engineer | Mengelola Infrastructure as Code |
| SRE | Menelusuri perubahan konfigurasi dan aplikasi |
| Platform Engineer | Mengelola konfigurasi platform dan deployment |

### Best Practice di Industri

1. Gunakan commit message yang menjelaskan perubahan.
2. Simpan perubahan secara berkala.
3. Jangan menggabungkan perubahan yang belum diuji langsung ke production.
4. Pisahkan pekerjaan development dan perbaikan production.
5. Gunakan commit history ketika melakukan troubleshooting.
6. Simpan source code dan konfigurasi penting dalam repository yang terkelola.
7. Integrasikan Git dengan CI/CD untuk otomatisasi proses delivery.

## Perbandingan dengan Alternatif

Berikut perbandingan pendekatan Version Control.

| Pendekatan | Kelebihan | Kekurangan | Cocok untuk |
|---|---|---|---|
| Manual File Backup | Mudah dilakukan | Sulit melacak perubahan dan banyak salinan file | Dokumen sederhana |
| Centralized VCS | Riwayat terpusat dan kontrol server | Ketergantungan lebih besar pada server pusat | Tim dengan workflow terpusat |
| Distributed VCS (Git) | Setiap developer memiliki repository dan history lokal | Membutuhkan pemahaman workflow Git | Software development dan DevOps |

### Git vs Manual Backup

Manual backup mengharuskan developer membuat salinan file secara manual.

Git mengelola perubahan menggunakan commit history sehingga developer dapat menelusuri versi project dengan lebih terstruktur.

### Git vs Centralized Version Control

Dalam Centralized Version Control, repository utama berada di server pusat.

Dalam Distributed Version Control seperti Git, developer memiliki salinan repository lengkap secara lokal.

> [!NOTE]
> Contoh Centralized Version Control System adalah Apache Subversion (SVN). Git menggunakan pendekatan distributed, tetapi tetap dapat bekerja dengan remote server sebagai tempat kolaborasi.

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Tidak mengetahui perubahan sebelumnya | Belum memeriksa commit history | Gunakan `git log` |
| Kesulitan mengidentifikasi perubahan | Tidak membandingkan versi | Gunakan `git diff` |
| Tidak mengetahui siapa yang membuat commit | Belum memeriksa metadata commit | Gunakan `git log` atau `git show` |
| Perubahan draft masuk ke production | Pengelolaan versi atau branch tidak tepat | Pisahkan workflow development dan production |
| Kehilangan perubahan lokal | Perubahan belum diamankan dalam commit atau backup | Periksa status dan gunakan workflow penyimpanan yang aman |
| Sulit mengembalikan kondisi project | Tidak memahami riwayat commit | Periksa history dan pilih strategi pemulihan yang tepat |

## Glossary

| Istilah | Arti Singkat |
|---|---|
| Git | Distributed Version Control System |
| Version Control | Sistem untuk mengelola perubahan file dari waktu ke waktu |
| VCS | Version Control System |
| DVCS | Distributed Version Control System |
| Repository | Tempat penyimpanan data dan riwayat Git |
| Local Repository | Repository yang berada di komputer developer |
| Remote Repository | Repository yang berada di server atau layanan hosting |
| Commit | Snapshot perubahan yang disimpan dalam repository |
| Commit History | Riwayat commit yang pernah dibuat |
| Source Code | Kumpulan instruksi pembentuk aplikasi |
| Production | Environment tempat aplikasi digunakan pengguna |
| Development | Environment untuk mengembangkan dan menguji aplikasi |
| Bug | Kesalahan pada aplikasi atau software |
| Hotfix | Perbaikan cepat untuk masalah yang membutuhkan penanganan segera |
| Branch | Jalur pengembangan terpisah dalam repository |
| Deployment | Proses merilis aplikasi ke environment tujuan |
| Rollback | Mengembalikan deployment atau sistem ke versi sebelumnya |

## Yang Saya Pelajari

- Saya memahami bahwa Git bukan sekadar tempat menyimpan source code, tetapi sistem untuk mengelola perubahan dan versi project.
- Saya memahami bahwa Version Control membantu developer menelusuri perubahan, mengetahui author, dan mengakses riwayat project.
- Saya memahami alasan Git disebut Distributed Version Control System, yaitu setiap developer dapat memiliki salinan repository lengkap secara lokal.
- Saya memahami bahwa perubahan development yang belum siap dirilis harus dipisahkan dari versi production.
- Saya memahami bahwa Git sangat penting dalam workflow DevOps, terutama untuk source code management, troubleshooting, dan integrasi CI/CD.

## Checklist

### Fundamental

- [ ] Memahami pengertian Git.
- [ ] Memahami fungsi Version Control System.
- [ ] Memahami konsep Distributed Version Control.
- [ ] Memahami perbedaan Local Repository dan Remote Repository.
- [ ] Memahami Git sebagai Content Tracker.

### Version Management

- [ ] Memahami fungsi commit history.
- [ ] Memahami bagaimana Git menyimpan perubahan.
- [ ] Memahami konsep pengelolaan beberapa versi project.
- [ ] Memahami skenario production bug fixing.
- [ ] Memahami hubungan development dan production.

### Industry Relevance

- [ ] Memahami penggunaan Git dalam team collaboration.
- [ ] Memahami penggunaan Git dalam troubleshooting.
- [ ] Memahami peran Git dalam CI/CD.
- [ ] Memahami penggunaan Git oleh DevOps Engineer.

## Referensi

### Materi Utama

1. KodeKloud — Git for Beginners: Git Introduction  
   https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/14f370af-d43e-4ca0-ba61-50420385f92f

### Dokumentasi Resmi

2. Git Documentation — About Version Control  
   https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

3. Git Documentation — Getting Started  
   https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

4. Git Documentation — Git Basics  
   https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

5. Git Documentation — Branching  
   https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell
