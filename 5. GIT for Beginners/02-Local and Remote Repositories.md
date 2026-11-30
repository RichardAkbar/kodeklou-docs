
# Local and Remote Repositories

> **Level:** Beginner | **Kategori:** Git / Version Control | **Tanggal:** 30 November 2026 | **Sumber:** KodeKloud — Git for Beginners

## TL;DR

- Git memiliki dua jenis repository: Local Repository dan Remote Repository.
- Local Repository digunakan untuk mengelola project dan menyimpan riwayat perubahan di komputer sendiri.
- Remote Repository digunakan untuk backup dan kolaborasi antaranggota tim.
- Local Repository memiliki tiga area utama: Working Directory, Staging Area, dan Commit History.
- `git add`, `git commit`, `git push`, dan `git pull` merupakan command penting dalam workflow Git.

## Prasyarat

Sebelum mempelajari materi ini, disarankan memahami:

- Dasar penggunaan terminal Linux.
- Struktur direktori dan file.
- Pengertian Version Control System (VCS).
- Dasar penggunaan command line.

Referensi:
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)

## Konsep Inti

### 1. Repository

Repository adalah tempat penyimpanan project yang dikelola menggunakan Git. Repository menyimpan file project beserta riwayat perubahan yang telah dibuat.

Git memiliki dua jenis repository:

| Jenis Repository | Deskripsi |
|---|---|
| Local Repository | Repository yang tersimpan di komputer lokal dan digunakan untuk mengembangkan project serta mengelola riwayat perubahan. |
| Remote Repository | Repository yang di-host pada server atau platform seperti GitHub, GitLab, dan Bitbucket untuk backup dan kolaborasi. |

### 2. Local Repository

Local Repository merupakan repository yang berada di komputer developer.

Repository ini digunakan untuk:
- Mengembangkan source code.
- Melakukan perubahan pada file project.
- Menyimpan riwayat perubahan menggunakan commit.
- Bekerja secara offline tanpa harus selalu terhubung ke remote server.

Local Repository memiliki tiga area utama.

#### A. Working Directory

Working Directory merupakan direktori tempat developer membuat, mengedit, menambahkan, atau menghapus file project.

Contoh struktur project:

```text
my-website/
├── index.html
├── style.css
└── script.js
```

Jika developer mengubah file `index.html`, perubahan tersebut berada di Working Directory sampai dipilih untuk dimasukkan ke Staging Area.

Jenis perubahan yang dapat ditemukan:

- **Modified:** File yang sudah dilacak oleh Git mengalami perubahan.
- **Untracked:** File baru yang belum dilacak oleh Git.

#### B. Staging Area

Staging Area merupakan area sementara untuk menyiapkan perubahan yang akan dimasukkan ke commit berikutnya.

Developer dapat memilih file tertentu tanpa harus memasukkan seluruh perubahan ke dalam satu commit.

Contoh:

```bash
git add index.html
```

Command tersebut memasukkan `index.html` ke Staging Area.

Untuk menambahkan seluruh perubahan:

```bash
git add .
```

Staging Area membantu developer mengontrol perubahan yang akan disimpan dalam setiap commit.

#### C. Commit History

Commit merupakan snapshot perubahan yang disimpan ke dalam repository history.

Developer membuat commit setelah memilih perubahan melalui Staging Area.

Contoh:

```bash
git commit -m "Update website homepage"
```

Informasi yang berkaitan dengan commit meliputi:

- Commit ID atau hash.
- Author.
- Timestamp.
- Commit message.
- Referensi terhadap commit sebelumnya.

Commit menyimpan perubahan di Local Repository dan tidak otomatis mengirimkannya ke Remote Repository.

### 3. Remote Repository

Remote Repository merupakan repository Git yang berada pada server atau platform hosting.

Contoh platform:

- GitHub.
- GitLab.
- Bitbucket.

Fungsi Remote Repository:

1. **Backup:** Menyimpan salinan repository di server terpisah.
2. **Collaboration:** Memungkinkan beberapa developer bekerja pada project yang sama.
3. **Synchronization:** Membantu menyinkronkan perubahan antara repository lokal dan remote.
4. **Shared Workspace:** Menyediakan tempat bersama untuk mengakses source code.

