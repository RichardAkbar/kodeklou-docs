
# Lab: Git Log — Commit History Investigation

> **Level:** Beginner  
> **Durasi:** 30–45 menit  
> **Environment:** Windows PowerShell + Git  
> **Related Topic:** Git for Beginners — GIT Log

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Memahami fungsi `git log`.
- Membaca Commit Hash, Author, Date, dan Commit Message.
- Menggunakan `git log --oneline`.
- Membandingkan detail dan ringkasan commit history.
- Mengidentifikasi commit terbaru.
- Menggunakan commit history untuk investigasi perubahan project.

## 2. Skenario

Kamu adalah Junior DevOps Engineer yang sedang mengelola repository dokumentasi infrastructure.

Dalam beberapa hari terakhir, tim melakukan beberapa perubahan:

1. Membuat dokumentasi awal project.
2. Menambahkan dokumentasi monitoring.
3. Menambahkan deployment procedure.
4. Memperbarui konfigurasi monitoring.
5. Memperbarui dokumentasi deployment.

Senior Engineer meminta kamu memeriksa commit history untuk mengetahui perubahan apa saja yang telah dilakukan.

Tugasmu adalah membuat repository latihan, menghasilkan beberapa commit, lalu melakukan investigasi menggunakan Git Log.

## 3. Prasyarat

Pastikan Git sudah terinstall:

```powershell
git --version
```

Periksa identitas Git:

```powershell
git config user.name
git config user.email
```

Jika belum dikonfigurasi:

```powershell
git config --global user.name "Richard Akbar"
git config --global user.email "email-kamu@example.com"
```

Gunakan Windows PowerShell.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Create Project"] --> B["Initialize Git"]
    B --> C["Create Documentation"]
    C --> D["Create Multiple Commits"]
    D --> E["git log"]
    E --> F["Inspect Commit Details"]
    D --> G["git log --oneline"]
    G --> H["Review Commit History"]
    F --> I["Complete Investigation"]
    H --> I
```

## 5. Task 1 — Initialize Git Repository

### Objective

Membuat repository latihan yang akan digunakan untuk menghasilkan commit history.

### Steps

1. Masuk ke Documents:

```powershell
cd $HOME\Documents
```

2. Buat direktori:

```powershell
mkdir git-log-investigation
cd git-log-investigation
```

3. Inisialisasi repository:

```powershell
git init
```

4. Periksa status:

```powershell
git status
```

5. Periksa branch:

```powershell
git branch --show-current
```

### Expected Output

Contoh:

```text
On branch main

No commits yet

nothing to commit
```

Nama branch bisa berbeda, misalnya `master`.

### Verification

- Repository berhasil dibuat.
- Belum ada commit.
- Git dapat membaca status repository.

### Checkpoint

- [ ] Direktori project berhasil dibuat.
- [ ] `git init` berhasil.
- [ ] Repository siap digunakan.

---

## 6. Task 2 — Create Initial Commit

### Objective

Membuat commit pertama sebagai dasar commit history.

### Steps

1. Buat README:

```powershell
Set-Content README.md "# Infrastructure Project"
Add-Content README.md ""
Add-Content README.md "Infrastructure documentation repository."
```

2. Tambahkan ke Staging Area:

```powershell
git add README.md
```

3. Buat commit:

```powershell
git commit -m "Add initial infrastructure README"
```

4. Periksa status:

```powershell
git status
```

### Expected Output

Contoh:

```text
[main abc1234] Add initial infrastructure README
 1 file changed
 create mode 100644 README.md
