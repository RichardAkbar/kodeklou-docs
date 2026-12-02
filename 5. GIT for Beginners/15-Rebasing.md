
# Git Rebasing

> **Level:** Beginner – Intermediate  
> **Category:** Version Control / Git  
> **Topic:** Rebasing Branches  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** Rebasing

## 1. TL;DR

- Rebasing digunakan untuk menerapkan kembali commit dari feature branch di atas commit terbaru dari branch lain.
- Merge dan Rebase sama-sama dapat digunakan untuk memasukkan perubahan dari branch utama ke feature branch.
- Merge mempertahankan commit asli dan membuat merge commit.
- Rebase menyalin dan menerapkan kembali commit sehingga menghasilkan commit hash baru.
- Rebase dapat menghasilkan riwayat Git yang lebih linear, tetapi perlu koordinasi ketika digunakan dalam kolaborasi tim.

## 2. Prasyarat

Sebelum mempelajari Rebasing, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat Git menyimpan file dan riwayat perubahan |
| Commit | Snapshot perubahan yang disimpan dalam Git |
| Commit Hash | Identifier unik untuk setiap commit |
| Branch | Jalur pengembangan terpisah dalam repository |
| Master Branch | Branch utama dalam contoh materi KodeKloud |
| Feature Branch | Branch yang digunakan untuk mengembangkan fitur atau pekerjaan tertentu |
| Merge | Menggabungkan perubahan dari branch lain |
| Merge Commit | Commit yang mencatat penggabungan dua jalur riwayat |

> [!NOTE]
> Materi KodeKloud menggunakan nama branch `master`. Repository modern juga sering menggunakan nama `main`. Keduanya merupakan nama branch, bukan perbedaan mekanisme Git.

## 3. Konsep Inti

### 3.1 Apa Itu Rebasing?

[Dokumentasi]

Rebasing adalah metode untuk memasukkan perubahan terbaru dari branch lain ke dalam feature branch dengan cara menerapkan kembali commit feature branch di atas commit terbaru dari branch tujuan.

Contoh pada materi:

Sarah sedang mengembangkan fitur pada branch `sarah`. Sementara itu, anggota tim lainnya terus melakukan perubahan pada branch `master`.

Sarah ingin memastikan branch miliknya sudah mengikuti perubahan terbaru dari `master`.

Salah satu caranya adalah melakukan Merge. Cara lainnya adalah menggunakan Rebase.

[Transcript]

Video menjelaskan bahwa Rebase pada dasarnya menempatkan satu branch di atas branch lainnya.

Ketika Sarah menjalankan:

```bash
git rebase master
```

Commit milik Sarah akan diterapkan kembali di atas commit terbaru dari `master`.

### 3.2 Mengapa Rebasing Digunakan?

[Dokumentasi]

Rebasing membantu memperbarui feature branch dengan perubahan terbaru dari branch utama.

Manfaat yang dijelaskan dalam materi:

1. Feature branch dapat mengikuti perkembangan terbaru dari branch utama.
2. Riwayat commit menjadi lebih linear.
3. Perubahan dari branch utama dapat dimasukkan tanpa membuat merge commit seperti pada Merge.

### 3.3 Bagaimana Cara Kerja Rebasing?

[Transcript]

Prosesnya dapat dipahami melalui langkah berikut:

1. Sarah mengembangkan fitur pada branch `sarah`.
2. Tim lain melakukan perubahan pada branch `master`.
3. Sarah ingin memasukkan perubahan terbaru dari `master`.
4. Sarah menjalankan `git rebase master`.
5. Git menerapkan kembali commit Sarah di atas commit terbaru dari `master`.
6. Branch `sarah` sekarang memiliki perubahan dari `master` dan pekerjaan Sarah.

Contoh perintah:

```bash
git rebase master
```

Perintah tersebut dijalankan ketika Sarah sedang berada di branch `sarah`.

## 4. Perbedaan Merge dan Rebase

[Dokumentasi]

Merge dan Rebase memiliki tujuan yang sama, yaitu mengintegrasikan perubahan dari branch lain. Namun, keduanya menghasilkan riwayat commit yang berbeda.

