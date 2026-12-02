
# Initialize a Git Repository

> **Level:** Pemula  
> **Kategori:** Git / Version Control  
> **Tanggal:** 2 Desember 2026  
> **Sumber:** [KodeKloud — Git for Beginners: Initialize a Git Repository](https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/ded2276b-64a8-4a63-b52c-3f4bf363d8b6)

## TL;DR

- `git init` digunakan untuk menginisialisasi Local Git Repository pada direktori project.
- Git membuat direktori tersembunyi bernama `.git` untuk menyimpan metadata dan database repository.
- `git status` digunakan untuk melihat kondisi file dalam repository.
- File baru yang belum dimasukkan ke Git disebut **Untracked Files**.
- `git add` memasukkan perubahan ke Staging Area, sedangkan `git commit` menyimpan snapshot perubahan ke repository.

## Prasyarat

Sebelum mempelajari materi ini, pahami beberapa konsep berikut.

| Konsep | Penjelasan |
|---|---|
| Terminal | Interface untuk menjalankan command pada sistem operasi |
| Directory | Folder tempat file dan project disimpan |
| Git | Distributed Version Control System |
| Local Repository | Repository Git yang berada di komputer lokal |
| Working Directory | Direktori project tempat developer membuat dan mengubah file |

### 1. Pastikan Git sudah terinstal

Periksa versi Git:

```bash
git --version
```

Contoh output:

```text
git version 2.x.x
```

Jika command tidak ditemukan, Git belum terinstal atau belum tersedia pada PATH.

### 2. Konfigurasi identitas Git

Jika belum pernah mengatur identitas:

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@example.com"
```

Identitas ini digunakan sebagai informasi author ketika membuat commit.

## Konsep Inti

### 1. Apa Itu Git Repository?

Git Repository adalah tempat Git menyimpan informasi mengenai project dan riwayat perubahannya.

Ketika sebuah direktori diinisialisasi menggunakan Git, direktori tersebut menjadi repository yang dapat digunakan untuk melacak perubahan file.

Contoh struktur sebelum menggunakan Git:

```text
myproject/
└── story1.txt
```

Setelah menjalankan `git init`:

```text
myproject/
├── .git/
└── story1.txt
```

Direktori `.git` menyimpan informasi internal yang dibutuhkan Git untuk mengelola repository.

### 2. Apa Itu git init?

`git init` merupakan command untuk menginisialisasi repository Git baru.

Sintaks:

```bash
git init
```

Ketika command dijalankan, Git membuat direktori `.git` di dalam direktori project.

Contoh output:

```text
Initialized empty Git repository in /path/to/myproject/.git/
```

Artinya:

- Repository Git berhasil dibuat.
- Repository masih kosong.
- Belum ada commit yang disimpan.

> [!IMPORTANT]
> `git init` tidak otomatis memasukkan semua file ke dalam commit. Git baru menyiapkan repository agar perubahan dapat dikelola.

### 3. Apa Itu Direktori .git?

`.git` merupakan direktori tersembunyi yang menyimpan data internal Git.

Contoh struktur sederhana:

```text
myproject/
├── .git/
│   ├── HEAD
│   ├── config
│   ├── objects/
│   ├── refs/
│   └── index
│
└── story1.txt
```

Fungsi beberapa komponen:

| Komponen | Fungsi |
|---|---|
| `HEAD` | Menunjukkan referensi posisi repository saat ini |
| `config` | Menyimpan konfigurasi repository |
| `objects/` | Menyimpan objek Git seperti blob, tree, dan commit |
| `refs/` | Menyimpan referensi seperti branch dan tag |
| `index` | Menyimpan informasi Staging Area |

> [!NOTE]
> Struktur di atas merupakan gambaran sederhana. Isi direktori `.git` dapat berbeda tergantung kondisi repository dan versi Git.

Untuk melihat direktori tersembunyi di Linux atau macOS:

```bash
ls -a
```

Contoh output:

```text
.  ..  .git
```

Pada Windows PowerShell:

```powershell
Get-ChildItem -Force
```

### 4. Apa Itu Untracked Files?

Untracked Files adalah file yang berada di dalam Working Directory tetapi belum dimasukkan ke dalam tracking Git.

Contoh:

```bash
touch story1.txt
```

Isi file:

```bash
echo "This is a beautiful story" > story1.txt
```

Periksa status:

```bash
git status
```

Contoh output:

```text
On branch master

