# Lab: Git Branches and Remote Repositories

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Git and Version Control  
> **Level:** Beginner  
> **Topic:** Git Branches and Remote Repositories  
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground  
> **Tools:** Git, GitHub, OpenSSH  
> **Estimated Duration:** 90–120 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan penggunaan Git Branch dan Remote Repository dalam skenario pengembangan aplikasi.

Kita akan membuat branch baru untuk mengembangkan fitur, melakukan perubahan file, membuat commit, memeriksa commit history, memahami HEAD, dan menggabungkan perubahan kembali ke branch utama.

Selanjutnya, kita akan menghubungkan local repository dengan GitHub menggunakan SSH key, melakukan push, pull, dan clone.

## 2. Scenario

Kamu bekerja sebagai Junior DevOps Engineer dalam sebuah tim pengembangan aplikasi.

Tim memiliki aplikasi versi 1.0 yang sudah stabil dan digunakan oleh pengguna.

Namun, tim juga sedang mengembangkan versi 1.1 dengan beberapa peningkatan fitur.

Sebagai engineer, kamu diminta untuk:

1. Memastikan branch utama tetap stabil.
2. Membuat branch khusus untuk pengembangan versi baru.
3. Melakukan perubahan dan menyimpan perubahan tersebut menggunakan commit.
4. Menguji hasil pengembangan.
5. Menggabungkan perubahan ke branch utama.
6. Menghubungkan repository lokal dengan GitHub.
7. Mengirim perubahan ke remote repository.
8. Menguji proses clone repository untuk anggota tim baru.

## 3. Learning Objectives

Setelah menyelesaikan lab, kamu mampu:

- Membuat dan mengelola Git Branch.
- Berpindah antar-branch.
- Melakukan commit pada branch tertentu.
- Melihat commit history.
- Memahami fungsi HEAD.
- Melakukan merge.
- Mengonfigurasi remote repository.
- Membuat SSH key pair.
- Menghubungkan GitHub melalui SSH.
- Melakukan push dan pull.
- Melakukan clone repository.

## 4. Prerequisites

Pastikan environment memiliki:

| Requirement | Verification |
|---|---|
| Linux Terminal | `uname -a` |
| Git | `git --version` |
| SSH Client | `ssh -V` |
| GitHub Account | Login ke GitHub |
| Internet Connection | Diperlukan untuk remote operations |

Periksa instalasi:

```bash
git --version
ssh -V
```

## 5. Lab Architecture

```text
                 Developer
                     |
                     |
              Local Repository
                     |
          +----------+----------+
          |                     |
        master              feature-v1.1
          |                     |
     Stable Code           New Features
          |                     |
          |                  Testing
          |                     |
          +------- Merge -------+
                     |
                     |
               Updated master
                     |
                  git push
                     |
                     v
              GitHub Repository
                     |
                git clone
                     |
                     v
             New Team Member
```

## 6. Project Directory Structure

Repository lokal yang digunakan:

```text
~/git-branches-lab/
│
├── .git/
│
├── README.md
├── app.py
├── config.txt
│
└── docs/
    └── version.txt
```

## 7. Task 1 — Prepare Git Environment

### Objective

Memastikan Git dan SSH tersedia serta menyiapkan direktori lab.

### Step 1: Check Git Version

```bash
git --version
```

Expected output:

```text
git version 2.x.x
```

Versi Git dapat berbeda tergantung environment.

### Step 2: Check SSH

```bash
ssh -V
```

Expected output:

```text
OpenSSH_X.X
```

### Step 3: Create Lab Directory

```bash
mkdir -p ~/git-branches-lab
cd ~/git-branches-lab
```

### Step 4: Verify Current Directory

```bash
pwd
```

Expected output:

```text
/home/username/git-branches-lab
```

### Step 5: Configure Git Identity

Periksa konfigurasi:

```bash
git config --global --list
```

Jika belum tersedia, konfigurasi:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Verifikasi:

```bash
git config --global user.name
git config --global user.email
```

Gunakan nama dan email yang ingin kamu gunakan untuk commit.

### Checkpoint

- [ ] Git sudah tersedia.
- [ ] SSH client tersedia.
- [ ] Direktori lab berhasil dibuat.
- [ ] Git identity sudah dikonfigurasi.

---

## 8. Task 2 — Initialize Git Repository

### Objective

Membuat local Git repository dan menyiapkan file awal aplikasi.

### Step 1: Initialize Repository

Pastikan berada di:

```bash
cd ~/git-branches-lab
```

Jalankan:

```bash
git init
```

### Step 2: Create Project Files

Buat file aplikasi:

```bash
echo "Application Version 1.0" > app.py
```

Buat konfigurasi:

```bash
echo "APP_ENV=production" > config.txt
```

Buat direktori dokumentasi:

```bash
mkdir -p docs
```

Buat file versi:

```bash
echo "Version 1.0 - Stable Release" > docs/version.txt
```

### Step 3: Verify Files

```bash
ls -R
```

Expected output:

```text
.:
app.py
config.txt
docs

./docs:
version.txt
```

### Step 4: Check Git Status

```bash
git status
```

File yang baru dibuat akan terlihat sebagai untracked files.

### Step 5: Stage Files

```bash
git add .
```

### Step 6: Create Initial Commit

```bash
git commit -m "Initial stable application version 1.0"
```

### Step 7: Verify Commit

```bash
git log --oneline
```

Expected output:

```text
xxxxxxxx Initial stable application version 1.0
```

### Checkpoint

- [ ] Repository berhasil diinisialisasi.
- [ ] File aplikasi berhasil dibuat.
- [ ] File berhasil di-stage.
- [ ] Initial commit berhasil dibuat.

---

## 9. Task 3 — Create and List Git Branches

### Objective

Membuat branch baru untuk pengembangan versi 1.1 tanpa mengubah branch stabil.

### Step 1: Check Current Branch

```bash
git branch
```

Periksa nama branch aktif.

Catatan: Git modern dapat menggunakan `master` atau `main`, tergantung konfigurasi awal.

### Step 2: Create Feature Branch

```bash
git branch feature-v1.1
```

### Step 3: List Branches

```bash
git branch --list
```

Expected output jika branch utama bernama master:

```text
  feature-v1.1
* master
```

Tanda `*` menunjukkan branch aktif.

### Step 4: Check Branch Information

```bash
git status
```

### Checkpoint

- [ ] Branch `feature-v1.1` berhasil dibuat.
- [ ] Branch utama masih tersedia.
- [ ] Memahami fungsi tanda `*`.

---

## 10. Task 4 — Switch Between Branches

### Objective

Berpindah dari branch utama ke branch pengembangan.

### Step 1: Switch to Feature Branch

```bash
git checkout feature-v1.1
```

### Step 2: Verify Active Branch

```bash
git branch
```

Expected output:

```text
* feature-v1.1
  master
```

Jika branch utama bernama `main`, output akan menampilkan `main`.

### Step 3: Check Git Status

```bash
git status
```

Pastikan output menunjukkan:

```text
On branch feature-v1.1
```

### Step 4: Switch Back to Main Branch

```bash
git checkout master
```

Jika branch utama bernama `main`, gunakan:

```bash
git checkout main
```

### Checkpoint

- [ ] Berhasil berpindah ke feature branch.
- [ ] Berhasil kembali ke branch utama.
- [ ] Memahami hubungan branch aktif dengan HEAD.

---

## 11. Task 5 — Modify and Commit Changes in Feature Branch

### Objective

Melakukan perubahan aplikasi pada branch pengembangan dan menyimpan perubahan menggunakan commit.

### Step 1: Switch to Feature Branch

```bash
git checkout feature-v1.1
```

### Step 2: Modify Application

```bash
echo "New Feature: User Authentication" >> app.py
```

