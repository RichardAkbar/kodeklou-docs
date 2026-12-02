
# Pushing to Remote Repositories

> **Level:** Beginner  
> **Category:** Version Control / Git  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** Pushing to Remote Repositories  
> **Course:** [Git for Beginners](https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/681c5152-7160-4d80-9b39-3a6248937daa)

---

## 1. TL;DR

- `git push` digunakan untuk mengirimkan commit lokal ke Remote Repository.
- Command `git push` menerima dua argumen utama: remote alias dan nama branch.
- `origin` merupakan alias umum untuk Remote Repository.
- Branch seperti `main` atau `master` menentukan branch lokal yang akan dikirim.
- Git memeriksa commit lokal yang belum dikirim ke remote.
- Developer lain yang memiliki akses ke remote dapat mengambil perubahan yang sudah di-push.
- Sebelum push, pastikan kondisi branch lokal sudah sesuai dengan remote agar mengurangi risiko konflik.

## 2. Prasyarat

Sebelum mempelajari Git Push, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Local Repository | Repository Git yang berada di komputer lokal |
| Remote Repository | Repository Git yang di-host pada platform seperti GitHub |
| Remote Alias | Nama pendek untuk mengidentifikasi remote, biasanya `origin` |
| Branch | Jalur pengembangan yang menunjuk ke rangkaian commit |
| Commit | Snapshot perubahan yang disimpan dalam Git |
| Git Remote | Konfigurasi koneksi antara repository lokal dan remote |
| Git Push | Mengirim commit lokal ke Remote Repository |

Materi sebelumnya yang perlu dipahami:

- Initialize a Git Repository
- Git Commit
- Git Branches
- Git Merging Branches
- Initialize Remote Repositories

## 3. Konsep Inti

### 3.1 What is Git Push?

[Dokumentasi] Git Push digunakan untuk melakukan sinkronisasi perubahan dari Local Repository ke Remote Repository.

[Transcript] Ketika developer membuat commit baru secara lokal, commit tersebut belum otomatis tersedia di remote repository.

Git Push digunakan untuk mengirimkan commit baru tersebut ke remote.

**Mengapa Git Push diperlukan?**

Bayangkan kamu mengembangkan aplikasi pada laptop.

Kamu sudah membuat beberapa perubahan dan menyimpannya menggunakan Git Commit.

Namun, developer lain belum bisa mengambil commit tersebut dari GitHub karena perubahan masih berada di komputer lokal.

Dengan `git push`, perubahan yang sudah di-commit dapat dikirim ke remote repository sehingga developer lain dapat mengaksesnya.

### 3.2 Git Push Command Structure

[Dokumentasi] Struktur dasar command:

```bash
git push <remote-alias> <branch-name>
```

Contoh:

```bash
git push origin master
```

[Transcript] Command ini menerima dua argumen utama:

1. Alias remote repository.
2. Nama branch yang sedang digunakan.

Penjelasan:

| Component | Function |
|---|---|
| `git push` | Mengirimkan commit ke remote |
| `origin` | Alias remote repository |
| `master` | Nama branch yang akan dikirim |

Jika branch yang digunakan adalah `main`, command menjadi:

```bash
git push origin main
```

> [!NOTE]
> Materi video menggunakan branch `master` sebagai default branch. Nama branch sebenarnya dapat berupa `main`, `master`, atau nama lain sesuai konfigurasi repository.

### 3.3 How Git Push Works

[Dokumentasi] Git memeriksa apakah terdapat commit baru pada Local Repository yang belum dikirim ke Remote Repository.

Jika ada commit baru, Git akan mentransfer data tersebut ke remote.

[Transcript] Setelah push berhasil, developer lain yang memiliki akses ke remote repository dapat mengambil perubahan terbaru.

Contoh kondisi sebelum push:

```text
Local Repository:

A --- B --- C  main

Remote Repository:

A --- B  main
```

Penjelasan:

- `A` dan `B` sudah tersedia pada local dan remote.
- `C` merupakan commit baru yang hanya tersedia secara lokal.
- Remote belum memiliki commit `C`.

Setelah menjalankan:

```bash
git push origin main
```

Kondisinya menjadi:

```text
Local Repository:

A --- B --- C  main

Remote Repository:

A --- B --- C  main
```

Sekarang remote sudah memiliki commit `C`.

### 3.4 Local Repository vs Remote Repository

| Aspek | Local Repository | Remote Repository |
|---|---|---|
| Lokasi | Komputer developer | Server atau platform hosting |
| Commit baru | Dibuat secara lokal | Diterima setelah push |
| Akses | Developer lokal | Developer yang memiliki akses |
| Sinkronisasi | Menggunakan Git | Menggunakan Git |

### 3.5 Push and Collaboration

[Transcript] Setelah commit berhasil dikirim ke remote, developer lain yang memiliki akses dapat mengambil perubahan terbaru tersebut.

Contoh workflow:

1. Developer A mengembangkan fitur.
2. Developer A membuat commit.
3. Developer A menjalankan Git Push.
4. Remote Repository menerima commit.
5. Developer B dapat mengambil perubahan terbaru.

