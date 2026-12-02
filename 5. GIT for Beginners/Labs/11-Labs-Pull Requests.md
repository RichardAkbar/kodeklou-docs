
# Lab: GitHub Pull Requests — Team Collaboration Workflow

> **Level:** Beginner  
> **Durasi:** 60–90 menit  
> **Environment:** Windows PowerShell, Git, GitHub  
> **Topic:** Git Branching, Git Push, Pull Requests, Code Review, Merge

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Membuat feature branch untuk pengembangan fitur.
- Membuat perubahan dan menyimpannya dalam commit.
- Mengirim feature branch ke GitHub.
- Membuat Pull Request dari feature branch ke branch utama.
- Memahami source branch dan target branch.
- Melakukan review perubahan melalui GitHub.
- Melakukan merge Pull Request.
- Memverifikasi hasil merge.

## 2. Skenario

Kamu bekerja sebagai Junior DevOps Engineer dalam sebuah tim.

Tim memiliki repository project di GitHub. Kamu diminta memperbarui dokumentasi project dengan menambahkan informasi mengenai deployment.

Namun, perusahaan menerapkan aturan bahwa developer tidak boleh langsung mengubah branch utama.

Semua perubahan harus melalui workflow:

1. Developer membuat feature branch.
2. Developer melakukan perubahan.
3. Developer melakukan commit dan push.
4. Developer membuat Pull Request.
5. Tim melakukan code review.
6. Perubahan di-merge setelah disetujui.

**Project:** Documentation Update

**Branch utama:** `main` atau `master`, mengikuti repository yang digunakan.

**Feature branch:** `feature/update-deployment-docs`

## 3. Prasyarat

- Git sudah terinstal.
- Memiliki akun GitHub.
- Memiliki repository GitHub dengan akses untuk melakukan push.
- Repository sudah di-clone ke komputer lokal.
- Memahami Git Branches, Git Push, dan Git Clone.

> [!NOTE]
> Gunakan repository milik sendiri atau repository latihan yang dapat kamu ubah. Jangan gunakan repository production atau repository milik orang lain tanpa izin.

## 4. Arsitektur Workflow

```mermaid
flowchart TD
    A["GitHub Repository"] --> B["Clone Repository"]
    B --> C["Create Feature Branch"]
    C --> D["Update Documentation"]
    D --> E["Git Commit"]
    E --> F["Git Push"]
    F --> G["Create Pull Request"]
    G --> H["Code Review"]
    H --> I{"Approved?"}
    I -->|No| J["Update Changes"]
    J --> E
    I -->|Yes| K["Merge Pull Request"]
    K --> L["Main Branch Updated"]
```

---

## Task 1 — Prepare Local Repository

**Objective:** Menyiapkan repository lokal yang akan digunakan untuk praktik Pull Request.

### Steps

1. Buka Windows PowerShell.
2. Masuk ke direktori repository yang sudah kamu clone pada lab sebelumnya.

Contoh jika menggunakan folder KodeKloud:

```powershell
cd "$HOME\Downloads\kodekloud\git-clone-lab"
```

3. Periksa isi folder:

```powershell
Get-ChildItem
```

4. Masuk ke folder repository hasil cloning:

```powershell
cd NAMA-REPOSITORY
```

5. Pastikan repository valid:

```bash
git status
```

6. Periksa remote repository:

```bash
git remote -v
```

7. Periksa branch yang tersedia:

```bash
git branch -a
```

8. Periksa branch aktif:

```bash
git branch --show-current
```

### Verification

Pastikan:

- Kamu berada di dalam Git repository.
- Remote `origin` mengarah ke repository GitHub milikmu.
- Kamu mengetahui nama branch utama.
- Repository dapat diakses.

### Expected Result

Contoh:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Output dapat berbeda sesuai kondisi repository.

### Hint

Jika lupa lokasi repository, gunakan:

```powershell
Get-ChildItem
```

Untuk kembali ke direktori sebelumnya:

```powershell
cd ..
```

<details>
<summary>Solution — Task 1</summary>

