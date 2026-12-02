
# Lab: Resetting and Reverting

> **Level:** Beginner  
> **Estimasi waktu:** 45–60 menit  
> **Environment:** Windows PowerShell + Git  
> **Related Topic:** Git for Beginners – Resetting and Reverting

## Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Membatalkan commit menggunakan `git revert`.
2. Memahami bagaimana revert mempertahankan commit history.
3. Menggunakan `git reset --soft` untuk membatalkan commit sambil mempertahankan perubahan di staging area.
4. Menggunakan `git reset --hard` untuk membatalkan commit sekaligus membuang perubahan lokal.
5. Membandingkan kondisi repository setelah ketiga metode dijalankan.

## Skenario

Kamu adalah seorang developer yang sedang mengerjakan project dokumentasi.

Kamu membuat commit untuk menambahkan file `third_story.md`. Setelah melakukan commit, kamu menyadari bahwa perubahan tersebut tidak diperlukan.

Kamu akan mencoba tiga cara untuk membatalkan commit tersebut:

- Revert: membatalkan perubahan dengan commit baru.
- Soft Reset: membatalkan commit tetapi mempertahankan perubahan.
- Hard Reset: membatalkan commit sekaligus membuang perubahan lokal.

Setiap metode akan diuji pada branch terpisah agar hasilnya tidak saling memengaruhi.

## Prasyarat

Pastikan sudah tersedia:

- Windows PowerShell.
- Git sudah terinstall.
- Git dapat dijalankan menggunakan perintah `git --version`.

## Arsitektur Repository

```mermaid
flowchart TD
    A["Initial Commit"] --> B["Base Branch"]
    B --> C["revert-practice"]
    B --> D["soft-practice"]
    B --> E["hard-practice"]
    C --> F["git revert"]
    D --> G["git reset --soft"]
    E --> H["git reset --hard"]
```

## Task 1 — Setup Repository

**Objective:** Membuat repository Git lokal untuk praktik Resetting and Reverting.

### Steps

1. Buka Windows PowerShell.
2. Masuk ke folder Documents.
3. Buat folder lab.
4. Inisialisasi repository Git.
5. Pastikan branch aktif bernama `main`.

### Commands

```powershell
# Masuk ke folder Documents
cd $HOME\Documents

# Membuat folder lab
mkdir git-reset-revert-lab

# Masuk ke folder lab
cd git-reset-revert-lab

# Inisialisasi repository
git init

# Mengubah nama branch menjadi main
git branch -M main

# Melihat branch aktif
git branch --show-current

# Memeriksa kondisi repository
git status
```

### Expected Output

- Repository berhasil diinisialisasi.
- Branch aktif bernama `main`.
- Working tree masih kosong.
- Belum terdapat commit.

### Verification

```powershell
git branch --show-current
git status
```

### Screenshot Guidance

Ambil screenshot PowerShell yang memperlihatkan:

- Perintah `git init`.
- Hasil `git branch --show-current`.
- Hasil `git status`.

---

## Task 2 — Membuat Initial Commit

**Objective:** Membuat commit awal yang akan menjadi dasar ketiga skenario latihan.

### Steps

1. Buat file `story.txt`.
2. Isi file dengan teks awal.
3. Tambahkan file ke staging area.
4. Buat initial commit.

### Commands

```powershell
# Membuat file story.txt
Set-Content story.txt "Project Story"

# Melihat isi file
Get-Content story.txt

# Menambahkan file ke staging area
git add story.txt

# Membuat initial commit
git commit -m "Initial commit"

# Melihat riwayat commit
git log --oneline
```

### Expected Output

Repository memiliki satu commit:

```text
Initial commit
```

File `story.txt` berisi:

```text
Project Story
```

### Verification

```powershell
git status
git log --oneline
```

---

## Task 3 — Membuat Branch untuk Setiap Skenario

**Objective:** Membuat tiga branch yang masing-masing dimulai dari initial commit.

### Steps

Buat branch berikut:

- `revert-practice`
- `soft-practice`
- `hard-practice`

### Commands

```powershell
# Membuat branch untuk latihan revert
git branch revert-practice

# Membuat branch untuk latihan soft reset
git branch soft-practice

# Membuat branch untuk latihan hard reset
git branch hard-practice

# Melihat seluruh branch
git branch
```

### Expected Output

```text
  hard-practice
* main
  revert-practice
  soft-practice
```

Tanda `*` menunjukkan branch yang sedang aktif.

### Verification

```powershell
git branch
git log --oneline --all
```

---