No commits yet

Untracked files:
  story1.txt

nothing added to commit but untracked files present
```

Artinya:

- Repository sudah diinisialisasi.
- Belum ada commit.
- File `story1.txt` terdeteksi sebagai file baru.
- File belum dimasukkan ke Staging Area.

> [!NOTE]
> Nama branch default tidak selalu `master`. Pada konfigurasi Git modern, branch awal sering bernama `main`. Nama branch ditentukan oleh konfigurasi Git ketika repository dibuat.

### 5. Apa Itu Staging Area?

Staging Area adalah tempat untuk mempersiapkan perubahan yang akan dimasukkan ke commit berikutnya.

Untuk memasukkan file ke Staging Area:

```bash
git add story1.txt
```

Setelah itu, periksa status:

```bash
git status
```

Contoh output:

```text
Changes to be committed:
  new file: story1.txt
```

Artinya, file sudah berada di Staging Area dan siap dimasukkan ke commit.

**Analogi sederhana:**

Bayangkan kamu sedang mengirim paket.

- Working Directory: tempat kamu menyiapkan barang.
- Staging Area: tempat barang yang sudah dipilih dan siap dikirim.
- Commit: proses menyimpan paket sebagai satu catatan pengiriman.

Git memberikan kesempatan kepada developer untuk memilih perubahan mana yang akan disimpan dalam satu commit.

### 6. Apa Itu Commit?

Commit merupakan snapshot perubahan yang disimpan ke dalam repository Git.

Setelah file dimasukkan ke Staging Area, developer dapat membuat commit:

```bash
git commit -m "Added first story"
```

Penjelasan command:

| Bagian | Fungsi |
|---|---|
| `git` | Menjalankan Git |
| `commit` | Menyimpan snapshot perubahan |
| `-m` | Menentukan commit message |
| `"Added first story"` | Pesan yang menjelaskan perubahan |

Contoh output:

```text
[master (root-commit) abc1234] Added first story
 1 file changed, 1 insertion(+)
 create mode 100644 story1.txt
```

Output tersebut hanya contoh. Hash commit dan detailnya akan berbeda pada repository sebenarnya.

Commit pertama disebut root commit karena belum memiliki commit sebelumnya.

### 7. Commit Message

Commit message menjelaskan perubahan yang disimpan dalam sebuah commit.

Contoh commit message yang baik:

```text
Add initial story file
Fix navigation typo
Update application configuration
Add database connection settings
```

Contoh commit message yang kurang jelas:

```text
update
fix
changes
test
```

Commit message yang jelas membantu developer dan anggota tim memahami riwayat perubahan.

### 8. Hubungan Working Directory, Staging Area, dan Commit

Tiga konsep ini merupakan fondasi workflow Git.

| Area | Fungsi |
|---|---|
| Working Directory | Tempat membuat dan mengubah file |
| Staging Area | Tempat memilih perubahan yang akan di-commit |
| Repository / Commit History | Tempat menyimpan snapshot perubahan |

Alur dasarnya:

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
```

Perlu dipahami bahwa commit menyimpan snapshot repository, bukan sekadar memindahkan file secara fisik ke folder lain.

## Diagram

### 1. Proses Inisialisasi Repository

```mermaid
flowchart TD
    A["Project Directory"] --> B["Run git init"]
    B --> C["Git creates .git directory"]
    C --> D["Local Git Repository Initialized"]
    D --> E["Create or Modify Files"]
    E --> F["Git status"]
```

Cara membaca:

1. Developer memiliki direktori project.
2. `git init` dijalankan.
3. Git membuat direktori `.git`.
4. Repository siap digunakan.
5. Developer mulai membuat atau mengubah file.
6. `git status` digunakan untuk memeriksa kondisi repository.

