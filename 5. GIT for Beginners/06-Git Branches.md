
# Git Branches

> **Level:** Beginner  
> **Category:** Version Control / Git  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** Git Branches

## 1. TL;DR

- Git Branch merupakan pointer yang mengarah ke commit terakhir pada suatu branch.
- Branch memungkinkan developer bekerja pada fitur atau perbaikan tanpa mengubah production code secara langsung.
- Developer dapat memiliki branch masing-masing untuk mengisolasi pekerjaan.
- `git branch` digunakan untuk melihat dan membuat branch.
- `git checkout` digunakan untuk berpindah branch.
- `git checkout -b` digunakan untuk membuat branch sekaligus berpindah ke branch tersebut.
- `git branch -d` digunakan untuk menghapus branch.
- `HEAD` menunjukkan posisi saat ini dalam repository dan mengikuti branch yang sedang digunakan.

## 2. Prasyarat

Sebelum mempelajari Git Branches, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Direktori project yang dikelola Git |
| Commit | Snapshot perubahan yang disimpan dalam repository |
| Commit History | Riwayat commit dalam repository |
| Commit Hash | Identifier unik untuk setiap commit |
| Git Log | Command untuk melihat riwayat commit |
| HEAD | Reference yang menunjukkan posisi kerja saat ini |

Pastikan sudah memahami command berikut:

```bash
git init
git add
git commit
git log
```

## 3. Konsep Inti

### 3.1 Apa Itu Git Branch?

[Dokumentasi] Git Branch merupakan pointer yang mengarah ke commit terakhir pada branch tersebut.

Branch memungkinkan developer mengembangkan fitur baru, memperbaiki bug, atau melakukan eksperimen tanpa langsung mengubah production code.

Contoh:

Sebuah project memiliki branch utama:

```text
master
```

Kemudian developer ingin mengembangkan fitur signup.

Daripada mengubah production code secara langsung, developer membuat branch baru:

```text
feature/forward/signup
```

Developer dapat mengerjakan fitur tersebut secara terpisah.

Setelah pekerjaan selesai dan diuji, perubahan dapat digabungkan kembali ke branch utama.

### 3.2 Mengapa Git Branch Penting?

[Dokumentasi] Ketika developer baru bergabung dalam project, mereka sebaiknya tidak langsung melakukan perubahan pada production branch.

Branch menyediakan lingkungan kerja terpisah sehingga:

- Developer dapat mengerjakan fitur secara independen.
- Bug dapat diperbaiki tanpa mengganggu pekerjaan lain.
- Eksperimen dapat dilakukan tanpa mengubah branch utama.
- Production code tetap terjaga selama pekerjaan belum selesai.
- Perubahan dapat diperiksa sebelum digabungkan.

Contoh skenario:

| Developer | Branch | Pekerjaan |
|---|---|---|
| Main Team | master | Production code |
| Sarah | sarah | Menambahkan story kedua |
| Max | max | Menambahkan story ketiga |

Setiap developer bekerja pada branch masing-masing.

### 3.3 Default Branch

[Dokumentasi] Ketika repository Git diinisialisasi, default branch secara tradisional bernama `master`.

Dokumentasi dan transcript juga menyebutkan `main` sebagai nama default yang digunakan dalam contoh lain.

> [!NOTE]
> Nama default branch dapat berbeda bergantung pada konfigurasi Git. Repository dapat menggunakan `main` atau `master`.

### 3.4 Branch sebagai Pointer

[Dokumentasi] Branch bukan salinan lengkap project yang dibuat secara terpisah.

Branch pada dasarnya merupakan pointer yang menunjuk ke commit terakhir pada branch tersebut.

Misalnya, repository memiliki satu commit:

```text
A (master)
```

Kemudian dibuat branch Sarah:

```text
A (master, sarah)
```

Keduanya masih menunjuk ke commit yang sama.

Setelah Sarah membuat commit baru:

```text
A (master) ---- B (sarah)
```

Sekarang:

- `master` menunjuk ke commit A.
- `sarah` menunjuk ke commit B.
- Perubahan Sarah belum masuk ke master.

