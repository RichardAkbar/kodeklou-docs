# Theory: Git Basic Operations

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux / Version Control  
> **Level:** Beginner  
> **Topic:** Git Basic Operations  
> **Source:** KodeKloud Documentation & Video Transcript  
> **Status:** Theory

---

## 1. TL;DR

Git merupakan Distributed Version Control System (DVCS) yang digunakan untuk mengelola, melacak, dan menyimpan riwayat perubahan file dalam sebuah project.

Git memungkinkan beberapa developer bekerja pada project yang sama secara bersamaan.

Dua jenis repository utama:

- **Local Repository:** Repository yang berada pada komputer developer.
- **Remote Repository:** Repository yang berada pada server atau platform bersama seperti GitHub.

Command dasar Git:

| Command | Fungsi |
|---|---|
| `git init` | Menginisialisasi repository |
| `git config` | Mengatur konfigurasi Git |
| `git push` | Mengirim perubahan ke remote |
| `git pull` | Mengambil perubahan dari remote |

Git tidak otomatis memasukkan seluruh perubahan file ke dalam riwayat repository. Developer perlu mengelola perubahan menggunakan `git add` dan `git commit`.

---

## 2. Tujuan Pembelajaran

Setelah mempelajari materi ini, saya diharapkan mampu:

1. Memahami konsep dan fungsi Git.
2. Memahami Distributed Version Control System.
3. Memahami Local Repository dan Remote Repository.
4. Memahami fungsi `git push` dan `git pull`.
5. Memeriksa instalasi Git pada Linux.
6. Menginstal Git pada Ubuntu atau Debian.
7. Mengatur Git username dan email.
8. Memahami Global dan Local Git Configuration.
9. Membuat direktori project.
10. Menginisialisasi repository menggunakan `git init`.
11. Memahami struktur direktori `.git`.
12. Memeriksa konfigurasi Git Repository.
13. Membuat file di dalam repository.
14. Memahami bagaimana Git mengelola perubahan file.

---

## 3. Prasyarat

- Memahami dasar penggunaan Linux Terminal.
- Memahami Linux directory dan file.
- Memahami command dasar seperti `mkdir`, `cd`, `ls`, dan `cat`.
- Memiliki akses ke Linux Environment.

### Tools yang Digunakan

| Tools | Fungsi |
|---|---|
| Linux Terminal | Menjalankan command Git |
| Git | Mengelola version control |
| Ubuntu / Debian | Environment praktik |
| GitHub | Contoh platform Remote Repository |

---

## 4. Konsep Inti

### 4.1 What is Git?

[Dokumentasi]

Git merupakan **Distributed Version Control System** yang digunakan untuk mengelola dan melacak perubahan pada file dalam sebuah project.

Git memungkinkan banyak developer bekerja pada project yang sama secara bersamaan.

Contoh kondisi dalam sebuah software development team:

- Developer pertama memperbaiki bug pada beberapa file.
- Developer kedua menambahkan fitur baru.
- Developer ketiga menghapus fitur yang sudah tidak digunakan.
- Developer lainnya memodifikasi file yang sudah ada.

Tanpa version control system, tim akan kesulitan mengetahui seluruh perubahan tersebut.

Git menyediakan cara terstruktur untuk mengelola perubahan dan menyimpan informasi mengenai pekerjaan developer.

### Fungsi Git

Git membantu developer:

- Melacak perubahan file.
- Mengetahui siapa yang melakukan perubahan.
- Menyimpan riwayat perubahan.
- Berkolaborasi dengan developer lain.
- Mengelola source code project.

### 4.2 Git Repository

[Dokumentasi]

Repository merupakan tempat penyimpanan project beserta informasi perubahan yang dikelola oleh Git.

Dalam workflow Git, developer biasanya bekerja menggunakan dua repository.

#### A. Local Repository

Local Repository merupakan repository yang berada pada komputer developer.

Digunakan untuk:

- Menyimpan project secara lokal.
- Mengelola perubahan file.
- Mengerjakan source code.
- Menyimpan riwayat perubahan.

#### B. Remote Repository

Remote Repository merupakan repository yang berada pada server atau platform bersama yang dapat diakses oleh anggota tim.

Contoh platform:

- GitHub.
- GitLab.
- Bitbucket.