### Step 3: Modify Version Information

```bash
echo "Version 1.1 - New Feature Development" > docs/version.txt
```

### Step 4: Inspect Changes

```bash
cat app.py
cat docs/version.txt
```

Expected output:

```text
Application Version 1.0
New Feature: User Authentication
```

File version:

```text
Version 1.1 - New Feature Development
```

### Step 5: Check Git Status

```bash
git status
```

Expected output akan menunjukkan file yang dimodifikasi.

### Step 6: Stage Changes

```bash
git add app.py docs/version.txt
```

### Step 7: Commit Changes

```bash
git commit -m "Add user authentication feature for version 1.1"
```

### Step 8: Verify Commit

```bash
git log --oneline
```

### Checkpoint

- [ ] Perubahan dilakukan pada feature branch.
- [ ] File berhasil di-stage.
- [ ] Commit berhasil dibuat.
- [ ] Commit berada pada branch `feature-v1.1`.

---

## 12. Task 6 — Inspect Commit History

### Objective

Memahami riwayat perubahan dan melihat detail commit.

### Step 1: View Commit History

```bash
git log
```

### Step 2: View Compact History

```bash
git log --oneline
```

### Step 3: View Raw Commit History

```bash
git log --raw
```

Perhatikan simbol:

| Symbol | Meaning |
|---|---|
| A | Added |
| D | Deleted |
| M | Modified |

### Step 4: Inspect Specific Commit

Ambil commit hash dari:

```bash
git log --oneline
```

Kemudian:

```bash
git show <commit-hash>
```

Ganti `<commit-hash>` dengan hash commit sebenarnya.

### Step 5: Inspect Branch History Graph

```bash
git log --oneline --graph --all
```

Perintah ini membantu melihat hubungan commit antar-branch.

### Checkpoint

- [ ] Memahami output `git log`.
- [ ] Dapat melihat commit hash.
- [ ] Dapat melihat perubahan menggunakan `git show`.
- [ ] Memahami simbol A, D, dan M.

---

## 13. Task 7 — Understand HEAD and Branch Differences

### Objective

Memahami bahwa setiap branch dapat memiliki kondisi file yang berbeda.

### Step 1: Inspect Feature Branch

Pastikan sedang berada pada:

```bash
git checkout feature-v1.1
```

Periksa:

```bash
cat app.py
```

Expected output:

```text
Application Version 1.0
New Feature: User Authentication
```

### Step 2: Switch to Main Branch

```bash
git checkout master
```

Gunakan `main` jika itu nama branch utama repository.

### Step 3: Inspect Application

```bash
cat app.py
```

Expected output:

```text
Application Version 1.0
```

Perhatikan bahwa perubahan fitur belum ada pada branch utama.

### Step 4: Inspect Version File

```bash
cat docs/version.txt
```

Expected output:

```text
Version 1.0 - Stable Release
```

### Step 5: Switch Back to Feature Branch

```bash
git checkout feature-v1.1
```

Periksa kembali:

```bash
cat app.py
```

### Step 6: Inspect HEAD

```bash
git log --oneline -1
```

Periksa juga:

```bash
cat .git/HEAD
```

Pada branch biasa, file `.git/HEAD` umumnya menunjuk ke referensi branch aktif.

Contoh:

```text
ref: refs/heads/feature-v1.1
```

### Checkpoint

- [ ] Memahami perbedaan isi file antar-branch.
- [ ] Memahami fungsi HEAD.
- [ ] Dapat menjelaskan mengapa perubahan belum terlihat di branch utama.

---

## 14. Task 8 — Merge Feature Branch into Main Branch

### Objective

Menggabungkan perubahan dari `feature-v1.1` ke branch utama.

### Step 1: Switch to Main Branch

```bash
git checkout master
```

Jika branch utama bernama `main`, gunakan:

```bash
git checkout main
```

### Step 2: Verify Current Branch

```bash
git branch
```

Pastikan branch utama yang aktif.