Setiap developer dapat memiliki Local Repository masing-masing dan melakukan sinkronisasi dengan Remote Repository.

### 4. Hubungan Local dan Remote Repository

Local Repository digunakan untuk pekerjaan sehari-hari, sedangkan Remote Repository digunakan untuk berbagi dan menyimpan perubahan pada server.

Beberapa operasi penting:

| Command | Fungsi |
|---|---|
| `git push` | Mengirim commit lokal ke Remote Repository. |
| `git pull` | Mengambil dan mengintegrasikan perubahan dari Remote Repository. |
| `git clone` | Membuat salinan repository remote ke komputer lokal. |

Perbedaan arah komunikasi:

- Push: Local Repository → Remote Repository.
- Pull: Remote Repository → Local Repository.

### 5. Git Workflow

Workflow dasar Git dimulai dari perubahan file sampai perubahan tersebut disimpan dalam repository.

Urutannya:

1. Developer membuat atau mengedit file di Working Directory.
2. Developer memilih perubahan menggunakan `git add`.
3. Perubahan masuk ke Staging Area.
4. Developer menyimpan perubahan menggunakan `git commit`.
5. Commit tersimpan dalam Local Repository.
6. Developer mengirim commit ke Remote Repository menggunakan `git push`.
7. Developer lain mengambil perubahan menggunakan `git pull`.

## Diagram

### 1. Local Repository Structure

```mermaid
flowchart TD
    A["Working Directory<br/>Edit dan buat file"]
    B["Staging Area<br/>git add"]
    C["Local Repository<br/>git commit"]
    
    A -->|"git add"| B
    B -->|"git commit"| C
```

Diagram tersebut menunjukkan proses perubahan file dari Working Directory hingga tersimpan sebagai commit dalam Local Repository.

### 2. Local and Remote Repository Workflow

```mermaid
flowchart TD
    A["Developer A"]
    B["Local Repository A"]
    C["Remote Repository"]
    D["Local Repository B"]
    E["Developer B"]

    A --> B
    B -->|"git push"| C
    C -->|"git pull"| D
    D --> E
```

Diagram menunjukkan bagaimana dua developer dapat bekerja pada repository masing-masing dan berbagi perubahan melalui Remote Repository.

## Cara Kerja / Alur

Contoh skenario pengembangan website:

1. Developer membuat project website di komputer lokal.
2. Developer menginisialisasi Git pada direktori project.
3. Developer mengedit file HTML, CSS, dan JavaScript.
4. Developer memasukkan perubahan yang diperlukan ke Staging Area.
5. Developer membuat commit untuk menyimpan perubahan.
6. Repository lokal dihubungkan dengan Remote Repository.
7. Developer melakukan push untuk mengirim perubahan.
8. Anggota tim lainnya melakukan pull untuk mendapatkan perubahan terbaru.

Dengan workflow tersebut, setiap developer dapat bekerja menggunakan repository lokal masing-masing tanpa harus mengedit file secara langsung pada komputer developer lain.

## Cheat Sheet Command

### 1. Memeriksa Status Repository

```bash
git status
```

Menampilkan status file dalam Working Directory dan Staging Area.

### 2. Menginisialisasi Repository

```bash
git init
```

Membuat repository Git baru pada direktori aktif.

### 3. Menambahkan File ke Staging Area

```bash
git add index.html
```

Menambahkan file tertentu ke Staging Area.

```bash
git add .
```

Menambahkan seluruh perubahan dalam direktori aktif beserta subdirektorinya.

### 4. Membuat Commit

```bash
git commit -m "Initial commit"
```

Menyimpan perubahan yang sudah berada di Staging Area ke dalam repository history.

### 5. Melihat Riwayat Commit

```bash
git log --oneline
```

Menampilkan riwayat commit dalam format singkat.

### 6. Menghubungkan Local dan Remote Repository

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

Menambahkan Remote Repository dengan nama alias `origin`.

### 7. Memeriksa Remote Repository

```bash
git remote -v
```

Menampilkan URL remote untuk operasi fetch dan push.

### 8. Mengirim Perubahan ke Remote Repository

```bash
git push -u origin main
```

Mengirim commit pada branch `main` ke remote `origin` dan mengatur upstream tracking.

### 9. Mengambil Perubahan dari Remote Repository

```bash
git pull origin main
```

Mengambil dan mengintegrasikan perubahan dari branch `main` pada remote `origin`.

### 10. Clone Repository

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

Membuat salinan repository remote beserta riwayat Git ke komputer lokal.

## Hands-on Lab

### Tujuan

Memahami workflow dasar Local Repository dengan membuat project website sederhana, mengelola perubahan, dan menyimpan commit pertama.

### Skenario

Developer membuat website internal perusahaan dan membutuhkan Git untuk mengelola source code serta riwayat perubahan.

### Langkah Implementasi

**1. Membuat direktori project**

```bash
mkdir company-website
cd company-website
```

**2. Menginisialisasi Git**

```bash
git init
```

**3. Membuat file HTML**

```bash
cat > index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Company Website</title>
</head>
<body>
    <h1>Welcome to Company Website</h1>
</body>
</html>
EOF
```

**4. Memeriksa status repository**

```bash
git status
```

File `index.html` seharusnya terdeteksi sebagai Untracked.

**5. Memasukkan file ke Staging Area**

```bash
git add index.html
```

**6. Membuat commit pertama**

```bash
git commit -m "Initial commit: create company website"
```

**7. Memeriksa commit history**

```bash
git log --oneline
```

### Expected Output

Contoh output `git status` sebelum staging:

```text
Untracked files:
  index.html
```

Contoh output setelah commit:

```text
[main (root-commit) abc1234] Initial commit: create company website
 1 file changed, 10 insertions(+)
 create mode 100644 index.html
```

Hash commit di atas hanya contoh. Hasil sebenarnya akan berbeda.

## Penerapan di Production

Git digunakan sebagai bagian dari Software Development Lifecycle (SDLC), terutama untuk mengelola source code dan mendukung proses CI/CD.

### Contoh Production Workflow

1. Developer mengembangkan aplikasi menggunakan Local Repository.
2. Developer membuat commit setelah perubahan selesai.
3. Developer mengirim perubahan ke GitHub menggunakan push.
4. Tim melakukan Pull Request dan Code Review.
5. CI/CD pipeline menjalankan build dan automated testing.
6. Security scanning dilakukan menggunakan tool seperti Trivy.
7. Docker membangun container image.
8. Aplikasi dapat di-deploy ke Kubernetes setelah proses validasi dan approval.

### Best Practice

- Gunakan commit message yang jelas.
- Periksa `git status` sebelum commit.
- Jangan memasukkan password, token, dan private key ke repository.
- Gunakan `.gitignore` untuk mengecualikan file yang tidak perlu.
- Lakukan sinkronisasi dengan remote secara teratur.
- Gunakan branch untuk memisahkan pengembangan fitur.
- Terapkan Pull Request dan Code Review sebelum perubahan masuk ke branch utama.
- Hindari force push pada branch yang digunakan bersama.

> [!IMPORTANT]
> Commit tidak otomatis mengirim perubahan ke GitHub. Developer harus menjalankan `git push` untuk mengirim commit lokal ke Remote Repository.

> [!WARNING]
> Jangan menggunakan `git push --force` sembarangan pada branch bersama karena dapat menimpa riwayat remote dan mengganggu pekerjaan anggota tim lainnya.

## Perbandingan dengan Alternatif

### Local Repository vs Remote Repository

| Pendekatan | Kelebihan | Kekurangan | Cocok Untuk |
|---|---|---|---|
| Local Repository | Cepat, bisa offline, kontrol penuh | Tidak otomatis dibagikan ke tim | Pengembangan lokal |
| Remote Repository | Backup, kolaborasi, akses bersama | Membutuhkan konektivitas untuk sinkronisasi | Pengembangan tim |

### Git vs Centralized Version Control

