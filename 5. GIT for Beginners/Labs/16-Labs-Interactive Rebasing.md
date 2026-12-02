
# Lab: Git Interactive Rebase — Squash and Clean Commit History

> **Level:** Beginner – Intermediate  
> **Durasi:** 60–90 menit  
> **Environment:** Windows PowerShell, Git, VS Code (opsional)  
> **Related Topic:** Git Rebase, Interactive Rebase, Commit History

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Membuat beberapa commit untuk satu pekerjaan.
- Memeriksa commit history.
- Menjalankan Interactive Rebase menggunakan `git rebase -i`.
- Memahami penggunaan `HEAD~N`.
- Menggabungkan beberapa commit menggunakan `squash`.
- Mengubah commit message menggunakan `reword`.
- Menggabungkan commit menggunakan `fixup`.
- Menghapus commit menggunakan `drop`.
- Memverifikasi hasil perubahan commit history.

## 2. Skenario

Kamu sedang mengembangkan fitur dokumentasi deployment aplikasi.

Selama pengembangan, kamu membuat beberapa commit kecil:

```text
Add deployment documentation
Fix deployment documentation
Update deployment example
Improve deployment explanation
```

Setelah pekerjaan selesai, kamu menyadari bahwa empat commit tersebut sebenarnya merupakan satu pekerjaan.

Sebelum mengajukan Pull Request, kamu ingin merapikan commit history agar lebih mudah dipahami reviewer.

## 3. Arsitektur

```mermaid
flowchart TD
    A["Create Git Repository"] --> B["Create Initial Commit"]
    B --> C["Create Multiple Feature Commits"]
    C --> D["Inspect Commit History"]
    D --> E["Interactive Rebase"]
    E --> F["Squash Commits"]
    F --> G["Reword Commit Message"]
    G --> H["Verify Clean History"]
```

## 4. Prasyarat

Pastikan Git sudah terinstal:

```powershell
git --version
```

Periksa konfigurasi Git:

```powershell
git config --global user.name
git config --global user.email
```

Untuk lab ini, gunakan Git Bash atau editor yang sudah dikonfigurasi dengan Git jika diperlukan.

---

## Task 1 — Menyiapkan Repository

**Objective:** Membuat repository lokal untuk eksperimen Interactive Rebase.

### Steps

1. Buka Windows PowerShell.
2. Masuk ke direktori Documents:

```powershell
cd $HOME\Documents
```

3. Buat direktori lab:

```powershell
mkdir interactive-rebase-lab
cd interactive-rebase-lab
```

4. Inisialisasi repository:

```powershell
git init
```

5. Gunakan branch `main`:

```powershell
git branch -M main
```

6. Periksa branch:

```powershell
git branch --show-current
```

7. Periksa status:

```powershell
git status
```

### Verification

Pastikan:

- Repository berhasil dibuat.
- Branch aktif bernama `main`.
- Working tree bersih.

### Expected Result

```text
On branch main

No commits yet

nothing to commit
```

### Screenshot

Ambil screenshot PowerShell yang menampilkan:

- `git init`
- `git branch --show-current`
- `git status`

<details>
<summary>Hint</summary>

Jika direktori `interactive-rebase-lab` sudah ada dari percobaan sebelumnya, gunakan direktori baru atau bersihkan repository lama terlebih dahulu.

</details>

---

## Task 2 — Membuat Initial Commit

**Objective:** Membuat commit awal sebagai dasar pengembangan fitur.

### Steps

Buat file README:

```powershell
@"
# Application Deployment Documentation

This repository contains deployment documentation.
"@ | Set-Content -Encoding utf8 README.md
```

Tambahkan file ke staging area:

```powershell
git add README.md
```

Buat commit:

```powershell
git commit -m "Initial commit"
```

Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan terdapat satu commit:

```text
Initial commit
```

### Screenshot

Ambil screenshot:

- Isi README.md.
- Perintah `git commit`.
- Hasil `git log --oneline`.

<details>
<summary>Hint</summary>

Initial commit menjadi titik awal untuk seluruh commit berikutnya.

</details>

---

## Task 3 — Membuat Multiple Commits

**Objective:** Mensimulasikan pekerjaan yang menghasilkan beberapa commit untuk satu fitur.

### Steps

Buat commit pertama:

```powershell
Add-Content README.md "## Deployment Overview"
git add README.md
git commit -m "Add deployment overview"
```

Buat commit kedua:

```powershell
Add-Content README.md "Application deployment uses Docker."
git add README.md
git commit -m "Add deployment information"
```

Buat commit ketiga:

```powershell
Add-Content README.md "Container images are built before deployment."
git add README.md
git commit -m "Update deployment example"
```

Buat commit keempat:

```powershell
Add-Content README.md "Deployment configuration should be documented."
git add README.md
git commit -m "Improve deployment explanation"
```

Periksa seluruh isi file:

```powershell
Get-Content README.md
```

Periksa commit history:

```powershell
git log --oneline
```

### Verification

Pastikan terdapat lima commit:

1. Initial commit.
2. Add deployment overview.
3. Add deployment information.
4. Update deployment example.
5. Improve deployment explanation.

### Expected Result

```text
<hash> Improve deployment explanation
<hash> Update deployment example
<hash> Add deployment information
<hash> Add deployment overview
<hash> Initial commit
```

Hash aktual akan berbeda.

### Screenshot

Ambil screenshot yang menampilkan:

- Isi README.md.
- Hasil `git log --oneline`.

<details>
<summary>Hint</summary>

Setiap kali kamu menjalankan `git commit`, Git akan membuat satu commit baru.

</details>

---

## Task 4 — Memeriksa Commit History

**Objective:** Memeriksa commit yang akan dirapikan.

### Steps

Jalankan:

```powershell
git log --oneline
```

Periksa grafik:

```powershell
git log --oneline --graph --decorate
```

Periksa jumlah commit:

```powershell
git rev-list --count HEAD
```

Periksa detail commit terakhir:

```powershell
git show HEAD
```

### Verification

Pastikan:

- Ada lima commit dalam repository.
- Empat commit terakhir merupakan pekerjaan dokumentasi deployment.
- Initial commit tidak akan diubah.

### Expected Result

```text
5
```

### Screenshot

Ambil screenshot hasil:

```powershell
git log --oneline --graph --decorate
git rev-list --count HEAD
```

<details>
<summary>Hint</summary>

Kita akan mengubah empat commit terakhir. Initial commit tetap dipertahankan.

</details>

---

## Task 5 — Menjalankan Interactive Rebase

**Objective:** Membuka Interactive Rebase untuk empat commit terakhir.

### Steps

Jalankan:

```powershell
git rebase -i HEAD~4
```

Git akan membuka editor yang menampilkan empat commit.

Contoh:

```text
pick abc1234 Add deployment overview
pick def5678 Add deployment information
pick ghi9012 Update deployment example
pick jkl3456 Improve deployment explanation
```

Perhatikan bahwa daftar commit ditampilkan dari commit yang lebih lama ke commit yang lebih baru.

### Verification

Pastikan editor menampilkan empat commit yang ingin kamu modifikasi.

### Expected Result

Git membuka daftar commit dengan perintah default `pick`.

### Screenshot

Ambil screenshot editor yang menampilkan daftar empat commit.

<details>
<summary>Hint</summary>

Jika Git membuka Vim, tekan `i` untuk masuk ke Insert Mode agar kamu dapat mengedit teks.

Jika Git membuka VS Code, kamu dapat langsung mengedit daftar commit.

</details>

---

## Task 6 — Melakukan Squash

**Objective:** Menggabungkan empat commit pekerjaan dokumentasi menjadi satu commit.

### Steps

Pada editor Interactive Rebase, ubah daftar menjadi:

```text
pick HASH1 Add deployment overview
squash HASH2 Add deployment information
squash HASH3 Update deployment example
squash HASH4 Improve deployment explanation
```

Ganti `HASH1` sampai `HASH4` dengan hash yang ditampilkan Git.

Kemudian simpan dan keluar dari editor.

Git akan meminta commit message hasil penggabungan.

Contoh commit message akhir:

```text
Add deployment documentation
```

Simpan dan keluar dari editor commit message.

### Verification

Jalankan:

```powershell
git log --oneline
```

Periksa jumlah commit:

```powershell
git rev-list --count HEAD
```

### Expected Result

Hasil akhirnya memiliki dua commit:

```text
<hash> Add deployment documentation
<hash> Initial commit
```