```

Hash commit hanya contoh.

### Verification

Pastikan commit berhasil dibuat.

### Checkpoint

- [ ] README berhasil dibuat.
- [ ] README berhasil di-stage.
- [ ] Commit pertama berhasil dibuat.

---

## 7. Task 3 — Create Additional Commits

### Objective

Membuat beberapa commit agar tersedia commit history yang bisa dianalisis.

### Steps

**Commit 2 — Monitoring Documentation**

1. Buat file:

```powershell
Set-Content monitoring.md "# Monitoring Infrastructure"
Add-Content monitoring.md ""
Add-Content monitoring.md "- Prometheus"
Add-Content monitoring.md "- Grafana"
```

2. Stage dan commit:

```powershell
git add monitoring.md
git commit -m "Add monitoring documentation"
```

**Commit 3 — Deployment Documentation**

1. Buat file:

```powershell
Set-Content deployment.md "# Deployment Procedure"
Add-Content deployment.md ""
Add-Content deployment.md "- Build application"
Add-Content deployment.md "- Deploy application"
```

2. Stage dan commit:

```powershell
git add deployment.md
git commit -m "Add deployment documentation"
```

**Commit 4 — Update Monitoring**

1. Tambahkan informasi:

```powershell
Add-Content monitoring.md ""
Add-Content monitoring.md "## Alerting"
Add-Content monitoring.md "- Configure alert rules"
```

2. Stage dan commit:

```powershell
git add monitoring.md
git commit -m "Add monitoring alerting configuration"
```

**Commit 5 — Update Deployment**

1. Tambahkan informasi:

```powershell
Add-Content deployment.md ""
Add-Content deployment.md "## Rollback"
Add-Content deployment.md "- Validate rollback procedure"
```

2. Stage dan commit:

```powershell
git add deployment.md
git commit -m "Add deployment rollback procedure"
```

### Verification

Jalankan:

```powershell
git status
```

Expected:

```text
nothing to commit, working tree clean
```

### Checkpoint

- [ ] Lima commit berhasil dibuat.
- [ ] Setiap commit memiliki pesan yang jelas.
- [ ] Working Tree bersih.

---

## 8. Task 4 — Inspect Default Git Log

### Objective

Memahami informasi lengkap yang ditampilkan oleh `git log`.

### Steps

Jalankan:

```powershell
git log
```

Amati informasi yang muncul untuk setiap commit.

Identifikasi:

1. Commit Hash.
2. Author.
3. Date.
4. Commit Message.

### Expected Output

Contoh:

```text
commit abc123456789...
Author: Richard Akbar <email@example.com>
Date:   ...

    Add deployment rollback procedure

commit def456789012...
Author: Richard Akbar <email@example.com>
Date:   ...

    Add monitoring alerting configuration
