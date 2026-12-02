
# Lab: Git Merge vs Git Rebase

> **Level:** Beginner – Intermediate  
> **Durasi:** 60–90 menit  
> **Environment:** Windows PowerShell, Git  
> **Related Topic:** Git Branching, Git Merge, Git Rebase

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Membuat simulasi kolaborasi dua branch.
- Mengintegrasikan perubahan menggunakan Git Merge.
- Mengintegrasikan perubahan menggunakan Git Rebase.
- Membandingkan commit history dari kedua metode.
- Memahami perubahan commit hash setelah Rebase.
- Mengenali dan menyelesaikan Rebase Conflict.
- Menggunakan `git rebase --continue` dan `git rebase --abort`.

## 2. Skenario

Kamu adalah bagian dari tim pengembangan aplikasi.

Sarah sedang mengerjakan fitur pada branch `sarah`. Sementara itu, tim lain terus memperbarui branch `master`.

Sarah ingin memasukkan perubahan terbaru dari `master` ke branch miliknya.

Kamu akan mencoba dua pendekatan:

1. Merge: menggabungkan perubahan `master` ke `sarah`.
2. Rebase: menerapkan kembali commit `sarah` di atas `master`.

Kita menggunakan dua repository terpisah supaya hasil eksperimen tidak saling memengaruhi.

## 3. Arsitektur

```mermaid
flowchart TD
    A["Initial Commit"] --> B["Create Branch Sarah"]
    A --> C["Update Master"]
    B --> D["Sarah Makes Changes"]
    C --> E["Team Makes Changes"]
    D --> F{"Integration Method"}
    E --> F
    F --> G["Merge Experiment"]
    F --> H["Rebase Experiment"]
    G --> I["Merge Commit"]
    H --> J["New Commit Hash"]
    I --> K["Compare Git History"]
    J --> K
```

## 4. Prasyarat

Pastikan Git sudah terinstal.

```powershell
git --version
```

Periksa konfigurasi:

```powershell
git config --global user.name
git config --global user.email
```

Jika belum dikonfigurasi:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

> [!NOTE]
> Lab ini menggunakan branch `master` agar sama dengan contoh materi KodeKloud. Semua eksperimen dilakukan di repository lokal, bukan repository production.

---

## Task 1 — Menyiapkan Environment

**Objective:** Memastikan environment Git siap digunakan.

### Steps

1. Buka Windows PowerShell.
2. Masuk ke direktori tempat kamu menyimpan project latihan.

Contoh:

```powershell
cd $HOME\Documents
```

3. Buat direktori utama lab:

```powershell
mkdir git-merge-rebase-lab
cd git-merge-rebase-lab
```

4. Periksa lokasi kerja:

```powershell
Get-Location
```

5. Periksa versi Git:

```powershell
git --version
```

### Verification

Pastikan direktori `git-merge-rebase-lab` berhasil dibuat dan Git dapat dijalankan.

### Expected Result

Kamu berada di direktori kerja khusus untuk eksperimen Merge dan Rebase.

### Screenshot

Ambil screenshot PowerShell yang menampilkan:

- `Get-Location`
- `git --version`

<details>
<summary>Hint</summary>

Jika direktori sudah ada, jangan membuatnya kembali. Masuk ke direktori tersebut dan lanjutkan.

</details>

---

## Task 2 — Membuat Repository untuk Eksperimen Merge

**Objective:** Membuat repository awal untuk simulasi Git Merge.

### Steps

1. Buat direktori repository:

```powershell
mkdir git-merge-practice
cd git-merge-practice
```

2. Inisialisasi Git:

```powershell
git init
```

3. Ubah nama branch utama menjadi `master`:

```powershell
git branch -M master
```

4. Buat file `story.txt`:

```powershell
@"
Project Story

Initial project documentation.
"@ | Set-Content story.txt
```

5. Tambahkan file ke staging area:

```powershell
git add story.txt
```

6. Buat commit pertama:

```powershell
git commit -m "Initial project documentation"
```

7. Periksa status:

```powershell
git status
```

8. Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan terdapat satu commit awal pada branch `master`.

### Expected Result

Repository berhasil dibuat dengan file `story.txt` dan satu initial commit.

### Screenshot

Ambil screenshot yang memperlihatkan:

- `git init`
- `git branch --show-current`
- `git status`
- `git log --oneline`