### 2. Git Basic Workflow

```mermaid
flowchart TD
    A["Working Directory"] -->|"git add"| B["Staging Area"]
    B -->|"git commit"| C["Local Repository"]
    A -->|"git status"| D["Check File Status"]
    B -->|"git status"| D
    C -->|"git log"| E["Commit History"]
```

Cara membaca:

- Perubahan dimulai dari Working Directory.
- `git add` memilih perubahan yang akan disimpan.
- `git commit` membuat snapshot ke Local Repository.
- `git status` memeriksa kondisi file.
- `git log` menampilkan riwayat commit.

## Cara Kerja / Alur

Berikut urutan dasar ketika membuat Git Repository baru.

### Step 1 — Masuk ke direktori project

```bash
cd myproject
```

### Step 2 — Inisialisasi repository

```bash
git init
```

Git membuat direktori `.git`.

### Step 3 — Periksa direktori tersembunyi

```bash
ls -a
```

Pastikan `.git` terlihat.

### Step 4 — Buat file project

```bash
touch story1.txt
echo "This is a beautiful story" > story1.txt
```

### Step 5 — Periksa status repository

```bash
git status
```

File baru akan terlihat sebagai Untracked Files.

### Step 6 — Masukkan file ke Staging Area

```bash
git add story1.txt
```

### Step 7 — Periksa status kembali

```bash
git status
```

File akan muncul pada bagian `Changes to be committed`.

### Step 8 — Buat commit

```bash
git commit -m "Added first story"
```

### Step 9 — Periksa hasil commit

```bash
git status
git log --oneline
```

Jika semua perubahan sudah disimpan, Working Directory seharusnya bersih.

## Cheat Sheet Command

### Inisialisasi Repository

```bash
# Memeriksa versi Git
git --version

# Membuat direktori project
mkdir myproject

# Masuk ke direktori project
cd myproject

# Menginisialisasi Git Repository
git init

# Melihat file termasuk direktori tersembunyi
ls -a
```

### Membuat File

```bash
# Membuat file kosong
touch story1.txt

# Menulis isi file
echo "This is a beautiful story" > story1.txt

# Membaca isi file
cat story1.txt
```

### Memeriksa Status

```bash
# Melihat kondisi repository
git status

# Melihat branch aktif
git branch --show-current

# Melihat konfigurasi Git
git config --list
```

### Staging dan Commit

```bash
# Menambahkan satu file ke Staging Area
git add story1.txt

# Menambahkan seluruh perubahan yang relevan di direktori saat ini
git add .

# Menyimpan perubahan ke Local Repository
git commit -m "Added first story"
```

### Melihat Commit History

```bash
# Melihat commit history lengkap
git log

# Melihat commit history secara ringkas
git log --oneline

# Melihat detail commit terakhir
git show
```

> [!WARNING]
> `git add .` memasukkan semua perubahan yang terdeteksi di direktori saat ini dan subdirektorinya. Periksa `git status` terlebih dahulu agar file yang tidak seharusnya di-commit tidak ikut masuk.

## Hands-on Lab

### Tujuan

Membuat Local Git Repository dari awal, memahami status Untracked dan Staged, lalu menyimpan commit pertama.

### Skenario

Saya adalah Junior DevOps Engineer yang sedang membuat repository dokumentasi untuk project internal perusahaan.

Saya perlu membuat file `story1.txt`, memasukkannya ke Git, dan menyimpan versi pertamanya sebagai commit.

### Langkah 1 — Buat project

```bash
mkdir git-initialization-lab
cd git-initialization-lab
```

### Langkah 2 — Inisialisasi Git

```bash
git init
```

Contoh output:

```text
Initialized empty Git repository in .../git-initialization-lab/.git/
```

### Langkah 3 — Periksa direktori

```bash
ls -a
```

Contoh output:

```text
.  ..  .git
```

### Langkah 4 — Buat file

```bash
touch story1.txt
echo "This is a beautiful story" > story1.txt
```

### Langkah 5 — Periksa status

```bash
git status
```

Contoh output:

```text
Untracked files:
  story1.txt
```

