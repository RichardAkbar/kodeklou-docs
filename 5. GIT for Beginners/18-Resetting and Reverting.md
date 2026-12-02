
# Resetting and Reverting

> **Level:** Beginner  
> **Category:** Git Fundamentals – Undoing Changes  
> **Course:** KodeKloud – Git for Beginners  
> **Video:** [Resetting and Reverting](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/a97b24ef-7f5a-4dae-9177-aa517786273c)  
> **Practice Lab:** [Resetting and Reverting Lab](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/97872df7-b164-4b05-8a51-3c35fcc217f4)

---

## TL;DR

- `git revert` membatalkan perubahan dari commit tertentu dengan membuat commit baru. Riwayat Git tetap dipertahankan.
- `git reset --soft` memindahkan pointer branch ke commit sebelumnya, tetapi perubahan dari commit yang dibatalkan tetap berada di staging area.
- `git reset --hard` memindahkan pointer branch sekaligus membuang perubahan pada working directory dan staging area.
- `git revert` cocok untuk membatalkan perubahan pada branch yang sudah dibagikan kepada tim.
- `git reset` digunakan untuk mengatur ulang posisi branch, terutama ketika ingin memperbaiki riwayat commit lokal.

## Prasyarat

Sebelum mempelajari materi ini, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Repository | Tempat Git menyimpan riwayat dan perubahan project. |
| Commit | Snapshot perubahan yang disimpan dalam Git. |
| Branch | Pointer yang menunjukkan jalur perkembangan commit. |
| HEAD | Referensi yang menunjukkan posisi commit atau branch yang sedang aktif. |
| Working Directory | Direktori tempat file project dikerjakan. |
| Staging Area | Area untuk menyiapkan perubahan sebelum commit. |
| Commit History | Riwayat commit dalam repository. |

## Konsep Inti

### 1. Mengapa Kita Membutuhkan Resetting dan Reverting?

Dalam proses pengembangan software, terkadang developer melakukan commit terhadap perubahan yang ternyata tidak diperlukan.

Contohnya:
- Developer menambahkan file yang seharusnya tidak dimasukkan.
- Perubahan yang sudah di-commit ternyata menyebabkan masalah.
- Developer ingin membatalkan commit terakhir.
- Developer ingin mengembalikan project ke kondisi commit sebelumnya.

Git menyediakan dua pendekatan utama untuk membatalkan perubahan commit:

1. **Reverting:** Membuat commit baru yang membalikkan perubahan dari commit sebelumnya.
2. **Resetting:** Memindahkan posisi branch ke commit sebelumnya dengan pilihan untuk mempertahankan atau membuang perubahan.

### 2. Git Revert

`git revert` digunakan untuk membatalkan perubahan dari commit tertentu tanpa menghapus commit tersebut dari riwayat Git.

Ketika menjalankan revert, Git membuat sebuah commit baru yang berisi kebalikan dari perubahan commit yang ditentukan.

**Contoh kasus:**

Sarah memiliki riwayat commit berikut:

```text
A -- B -- C
```

Keterangan:
- A: Initial commit
- B: Added second story
- C: Added third story

Commit C menambahkan file `third_story.md`. Namun, developer memutuskan bahwa file tersebut tidak diperlukan.

Jalankan:

```bash
git revert 8ad5d
```

Git akan membuat commit baru yang membatalkan perubahan dari commit C.

Hasilnya:

```text
A -- B -- C -- D
```

Keterangan:
- C: Commit yang menambahkan `third_story.md`.
- D: Commit baru yang membatalkan perubahan C.

File `third_story.md` akan dihapus melalui perubahan pada commit D, tetapi commit C tetap tercatat dalam history.

**Karakteristik Git Revert:**

- Membuat commit baru.
- Tidak menghapus commit sebelumnya dari history.
- Membatalkan perubahan yang diperkenalkan oleh commit tertentu.
- Cocok untuk repository yang digunakan bersama oleh banyak developer.

### 3. Git Reset

`git reset` digunakan untuk memindahkan posisi branch ke commit sebelumnya.

Berbeda dengan revert, reset tidak membuat commit baru untuk membatalkan perubahan. Reset mengubah posisi branch dan perilaku perubahan bergantung pada opsi yang digunakan.