| Aspek | Merge | Rebase |
|---|---|---|
| Tujuan | Menggabungkan perubahan branch | Menerapkan kembali commit di atas branch lain |
| Commit baru | Membuat merge commit ketika menggabungkan riwayat yang berbeda | Membuat commit baru hasil penerapan ulang |
| Commit hash | Commit asli tetap dipertahankan | Commit yang diterapkan kembali mendapatkan hash baru |
| Riwayat | Mempertahankan struktur percabangan | Menghasilkan riwayat yang lebih linear |
| Riwayat Git | Tidak mengubah commit yang sudah ada | Menulis ulang bagian riwayat commit |
| Kolaborasi | Mempertahankan riwayat asli | Memerlukan koordinasi jika branch digunakan bersama |

### Contoh Merge

```bash
# Berada pada branch sarah
git merge master
```

Merge memasukkan perubahan dari `master` ke branch `sarah`.

Jika kedua branch memiliki riwayat yang berbeda, Git akan membuat merge commit untuk mencatat penggabungan tersebut.

### Contoh Rebase

```bash
# Berada pada branch sarah
git rebase master
```

Rebase menerapkan kembali commit milik Sarah di atas commit terbaru dari `master`.

Hasilnya adalah riwayat yang lebih linear tanpa merge commit untuk proses integrasi tersebut.

## 5. Memahami Commit Hash

[Transcript]

Setiap commit Git memiliki identifier unik yang disebut commit hash.

Commit hash berisi informasi yang digunakan Git untuk mengidentifikasi commit tertentu.

Ketika melakukan Merge:

- Commit yang sudah ada tetap menggunakan hash aslinya.
- Riwayat commit asli tidak ditulis ulang oleh proses Merge.

Ketika melakukan Rebase:

- Git menyalin dan menerapkan kembali commit.
- Commit hasil penerapan kembali memiliki hash baru.
- Bagian riwayat yang di-rebase mengalami perubahan.

### Ilustrasi Perbedaan

Misalkan terdapat riwayat awal:

```text
A---B---C  master
     \
      D---E  sarah
```

Branch `master` memiliki commit terbaru `C`, sedangkan branch `sarah` memiliki commit `D` dan `E`.

**Setelah Merge**

```text
A---B---C-------M  sarah
     \         /
      D-------E
```

`M` merupakan merge commit yang menggabungkan kedua jalur riwayat.

**Setelah Rebase**

```text
A---B---C---D'---E'  sarah
```

Commit `D'` dan `E'` merupakan commit hasil penerapan kembali. Hash keduanya berbeda dari commit `D` dan `E` sebelumnya.

> [!IMPORTANT]
> Ilustrasi tersebut menunjukkan perbedaan konsep. Hash commit sebenarnya dihasilkan oleh Git dan tidak dapat ditentukan hanya dari ilustrasi.

## 6. Alur Kerja Rebasing

```mermaid
flowchart TD
    A["Sarah bekerja pada branch sarah"] --> B["Tim memperbarui branch master"]
    B --> C["Sarah ingin memperbarui feature branch"]
    C --> D{"Metode integrasi"}
    D -->|"Merge"| E["git merge master"]
    D -->|"Rebase"| F["git rebase master"]
    E --> G["Merge commit dibuat"]
    F --> H["Commit diterapkan kembali"]
    H --> I["Commit hash berubah"]
    G --> J["Riwayat asli dipertahankan"]
    I --> K["Riwayat lebih linear"]
```

Cara membaca diagram:

1. Sarah bekerja pada feature branch.
2. Tim lain terus memperbarui branch utama.
3. Sarah perlu memasukkan perubahan terbaru.
4. Sarah dapat memilih Merge atau Rebase.
5. Kedua metode menghasilkan struktur riwayat yang berbeda.

## 7. Cheat Sheet Command

```bash
# Melihat branch yang tersedia
git branch

# Melihat branch yang sedang digunakan
git branch --show-current

# Berpindah ke feature branch
git switch sarah

# Melihat riwayat commit
git log --oneline --graph --all

# Menggabungkan perubahan master ke branch sarah
git merge master

# Menerapkan kembali commit sarah di atas master
git rebase master

# Melihat riwayat setelah integrasi
git log --oneline --graph --all

# Melihat detail commit tertentu
git show COMMIT_HASH
```

> [!NOTE]
> Contoh command di atas menggunakan nama branch `master` dan `sarah` sesuai materi KodeKloud.

## 8. Penerapan di Production

### Skenario: Pengembangan Aplikasi dalam Tim

Misalnya sebuah tim DevOps sedang mengembangkan aplikasi.

- Developer A bekerja pada feature branch `feature/login`.
- Developer B memperbarui branch utama dengan perbaikan konfigurasi aplikasi.
- Developer A masih mengerjakan fitur login.
- Developer A perlu memasukkan perubahan terbaru dari branch utama.