### Langkah 6 — Masukkan file ke Staging Area

```bash
git add story1.txt
```

Periksa kembali:

```bash
git status
```

Contoh output:

```text
Changes to be committed:
  new file: story1.txt
```

### Langkah 7 — Buat commit pertama

```bash
git commit -m "Added first story"
```

### Langkah 8 — Verifikasi

```bash
git status
git log --oneline
```

Contoh output status:

```text
nothing to commit, working tree clean
```

Contoh output history:

```text
<commit-hash> Added first story
```

### Checklist

- [ ] Git berhasil diinisialisasi.
- [ ] Direktori `.git` berhasil dibuat.
- [ ] File `story1.txt` berhasil dibuat.
- [ ] File terdeteksi sebagai Untracked.
- [ ] File berhasil dimasukkan ke Staging Area.
- [ ] Commit pertama berhasil dibuat.
- [ ] Repository menunjukkan working tree clean.

## Penerapan di Production

Inisialisasi Git merupakan langkah awal dalam pengelolaan source code dan konfigurasi infrastruktur.

### 1. Application Development

Developer menginisialisasi Git pada project aplikasi agar perubahan source code dapat dilacak.

Contoh struktur:

```text
company-web-app/
├── .git/
├── src/
├── tests/
├── Dockerfile
├── README.md
└── package.json
```

### 2. Infrastructure as Code

Cloud Engineer menggunakan Git untuk mengelola file Terraform.

Contoh:

```text
terraform-infrastructure/
├── .git/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars.example
```

Perubahan konfigurasi infrastructure dapat ditelusuri melalui commit history.

### 3. Kubernetes Configuration

DevOps Engineer dapat menggunakan Git untuk mengelola Kubernetes manifests.

Contoh:

```text
kubernetes-manifests/
├── .git/
├── deployment.yaml
├── service.yaml
└── configmap.yaml
```

### 4. CI/CD Pipeline

Git Repository dapat menjadi sumber perubahan untuk pipeline otomatis.

```mermaid
flowchart TD
    A["Developer Creates Project"] --> B["git init"]
    B --> C["Track Source Code"]
    C --> D["Stage and Commit"]
    D --> E["Remote Repository"]
    E --> F["CI/CD Pipeline"]
    F --> G["Build and Test"]
    G --> H["Deployment"]
```

### Best Practice di Industri

1. Inisialisasi Git pada direktori project yang benar.
2. Jangan menghapus atau mengubah isi `.git` secara manual.
3. Gunakan `.gitignore` untuk mengecualikan file yang tidak perlu dilacak.
4. Jangan commit password, private key, token, atau secret.
5. Gunakan commit message yang deskriptif.
6. Periksa `git status` sebelum melakukan commit.
7. Simpan repository pada remote hosting seperti GitHub atau GitLab jika memerlukan kolaborasi dan backup.

> [!IMPORTANT]
> Pada production, engineer tidak hanya melakukan `git init`. Repository biasanya memiliki struktur, `.gitignore`, branch strategy, code review, akses kontrol, dan integrasi CI/CD yang disesuaikan dengan kebutuhan tim.

## Perbandingan dengan Alternatif

| Pendekatan | Kelebihan | Kekurangan | Cocok untuk |
|---|---|---|---|
| Manual File Backup | Sederhana dan tidak membutuhkan Git | Sulit melacak perubahan dan riwayat | Dokumen sederhana |
| Git Local Repository | Melacak perubahan dan menyimpan commit history secara lokal | Belum otomatis dibagikan ke tim | Development lokal |
| Git Remote Repository | Mendukung kolaborasi dan penyimpanan repository bersama | Memerlukan konfigurasi akses dan remote | Tim engineering |
| Centralized VCS | Pengelolaan repository terpusat | Lebih bergantung pada server pusat | Workflow terpusat |

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `git: command not found` | Git belum terinstal atau PATH belum benar | Instal Git dan buka ulang terminal |
| `fatal: not a git repository` | Command dijalankan di luar repository | Masuk ke direktori yang memiliki `.git` |
| `.git` tidak terlihat | Direktori tersembunyi tidak ditampilkan | Gunakan `ls -a` atau `Get-ChildItem -Force` |
| File muncul sebagai Untracked | File belum dimasukkan ke Staging Area | Jalankan `git add nama-file` |
| `Author identity unknown` | Identitas Git belum dikonfigurasi | Atur `user.name` dan `user.email` |
| `nothing to commit` | Tidak ada perubahan baru untuk di-commit | Periksa `git status` |
| `empty commit` atau tidak ada perubahan staged | Belum ada perubahan yang dimasukkan ke Staging Area | Jalankan `git add` sebelum commit |
| Commit berhasil tetapi file lain tidak ikut | File tersebut belum di-stage | Periksa `git status`, lalu tambahkan file yang diperlukan |