```

Output lengkap akan menampilkan semua commit yang tersedia.

### Verification

Pastikan kamu dapat menemukan keempat informasi utama pada setiap commit.

### Checkpoint

- [ ] Commit Hash berhasil diidentifikasi.
- [ ] Author berhasil diidentifikasi.
- [ ] Date berhasil diidentifikasi.
- [ ] Commit Message berhasil diidentifikasi.

---

## 9. Task 5 — Inspect One-line Git Log

### Objective

Memahami cara melihat commit history secara ringkas.

### Steps

Jalankan:

```powershell
git log --oneline
```

### Expected Output

Contoh:

```text
abc1234 Add deployment rollback procedure
def4567 Add monitoring alerting configuration
ghi7890 Add deployment documentation
jkl1234 Add monitoring documentation
mno5678 Add initial infrastructure README
```

Hash di atas hanya contoh.

### Verification

Bandingkan hasilnya dengan Task 4.

Perhatikan:

- Apakah Author masih ditampilkan?
- Apakah Date masih ditampilkan?
- Apakah Commit Hash tetap tersedia?
- Apakah Commit Message tetap tersedia?

### Checkpoint

- [ ] `git log --oneline` berhasil dijalankan.
- [ ] Dapat membaca urutan commit.
- [ ] Memahami perbedaan output detail dan ringkas.

---

## 10. Task 6 — Identify the Latest Commit

### Objective

Menentukan commit terbaru dalam repository.

### Steps

1. Jalankan:

```powershell
git log
```

2. Perhatikan commit paling atas.

3. Jalankan:

```powershell
git log --oneline
```

4. Bandingkan commit paling atas pada kedua output.

### Expected Result

Commit terbaru adalah:

```text
Add deployment rollback procedure
```

Commit tersebut merupakan commit terakhir yang dibuat dalam rangkaian Task 3.

### Verification

Pastikan commit paling atas memiliki pesan tersebut.

### Checkpoint

- [ ] Commit terbaru berhasil diidentifikasi.
- [ ] Dapat menjelaskan mengapa commit terbaru tampil di bagian atas.

---

## 11. Task 7 — Investigate Commit Metadata

### Objective

Mengidentifikasi metadata commit dari hasil Git Log.

### Steps

Jalankan:

```powershell
git log
```

Pilih satu commit, kemudian catat:

| Information | Your Result |
|---|---|
| Commit Hash | Isi hasil terminal |
| Author | Isi hasil terminal |
| Date | Isi hasil terminal |
| Commit Message | Isi hasil terminal |

Lakukan hal yang sama untuk commit pertama dan commit terbaru.

### Verification

Bandingkan metadata kedua commit tersebut.

### Checkpoint

- [ ] Metadata commit pertama berhasil ditemukan.
- [ ] Metadata commit terbaru berhasil ditemukan.
- [ ] Dapat menjelaskan fungsi masing-masing informasi.

---

## 12. Task 8 — Negative Test: Git Log Without Commits

### Objective

Memahami perilaku Git Log ketika repository belum memiliki commit.

### Steps

1. Kembali ke Documents:

```powershell
cd ..
```

2. Buat repository baru:

```powershell
mkdir git-log-empty
cd git-log-empty
git init
```

3. Jalankan:

```powershell
git log
```

### Expected Output

Contoh:

```text
fatal: your current branch ... does not have any commits yet
```

Pesan aktual dapat sedikit berbeda berdasarkan versi Git.

### Analisis

Repository sudah diinisialisasi, tetapi belum memiliki commit.

Karena itu, Git belum mempunyai commit history yang dapat ditampilkan.

### Verification

Buat satu file dan commit pertama:

```powershell
Set-Content README.md "# Empty Repository Test"
git add README.md
git commit -m "Add initial README"
```

Jalankan kembali:

```powershell
git log
```

Sekarang commit history sudah tersedia.

### Checkpoint

- [ ] Negative test berhasil diamati.
- [ ] Memahami mengapa repository kosong tidak memiliki commit history.
- [ ] Berhasil membuat commit pertama.

---

## 13. Task 9 — Final Investigation

### Objective

Melakukan investigasi singkat berdasarkan commit history.

### Scenario

Senior Engineer bertanya:

"Kapan terakhir kali dokumentasi monitoring diperbarui dan apa perubahan terakhir pada deployment documentation?"

### Steps

1. Kembali ke repository utama:

```powershell
cd ..\git-log-investigation
```

2. Tampilkan commit history:

```powershell
git log
```

3. Tampilkan versi ringkas:

```powershell
git log --oneline
```

4. Identifikasi commit yang berkaitan dengan monitoring.
5. Identifikasi commit yang berkaitan dengan deployment.

### Verification

Jawab pertanyaan berikut:

- Apa commit terakhir yang berkaitan dengan monitoring?
- Apa commit terakhir yang berkaitan dengan deployment?
- Siapa author kedua commit tersebut?
- Kapan masing-masing commit dibuat?

Gunakan informasi yang benar-benar muncul pada terminal.

### Checkpoint

- [ ] Commit monitoring berhasil ditemukan.
- [ ] Commit deployment berhasil ditemukan.
- [ ] Metadata commit berhasil dibaca.

---

## 14. Cheat Sheet Command

```bash
# Melihat commit history lengkap
git log

# Melihat commit history dalam satu baris
git log --oneline

# Memeriksa status repository
git status

# Melihat branch aktif
git branch --show-current