Developer dapat menggunakan Merge atau Rebase untuk memperbarui feature branch.

**Jika menggunakan Merge:**

Riwayat penggabungan akan tercatat melalui merge commit.

**Jika menggunakan Rebase:**

Commit feature branch diterapkan kembali di atas commit terbaru dari branch utama sehingga riwayat lebih linear.

### Hal yang Perlu Diperhatikan

[Dokumentasi]

Rebasing perlu dilakukan dengan koordinasi yang baik dalam tim karena commit hash berubah.

[Transcript]

Video menjelaskan bahwa perubahan riwayat akibat Rebase dapat membingungkan anggota tim, terutama ketika tidak ada merge commit yang menunjukkan kapan proses Rebase dilakukan.

## 9. Perbandingan dengan Alternatif

| Pendekatan | Kelebihan | Kekurangan | Use Case |
|---|---|---|---|
| Merge | Mempertahankan riwayat commit asli | Dapat menghasilkan merge commit tambahan | Kolaborasi tim dan mempertahankan riwayat integrasi |
| Rebase | Menghasilkan riwayat lebih linear | Mengubah commit hash pada commit yang diterapkan kembali | Memperbarui feature branch agar mengikuti branch utama |

## 10. Troubleshooting dan Catatan Penting

| Kondisi | Penjelasan |
|---|---|
| Commit hash berubah setelah Rebase | Normal karena Git membuat commit hasil penerapan kembali |
| Tidak ada merge commit setelah Rebase | Rebase tidak menggabungkan riwayat menggunakan merge commit |
| Riwayat terlihat lebih linear | Salah satu karakteristik hasil Rebase |
| Anggota tim bingung dengan perubahan riwayat | Perlu komunikasi dan koordinasi |
| Feature branch belum memiliki perubahan terbaru | Perlu memasukkan perubahan dari branch utama menggunakan Merge atau Rebase |

### Best Practices

[Dokumentasi]

- Pahami perbedaan Merge dan Rebase sebelum memilih metode integrasi.
- Koordinasikan Rebase dengan anggota tim.
- Perhatikan bahwa Rebase mengubah riwayat commit.
- Gunakan Rebase dengan hati-hati pada branch yang sudah digunakan bersama.

[Tambahan]

- Hindari melakukan Rebase pada branch bersama yang sudah digunakan orang lain tanpa koordinasi.
- Biasakan memeriksa branch dan riwayat commit sebelum menjalankan Rebase.
- Untuk branch pribadi yang belum dibagikan, Rebase umumnya lebih mudah dikelola.

## 11. Konsep yang Belum Dibahas dalam Materi

Beberapa hal berikut tidak dibahas secara mendalam dalam dokumentasi maupun transcript:

| Konsep | Keterangan |
|---|---|
| Rebase Conflict | Tidak dibahas di materi ini |
| Resolving Rebase Conflict | Tidak dibahas di materi ini |
| `git rebase --continue` | Tidak dibahas di materi ini |
| `git rebase --abort` | Tidak dibahas di materi ini |
| Interactive Rebase (`git rebase -i`) | Tidak dibahas di materi ini |
| Rebase dengan remote branch | Tidak dibahas di materi ini |
| Force Push setelah Rebase | Tidak dibahas di materi ini |

## 12. Relevansi untuk Cloud / DevOps Engineer

Git merupakan salah satu fondasi dalam workflow Cloud dan DevOps.

Pemahaman Merge dan Rebase membantu ketika bekerja dengan:

- Feature branch dalam pengembangan aplikasi.
- Pull Request dan code review.
- Kolaborasi developer dan DevOps Engineer.
- Repository konfigurasi Infrastructure as Code.
- Repository Kubernetes manifest dan Helm chart.
- Repository CI/CD pipeline.

Dalam pekerjaan DevOps, perubahan pada repository dapat memengaruhi proses deployment. Karena itu, pemahaman riwayat commit dan cara mengintegrasikan perubahan sangat penting.

## 13. Glossary

| Istilah | Pengertian |
|---|---|
| Rebase | Menerapkan kembali commit di atas commit branch lain |
| Merge | Menggabungkan perubahan dari branch lain |
| Feature Branch | Branch untuk pengembangan fitur atau pekerjaan tertentu |
| Master Branch | Nama branch utama dalam contoh materi |
| Commit | Catatan perubahan dalam Git |
| Commit Hash | Identifier unik sebuah commit |
| Merge Commit | Commit yang mencatat proses penggabungan branch |
| Linear History | Riwayat commit yang tersusun dalam satu jalur |
| Rewrite History | Mengubah susunan atau identitas commit dalam riwayat Git |

