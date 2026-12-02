
# Lab: Git Reflog – Recover Lost Commits

> **Level:** Beginner  
> **Estimasi waktu:** 30–45 menit  
> **Environment:** Windows PowerShell + Git  
> **Related Topic:** Git for Beginners – Reflog

## Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Membuat beberapa commit dalam repository.
2. Melakukan simulasi kehilangan commit menggunakan `git reset --hard`.
3. Memeriksa riwayat aktivitas repository menggunakan `git reflog`.
4. Menemukan commit yang tidak lagi terlihat dalam branch history.
5. Memulihkan commit menggunakan commit hash dari reflog.
6. Memahami perbedaan `git log` dan `git reflog`.

## Skenario

Kamu adalah seorang developer bernama Sarah yang sedang mengerjakan project dokumentasi cerita.

Kamu telah membuat tiga commit:

- Initial commit
- Added second story
- Added third story

Karena merasa commit ketiga tidak diperlukan, kamu menjalankan:

```bash
git reset --hard HEAD~1
```

Namun, setelah melakukan reset, kamu menyadari bahwa commit ketiga ternyata penting.

Kamu harus menggunakan Git Reflog untuk menemukan dan memulihkan commit tersebut.

## Prasyarat

- Windows PowerShell.
- Git sudah terinstall.
- Memahami Git Commit.
- Memahami Git Reset.
- Memahami konsep HEAD.

## Arsitektur

```mermaid
flowchart TD
    A["Initial Commit"] --> B["Added second story"]
    B --> C["Added third story"]
    C --> D["git reset --hard HEAD~1"]
    D --> E["Commit ketiga tidak terlihat di branch"]
    E --> F["git reflog"]
    F --> G["Menemukan commit hash"]
    G --> H["git reset --hard commit-hash"]
    H --> I["Commit ketiga berhasil dipulihkan"]
```

## Task 1 — Setup Repository

**Objective:** Membuat repository Git lokal untuk praktik recovery menggunakan reflog.

### Steps

1. Buka Windows PowerShell.
2. Masuk ke folder Documents.
3. Buat folder lab.
4. Inisialisasi repository.
5. Ubah nama branch menjadi `main`.

### Commands

```powershell
# Masuk ke folder Documents
cd $HOME\Documents

# Membuat folder lab
mkdir git-reflog-lab

# Masuk ke folder lab
cd git-reflog-lab

# Inisialisasi repository
git init

# Mengubah nama branch menjadi main
git branch -M main

# Memeriksa branch aktif
git branch --show-current

# Memeriksa kondisi repository
git status
```

### Expected Output

- Repository berhasil diinisialisasi.
- Branch aktif bernama `main`.
- Working tree bersih.
- Belum ada commit.

### Screenshot Guidance

Ambil screenshot terminal yang memperlihatkan:
- Perintah `git init`.
- Branch aktif `main`.
- Hasil `git status`.

---

## Task 2 — Membuat Initial Commit

**Objective:** Membuat commit pertama sebagai dasar riwayat repository.

### Commands

```powershell
# Membuat file cerita pertama
Set-Content first_story.md "This is the first story."

# Memeriksa isi file
Get-Content first_story.md

# Menambahkan file ke staging area
git add first_story.md

# Membuat initial commit
git commit -m "Initial commit"

# Melihat riwayat commit
git log --oneline
```

### Expected Output

```text
<hash> Initial commit
```

Repository sekarang memiliki satu commit.

---

## Task 3 — Membuat Commit Kedua

**Objective:** Menambahkan cerita kedua dan membuat commit baru.

### Commands

```powershell
# Membuat file cerita kedua
Set-Content second_story.md "This is the second story."

# Menambahkan file ke staging area
git add second_story.md

# Membuat commit kedua
git commit -m "Added second story"

# Melihat riwayat commit
git log --oneline
```

### Expected Output

```text
<hash> Added second story
<hash> Initial commit
```

---