| Pendekatan | Kelebihan | Kekurangan | Cocok Untuk |
|---|---|---|---|
| Git (Distributed VCS) | Bisa commit offline, setiap developer memiliki repository lokal | Membutuhkan pemahaman branching dan synchronization | Modern software development |
| SVN (Centralized VCS) | Pengelolaan repository terpusat | Ketergantungan lebih tinggi pada server pusat | Sistem yang menggunakan centralized workflow |

## Troubleshooting

| Gejala | Kemungkinan Penyebab | Solusi |
|---|---|---|
| `fatal: not a git repository` | Direktori belum menjadi repository Git atau berada di direktori yang salah | Periksa lokasi direktori dan jalankan `git init` jika diperlukan |
| `remote origin already exists` | Remote bernama origin sudah terdaftar | Periksa menggunakan `git remote -v` |
| `src refspec main does not match any` | Branch main belum tersedia atau belum memiliki commit | Periksa branch dan pastikan sudah membuat commit |
| `rejected (fetch first)` | Remote memiliki perubahan yang belum dimiliki lokal | Ambil dan integrasikan perubahan remote terlebih dahulu |
| `Permission denied (publickey)` | SSH authentication gagal | Periksa SSH key dan konfigurasi akses GitHub |
| `nothing to commit` | Tidak ada perubahan staged yang perlu di-commit | Periksa `git status` |

### Contoh Penanganan Push Rejected

Jika push ditolak karena remote memiliki perubahan yang belum ada di lokal:

```bash
git pull --rebase origin main
git push origin main
```

Pastikan konflik sudah diselesaikan jika terjadi konflik saat rebase.

## Glossary

| Istilah | Arti Singkat |
|---|---|
| Repository | Tempat penyimpanan project dan riwayat Git |
| Local Repository | Repository yang tersimpan di komputer lokal |
| Remote Repository | Repository yang berada di server |
| Working Directory | Area untuk mengedit file |
| Staging Area | Area untuk menyiapkan perubahan sebelum commit |
| Commit | Snapshot perubahan yang disimpan dalam repository |
| Commit History | Riwayat commit dalam repository |
| Push | Mengirim commit lokal ke remote |
| Pull | Mengambil dan mengintegrasikan perubahan dari remote |
| Clone | Membuat salinan repository remote |
| Origin | Nama alias remote yang umum digunakan |
| Synchronization | Proses menyelaraskan perubahan antarrepository |
| Version Control | Sistem untuk mengelola versi dan riwayat perubahan |

## Yang Saya Pelajari

- Saya memahami perbedaan Local Repository dan Remote Repository serta fungsi masing-masing dalam Git.
- Saya mempelajari tiga area utama Local Repository, yaitu Working Directory, Staging Area, dan Commit History.
- Saya memahami bahwa perubahan harus dimasukkan ke Staging Area sebelum dibuat menjadi commit.
- Saya memahami bahwa commit lokal tidak otomatis dikirim ke GitHub dan membutuhkan `git push`.
- Saya memahami bagaimana Remote Repository membantu developer berkolaborasi dan menyinkronkan perubahan project.

## Checklist

- [ ] Memahami konsep Repository.
- [ ] Memahami perbedaan Local dan Remote Repository.
- [ ] Memahami fungsi Working Directory.
- [ ] Memahami fungsi Staging Area.
- [ ] Memahami fungsi Commit History.
- [ ] Memahami alur `git add` dan `git commit`.
- [ ] Memahami fungsi `git push` dan `git pull`.
- [ ] Memahami hubungan Local Repository dan GitHub.
- [ ] Mempraktikkan pembuatan Local Repository.
- [ ] Memahami penerapan Git dalam workflow DevOps.

## Referensi

### KodeKloud

- [Git for Beginners — Local and Remote Repositories](https://notes.kodekloud.com/docs/Git-for-Beginners/Local-and-Remote-Repositories)

### Dokumentasi Resmi

- [Git Documentation](https://git-scm.com/doc)
- [Git Reference](https://git-scm.com/docs)
- [GitHub Documentation](https://docs.github.com/)
- [GitHub — About Remote Repositories](https://docs.github.com/en/get-started/git-basics/about-remote-repositories)