Remote Repository digunakan untuk berbagi dan mengintegrasikan perubahan dari beberapa developer.

### Local Repository vs Remote Repository

| Local Repository | Remote Repository |
|---|---|
| Berada di komputer developer | Berada di server atau platform remote |
| Digunakan untuk pekerjaan lokal | Digunakan untuk berbagi perubahan |
| Dikelola pada lingkungan lokal | Dapat diakses anggota tim |
| Menyimpan pekerjaan lokal | Menjadi tempat integrasi perubahan tim |

### 4.3 Git Push

[Dokumentasi]

`git push` digunakan untuk mengirim perubahan dari Local Repository ke Remote Repository.

Contoh alur:

```text
Local Repository
       |
       | git push
       v
Remote Repository
```

Push dilakukan ketika developer ingin membagikan perubahan yang telah dikerjakan ke repository bersama.

Contohnya, developer mengerjakan project secara lokal kemudian mengirim perubahan tersebut ke GitHub.

### 4.4 Git Pull

[Dokumentasi]

`git pull` digunakan untuk mengambil perubahan terbaru dari Remote Repository ke Local Repository.

Contoh alur:

```text
Remote Repository
       |
       | git pull
       v
Local Repository
```

Pull membantu developer mendapatkan pembaruan yang telah dikerjakan oleh anggota tim lainnya.

### Push vs Pull

| Command | Fungsi | Arah |
|---|---|---|
| `git push` | Mengirim perubahan | Local → Remote |
| `git pull` | Mengambil perubahan | Remote → Local |

### 4.5 Git Configuration

[Dokumentasi]

Setelah Git terinstal, langkah penting berikutnya adalah mengatur username dan email.

Informasi tersebut akan digunakan sebagai identitas author pada setiap commit.

Contoh identitas:

```bash
git config --global user.name "Richard Akbar"
git config --global user.email "your-email@example.com"
```

Informasi username dan email bukan informasi login GitHub.

Keduanya merupakan metadata yang membantu anggota tim mengetahui siapa yang membuat perubahan.

### 4.6 Global vs Local Configuration

[Dokumentasi]

Git menyediakan dua jenis konfigurasi identitas.

**1. Global Configuration**

Global configuration menggunakan parameter `--global`.

```bash
git config --global user.name "Richard Akbar"
git config --global user.email "your-email@example.com"
```

Konfigurasi ini berlaku untuk seluruh repository milik user pada mesin tersebut, kecuali jika ditimpa oleh konfigurasi dengan prioritas lebih tinggi.

**2. Local Repository Configuration**

Untuk mengatur identitas khusus pada satu repository, jalankan command tanpa parameter `--global` dari dalam repository.

```bash
git config user.name "Richard Akbar"
git config user.email "your-email@example.com"
```

Konfigurasi ini hanya berlaku untuk repository tersebut.

### Perbedaan Global dan Local

| Global Configuration | Local Configuration |
|---|---|
| Menggunakan `--global` | Tidak menggunakan `--global` |
| Berlaku untuk seluruh repository pengguna | Berlaku hanya pada repository tertentu |
| Disimpan dalam konfigurasi global Git | Disimpan pada konfigurasi repository |

### 4.7 Git Init

[Dokumentasi]

`git init` merupakan command yang digunakan untuk menginisialisasi Git Repository.

Ketika command dijalankan pada sebuah direktori, Git akan membuat direktori tersembunyi bernama `.git`.

Direktori tersebut digunakan untuk menyimpan informasi internal repository.

Contoh:

```bash
mkdir project
cd project/
git init
```

Contoh output:

```text
Initialized empty Git repository in /home/user/project/.git/
```

Setelah proses inisialisasi berhasil, direktori tersebut telah menjadi Git Repository.

### 4.8 Understanding the `.git` Directory

[Transcript]

Direktori `.git` merupakan tempat Git menyimpan informasi internal repository.

Untuk melihat isi direktori:

```bash
ls .git
```

Contoh output:

```text
branches  config  description  HEAD  hooks  info  objects  refs
```

Beberapa komponen penting:

| Component | Fungsi |
|---|---|
| `config` | Menyimpan konfigurasi repository |
| `HEAD` | Menunjukkan referensi posisi kerja saat ini |
| `objects` | Menyimpan objek dan data Git |
| `refs` | Menyimpan referensi seperti branch dan tag |
| `hooks` | Menyimpan script hook Git |
| `description` | Menyimpan deskripsi repository |

Direktori `.git` merupakan bagian penting dari repository dan tidak boleh dihapus sembarangan.

### 4.9 Inspect Git Repository Configuration

[Dokumentasi]

Git menyimpan konfigurasi repository pada file `.git/config`.

Untuk melihat konfigurasi:

```bash
cat .git/config
```

Contoh output:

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

Konfigurasi `[user]` akan terlihat di file tersebut jika identitas ditetapkan secara lokal.

Untuk melihat konfigurasi Git secara keseluruhan:

```bash
git config --list
```

### 4.10 Tracking File Changes

[Dokumentasi]

Setelah repository dibuat, developer dapat mulai membuat file project.

Contoh membuat dua file:

```bash
echo "This is the ORIGINAL line of code in file1" > file1
echo "This is the ORIGINAL line of code in file2" > file2
```

Periksa file:

```bash
ls
```

Periksa isi file:

```bash
cat file1
cat file2
```

#### Does Git Automatically Track Every Change?

Git tidak secara otomatis memasukkan setiap perubahan file ke dalam riwayat repository.

Developer perlu memberi tahu Git ketika perubahan ingin dikelola.

Dua command penting dalam proses tersebut:

- `git add`
- `git commit`

Kedua command tersebut akan dipelajari lebih lanjut pada lesson berikutnya.

---

## 5. Git Basic Operations Workflow

[Dokumentasi]

Git digunakan untuk membantu developer mengelola perubahan dalam sebuah project.

Gambaran umum workflow:

```mermaid
flowchart TD
    A[Create Project Directory]
    B[Initialize Git Repository]
    C[Create or Modify Files]
    D[Manage File Changes]
    E[Save Changes in Repository]
    F[Git Push]
    G[Remote Repository]
    H[Other Developers]
    I[Git Pull]
    J[Updated Local Repository]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

### Penjelasan Workflow

1. Developer membuat direktori project.
2. Developer menginisialisasi repository menggunakan `git init`.
3. Developer membuat atau memodifikasi file.
4. Git digunakan untuk mengelola perubahan.
5. Perubahan disimpan dalam riwayat repository.
6. Developer mengirim perubahan menggunakan `git push`.
7. Perubahan tersedia pada Remote Repository.
8. Developer lain mengambil pembaruan menggunakan `git pull`.

### Mental Model

Ingat tiga konsep utama:

```bash
git init
```

Digunakan untuk menginisialisasi Git Repository.

```bash
git push
```

Digunakan untuk mengirim perubahan ke Remote Repository.

```bash
git pull
```

Digunakan untuk mengambil perubahan dari Remote Repository.

---

## 6. Setting Up Git

[Dokumentasi]

### 6.1 Check Git Version

```bash
git --version
```

### 6.2 Install Git

Jika Git belum tersedia pada Ubuntu atau Debian:

```bash
sudo apt install git
```

### 6.3 Configure Git Username

```bash
git config --global user.name "Richard Akbar"
```

### 6.4 Configure Git Email

```bash
git config --global user.email "your-email@example.com"
```

### 6.5 Check Git Configuration

```bash
git config --list
```

### 6.6 Create Project Directory

```bash
mkdir project
cd project/
```

### 6.7 Initialize Repository

```bash
git init
```

### 6.8 Inspect `.git` Directory

```bash
ls .git
```

### 6.9 Inspect Repository Configuration

```bash
cat .git/config
```

### 6.10 Create Files

```bash
echo "This is the ORIGINAL line of code in file1" > file1
echo "This is the ORIGINAL line of code in file2" > file2
```

### 6.11 Verify Files

```bash
ls
cat file1
cat file2
```

---

## 7. Cheat Sheet Command

| Command | Fungsi |
|---|---|
| `git --version` | Memeriksa versi Git |
| `sudo apt install git` | Menginstal Git |
| `git config --global user.name "Name"` | Mengatur username global |
| `git config --global user.email "Email"` | Mengatur email global |
| `git config user.name "Name"` | Mengatur username lokal |
| `git config user.email "Email"` | Mengatur email lokal |
| `git config --list` | Melihat seluruh konfigurasi Git |
| `git config user.name` | Melihat username efektif |
| `git config user.email` | Melihat email efektif |
| `mkdir project` | Membuat direktori project |
| `cd project/` | Masuk ke direktori project |
| `git init` | Menginisialisasi repository |
| `ls .git` | Melihat isi direktori internal Git |
| `cat .git/config` | Melihat konfigurasi repository |
| `git push` | Mengirim perubahan ke remote |
| `git pull` | Mengambil perubahan dari remote |

---

## 8. Penerapan di Production

[Tambahan]

Git merupakan salah satu fondasi penting dalam pekerjaan DevOps Engineer, Cloud Engineer, dan Site Reliability Engineer.

### 8.1 Application Source Code Management

Developer menggunakan Git untuk mengelola source code aplikasi dan menyimpan riwayat perubahan.

Contohnya:

- Application source code.
- Configuration files.
- Application scripts.

### 8.2 Infrastructure as Code

File infrastructure dapat disimpan dalam Git Repository.

Contohnya:

- Terraform configuration.
- Ansible Playbook.
- Kubernetes YAML.
- Dockerfile.
- Helm configuration.

Hal ini membantu tim mengelola perubahan infrastructure secara terstruktur.

### 8.3 CI/CD Pipeline

Tools seperti Jenkins dan GitHub Actions dapat menggunakan Git Repository sebagai sumber perubahan untuk menjalankan CI/CD pipeline.

### 8.4 Team Collaboration

Git memungkinkan beberapa developer bekerja pada project yang sama dan berbagi perubahan melalui Remote Repository.

### 8.5 Change History

Riwayat perubahan membantu tim melakukan troubleshooting dan menelusuri pekerjaan sebelumnya.

---

## 9. Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Git command not found | Git belum terinstal | Periksa `git --version` |
| Git Author Identity Unknown | Username atau email belum dikonfigurasi | Periksa `git config --list` |
| Repository not initialized | Direktori belum memiliki repository Git | Periksa `ls -la` |
| `.git` directory not found | Repository belum diinisialisasi atau direktori salah | Jalankan `git init` pada direktori yang tepat |
| Wrong Git identity | Konfigurasi identitas tidak sesuai | Periksa konfigurasi global dan lokal |

### Useful Investigation Commands

**Memeriksa Git:**

```bash
git --version
```

**Memeriksa konfigurasi:**

```bash
git config --list
```

**Memeriksa direktori tersembunyi:**

```bash
ls -la
```

**Memeriksa isi repository:**

```bash
ls .git
```

**Memeriksa konfigurasi repository:**

```bash
cat .git/config
```

---

## 10. Glossary

| Term | Definition |
|---|---|
| Git | Distributed Version Control System |
| Version Control System | Sistem untuk mengelola dan melacak perubahan file |
| Repository | Tempat penyimpanan project dan informasi perubahan |
| Local Repository | Repository yang berada pada komputer lokal |
| Remote Repository | Repository yang berada pada server atau platform bersama |
| GitHub | Platform hosting Git Repository |
| Push | Mengirim perubahan dari lokal ke remote |
| Pull | Mengambil perubahan dari remote ke lokal |
| Commit | Snapshot perubahan yang disimpan dalam riwayat Git |
| Author | Identitas pembuat perubahan |
| Global Configuration | Konfigurasi Git yang berlaku secara global |
| Local Configuration | Konfigurasi Git khusus repository |
| `.git` | Direktori internal yang menyimpan data repository |
| `git init` | Command untuk menginisialisasi repository |
| `git add` | Command untuk memasukkan perubahan ke staging area |
| `git commit` | Command untuk menyimpan snapshot perubahan |

---

## 11. Knowledge Check

Jawab pertanyaan berikut setelah mempelajari materi.

1. Apa fungsi utama Git dalam software development?
2. Apa yang dimaksud dengan Distributed Version Control System?
3. Apa perbedaan Local Repository dan Remote Repository?
4. Apa fungsi `git push`?
5. Apa fungsi `git pull`?
6. Apa perbedaan Global dan Local Git Configuration?
7. Apa fungsi `git init`?
8. Apa fungsi direktori `.git`?
9. Informasi apa saja yang disimpan sebagai identitas author?
10. Mengapa username dan email Git bukan informasi login GitHub?
11. Apa fungsi file `.git/config`?
12. Apakah Git otomatis memasukkan semua perubahan file ke dalam riwayat repository?
13. Apa fungsi `git add` dan `git commit`?
14. Mengapa Git penting dalam workflow DevOps?

---

## 12. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git merupakan Distributed Version Control System.
2. Git digunakan untuk mengelola dan melacak perubahan file.
3. Git mendukung kolaborasi antar-developer.
4. Local Repository berada pada komputer developer.
5. Remote Repository berada pada server atau platform bersama.
6. `git push` digunakan untuk mengirim perubahan ke remote.
7. `git pull` digunakan untuk mengambil perubahan dari remote.
8. Git username dan email digunakan sebagai identitas author.
9. Global Configuration berlaku untuk seluruh repository pengguna pada mesin tersebut.
10. Local Configuration berlaku khusus pada repository tertentu.
11. `git init` digunakan untuk menginisialisasi repository.
12. Direktori `.git` menyimpan informasi internal repository.
13. Git tidak otomatis memasukkan semua perubahan ke dalam riwayat repository.
14. `git add` dan `git commit` merupakan bagian dari proses pengelolaan perubahan yang akan dipelajari selanjutnya.

---

## 13. Checklist Pembelajaran

### Git Fundamentals

- [ ] Memahami fungsi Git.
- [ ] Memahami Distributed Version Control System.
- [ ] Memahami konsep Repository.
- [ ] Memahami Local Repository.
- [ ] Memahami Remote Repository.
- [ ] Memahami Git Push.
- [ ] Memahami Git Pull.

### Git Installation and Configuration

- [ ] Memeriksa versi Git.
- [ ] Memahami cara menginstal Git.
- [ ] Mengatur Git username.
- [ ] Mengatur Git email.
- [ ] Memahami Global Configuration.
- [ ] Memahami Local Configuration.
- [ ] Memeriksa Git Configuration.

### Git Repository

- [ ] Membuat direktori project.
- [ ] Menjalankan `git init`.
- [ ] Memahami direktori `.git`.
- [ ] Memeriksa isi direktori `.git`.
- [ ] Memeriksa file `.git/config`.
- [ ] Membuat file di dalam repository.
- [ ] Memahami konsep tracking file changes.

---

## 14. Hands-on Lab

> **Status:** Belum dikerjakan.

Hands-on Lab akan dibuat setelah seluruh materi Theory selesai dipelajari.

### Rencana Praktik

1. Memeriksa instalasi Git pada Linux.
2. Menginstal Git jika belum tersedia.
3. Mengatur Git username dan email.
4. Memeriksa Global Git Configuration.
5. Membuat direktori project.
6. Menginisialisasi repository menggunakan `git init`.
7. Memeriksa struktur direktori `.git`.
8. Memeriksa konfigurasi repository.
9. Membuat file di dalam repository.
10. Memeriksa file yang telah dibuat.
11. Memahami bagaimana Git mengenali perubahan file.
12. Melakukan negative test dan troubleshooting.

---

## 15. Referensi

**Primary Source:**

KodeKloud — Linux Foundation Certified System Administrator (LFCS)

**Lesson:** Git Basic Operations

**Documentation Topics:**

- Git Repositories: Local and Remote
- Setting Up Git
- Tracking File Changes
- Git Configuration
- Git Initialization

**Course:**

Linux Foundation Certified System Administrator (LFCS)

---

## 16. Source Notes

- **[Dokumentasi]** Menjadi sumber utama penjelasan Git, Local Repository, Remote Repository, Push, Pull, instalasi, konfigurasi, dan inisialisasi repository.
- **[Transcript]** Digunakan untuk memperjelas skenario kolaborasi developer, penggunaan Git Configuration, direktori `.git`, dan pembuatan file.
- **[Tambahan]** Penerapan Git dalam Infrastructure as Code dan CI/CD diberikan sebagai konteks untuk menghubungkan materi dengan pekerjaan DevOps, Cloud, dan SRE.
- **Catatan:** Materi ini berfokus pada Git Basic Operations. Proses staging dan committing akan dibahas lebih lanjut pada lesson berikutnya.