## Task 4 — Membuat Commit Ketiga

**Objective:** Menambahkan cerita ketiga yang nantinya akan dihapus dari branch history.

### Commands

```powershell
# Membuat file cerita ketiga
Set-Content third_story.md "This is the third story."

# Menambahkan file ke staging area
git add third_story.md

# Membuat commit ketiga
git commit -m "Added third story"

# Melihat riwayat commit
git log --oneline
```

### Expected Output

```text
<hash> Added third story
<hash> Added second story
<hash> Initial commit
```

Pastikan terdapat tiga commit sebelum melanjutkan.

---

## Task 5 — Simulasi Kehilangan Commit dengan Hard Reset

**Objective:** Mensimulasikan kesalahan ketika developer tidak sengaja menghapus commit penting dari branch history.

> [!WARNING]
> Task ini menggunakan `git reset --hard`. Perintah tersebut membuang perubahan lokal. Pastikan repository hanya berisi pekerjaan latihan dan seluruh perubahan penting sudah di-commit.

### Steps

1. Pastikan branch aktif adalah `main`.
2. Periksa riwayat commit.
3. Jalankan hard reset satu commit ke belakang.
4. Periksa kembali riwayat commit.
5. Pastikan file cerita ketiga sudah tidak ada.

### Commands

```powershell
# Memastikan branch aktif
git branch --show-current

# Melihat riwayat sebelum reset
git log --oneline

# Menghapus commit terakhir dari branch history
git reset --hard HEAD~1

# Melihat riwayat setelah reset
git log --oneline

# Memeriksa keberadaan file cerita ketiga
Test-Path third_story.md

# Memeriksa status repository
git status
```

### Expected Output

Sebelum reset:

```text
<hash> Added third story
<hash> Added second story
<hash> Initial commit
```

Setelah reset:

```text
<hash> Added second story
<hash> Initial commit
```

Hasil `Test-Path`:

```text
False
```

Commit ketiga tidak lagi terlihat pada history branch saat ini.

---

## Task 6 — Memeriksa Git Reflog

**Objective:** Menemukan catatan aktivitas sebelum hard reset.

### Commands

```powershell
# Melihat riwayat aktivitas HEAD
git reflog
```

### Expected Output

Contoh:

```text
<hash-A> HEAD@{0}: reset: moving to HEAD~1
<hash-B> HEAD@{1}: commit: Added third story
<hash-C> HEAD@{2}: commit: Added second story
<hash-D> HEAD@{3}: commit: Initial commit
```

### Analisis

Perhatikan bagian berikut:

```text
HEAD@{0}: reset: moving to HEAD~1
HEAD@{1}: commit: Added third story
```

Artinya:

- `HEAD@{0}` adalah aktivitas reset terbaru.
- `HEAD@{1}` adalah posisi HEAD sebelum reset.
- Commit `Added third story` masih dapat ditemukan melalui catatan reflog.

Catat commit hash dari `Added third story`.

### Verification

```powershell
# Melihat detail commit yang ingin dipulihkan
git show <commit-hash>
```

Ganti `<commit-hash>` dengan hash yang ditemukan pada reflog.

---

## Task 7 — Memulihkan Commit

**Objective:** Mengembalikan branch ke commit sebelum hard reset.

### Steps

1. Identifikasi hash commit `Added third story`.
2. Pastikan hash yang dipilih benar.
3. Jalankan reset menggunakan hash tersebut.
4. Periksa riwayat commit.
5. Pastikan file cerita ketiga kembali tersedia.

### Commands

```powershell
# Memulihkan posisi branch ke commit yang ditemukan
git reset --hard <commit-hash>

# Melihat riwayat commit
git log --oneline

# Memeriksa keberadaan file
Test-Path third_story.md

# Memeriksa isi file
Get-Content third_story.md

# Memeriksa status repository
git status
```

### Expected Output

Riwayat repository kembali menjadi:

```text
<hash> Added third story
<hash> Added second story
<hash> Initial commit
```