## 14. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Rebase dapat digunakan untuk memperbarui feature branch menggunakan perubahan terbaru dari branch utama.
2. Merge dan Rebase memiliki tujuan integrasi yang sama tetapi menghasilkan riwayat commit berbeda.
3. Merge mempertahankan commit asli dan dapat membuat merge commit.
4. Rebase menerapkan kembali commit sehingga menghasilkan hash baru.
5. Rebase dapat menghasilkan riwayat lebih linear, tetapi perlu koordinasi dalam lingkungan kerja tim.

## 15. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa tujuan utama Git Rebase?
2. Apa perbedaan mendasar antara Merge dan Rebase?
3. Mengapa commit hash berubah setelah proses Rebase?
4. Apa yang terjadi ketika Sarah menjalankan `git rebase master` dari branch `sarah`?
5. Mengapa Rebase perlu dikoordinasikan ketika bekerja dalam tim?

## 16. Technical Interview Simulation

**Question 1**

Apa perbedaan Git Merge dan Git Rebase? Dalam kondisi apa kamu akan memilih masing-masing metode?

**Question 2**

Mengapa Git Rebase dapat mengubah commit hash? Jelaskan dampaknya terhadap riwayat repository.

**Question 3**

Kamu sedang bekerja pada feature branch dan anggota tim telah memperbarui branch utama. Bagaimana kamu akan memasukkan perubahan terbaru tersebut? Apa pertimbanganmu sebelum memilih Merge atau Rebase?

## 17. Mini Lab — Simulasi Merge vs Rebase

**Objective:** Memahami perbedaan hasil Merge dan Rebase melalui dua skenario sederhana.

Buat repository latihan:

```bash
mkdir git-rebase-practice
cd git-rebase-practice
git init
git branch -M master
```

Buat commit pertama:

```bash
echo "Initial project" > README.md
git add README.md
git commit -m "Initial commit"
```

Buat branch Sarah:

```bash
git switch -c sarah
```

Tambahkan pekerjaan Sarah:

```bash
echo "Sarah's feature" > sarah.txt
git add sarah.txt
git commit -m "Add Sarah feature"
```

Kembali ke master dan tambahkan pekerjaan tim:

```bash
git switch master
echo "Team update" > team.txt
git add team.txt
git commit -m "Add team update"
```

### Eksperimen A — Merge

```bash
git switch sarah
git merge master
git log --oneline --graph --all
```

Amati apakah Git membuat merge commit.

### Eksperimen B — Rebase

Untuk membandingkan hasil secara terpisah, buat ulang repository latihan dari kondisi awal, lalu ulangi langkah pembuatan branch dan commit.

Setelah itu jalankan:

```bash
git switch sarah
git rebase master
git log --oneline --graph --all
```

Amati bagaimana commit Sarah diterapkan kembali di atas `master`.

### Pertanyaan Eksperimen

1. Apa perbedaan grafik commit setelah Merge dan Rebase?
2. Apakah Rebase membuat merge commit?
3. Mengapa hash commit Sarah berbeda setelah Rebase?
4. Metode mana yang menghasilkan riwayat lebih linear?

> [!WARNING]
> Mini lab ini menggunakan repository lokal khusus latihan. Jangan menjalankan eksperimen Rebase pada repository pekerjaan atau branch bersama.

## 18. Checklist

- [ ] Memahami pengertian Rebase.
- [ ] Memahami tujuan Rebase.
- [ ] Memahami perbedaan Merge dan Rebase.
- [ ] Memahami fungsi commit hash.
- [ ] Memahami mengapa hash berubah setelah Rebase.
- [ ] Memahami alur kerja Sarah dan branch master.
- [ ] Memahami risiko Rebase dalam kolaborasi tim.
- [ ] Menyelesaikan Knowledge Check.
- [ ] Menjawab Technical Interview Simulation.
- [ ] Mencoba Mini Lab.

## 19. Referensi

- KodeKloud — Git for Beginners: Rebasing
- Git Documentation: https://git-scm.com/doc
- Git Rebase Documentation: https://git-scm.com/docs/git-rebase
- Git Merge Documentation: https://git-scm.com/docs/git-merge