Dalam materi ini terdapat dua jenis reset:

- `--soft`
- `--hard`

### 4. Git Reset --soft

Soft reset memindahkan pointer branch ke commit sebelumnya, tetapi tetap mempertahankan perubahan dari commit yang dibatalkan.

Perubahan tersebut akan tetap berada di **Staging Area**.

Contoh:

```bash
git reset --soft HEAD~1
```

Keterangan:
- `git reset`: Mengatur ulang posisi branch.
- `--soft`: Mempertahankan perubahan pada staging area.
- `HEAD~1`: Menunjuk satu commit sebelum commit saat ini.

**Sebelum reset:**

```text
A -- B -- C (HEAD)
```

Commit C menambahkan file `third_story.md`.

**Setelah soft reset:**

```text
A -- B (HEAD)
```

Commit C tidak lagi menjadi bagian dari history branch saat ini. Namun, perubahan yang diperkenalkan oleh commit C masih tersedia di staging area.

Periksa menggunakan:

```bash
git status
```

Contoh output:

```text
On branch sarah

Changes to be committed:
  new file:   third_story.md
```

Artinya:
- Commit terakhir sudah dibatalkan dari posisi branch.
- File `third_story.md` masih tersedia.
- Perubahan masih dalam kondisi staged.
- Developer dapat mengubah atau membuat commit baru dari perubahan tersebut.

### 5. Git Reset --hard

Hard reset memindahkan pointer branch ke commit sebelumnya dan membuang perubahan dari commit yang dibatalkan pada staging area serta working directory.

Contoh:

```bash
git reset --hard HEAD~1
```

**Sebelum reset:**

```text
A -- B -- C (HEAD)
```

**Setelah hard reset:**

```text
A -- B (HEAD)
```

Perubahan yang diperkenalkan oleh commit C dibuang dari kondisi repository saat ini.

Dalam contoh materi, commit C menambahkan file `third_story.md`. Setelah hard reset, file tersebut tidak lagi tersedia.

**Karakteristik Git Reset --hard:**

- Memindahkan pointer branch.
- Menghapus perubahan dari staging area.
- Menghapus perubahan dari working directory.
- Tidak membuat commit baru.
- Berisiko menyebabkan kehilangan perubahan yang belum diamankan.

> [!WARNING]
> `git reset --hard` dapat membuang perubahan lokal yang belum disimpan dalam commit. Periksa kondisi repository menggunakan `git status` sebelum menjalankannya.

## Diagram

### Perbedaan Git Revert dan Git Reset

```mermaid
flowchart TD
    A["Ingin membatalkan perubahan commit"] --> B{"Pilih metode"}
    B --> C["git revert"]
    B --> D["git reset"]
    C --> E["Membuat commit baru"]
    E --> F["History lama tetap ada"]
    D --> G{"Jenis reset"}
    G --> H["--soft"]
    G --> I["--hard"]
    H --> J["Perubahan tetap staged"]
    I --> K["Perubahan lokal dibuang"]
```

### Perbandingan Kondisi Repository

```mermaid
flowchart TD
    A["Commit A → B → C"] --> B{"Metode"}
    B --> C["Revert C"]
    B --> D["Reset --soft HEAD~1"]
    B --> E["Reset --hard HEAD~1"]
    C --> F["A → B → C → D"]
    D --> G["A → B + perubahan staged"]
    E --> H["A → B + perubahan dibuang"]
```

## Cara Kerja / Alur

### A. Alur Git Revert

1. Identifikasi commit yang ingin dibatalkan.
2. Jalankan `git log --oneline` untuk melihat riwayat commit.
3. Salin hash commit yang ingin dibatalkan.
4. Jalankan `git revert <commit-hash>`.
5. Git membuat commit baru yang membalikkan perubahan.
6. Periksa hasilnya menggunakan `git log` dan `git status`.

### B. Alur Git Reset --soft

1. Periksa commit terakhir.
2. Jalankan `git reset --soft HEAD~1`.
3. Pointer branch berpindah ke commit sebelumnya.
4. Perubahan dari commit yang dibatalkan tetap berada di staging area.
5. Periksa menggunakan `git status`.

