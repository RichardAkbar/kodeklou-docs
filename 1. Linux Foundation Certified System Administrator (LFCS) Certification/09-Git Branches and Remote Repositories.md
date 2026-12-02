# Theory: Git Branches and Remote Repositories

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Git and Version Control  
> **Level:** Beginner  
> **Topic:** Git Branches and Remote Repositories  
> **Source:** KodeKloud Documentation & Video Transcript  
> **Status:** Theory

---

## 1. TL;DR

Pada materi ini, kita mempelajari bagaimana Git mengelola beberapa versi project menggunakan **branch**, menggabungkan perubahan menggunakan **merge**, serta melakukan kolaborasi melalui **remote repository**.

Konsep utama:

- **Branch:** Jalur pengembangan terpisah untuk mengerjakan fitur atau perbaikan tanpa mengganggu versi stabil.
- **Checkout:** Berpindah dari satu branch ke branch lainnya.
- **Commit History:** Melihat riwayat perubahan project.
- **HEAD:** Pointer yang menunjukkan commit atau posisi project yang sedang digunakan.
- **Merge:** Menggabungkan perubahan dari satu branch ke branch lainnya.
- **Remote Repository:** Repository yang berada di server seperti GitHub atau GitLab.
- **Push:** Mengirim commit lokal ke remote repository.
- **Pull:** Mengambil perubahan dari remote repository.
- **SSH Key:** Mekanisme autentikasi untuk komunikasi aman dengan remote repository.
- **Clone:** Menyalin repository remote beserta file dan riwayat commit ke komputer lokal.

## 2. Tujuan Pembelajaran

Setelah menyelesaikan materi ini, saya diharapkan mampu:

1. Memahami konsep Git Branch dan kegunaannya.
2. Membuat dan melihat daftar branch.
3. Berpindah antar-branch.
4. Melakukan perubahan dan commit pada branch tertentu.
5. Melihat commit history menggunakan `git log`.
6. Memahami fungsi HEAD.
7. Menggabungkan branch menggunakan `git merge`.
8. Menghubungkan local repository dengan remote repository.
9. Mengonfigurasi SSH key untuk autentikasi GitHub.
10. Mengirim dan mengambil perubahan menggunakan `git push` dan `git pull`.
11. Mengunduh repository menggunakan `git clone`.

## 3. Prasyarat

Sebelum mempelajari materi ini, saya perlu memahami:

- Dasar penggunaan Linux terminal.
- Dasar Git.
- Working Directory, Staging Area, dan Commit.
- Cara menggunakan `git add`, `git commit`, dan `git status`.
- Memiliki akun GitHub atau GitLab untuk praktik remote repository.

### Tools

| Tools | Fungsi |
|---|---|
| Linux Terminal | Menjalankan perintah Git |
| Git | Version control |
| GitHub | Hosting remote repository |
| SSH | Secure communication |
| Text Editor | Mengubah file project |

## 4. Konsep Inti

### 4.1 Understanding Git Branches

[Dokumentasi] Git Branch memungkinkan developer mengembangkan beberapa versi project secara bersamaan.

Contoh kondisi dalam software development:

- Versi 1.0 sudah digunakan oleh user dan membutuhkan bug fixes.
- Tim lain sedang mengembangkan fitur baru untuk versi 1.1.
- Kedua pekerjaan tersebut perlu berjalan tanpa saling mengganggu.

Solusinya adalah menggunakan branch terpisah.

Contoh:

- `master`: Branch untuk versi stabil.
- `1.1-testing`: Branch untuk pengembangan dan pengujian fitur baru.

[Transcript] Branch dapat dianalogikan sebagai jalur pengembangan yang berbeda. Setiap jalur bisa berkembang sendiri, kemudian digabungkan kembali melalui proses yang disebut merging.

**Ilustrasi:**

```text
                 master
                   |
              Stable v1.0
                   |
              Create Branch
                   |
          +--------+--------+
          |                 |
        master          1.1-testing
          |                 |
     Stable Code       New Features
          |                 |
          |              Testing
          |                 |
          +------ Merge ----+
                   |
              Updated Code
```

Manfaat branch:

- Memisahkan pengembangan fitur.
- Melakukan bug fixing tanpa mengganggu versi stabil.
- Mempermudah testing sebelum perubahan dirilis.
- Mendukung kolaborasi antar-developer.

### 4.2 Creating and Listing Branches

[Dokumentasi] Git menyediakan perintah untuk membuat dan melihat branch.

Membuat branch baru:

```bash
git branch 1.1-testing
```

Melihat daftar branch:

```bash
git branch --list
```

Atau cukup:

```bash
git branch
```

Contoh output:

```text
* master
  1.1-testing
```

Tanda `*` menunjukkan branch yang sedang aktif.

Menghapus branch:

```bash
git branch --delete 1.1-testing
```

Catatan: Branch yang belum digabungkan dapat ditolak ketika dihapus menggunakan perintah tersebut.

### 4.3 Switching Between Branches

[Dokumentasi] Setelah membuat branch, kita perlu berpindah ke branch tersebut sebelum melakukan perubahan.

Perintah:

```bash
git checkout 1.1-testing
```

Contoh output:

```text
Switched to branch '1.1-testing'
```

Setelah berpindah, perubahan yang dilakukan akan menjadi bagian dari branch aktif.

Contoh memeriksa branch:

```bash
git branch
```

Hal penting:

- `master` tetap memiliki kondisi sebelumnya.
- `1.1-testing` menjadi tempat pengembangan fitur baru.
- Perubahan yang di-commit pada satu branch tidak otomatis muncul pada branch lainnya.

### 4.4 Modifying and Committing Changes in a Branch

[Dokumentasi] Setelah berpindah ke branch `1.1-testing`, developer dapat mengubah file project.

Contoh perubahan pada `file2`:

```text
This is the ORIGINAL line of code in file2
```

Diubah menjadi:

```text
This is the IMPROVED line of code in file2
```

Periksa perubahan:

```bash
git status
```

Git akan menunjukkan bahwa `file2` telah dimodifikasi.

Selanjutnya, masukkan perubahan ke Staging Area:

```bash
git add file2
```

Buat commit:

```bash
git commit -m "Improved code in file2"
```

Contoh output:

```text
[1.1-testing 34a562] Improved code in file2
1 file changed, 1 insertion(+), 1 deletion(-)
```

[Transcript] Materi juga memperkenalkan `git commit -a`, yang dapat digunakan untuk langsung melakukan commit terhadap perubahan pada file yang sudah tracked tanpa menjalankan `git add` terlebih dahulu.

Contoh:

```bash
git commit -a -m "Update existing files"
```

Namun, untuk membangun kebiasaan yang baik sebagai pemula, gunakan alur:

```bash
git add file2
git commit -m "Improved code in file2"
```

Perlu diingat bahwa `git commit -a` tidak otomatis memasukkan file baru yang masih untracked.

### 4.5 Viewing Commit History

[Dokumentasi] Git menyimpan riwayat perubahan project melalui commit history.

Melihat riwayat commit:

```bash
git log
```

Melihat informasi perubahan file pada setiap commit:

```bash
git log --raw
```

Dalam output `git log --raw`, terdapat simbol yang menunjukkan jenis perubahan:

| Simbol | Arti |
|---|---|
| A | Added |
| D | Deleted |
| M | Modified |

Setiap commit memiliki identitas unik yang disebut **commit hash**.

Contoh:

```text
commit 136b3a701d98fcc5c5e17ec3bc92272e4a810be
Author: jeremy <jeremy@kodekloud.com>
Date: Thu Jun 13 20:52:23 2024 +0000

removed buggy feature
```

Melihat detail perubahan dari commit tertentu:

```bash
git show <commit-hash>
```

Contoh:

```bash
git show 34a562
```

Contoh diff:

```diff
-This is the ORIGINAL line of code in file2
+This is the IMPROVED line of code in file2
```

Keterangan:

- Baris dengan tanda `-` menunjukkan konten lama yang dihapus.
- Baris dengan tanda `+` menunjukkan konten baru yang ditambahkan.

### 4.6 Understanding HEAD

[Dokumentasi] HEAD adalah pointer yang menunjukkan posisi commit atau branch yang sedang digunakan.

[Transcript] Ketika berpindah branch, posisi HEAD juga berubah mengikuti branch yang aktif.

Contoh:

```bash
git checkout master
```

Setelah berpindah ke `master`, periksa isi file:

```bash
cat file2
```

Hasilnya akan menunjukkan:

```text
This is the ORIGINAL line of code in file2
```

Hal ini terjadi karena perubahan sebelumnya hanya di-commit pada branch `1.1-testing`.

Jika berpindah kembali:

```bash
git checkout 1.1-testing
```

Kemudian:

```bash
cat file2
```

Isi file akan menjadi:

```text
This is the IMPROVED line of code in file2
```

Kesimpulan:

- Setiap branch memiliki posisi commit masing-masing.
- HEAD menunjukkan posisi yang sedang digunakan.
- Berpindah branch dapat mengubah kondisi file dalam Working Directory.
- Git memungkinkan kita melihat kondisi project berdasarkan commit yang berbeda.

### 4.7 Merging Branches

[Dokumentasi] Merge adalah proses menggabungkan perubahan dari satu branch ke branch lainnya.

Contoh kondisi:

- `master` berisi versi stabil.
- `1.1-testing` berisi fitur baru yang sudah selesai diuji.
- Perubahan dari `1.1-testing` ingin dimasukkan ke `master`.

Langkah pertama, berpindah ke branch tujuan:

```bash
git checkout master
```

Langkah kedua, lakukan merge:

```bash
git merge 1.1-testing
```

Contoh output:

```text
Updating 44e4de1..344e562
Fast-forward
file2 | 2 +-
1 file changed, 1 insertion(+), 1 deletion(-)
```

Setelah merge, periksa isi file:

```bash
cat file2
```

Hasil:

```text
This is the IMPROVED line of code in file2
```

Artinya, perubahan dari `1.1-testing` sudah masuk ke `master`.

**Workflow Merge:**

```text
master
  |
  |----------------------+
  |                      |
  |                 1.1-testing
  |                      |
  |                 Modify file2
  |                      |
  |                 git commit
  |                      |
  +------ git merge -----+
             |
       Updated master
```

Catatan: Output `Fast-forward` merupakan contoh hasil merge pada kondisi yang ditunjukkan dalam materi.

### 4.8 Understanding Remote Repositories

[Dokumentasi] Sampai tahap ini, pekerjaan dilakukan pada local repository.

Dalam lingkungan kerja tim, developer membutuhkan remote repository agar perubahan dapat dibagikan kepada anggota tim lainnya.

Contoh platform:

- GitHub
- GitLab

Perbedaan:

| Local Repository | Remote Repository |
|---|---|
| Berada di komputer lokal | Berada di server/platform hosting |
| Menyimpan file dan commit lokal | Menyimpan repository yang dibagikan |
| Digunakan untuk pengembangan lokal | Digunakan untuk kolaborasi tim |

Remote repository membantu tim menyinkronkan perubahan project.

### 4.9 Understanding Push and Pull

[Dokumentasi] Ada dua operasi utama untuk sinkronisasi repository.

**Push**

Mengirim commit dari local repository ke remote repository.

```bash
git push origin master
```

**Pull**

Mengambil perubahan dari remote repository ke local repository.

```bash
git pull origin master
```

Perbandingan:

| Operation | Fungsi | Arah |
|---|---|---|
| Push | Mengirim commit | Local → Remote |
| Pull | Mengambil perubahan | Remote → Local |

[Transcript] Yang dikirim dan diambil Git dalam proses ini adalah commit beserta informasi yang diperlukan untuk menyinkronkan repository.

### 4.10 Checking Remote Configuration

[Dokumentasi] Untuk melihat remote repository yang sudah terhubung:

```bash
git remote -v
```

Jika belum ada remote yang dikonfigurasi, perintah tersebut tidak menghasilkan output.

Menambahkan remote repository:

```bash
git remote add origin git@github.com:username/repository.git
```

Memeriksa kembali:

```bash
git remote -v
```

Contoh output:

```text
origin  git@github.com:username/repository.git (fetch)
origin  git@github.com:username/repository.git (push)
```

Penjelasan:

- `origin` adalah alias atau nama remote repository.
- `fetch` menunjukkan alamat yang digunakan untuk mengambil data.
- `push` menunjukkan alamat yang digunakan untuk mengirim data.

[Transcript] Nama `origin` merupakan konvensi yang umum digunakan untuk remote utama. Sebenarnya, nama tersebut dapat diganti dengan nama lain.

### 4.11 Configuring SSH Keys

[Dokumentasi] SSH Key digunakan untuk melakukan komunikasi yang aman dengan remote repository.

SSH menggunakan pasangan key:

- **Private Key:** Disimpan secara lokal dan tidak boleh dibagikan.
- **Public Key:** Dapat diberikan kepada layanan seperti GitHub untuk proses autentikasi.

Membuat SSH key:

```bash
ssh-keygen
```

Materi menggunakan algoritma Ed25519 sebagai contoh.

Ketika diminta lokasi penyimpanan:

```text
Enter file in which to save the key:
```

Tekan Enter untuk menggunakan lokasi default.

Ketika diminta passphrase, tentukan sesuai kebutuhan keamanan.

Melihat public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Salin seluruh isi public key.

Kemudian tambahkan ke GitHub melalui:

```text
GitHub → Settings → SSH and GPG keys → New SSH Key
```

Pilih authentication key dan masukkan public key.

**Penting:**

Jangan membagikan private key (`~/.ssh/id_ed25519`) kepada siapa pun. Yang ditambahkan ke GitHub adalah public key (`~/.ssh/id_ed25519.pub`).

### 4.12 Pushing Local Changes to GitHub

[Dokumentasi] Setelah remote repository dan SSH key dikonfigurasi, kita dapat mengirim commit lokal ke GitHub.

Contoh:

```bash
git push origin master
```

Penjelasan:

- `git push`: Mengirim commit ke remote.
- `origin`: Nama remote repository.
- `master`: Branch yang dikirim.

Jika koneksi SSH dilakukan untuk pertama kali, mungkin muncul prompt untuk memverifikasi keaslian host.

Ikuti proses verifikasi tersebut sebelum melanjutkan.

### 4.13 Cloning a Remote Repository

[Dokumentasi] Clone digunakan untuk menyalin repository remote ke komputer lokal.

Contoh:

```bash
git clone git@github.com:username/repository.git
```

Git akan:

1. Membuat direktori lokal.
2. Mengunduh file project.
3. Mengunduh commit history.
4. Membuat direktori tersembunyi `.git`.
5. Mengonfigurasi remote `origin` secara otomatis.

Contoh hasil:

```text
kk-project/
├── .git/
├── file1
├── file2
└── README.md
```

Setelah clone, masuk ke direktori:

```bash
cd kk-project
```

Periksa riwayat commit:

```bash
git log
```

[Transcript] Clone memudahkan anggota tim baru untuk mendapatkan salinan repository beserta riwayatnya tanpa harus menginisialisasi repository dari awal.

### 4.14 Getting Additional Help

[Dokumentasi] Git memiliki banyak subcommand dan opsi.

Melihat daftar perintah Git melalui terminal:

```bash
git
```

Kemudian tekan tombol Tab dua kali.

Melihat manual suatu perintah:

```bash
man git-add
```

Manual dapat membantu memahami penggunaan dan opsi perintah Git secara lebih detail.

---

## 5. Git Workflow

Alur kerja Git yang dipelajari dalam materi:

```text
Developer
    |
    v
Modify Files
    |
    v
Working Directory
    |
    v
git add
    |
    v
Staging Area
    |
    v
git commit
    |
    v
Local Repository
    |
    v
git push
    |
    v
Remote Repository (GitHub)
```

Untuk pengembangan menggunakan branch:

```text
master
  |
  +---- Create Branch
           |
           v
      1.1-testing
           |
      Modify Files
           |
        git add
           |
       git commit
           |
        Testing
           |
       git checkout master
           |
       git merge 1.1-testing
           |
       Updated master
           |
       git push origin master
```

## 6. Command Cheat Sheet

| Command | Fungsi |
|---|---|
| `git branch` | Melihat daftar branch |
| `git branch --list` | Melihat daftar branch |
| `git branch <name>` | Membuat branch |
| `git branch --delete <name>` | Menghapus branch |
| `git checkout <branch>` | Berpindah branch |
| `git status` | Memeriksa status repository |
| `git add <file>` | Memasukkan perubahan ke staging |
| `git commit -m "message"` | Membuat commit |
| `git commit -a -m "message"` | Commit perubahan pada file tracked |
| `git log` | Melihat commit history |
| `git log --raw` | Melihat riwayat beserta informasi perubahan file |
| `git show <hash>` | Melihat detail commit |
| `git merge <branch>` | Menggabungkan branch |
| `git remote -v` | Melihat konfigurasi remote |
| `git remote add origin <url>` | Menambahkan remote |
| `git push origin master` | Mengirim commit ke remote |
| `git pull origin master` | Mengambil perubahan dari remote |
| `ssh-keygen` | Membuat SSH key pair |
| `cat ~/.ssh/id_ed25519.pub` | Melihat public key |
| `git clone <url>` | Menyalin repository remote |

## 7. Practical DevOps Relevance

Materi ini penting dalam pekerjaan DevOps Engineer karena Git digunakan sebagai bagian dari software development dan automation workflow.

Contoh penerapan:

**1. Feature Development**

Developer membuat branch baru untuk mengembangkan fitur tanpa mengganggu branch stabil.

**2. Bug Fixing**

Tim dapat memperbaiki bug pada branch tertentu tanpa mengganggu pekerjaan pengembangan fitur baru.

**3. Code Review and Testing**

Perubahan dapat diuji terlebih dahulu sebelum digabungkan ke branch utama.

**4. Team Collaboration**

Remote repository membantu anggota tim berbagi commit dan menyinkronkan pekerjaan.

**5. CI/CD Pipeline**

Repository Git dapat menjadi sumber kode untuk pipeline CI/CD. Perubahan yang dikirim ke remote repository dapat digunakan sebagai pemicu proses build, testing, dan deployment apabila pipeline dikonfigurasi untuk itu.

**6. Infrastructure as Code**

File Terraform, Ansible, Kubernetes YAML, dan konfigurasi lainnya dapat dikelola menggunakan Git agar perubahan infrastruktur memiliki riwayat yang dapat ditelusuri.

---

## 8. Troubleshooting Notes

### 8.1 Salah Berada di Branch

Periksa branch aktif:

```bash
git branch
```

Berpindah ke branch yang benar:

```bash
git checkout master
```

### 8.2 Perubahan Tidak Masuk ke Commit

Periksa status:

```bash
git status
```

Stage file yang ingin di-commit:

```bash
git add <file>
```

Kemudian:

```bash
git commit -m "Update project"
```

### 8.3 Remote Repository Belum Terhubung

Periksa:

```bash
git remote -v
```

Jika belum ada remote:

```bash
git remote add origin <repository-url>
```

### 8.4 SSH Authentication Bermasalah

Periksa apakah public key tersedia:

```bash
ls -la ~/.ssh/
```

Tampilkan public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Pastikan public key yang benar sudah ditambahkan ke GitHub.

### 8.5 Perubahan Belum Terlihat di Branch Master

Periksa branch aktif:

```bash
git branch
```

Pastikan sudah berpindah ke branch tujuan dan jalankan merge:

```bash
git checkout master
git merge 1.1-testing
```

---

## 9. Glossary

| Term | Penjelasan |
|---|---|
| Branch | Jalur pengembangan terpisah dalam Git |
| Master | Nama branch yang digunakan dalam contoh materi sebagai branch stabil |
| Checkout | Perintah untuk berpindah branch |
| Commit | Snapshot perubahan yang disimpan dalam Git |
| Commit Hash | Identitas unik sebuah commit |
| HEAD | Pointer yang menunjukkan posisi commit atau branch aktif |
| Merge | Proses menggabungkan perubahan antar-branch |
| Local Repository | Repository yang berada di komputer lokal |
| Remote Repository | Repository yang berada di server atau platform hosting |
| Origin | Alias remote repository utama yang umum digunakan |
| Push | Mengirim commit ke remote repository |
| Pull | Mengambil perubahan dari remote repository |
| SSH | Protokol komunikasi aman |
| Public Key | Kunci publik untuk autentikasi |
| Private Key | Kunci privat yang harus dijaga kerahasiaannya |
| Clone | Menyalin repository remote ke komputer lokal |
| Fast-forward | Jenis merge ketika branch tujuan dapat langsung maju mengikuti commit branch sumber |

---

## 10. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman.

**1. Apa fungsi utama Git Branch?**

A. Menghapus commit history  
B. Mengembangkan beberapa versi project secara terpisah  
C. Menghapus remote repository  
D. Mengganti konfigurasi SSH

**2. Perintah untuk membuat branch baru adalah?**

A. `git create branch`  
B. `git checkout -b`  
C. `git branch <name>`  
D. `git merge <name>`

**3. Apa fungsi tanda `*` ketika menjalankan `git branch`?**

A. Menunjukkan branch yang sudah dihapus  
B. Menunjukkan branch yang sedang aktif  
C. Menunjukkan branch remote  
D. Menunjukkan branch yang mengalami error

**4. Apa fungsi HEAD?**

A. Menyimpan SSH key  
B. Menunjukkan posisi commit atau branch yang sedang digunakan  
C. Menghapus commit lama  
D. Mengirim file ke GitHub

**5. Perintah untuk menggabungkan branch `1.1-testing` ke `master` adalah?**

