
# Git Log

> **Level:** Beginner  
> **Category:** Version Control / Git  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** GIT Log

## 1. TL;DR

- `git log` digunakan untuk melihat riwayat commit dalam Git repository.
- Informasi commit mencakup Commit Hash, Author, Date, dan Commit Message.
- `git log --oneline` menampilkan riwayat commit dalam format satu baris.
- Commit history membantu developer memahami evolusi project.
- Git log berguna untuk tracking perubahan, debugging, dan kolaborasi tim.

## 2. Prasyarat

Sebelum mempelajari Git Log, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Direktori project yang dikelola Git |
| Commit | Snapshot perubahan yang disimpan dalam repository |
| Commit History | Kumpulan commit yang pernah dibuat |
| Commit Hash | Identifier unik untuk sebuah commit |
| Author | Identitas pembuat commit |
| Commit Message | Pesan singkat yang menjelaskan perubahan |

Pastikan repository sudah memiliki minimal satu commit agar `git log` dapat menampilkan riwayat.

## 3. Konsep Inti

### 3.1 Apa Itu Git Log?

[Dokumentasi] `git log` adalah command yang digunakan untuk menampilkan commit history sebuah project langsung melalui terminal.

Informasi ini membantu developer mengetahui:

- Perubahan apa saja yang pernah dilakukan.
- Siapa yang membuat perubahan.
- Kapan perubahan dibuat.
- Apa tujuan perubahan berdasarkan commit message.

Dalam project yang dikerjakan oleh banyak developer, informasi tersebut sangat penting untuk memahami perkembangan source code.

### 3.2 Default Git Log Output

[Dokumentasi] Ketika menjalankan `git log` tanpa option tambahan, Git menampilkan informasi lengkap dari setiap commit.

Command:

```bash
git log
```

Contoh output:

```text
commit 67c833e3...ecb7df62f (HEAD -> master)
Author: John Doe <john@doe>
Date:   Sun Jun 14 14:45:07 2020 -0700

    Added first story
```

Terdapat empat informasi utama yang perlu diperhatikan.

| Component | Penjelasan |
|---|---|
| Commit Hash | Identifier unik yang digunakan untuk mengidentifikasi commit |
| Author | Nama dan email pembuat commit |
| Date | Waktu commit dibuat |
| Commit Message | Pesan yang menjelaskan perubahan dalam commit |

#### A. Commit Hash

Commit Hash merupakan identifier unik untuk mengidentifikasi sebuah commit.

Contoh:

```text
67c833e3...ecb7df62f
```

Setiap commit memiliki hash tersendiri.

Hash dapat digunakan untuk mengidentifikasi commit tertentu dalam repository.

#### B. Author

Author menunjukkan identitas orang yang membuat commit.

Contoh:

```text
Author: John Doe <john@doe>
```

Informasi author membantu tim mengetahui siapa yang membuat perubahan.

#### C. Date

Date menunjukkan waktu commit dibuat.

Contoh:

```text
Date: Sun Jun 14 14:45:07 2020 -0700
```

Informasi ini membantu memahami urutan waktu perubahan project.

#### D. Commit Message

Commit Message menjelaskan perubahan yang dilakukan.

Contoh:

```text
Added first story
```

Pesan ini memberikan gambaran singkat mengenai tujuan commit.

### 3.3 One-line Commit View

[Dokumentasi] Jika tidak membutuhkan seluruh informasi detail, Git menyediakan option `--oneline`.

Command:

```bash
git log --oneline
```

Contoh output:

```text
67c833e (HEAD -> master) Added first story
```

Perbedaannya:

| `git log` | `git log --oneline` |
|---|---|
| Menampilkan informasi commit secara detail | Menampilkan ringkasan commit |
| Memuat Author dan Date | Tidak menampilkan Author dan Date |
| Cocok untuk pemeriksaan detail | Cocok untuk melihat riwayat secara cepat |

Keuntungan `--oneline`:

- Lebih ringkas.
- Mudah membaca banyak commit.
- Memudahkan pencarian commit berdasarkan pesan.
- Cocok digunakan dalam pemeriksaan sehari-hari.

### 3.4 HEAD pada Git Log

[Dokumentasi] Contoh output Git Log memperlihatkan:

```text
(HEAD -> master)
```

