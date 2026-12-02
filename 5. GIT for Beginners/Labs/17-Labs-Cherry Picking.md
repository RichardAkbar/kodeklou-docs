
# Lab: Git Cherry-Picking — Selective Commit Integration

> **Level:** Beginner – Intermediate  
> **Durasi:** 45–60 menit  
> **Environment:** Windows PowerShell, Git  
> **Related Topic:** Git Branching, Git Commit, Git Merge, Git Rebase

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Membuat beberapa commit pada feature branch.
- Mengidentifikasi commit menggunakan commit hash.
- Mengambil satu commit tertentu menggunakan Cherry-Pick.
- Menerapkan perubahan ke branch tujuan tanpa menggabungkan seluruh feature branch.
- Membandingkan commit history source branch dan target branch.
- Memahami dan menangani Cherry-Pick Conflict.

## 2. Skenario

Kamu bekerja sebagai developer pada sebuah tim.

Sarah sedang mengembangkan beberapa perubahan pada branch `sarah`:

1. Menambahkan cerita pertama.
2. Menambahkan cerita kedua.
3. Menambahkan cerita ketiga.

Sementara itu, branch `master` membutuhkan perubahan cerita pertama saja.

Kamu tidak ingin menggabungkan seluruh pekerjaan Sarah karena cerita kedua dan ketiga belum dibutuhkan.

Solusinya adalah menggunakan Git Cherry-Pick.

## 3. Arsitektur

```mermaid
flowchart TD
    A["Initial Commit"] --> B["Branch Sarah"]
    A --> C["Branch Master"]
    B --> D["Commit: First Story"]
    D --> E["Commit: Second Story"]
    E --> F["Commit: Third Story"]
    D --> G["Select Commit Hash"]
    G --> C
    C --> H["git cherry-pick COMMIT_HASH"]
    H --> I["Master Receives First Story Only"]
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

---

## Task 1 — Menyiapkan Repository

**Objective:** Membuat repository lokal untuk eksperimen Cherry-Picking.

### Steps

1. Buka Windows PowerShell.
2. Masuk ke Documents:

```powershell
cd $HOME\Documents
```

3. Buat direktori lab:

```powershell
mkdir git-cherry-pick-lab
cd git-cherry-pick-lab
```

4. Inisialisasi Git:

```powershell
git init
```

5. Ubah nama branch utama:

```powershell
git branch -M master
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

Pastikan branch aktif bernama `master` dan repository berhasil dibuat.

### Expected Result

```text
On branch master

No commits yet

nothing to commit
```

### Screenshot

Ambil screenshot PowerShell yang memperlihatkan:

- `git init`
- `git branch --show-current`
- `git status`

<details>
<summary>Hint</summary>

Jika direktori sudah ada, gunakan direktori baru atau pastikan repository sebelumnya tidak berisi pekerjaan penting.

</details>

---

## Task 2 — Membuat Initial Commit

**Objective:** Membuat commit awal sebagai dasar pengembangan.

### Steps

Buat file:

```powershell
@"
Project Story

Initial project documentation.
"@ | Set-Content -Encoding utf8 story.txt
```

Tambahkan file:

```powershell
git add story.txt
```

Buat commit:

```powershell
git commit -m "Initial project documentation"
```

Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan terdapat satu initial commit.

### Expected Result

```text
<hash> Initial project documentation
```

### Screenshot

Ambil screenshot isi `story.txt` dan hasil `git log --oneline`.

<details>
<summary>Hint</summary>

Initial commit akan menjadi dasar bagi branch `master` dan `sarah`.

</details>

---

## Task 3 — Membuat Branch Sarah

**Objective:** Membuat feature branch dan mulai mengembangkan beberapa perubahan.

### Steps

Buat branch:

```powershell
git switch -c sarah
```

Periksa branch:

```powershell
git branch
```

Tambahkan cerita pertama:

```powershell
Add-Content story.txt "First story added by Sarah."
git add story.txt
git commit -m "Add first story"
```

Tambahkan cerita kedua:

```powershell
Add-Content story.txt "Second story added by Sarah."
git add story.txt
git commit -m "Add second story"
```

Tambahkan cerita ketiga:

```powershell
Add-Content story.txt "Third story added by Sarah."
git add story.txt
git commit -m "Add third story"
```

Periksa isi file:

```powershell
Get-Content story.txt
```

Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan branch `sarah` memiliki tiga commit baru:

- Add first story
- Add second story
- Add third story

### Expected Result

```text
<hash> Add third story
<hash> Add second story
<hash> Add first story
<hash> Initial project documentation
```

### Screenshot

Ambil screenshot:

- `git branch`
- Isi `story.txt`
- Hasil `git log --oneline`

<details>
<summary>Hint</summary>

Setiap perintah `git commit` menghasilkan satu commit baru. Pastikan ketiga commit dibuat saat kamu berada di branch `sarah`.

</details>

---

## Task 4 — Mengidentifikasi Commit yang Dibutuhkan

**Objective:** Menemukan commit hash dari perubahan yang ingin diambil.

### Steps

Periksa riwayat branch Sarah:

```powershell
git log sarah --oneline
```

Identifikasi commit:

```text
Add first story
```

Salin commit hash dari commit tersebut.

Periksa detail commit:

```powershell
git show COMMIT_HASH
```

Ganti `COMMIT_HASH` dengan hash sebenarnya.

### Verification

Pastikan commit yang dipilih memang berisi perubahan cerita pertama.

### Expected Result

Kamu sudah memiliki commit hash dari `Add first story`.

### Screenshot

Ambil screenshot yang memperlihatkan:

- `git log sarah --oneline`
- Commit hash yang dipilih.
- Hasil `git show`.

<details>
<summary>Hint</summary>

Gunakan commit hash yang ditampilkan Git. Jangan menggunakan hash contoh dari dokumentasi KodeKloud.

</details>

---

## Task 5 — Berpindah ke Branch Master

**Objective:** Menentukan branch tujuan untuk menerapkan commit.

### Steps

Berpindah ke master:

```powershell
git switch master
```

Periksa branch aktif:

```powershell
git branch --show-current
```

Periksa isi file:

```powershell
Get-Content story.txt
```

Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan:

- Branch aktif adalah `master`.
- `story.txt` hanya memiliki dokumentasi awal.
- Commit Sarah belum masuk ke master.

### Expected Result

Branch master masih berada pada initial commit.

### Screenshot

Ambil screenshot hasil:

```powershell
git branch
git log --oneline --graph --all
Get-Content story.txt
```

<details>
<summary>Hint</summary>

Cherry-Pick diterapkan pada branch yang sedang aktif. Karena kita ingin mengambil perubahan ke `master`, pastikan kamu berada di branch tersebut.

</details>

---

## Task 6 — Melakukan Git Cherry-Pick

**Objective:** Mengambil hanya commit `Add first story` dari branch Sarah ke master.

### Steps

Jalankan:

```powershell
git cherry-pick COMMIT_HASH
```

Ganti `COMMIT_HASH` dengan hash dari Task 4.

Periksa status:

```powershell
git status
```

Periksa isi file:

```powershell
Get-Content story.txt
```

Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan:

- Cherry-Pick berhasil.
- Perubahan cerita pertama muncul pada `master`.
- Cerita kedua dan ketiga tidak ikut diterapkan.

### Expected Result

Isi file:

```text
Project Story

Initial project documentation.
First story added by Sarah.
```

Contoh riwayat:

```text
<hash-baru> Add first story
<hash-awal> Initial project documentation
```

Hash hasil Cherry-Pick berbeda dari hash commit aslinya.

### Screenshot

Ambil screenshot:

- Perintah `git cherry-pick`.
- Hasil `git status`.
- Isi `story.txt`.
- Hasil `git log --oneline`.

<details>
<summary>Hint</summary>

Gunakan commit hash dari Task 4, bukan hash commit terbaru Sarah.

</details>

---

## Task 7 — Membandingkan Source Branch dan Target Branch