Hal ini menunjukkan bahwa setiap branch dapat berkembang secara independen.

### 3.5 Multiple Developers and Branches

[Dokumentasi] Dalam contoh KodeKloud, Sarah dan Max bekerja menggunakan branch yang berbeda.

Alurnya:

1. Repository awal memiliki branch `master`.
2. Sarah membuat branch `sarah`.
3. Sarah menambahkan story baru dan membuat commit.
4. Perubahan Sarah hanya masuk ke branch `sarah`.
5. Max kemudian membuat branch `max` dari `master`.
6. Max menambahkan story ketiga dan membuat commit.
7. Perubahan Max hanya masuk ke branch `max`.

Visualisasi:

```mermaid
gitGraph
    commit id: "Initial Commit"
    branch sarah
    checkout sarah
    commit id: "Sarah adds story"
    checkout main
    branch max
    checkout max
    commit id: "Max adds story"
```

> [!NOTE]
> Diagram menggambarkan skenario dua developer membuat branch dari commit awal yang sama. Nama branch utama dalam repository dapat berupa `master` atau `main`.

### 3.6 Essential Git Branch Commands

[Dokumentasi] KodeKloud memperkenalkan beberapa command utama untuk membuat dan mengelola branch.

#### A. Membuat Branch

Gunakan:

```bash
git branch sarah
```

Command ini membuat branch baru bernama `sarah`.

Namun, command tersebut tidak otomatis berpindah ke branch baru.

#### B. Berpindah Branch

Gunakan:

```bash
git checkout sarah
```

Command ini berpindah dari branch aktif ke branch `sarah`.

#### C. Membuat dan Berpindah Branch Sekaligus

Gunakan:

```bash
git checkout -b max
```

Command tersebut menggabungkan dua operasi:

```bash
git branch max
git checkout max
```

Dengan demikian, branch baru langsung aktif setelah dibuat.

#### D. Melihat Daftar Branch

Gunakan:

```bash
git branch
```

Contoh output:

```text
  master
* sarah
  max
```

Tanda `*` menunjukkan branch yang sedang aktif.

#### E. Menghapus Branch

Gunakan:

```bash
git branch -d sarah
```

Command ini menghapus branch lokal bernama `sarah`.

> [!WARNING]
> Git umumnya menolak penghapusan branch yang belum digabungkan jika penghapusan tersebut berpotensi menghilangkan pekerjaan. Periksa status dan commit terlebih dahulu.

### 3.7 Understanding HEAD

[Dokumentasi] `HEAD` menunjukkan posisi saat ini dalam Git repository.

HEAD menunjuk ke commit terakhir pada branch yang sedang digunakan.

Contoh:

```text
A ---- B ---- C
             ^
            HEAD
```

Jika kamu berpindah branch:

```bash
git checkout master
```

HEAD akan berpindah mengikuti branch `master`.

Contoh:

```text
A ---- B ---- C (sarah)
^
HEAD, master
```

Jika berpindah ke `sarah`:

```bash
git checkout sarah
```

HEAD akan mengikuti posisi terakhir branch `sarah`.

Dengan demikian, HEAD membantu Git mengetahui posisi kerja saat ini.

## 4. Diagram

### 4.1 Branch Workflow

```mermaid
flowchart TD
    A["Production Branch"] --> B["Create Feature Branch"]
    B --> C["Developer Works on Feature"]
    C --> D["Create Commits"]
    D --> E["Test Feature"]
    E --> F["Ready for Integration"]
    F --> G["Merge into Production Branch"]
```

### 4.2 Branch Pointer and HEAD

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"]
    B --> C["Commit C"]
    A -.-> D["master"]
    C -.-> E["sarah"]
    C -.-> F["HEAD"]