### Command Diagnostik

```bash
# Memastikan direktori saat ini
pwd

# Memeriksa apakah direktori .git tersedia
ls -a

# Memeriksa status repository
git status

# Memeriksa konfigurasi identitas
git config user.name
git config user.email

# Memeriksa commit history
git log --oneline
```

## Glossary

| Istilah | Arti Singkat |
|---|---|
| Git | Distributed Version Control System |
| Repository | Tempat Git menyimpan data dan riwayat project |
| `git init` | Command untuk menginisialisasi repository |
| `.git` | Direktori internal yang menyimpan data Git |
| Working Directory | Tempat developer membuat dan mengubah file |
| Untracked File | File yang belum dimasukkan ke tracking Git |
| Staging Area | Area untuk menyiapkan perubahan sebelum commit |
| `git add` | Memasukkan perubahan ke Staging Area |
| Commit | Snapshot perubahan yang disimpan dalam repository |
| `git commit` | Command untuk membuat commit |
| Commit Message | Pesan yang menjelaskan perubahan |
| Commit History | Riwayat commit dalam repository |
| `git status` | Command untuk melihat kondisi repository |
| `git log` | Command untuk melihat riwayat commit |
| Branch | Jalur pengembangan terpisah dalam repository |
| `.gitignore` | File yang menentukan file atau direktori yang diabaikan Git |

## Yang Saya Pelajari

- Saya memahami bahwa `git init` digunakan untuk menginisialisasi repository lokal dan membuat direktori `.git`.
- Saya memahami bahwa file baru tidak otomatis masuk ke dalam commit meskipun sudah berada di direktori repository.
- Saya memahami perbedaan Untracked Files dan file yang sudah berada di Staging Area.
- Saya memahami bahwa `git add` dan `git commit` memiliki fungsi berbeda dalam workflow Git.
- Saya memahami pentingnya commit message yang jelas untuk membantu penelusuran perubahan project.

## Checklist

### Repository Initialization

- [ ] Memahami fungsi `git init`.
- [ ] Berhasil membuat Local Git Repository.
- [ ] Memahami fungsi direktori `.git`.
- [ ] Memahami cara melihat direktori tersembunyi.

### File Tracking

- [ ] Memahami Working Directory.
- [ ] Memahami Untracked Files.
- [ ] Memahami fungsi `git status`.
- [ ] Memahami fungsi Staging Area.
- [ ] Berhasil menggunakan `git add`.

### Commit

- [ ] Memahami fungsi commit.
- [ ] Berhasil membuat commit pertama.
- [ ] Memahami fungsi commit message.
- [ ] Berhasil melihat commit history.
- [ ] Memahami perbedaan `git add` dan `git commit`.

## Referensi

### Materi Utama

1. KodeKloud — Git for Beginners: Initialize a Git Repository  
   https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/ded2276b-64a8-4a63-b52c-3f4bf363d8b6

### Dokumentasi Resmi

2. Git Documentation — git init  
   https://git-scm.com/docs/git-init

3. Git Documentation — git status  
   https://git-scm.com/docs/git-status

4. Git Documentation — git add  
   https://git-scm.com/docs/git-add

5. Git Documentation — git commit  
   https://git-scm.com/docs/git-commit

6. Git Documentation — Git Internals  
   https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain
