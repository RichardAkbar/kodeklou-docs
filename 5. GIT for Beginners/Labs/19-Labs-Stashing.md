
# Lab: Git Stashing

> **Level:** Beginner  
> **Estimasi waktu:** 30–45 menit  
> **Environment:** Windows PowerShell + Git  
> **Related Topic:** Git for Beginners – Stashing

## Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Menyimpan perubahan sementara menggunakan `git stash`.
2. Melihat daftar stash menggunakan `git stash list`.
3. Memeriksa isi stash menggunakan `git stash show`.
4. Mengambil kembali perubahan menggunakan `git stash pop`.
5. Mengambil stash tertentu berdasarkan identifier.
6. Memahami penggunaan stash ketika berpindah branch.

## Skenario

Kamu adalah developer yang sedang mengerjakan cerita ketiga pada branch `sarah`.

Pekerjaan belum selesai sehingga kamu belum ingin membuat commit.

Tiba-tiba rekan kerja meminta kamu memperbaiki typo pada cerita pertama di branch `master`.

Kamu harus:

1. Menyimpan perubahan cerita ketiga menggunakan Git Stash.
2. Berpindah ke branch `master`.
3. Melakukan perbaikan.
4. Kembali ke branch `sarah`.
5. Mengambil kembali perubahan yang sebelumnya disimpan.

## Prasyarat

- Windows PowerShell.
- Git sudah terinstall.
- Memahami Git Repository dan Branch.
- Memahami Working Directory dan Commit.

## Arsitektur

```mermaid
flowchart TD
    A["Branch sarah"] --> B["Mengubah third_story.md"]
    B --> C["git stash"]
    C --> D["Working Tree Bersih"]
    D --> E["Pindah ke master"]
    E --> F["Memperbaiki first_story.md"]
    F --> G["Kembali ke sarah"]
    G --> H["git stash pop"]
    H --> I["Perubahan third_story.md kembali"]
```

## Task 1 — Setup Repository

**Objective:** Membuat repository Git lokal untuk praktik Git Stashing.

### Steps

1. Buka PowerShell.
2. Masuk ke folder Documents.
3. Buat folder lab.
4. Inisialisasi repository.
5. Buat branch `master`.

### Commands

```powershell
# Masuk ke Documents
cd $HOME\Documents

# Membuat folder lab
mkdir git-stashing-lab

# Masuk ke folder lab
cd git-stashing-lab

# Inisialisasi repository
git init

# Mengubah nama branch menjadi master
git branch -M master

# Memeriksa branch aktif
git branch --show-current

# Memeriksa status repository
git status
```

### Expected Output

- Repository berhasil diinisialisasi.
- Branch aktif bernama `master`.
- Working tree bersih.
- Belum ada commit.

### Screenshot Guidance

Ambil screenshot terminal yang memperlihatkan:
- Proses `git init`.
- Branch aktif `master`.
- Status repository.

---

## Task 2 — Membuat Initial Commit

**Objective:** Membuat file cerita sebagai dasar latihan.

### Steps

1. Buat file `first_story.md`.
2. Isi dengan cerita pertama.
3. Buat initial commit.

### Commands

```powershell
# Membuat cerita pertama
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

Repository memiliki satu commit:

```text
Initial commit
```

---

## Task 3 — Membuat Branch Sarah

**Objective:** Membuat branch terpisah untuk pekerjaan Sarah.

### Commands

```powershell
# Membuat branch sarah
git switch -c sarah

# Memeriksa branch aktif
git branch --show-current

# Membuat file cerita ketiga
Set-Content third_story.md "This is the third story."

# Memeriksa isi file
Get-Content third_story.md

# Memeriksa status repository
git status
```

### Expected Output

- Branch aktif: `sarah`.
- File `third_story.md` tersedia.
- File berstatus untracked.
- Belum ada commit baru.

---

## Task 4 — Menyimpan Perubahan Menggunakan Git Stash

**Objective:** Menyimpan pekerjaan Sarah yang belum selesai tanpa membuat commit.

### Commands

```powershell
# Menyimpan perubahan sementara
git stash