Jumlah commit:

```text
2
```

### Screenshot

Ambil screenshot:

- Daftar Interactive Rebase sebelum disimpan.
- Commit message akhir.
- Hasil `git log --oneline`.
- Hasil jumlah commit.

<details>
<summary>Hint — Vim</summary>

Jika menggunakan Vim:

1. Tekan `i` untuk mengedit.
2. Ubah `pick` menjadi `squash`.
3. Tekan `Esc`.
4. Ketik `:wq`.
5. Tekan `Enter`.

Jika editor commit message terbuka, lakukan langkah yang sama untuk menyimpan pesan akhir.

</details>

---

## Task 7 — Menggunakan Reword

**Objective:** Mengubah commit message tanpa mengubah isi perubahan pada commit.

### Steps

1. Periksa riwayat:

```powershell
git log --oneline
```

2. Jalankan:

```powershell
git rebase -i HEAD~2
```

3. Pada daftar commit, ubah tindakan commit dokumentasi dari `pick` menjadi `reword`.

Contoh:

```text
pick HASH1 Initial commit
reword HASH2 Add deployment documentation
```

4. Simpan dan keluar.
5. Git akan membuka editor untuk mengubah commit message.
6. Ubah menjadi:

```text
docs: add deployment documentation
```

7. Simpan dan keluar.

### Verification

```powershell
git log --oneline
```

### Expected Result

Commit message berubah menjadi:

```text
docs: add deployment documentation
```

Isi file README.md tetap sama.

### Screenshot

Ambil screenshot:

- Editor Interactive Rebase.
- Commit message baru.
- Hasil `git log --oneline`.

<details>
<summary>Hint</summary>

`reword` mengubah pesan commit. Tidak digunakan untuk mengubah isi file yang sudah di-commit.

</details>

---

## Task 8 — Menggunakan Fixup

**Objective:** Memahami perbedaan `fixup` dengan `squash`.

### Steps

Buat perubahan tambahan:

```powershell
Add-Content README.md "Documentation maintenance note."
git add README.md
git commit -m "Temporary maintenance note"
```

Periksa riwayat:

```powershell
git log --oneline
```

Jalankan:

```powershell
git rebase -i HEAD~2
```

Ubah daftar commit sehingga commit kedua menggunakan `fixup`.

Contoh:

```text
pick HASH1 docs: add deployment documentation
fixup HASH2 Temporary maintenance note
```

Simpan dan keluar dari editor.

### Verification

```powershell
git log --oneline
```

Periksa isi file:

```powershell
Get-Content README.md
```

### Expected Result

Commit tambahan digabungkan dengan commit sebelumnya, tetapi commit message `Temporary maintenance note` tidak dipertahankan sebagai bagian dari pesan commit akhir.

### Screenshot

Ambil screenshot:

- Daftar Interactive Rebase.
- Hasil commit history.
- Isi README.md.

<details>
<summary>Hint</summary>

Perbedaan utama:

- `squash`: menggabungkan perubahan dan memungkinkan pesan commit digabungkan.
- `fixup`: menggabungkan perubahan tetapi membuang pesan commit yang digabungkan.

</details>

---

## Task 9 — Menggunakan Drop

**Objective:** Memahami cara menghapus commit dari rangkaian Interactive Rebase.

### Steps

Buat commit latihan:

```powershell
Add-Content README.md "Temporary experimental note."
git add README.md
git commit -m "Temporary experimental commit"
```

Periksa riwayat:

```powershell
git log --oneline
```

Jalankan Interactive Rebase untuk dua commit terakhir:

```powershell
git rebase -i HEAD~2
```

Ubah tindakan commit sementara dari `pick` menjadi `drop`.

Contoh:

```text
pick HASH1 docs: add deployment documentation
drop HASH2 Temporary experimental commit
```

Simpan dan keluar dari editor.

### Verification

Periksa:

```powershell
git log --oneline
Get-Content README.md
```

### Expected Result

Commit `Temporary experimental commit` tidak lagi menjadi bagian dari hasil riwayat Rebase.

Perhatikan bahwa perubahan yang hanya terdapat pada commit tersebut juga tidak dipertahankan dalam hasil Rebase.

### Screenshot

Ambil screenshot:

- Daftar Interactive Rebase.
- Hasil commit history.
- Isi README.md setelah proses.

<details>
<summary>Hint</summary>

`drop` menghilangkan commit dari rangkaian Rebase. Pastikan kamu benar-benar ingin menghapus perubahan tersebut.

</details>

---

## Task 10 — Final Verification

**Objective:** Memastikan repository memiliki commit history yang sudah dirapikan.

### Steps

Periksa status:

```powershell
git status
```

Periksa grafik commit:

```powershell
git log --oneline --graph --decorate
```

Periksa isi file:

```powershell
Get-Content README.md
```

Periksa jumlah commit:

```powershell
git rev-list --count HEAD
```

### Verification

Pastikan:

- Working tree bersih.
- Tidak ada proses Rebase yang masih berlangsung.
- Commit history lebih ringkas.
- Isi dokumentasi tetap sesuai hasil perubahan yang dipertahankan.

### Expected Result

Repository memiliki riwayat yang sudah dirapikan menggunakan Interactive Rebase.

### Screenshot

Ambil screenshot final yang memperlihatkan:

- `git status`
- `git log --oneline --graph`
- Isi README.md

---

## 5. Cheat Sheet

```bash
# Melihat commit history
git log --oneline

# Melihat grafik commit
git log --oneline --graph --all

# Menghitung jumlah commit
git rev-list --count HEAD

# Interactive Rebase empat commit terakhir
git rebase -i HEAD~4

# Menggunakan commit
pick HASH

# Mengubah commit message
reword HASH

# Mengedit commit
edit HASH

# Menggabungkan commit dan mempertahankan kesempatan mengedit pesan
squash HASH

# Menggabungkan commit dan membuang pesan tambahan
fixup HASH

# Menghapus commit dari rangkaian Rebase
drop HASH

# Melanjutkan Rebase setelah konflik diselesaikan
git rebase --continue

# Membatalkan Rebase yang sedang berjalan
git rebase --abort
```

## 6. Troubleshooting

| Kendala | Penyebab | Solusi |
|---|---|---|
| Editor tidak terbuka | Git editor belum dikonfigurasi | Konfigurasikan editor Git |
| `invalid upstream` | Jumlah commit yang diminta tidak tersedia | Periksa `git log` dan `HEAD~N` |
| Rebase conflict | Perubahan commit saling bertentangan | Selesaikan konflik lalu lanjutkan Rebase |
| Tidak bisa menyimpan editor | Belum memahami mode editor | Gunakan panduan Vim atau VS Code |
| `No rebase in progress` | Tidak ada Rebase aktif | Periksa `git status` |
| Jumlah commit tidak sesuai | Salah memilih rentang atau tindakan | Periksa kembali daftar Interactive Rebase |

## 7. Cleanup

Repository dapat tetap disimpan sebagai bahan dokumentasi.

Jika ingin menghapusnya, pastikan kamu berada di direktori induk yang benar dan tidak ada file penting di dalamnya.

> [!WARNING]
> Jangan menghapus direktori sebelum memeriksa lokasi dan isi repository.

## 8. Refleksi

1. Apa fungsi `git rebase -i HEAD~4`?
2. Apa perbedaan `pick` dan `squash`?
3. Apa perbedaan `squash` dan `fixup`?
4. Apa fungsi `reword`?
5. Apa dampak menggunakan `drop`?
6. Mengapa Interactive Rebase berguna sebelum Pull Request?

## 9. Checklist Penyelesaian

- [ ] Membuat repository lokal.
- [ ] Membuat initial commit.
- [ ] Membuat beberapa commit.
- [ ] Memeriksa commit history.
- [ ] Menjalankan Interactive Rebase.
- [ ] Menggabungkan commit menggunakan Squash.
- [ ] Mengubah commit message menggunakan Reword.
- [ ] Menggabungkan commit menggunakan Fixup.
- [ ] Menghapus commit menggunakan Drop.
- [ ] Memverifikasi hasil akhir.
- [ ] Mengambil screenshot.
- [ ] Menjawab pertanyaan refleksi.

## 10. Referensi

- Git Rebase: https://git-scm.com/docs/git-rebase
- Git Documentation: https://git-scm.com/doc
- Atlassian Interactive Rebase: https://www.atlassian.com/git/tutorials/rewriting-history