Pastikan kamu masuk ke folder yang memiliki direktori `.git`.

```powershell
Get-ChildItem -Force
```

Kemudian jalankan:

```bash
git status
git remote -v
git branch -a
```

</details>

---

## Task 2 — Create Feature Branch

**Objective:** Membuat branch terpisah untuk mengembangkan perubahan tanpa mengubah branch utama secara langsung.

### Steps

1. Pastikan kamu sudah mengetahui nama branch utama.

2. Pindah ke branch utama jika diperlukan:

```bash
git switch main
```

Jika branch utama bernama `master`, gunakan:

```bash
git switch master
```

3. Ambil informasi terbaru dari remote:

```bash
git fetch origin
```

4. Sinkronkan branch utama dengan remote:

```bash
git pull --ff-only origin main
```

Sesuaikan `main` jika branch utama repository bernama `master`.

5. Buat feature branch:

```bash
git switch -c feature/update-deployment-docs
```

6. Periksa branch aktif:

```bash
git branch
```

### Verification

Pastikan branch aktif adalah:

```text
* feature/update-deployment-docs
```

Branch utama tetap tersedia dan tidak berubah.

---

## Task 3 — Update Project Documentation

**Objective:** Membuat perubahan nyata pada repository untuk diajukan melalui Pull Request.

### Steps

1. Periksa file repository:

```powershell
Get-ChildItem
```

2. Buat file dokumentasi baru bernama `DEPLOYMENT.md`:

```powershell
@"
# Deployment Guide

## Deployment Overview

This document describes the deployment workflow for the project.

## Deployment Steps

1. Prepare the application.
2. Build the application.
3. Run application tests.
4. Deploy the application.
5. Verify application availability.

## Verification

Check application status after deployment.
"@ | Set-Content DEPLOYMENT.md
```

3. Periksa isi file:

```powershell
Get-Content DEPLOYMENT.md
```

4. Periksa perubahan Git:

```bash
git status
```

5. Periksa detail perubahan:

```bash
git diff --no-index -- NUL DEPLOYMENT.md
```

> [!NOTE]
> Perintah `git diff --no-index` digunakan untuk membandingkan file baru dengan input kosong di Windows. Exit code non-zero dapat muncul karena memang ada perbedaan.

### Verification

Pastikan file `DEPLOYMENT.md` berhasil dibuat dan Git mendeteksi file tersebut sebagai untracked file.

---

## Task 4 — Commit Changes

**Objective:** Menyimpan perubahan dokumentasi ke dalam Git history.

### Steps

1. Tambahkan file ke staging area:

```bash
git add DEPLOYMENT.md
```

2. Periksa staging area:

```bash
git status
```

3. Buat commit:

```bash
git commit -m "Add deployment documentation"
```

4. Periksa commit terbaru:

```bash
git log -1 --oneline
```

5. Periksa status:

```bash
git status
```

### Verification

Pastikan commit berhasil dibuat dan working tree bersih.

---

## Task 5 — Push Feature Branch to GitHub

**Objective:** Mengirim feature branch beserta commit ke remote repository.

### Steps

Jalankan:

```bash
git push -u origin feature/update-deployment-docs
```

Penjelasan:

| Command | Fungsi |
|---|---|
| `git push` | Mengirim commit ke remote |
| `-u` | Mengatur upstream branch |
| `origin` | Nama remote |
| `feature/update-deployment-docs` | Nama branch yang dikirim |

Periksa branch remote:

```bash
git branch -r
```

Buka repository GitHub dan periksa apakah feature branch sudah tersedia.

### Verification

Pastikan:

- Push berhasil.
- Branch feature terlihat di GitHub.
- File `DEPLOYMENT.md` tersedia pada feature branch.

---

## Task 6 — Create Pull Request

**Objective:** Mengajukan perubahan dari feature branch ke branch utama melalui GitHub.

### Steps

1. Buka repository di GitHub.
2. Klik menu **Pull requests**.
3. Klik **New pull request**.
4. Pilih branch:

```text
base: main
compare: feature/update-deployment-docs
```

Jika branch utama bernama `master`, pilih `master` sebagai base.

5. Periksa bagian **Files changed**.
6. Pastikan file `DEPLOYMENT.md` muncul.
7. Klik **Create pull request**.

Gunakan informasi berikut:

**Title:**

```text
Add deployment documentation
```

**Description:**

```text
## Summary
- Add deployment documentation.
- Describe the deployment workflow.
- Include basic deployment verification steps.

## Purpose
Provide a documented deployment reference for the project.

## Testing
- Verified the documentation file locally.
- Verified the changes in the Pull Request.
```

8. Klik **Create pull request**.

### Verification

Pastikan Pull Request berhasil dibuat.

Periksa:

- Base branch.
- Compare branch.
- Title.
- Description.
- Files changed.

---

## Task 7 — Review Pull Request

**Objective:** Memeriksa perubahan sebelum melakukan merge.

### Steps

1. Buka Pull Request yang sudah dibuat.
2. Pilih tab **Files changed**.
3. Periksa isi `DEPLOYMENT.md`.
4. Pastikan tidak ada perubahan yang tidak disengaja.
5. Periksa tab **Conversation**.

Jika menggunakan repository pribadi dan tidak memiliki reviewer lain, lakukan self-review dengan memeriksa semua perubahan secara manual.

### Verification

Pastikan perubahan sesuai dengan tujuan task.

---

## Task 8 — Merge Pull Request

**Objective:** Menggabungkan perubahan feature branch ke branch utama melalui GitHub.

### Steps

1. Buka Pull Request.
2. Periksa status pemeriksaan dan review.
3. Jika semua persyaratan terpenuhi, klik **Merge pull request**.
4. Klik **Confirm merge**.
5. Pastikan GitHub menampilkan informasi bahwa Pull Request telah berhasil di-merge.

### Verification

Pastikan status Pull Request berubah menjadi:

```text
Merged
```

Perubahan sekarang sudah masuk ke branch utama.

> [!NOTE]
> Dalam repository tim, merge dapat memerlukan approval reviewer dan status CI checks yang berhasil. Repository pribadi untuk latihan mungkin tidak memiliki aturan tersebut.

---

## Task 9 — Verify Merge Locally

**Objective:** Memastikan perubahan yang sudah di-merge di GitHub juga tersedia pada repository lokal.

### Steps

1. Kembali ke PowerShell.
2. Pindah ke branch utama:

```bash
git switch main
```

Sesuaikan jika branch utama bernama `master`.

3. Ambil perubahan terbaru:

```bash
git pull origin main
```

4. Periksa file:

```powershell
Get-Content DEPLOYMENT.md
```

5. Periksa commit history:

```bash
git log --oneline -5
```

6. Periksa status:

```bash
git status
```

### Verification

Pastikan:

- `DEPLOYMENT.md` tersedia pada branch utama.
- Commit hasil merge terlihat pada history.
- Working tree bersih.

---

## Task 10 — Negative Test: Create Pull Request Without Changes

**Objective:** Memahami bahwa Pull Request membutuhkan perbedaan perubahan antara source branch dan target branch.

### Steps

1. Buka GitHub.
2. Klik **Pull requests**.
3. Klik **New pull request**.
4. Pilih branch utama yang sama sebagai base dan compare.

Contoh:

```text
base: main
compare: main
```

5. Amati hasil perbandingan.

### Expected Result

GitHub biasanya menampilkan informasi bahwa tidak ada perbedaan untuk dibandingkan, misalnya:

```text
There isn't anything to compare.
```

Tampilan dan redaksi dapat berubah mengikuti UI GitHub.

### Analysis

Mengapa Pull Request tidak dapat dibuat?

Karena source branch dan target branch tidak memiliki perubahan yang perlu diajukan.

Pull Request digunakan untuk mengusulkan perubahan, bukan sekadar membuat permintaan tanpa perbedaan.

---

## Challenge Tambahan

Coba ulangi workflow dengan perubahan kedua:

1. Buat branch `feature/update-project-overview`.
2. Tambahkan file `PROJECT-OVERVIEW.md`.
3. Buat commit.
4. Push branch ke GitHub.
5. Buat Pull Request.
6. Periksa perubahan.
7. Merge jika sudah siap.

Gunakan workflow yang sama tanpa mengubah branch utama secara langsung.

---

## Screenshot Checklist

- [ ] Screenshot 1 — Repository dan branch utama pada Task 1.
- [ ] Screenshot 2 — Feature branch berhasil dibuat.
- [ ] Screenshot 3 — File `DEPLOYMENT.md` dibuat.
- [ ] Screenshot 4 — Commit berhasil.
- [ ] Screenshot 5 — Push feature branch berhasil.
- [ ] Screenshot 6 — Feature branch terlihat di GitHub.
- [ ] Screenshot 7 — Pull Request dengan base dan compare branch.
- [ ] Screenshot 8 — Files changed pada Pull Request.
- [ ] Screenshot 9 — Pull Request berhasil di-merge.
- [ ] Screenshot 10 — File tersedia pada branch utama secara lokal.
- [ ] Screenshot 11 — Negative test tanpa perubahan.

Pastikan screenshot terminal menampilkan command dan output yang relevan. Jangan menampilkan token, password, atau private key.

---

## Cleanup

Setelah praktik selesai, kamu dapat menghapus feature branch yang sudah di-merge.

Hapus branch lokal:

```bash
git branch -d feature/update-deployment-docs
```

Hapus branch remote:

```bash
git push origin --delete feature/update-deployment-docs
```

> [!WARNING]
> Pastikan Pull Request sudah berhasil di-merge sebelum menghapus branch. Penghapusan branch remote akan mengubah repository GitHub, jadi lakukan hanya pada repository latihan yang kamu miliki.

---

## Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Push rejected | Remote memiliki perubahan yang belum ada secara lokal | Fetch dan integrasikan perubahan terlebih dahulu |
| Branch tidak muncul di GitHub | Branch belum di-push | Jalankan `git push -u origin branch-name` |
| No changes to compare | Tidak ada perbedaan antar-branch | Periksa source dan target branch |
| Merge conflict | Perubahan kedua branch saling bertentangan | Selesaikan conflict sebelum merge |
| Cannot merge Pull Request | Permission atau aturan repository tidak terpenuhi | Periksa permission dan branch protection |
| File tidak tersedia setelah merge | Belum memperbarui branch lokal | Jalankan `git pull origin main` |

## Refleksi

Jawab pertanyaan berikut:

1. Mengapa developer menggunakan feature branch?
2. Mengapa perubahan harus di-push sebelum membuat Pull Request?
3. Apa perbedaan base dan compare branch?
4. Apa tujuan code review?
5. Apa yang terjadi jika reviewer meminta perubahan?
6. Mengapa Pull Request dapat di-merge langsung melalui GitHub?
7. Apa perbedaan Git Merge lokal dengan Merge Pull Request di GitHub?
8. Mengapa Pull Request penting dalam workflow CI/CD?

## Checklist Penyelesaian

- [ ] Repository lokal siap.
- [ ] Feature branch dibuat.
- [ ] Dokumentasi diperbarui.
- [ ] Commit berhasil dibuat.
- [ ] Feature branch berhasil di-push.
- [ ] Pull Request berhasil dibuat.
- [ ] Perubahan berhasil diperiksa.
- [ ] Pull Request berhasil di-merge.
- [ ] Hasil merge diverifikasi secara lokal.
- [ ] Negative test dilakukan.
- [ ] Screenshot dikumpulkan.
- [ ] Refleksi diselesaikan.

## Referensi

- KodeKloud — Pull Requests:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/11e3e56d-e32d-4594-981f-0d66d8380fe0

- KodeKloud — Practice Lab:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/180214d6-c269-41dc-87e8-753a0b852823

- GitHub — About Pull Requests:
  https://docs.github.com/en/pull-requests