# Memeriksa status repository
git status

# Memeriksa daftar stash
git stash list
```

### Expected Output

Perubahan berhasil disimpan dalam stash.

Contoh:

```text
stash@{0}: WIP on sarah: <hash> Initial commit
```

Working tree seharusnya kembali bersih.

**Verification:**

```powershell
git status
git stash list
```

---

## Task 5 — Berpindah ke Branch Master

**Objective:** Membuktikan bahwa stash memungkinkan developer berpindah branch dengan working tree bersih.

### Commands

```powershell
# Berpindah ke master
git switch master

# Memeriksa branch aktif
git branch --show-current

# Memeriksa file
Get-ChildItem

# Memeriksa status repository
git status
```

### Expected Output

- Branch aktif: `master`.
- File `first_story.md` tersedia.
- File `third_story.md` tidak muncul pada branch master.
- Working tree bersih.

---

## Task 6 — Memperbaiki Cerita Pertama

**Objective:** Mensimulasikan perbaikan mendesak pada branch master.

### Commands

```powershell
# Mengubah isi cerita pertama
Set-Content first_story.md "This is the corrected first story."

# Memeriksa hasil perubahan
Get-Content first_story.md

# Menambahkan perubahan ke staging area
git add first_story.md

# Membuat commit perbaikan
git commit -m "Fix typo in first story"

# Memeriksa riwayat commit
git log --oneline
```

### Expected Output

Branch master memiliki commit baru:

```text
Fix typo in first story
```

Perbaikan sudah tersimpan dalam commit.

---

## Task 7 — Kembali ke Sarah dan Mengambil Perubahan

**Objective:** Mengambil kembali pekerjaan Sarah yang sebelumnya disimpan dalam stash.

### Commands

```powershell
# Kembali ke branch sarah
git switch sarah

# Memeriksa branch aktif
git branch --show-current

# Memeriksa status repository
git status

# Mengambil kembali stash terbaru
git stash pop
```

### Verification

```powershell
# Memeriksa isi file
Get-Content third_story.md

# Memeriksa status repository
git status

# Memeriksa daftar stash
git stash list
```

### Expected Output

- File `third_story.md` kembali tersedia.
- Isi file tetap sama seperti sebelum stash.
- File kembali menjadi untracked karena sebelumnya belum pernah di-stage.
- Stash berhasil diterapkan dan dihapus dari daftar jika proses berhasil.

---

## Task 8 — Membuat Beberapa Stash

**Objective:** Memahami bahwa Git dapat menyimpan beberapa stash sekaligus.

### Steps

1. Buat perubahan pertama.
2. Simpan dengan `git stash`.
3. Buat perubahan kedua.
4. Simpan kembali dengan `git stash`.
5. Lihat daftar stash.

### Commands

```powershell
# Menambahkan perubahan pertama
Add-Content third_story.md "First additional paragraph."

# Menyimpan stash pertama
git stash

# Menambahkan perubahan kedua
Add-Content third_story.md "Second additional paragraph."

# Menyimpan stash kedua
git stash

# Melihat seluruh stash
git stash list
```

### Expected Output

Akan terdapat dua stash:

```text
stash@{0}: WIP on sarah: ...
stash@{1}: WIP on sarah: ...
```

`stash@{0}` merupakan stash terbaru.

---

## Task 9 — Memeriksa Stash Tertentu

**Objective:** Melihat ringkasan perubahan dari stash tertentu.

### Commands

```powershell
# Melihat daftar stash
git stash list

# Memeriksa ringkasan stash terbaru
git stash show 'stash@{0}'