Hasil `Test-Path`:

```text
True
```

File `third_story.md` kembali tersedia.

---

## Task 8 — Membandingkan Git Log dan Git Reflog

**Objective:** Memahami perbedaan riwayat commit dan riwayat aktivitas repository.

### Commands

```powershell
# Melihat riwayat commit
git log --oneline

# Melihat riwayat aktivitas HEAD
git reflog
```

### Analisis

Perhatikan perbedaan informasi yang ditampilkan:

| Git Log | Git Reflog |
|---|---|
| Menampilkan riwayat commit. | Menampilkan riwayat perubahan referensi. |
| Memperlihatkan commit dalam history yang diperiksa. | Dapat menunjukkan posisi commit sebelum reset. |
| Tidak berfokus pada aktivitas reset. | Mencatat aktivitas reset. |
| Berguna untuk memeriksa perubahan project. | Berguna untuk recovery repository. |

---

## Challenge Tambahan

**Objective:** Menguji kemampuan recovery tanpa mengikuti instruksi secara langsung.

Buat commit baru bernama:

```text
Added fourth story
```

Kemudian lakukan simulasi berikut:

1. Jalankan hard reset satu commit ke belakang.
2. Periksa `git log`.
3. Temukan commit keempat menggunakan `git reflog`.
4. Pulihkan commit keempat menggunakan hash-nya.
5. Verifikasi file cerita keempat kembali tersedia.

**Pertanyaan:** Mengapa commit yang tidak terlihat dalam `git log` masih dapat ditemukan melalui `git reflog`?

---

## Cleanup

Setelah semua latihan selesai, repository dapat dihapus jika sudah tidak dibutuhkan.

> [!WARNING]
> Perintah berikut menghapus seluruh folder latihan.

```powershell
# Kembali ke Documents
cd $HOME\Documents

# Menghapus folder lab
Remove-Item -Recurse -Force .\git-reflog-lab
```

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Commit tidak terlihat di git log | Branch sudah di-reset ke commit sebelumnya. | Periksa `git reflog`. |
| Tidak menemukan commit hash | Salah membaca output reflog. | Cari baris dengan pesan commit yang diinginkan. |
| File tidak kembali | Hash commit yang digunakan salah. | Periksa `git show <commit-hash>`. |
| Reflog tidak menampilkan aktivitas lama | Catatan reflog sudah kedaluwarsa atau dibersihkan. | Periksa backup atau referensi lain yang tersedia. |
| Hard reset menghapus perubahan | Perubahan belum diamankan dalam commit. | Hindari reset sebelum memeriksa status dan menyimpan perubahan penting. |

## Refleksi

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa yang terjadi ketika menjalankan `git reset --hard HEAD~1`?
2. Mengapa commit masih dapat ditemukan setelah tidak terlihat di git log?
3. Apa fungsi `HEAD@{1}`?
4. Bagaimana cara memulihkan commit yang tidak sengaja di-reset?
5. Mengapa reflog penting dalam troubleshooting Git?

## Checklist Penyelesaian

- [ ] Membuat repository Git.
- [ ] Membuat initial commit.
- [ ] Membuat commit kedua.
- [ ] Membuat commit ketiga.
- [ ] Melakukan simulasi hard reset.
- [ ] Memeriksa riwayat menggunakan git log.
- [ ] Memeriksa aktivitas menggunakan git reflog.
- [ ] Menemukan commit yang hilang.
- [ ] Memulihkan commit menggunakan hash.
- [ ] Memverifikasi file kembali tersedia.
- [ ] Menyelesaikan challenge tambahan.
- [ ] Mengambil screenshot dokumentasi.

## Referensi

- [KodeKloud – Reflog](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/53db1871-6483-488a-97c3-3cfa5332bb26)
- [Git Documentation – git reflog](https://git-scm.com/docs/git-reflog)
- [Git Documentation – git reset](https://git-scm.com/docs/git-reset)