```

Diagram kedua merupakan ilustrasi posisi pointer branch dan HEAD. Branch menunjuk ke commit tertentu, sedangkan HEAD menunjukkan posisi kerja saat ini.

## 5. Cara Kerja / Alur

### 5.1 Membuat Branch Baru

```bash
git branch sarah
```

Branch `sarah` dibuat berdasarkan commit yang sedang menjadi posisi branch aktif.

### 5.2 Melihat Semua Branch

```bash
git branch
```

Command ini menampilkan daftar branch lokal.

### 5.3 Berpindah ke Branch

```bash
git checkout sarah
```

Setelah berpindah, commit baru akan dikembangkan pada branch `sarah`.

### 5.4 Membuat Branch Sekaligus Berpindah

```bash
git checkout -b max
```

Command ini membuat branch `max` dan langsung mengaktifkannya.

### 5.5 Membuat Commit pada Branch

Setelah berpindah branch, buat perubahan:

```bash
echo "New feature" > feature.txt
git add feature.txt
git commit -m "Add new feature"
```

Commit tersebut akan memperbarui branch yang sedang aktif.

### 5.6 Berpindah Kembali ke Branch Utama

```bash
git checkout master
```

Jika nama branch utama repository adalah `main`, gunakan:

```bash
git checkout main
```

Perubahan yang dibuat di branch lain tidak otomatis masuk ke branch utama.

### 5.7 Menghapus Branch

```bash
git branch -d sarah
```

Branch yang dihapus adalah pointer branch lokal, bukan berarti seluruh commit yang pernah dibuat langsung dihapus.

## 6. Cheat Sheet Command

```bash
# Melihat semua branch lokal
git branch

# Membuat branch baru
git branch sarah

# Berpindah ke branch yang sudah ada
git checkout sarah

# Membuat branch baru sekaligus berpindah
git checkout -b feature/signup

# Berpindah ke branch utama
git checkout main

# Melihat commit history
git log --oneline

# Menghapus branch lokal yang sudah aman dihapus
git branch -d sarah
```

## 7. Hands-on Lab

### Objective

Memahami pembuatan branch, perpindahan branch, dan isolasi perubahan antar-developer.

### Skenario

Kamu bekerja pada project dokumentasi infrastructure.

Tim memiliki tiga jalur pekerjaan:

- Main: dokumentasi utama.
- Sarah: monitoring documentation.
- Max: deployment documentation.

Setiap pekerjaan harus dilakukan pada branch masing-masing agar perubahan tidak langsung memengaruhi branch utama.

### Task 1 — Membuat Repository

```bash
mkdir git-branches-demo
cd git-branches-demo
git init

echo "# Infrastructure Project" > README.md
git add README.md
git commit -m "Initial infrastructure project"
```

### Task 2 — Membuat Branch Sarah

```bash
git branch sarah
git branch
```

Periksa daftar branch dan identifikasi tanda `*`.

### Task 3 — Berpindah ke Branch Sarah

```bash
git checkout sarah
git branch
```

Buat dokumentasi monitoring:

```bash
echo "# Monitoring Documentation" > monitoring.md
git add monitoring.md
git commit -m "Add monitoring documentation"
```

### Task 4 — Membuat Branch Max

Kembali ke branch utama:

```bash
git checkout main
```

Jika branch utama bernama `master`, gunakan nama tersebut.

Buat branch Max:

```bash
git checkout -b max
```

Buat dokumentasi deployment:

```bash
echo "# Deployment Documentation" > deployment.md
git add deployment.md
git commit -m "Add deployment documentation"
```

### Task 5 — Memeriksa Branch

```bash
git branch
git log --oneline
```

Periksa apakah branch Sarah dan Max memiliki commit masing-masing.

### Task 6 — Memeriksa Isolasi Perubahan

Berpindah ke branch utama:

```bash
git checkout main
```

Periksa file:

```bash
ls
```

Berpindah ke Sarah:

```bash
git checkout sarah
ls
```

Berpindah ke Max:

```bash
git checkout max
ls
```

Amati perbedaan file yang tersedia pada masing-masing branch.

## 8. Penerapan di Production

### 8.1 Feature Development

Developer membuat branch terpisah untuk mengembangkan fitur baru.

Contoh:

```text
feature/user-authentication
feature/payment-integration
feature/signup
```

### 8.2 Bug Fixing

Ketika ditemukan bug, developer dapat membuat branch khusus:

```text
fix/login-validation
fix/api-timeout
```

Perbaikan dapat dikembangkan dan diuji tanpa langsung mengubah production branch.

### 8.3 Team Collaboration

Dalam tim DevOps:

| Branch | Purpose |
|---|---|
| main | Production-ready code |
| develop | Integration development |
| feature/* | Pengembangan fitur |
| bugfix/* | Perbaikan bug |
| hotfix/* | Perbaikan mendesak |

[Tambahan] Struktur branch di atas merupakan salah satu contoh pola yang digunakan tim. Tidak semua organisasi menggunakan pola yang sama.

### 8.4 CI/CD Integration

[Tambahan] Branch dapat digunakan sebagai pemicu pipeline CI/CD.

Contoh alur:

```mermaid
flowchart TD
    A["Developer Creates Feature Branch"] --> B["Push Changes"]
    B --> C["CI Pipeline"]
    C --> D["Build and Test"]
    D --> E["Code Review"]
    E --> F["Merge to Main"]
    F --> G["Production Deployment"]