Remote Repository menjadi tempat berbagi perubahan antaranggota tim.

---

## 4. Diagram

### 4.1 Git Push Workflow

```mermaid
flowchart TD
    A["Developer"] --> B["Local Repository"]
    B --> C["Create Changes"]
    C --> D["Git Commit"]
    D --> E["git push origin main"]
    E --> F["Remote Repository"]
    F --> G["GitHub"]
    G --> H["Other Developers Can Fetch Changes"]
```

Cara membaca:

1. Developer melakukan perubahan pada project lokal.
2. Perubahan disimpan sebagai commit.
3. Developer menjalankan `git push`.
4. Git mengirimkan commit ke remote.
5. Developer lain dapat mengambil perubahan dari remote.

### 4.2 Before and After Push

Sebelum push:

```text
LOCAL                       REMOTE

A --- B --- C               A --- B
            ^
         New Commit
```

Sesudah push:

```text
LOCAL                       REMOTE

A --- B --- C               A --- B --- C
```

Commit `C` sekarang tersedia pada kedua repository.

---

## 5. Cara Kerja / Alur

Berikut urutan umum ketika mengirimkan perubahan lokal ke remote repository.

### Step 1 — Make Changes

Developer melakukan perubahan pada file project.

Contoh:

```bash
echo "New feature" >> app.txt
```

### Step 2 — Stage Changes

Masukkan perubahan ke staging area:

```bash
git add app.txt
```

### Step 3 — Create Commit

Simpan perubahan sebagai commit:

```bash
git commit -m "Add new feature"
```

### Step 4 — Push to Remote

Kirim commit ke remote repository:

```bash
git push origin main
```

### Step 5 — Verify Remote

Periksa repository pada GitHub atau platform hosting lainnya.

Pastikan commit yang baru dibuat sudah tersedia pada remote.

> [!NOTE]
> Langkah membuat perubahan, staging, dan commit merupakan bagian dari workflow Git sebelumnya. Fokus lesson ini adalah proses push.

---

## 6. Cheat Sheet Command

```bash
# Memeriksa branch aktif
git branch

# Memeriksa status repository
git status

# Memeriksa konfigurasi remote
git remote -v

# Menambahkan perubahan ke staging area
git add .

# Membuat commit
git commit -m "Commit message"

# Mengirim commit main ke remote origin
git push origin main

# Mengirim commit master ke remote origin
git push origin master

# Mengambil perubahan remote sebelum melakukan push
# [Tambahan] Detail pull dipelajari pada lesson terpisah
git pull origin main
```

### Penjelasan Command

| Command | Fungsi |
|---|---|
| `git push origin main` | Mengirim commit branch main ke remote origin |
| `git push origin master` | Mengirim commit branch master ke remote origin |
| `git remote -v` | Memeriksa URL remote |
| `git status` | Memeriksa kondisi working tree |
| `git branch` | Melihat branch lokal |
| `git pull origin main` | Mengambil dan mengintegrasikan perubahan dari remote main |

---

## 7. Hands-on Lab

### Lab Objective

Mempraktikkan proses mengirimkan commit lokal ke GitHub menggunakan Git Push.

### Environment

- Windows / Linux
- Git
- GitHub Account
- Local Git Repository
- Remote GitHub Repository

### Scenario

Developer memiliki project lokal yang sudah terhubung dengan GitHub.

Developer membuat perubahan baru dan ingin mengirimkan perubahan tersebut ke remote repository agar dapat diakses oleh anggota tim lainnya.

### Step 1 — Check Local Repository

```bash
git status
git branch
git remote -v
```

Pastikan:

- Repository sudah diinisialisasi.
- Branch aktif adalah `main`.
- Remote `origin` sudah dikonfigurasi.

### Step 2 — Create a New File

```bash
echo "Git Push Practice" > push-demo.txt
```

### Step 3 — Stage and Commit

```bash
git add push-demo.txt
git commit -m "Add push demonstration"
```

### Step 4 — Push to GitHub

```bash
git push origin main
```

### Step 5 — Verify on GitHub

Buka repository GitHub.

Periksa apakah file berikut sudah tersedia:

```text
push-demo.txt
```

Periksa juga commit history pada GitHub.

### Expected Result

- Push berhasil.
- File `push-demo.txt` tersedia pada GitHub.
- Commit `Add push demonstration` muncul di remote repository.

---

## 8. Penerapan di Production

Git Push merupakan bagian penting dari workflow pengembangan aplikasi dan DevOps.

### Contoh Workflow Tim

Sebuah tim mengembangkan aplikasi menggunakan GitHub sebagai remote repository.

| Role | Aktivitas |
|---|---|
| Developer | Mengembangkan source code |
| Developer | Membuat commit |
| Developer | Melakukan push ke remote |
| Reviewer | Memeriksa perubahan |
| DevOps Engineer | Mengelola integrasi CI/CD |
| CI/CD Pipeline | Menjalankan build dan testing sesuai trigger |

