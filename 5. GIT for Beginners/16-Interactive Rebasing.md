
# Git Interactive Rebasing

> **Level:** Beginner – Intermediate  
> **Category:** Version Control / Git  
> **Topic:** Interactive Rebasing  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** Interactive Rebasing

## 1. TL;DR

- Interactive Rebase memungkinkan kita memodifikasi commit history pada sebuah branch.
- Interactive Rebase dijalankan menggunakan `git rebase -i`.
- `HEAD~4` digunakan dalam materi untuk memilih empat commit terakhir.
- `squash` digunakan untuk menggabungkan beberapa commit menjadi satu commit.
- Selain Squash, Interactive Rebase dapat digunakan untuk mengubah commit message, mengedit commit, mengatur ulang urutan, dan menghapus commit.
- Tujuan utamanya adalah menghasilkan riwayat commit yang lebih bersih, jelas, dan mudah dipahami.

## 2. Prasyarat

Sebelum mempelajari Interactive Rebase, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat Git menyimpan file dan riwayat perubahan |
| Commit | Catatan perubahan yang disimpan dalam Git |
| Commit History | Riwayat seluruh commit dalam repository |
| Branch | Jalur pengembangan terpisah dalam repository |
| HEAD | Referensi yang menunjukkan posisi commit saat ini |
| Rebase | Menerapkan kembali commit di atas commit lain |
| Interactive Rebase | Rebase yang memungkinkan kita menentukan tindakan terhadap commit tertentu |
| Squash | Menggabungkan sebuah commit dengan commit sebelumnya |

## 3. Konsep Inti

### 3.1 Apa Itu Interactive Rebase?

[Dokumentasi]

Interactive Rebase merupakan fitur Git yang memungkinkan kita memodifikasi riwayat commit pada suatu branch sebelum branch tersebut digabungkan ke branch lain.

Fitur ini sangat berguna ketika sebuah feature branch memiliki banyak commit yang sebenarnya berkaitan dengan satu pekerjaan.

Contohnya, seorang developer mengerjakan fitur kedua dan menghasilkan beberapa commit:

- Added second story
- Changes to second story
- Oops more changes to second story
- More changes to second story

Keempat commit tersebut sebenarnya berkaitan dengan pekerjaan yang sama.

Dengan Interactive Rebase, commit tersebut dapat dirapikan menjadi satu commit yang lebih bermakna.

### 3.2 Mengapa Interactive Rebase Digunakan?

[Dokumentasi]

Interactive Rebase membantu developer merapikan commit history sebelum perubahan digabungkan ke branch lain.

Manfaatnya:

1. Menggabungkan beberapa commit yang berkaitan.
2. Membuat commit history lebih mudah dipahami.
3. Menghasilkan commit message yang lebih bermakna.
4. Mengatur ulang commit history.
5. Menghapus commit yang tidak diperlukan.

[Transcript]

Video memberikan contoh ketika developer membuat banyak commit untuk pekerjaan yang sebenarnya hanya membutuhkan satu commit utama.

Daripada mempertahankan banyak commit kecil, developer dapat menggabungkannya menjadi satu commit menggunakan `squash`.

## 4. Cara Memulai Interactive Rebase

### 4.1 Perintah Dasar

[Dokumentasi]

Untuk memulai Interactive Rebase, gunakan:

```bash
git rebase -i HEAD~4
```

Penjelasan:

| Bagian | Fungsi |
|---|---|
| `git` | Menjalankan Git |
| `rebase` | Menjalankan proses Rebase |
| `-i` | Mengaktifkan Interactive Mode |
| `HEAD` | Referensi posisi commit saat ini |
| `~4` | Memilih empat commit terakhir untuk ditinjau |

[Transcript]

Dalam video, instructor menggunakan `HEAD~4` karena ingin memodifikasi empat commit terakhir.

Setelah perintah dijalankan, Git membuka editor yang menampilkan daftar commit beserta instruksi yang dapat dipilih.