### Step 3: Merge Feature Branch

```bash
git merge feature-v1.1
```

### Step 4: Inspect Merge Result

```bash
git log --oneline --graph --all
```

### Step 5: Verify Application

```bash
cat app.py
```

Expected output:

```text
Application Version 1.0
New Feature: User Authentication
```

### Step 6: Verify Version

```bash
cat docs/version.txt
```

Expected output:

```text
Version 1.1 - New Feature Development
```

### Step 7: Check Repository Status

```bash
git status
```

Pastikan tidak ada perubahan yang belum di-commit.

### Checkpoint

- [ ] Berada pada branch utama sebelum merge.
- [ ] Merge berhasil.
- [ ] Fitur baru sudah tersedia di branch utama.
- [ ] Working tree bersih.

---

## 15. Task 9 — Configure Remote Repository

### Objective

Menghubungkan local repository dengan repository GitHub.

### Step 1: Create GitHub Repository

Login ke:

https://github.com

Buat repository baru dengan nama:

```text
git-branches-remote-lab
```

Untuk latihan ini, buat repository kosong tanpa README, License, atau `.gitignore` agar tidak terjadi konflik initial history.

### Step 2: Copy SSH Repository URL

Contoh format:

```text
git@github.com:YOUR_USERNAME/git-branches-remote-lab.git
```

Ganti `YOUR_USERNAME` dengan username GitHub milikmu.

### Step 3: Check Existing Remote

Kembali ke terminal:

```bash
cd ~/git-branches-lab
```

Periksa:

```bash
git remote -v
```

Jika belum ada remote, tidak akan muncul output.

### Step 4: Add Remote

```bash
git remote add origin git@github.com:YOUR_USERNAME/git-branches-remote-lab.git
```

Ganti URL dengan SSH URL repository milikmu.

### Step 5: Verify Remote

```bash
git remote -v
```

Expected output:

```text
origin  git@github.com:YOUR_USERNAME/git-branches-remote-lab.git (fetch)
origin  git@github.com:YOUR_USERNAME/git-branches-remote-lab.git (push)
```

### Checkpoint

- [ ] Repository GitHub berhasil dibuat.
- [ ] SSH URL berhasil disalin.
- [ ] Remote `origin` berhasil dikonfigurasi.
- [ ] `git remote -v` menampilkan alamat repository.

---

## 16. Task 10 — Generate and Configure SSH Keys

### Objective

Membuat SSH key pair dan mengonfigurasi autentikasi GitHub.

### Step 1: Check Existing SSH Keys

```bash
ls -la ~/.ssh/
```

Jika sudah memiliki SSH key, periksa sebelum membuat key baru agar tidak menimpa key yang sedang digunakan.

### Step 2: Generate SSH Key

Jika belum memiliki key yang akan digunakan:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Ikuti prompt yang muncul.

Gunakan lokasi default atau tentukan nama file khusus jika ingin mempertahankan key yang sudah ada.

Gunakan passphrase sesuai kebutuhan keamanan.

### Step 3: Verify Generated Keys

```bash
ls -l ~/.ssh/
```

File yang umumnya dibuat:

```text
id_ed25519
id_ed25519.pub
```

### Step 4: Display Public Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Salin seluruh isi public key.

**Jangan pernah membagikan private key `id_ed25519`.**

### Step 5: Add SSH Key to GitHub

Buka:

```text
GitHub
  → Settings
  → SSH and GPG keys
  → New SSH key
```

Pilih:

```text
Key type: Authentication Key
```

Masukkan public key yang sudah disalin.

### Step 6: Test SSH Connection

```bash
ssh -T git@github.com
```

Jika diminta memverifikasi host authenticity, periksa fingerprint host menggunakan dokumentasi resmi GitHub sebelum menyetujuinya.

Expected output setelah autentikasi berhasil:

```text
Hi YOUR_USERNAME! You've successfully authenticated,
but GitHub does not provide shell access.
```

