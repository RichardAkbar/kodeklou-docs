
# Lab: Git File States & Commit Management

> **Level:** Beginner  
> **Durasi:** 60–90 menit  
> **Environment:** Windows PowerShell + Git  
> **Related Topic:** Git for Beginners — Demo Initialize a Git Repository

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Mengidentifikasi Untracked, Modified, dan Staged Changes.
- Memahami hubungan Working Directory, Staging Area, dan Local Repository.
- Menggunakan `git diff` dan `git diff --cached`.
- Mengembalikan perubahan menggunakan `git restore`.
- Mengeluarkan file dari Staging Area menggunakan `git restore --staged`.
- Memisahkan perubahan menjadi beberapa atomic commits.
- Mengelola file yang tidak perlu di-track menggunakan `git rm --cached`.
- Menggunakan `.gitignore` untuk mengabaikan file tertentu.

## 2. Skenario

Kamu bekerja sebagai Junior DevOps Engineer dalam sebuah tim yang mengembangkan infrastructure documentation.

Tim sedang menyiapkan dokumentasi untuk infrastructure yang terdiri dari:

- Application Infrastructure
- Monitoring Infrastructure
- Deployment Procedure

Dalam proses pengembangan, kamu menerima beberapa perubahan:

1. Membuat dokumentasi awal.
2. Memperbarui dokumentasi monitoring.
3. Menambahkan dokumentasi deployment.
4. Membatalkan perubahan yang tidak disengaja.
5. Memisahkan perubahan yang berbeda menjadi commit terpisah.
6. Mengabaikan file personal yang tidak boleh masuk repository.

Tugasmu adalah mengelola semua perubahan tersebut menggunakan Git dengan workflow yang benar.

## 3. Prasyarat

Pastikan Git sudah terinstall.

```powershell
git --version
```

Pastikan identitas Git sudah dikonfigurasi:

```powershell
git config --global user.name
git config --global user.email
```

Jika belum:

```powershell
git config --global user.name "Richard Akbar"
git config --global user.email "email-kamu@example.com"
```

Periksa konfigurasi:

```powershell
git config --list
```

> [!NOTE]
> Gunakan Git Bash atau Windows PowerShell. Contoh pembuatan file dalam lab ini menggunakan PowerShell.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Create Documentation Files"] --> B["Working Directory"]
    B --> C["git status"]
    C --> D["Untracked / Modified"]
    D --> E["git add"]
    E --> F["Staging Area"]
    F --> G["git diff --cached"]
    G --> H["git commit"]
    H --> I["Local Repository"]
    I --> J["Commit History"]
    B --> K["git restore"]
    F --> L["git restore --staged"]
    B --> M[".gitignore"]
```

## 5. Task 1 — Initialize Project Repository

### Objective

Membuat project directory dan menginisialisasi local Git repository.

### Steps

1. Masuk ke direktori tempat menyimpan latihan.

```powershell
cd $HOME\Documents
```

2. Buat direktori project:

```powershell
mkdir git-file-states-lab
cd git-file-states-lab
```

3. Inisialisasi Git:

```powershell
git init
```

4. Periksa struktur direktori:

```powershell
Get-ChildItem -Force
```

5. Periksa status:

```powershell
git status
```

### Verification

Pastikan:

- Repository berhasil diinisialisasi.
- Direktori `.git` tersedia.
- `git status` dapat membaca repository.
- Belum ada commit.

### Expected Output

Contoh:

```text
Initialized empty Git repository in .../git-file-states-lab/.git/
```

Status awal:

```text
No commits yet
nothing to commit
```

### Checkpoint

- [ ] Project directory berhasil dibuat.
- [ ] Git repository berhasil diinisialisasi.
- [ ] Direktori `.git` tersedia.

---

## 6. Task 2 — Create and Track Documentation Files

### Objective

Membuat dokumentasi project dan memahami kondisi Untracked File.

### Steps

1. Buat tiga file:

```powershell
New-Item README.md -ItemType File
New-Item monitoring.md -ItemType File
New-Item deployment.md -ItemType File
```

2. Isi file README:

```powershell
Set-Content README.md "# Infrastructure Documentation"
Add-Content README.md ""
Add-Content README.md "Project documentation for infrastructure operations."
```

3. Isi file monitoring:

```powershell
Set-Content monitoring.md "# Monitoring Infrastructure"
Add-Content monitoring.md ""
Add-Content monitoring.md "Monitoring will use Prometheus and Grafana."
```

4. Isi file deployment:

```powershell
Set-Content deployment.md "# Deployment Procedure"
Add-Content deployment.md ""
Add-Content deployment.md "This document describes the deployment process."
```

5. Periksa file:

```powershell
Get-ChildItem
```

6. Periksa status Git:

```powershell
git status
```

### Expected Output

Git mendeteksi tiga file baru:

```text
Untracked files:
    README.md
    monitoring.md
    deployment.md
```

### Verification

Jalankan:

```powershell
git status --short
```

Contoh:

```text
?? README.md
?? deployment.md
?? monitoring.md
```

Keterangan:

- `??` menunjukkan file belum di-track.
- File belum masuk Staging Area.
- Belum ada perubahan yang dapat dimasukkan ke commit.

### Checkpoint

- [ ] Tiga file berhasil dibuat.
- [ ] Git mendeteksi ketiganya sebagai Untracked.
- [ ] Memahami arti `??` pada `git status --short`.

---

## 7. Task 3 — Stage and Create Initial Commit

### Objective

Memasukkan dokumentasi awal ke Staging Area dan membuat commit pertama.

### Steps

1. Tambahkan README:

```powershell
git add README.md
```

2. Periksa status:

```powershell
git status
```

3. Tambahkan dua file lainnya:

```powershell
git add monitoring.md deployment.md
```

4. Periksa perubahan staged:

```powershell
git status
```

5. Periksa isi perubahan staged:

```powershell
git diff --cached
```

6. Buat commit:

```powershell
git commit -m "Add initial infrastructure documentation"
```

7. Periksa riwayat:

```powershell
git log --oneline
```

### Expected Output

Contoh:

```text
[main abc1234] Add initial infrastructure documentation
 3 files changed
 create mode 100644 README.md
 create mode 100644 monitoring.md
 create mode 100644 deployment.md
```

Hash commit dan nama branch dapat berbeda.

### Verification

```powershell
git status
```

Contoh:

```text
nothing to commit, working tree clean
```

### Checkpoint

- [ ] Semua file berhasil di-stage.
- [ ] Initial commit berhasil dibuat.
- [ ] Riwayat commit dapat diperiksa.
- [ ] Working Tree sudah clean.

---

## 8. Task 4 — Identify Modified Files

### Objective

Memahami kondisi Modified setelah mengubah file yang sudah tracked.

### Steps

1. Tambahkan informasi baru ke README:

```powershell
Add-Content README.md ""
Add-Content README.md "## Infrastructure Components"
Add-Content README.md "- Linux Server"
Add-Content README.md "- Docker"
Add-Content README.md "- Kubernetes"
```

2. Periksa status:

```powershell
git status
```

3. Lihat perbedaan:

```powershell
git diff
```

### Expected Output

Contoh:

```text
Changes not staged for commit:
    modified: README.md