### 4.2 Contoh Daftar Commit

[Dokumentasi]

Contoh daftar commit yang ditampilkan Git:

```text
pick fb9f191 Added second story
pick aaba5e7 Changes to second story
pick 8ad5d7b Oops more changes to second story
pick 6a6f68b More changes to second story
```

Secara default, setiap commit menggunakan perintah `pick`.

`pick` berarti Git akan mempertahankan commit tersebut dalam proses Rebase.

## 5. Interactive Rebase Commands

[Dokumentasi]

Git menyediakan beberapa perintah yang dapat digunakan ketika melakukan Interactive Rebase.

| Command | Fungsi |
|---|---|
| `pick` | Menggunakan commit tanpa perubahan tindakan |
| `reword` | Menggunakan commit tetapi mengubah commit message |
| `edit` | Menghentikan proses pada commit agar dapat dilakukan perubahan |
| `squash` | Menggabungkan commit dengan commit sebelumnya |
| `fixup` | Menggabungkan commit dengan commit sebelumnya dan membuang commit message dari commit yang digabungkan |
| `exec` | Menjalankan perintah shell pada posisi commit tersebut |
| `break` | Menghentikan sementara proses Rebase |
| `drop` | Menghapus commit dari rangkaian Rebase |
| `label` | Memberikan label pada posisi HEAD saat ini |
| `reset` | Memindahkan HEAD ke label yang sudah ditentukan |
| `merge` | Membuat kembali merge commit dalam proses Interactive Rebase |

> [!NOTE]
> Materi video lebih banyak membahas `squash`. Perintah lainnya ditampilkan dalam daftar instruksi Git.

## 6. Squashing Commits

### 6.1 Apa Itu Squash?

[Dokumentasi]

Squash adalah tindakan menggabungkan sebuah commit dengan commit sebelumnya.

Dalam contoh materi, terdapat empat commit yang berkaitan dengan pekerjaan `second story`.

Tujuannya adalah menggabungkan empat commit tersebut menjadi satu commit yang berisi seluruh perubahan.

### 6.2 Sebelum Squash

Contoh commit history:

```text
* More changes to second story
* Oops more changes to second story
* Changes to second story
* Added second story
```

Terdapat empat commit yang berkaitan dengan pekerjaan yang sama.

### 6.3 Mengubah Pick Menjadi Squash

[Dokumentasi]

Setelah menjalankan:

```bash
git rebase -i HEAD~4
```

Git menampilkan daftar commit.

Ubah perintah `pick` pada commit kedua, ketiga, dan keempat menjadi `squash`.

Sebelum:

```text
pick fb9f191 Added second story
pick aaba5e7 Changes to second story
pick 8ad5d7b Oops more changes to second story
pick 6a6f68b More changes to second story
```

Sesudah:

```text
pick fb9f191 Added second story
squash aaba5e7 Changes to second story
squash 8ad5d7b Oops more changes to second story
squash 6a6f68b More changes to second story
```

Kemudian:

1. Simpan perubahan pada editor.
2. Keluar dari editor.
3. Git menjalankan proses penggabungan commit.
4. Git dapat membuka editor untuk menentukan commit message hasil penggabungan.
5. Simpan commit message akhir.

### 6.4 Setelah Squash

[Transcript]

Keempat commit berhasil digabungkan menjadi satu commit baru yang berisi seluruh perubahan dari empat commit sebelumnya.

Ilustrasi:

Sebelum:

```text
* More changes to second story
* Oops more changes to second story
* Changes to second story
* Added second story
* Previous commit
```

Sesudah:

```text
* Added second story
* Previous commit
```

Hasil akhirnya adalah satu commit yang mewakili seluruh pekerjaan `second story`.

> [!IMPORTANT]
> `squash` harus memiliki commit sebelumnya sebagai tempat penggabungan. Karena itu, pada contoh ini commit pertama menggunakan `pick`, sedangkan tiga commit berikutnya menggunakan `squash`.