## Task 4 — Simulasi Commit yang Akan Dibatalkan

**Objective:** Membuat commit yang menambahkan `third_story.md` pada setiap branch latihan.

### Steps

Lakukan langkah berikut pada masing-masing branch:

1. Pindah ke branch latihan.
2. Buat file `third_story.md`.
3. Tambahkan file ke staging area.
4. Buat commit.

### Commands

Contoh untuk branch `revert-practice`:

```powershell
# Pindah ke branch revert-practice
git switch revert-practice

# Membuat file cerita ketiga
Set-Content third_story.md "This is the third story."

# Menambahkan file ke staging area
git add third_story.md

# Membuat commit
git commit -m "Added third story"

# Melihat riwayat commit
git log --oneline
```

Ulangi langkah yang sama untuk `soft-practice` dan `hard-practice`.

### Verification

```powershell
git branch --all
git log --oneline --all --graph
```

Pastikan ketiga branch memiliki commit `Added third story`.

---

## Task 5 — Membatalkan Commit Menggunakan Git Revert

**Objective:** Membatalkan penambahan `third_story.md` tanpa menghapus commit sebelumnya dari history.

### Steps

1. Pastikan berada di branch `revert-practice`.
2. Identifikasi commit `Added third story`.
3. Jalankan `git revert` menggunakan hash commit tersebut.
4. Periksa hasilnya.

### Commands

```powershell
# Berpindah ke branch revert-practice
git switch revert-practice

# Melihat riwayat commit
git log --oneline

# Membatalkan commit yang menambahkan third_story.md
git revert <commit-hash>
```

Ganti `<commit-hash>` dengan hash commit `Added third story` milik branch tersebut.

Jika Git membuka editor untuk pesan commit, simpan dan tutup editor untuk menyelesaikan proses revert.

### Verification

```powershell
# Melihat riwayat commit
git log --oneline

# Memeriksa isi repository
Get-ChildItem

# Memeriksa status
git status
```

### Expected Output

- Commit `Added third story` tetap ada dalam history.
- Git membuat commit baru untuk membatalkan perubahan.
- File `third_story.md` sudah tidak ada.
- Working tree bersih.

---

## Task 6 — Membatalkan Commit Menggunakan Git Reset Soft

**Objective:** Membatalkan commit terakhir tetapi tetap mempertahankan perubahan di staging area.

### Steps

1. Pindah ke branch `soft-practice`.
2. Pastikan commit `Added third story` merupakan commit terakhir.
3. Jalankan soft reset.
4. Periksa staging area.

### Commands

```powershell
# Berpindah ke branch soft-practice
git switch soft-practice

# Melihat riwayat commit
git log --oneline

# Membatalkan commit terakhir dengan soft reset
git reset --soft HEAD~1

# Memeriksa kondisi repository
git status
```

### Expected Output

```text
Changes to be committed:
  new file:   third_story.md
```

Artinya:

- Commit `Added third story` sudah tidak berada dalam history branch saat ini.
- File `third_story.md` masih tersedia.
- Perubahan masih berada di staging area.

### Verification

```powershell
# Melihat status repository
git status

# Melihat riwayat commit
git log --oneline

# Memeriksa file
Get-Content third_story.md
```

---

## Task 7 — Membatalkan Commit Menggunakan Git Reset Hard

**Objective:** Membatalkan commit terakhir sekaligus membuang perubahan yang diperkenalkan oleh commit tersebut.

### Steps

1. Pindah ke branch `hard-practice`.
2. Pastikan commit `Added third story` merupakan commit terakhir.
3. Jalankan hard reset.
4. Periksa keberadaan file dan status repository.

### Commands

```powershell
# Berpindah ke branch hard-practice
git switch hard-practice

# Melihat riwayat commit
git log --oneline

# Membatalkan commit dan membuang perubahan lokal
git reset --hard HEAD~1

# Melihat riwayat commit
git log --oneline

# Memeriksa status repository
git status

# Memeriksa keberadaan file
Test-Path third_story.md
```

### Expected Output

```text
HEAD is now at <hash> Initial commit
```

Hasil `Test-Path`:

```text
False
```

Artinya file `third_story.md` sudah tidak tersedia pada working directory.

> [!WARNING]
> Jangan menjalankan `git reset --hard` pada repository project utama tanpa memastikan perubahan yang akan dibuang memang tidak diperlukan.

---

## Task 8 — Negative Test: Memasukkan Commit Hash yang Tidak Valid

**Objective:** Memahami respons Git ketika commit hash yang diberikan tidak ditemukan.