**Objective:** Memastikan hanya commit yang dipilih diterapkan pada master.

### Steps

Periksa riwayat master:

```powershell
git log master --oneline
```

Periksa riwayat Sarah:

```powershell
git log sarah --oneline
```

Bandingkan isi file pada kedua branch:

```powershell
git show master:story.txt
git show sarah:story.txt
```

Periksa grafik:

```powershell
git log --oneline --graph --all
```

### Verification

Pastikan:

- Sarah memiliki tiga perubahan cerita.
- Master hanya memiliki cerita pertama.
- Master tidak memiliki cerita kedua dan ketiga.
- Kedua branch memiliki riwayat commit yang berbeda.

### Expected Result

Master:

```text
Initial project documentation.
First story added by Sarah.
```

Sarah:

```text
Initial project documentation.
First story added by Sarah.
Second story added by Sarah.
Third story added by Sarah.
```

### Screenshot

Ambil screenshot yang memperlihatkan hasil perbandingan kedua branch.

<details>
<summary>Hint</summary>

Perintah `git show master:story.txt` menampilkan isi file berdasarkan branch master tanpa perlu berpindah branch.

</details>

---

## Task 8 — Negative Test: Menggunakan Commit Hash yang Salah

**Objective:** Memahami respons Git ketika commit hash yang dimasukkan tidak tersedia.

### Steps

Pastikan kamu berada pada master:

```powershell
git switch master
```

Coba jalankan:

```powershell
git cherry-pick 0000000
```

### Verification

Git seharusnya menampilkan pesan bahwa commit tidak ditemukan.

Periksa status:

```powershell
git status
```

### Expected Result

Cherry-Pick tidak berhasil karena hash yang digunakan bukan commit yang tersedia.

Repository seharusnya tetap bersih dan tidak ada perubahan yang diterapkan.

### Screenshot

Ambil screenshot pesan error dan hasil `git status`.

<details>
<summary>Hint</summary>

Commit hash harus berasal dari commit yang benar-benar tersedia di repository.

</details>

---

## Task 9 — Simulasi Cherry-Pick Conflict

**Objective:** Memahami konflik ketika perubahan commit yang dipilih bertentangan dengan isi branch tujuan.

### Steps

1. Berpindah ke branch Sarah:

```powershell
git switch sarah
```

2. Tambahkan perubahan baru:

```powershell
@"
Project Story

Sarah updated the project story.
"@ | Set-Content story.txt
```

3. Commit perubahan:

```powershell
git add story.txt
git commit -m "Update project story from Sarah"
```

4. Salin hash commit tersebut:

```powershell
git log -1 --oneline
```

5. Berpindah ke master:

```powershell
git switch master
```

6. Ubah bagian file yang sama:

```powershell
@"
Project Story

Master updated the project story.
"@ | Set-Content story.txt
```

7. Commit perubahan:

```powershell
git add story.txt
git commit -m "Update project story from master"
```

8. Coba ambil commit Sarah:

```powershell
git cherry-pick COMMIT_HASH_SARAH
```

### Verification

Git seharusnya mendeteksi konflik karena kedua branch mengubah bagian file yang sama.

Periksa status:

```powershell
git status
```

Periksa isi file:

```powershell
Get-Content story.txt
```

Contoh conflict markers:

```text
<<<<<<< HEAD
Master updated the project story.
=======
Sarah updated the project story.
>>>>>>> commit-hash
```

### Expected Result

Cherry-Pick berhenti dan meminta konflik diselesaikan.

### Screenshot

Ambil screenshot:

- Pesan konflik.
- Hasil `git status`.
- Isi file yang memiliki conflict markers.

<details>
<summary>Hint</summary>

`HEAD` menunjukkan versi pada branch tujuan, sedangkan bagian lainnya berasal dari commit yang sedang diambil.

</details>

---

## Task 10 — Menyelesaikan Cherry-Pick Conflict

**Objective:** Menyelesaikan konflik dan melanjutkan Cherry-Pick.

### Steps