### C. Alur Git Reset --hard

1. Periksa commit terakhir.
2. Pastikan perubahan yang akan dibuang memang tidak dibutuhkan.
3. Jalankan `git reset --hard HEAD~1`.
4. Pointer branch berpindah ke commit sebelumnya.
5. Perubahan yang dibatalkan dibuang dari working directory dan staging area.

## Cheat Sheet Command

```bash
# Melihat riwayat commit secara ringkas
git log --oneline

# Melihat detail commit tertentu
git show <commit-hash>

# Membatalkan commit dengan membuat commit baru
git revert <commit-hash>

# Membatalkan commit terakhir dan mempertahankan perubahan di staging area
git reset --soft HEAD~1

# Membatalkan commit terakhir dan membuang perubahan lokal
git reset --hard HEAD~1

# Memeriksa kondisi working directory dan staging area
git status

# Melihat riwayat commit dalam bentuk graph
git log --oneline --graph --all
```

## Penerapan di Production

### 1. Git Revert untuk Membatalkan Perubahan yang Sudah Dibagikan

Dalam tim software development, sebuah commit mungkin sudah di-push ke remote repository dan digunakan oleh developer lain.

Jika commit tersebut menyebabkan bug, developer dapat menggunakan `git revert` untuk membatalkan perubahan tanpa menghapus riwayat commit sebelumnya.

Contoh:

```bash
git revert <commit-hash>
git push origin main
```

Pendekatan ini mempertahankan riwayat perubahan sehingga anggota tim tetap dapat mengetahui perubahan yang pernah masuk dan alasan perubahan tersebut dibatalkan.

### 2. Git Reset --soft untuk Memperbaiki Commit Lokal

Developer terkadang melakukan commit terlalu cepat atau lupa memasukkan file tertentu.

Soft reset memungkinkan developer membatalkan commit terakhir tetapi tetap mempertahankan perubahan dalam staging area.

Dengan demikian, perubahan dapat diperiksa kembali sebelum dibuat menjadi commit baru.

### 3. Git Reset --hard untuk Membuang Perubahan Lokal

Hard reset dapat digunakan ketika developer ingin mengembalikan branch lokal ke commit tertentu dan membuang perubahan lokal yang tidak dibutuhkan.

Penggunaannya harus dilakukan dengan hati-hati karena perubahan lokal dapat hilang.

## Perbandingan dengan Alternatif

| Metode | Kelebihan | Kekurangan | Penggunaan |
|---|---|---|---|
| `git revert` | History tetap terjaga dan menghasilkan commit pembatalan baru. | Menambah commit baru dalam history. | Membatalkan perubahan yang sudah dibagikan. |
| `git reset --soft` | Perubahan tetap tersedia di staging area. | Mengubah history branch lokal. | Memperbaiki commit yang belum dibagikan. |
| `git reset --hard` | Mengembalikan branch dan membuang perubahan lokal. | Berisiko kehilangan perubahan. | Membuang perubahan lokal yang tidak diperlukan. |

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Revert menghasilkan conflict | Perubahan dari commit yang dibatalkan bertabrakan dengan perubahan berikutnya. | Selesaikan conflict, stage file, lalu lanjutkan proses revert. |
| Commit tidak ditemukan | Hash commit salah atau tidak tersedia dalam repository. | Periksa `git log --oneline`. |
| File masih muncul setelah soft reset | Soft reset memang mempertahankan perubahan di staging area. | Gunakan `git status` untuk memeriksa staging area. |
| Perubahan hilang setelah hard reset | Hard reset membuang perubahan lokal yang terkait. | Periksa kemungkinan pemulihan melalui reflog jika diperlukan. |

## Glossary

| Istilah | Penjelasan |
|---|---|
| Revert | Membatalkan perubahan commit dengan membuat commit baru. |
| Reset | Memindahkan pointer branch ke commit sebelumnya. |
| Soft Reset | Reset yang mempertahankan perubahan dalam staging area. |
| Hard Reset | Reset yang membuang perubahan pada staging area dan working directory. |
| HEAD | Referensi posisi commit atau branch yang sedang aktif. |
| Commit Hash | Identitas unik sebuah commit. |
| Staging Area | Area persiapan perubahan sebelum commit. |
| Working Directory | Direktori kerja tempat file project berada. |
| Commit History | Riwayat commit dalam repository. |

## Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git menyediakan beberapa cara untuk membatalkan perubahan commit.
2. `git revert` membuat commit baru yang membalikkan perubahan dari commit sebelumnya.
3. `git reset --soft` membatalkan posisi commit tetapi tetap mempertahankan perubahan di staging area.
4. `git reset --hard` membatalkan posisi commit sekaligus membuang perubahan lokal.
5. Pemilihan metode harus mempertimbangkan apakah commit sudah dibagikan kepada anggota tim atau masih berada di repository lokal.

## Checklist

- [ ] Memahami tujuan Git Revert.
- [ ] Memahami cara kerja `git revert`.
- [ ] Memahami perbedaan Git Revert dan Git Reset.
- [ ] Memahami cara kerja `git reset --soft`.
- [ ] Memahami cara kerja `git reset --hard`.
- [ ] Memahami fungsi `HEAD~1`.
- [ ] Mengetahui risiko penggunaan hard reset.
- [ ] Mengetahui kapan menggunakan revert dan reset.

## Referensi

- [KodeKloud – Resetting and Reverting](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/a97b24ef-7f5a-4dae-9177-aa517786273c)
- [Git Documentation – git revert](https://git-scm.com/docs/git-revert)
- [Git Documentation – git reset](https://git-scm.com/docs/git-reset)

## Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali penjelasan di atas.

1. Apa perbedaan utama antara `git revert` dan `git reset`?
2. Mengapa `git revert` lebih sesuai untuk membatalkan commit yang sudah dibagikan kepada tim?
3. Apa yang terjadi pada staging area setelah menjalankan `git reset --soft HEAD~1`?
4. Apa risiko utama menggunakan `git reset --hard HEAD~1`?
5. Jika sebuah commit sudah di-push ke remote repository dan menyebabkan bug, metode apa yang lebih tepat digunakan? Jelaskan alasannya.

## Technical Interview Simulation

Bayangkan kamu sedang mengikuti interview untuk posisi Junior DevOps Engineer.

**Pertanyaan 1:** Apa perbedaan `git revert` dan `git reset` dalam pengelolaan commit history?

**Pertanyaan 2:** Dalam kondisi apa kamu akan menggunakan `git reset --soft` daripada `git reset --hard`?

**Pertanyaan 3:** Tim kamu sudah melakukan push commit yang ternyata menyebabkan masalah pada aplikasi production. Bagaimana kamu akan membatalkan perubahan tersebut tanpa menghilangkan riwayat commit?

## Mini Lab

**Skenario:** Kamu adalah seorang developer yang sedang mengerjakan project dokumentasi. Kamu membuat commit untuk menambahkan file `third_story.md`, tetapi kemudian menyadari bahwa file tersebut tidak diperlukan.

Coba praktikkan tiga metode berikut dalam repository latihan terpisah:

1. Gunakan `git revert` untuk membatalkan penambahan file.
2. Gunakan `git reset --soft HEAD~1` untuk membatalkan commit tetapi mempertahankan perubahan.
3. Gunakan `git reset --hard HEAD~1` untuk membatalkan commit sekaligus membuang perubahan.

**Petunjuk:** Amati perbedaan `git status`, `git log --oneline`, dan keberadaan file setelah setiap metode.

Jangan langsung menjalankan ketiga metode pada repository yang sama tanpa menyiapkan ulang kondisi awalnya.

## Important Notes

- `git revert` tidak menghapus commit target dari history. Git menambahkan commit baru untuk membalikkan perubahannya.
- `git reset --soft` mempertahankan perubahan dalam staging area.
- `git reset --hard` membuang perubahan pada staging area dan working directory.
- `HEAD~1` berarti satu commit sebelum posisi HEAD saat ini.
- Jangan menggunakan `git reset --hard` sembarangan pada repository yang memiliki perubahan penting.
- Untuk pekerjaan kolaboratif, utamakan pemahaman terhadap dampak perubahan history sebelum menggunakan reset.