### Steps

Pastikan berada di branch `revert-practice`, kemudian jalankan:

```powershell
# Berpindah ke branch revert-practice
git switch revert-practice

# Mencoba revert menggunakan hash yang tidak valid
git revert 0000000
```

### Expected Output

Git akan menampilkan pesan error karena commit tersebut tidak ditemukan.

### Verification

```powershell
# Memeriksa status repository
git status

# Melihat riwayat commit
git log --oneline
```

Pastikan tidak ada operasi revert yang tertinggal dalam kondisi berjalan.

---

## Task 9 — Perbandingan Hasil Ketiga Metode

**Objective:** Membandingkan dampak revert, soft reset, dan hard reset.

### Commands

```powershell
# Melihat semua branch
git branch

# Melihat riwayat semua branch
git log --oneline --all --graph

# Melihat status branch revert-practice
git switch revert-practice
git status
Test-Path third_story.md

# Melihat status branch soft-practice
git switch soft-practice
git status
Test-Path third_story.md

# Melihat status branch hard-practice
git switch hard-practice
git status
Test-Path third_story.md
```

### Expected Comparison

| Metode | Commit Added third story | File tersedia | Staging Area |
|---|---|---|---|
| Revert | Tetap dalam history | Tidak | Bersih |
| Reset Soft | Tidak dalam history branch | Ya | Berisi perubahan |
| Reset Hard | Tidak dalam history branch | Tidak | Bersih |

---

## Challenge Tambahan

**Objective:** Memahami bagaimana memilih metode pembatalan commit berdasarkan situasi kerja.

Jawab skenario berikut:

1. Kamu sudah melakukan push commit ke remote repository, lalu menemukan bug. Metode apa yang sebaiknya digunakan?
2. Kamu baru saja membuat commit lokal, tetapi ingin memperbaiki perubahan sebelum membuat commit baru. Metode apa yang digunakan?
3. Kamu membuat commit yang seluruh perubahannya tidak diperlukan dan ingin membuangnya dari branch lokal. Metode apa yang digunakan?

Jelaskan alasan pemilihan setiap metode.

## Cleanup

Setelah semua latihan selesai, kamu dapat menghapus repository latihan.

> [!WARNING]
> Perintah berikut menghapus seluruh folder lab beserta repository dan file di dalamnya. Pastikan tidak ada file yang masih dibutuhkan.

```powershell
# Kembali ke folder Documents
cd $HOME\Documents

# Menghapus folder lab
Remove-Item -Recurse -Force .\git-reset-revert-lab
```

## Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| `fatal: bad revision` | Hash commit tidak valid | Periksa `git log --oneline`. |
| Revert membuka editor | Git membutuhkan konfirmasi pesan commit | Simpan dan tutup editor. |
| File masih ada setelah soft reset | Soft reset mempertahankan perubahan | Periksa staging area menggunakan `git status`. |
| File hilang setelah hard reset | Perubahan sudah dibuang dari working directory | Pastikan hal ini memang yang diinginkan. |
| Branch tidak ditemukan | Branch belum dibuat atau salah penulisan | Periksa menggunakan `git branch`. |

## Refleksi

Setelah menyelesaikan lab, jawab pertanyaan berikut:

1. Apa perbedaan hasil `git revert` dan `git reset`?
2. Mengapa `git reset --soft` masih mempertahankan perubahan?
3. Mengapa `git reset --hard` perlu digunakan dengan hati-hati?
4. Metode mana yang paling sesuai untuk repository kolaboratif? Mengapa?

## Checklist Penyelesaian

- [ ] Membuat repository latihan.
- [ ] Membuat initial commit.
- [ ] Membuat tiga branch latihan.
- [ ] Membuat commit `Added third story` pada setiap branch.
- [ ] Mempraktikkan `git revert`.
- [ ] Mempraktikkan `git reset --soft`.
- [ ] Mempraktikkan `git reset --hard`.
- [ ] Melakukan negative test.
- [ ] Membandingkan hasil ketiga metode.
- [ ] Menyelesaikan challenge tambahan.
- [ ] Mengambil screenshot untuk dokumentasi.

## Referensi

- [KodeKloud – Resetting and Reverting](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/a97b24ef-7f5a-4dae-9177-aa517786273c)
- [KodeKloud – Practice Lab](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/97872df7-b164-4b05-8a51-3c35fcc217f4)
- [Git Documentation – git revert](https://git-scm.com/docs/git-revert)
- [Git Documentation – git reset](https://git-scm.com/docs/git-reset)