## 7. Alur Kerja Interactive Rebase

```mermaid
flowchart TD
    A["Feature Branch memiliki banyak commit"] --> B["Jalankan git rebase -i HEAD~4"]
    B --> C["Git membuka Interactive Editor"]
    C --> D["Periksa daftar commit"]
    D --> E["Ubah pick menjadi squash"]
    E --> F["Simpan dan keluar dari editor"]
    F --> G["Git menggabungkan commit"]
    G --> H["Simpan commit message akhir"]
    H --> I["Periksa commit history"]
    I --> J["Satu commit yang lebih bermakna"]
```

Cara membaca diagram:

1. Developer memiliki beberapa commit dalam feature branch.
2. Developer memilih empat commit terakhir untuk dimodifikasi.
3. Git membuka Interactive Editor.
4. Developer mengubah instruksi commit.
5. Git menggabungkan commit sesuai instruksi.
6. Developer memeriksa hasil commit history.

## 8. Cheat Sheet Command

```bash
# Melihat commit history
git log --oneline

# Melihat commit history dalam bentuk grafik
git log --oneline --graph --all

# Memulai Interactive Rebase untuk empat commit terakhir
git rebase -i HEAD~4

# Menggunakan commit tanpa mengubah tindakan
pick COMMIT_HASH

# Mengubah commit message
reword COMMIT_HASH

# Mengedit commit
edit COMMIT_HASH

# Menggabungkan commit dengan commit sebelumnya
squash COMMIT_HASH

# Menggabungkan commit dan membuang commit message-nya
fixup COMMIT_HASH

# Menghapus commit dari rangkaian Rebase
drop COMMIT_HASH

# Melihat hasil commit history
git log --oneline --graph
```

## 9. Penerapan di Production

### Skenario: Merapikan Feature Branch Sebelum Pull Request

Misalnya seorang developer sedang mengembangkan fitur login.

Selama proses pengembangan, developer membuat beberapa commit:

```text
Add login endpoint
Fix login validation
Fix login response
Update login error handling
```

Keempat commit tersebut berkaitan dengan fitur login.

Sebelum mengajukan Pull Request, developer ingin membuat riwayat perubahan lebih mudah dipahami oleh reviewer.

Developer dapat menggunakan Interactive Rebase untuk menggabungkan commit tersebut menjadi satu commit:

```text
Implement user login feature
```

Manfaatnya:

- Reviewer lebih mudah memahami perubahan.
- Commit history lebih ringkas.
- Satu pekerjaan utama dapat direpresentasikan oleh satu commit.
- Riwayat pengembangan lebih mudah ditelusuri.

### Catatan untuk Kolaborasi Tim

[Dokumentasi]

Interactive Rebase digunakan untuk memodifikasi commit history sebelum branch digabungkan dengan branch lain.

[Tambahan]

Karena Interactive Rebase dapat menulis ulang riwayat commit, hindari menggunakannya secara sembarangan pada branch bersama yang sudah digunakan anggota tim lain.

Jika branch sudah di-push dan commit history ditulis ulang, sinkronisasi dengan remote dapat membutuhkan penanganan tambahan.

## 10. Perbandingan dengan Alternatif

| Pendekatan | Kelebihan | Kekurangan | Use Case |
|---|---|---|---|
| Multiple Commits | Setiap perubahan kecil tercatat secara terpisah | Riwayat dapat menjadi terlalu panjang | Menelusuri proses pengembangan |
| Interactive Rebase + Squash | Menggabungkan commit yang berkaitan menjadi satu | Menulis ulang commit history | Merapikan feature branch sebelum Pull Request |
| Interactive Rebase + Reword | Memperjelas commit message | Mengubah identitas commit | Memperbaiki pesan commit yang kurang jelas |
| Interactive Rebase + Drop | Menghapus commit yang tidak diperlukan dari rangkaian Rebase | Perubahan pada commit tersebut tidak dipertahankan dalam hasil Rebase | Membersihkan commit yang tidak dibutuhkan |