[Tambahan] `HEAD` merupakan reference yang menunjukkan posisi kerja saat ini dalam repository, umumnya mengarah ke branch yang sedang digunakan.

Pada contoh tersebut:

- `HEAD` menunjukkan posisi repository saat ini.
- `master` merupakan nama branch.
- Keduanya menunjukkan bahwa posisi kerja saat ini berada pada branch `master`.

Nama branch awal dapat berbeda, misalnya `main`, bergantung pada konfigurasi Git.

## 4. Diagram

### 4.1 Commit History

```mermaid
flowchart TD
    A["Initial Commit"] --> B["Add README"]
    B --> C["Update Monitoring"]
    C --> D["Add Deployment Guide"]
    D --> E["Current Commit / HEAD"]
```

Diagram menunjukkan urutan commit dalam sebuah project.

Setiap commit merepresentasikan snapshot perubahan yang tersimpan dalam repository.

### 4.2 Cara Git Log Menampilkan Informasi

```mermaid
flowchart TD
    A["Git Repository"] --> B["git log"]
    B --> C["Commit History"]
    C --> D["Commit Hash"]
    C --> E["Author"]
    C --> F["Date"]
    C --> G["Commit Message"]
    B --> H["git log --oneline"]
    H --> I["Compact Commit History"]
```

Penjelasan:

1. Git menyimpan riwayat commit dalam repository.
2. `git log` menampilkan detail setiap commit.
3. `git log --oneline` menampilkan ringkasan commit.

## 5. Cara Kerja / Alur

### 5.1 Melihat Commit History

Pertama, pastikan kamu berada di dalam Git repository.

```bash
git status
```

Kemudian jalankan:

```bash
git log
```

Git akan menampilkan informasi commit yang tersedia dalam history.

### 5.2 Melihat Commit History Secara Ringkas

Untuk melihat daftar commit secara lebih ringkas:

```bash
git log --oneline
```

Contoh output:

```text
a12bc34 Add deployment documentation
b23cd45 Update monitoring configuration
c34de56 Add initial README
```

Hash di atas hanya contoh.

### 5.3 Memahami Informasi Commit

Saat membaca output, perhatikan:

1. Commit Hash untuk mengenali commit.
2. Author untuk mengetahui pembuat commit.
3. Date untuk melihat waktu commit.
4. Commit Message untuk memahami tujuan perubahan.

### 5.4 Customizing Git Log Output

[Dokumentasi] Git Log memiliki berbagai option yang dapat digunakan untuk menyesuaikan tampilan commit history.

Option tersebut dapat dikombinasikan untuk menghasilkan tampilan yang sesuai dengan kebutuhan.

Materi ini menyebutkan bahwa beberapa konfigurasi akan dipelajari pada lesson berikutnya.

> [!NOTE]
> Custom formatting, filtering, dan visualisasi struktur branch disebutkan dalam dokumentasi, tetapi detail command dan penggunaannya tidak dibahas dalam lesson ini.

## 6. Cheat Sheet Command

```bash
# Menampilkan commit history secara detail
git log

# Menampilkan commit history dalam satu baris
git log --oneline

# Memeriksa status repository sebelum melihat history
git status
```

## 7. Hands-on Lab

### Objective

Mempraktikkan penggunaan `git log` untuk membaca commit history.

### Prasyarat

Gunakan repository dari lesson sebelumnya jika masih tersedia.

Pastikan repository memiliki beberapa commit.

### Task 1 — Membuat Beberapa Commit

Jika belum memiliki repository latihan, buat repository baru:

```bash
mkdir git-log-demo
cd git-log-demo
git init
```

Buat file pertama:

```bash
echo "# Infrastructure Project" > README.md
git add README.md
git commit -m "Add initial README"
```

Buat file kedua:

```bash
echo "# Monitoring Configuration" > monitoring.md
git add monitoring.md
git commit -m "Add monitoring documentation"
```

Buat file ketiga:

```bash
echo "# Deployment Procedure" > deployment.md
git add deployment.md
git commit -m "Add deployment documentation"
```

### Task 2 — Melihat Default Git Log

Jalankan:

```bash
git log
```

Identifikasi:

- Commit Hash.
- Author.
- Date.
- Commit Message.

### Task 3 — Melihat One-line Git Log