```

### Analisis

File README sekarang:

- Sudah tracked.
- Sudah memiliki versi sebelumnya dalam commit.
- Mengalami perubahan pada Working Directory.
- Belum dimasukkan ke Staging Area.

### Verification

```powershell
git diff -- README.md
```

Periksa apakah penambahan Infrastructure Components terlihat.

### Checkpoint

- [ ] README terdeteksi sebagai Modified.
- [ ] `git diff` menampilkan perubahan.
- [ ] Memahami perbedaan Modified dan Untracked.

---

## 9. Task 5 — Restore Unstaged Changes

### Objective

Membatalkan perubahan yang tidak disengaja pada Working Directory.

### Skenario

Kamu sedang mengedit README, tetapi ternyata perubahan yang dimasukkan tidak diperlukan.

### Steps

1. Periksa perubahan:

```powershell
git diff
```

2. Kembalikan README ke versi pada Staging Area:

```powershell
git restore README.md
```

3. Periksa status:

```powershell
git status
```

4. Periksa isi file:

```powershell
Get-Content README.md
```

### Expected Output

Contoh:

```text
nothing to commit, working tree clean
```

Perubahan Infrastructure Components yang tadi ditambahkan sudah tidak ada.

### Verification

```powershell
git diff
```

Seharusnya tidak ada output perubahan.

> [!WARNING]
> `git restore README.md` dapat menghapus perubahan lokal yang belum di-stage. Jangan gunakan sebelum memastikan perubahan tersebut memang boleh dibuang.

### Checkpoint

- [ ] Perubahan unstaged berhasil dibatalkan.
- [ ] README kembali ke versi sebelumnya.
- [ ] Working Tree kembali clean.

---

## 10. Task 6 — Create Atomic Commits

### Objective

Memisahkan perubahan yang berbeda menjadi commit terpisah.

### Skenario

Tim meminta dua pekerjaan yang berbeda:

1. Memperbarui monitoring documentation.
2. Memperbarui deployment documentation.

Kedua perubahan tidak berkaitan sehingga sebaiknya dibuat dalam commit berbeda.

### Steps

1. Tambahkan informasi baru ke monitoring:

```powershell
Add-Content monitoring.md ""
Add-Content monitoring.md "## Monitoring Components"
Add-Content monitoring.md "- Prometheus"
Add-Content monitoring.md "- Grafana"
```

2. Tambahkan informasi baru ke deployment:

```powershell
Add-Content deployment.md ""
Add-Content deployment.md "## Deployment Steps"
Add-Content deployment.md "- Build application"
Add-Content deployment.md "- Deploy application"
```

3. Periksa status:

```powershell
git status
```

### Expected Output

```text
Changes not staged for commit:
    modified: deployment.md
    modified: monitoring.md
```

4. Stage hanya monitoring:

```powershell
git add monitoring.md
```

5. Periksa status:

```powershell
git status
```

### Expected Output

```text
Changes to be committed:
    modified: monitoring.md

Changes not staged for commit:
    modified: deployment.md
```

6. Commit monitoring:

```powershell
git commit -m "Update monitoring documentation"
```

7. Periksa status:

```powershell
git status
```

8. Stage deployment:

```powershell
git add deployment.md
```

9. Commit deployment:

```powershell
git commit -m "Update deployment documentation"
```

10. Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan terdapat tiga commit:

```text
<hash> Update deployment documentation
<hash> Update monitoring documentation
<hash> Add initial infrastructure documentation
```

### Checkpoint

- [ ] Monitoring dan deployment di-stage secara terpisah.
- [ ] Commit monitoring berhasil dibuat.
- [ ] Commit deployment berhasil dibuat.
- [ ] Riwayat menunjukkan perubahan yang terpisah.

---

## 11. Task 7 — Handle Staged and Modified File Simultaneously

### Objective

Memahami kondisi ketika satu file memiliki perubahan staged dan unstaged secara bersamaan.

### Skenario

Kamu memperbarui monitoring documentation dan sudah memasukkan perubahan tersebut ke Staging Area.

Namun, setelah staging, kamu kembali mengubah file yang sama.

### Steps

1. Tambahkan informasi pertama:

```powershell
Add-Content monitoring.md ""
Add-Content monitoring.md "## Alerting"
Add-Content monitoring.md "- Configure alert rules"
```

2. Masukkan perubahan ke Staging Area:

```powershell
git add monitoring.md
```

3. Tambahkan perubahan kedua setelah staging:

```powershell
Add-Content monitoring.md "- Configure notification channels"
```

4. Periksa status:

```powershell
git status
```

### Expected Output

Contoh:

```text
Changes to be committed:
    modified: monitoring.md

Changes not staged for commit:
    modified: monitoring.md