### Checkpoint

- [ ] SSH key pair tersedia.
- [ ] Public key berhasil ditambahkan ke GitHub.
- [ ] Private key tetap aman.
- [ ] SSH authentication berhasil.

---

## 17. Task 11 — Push Local Changes to GitHub

### Objective

Mengirim commit dari local repository ke GitHub.

### Step 1: Check Current Branch

```bash
git branch
```

Pastikan berada di branch utama.

### Step 2: Check Commit History

```bash
git log --oneline
```

Pastikan commit aplikasi tersedia.

### Step 3: Push Main Branch

Jika branch utama bernama `master`:

```bash
git push -u origin master
```

Jika branch utama bernama `main`:

```bash
git push -u origin main
```

Opsi `-u` mengatur upstream branch agar push berikutnya lebih mudah.

### Step 4: Push Feature Branch

```bash
git push origin feature-v1.1
```

### Step 5: Verify Remote Branches

```bash
git branch -r
```

Expected output:

```text
origin/master
origin/feature-v1.1
```

Nama `origin/main` akan muncul jika branch utama menggunakan `main`.

### Step 6: Verify on GitHub

Buka repository GitHub.

Periksa:

- File `app.py`.
- File `config.txt`.
- Direktori `docs`.
- Commit history.
- Branch yang tersedia.

### Checkpoint

- [ ] Branch utama berhasil di-push.
- [ ] Feature branch berhasil di-push.
- [ ] Remote branch tersedia.
- [ ] File dan commit terlihat di GitHub.

---

## 18. Task 12 — Pull Changes from Remote Repository

### Objective

Mengambil perubahan dari remote repository ke local repository.

### Step 1: Inspect Remote Configuration

```bash
git remote -v
```

### Step 2: Fetch Remote Information

```bash
git fetch origin
```

Perintah ini mengambil informasi dan commit dari remote tanpa langsung menggabungkannya ke branch aktif.

### Step 3: Inspect Remote Branch

```bash
git branch -r
```

### Step 4: Pull Main Branch

Jika branch utama bernama `master`:

```bash
git pull origin master
```

Jika branch utama bernama `main`:

```bash
git pull origin main
```

### Step 5: Verify Repository

```bash
git status
git log --oneline
```

Catatan: Jika tidak ada perubahan baru di remote, pull dapat menghasilkan pesan bahwa repository sudah up to date.

### Checkpoint

- [ ] Memahami perbedaan fetch dan pull.
- [ ] Fetch berhasil dijalankan.
- [ ] Pull berhasil dijalankan.
- [ ] Repository dalam kondisi sinkron.

---

## 19. Task 13 — Clone Remote Repository

### Objective

Mensimulasikan anggota tim baru yang perlu mendapatkan repository dari GitHub.

### Step 1: Create Workspace Directory

```bash
mkdir -p ~/team-workspace
cd ~/team-workspace
```

### Step 2: Clone Repository

```bash
git clone git@github.com:YOUR_USERNAME/git-branches-remote-lab.git
```

Gunakan SSH URL repository milikmu.

### Step 3: Enter Repository

```bash
cd git-branches-remote-lab
```

### Step 4: Inspect Files

```bash
ls -la
```

### Step 5: Inspect Remote

```bash
git remote -v
```

Expected output:

```text
origin  git@github.com:YOUR_USERNAME/git-branches-remote-lab.git (fetch)
origin  git@github.com:YOUR_USERNAME/git-branches-remote-lab.git (push)
```

### Step 6: Inspect Commit History

```bash
git log --oneline
```

### Step 7: Inspect Branches

```bash
git branch -a
```

Perintah tersebut menampilkan local branch dan remote-tracking branch.

### Checkpoint

- [ ] Clone berhasil.
- [ ] File project tersedia.
- [ ] Commit history tersedia.
- [ ] Remote `origin` dikonfigurasi otomatis.
- [ ] Memahami cara anggota tim baru memulai pekerjaan.