### Git Push dalam CI/CD

[Tambahan] Dalam praktik industri, push ke repository dapat memicu automation workflow.

Contohnya:

```mermaid
flowchart TD
    A["Developer Changes Code"] --> B["Git Commit"]
    B --> C["git push"]
    C --> D["GitHub Repository"]
    D --> E["CI/CD Trigger"]
    E --> F["Build"]
    F --> G["Automated Tests"]
    G --> H["Security Scan"]
    H --> I["Deployment"]
```

Contoh tools:

- GitHub Actions
- Jenkins
- GitLab CI/CD
- Argo CD

Perlu dipahami bahwa Git Push sendiri tidak otomatis melakukan deployment. Deployment terjadi jika terdapat CI/CD automation yang dikonfigurasi untuk merespons perubahan repository.

---

## 9. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| Git Push | Mengirim commit lokal ke remote | Memerlukan akses dan autentikasi | Membagikan commit kepada tim |
| Git Fetch | Mengambil informasi dan commit dari remote tanpa langsung menggabungkan ke branch aktif | Perubahan belum otomatis masuk ke working branch | Memeriksa perubahan remote |
| Git Pull | Mengambil dan mengintegrasikan perubahan remote | Dapat menghasilkan merge conflict | Memperbarui branch lokal |
| Pull Request | Mendukung code review dan approval | Membutuhkan proses review tambahan | Kolaborasi tim sebelum integrasi |

> [!NOTE]
> Fetch, Pull, dan Pull Request merupakan konsep tambahan yang akan dipelajari lebih lanjut.

---

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `fatal: 'origin' does not appear to be a git repository` | Remote origin belum dikonfigurasi | Periksa `git remote -v` |
| `src refspec main does not match any` | Branch main tidak tersedia atau belum memiliki commit | Periksa branch dan commit |
| `Authentication failed` | Autentikasi GitHub gagal | Periksa Git Credential Manager |
| `Permission denied` | Tidak memiliki akses push | Periksa permission repository |
| `rejected (fetch first)` | Remote memiliki perubahan yang belum ada di lokal | Sinkronkan perubahan remote terlebih dahulu |
| `non-fast-forward` | Remote branch memiliki commit yang belum terdapat di local branch | Integrasikan perubahan remote sebelum push |

### Additional Troubleshooting Commands

```bash
# Memeriksa branch lokal
git branch

# Memeriksa remote
git remote -v

# Memeriksa commit lokal
git log --oneline

# Memeriksa status
git status

# Mengambil informasi terbaru dari remote
# [Tambahan]
git fetch origin

# Mengambil dan mengintegrasikan perubahan remote
# [Tambahan]
git pull origin main
```

> [!WARNING]
> Jangan langsung menggunakan `git push --force` ketika push ditolak. Force push dapat menimpa riwayat remote dan mengganggu pekerjaan anggota tim lainnya.

---

## 11. Glossary

| Term | Definition |
|---|---|
| Git Push | Mengirim commit lokal ke remote repository |
| Local Repository | Repository yang berada pada komputer developer |
| Remote Repository | Repository yang di-host secara remote |
| Origin | Alias umum remote repository |
| Branch | Jalur pengembangan dalam Git |
| Commit | Snapshot perubahan yang disimpan Git |
| Synchronization | Proses menyelaraskan perubahan antarrepository |
| Fetch | Mengambil data dari remote |
| Pull | Mengambil dan mengintegrasikan perubahan remote |
| CI/CD | Automation untuk build, test, dan deployment |

---

## 12. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git Push digunakan untuk mengirimkan commit lokal ke remote repository.
2. Git Push menerima alias remote dan nama branch.
3. `origin` merupakan alias umum untuk remote repository.
4. Commit lokal yang belum di-push belum tersedia pada remote.
5. Setelah push berhasil, developer lain yang memiliki akses dapat mengambil perubahan tersebut.
6. Repository lokal dan remote perlu dikelola agar tetap sinkron.

---

## 13. Checklist

- [ ] Memahami fungsi Git Push.
- [ ] Memahami struktur `git push`.
- [ ] Memahami remote alias `origin`.
- [ ] Memahami branch sebagai target push.
- [ ] Memahami perbedaan local dan remote commit.
- [ ] Memahami workflow commit dan push.
- [ ] Memahami bagaimana developer lain mengambil perubahan.
- [ ] Mempraktikkan Git Push ke GitHub.
- [ ] Memverifikasi perubahan di GitHub.
- [ ] Memahami error umum ketika push.

---

## 14. Referensi

### KodeKloud

- [Pushing to Remote Repositories — Documentation](https://notes.kodekloud.com/)
- [Pushing to Remote Repositories — Video Lesson](https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/681c5152-7160-4d80-9b39-3a6248937daa)
- [Pushing to Remote Repositories — Practice Lab](https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/6be6dbca-63f7-48e2-96d5-7cd5e8af037c)

### Official Documentation

- [Git Push Documentation](https://git-scm.com/docs/git-push)
- [GitHub Documentation](https://docs.github.com/)