# Memeriksa ringkasan stash sebelumnya
git stash show 'stash@{1}'
```

### Expected Output

Git menampilkan file yang berubah dan jumlah penambahan atau penghapusan baris.

---

## Task 10 — Mengambil Stash Tertentu

**Objective:** Mengambil stash berdasarkan identifier, bukan hanya stash terbaru.

### Steps

1. Pastikan masih berada di branch `sarah`.
2. Lihat daftar stash.
3. Ambil stash tertentu menggunakan `git stash pop`.
4. Periksa status dan daftar stash.

### Commands

```powershell
# Memeriksa branch aktif
git branch --show-current

# Melihat daftar stash
git stash list

# Mengambil stash tertentu
git stash pop 'stash@{1}'

# Memeriksa perubahan
git status

# Memeriksa daftar stash setelah pop
git stash list
```

### Expected Output

- Perubahan dari stash yang dipilih diterapkan.
- Jika berhasil, stash yang dipilih dihapus dari daftar.
- Stash lainnya tetap tersedia.

> **Catatan:** Jika terjadi conflict, Git dapat mempertahankan stash agar perubahan tidak hilang. Periksa status dan selesaikan conflict sebelum melanjutkan.

---

## Challenge Tambahan

**Objective:** Menguji pemahaman tentang Git Stash dalam situasi berbeda.

Jawab pertanyaan berikut:

1. Mengapa developer tidak langsung membuat commit ketika pekerjaannya belum selesai?
2. Apa perbedaan `git stash pop` dengan `git stash show`?
3. Apa fungsi `stash@{0}`?
4. Mengapa perlu memeriksa branch sebelum menerapkan stash?
5. Apa yang terjadi jika stash diterapkan pada branch yang memiliki perubahan bertentangan?

## Cleanup

Setelah seluruh latihan selesai, hapus repository latihan jika sudah tidak diperlukan.

> [!WARNING]
> Perintah berikut menghapus seluruh folder lab.

```powershell
# Kembali ke Documents
cd $HOME\Documents

# Menghapus folder latihan
Remove-Item -Recurse -Force .\git-stashing-lab
```

## Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| `No local changes to save` | Tidak ada perubahan yang dapat disimpan. | Periksa `git status`. |
| Stash tidak muncul | Stash belum berhasil dibuat. | Jalankan `git stash list`. |
| File tidak kembali setelah pop | Stash yang dipilih mungkin tidak sesuai. | Periksa identifier dengan `git stash list`. |
| Conflict saat pop | Perubahan stash bertabrakan dengan kondisi branch saat ini. | Selesaikan conflict dan periksa status. |
| Salah branch | Developer tidak memeriksa branch aktif. | Gunakan `git branch --show-current`. |

## Refleksi

1. Bagaimana Git Stash membantu ketika harus berpindah pekerjaan?
2. Mengapa stash berguna untuk pekerjaan yang belum siap di-commit?
3. Apa yang membedakan stash terbaru dan stash sebelumnya?
4. Dalam kondisi apa kamu akan menggunakan Git Stash dalam pekerjaan DevOps?

## Checklist Penyelesaian

- [ ] Membuat repository Git.
- [ ] Membuat initial commit.
- [ ] Membuat branch `sarah`.
- [ ] Membuat perubahan yang belum di-commit.
- [ ] Menyimpan perubahan menggunakan `git stash`.
- [ ] Berpindah ke branch `master`.
- [ ] Melakukan perbaikan pada branch master.
- [ ] Kembali ke branch `sarah`.
- [ ] Mengambil perubahan menggunakan `git stash pop`.
- [ ] Membuat beberapa stash.
- [ ] Melihat daftar stash.
- [ ] Memeriksa stash tertentu.
- [ ] Mengambil stash berdasarkan identifier.
- [ ] Mengambil screenshot dokumentasi.

## Referensi

- [KodeKloud – Stashing](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/ba1e0661-e910-42d7-9b01-b7ec43cb83bb)
- [KodeKloud – Stashing Practice Lab](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/45ba4652-f090-46df-826f-787a596d2fd9)
- [Git Documentation – git stash](https://git-scm.com/docs/git-stash)