```

## 9. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| Direct work on main | Sederhana | Risiko mengganggu production code | Eksperimen pribadi yang sangat kecil |
| Feature Branch | Perubahan terisolasi | Perlu pengelolaan branch | Pengembangan fitur |
| Bugfix Branch | Memisahkan perbaikan bug | Menambah jumlah branch | Perbaikan bug |
| Hotfix Branch | Memisahkan perbaikan mendesak | Memerlukan proses integrasi | Production incident |

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Branch tidak ditemukan | Nama branch salah atau belum dibuat | Periksa `git branch` |
| Tidak dapat berpindah branch | Ada perubahan lokal yang belum diselesaikan | Periksa `git status` |
| Branch tidak muncul | Branch dibuat di repository berbeda | Periksa direktori repository |
| Branch tidak memiliki perubahan baru | Belum ada commit pada branch tersebut | Buat perubahan dan commit |
| Gagal menghapus branch | Branch belum digabungkan | Periksa commit dan status branch |

## 11. Glossary

| Term | Meaning |
|---|---|
| Branch | Pointer ke commit terakhir pada jalur pekerjaan |
| Main | Nama branch utama yang umum digunakan |
| Master | Nama branch utama yang digunakan dalam contoh Git lama |
| Feature Branch | Branch untuk mengembangkan fitur |
| HEAD | Reference posisi kerja saat ini |
| Checkout | Operasi berpindah branch atau memperbarui Working Tree |
| Branch Pointer | Reference yang menunjuk ke commit tertentu |
| Production Branch | Branch yang menjadi acuan kode production |

## 12. Yang Saya Pelajari

- Saya memahami fungsi Git Branch untuk memisahkan pekerjaan.
- Saya memahami branch sebagai pointer ke commit.
- Saya dapat membuat dan melihat branch.
- Saya dapat berpindah antar-branch.
- Saya memahami fungsi HEAD ketika berpindah branch.
- Saya memahami bagaimana branch membantu kolaborasi developer.

## 13. Checklist

- [ ] Memahami konsep Git Branch.
- [ ] Memahami alasan menggunakan branch.
- [ ] Memahami branch sebagai pointer.
- [ ] Dapat menjalankan `git branch`.
- [ ] Dapat menjalankan `git checkout`.
- [ ] Dapat menjalankan `git checkout -b`.
- [ ] Dapat menjalankan `git branch -d`.
- [ ] Memahami HEAD.
- [ ] Memahami isolasi perubahan antar-branch.
- [ ] Memahami penerapan branch dalam kolaborasi tim.

## 14. Referensi

- [KodeKloud — Git for Beginners: Git Branches](https://learn.kodekloud.com/user/courses/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/b8fc40dc-f319-45a0-a0be-463e9f21281e)
- [Git Documentation — git branch](https://git-scm.com/docs/git-branch)
- [Git Documentation — git checkout](https://git-scm.com/docs/git-checkout)