## 11. Troubleshooting dan Catatan Penting

| Kondisi | Penjelasan |
|---|---|
| Editor tidak terbuka | Periksa konfigurasi Git editor |
| Salah memilih commit | Periksa kembali daftar commit sebelum menyimpan |
| Squash tidak dapat dilakukan | Pastikan terdapat commit sebelumnya yang dapat menjadi target penggabungan |
| Commit message editor terbuka | Git meminta commit message akhir hasil penggabungan |
| Commit history berubah | Hal tersebut merupakan bagian dari proses Interactive Rebase |
| Rebase mengalami konflik | Konflik perlu diselesaikan sebelum proses dapat dilanjutkan |

### Best Practices

- Periksa commit history sebelum menjalankan Interactive Rebase.
- Pilih jumlah commit yang tepat menggunakan `HEAD~N`.
- Gunakan `squash` untuk menggabungkan commit yang berkaitan.
- Gunakan commit message yang menjelaskan perubahan secara jelas.
- Hindari menulis ulang history pada branch bersama tanpa koordinasi.
- Periksa hasil akhir menggunakan `git log`.

## 12. Konsep yang Belum Dibahas dalam Materi

| Konsep | Keterangan |
|---|---|
| Konfigurasi Git Editor | Tidak dibahas di materi ini |
| Cara menyimpan dan keluar dari Vim | Tidak dibahas di materi ini |
| Penyelesaian konflik saat Interactive Rebase | Tidak dibahas di materi ini |
| `git rebase --continue` | Tidak dibahas di materi ini |
| `git rebase --abort` | Tidak dibahas di materi ini |
| Perbedaan detail Squash dan Fixup | Tidak dibahas di materi ini |
| Force Push setelah Interactive Rebase | Tidak dibahas di materi ini |

## 13. Relevansi untuk Cloud / DevOps Engineer

Interactive Rebase dapat digunakan dalam workflow pengembangan yang melibatkan banyak perubahan pada repository.

Contoh penerapan:

- Merapikan commit sebelum Pull Request.
- Menggabungkan perubahan pada repository Infrastructure as Code.
- Membersihkan commit pada repository Kubernetes manifest.
- Menyiapkan perubahan pada repository CI/CD pipeline.
- Mempermudah proses code review.

Dalam workflow DevOps, commit history yang jelas membantu developer dan engineer memahami perubahan konfigurasi maupun kode yang akan masuk ke proses deployment.

## 14. Glossary

| Istilah | Pengertian |
|---|---|
| Interactive Rebase | Rebase yang memungkinkan modifikasi tindakan terhadap commit |
| `git rebase -i` | Perintah untuk memulai Interactive Rebase |
| HEAD | Referensi posisi commit saat ini |
| `HEAD~4` | Referensi empat commit sebelum posisi HEAD |
| Pick | Menggunakan commit |
| Reword | Mengubah commit message |
| Edit | Menghentikan proses untuk mengedit commit |
| Squash | Menggabungkan commit dengan commit sebelumnya |
| Fixup | Menggabungkan commit dengan commit sebelumnya tanpa mempertahankan commit message tambahan |
| Drop | Menghapus commit dari rangkaian Rebase |
| Commit History | Riwayat perubahan dalam repository |
| Commit Message | Pesan yang menjelaskan perubahan dalam sebuah commit |

## 15. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Interactive Rebase memungkinkan modifikasi commit history sebelum branch digabungkan.
2. Perintah `git rebase -i` digunakan untuk memulai Interactive Rebase.
3. `HEAD~4` dapat digunakan untuk memilih empat commit terakhir.
4. Squash menggabungkan beberapa commit yang berkaitan menjadi satu commit.
5. Interactive Rebase juga menyediakan tindakan lain seperti `reword`, `edit`, `fixup`, dan `drop`.
6. Commit history yang rapi membantu proses kolaborasi dan code review.