```

### Analisis

Git menunjukkan file yang sama dalam dua bagian karena:

- Perubahan pertama sudah disimpan di index.
- Perubahan kedua terjadi setelah proses staging.
- Perubahan kedua belum masuk ke Staging Area.

5. Periksa perubahan staged:

```powershell
git diff --cached
```

6. Periksa perubahan unstaged:

```powershell
git diff
```

7. Buat keputusan: pertahankan perubahan yang sudah di-stage, tetapi batalkan perubahan kedua yang belum di-stage.

```powershell
git restore monitoring.md
```

8. Periksa status:

```powershell
git status
```

### Expected Output

Contoh:

```text
Changes to be committed:
    modified: monitoring.md
```

Perubahan kedua sudah dibuang, tetapi perubahan pertama tetap staged.

9. Commit perubahan:

```powershell
git commit -m "Add monitoring alerting configuration"
```

### Verification

```powershell
git status
git log --oneline
```

### Checkpoint

- [ ] File berhasil berada pada dua kategori status.
- [ ] `git diff` dan `git diff --cached` dapat dibedakan.
- [ ] Perubahan unstaged berhasil dibatalkan.
- [ ] Perubahan staged tetap dipertahankan.
- [ ] Commit berhasil dibuat.

---

## 12. Task 8 — Unstage a File Without Losing Local Changes

### Objective

Mengeluarkan perubahan dari Staging Area tanpa membuang perubahan lokal.

### Skenario

Kamu memperbarui README dan deployment documentation.

Namun, tim meminta deployment documentation diprioritaskan. Perubahan README harus tetap ada, tetapi belum boleh ikut masuk commit.

### Steps

1. Ubah README:

```powershell
Add-Content README.md ""
Add-Content README.md "## Infrastructure Notes"
Add-Content README.md "- Infrastructure documentation"
```

2. Ubah deployment:

```powershell
Add-Content deployment.md ""
Add-Content deployment.md "## Rollout"
Add-Content deployment.md "- Validate deployment"
```

3. Stage kedua file:

```powershell
git add README.md deployment.md
```

4. Periksa:

```powershell
git status
```

5. Keluarkan README dari Staging Area:

```powershell
git restore --staged README.md
```

6. Periksa status:

```powershell
git status
```

### Expected Output

```text
Changes to be committed:
    modified: deployment.md

Changes not staged for commit:
    modified: README.md