---

## 20. Task 14 — Negative Testing

### Objective

Menguji beberapa kondisi error untuk memahami cara Git menangani kesalahan umum.

### Test 1: Switch to Nonexistent Branch

```bash
git checkout branch-does-not-exist
```

Expected result:

```text
error: pathspec 'branch-does-not-exist' did not match any file(s) known to git
```

Pelajaran:

Git tidak dapat berpindah ke branch yang tidak tersedia.

### Test 2: Merge Nonexistent Branch

Kembali ke repository utama:

```bash
cd ~/git-branches-lab
```

Jalankan:

```bash
git merge branch-does-not-exist
```

Expected result berupa pesan bahwa branch yang diminta tidak ditemukan.

Pelajaran:

Pastikan branch sumber tersedia sebelum melakukan merge.

### Test 3: Check Invalid Remote

```bash
git remote get-url invalid-origin
```

Expected result:

```text
error: No such remote 'invalid-origin'
```

Pelajaran:

Periksa nama remote menggunakan:

```bash
git remote -v
```

### Test 4: Commit Without Staging

Buat perubahan:

```bash
echo "Negative test change" >> config.txt
```

Jalankan:

```bash
git status
```

Kemudian coba:

```bash
git commit -m "Test commit without staging"
```

Expected result:

Git akan memberi tahu bahwa tidak ada perubahan yang ditambahkan ke commit.

Periksa:

```bash
git status
```

Perubahan pada `config.txt` masih ada di Working Directory.

Perbaiki:

```bash
git add config.txt
git commit -m "Commit config change after staging"
```

### Test 5: Check SSH Authentication

```bash
ssh -T git@github.com
```

Jika gagal, periksa:

- Public key sudah ditambahkan ke GitHub.
- Private key tersedia secara lokal.
- SSH menggunakan key yang benar.
- Koneksi jaringan tersedia.

Jangan membagikan private key untuk keperluan troubleshooting.

### Checkpoint

- [ ] Memahami error branch tidak ditemukan.
- [ ] Memahami error remote tidak ditemukan.
- [ ] Memahami pentingnya staging sebelum commit.
- [ ] Mengetahui langkah awal troubleshooting SSH.

---

## 21. Troubleshooting Guide

| Problem | Possible Cause | Solution |
|---|---|---|
| Branch tidak ditemukan | Salah nama branch | `git branch --list` |
| Perubahan tidak terlihat | Berada di branch berbeda | `git checkout <branch>` |
| Merge gagal | Branch sumber tidak tersedia | Periksa branch |
| Remote tidak tersedia | Remote belum dikonfigurasi | `git remote -v` |
| SSH authentication gagal | Public key belum terdaftar | Tambahkan public key ke GitHub |
| Push ditolak | Remote memiliki commit yang belum ada di lokal | Periksa remote dan sinkronkan perubahan |
| Commit tidak berisi perubahan | File belum di-stage | `git add <file>` |
| Clone gagal | URL atau autentikasi salah | Periksa SSH URL dan koneksi |

---

## 22. Git Command Cheat Sheet

### Branch Management

```bash
git branch
git branch --list
git branch feature-v1.1
git checkout feature-v1.1
git branch --delete feature-v1.1
```

### Commit History

```bash
git log
git log --oneline
git log --raw
git log --oneline --graph --all
git show <commit-hash>
```

### Merge

```bash
git checkout master
git merge feature-v1.1
```

### Remote Repository

```bash
git remote -v
git remote add origin <repository-url>
git fetch origin
git push origin master
git pull origin master
git clone <repository-url>
```