## 16. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa perbedaan Rebase biasa dengan Interactive Rebase?
2. Apa fungsi `-i` dalam perintah `git rebase -i`?
3. Apa arti `HEAD~4`?
4. Mengapa tiga commit terakhir diubah dari `pick` menjadi `squash`?
5. Apa perbedaan `squash` dan `fixup`?
6. Mengapa Interactive Rebase berguna sebelum membuat Pull Request?

## 17. Technical Interview Simulation

**Question 1**

Apa itu Git Interactive Rebase dan mengapa developer menggunakannya sebelum mengajukan Pull Request?

**Question 2**

Kamu memiliki empat commit yang semuanya berkaitan dengan satu fitur. Bagaimana kamu menggabungkan keempat commit tersebut menjadi satu commit menggunakan Interactive Rebase?

**Question 3**

Apa perbedaan antara `pick`, `squash`, `fixup`, `reword`, dan `drop`?

## 18. Mini Lab — Interactive Rebase dan Squash

**Objective:** Mempraktikkan penggabungan beberapa commit menjadi satu commit menggunakan Interactive Rebase.

Buat repository latihan:

```bash
mkdir interactive-rebase-practice
cd interactive-rebase-practice
git init
git branch -M main
```

Buat commit pertama:

```bash
echo "Initial project" > README.md
git add README.md
git commit -m "Initial commit"
```

Buat tiga commit berikutnya:

```bash
echo "Feature implementation" >> README.md
git add README.md
git commit -m "Add feature"

echo "Fix feature implementation" >> README.md
git add README.md
git commit -m "Fix feature"

echo "Improve feature documentation" >> README.md
git add README.md
git commit -m "Improve feature documentation"
```

Periksa commit history:

```bash
git log --oneline
```

Mulai Interactive Rebase:

```bash
git rebase -i HEAD~3
```

Dalam editor, ubah daftar commit sehingga commit pertama tetap `pick`, sementara dua commit berikutnya menjadi `squash`.

Contoh:

```text
pick HASH1 Add feature
squash HASH2 Fix feature
squash HASH3 Improve feature documentation
```

Simpan perubahan dan selesaikan commit message jika diminta.

Periksa hasil:

```bash
git log --oneline
git status
```

### Expected Result

Tiga commit fitur berhasil digabungkan menjadi satu commit yang mewakili pekerjaan fitur.

### Pertanyaan Eksperimen

1. Berapa jumlah commit sebelum Squash?
2. Berapa jumlah commit setelah Squash?
3. Apakah isi file README.md berubah atau tetap mempertahankan seluruh perubahan?
4. Apa perbedaan commit history sebelum dan sesudah Interactive Rebase?

> [!WARNING]
> Gunakan repository lokal khusus latihan. Interactive Rebase menulis ulang commit history, sehingga jangan melakukan eksperimen ini pada branch bersama tanpa koordinasi.

## 19. Checklist

- [ ] Memahami pengertian Interactive Rebase.
- [ ] Memahami fungsi `git rebase -i`.
- [ ] Memahami penggunaan `HEAD~4`.
- [ ] Memahami perintah `pick`.
- [ ] Memahami perintah `squash`.
- [ ] Memahami perintah `fixup`.
- [ ] Memahami perintah `reword`.
- [ ] Memahami perintah `edit`.
- [ ] Memahami perintah `drop`.
- [ ] Memahami proses penggabungan commit.
- [ ] Menyelesaikan Knowledge Check.
- [ ] Menjawab Technical Interview Simulation.
- [ ] Menyelesaikan Mini Lab.

## 20. Referensi

- KodeKloud — Git for Beginners: Interactive Rebasing
- Git Documentation: https://git-scm.com/doc
- Git Rebase Documentation: https://git-scm.com/docs/git-rebase
- Atlassian — Interactive Rebase Tutorial: https://www.atlassian.com/git/tutorials/rewriting-history