```

7. Commit hanya deployment:

```powershell
git commit -m "Add deployment rollout procedure"
```

8. Periksa status:

```powershell
git status
```

### Verification

README harus tetap Modified, bukan hilang.

Deployment harus sudah masuk ke commit.

### Checkpoint

- [ ] README berhasil dikeluarkan dari Staging Area.
- [ ] Perubahan README tetap ada di Working Directory.
- [ ] Deployment berhasil di-commit secara terpisah.

---

## 13. Task 9 — Manage Personal Files with .gitignore

### Objective

Mencegah file personal masuk ke Git repository.

### Skenario

Saat bekerja, kamu membuat file personal bernama `notes.txt`.

File tersebut berisi catatan pribadi dan tidak boleh dibagikan ke repository.

### Steps

1. Buat file:

```powershell
Set-Content notes.txt "Personal infrastructure notes"
```

2. Periksa status:

```powershell
git status
```

File akan terdeteksi sebagai Untracked.

3. Simulasikan kesalahan: masukkan seluruh perubahan ke staging.

```powershell
git add .
```

4. Periksa:

```powershell
git status
```

Sekarang `notes.txt` ikut masuk ke Staging Area.

5. Keluarkan file dari Git index tanpa menghapus file lokal:

```powershell
git rm --cached notes.txt
```

6. Periksa apakah file masih tersedia:

```powershell
Test-Path notes.txt
```

Expected output:

```text
True
```

7. Buat `.gitignore`:

```powershell
Set-Content .gitignore "notes.txt"
```

8. Periksa isi `.gitignore`:

```powershell
Get-Content .gitignore
```

9. Periksa status:

```powershell
git status
```

### Expected Output

`notes.txt` tidak lagi ditampilkan sebagai Untracked File.

`.gitignore` akan muncul sebagai file baru yang belum di-stage.

### Verification

Jalankan:

```powershell
git check-ignore -v notes.txt
```

Contoh:

```text
.gitignore:1:notes.txt    notes.txt
```

10. Tambahkan `.gitignore` ke repository:

```powershell
git add .gitignore
git commit -m "Add gitignore for personal notes"
```

11. Periksa status:

```powershell
git status
```

### Checkpoint

- [ ] `notes.txt` berhasil dikeluarkan dari index.
- [ ] File lokal tetap tersedia.
- [ ] `.gitignore` berhasil dibuat.
- [ ] Git mengabaikan `notes.txt`.
- [ ] `.gitignore` berhasil di-commit.

---

## 14. Task 10 — Final Repository Verification

### Objective

Memastikan seluruh pekerjaan tersimpan dengan benar dan repository berada dalam kondisi clean.

### Steps

1. Periksa status:

```powershell
git status
```

2. Periksa seluruh commit:

```powershell
git log --oneline
```

3. Periksa struktur file:

```powershell
Get-ChildItem -Force
```

4. Periksa isi `.gitignore`:

```powershell
Get-Content .gitignore
```

5. Periksa apakah notes diabaikan:

```powershell
git check-ignore -v notes.txt
```

6. Periksa perubahan terakhir:

```powershell
git show --stat HEAD
```

### Expected Output

Contoh status:

```text
nothing to commit, working tree clean
```

Contoh struktur:

```text
.git/
.gitignore
README.md
monitoring.md
deployment.md
notes.txt
```

Contoh riwayat:

```text
<hash> Add gitignore for personal notes
<hash> Add deployment rollout procedure
<hash> Add monitoring alerting configuration
<hash> Update deployment documentation
<hash> Update monitoring documentation
<hash> Add initial infrastructure documentation
```

Hash dan jumlah commit dapat berbeda jika kamu membuat commit tambahan.

### Checkpoint

- [ ] Repository dalam kondisi clean.
- [ ] Seluruh commit tercatat.
- [ ] File personal masih tersedia secara lokal.
- [ ] File personal tidak masuk tracking.
- [ ] `.gitignore` tersimpan dalam repository.

---

## 15. Challenge Tambahan

<badge color="warning">Challenge</badge>

### Scenario: Emergency Documentation Update

Tim menemukan bahwa dokumentasi monitoring dan deployment perlu diperbarui.

Namun, ada satu perubahan tambahan pada README yang belum disetujui.

Tugasmu:

1. Ubah `monitoring.md` dengan menambahkan informasi alert severity.
2. Ubah `deployment.md` dengan menambahkan rollback procedure.
3. Ubah `README.md` dengan menambahkan catatan sementara.
4. Stage hanya `monitoring.md` dan `deployment.md`.
5. Pastikan README tidak ikut staged.
6. Buat satu commit yang berisi perubahan monitoring dan deployment karena keduanya merupakan satu pekerjaan yang disetujui.
7. Pastikan README masih Modified.
8. Batalkan perubahan README jika catatan tersebut memang tidak diperlukan.
9. Periksa riwayat commit.

### Expected Result

- Monitoring dan deployment masuk dalam satu commit.
- README tidak masuk ke commit tersebut.
- README kembali ke kondisi clean setelah perubahan yang tidak disetujui dibatalkan.

<details>
<summary>Hint 1 — Memeriksa status</summary>

```powershell
git status
```

</details>

<details>
<summary>Hint 2 — Stage file tertentu</summary>

```powershell
git add monitoring.md deployment.md
```

</details>

<details>
<summary>Hint 3 — Membuat commit</summary>

```powershell
git commit -m "Update monitoring and deployment procedures"
```

</details>

<details>
<summary>Hint 4 — Membatalkan perubahan README</summary>

```powershell
git restore README.md
```

</details>

---

## 16. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| File tetap Untracked | Belum di-stage | Jalankan `git add` |
| File Modified setelah staging | Ada perubahan baru setelah `git add` | Periksa `git diff`, kemudian stage ulang jika diperlukan |
| File muncul staged dan modified | Ada perubahan setelah staging | Gunakan `git diff` dan `git diff --cached` |
| Perubahan hilang setelah restore | Perubahan unstaged dibuang | Pastikan perubahan sudah di-stage atau disimpan sebelum restore |
| File masih muncul setelah masuk `.gitignore` | File sudah tracked | Gunakan `git rm --cached` sesuai kebutuhan |
| `git rm --cached` gagal | File belum berada dalam index atau kondisi berbeda | Periksa `git status` dan apakah file sudah staged |
| Working Tree tidak clean | Masih ada perubahan lokal | Periksa `git status` dan selesaikan perubahan |

## 17. Cleanup

Jika ingin menghapus hasil lab, keluar dari direktori:

```powershell
cd ..
```

Kemudian:

```powershell
Remove-Item -Recurse -Force .\git-file-states-lab
```

> [!WARNING]
> Perintah ini menghapus seluruh project dan riwayat Git lokal secara permanen. Jangan jalankan jika ingin mempertahankan hasil latihan untuk portfolio.

## 18. Refleksi

Jawab menggunakan pemahamanmu sendiri:

1. Apa perbedaan Untracked, Modified, dan Staged?
2. Mengapa satu file dapat muncul pada bagian staged dan unstaged secara bersamaan?
3. Apa perbedaan `git restore` dan `git restore --staged`?
4. Mengapa atomic commits penting dalam project yang dikerjakan oleh banyak developer?
5. Apa perbedaan `git rm` dan `git rm --cached`?
6. Mengapa `.gitignore` tidak otomatis menghentikan tracking file yang sudah di-commit?
7. Apa risiko menggunakan `git add .` tanpa memeriksa `git status` terlebih dahulu?

## 19. Checklist Penyelesaian

- [ ] Task 1 — Initialize Project Repository
- [ ] Task 2 — Create and Track Documentation Files
- [ ] Task 3 — Stage and Create Initial Commit
- [ ] Task 4 — Identify Modified Files
- [ ] Task 5 — Restore Unstaged Changes
- [ ] Task 6 — Create Atomic Commits
- [ ] Task 7 — Handle Staged and Modified File Simultaneously
- [ ] Task 8 — Unstage a File Without Losing Local Changes
- [ ] Task 9 — Manage Personal Files with .gitignore
- [ ] Task 10 — Final Repository Verification
- [ ] Challenge Tambahan
- [ ] Refleksi selesai

## 20. Dokumentasi GitHub dan Screenshot

Nama folder yang disarankan:

`03-Git-File-States-and-Commit-Management`

Rekomendasi screenshot:

| No. | Screenshot | Bagian yang harus terlihat |
|---|---|---|
| 1 | Git Initialization | Perintah `git init` dan hasilnya |
| 2 | Untracked Files | Output `git status` saat file baru dibuat |
| 3 | Staging Area | Output `git status` setelah `git add` |
| 4 | Modified File | Output `git status` dan `git diff` |
| 5 | Restore Changes | Perintah `git restore` dan status clean |
| 6 | Atomic Commits | Riwayat commit monitoring dan deployment |
| 7 | Staged + Modified | File yang muncul dalam dua bagian status |
| 8 | Unstage File | Perintah `git restore --staged` |
| 9 | Git Ignore | Isi `.gitignore` dan output `git check-ignore -v` |
| 10 | Final Verification | Output `git status` dan `git log --oneline` |

Pastikan screenshot menampilkan perintah dan output yang relevan. Jangan tampilkan credential atau informasi sensitif.

## 21. Referensi

- [KodeKloud — Demo Initialize a GIT Repository](https://learn.kodekloud.com/user/courses/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/d50761b6-2b8d-4848-b7eb-363622d91975)
- [Git Documentation — git status](https://git-scm.com/docs/git-status)
- [Git Documentation — git add](https://git-scm.com/docs/git-add)
- [Git Documentation — git diff](https://git-scm.com/docs/git-diff)
- [Git Documentation — git restore](https://git-scm.com/docs/git-restore)
- [Git Documentation — git rm](https://git-scm.com/docs/git-rm)
- [Git Documentation — gitignore](https://git-scm.com/docs/gitignore)