Jalankan:

```bash
git log --oneline
```

Bandingkan hasilnya dengan `git log`.

### Task 4 — Menganalisis Commit History

Jawab pertanyaan:

1. Berapa jumlah commit yang terlihat?
2. Apa commit message terbaru?
3. Apa hash dari commit terbaru?
4. Siapa author commit tersebut?
5. Apa perbedaan tampilan `git log` dan `git log --oneline`?

### Expected Result

Repository memiliki tiga commit dengan pesan:

```text
Add deployment documentation
Add monitoring documentation
Add initial README
```

Urutan tampilan dimulai dari commit terbaru.

## 8. Penerapan di Production

### 8.1 Troubleshooting Application

Ketika aplikasi mengalami masalah, engineer dapat memeriksa commit history untuk memahami perubahan yang dilakukan sebelum masalah muncul.

Contoh:

```text
Update API authentication
Change database connection
Update deployment configuration
```

Riwayat tersebut dapat membantu mempersempit area perubahan yang perlu diperiksa.

### 8.2 Collaboration

Dalam tim yang memiliki banyak developer, Git Log membantu memahami kontribusi dan perubahan yang telah dibuat.

Informasi Author dan Date berguna ketika melakukan investigasi perubahan.

### 8.3 Infrastructure as Code

Pada repository Terraform, Git Log membantu engineer meninjau perkembangan konfigurasi infrastructure.

Contoh commit:

```text
Add VPC module
Configure public subnet
Update security group rules
```

### 8.4 CI/CD

Commit history dapat membantu tim mengidentifikasi perubahan source code yang menjadi bagian dari perkembangan aplikasi dan pipeline.

## 9. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| `git log` | Informasi commit lengkap | Output lebih panjang | Investigasi commit |
| `git log --oneline` | Ringkas dan mudah dibaca | Detail Author dan Date tidak ditampilkan | Pemeriksaan history cepat |
| Git GUI | Visualisasi history lebih mudah | Bergantung pada aplikasi GUI | Developer yang menggunakan graphical interface |

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `fatal: not a git repository` | Terminal berada di luar repository | Masuk ke direktori repository |
| `git log` tidak menampilkan commit | Repository belum memiliki commit | Buat commit pertama |
| Output terlalu panjang | Banyak commit tersimpan | Gunakan `git log --oneline` |
| Tidak memahami hash | Belum memahami identitas commit | Perhatikan bagian Commit Hash |
| Author tidak sesuai | Konfigurasi Git identity berbeda | Periksa `git config user.name` dan `git config user.email` |

## 11. Glossary

| Term | Meaning |
|---|---|
| Git Log | Command untuk melihat commit history |
| Commit History | Riwayat commit dalam repository |
| Commit Hash | Identifier unik sebuah commit |
| Author | Identitas pembuat commit |
| Date | Waktu commit dibuat |
| Commit Message | Pesan yang menjelaskan perubahan |
| HEAD | Reference posisi kerja saat ini |
| `--oneline` | Option untuk menampilkan commit dalam format satu baris |
| Branch | Jalur perkembangan pekerjaan dalam repository |

## 12. Yang Saya Pelajari

- Saya memahami fungsi `git log` untuk melihat commit history.
- Saya dapat mengidentifikasi Commit Hash, Author, Date, dan Commit Message.
- Saya memahami perbedaan `git log` dan `git log --oneline`.
- Saya memahami manfaat commit history untuk tracking perubahan dan troubleshooting.
- Saya memahami bahwa Git Log dapat disesuaikan untuk berbagai kebutuhan pemeriksaan history.

## 13. Checklist

- [ ] Memahami fungsi Git Log.
- [ ] Memahami Commit Hash.
- [ ] Memahami Author.
- [ ] Memahami Date.
- [ ] Memahami Commit Message.
- [ ] Dapat menjalankan `git log`.
- [ ] Dapat menjalankan `git log --oneline`.
- [ ] Dapat membaca commit history.
- [ ] Memahami manfaat Git Log dalam pekerjaan DevOps.

## 14. Referensi

- [KodeKloud — Git for Beginners: GIT Log](https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/6639a1a0-a6a5-4ba8-9229-a3c9ad2b5474)
- [Git Documentation — git log](https://git-scm.com/docs/git-log)