1. Buka `story.txt` menggunakan VS Code atau editor teks.
2. Periksa conflict markers.
3. Tentukan isi akhir yang ingin dipertahankan.

Contoh resolusi:

```text
Project Story

Master updated the project story.
Sarah updated the project story.
```

4. Simpan file.
5. Periksa isi:

```powershell
Get-Content story.txt
```

6. Tambahkan perubahan:

```powershell
git add story.txt
```

7. Lanjutkan Cherry-Pick:

```powershell
git cherry-pick --continue
```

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

- Konflik telah diselesaikan.
- Cherry-Pick selesai.
- Working tree bersih.
- Commit hasil Cherry-Pick tercatat pada master.

### Expected Result

Cherry-Pick selesai dan branch master memiliki hasil resolusi konflik.

### Screenshot

Ambil screenshot:

- Isi file setelah resolusi.
- Perintah `git cherry-pick --continue`.
- Hasil `git status`.
- Riwayat commit.

<details>
<summary>Hint</summary>

Jalankan `git cherry-pick --continue` setelah file konflik diselesaikan dan ditambahkan ke staging area.

</details>

---

## 5. Cheat Sheet

```bash
# Melihat seluruh branch
git branch

# Melihat commit history
git log --oneline --graph --all

# Melihat detail commit
git show COMMIT_HASH

# Berpindah ke branch tujuan
git switch master

# Mengambil commit tertentu
git cherry-pick COMMIT_HASH

# Melihat isi file dari branch tertentu
git show master:story.txt

# Melihat status
git status

# Melanjutkan Cherry-Pick setelah konflik selesai
git cherry-pick --continue

# Membatalkan Cherry-Pick yang sedang berlangsung
git cherry-pick --abort

# Melihat hasil akhir
git log --oneline
```

## 6. Troubleshooting

| Kendala | Penyebab | Solusi |
|---|---|---|
| `bad object` | Commit hash tidak tersedia | Periksa hash menggunakan `git log` |
| `empty commit` | Perubahan commit sudah ada pada target | Periksa riwayat dan perubahan |
| Cherry-Pick conflict | Perubahan bertentangan | Selesaikan konflik secara manual |
| Tidak bisa melanjutkan | Konflik belum ditandai selesai | Jalankan `git add` pada file terkait |
| Cherry-Pick sedang berlangsung | Proses sebelumnya belum selesai | Lanjutkan atau batalkan proses tersebut |

## 7. Cleanup

Repository latihan dapat tetap disimpan untuk dokumentasi.

Pastikan tidak ada Cherry-Pick yang sedang berlangsung sebelum mengakhiri lab.

```powershell
git status
```

> [!WARNING]
> Jangan menghapus repository sebelum memastikan seluruh hasil latihan dan screenshot sudah disimpan.

## 8. Refleksi

1. Apa perbedaan Cherry-Pick dan Merge?
2. Mengapa hanya satu commit Sarah yang diterapkan pada master?
3. Mengapa commit hasil Cherry-Pick memiliki hash berbeda?
4. Apa yang menyebabkan Cherry-Pick Conflict?
5. Apa perbedaan `git cherry-pick --continue` dan `git cherry-pick --abort`?
6. Dalam kondisi apa Cherry-Picking berguna untuk mengambil hotfix?

## 9. Checklist Penyelesaian

- [ ] Membuat repository lokal.
- [ ] Membuat initial commit.
- [ ] Membuat branch Sarah.
- [ ] Membuat tiga commit.
- [ ] Mengidentifikasi commit hash.
- [ ] Berpindah ke master.
- [ ] Melakukan Cherry-Pick.
- [ ] Membandingkan kedua branch.
- [ ] Melakukan negative test.
- [ ] Mengalami Cherry-Pick Conflict.
- [ ] Menyelesaikan konflik.
- [ ] Memverifikasi commit history.
- [ ] Mengambil screenshot.
- [ ] Menjawab pertanyaan refleksi.

## 10. Referensi

- Git Cherry-Pick: https://git-scm.com/docs/git-cherry-pick
- Git Documentation: https://git-scm.com/doc