<details>
<summary>Hint</summary>

Pastikan branch utama bernama `master`, bukan `main`, karena seluruh command pada lab ini menggunakan `master`.

</details>

---

## Task 3 — Membuat Feature Branch Sarah

**Objective:** Membuat branch Sarah dan menambahkan perubahan pertama.

### Steps

1. Buat branch baru:

```powershell
git switch -c sarah
```

2. Tambahkan pekerjaan Sarah ke `story.txt`:

```powershell
Add-Content story.txt "Sarah added a new feature."
```

3. Periksa isi file:

```powershell
Get-Content story.txt
```

4. Periksa perubahan:

```powershell
git status
git diff
```

5. Tambahkan perubahan:

```powershell
git add story.txt
```

6. Buat commit:

```powershell
git commit -m "Sarah adds a new feature"
```

7. Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan branch aktif adalah `sarah` dan memiliki commit baru.

### Expected Result

Branch `sarah` memiliki pekerjaan Sarah yang belum ada di branch `master`.

### Screenshot

Ambil screenshot yang memperlihatkan:

- `git branch`
- Isi `story.txt`
- `git diff`
- Commit baru.

<details>
<summary>Hint</summary>

`git switch -c sarah` membuat branch baru sekaligus berpindah ke branch tersebut.

</details>

---

## Task 4 — Tim Memperbarui Branch Master

**Objective:** Mensimulasikan perubahan dari anggota tim lain pada branch utama.

### Steps

1. Kembali ke branch `master`:

```powershell
git switch master
```

2. Tambahkan perubahan tim ke `story.txt`:

```powershell
Add-Content story.txt "Team added another project update."
```

3. Periksa isi file:

```powershell
Get-Content story.txt
```

4. Tambahkan perubahan ke staging:

```powershell
git add story.txt
```

5. Buat commit:

```powershell
git commit -m "Team adds project update"
```

6. Periksa riwayat:

```powershell
git log --oneline --graph --all
```

### Verification

Sekarang:

- `master` memiliki commit baru dari tim.
- `sarah` memiliki commit pekerjaan Sarah.
- Kedua branch memiliki perubahan masing-masing.

### Expected Result

Kedua branch telah memiliki commit yang berbeda setelah initial commit.

### Screenshot

Ambil screenshot hasil:

```powershell
git branch
git log --oneline --graph --all
```

<details>
<summary>Hint</summary>

Pastikan kamu berpindah ke `master` sebelum menambahkan perubahan tim. Jangan membuat perubahan tim pada branch `sarah`.

</details>

---

## Task 5 — Eksperimen Git Merge

**Objective:** Menggabungkan perubahan dari `master` ke branch `sarah` menggunakan Merge.

### Steps

1. Berpindah ke branch Sarah:

```powershell
git switch sarah
```

2. Jalankan Merge:

```powershell
git merge master
```

3. Periksa isi file:

```powershell
Get-Content story.txt
```

4. Periksa riwayat commit:

```powershell
git log --oneline --graph --all
```

5. Periksa status:

```powershell
git status
```

### Verification

Pastikan:

- Branch `sarah` memiliki perubahan Sarah.
- Branch `sarah` juga memiliki perubahan dari `master`.
- Riwayat menunjukkan proses penggabungan.

Jika Git membuat merge commit, kamu akan melihat commit dengan dua parent dalam grafik riwayat.

### Expected Result

Contoh bentuk riwayat:

```text
*   Merge branch 'master' into sarah
|\
| * Team adds project update
* | Sarah adds a new feature
|/
* Initial project documentation
```

Pesan commit aktual dapat berbeda.

### Screenshot

Ambil screenshot yang memperlihatkan:

- Perintah `git merge master`.
- Isi `story.txt`.
- Hasil `git log --oneline --graph --all`.

<details>
<summary>Hint</summary>

Merge dijalankan dari branch yang ingin menerima perubahan. Dalam eksperimen ini, branch tersebut adalah `sarah`.

</details>

---

## Task 6 — Membuat Repository untuk Eksperimen Rebase

**Objective:** Membuat simulasi kedua dengan kondisi awal yang sama agar hasil Rebase dapat dibandingkan secara adil.

### Steps

Kembali ke direktori utama lab:

```powershell
cd ..
```

Buat repository kedua:

```powershell
mkdir git-rebase-practice
cd git-rebase-practice
```

Inisialisasi:

```powershell
git init
git branch -M master
```

Buat file awal:

```powershell
@"
Project Story

Initial project documentation.
"@ | Set-Content story.txt
```

Commit pertama:

```powershell
git add story.txt
git commit -m "Initial project documentation"
```

Buat branch Sarah:

```powershell
git switch -c sarah
```

Tambahkan perubahan Sarah:

```powershell
Add-Content story.txt "Sarah added a new feature."
git add story.txt
git commit -m "Sarah adds a new feature"
```

Kembali ke master:

```powershell
git switch master
```

Tambahkan perubahan tim:

```powershell
Add-Content story.txt "Team added another project update."
git add story.txt
git commit -m "Team adds project update"
```

Periksa grafik:

```powershell
git log --oneline --graph --all
```

### Verification

Pastikan struktur awal repository kedua sama dengan kondisi sebelum Merge pada repository pertama.

### Expected Result

Branch `master` dan `sarah` memiliki commit berbeda yang berasal dari initial commit yang sama.

### Screenshot

Ambil screenshot grafik riwayat sebelum Rebase.

<details>
<summary>Hint</summary>

Repository kedua dibuat terpisah supaya eksperimen Rebase tidak dipengaruhi hasil Merge pada repository pertama.

</details>

---

## Task 7 — Eksperimen Git Rebase

**Objective:** Menerapkan kembali commit Sarah di atas commit terbaru dari `master`.

### Steps

1. Pastikan kamu berada pada branch Sarah:

```powershell
git switch sarah
```

2. Periksa riwayat sebelum Rebase:

```powershell
git log --oneline --graph --all
```

3. Jalankan Rebase:

```powershell
git rebase master
```

4. Periksa riwayat setelah Rebase:

```powershell
git log --oneline --graph --all
```

5. Periksa isi file:

```powershell
Get-Content story.txt
```

6. Periksa status:

```powershell
git status
```

### Verification

Pastikan:

- Rebase selesai tanpa konflik.
- Branch `sarah` berada di atas commit terbaru `master`.
- Isi file memiliki perubahan dari Sarah dan tim.
- Riwayat terlihat lebih linear.

### Expected Result

Contoh bentuk riwayat:

```text
* Sarah adds a new feature
* Team adds project update
* Initial project documentation
```

Tidak ada merge commit yang dibuat oleh proses Rebase ini.

### Screenshot

Ambil screenshot:

- Perintah `git rebase master`.
- Hasil `git status`.
- Grafik `git log --oneline --graph --all`.

<details>
<summary>Hint</summary>

Rebase dijalankan ketika berada pada branch yang commit-nya ingin diterapkan kembali. Dalam kasus ini adalah `sarah`.

</details>

---

## Task 8 — Membandingkan Commit Hash

**Objective:** Membuktikan bahwa Rebase menghasilkan commit hash baru.

### Steps

1. Pada repository `git-rebase-practice`, periksa commit Sarah:

```powershell
git log --oneline sarah
```

2. Periksa commit master:

```powershell
git log --oneline master
```

3. Periksa grafik:

```powershell
git log --oneline --graph --decorate --all
```

4. Masuk ke repository Merge:

```powershell
cd ..\git-merge-practice
```

5. Periksa riwayat:

```powershell
git log --oneline --graph --all
```

### Verification

Bandingkan kedua hasil eksperimen.

Perhatikan:

- Merge mempertahankan commit asli Sarah dan tim.
- Rebase membuat commit hasil penerapan kembali untuk pekerjaan Sarah.
- Hash commit Sarah sebelum dan sesudah Rebase berbeda.

### Expected Result

Kamu dapat menjelaskan perbedaan grafik commit dan perubahan hash pada kedua repository.

### Screenshot

Ambil dua screenshot terpisah:

1. Riwayat repository Merge.
2. Riwayat repository Rebase.

Sertakan commit hash yang terlihat.

<details>
<summary>Hint</summary>

Jangan membandingkan hash commit awal atau commit tim. Fokus pada commit yang dibuat Sarah dan diterapkan kembali selama Rebase.

</details>

---

## Task 9 — Negative Test: Mengalami Rebase Conflict

**Objective:** Memahami bahwa Rebase dapat mengalami konflik ketika commit yang diterapkan kembali mengubah bagian file yang juga telah berubah pada branch tujuan.