### SSH

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
ls -la ~/.ssh/
cat ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```

---

## 23. Production Relevance

Dalam lingkungan kerja DevOps, Git Branch dan Remote Repository merupakan bagian penting dari workflow pengembangan aplikasi dan infrastruktur.

Contoh penerapan:

### Feature Development

Developer mengembangkan fitur baru menggunakan branch terpisah agar branch utama tetap stabil.

### Bug Fixing

Tim dapat memperbaiki bug tanpa mengganggu pengembangan fitur lainnya.

### Code Review

Perubahan dapat diperiksa dan diuji sebelum digabungkan ke branch utama.

### CI/CD Integration

GitHub dapat digunakan sebagai source repository untuk pipeline Jenkins atau GitHub Actions.

### Infrastructure as Code

Git dapat mengelola perubahan pada:

- Terraform configuration.
- Ansible Playbooks.
- Kubernetes manifests.
- Dockerfiles.
- CI/CD pipeline configuration.

### Team Collaboration

Remote repository memungkinkan anggota tim bekerja dengan riwayat perubahan yang sama.

---

## 24. Additional Challenge

<details>
<summary><strong>Challenge 1 — Create a Bugfix Branch</strong></summary>

Skenario:

Aplikasi versi 1.1 memiliki bug pada konfigurasi.

Task:

1. Buat branch `bugfix-config`.
2. Ubah `config.txt`.
3. Stage perubahan.
4. Commit perubahan.
5. Pindah ke branch utama.
6. Merge `bugfix-config`.
7. Verifikasi hasilnya.

Contoh command:

```bash
git checkout -b bugfix-config
echo "APP_DEBUG=false" >> config.txt
git add config.txt
git commit -m "Fix application configuration"
git checkout master
git merge bugfix-config
```

Gunakan nama branch utama yang benar di repository-mu.

</details>

<details>
<summary><strong>Challenge 2 — Inspect Branch Differences</strong></summary>

Task:

1. Buat branch baru.
2. Tambahkan file baru.
3. Commit perubahan.
4. Bandingkan kondisi branch.
5. Periksa commit history.

Command yang dapat digunakan:

```bash
git diff master feature-v1.1
git log --oneline --graph --all
```

</details>

<details>
<summary><strong>Challenge 3 — Simulate New Team Member</strong></summary>

Task:

1. Gunakan direktori workspace terpisah.
2. Clone repository dari GitHub.
3. Periksa remote.
4. Periksa branch.
5. Periksa commit history.
6. Buat branch baru.
7. Lakukan perubahan dan commit.

Tujuan:

Memahami bagaimana anggota tim baru memulai pekerjaan dari remote repository.

</details>

---

## 25. Screenshot Documentation Guide

Ambil screenshot berikut sebagai bukti praktik lab.

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Git Environment | Output `git --version` dan `ssh -V` |
| 2 | Repository Initialization | Output `git init` dan file project |
| 3 | Branch Creation | Output `git branch --list` |
| 4 | Branch Switching | Branch aktif dengan tanda `*` |
| 5 | Feature Commit | Output commit pada branch fitur |
| 6 | Commit History | Output `git log --oneline --graph --all` |
| 7 | HEAD Verification | Isi `.git/HEAD` |
| 8 | Merge Result | Output `git merge` dan file hasil merge |
| 9 | Remote Configuration | Output `git remote -v` |
| 10 | SSH Authentication | Output `ssh -T git@github.com` |
| 11 | Push Result | Output `git push` |
| 12 | GitHub Repository | File dan commit pada GitHub |
| 13 | Clone Result | File repository hasil clone |
| 14 | Negative Testing | Contoh error dan proses perbaikannya |

Tips screenshot:

- Pastikan command dan output terlihat.
- Jangan tampilkan private key.
- Jangan tampilkan access token atau credential.
- Gunakan screenshot terminal yang jelas dan tidak terpotong.

---

## 26. Cleanup

Jika praktik sudah selesai dan ingin menghapus environment lab:

```bash
cd ~
```

Periksa direktori:

```bash
ls -ld ~/git-branches-lab ~/team-workspace
```

Hapus direktori lokal:

```bash
rm -rf ~/git-branches-lab ~/team-workspace
```

**Peringatan:** Perintah ini menghapus direktori beserta seluruh isinya. Pastikan tidak ada pekerjaan penting yang belum disimpan.

Repository GitHub tidak ikut terhapus. Hapus secara terpisah melalui pengaturan repository jika memang sudah tidak diperlukan.

Jangan menghapus SSH key yang masih digunakan untuk repository atau pekerjaan lain.

---

## 27. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan praktik:

1. Mengapa developer menggunakan branch terpisah untuk pengembangan fitur?
2. Apa perbedaan local branch dan remote-tracking branch?
3. Apa fungsi HEAD dalam Git?
4. Mengapa perubahan pada feature branch tidak langsung terlihat di branch utama?
5. Apa perbedaan `git merge` dan `git push`?
6. Apa perbedaan `git fetch` dan `git pull`?
7. Mengapa SSH lebih praktis untuk autentikasi GitHub?
8. Apa perbedaan public key dan private key?
9. Apa yang dilakukan Git ketika menjalankan `git clone`?
10. Bagaimana Git membantu DevOps Engineer mengelola Infrastructure as Code?

---

## 28. Lab Completion Checklist

### Git Branch

- [ ] Repository berhasil dibuat.
- [ ] Branch baru berhasil dibuat.
- [ ] Berhasil berpindah branch.
- [ ] Perubahan berhasil dibuat pada feature branch.
- [ ] Commit berhasil dibuat.
- [ ] Commit history berhasil diperiksa.
- [ ] Memahami HEAD.
- [ ] Merge berhasil dilakukan.

### Remote Repository

- [ ] GitHub repository berhasil dibuat.
- [ ] Remote `origin` berhasil dikonfigurasi.
- [ ] SSH key berhasil dibuat atau disiapkan.
- [ ] Public key berhasil ditambahkan ke GitHub.
- [ ] SSH authentication berhasil.
- [ ] Push berhasil dilakukan.
- [ ] Pull berhasil dijalankan.
- [ ] Clone berhasil dilakukan.

### Troubleshooting

- [ ] Negative test branch.
- [ ] Negative test merge.
- [ ] Negative test remote.
- [ ] Negative test commit.
- [ ] Memahami troubleshooting SSH.

### Documentation

- [ ] Screenshot dikumpulkan.
- [ ] Command dan output dicatat.
- [ ] Reflection questions dijawab.
- [ ] README atau laporan lab disiapkan.

---

## 29. Lab Summary

Dalam lab ini, kita telah mempraktikkan Git Branch dan Remote Repository.

Konsep yang dipraktikkan:

1. Membuat dan mengelola branch.
2. Melakukan perubahan pada branch tertentu.
3. Membuat commit dan memeriksa history.
4. Memahami HEAD.
5. Menggabungkan branch.
6. Menghubungkan local repository dengan GitHub.
7. Menggunakan SSH untuk autentikasi.
8. Melakukan push dan pull.
9. Melakukan clone repository.
10. Melakukan troubleshooting.

**Final Workflow:**

```text
Create Repository
       |
       v
Create Feature Branch
       |
       v
Modify Application
       |
       v
Stage and Commit
       |
       v
Test Feature
       |
       v
Merge into Main
       |
       v
Configure Remote
       |
       v
SSH Authentication
       |
       v
Push to GitHub
       |
       v
Pull and Clone
```

**Status:** Not Started

**Next Step:** Execute the lab tasks and collect actual terminal outputs for GitHub documentation.

---

## 30. Source Notes

Materi lab disusun berdasarkan:

- KodeKloud Documentation — Git Branches and Remote Repositories.
- KodeKloud Video Transcript — Git Branches and Remote Repositories.

Catatan:
- Command dan konsep utama mengikuti materi KodeKloud.
- Nama branch `master` mengikuti contoh dokumentasi. Jika repository menggunakan `main`, sesuaikan command.
- Expected output merupakan contoh, bukan hasil aktual dari environment.
- SSH URL dan GitHub username harus diganti dengan informasi repository milik sendiri.