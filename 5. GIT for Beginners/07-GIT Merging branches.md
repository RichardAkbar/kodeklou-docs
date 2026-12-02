
# Git Merging Branches

> **Level:** Beginner  
> **Category:** Version Control / Git  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** GIT Merging branches  
> **Course:** [Git for Beginners](https://learn.kodekloud.com/user/courses/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/30180df2-3a58-4fec-b79d-0df9d4306444)

---

## 1. TL;DR

- Git Merge digunakan untuk menggabungkan perubahan dari satu branch ke branch lainnya.
- Sebelum melakukan merge, pindah terlebih dahulu ke branch tujuan.
- `git merge <branch-name>` menggabungkan branch yang disebutkan ke branch aktif.
- Fast-forward merge memindahkan pointer branch ke commit yang lebih baru tanpa membuat merge commit.
- No-fast-forward merge menghasilkan merge commit yang memiliki dua parent commit.
- Setelah merge berhasil, branch tujuan memiliki perubahan dari feature branch.

## 2. Prasyarat

Sebelum mempelajari Git Merging Branches, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat Git menyimpan dan mengelola riwayat perubahan |
| Commit | Snapshot perubahan yang disimpan dalam Git |
| Branch | Pointer yang menunjuk ke commit tertentu |
| HEAD | Referensi yang menunjukkan posisi kerja saat ini |
| Git Checkout | Command untuk berpindah branch |
| Git Merge | Command untuk menggabungkan perubahan antarbranch |

Materi sebelumnya yang perlu dipahami:

- Git Initialize Repository
- Git Commit
- Git Log
- Git Branches

## 3. Konsep Inti

### 3.1 What is Git Merge?

[Dokumentasi] Git Merge adalah proses menggabungkan perubahan dari satu branch ke branch lainnya.

Contohnya, ketika developer mengembangkan fitur baru, pekerjaan dilakukan pada branch terpisah seperti:

```text
feature/sign-up
```

Setelah fitur selesai dikembangkan dan diuji, perubahan tersebut perlu diintegrasikan ke branch utama, misalnya `main` atau `master`.

[Transcript] Merge dilakukan menggunakan command `git merge`.

**Mengapa Git Merge diperlukan?**

Dalam pengembangan aplikasi, developer biasanya bekerja pada branch berbeda agar perubahan tidak langsung memengaruhi branch utama.

Ketika fitur sudah selesai dan siap digunakan, perubahan tersebut perlu digabungkan agar branch utama memiliki hasil pengembangan terbaru.

### 3.2 Merge Target dan Source Branch

Sebelum melakukan merge, penting memahami perbedaan kedua branch:

| Istilah | Fungsi |
|---|---|
| Current Branch | Branch yang sedang aktif dan menerima hasil merge |
| Source Branch | Branch yang perubahannya ingin digabungkan |
| Target Branch | Branch tujuan tempat perubahan akan diintegrasikan |

Contoh:

```bash
git checkout main
git merge feature/sign-up
```

Penjelasan:

1. `git checkout main` memindahkan posisi kerja ke branch `main`.
2. `git merge feature/sign-up` mengambil perubahan dari `feature/sign-up`.
3. Perubahan tersebut diintegrasikan ke branch aktif, yaitu `main`.

**Hal penting:** Git Merge menerima nama branch sumber, bukan nama branch tujuan. Branch aktif menjadi tujuan merge.

### 3.3 Why Update Before Merging?

[Dokumentasi] Sebelum melakukan merge, pastikan repository lokal sudah up-to-date untuk meminimalkan kemungkinan merge conflict.

Tujuannya adalah memastikan perubahan yang akan digabungkan didasarkan pada kondisi repository terbaru.

Materi tidak menjelaskan secara rinci proses `git pull`, remote repository, atau penanganan merge conflict.

### 3.4 Types of Git Merge

[Dokumentasi] Git mendukung dua jenis merge yang dibahas dalam materi:

1. Fast-forward Merge
2. No-fast-forward Merge

Keduanya memiliki cara berbeda dalam membentuk riwayat commit.

---

## 4. Fast-forward Merge

### 4.1 What is Fast-forward Merge?

[Dokumentasi] Fast-forward merge terjadi ketika branch yang sedang aktif tidak memiliki commit tambahan dibandingkan branch yang ingin digabungkan.

[Transcript] Git akan mencoba menggunakan fast-forward merge terlebih dahulu karena merupakan pilihan yang paling sederhana.

Pada kondisi ini, Git tidak perlu membuat commit merge baru. Git cukup memindahkan pointer branch aktif ke commit terbaru pada feature branch.

### 4.2 Fast-forward Workflow

Contoh kondisi awal:

```text
A --- B  main
       \
        C --- D  feature/sign-up
```

Penjelasan:

- `A` dan `B` merupakan commit yang dimiliki kedua branch.
- `feature/sign-up` memiliki commit tambahan `C` dan `D`.
- `main` belum memiliki commit tambahan setelah `B`.
- Oleh karena itu, Git dapat melakukan fast-forward.

Setelah merge:

```text
A --- B --- C --- D  main
                   ^
                   feature/sign-up
```

Sekarang `main` menunjuk ke commit `D`.

Tidak ada merge commit baru yang dibuat.

### 4.3 Fast-forward Command

Pindah ke branch tujuan:

```bash
git checkout main
```

Gabungkan feature branch:

```bash
git merge feature/sign-up
```

### 4.4 Characteristics

| Karakteristik | Fast-forward Merge |
|---|---|
| Membuat merge commit baru | Tidak |
| Memindahkan pointer branch | Ya |
| Mempertahankan commit feature | Ya |
| Kondisi umum | Branch tujuan berada di belakang source branch pada jalur commit yang sama |
| Riwayat commit | Linear |

### 4.5 When to Use?

Fast-forward merge cocok ketika:

- Branch utama belum memiliki commit tambahan sejak feature branch dibuat.
- Perubahan feature branch dapat langsung diintegrasikan.
- Tim menginginkan riwayat commit yang linear dan sederhana.

---

## 5. No-fast-forward Merge

### 5.1 What is No-fast-forward Merge?

[Dokumentasi] No-fast-forward merge terjadi dalam skenario ketika branch utama memiliki commit unik yang tidak terdapat pada feature branch.

[Transcript] Jika branch aktif memiliki commit tambahan yang tidak dimiliki branch yang ingin digabungkan, Git akan melakukan merge dengan membuat merge commit baru.

Merge commit tersebut memiliki dua parent commit:

1. Parent dari branch aktif.
2. Parent dari branch yang digabungkan.

### 5.2 No-fast-forward Workflow

Contoh kondisi awal:

```text
          C --- D  feature/sign-up
         /
A --- B
       \
        E --- F  main
```

Penjelasan:

- `A` dan `B` merupakan riwayat commit bersama.
- Feature branch memiliki commit `C` dan `D`.
- Main memiliki commit unik `E` dan `F`.
- Kedua branch memiliki perubahan yang berbeda.

Git tidak bisa hanya memindahkan pointer `main` ke `D`, karena hal tersebut akan mengabaikan commit `E` dan `F`.

Git perlu mengintegrasikan kedua riwayat tersebut.

Setelah merge:

```text
          C --- D
         /       \
A --- B           M  main
       \         /
        E --- F
```

Keterangan:

- `C` dan `D` merupakan commit feature branch.
- `E` dan `F` merupakan commit unik main.
- `M` merupakan merge commit.
- Merge commit memiliki dua parent commit.

### 5.3 Merge Commit

[Dokumentasi] Merge commit mencatat proses integrasi dua branch.

Berbeda dengan commit biasa yang umumnya memiliki satu parent, merge commit dalam skenario ini memiliki dua parent.

Contoh:

```bash
git log --oneline --graph --all
```

Contoh output:

```text
*   abc1234 Merge branch 'feature/sign-up'
|\
| * def5678 Add signup validation
| * ghi9012 Create signup form
* | jkl3456 Update application configuration
|/
* mno7890 Initial application setup
```

Output tersebut menunjukkan bahwa dua jalur pengembangan telah digabungkan.

### 5.4 Characteristics

| Karakteristik | No-fast-forward Merge |
|---|---|
| Membuat merge commit | Ya |
| Memiliki dua parent commit | Ya, pada merge dua branch |
| Menggabungkan dua jalur riwayat | Ya |
| Riwayat commit | Menampilkan struktur percabangan |
| Tujuan | Mencatat integrasi branch secara eksplisit |

### 5.5 When to Use?

No-fast-forward merge berguna ketika:

- Kedua branch memiliki commit unik.
- Perubahan dikembangkan secara paralel.
- Tim ingin mempertahankan catatan integrasi branch.
- Riwayat pengembangan perlu menunjukkan kapan sebuah fitur digabungkan.

---

## 6. Diagram Perbandingan

### Fast-forward Merge

```mermaid
flowchart TD
    A["A: Initial Commit"] --> B["B: Common Commit"]
    B --> C["C: Feature Commit"]
    C --> D["D: Feature Commit"]
    D --> E["main moves to D"]
```

Ciri utama:

- Tidak ada merge commit baru.
- Pointer branch utama bergerak ke commit terbaru.
- Riwayat commit tetap linear.

### No-fast-forward Merge

```mermaid
flowchart TD
    A["A: Initial Commit"] --> B["B: Common Commit"]
    B --> C["C: Feature Commit"]
    C --> D["D: Feature Commit"]
    B --> E["E: Main Commit"]
    E --> F["F: Main Commit"]
    D --> G["M: Merge Commit"]
    F --> G
```

Ciri utama:

- Dua jalur commit digabungkan.
- Git membuat merge commit.
- Merge commit memiliki dua parent.

---

## 7. Cara Kerja / Alur Git Merge

Berikut workflow umum untuk mengintegrasikan feature branch ke branch utama:

```mermaid
flowchart TD
    A["Create Feature Branch"] --> B["Develop Feature"]
    B --> C["Test Feature"]
    C --> D{"Feature Ready?"}
    D -->|No| B
    D -->|Yes| E["Update Local Repository"]
    E --> F["Checkout Main"]
    F --> G["Git Merge Feature Branch"]
    G --> H{"Merge Successful?"}
    H -->|No| I["Investigate Merge Conflict"]
    I --> J["Resolve and Complete Merge"]
    H -->|Yes| K["Verify Integrated Changes"]
    J --> K
    K --> L["Main Contains Feature Changes"]
```

### Penjelasan Workflow

1. Developer membuat feature branch.
2. Developer mengembangkan fitur secara terpisah.
3. Fitur diuji sebelum diintegrasikan.
4. Repository lokal diperbarui.
5. Developer berpindah ke branch utama.
6. Git Merge dijalankan.
7. Git menentukan apakah fast-forward dapat dilakukan atau merge commit diperlukan.
8. Developer memverifikasi hasil integrasi.

> [!NOTE]
> Diagram ini menggambarkan workflow pengembangan secara umum. Materi utama KodeKloud berfokus pada proses merge dan kedua jenis merge, bukan detail pengujian, remote synchronization, atau penanganan konflik.

---

## 8. Cheat Sheet Command

```bash
# Melihat daftar branch lokal
git branch

# Melihat branch yang sedang aktif
git status

# Berpindah ke branch utama
git checkout main

# Berpindah ke branch master
git checkout master

# Menggabungkan feature branch ke branch aktif
git merge feature/sign-up

# Melihat riwayat commit dalam format ringkas
git log --oneline

# Melihat riwayat commit dalam bentuk graph
git log --oneline --graph --all

# Memperbarui branch lokal dari remote repository
# [Tambahan] Memerlukan konfigurasi remote
git pull
```

### Catatan Command

| Command | Fungsi |
|---|---|
| `git checkout main` | Berpindah ke branch main |
| `git merge feature/sign-up` | Menggabungkan feature branch ke branch aktif |
| `git log --oneline` | Melihat commit history |
| `git log --oneline --graph --all` | Melihat struktur percabangan dan merge |
| `git pull` | Mengambil dan mengintegrasikan perubahan dari remote |

---

## 9. Hands-on Lab

### Lab Objective

Mempraktikkan proses penggabungan branch menggunakan dua skenario:

1. Fast-forward merge.
2. No-fast-forward merge.

### Lab Environment

- Operating System: Windows / Linux
- Git: Installed
- Terminal: PowerShell / Git Bash / Linux Terminal

### Lab 1 — Fast-forward Merge

Skenario:

Developer membuat feature branch dan menambahkan fitur signup. Branch utama tidak menerima commit tambahan selama pengembangan fitur.

Buat repository:

```bash
mkdir git-merge-lab
cd git-merge-lab
git init -b main
```

Buat initial commit:

```bash
echo "Application Version 1.0" > app.txt
git add app.txt
git commit -m "Initial application setup"
```

Buat feature branch:

```bash
git checkout -b feature/sign-up
```

Tambahkan fitur:

```bash
echo "Signup Feature" >> app.txt
git add app.txt
git commit -m "Add signup feature"
```

Kembali ke main:

```bash
git checkout main
```

Lakukan merge:

```bash
git merge feature/sign-up
```

Periksa hasil:

```bash
git log --oneline --graph --all
cat app.txt
```

Expected result:

- Main memiliki perubahan signup.
- Fast-forward dapat dilakukan.
- Tidak ada merge commit baru.

### Lab 2 — No-fast-forward Merge

Skenario:

Selama developer mengembangkan signup, developer lain juga membuat perubahan pada branch utama.

Buat branch fitur baru:

```bash
git checkout -b feature/dashboard
```

Tambahkan dashboard:

```bash
echo "Dashboard Feature" >> app.txt
git add app.txt
git commit -m "Add dashboard feature"
```

Kembali ke main:

```bash
git checkout main
```

Tambahkan perubahan unik pada main:

```bash
echo "Application Configuration Update" >> app.txt
git add app.txt
git commit -m "Update application configuration"
```

Sekarang lakukan merge:

```bash
git merge feature/dashboard
```

Git akan membuat merge commit jika kedua branch memiliki commit unik dan perubahan dapat digabungkan tanpa konflik.

Periksa hasil:

```bash
git log --oneline --graph --all
cat app.txt
```

Expected result:

- Main memiliki perubahan dashboard.
- Main tetap mempertahankan konfigurasi yang dibuat sebelumnya.
- Merge commit mencatat integrasi kedua jalur commit.

> [!IMPORTANT]
> Lab ini merupakan contoh tambahan untuk mempraktikkan konsep. Perilaku aktual merge bergantung pada struktur commit dan kemungkinan konflik.

---

## 10. Penerapan di Production

Git Merge merupakan bagian penting dari software development workflow.

Contoh workflow dalam tim:

| Role | Tanggung Jawab |
|---|---|
| Developer | Mengembangkan fitur pada feature branch |
| Tester / QA | Menguji perubahan sebelum integrasi |
| Senior Developer | Melakukan code review |
| DevOps Engineer | Mendukung CI/CD workflow dan integrasi repository |
| Release Engineer | Mengelola proses release |

### Contoh Production Workflow

Sebuah tim mengembangkan aplikasi e-commerce.

Branch yang digunakan:

```text
main
feature/user-registration
feature/payment
feature/product-catalog
```

Setiap developer bekerja pada branch masing-masing.

Setelah fitur selesai dan lolos pengujian, perubahan diintegrasikan ke branch tujuan melalui merge.

Dalam praktik industri modern, proses tersebut sering dilakukan melalui Pull Request atau Merge Request pada GitHub, GitLab, atau platform sejenis.

[Tambahan] Git Merge juga dapat menjadi bagian dari CI/CD workflow, ketika pipeline menjalankan automated tests dan pemeriksaan kualitas sebelum perubahan diintegrasikan.

---

## 11. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| Fast-forward Merge | Riwayat linear dan sederhana | Tidak membuat catatan merge commit | Feature branch berada di belakang target branch pada jalur commit yang sama |
| No-fast-forward Merge | Mempertahankan catatan integrasi branch | Riwayat lebih bercabang | Tim ingin mencatat integrasi fitur secara eksplisit |
| Squash Merge | Menggabungkan perubahan menjadi satu commit | Riwayat commit individual branch tidak dipertahankan pada target | Pull Request dengan banyak commit kecil |
| Rebase | Membuat ulang commit di atas basis terbaru sehingga riwayat dapat linear | Mengubah commit history dan hash | Merapikan riwayat branch sebelum integrasi |

> [!NOTE]
> Squash Merge dan Rebase merupakan materi tambahan. Keduanya tidak dibahas secara mendalam dalam lesson ini.

---

## 12. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `Already up to date` | Tidak ada perubahan baru yang perlu digabungkan | Periksa commit history |
| `Not something we can merge` | Nama branch salah atau tidak ditemukan | Periksa `git branch` |
| `CONFLICT` | Perubahan pada kedua branch saling bertentangan | Periksa file yang konflik dan selesaikan konflik |
| `fatal: refusing to merge unrelated histories` | Kedua branch memiliki riwayat yang tidak berhubungan | Periksa struktur repository sebelum menggabungkan |
| Merge tidak membuat commit baru | Git melakukan fast-forward | Periksa graph commit |
| Merge commit tidak muncul seperti yang diharapkan | Struktur commit memungkinkan fast-forward | Periksa hubungan kedua branch |

---

## 13. Glossary

| Term | Definition |
|---|---|
| Git Merge | Proses menggabungkan perubahan antarbranch |
| Fast-forward Merge | Merge dengan memindahkan pointer branch tanpa membuat merge commit baru |
| No-fast-forward Merge | Merge yang menghasilkan merge commit |
| Merge Commit | Commit yang mengintegrasikan dua jalur riwayat |
| Parent Commit | Commit sebelumnya yang menjadi induk dari commit lain |
| Feature Branch | Branch untuk mengembangkan fitur tertentu |
| Current Branch | Branch yang sedang aktif |
| Target Branch | Branch yang menerima hasil merge |
| Source Branch | Branch yang perubahannya digabungkan |
| Merge Conflict | Kondisi ketika Git tidak dapat menggabungkan perubahan secara otomatis |

---

## 14. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git Merge digunakan untuk mengintegrasikan perubahan dari feature branch ke branch tujuan.
2. Branch aktif merupakan branch yang menerima hasil merge.
3. Fast-forward merge memindahkan pointer branch tanpa membuat merge commit.
4. No-fast-forward merge membuat merge commit dengan dua parent commit.
5. Struktur commit menentukan bagaimana Git mengintegrasikan dua branch.
6. Sebelum merge, kondisi repository perlu diperiksa agar proses integrasi lebih aman.

---

## 15. Checklist

- [ ] Memahami fungsi Git Merge.
- [ ] Memahami source branch dan target branch.
- [ ] Memahami posisi branch aktif ketika merge.
- [ ] Memahami Fast-forward Merge.
- [ ] Memahami No-fast-forward Merge.
- [ ] Memahami merge commit dan dua parent commit.
- [ ] Memahami struktur commit graph.
- [ ] Mempraktikkan Fast-forward Merge.
- [ ] Mempraktikkan No-fast-forward Merge.
- [ ] Memeriksa hasil merge menggunakan `git log --graph`.

---

## 16. Referensi

### KodeKloud

- [GIT Merging branches — Documentation](https://notes.kodekloud.com/docs/Git-for-Beginners/Git-Merging-branches)
- [GIT Merging branches — Video Lesson](https://learn.kodekloud.com/user/courses/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/30180df2-3a58-4fec-b79d-0df9d4306444)
- [Git for Beginners — Practice Lab](https://learn.kodekloud.com/user/courses/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/a0a3fe69-8cc3-4fc1-8dec-8f3fb823aab4)

### Official Git Documentation

- [Git — Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Git Merge Documentation](https://git-scm.com/docs/git-merge)