A. `git merge 1.1-testing` setelah berpindah ke master  
B. `git push 1.1-testing`  
C. `git clone 1.1-testing`  
D. `git reset master`

**6. Apa fungsi `git remote -v`?**

A. Menghapus remote  
B. Melihat konfigurasi remote repository  
C. Melihat daftar commit  
D. Mengganti branch

**7. Apa perbedaan push dan pull?**

A. Push menghapus file, pull membuat branch  
B. Push mengirim commit ke remote, pull mengambil perubahan dari remote  
C. Keduanya digunakan untuk menghapus commit  
D. Keduanya digunakan untuk membuat SSH key

**8. File mana yang harus ditambahkan ke GitHub sebagai SSH authentication key?**

A. `id_ed25519`  
B. `id_ed25519.pub`  
C. `.git/config`  
D. `known_hosts`

**9. Apa fungsi `git clone`?**

A. Menghapus repository  
B. Menggabungkan branch  
C. Menyalin remote repository beserta riwayatnya ke lokal  
D. Menghapus commit

**10. Mengapa branch testing sebaiknya dipisahkan dari branch stabil?**

A. Agar commit tidak perlu dibuat  
B. Agar pengembangan dan pengujian tidak langsung mengganggu versi stabil  
C. Agar remote repository tidak diperlukan  
D. Agar Git tidak menyimpan history

## 11. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

- Git Branch membantu memisahkan pengembangan beberapa versi aplikasi.
- Perubahan pada branch tertentu tidak otomatis mengubah branch lainnya.
- Git Checkout digunakan untuk berpindah branch.
- Git Log dan Git Show membantu memeriksa riwayat serta detail perubahan.
- HEAD menunjukkan posisi commit atau branch yang sedang digunakan.
- Git Merge menggabungkan perubahan antar-branch.
- Remote Repository memungkinkan kolaborasi antar-developer.
- Push dan Pull digunakan untuk sinkronisasi commit.
- SSH Key digunakan untuk autentikasi yang aman.
- Clone memudahkan anggota tim mendapatkan repository beserta history-nya.

## 12. Checklist Pembelajaran

- [ ] Memahami konsep branch.
- [ ] Memahami perbedaan branch stabil dan branch testing.
- [ ] Membuat branch baru.
- [ ] Melihat daftar branch.
- [ ] Berpindah antar-branch.
- [ ] Mengubah file pada branch tertentu.
- [ ] Melakukan commit.
- [ ] Memeriksa commit history.
- [ ] Memahami HEAD.
- [ ] Melakukan merge.
- [ ] Memeriksa remote repository.
- [ ] Menghubungkan local repository dengan remote.
- [ ] Memahami SSH key.
- [ ] Melakukan push.
- [ ] Melakukan pull.
- [ ] Melakukan clone.

## 13. Hands-on Lab

**Status:** Not Started

Lab akan dibuat setelah materi selesai dipelajari.

Rencana Task:

1. Inspect Git Repository and Current Branch.
2. Create and List Git Branches.
3. Switch Between Branches.
4. Modify Files and Commit Changes in a Branch.
5. Inspect Commit History Using Git Log.
6. Understand HEAD and Branch Differences.
7. Merge Changes Between Branches.
8. Configure Remote Repository.
9. Generate and Configure SSH Keys.
10. Push Local Changes to GitHub.
11. Pull Changes from Remote Repository.
12. Clone a Remote Repository.
13. Negative Testing and Troubleshooting.

## 14. Referensi

- KodeKloud Documentation: Git Branches and Remote Repositories
- KodeKloud Video Transcript: Git Branches and Remote Repositories
- GitHub: https://github.com
- GitLab: https://gitlab.com
- Git Documentation: https://git-scm.com/docs

## 15. Source Notes

Materi ini disusun berdasarkan dokumentasi dan transcript video KodeKloud.

- **[Dokumentasi]** Digunakan sebagai sumber utama konsep, command, dan contoh.
- **[Transcript]** Digunakan untuk memperjelas penjelasan instruktur dan alur demonstrasi.
- **[Tambahan]** Digunakan untuk penjelasan pendukung agar konsep lebih mudah dipahami dalam konteks DevOps.

Catatan: Materi ini menggunakan nama branch `master` sesuai contoh KodeKloud. Repository Git modern juga sering menggunakan nama `main` sebagai default branch. Keduanya merupakan nama branch, bukan perbedaan fungsi Git.