# Melihat konfigurasi author
git config user.name
git config user.email
```

## 15. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `fatal: not a git repository` | Berada di luar repository | Masuk ke direktori repository |
| Git Log tidak menampilkan commit | Belum ada commit | Buat commit pertama |
| Author tidak sesuai | Git identity salah | Periksa konfigurasi Git |
| Output terlalu panjang | Banyak commit | Gunakan `git log --oneline` |
| Commit message sulit dipahami | Pesan commit terlalu umum | Gunakan pesan yang spesifik |

## 16. Challenge Tambahan

### Scenario: Infrastructure Change Investigation

Kamu menerima pertanyaan dari Senior DevOps Engineer:

"Tim ingin mengetahui riwayat perubahan monitoring dan deployment. Bisakah kamu menunjukkan commit history yang relevan?"

Kerjakan tanpa melihat petunjuk:

1. Buat satu commit baru pada `monitoring.md`.
2. Buat satu commit baru pada `deployment.md`.
3. Jalankan `git log`.
4. Jalankan `git log --oneline`.
5. Identifikasi kedua commit terbaru.
6. Catat hash, author, date, dan message masing-masing.

<details>
<summary>Hint 1 — Membuat perubahan</summary>

Gunakan `Add-Content` pada kedua file.

</details>

<details>
<summary>Hint 2 — Melihat history</summary>

```powershell
git log
git log --oneline
```

</details>

<details>
<summary>Hint 3 — Mengidentifikasi commit</summary>

Perhatikan urutan commit dari yang terbaru ke yang lebih lama.

</details>

## 17. Cleanup

Jika ingin menghapus repository latihan:

```powershell
cd $HOME\Documents
Remove-Item -Recurse -Force .\git-log-investigation
Remove-Item -Recurse -Force .\git-log-empty
```

> [!WARNING]
> Perintah ini menghapus repository dan seluruh commit history lokalnya. Jangan jalankan jika ingin menyimpan hasil lab untuk portfolio.

## 18. Refleksi

Jawab dengan pemahamanmu sendiri:

1. Apa fungsi utama `git log`?
2. Apa saja informasi yang ditampilkan oleh default Git Log?
3. Apa perbedaan `git log` dengan `git log --oneline`?
4. Mengapa Commit Hash penting?
5. Mengapa commit terbaru ditampilkan di bagian paling atas?
6. Mengapa Git Log tidak menampilkan commit pada repository yang belum memiliki commit?
7. Bagaimana Git Log membantu troubleshooting dalam pekerjaan DevOps?

## 19. Checklist Penyelesaian

- [ ] Task 1 — Initialize Git Repository
- [ ] Task 2 — Create Initial Commit
- [ ] Task 3 — Create Additional Commits
- [ ] Task 4 — Inspect Default Git Log
- [ ] Task 5 — Inspect One-line Git Log
- [ ] Task 6 — Identify the Latest Commit
- [ ] Task 7 — Investigate Commit Metadata
- [ ] Task 8 — Negative Test
- [ ] Task 9 — Final Investigation
- [ ] Challenge Tambahan
- [ ] Refleksi selesai

## 20. Dokumentasi GitHub dan Screenshot

Nama folder yang disarankan:

`04-Git-Log-Commit-History`

Rekomendasi screenshot:

| No. | Screenshot | Bagian yang harus terlihat |
|---|---|---|
| 1 | Repository Initialization | Perintah `git init` dan hasilnya |
| 2 | Commit Creation | Output beberapa commit |
| 3 | Default Git Log | Commit Hash, Author, Date, Message |
| 4 | One-line Git Log | Daftar commit ringkas |
| 5 | Latest Commit | Commit terbaru di bagian atas |
| 6 | Empty Repository | Negative test Git Log |
| 7 | Final Investigation | History yang berhasil dianalisis |

Jangan tampilkan credential atau informasi sensitif dalam screenshot.

## 21. Referensi

- [KodeKloud — Git for Beginners: GIT Log](https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/6639a1a0-a6a5-4ba8-9229-a3c9ad2b5474)
- [Git Documentation — git log](https://git-scm.com/docs/git-log)