### Steps

Kembali ke repository Rebase:

```powershell
cd ..\git-rebase-practice
```

1. Pastikan branch utama aktif:

```powershell
git switch master
```

2. Buat branch konflik dari `master`:

```powershell
git switch -c conflict-demo
```

3. Ubah isi `story.txt`:

```powershell
@"
Project Story

Updated by conflict-demo.
"@ | Set-Content story.txt
```

4. Commit perubahan:

```powershell
git add story.txt
git commit -m "Update story from conflict demo"
```

5. Kembali ke `master`:

```powershell
git switch master
```

6. Ubah bagian yang sama:

```powershell
@"
Project Story

Updated by master team.
"@ | Set-Content story.txt
```

7. Commit perubahan:

```powershell
git add story.txt
git commit -m "Update story from master"
```

8. Pindah kembali ke `conflict-demo`:

```powershell
git switch conflict-demo
```

9. Jalankan Rebase:

```powershell
git rebase master
```

### Verification

Git seharusnya menghentikan Rebase dan menampilkan konflik pada `story.txt`.

Periksa status:

```powershell
git status
```

Periksa isi file:

```powershell
Get-Content story.txt
```

Contoh penanda konflik:

```text
<<<<<<< HEAD
Updated by master team.
=======
Updated by conflict-demo.
>>>>>>> commit-hash
```

Penanda aktual dapat berbeda.

### Expected Result

Rebase berhenti karena kedua branch mengubah bagian file yang sama.

### Screenshot

Ambil screenshot:

- Perintah `git rebase master`.
- Pesan konflik.
- Hasil `git status`.
- Isi file yang memiliki conflict markers.

<details>
<summary>Hint</summary>

Konflik terjadi karena Git tidak dapat menentukan sendiri perubahan mana yang harus dipertahankan.

Jangan langsung menjalankan `git rebase --continue` sebelum menyelesaikan konflik.

</details>

---

## Task 10 — Menyelesaikan Rebase Conflict

**Objective:** Menyelesaikan konflik dan melanjutkan proses Rebase.

### Steps

1. Buka `story.txt` menggunakan VS Code atau editor teks.
2. Periksa conflict markers.
3. Tentukan isi akhir yang ingin dipertahankan.

Contoh hasil resolusi:

```text
Project Story

Updated by master team.
Updated by conflict-demo.
```

4. Simpan file.
5. Periksa isi file:

```powershell
Get-Content story.txt
```

6. Tandai konflik sebagai selesai:

```powershell
git add story.txt
```

7. Lanjutkan Rebase:

```powershell
git rebase --continue
```

Jika editor commit terbuka, simpan dan tutup editor sesuai instruksi Git.

8. Periksa status:

```powershell
git status
```

9. Periksa riwayat:

```powershell
git log --oneline --graph --all
```

### Verification

Pastikan:

- Tidak ada konflik yang tersisa.
- Rebase berhasil diselesaikan.
- Branch `conflict-demo` berada di atas commit terbaru `master`.

### Expected Result

Rebase selesai dan hasil resolusi konflik tercatat dalam commit hasil penerapan kembali.

### Screenshot

Ambil screenshot:

- Isi file setelah konflik diselesaikan.
- Perintah `git rebase --continue`.
- Status repository setelah Rebase.
- Grafik riwayat commit.

<details>
<summary>Hint</summary>

`git rebase --continue` digunakan setelah konflik diselesaikan dan file terkait sudah ditambahkan ke staging area.

</details>

---

## Task 11 — Mencoba Membatalkan Rebase

**Objective:** Memahami fungsi `git rebase --abort` untuk membatalkan Rebase yang sedang berlangsung.

### Steps

1. Kembali ke branch master:

```powershell
git switch master
```

2. Buat branch baru:

```powershell
git switch -c abort-demo
```

3. Ubah file:

```powershell
@"
Project Story

Updated by abort-demo.
"@ | Set-Content story.txt
```

4. Commit:

```powershell
git add story.txt
git commit -m "Update story from abort demo"
```

5. Kembali ke master:

```powershell
git switch master
```

6. Ubah bagian yang sama:

```powershell
@"
Project Story

Updated by master for abort test.
"@ | Set-Content story.txt
```

7. Commit:

```powershell
git add story.txt
git commit -m "Update story from master for abort test"
```

8. Kembali ke branch abort-demo:

```powershell
git switch abort-demo
```

9. Jalankan Rebase:

```powershell
git rebase master
```

10. Setelah konflik terjadi, batalkan Rebase:

```powershell
git rebase --abort
```

11. Periksa status:

```powershell
git status
```

12. Periksa isi file dan riwayat:

```powershell
Get-Content story.txt
git log --oneline --graph --all
```

### Verification

Pastikan Rebase sudah dibatalkan dan branch kembali ke kondisi sebelum proses Rebase dimulai.

### Expected Result

Git membatalkan proses Rebase yang sedang berjalan dan mengembalikan branch ke kondisi sebelumnya.

<details>
<summary>Hint</summary>

Gunakan `git rebase --abort` ketika ingin membatalkan proses Rebase yang masih berlangsung, bukan setelah Rebase berhasil selesai.

</details>

---

## 5. Cheat Sheet

```bash
# Melihat branch aktif
git branch --show-current

# Melihat semua branch
git branch

# Membuat feature branch
git switch -c feature-name

# Berpindah branch
git switch master

# Menggabungkan master ke feature branch
git merge master

# Menerapkan kembali commit di atas master
git rebase master

# Melihat grafik riwayat
git log --oneline --graph --all

# Melihat perubahan file
git diff

# Melihat status repository
git status

# Melanjutkan Rebase setelah konflik selesai
git rebase --continue

# Membatalkan Rebase yang sedang berlangsung
git rebase --abort
```

## 6. Troubleshooting

| Kendala | Penyebab | Solusi |
|---|---|---|
| `fatal: not a git repository` | Berada di direktori yang salah | Masuk ke direktori repository |
| `nothing to commit` | Tidak ada perubahan yang perlu di-commit | Periksa file dan `git status` |
| `Already up to date` | Branch tujuan sudah menjadi bagian dari riwayat branch saat ini | Periksa grafik commit |
| `CONFLICT` | Git tidak dapat menggabungkan perubahan otomatis | Selesaikan konflik secara manual |
| `cannot rebase: You have unstaged changes` | Working tree memiliki perubahan yang belum disimpan dalam commit | Commit atau stash perubahan terlebih dahulu |
| `No rebase in progress` | Tidak ada proses Rebase yang sedang berjalan | Periksa status repository |

## 7. Cleanup

Setelah semua eksperimen selesai:

1. Pastikan tidak ada proses Rebase yang masih berlangsung.
2. Kembali ke direktori utama lab.
3. Repository latihan boleh tetap disimpan untuk dokumentasi.

Jika ingin menghapus seluruh repository latihan, lakukan dari direktori induknya setelah memastikan tidak ada file penting.

> [!WARNING]
> Perintah penghapusan direktori bersifat destruktif. Jangan menjalankannya sebelum memeriksa lokasi dan isi direktori.

## 8. Refleksi

Jawab pertanyaan berikut:

1. Mengapa kita membuat dua repository terpisah untuk eksperimen Merge dan Rebase?
2. Apa perbedaan grafik commit setelah Merge dan Rebase?
3. Mengapa commit hash Sarah berubah setelah Rebase?
4. Apa yang menyebabkan Rebase Conflict pada Task 9?
5. Apa perbedaan `git rebase --continue` dan `git rebase --abort`?
6. Dalam kondisi apa kamu akan memilih Merge daripada Rebase?

## 9. Checklist Penyelesaian

- [ ] Menyiapkan environment.
- [ ] Membuat repository Merge.
- [ ] Membuat branch Sarah.
- [ ] Membuat perubahan pada master.
- [ ] Menjalankan Git Merge.
- [ ] Membuat repository Rebase.
- [ ] Menjalankan Git Rebase.
- [ ] Membandingkan commit hash.
- [ ] Mengalami Rebase Conflict.
- [ ] Menyelesaikan konflik dengan `git rebase --continue`.
- [ ] Mencoba `git rebase --abort`.
- [ ] Mengambil screenshot.
- [ ] Menjawab pertanyaan refleksi.

## 10. Referensi

- Git Rebase: https://git-scm.com/docs/git-rebase
- Git Merge: https://git-scm.com/docs/git-merge
- Git Log: https://git-scm.com/docs/git-log
- Git Documentation: https://git-scm.com/doc
