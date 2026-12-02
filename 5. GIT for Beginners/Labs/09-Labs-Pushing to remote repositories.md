
# Lab: Pushing to Remote Repositories — Synchronize Local and Remote

> **Level:** Beginner  
> **Durasi:** 60–75 menit  
> **Environment:** Windows PowerShell / Git Bash  
> **Platform:** GitHub  
> **Topic:** Git Push  
> **Course:** KodeKloud — Git for Beginners

---

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Memahami fungsi `git push`.
- Mengirimkan commit lokal ke Remote Repository.
- Memahami penggunaan remote alias `origin`.
- Mengirimkan branch `main` ke GitHub.
- Memverifikasi commit yang berhasil di-push.
- Memahami hubungan local commit dan remote commit.
- Mengidentifikasi kesalahan umum ketika melakukan push.

## 2. Skenario

Kamu bekerja sebagai Junior DevOps Engineer.

Kamu sudah memiliki aplikasi lokal yang terhubung dengan GitHub. Tim meminta kamu mengirimkan perubahan terbaru agar anggota tim lain dapat mengambil source code tersebut.

Tugas kamu:

1. Memeriksa konfigurasi remote.
2. Membuat perubahan pada project.
3. Membuat commit baru.
4. Mengirim commit menggunakan `git push`.
5. Memverifikasi hasilnya di GitHub.
6. Melakukan negative test.

## 3. Prasyarat

Pastikan kamu sudah menyelesaikan materi:

- Initialize a Git Repository.
- Initialize Remote Repositories.
- Git Commit.
- Git Branches.

Pastikan juga:

- Git sudah terinstal.
- Memiliki akun GitHub.
- Sudah membuat repository GitHub.
- Local repository sudah terhubung ke remote bernama `origin`.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Developer"] --> B["Local Repository"]
    B --> C["Create / Modify Files"]
    C --> D["git add"]
    D --> E["git commit"]
    E --> F["git push origin main"]
    F --> G["GitHub Remote Repository"]
    G --> H["Other Developers Can Fetch Changes"]
```

**Target akhir:**

Local Repository dan GitHub memiliki commit terbaru yang sama.

---

## Task 1 — Verify Local Repository and Remote

**Objective:** Memastikan repository lokal sudah terhubung dengan GitHub.

### Steps

1. Masuk ke folder repository yang sudah dibuat pada lab sebelumnya.

```powershell
cd remote-repository-lab
```

2. Periksa status:

```bash
git status
```

3. Periksa branch:

```bash
git branch
```

4. Periksa remote:

```bash
git remote -v
```

5. Periksa commit history:

```bash
git log --oneline
```

### Verification

Pastikan:

- Branch aktif adalah `main`.
- Remote bernama `origin` tersedia.
- URL remote sesuai dengan repository GitHub milikmu.
- Repository memiliki minimal satu commit.

### Expected Output

```text
* main
```

Remote:

```text
origin  https://github.com/USERNAME/remote-repository-lab.git (fetch)
origin  https://github.com/USERNAME/remote-repository-lab.git (push)
```

<details>
<summary>Hint / Solution</summary>

Jika remote belum tersedia, tambahkan menggunakan:

```bash
git remote add origin https://github.com/USERNAME/remote-repository-lab.git
```

Ganti URL dengan repository milikmu.

Jangan membuat remote baru jika `origin` sudah benar.

</details>

---

## Task 2 — Create New Application Changes

**Objective:** Membuat perubahan baru pada project lokal.

### Steps

1. Buat file baru:

```powershell
Set-Content app.txt "E-Commerce Application"
```

2. Tambahkan informasi fitur:

```powershell
Add-Content app.txt "User Authentication"
```

3. Tambahkan informasi versi:

```powershell
Add-Content app.txt "Version 1.1"
```

Jika menggunakan Git Bash:

```bash
echo "E-Commerce Application" > app.txt
echo "User Authentication" >> app.txt
echo "Version 1.1" >> app.txt
```

4. Periksa isi file:

```bash
cat app.txt
```

5. Periksa status:

```bash
git status
```

### Verification

Expected:

```text
E-Commerce Application
User Authentication
Version 1.1
```

Status akan menunjukkan `app.txt` sebagai untracked file atau modified file, tergantung apakah file tersebut sebelumnya sudah ada.

<details>
<summary>Hint / Solution</summary>

Command `Set-Content` membuat atau mengganti isi file.

Command `Add-Content` menambahkan baris baru ke file.

Periksa perubahan sebelum melanjutkan:

```bash
git status
git diff
```

</details>

---

## Task 3 — Stage and Commit Changes

**Objective:** Menyimpan perubahan ke dalam local Git history sebelum dikirim ke GitHub.

### Steps

1. Stage file:

```bash
git add app.txt
```

2. Periksa staging area:

```bash
git status
```

3. Buat commit:

```bash
git commit -m "Add application information"
```

4. Periksa commit history:

```bash
git log --oneline
```

5. Periksa status:

```bash
git status
```

### Verification

Expected commit:

```text
a1b2c3d Add application information
```

Hash hanya contoh.

Expected status:

```text
nothing to commit, working tree clean
```

<details>
<summary>Hint / Solution</summary>

Ingat urutan dasar Git:

```bash
git add app.txt
git commit -m "Add application information"
```

Git Push hanya mengirimkan commit yang sudah dibuat. File yang belum di-commit tidak akan dikirim sebagai commit baru.

</details>

---

## Task 4 — Perform Git Push

**Objective:** Mengirimkan commit lokal ke GitHub.

### Steps

1. Pastikan branch aktif:

```bash
git branch
```

2. Periksa remote:

```bash
git remote -v
```

3. Jalankan Git Push:

```bash
git push origin main
```

4. Amati output terminal.

Jika diminta autentikasi, gunakan mekanisme GitHub authentication yang tersedia, misalnya Git Credential Manager.

### Verification

Expected output kurang lebih:

```text
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (3/3), done.
To https://github.com/USERNAME/remote-repository-lab.git
   abc1234..def5678  main -> main
```

Jumlah objek dan hash dapat berbeda.

### Expected Understanding

- `git push` mengirimkan commit lokal.
- `origin` menunjukkan remote tujuan.
- `main` menunjukkan branch yang dikirim.
- Remote menerima commit baru jika push berhasil.

<details>
<summary>Hint / Solution</summary>

Struktur command:

```bash
git push <remote-alias> <branch-name>
```

Contoh:

```bash
git push origin main
```

Pastikan nama branch sesuai dengan branch lokal yang sedang digunakan.

</details>

---

## Task 5 — Verify Changes on GitHub

**Objective:** Memastikan perubahan lokal sudah tersedia di remote repository.

### Steps

1. Buka GitHub:

https://github.com

2. Masuk ke repository:

```text
remote-repository-lab
```

3. Pastikan branch yang dibuka adalah `main`.

4. Cari file:

```text
app.txt
```

5. Buka file tersebut.

6. Periksa isi file.

7. Buka commit history.

### Verification

Pastikan:

- File `app.txt` tersedia di GitHub.
- Isinya sama dengan versi lokal.
- Commit `Add application information` terlihat di commit history.

### Expected Result

GitHub menampilkan:

```text
E-Commerce Application
User Authentication
Version 1.1
```

<details>
<summary>Hint / Solution</summary>

Jika file belum terlihat, periksa apakah:

```bash
git push origin main
```

benar-benar berhasil.

Kemudian periksa branch yang sedang dibuka di GitHub.

</details>

---

## Task 6 — Verify Local and Remote Commit Status

**Objective:** Memahami apakah commit lokal sudah berhasil dikirim ke remote.

### Steps

1. Periksa commit lokal:

```bash
git log --oneline
```

2. Periksa status:

```bash
git status
```

3. Periksa informasi remote:

```bash
git remote -v
```

4. Periksa informasi commit yang tersedia pada remote:

```bash
git ls-remote origin refs/heads/main
```

5. Bandingkan hash commit terbaru lokal:

```bash
git rev-parse HEAD
```

dengan hash remote dari `git ls-remote`.

### Verification

Jika push berhasil dan tidak ada perubahan remote setelahnya, hash commit lokal dan remote seharusnya sama.

Contoh:

```text
Local HEAD:
def5678...

Remote main:
def5678...
```

### Expected Understanding

Ketika kedua hash sama, branch lokal dan remote menunjuk ke commit yang sama.

> [!NOTE]
> Perbandingan ini mengasumsikan tidak ada developer lain yang mengirim commit baru setelah push kamu.

<details>
<summary>Hint / Solution</summary>

Gunakan:

```bash
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

Bandingkan hash yang ditampilkan.

</details>

---

## Task 7 — Negative Test: Push Without New Commits

**Objective:** Mengamati perilaku Git ketika tidak ada commit baru yang perlu dikirim.

### Steps

1. Pastikan tidak ada perubahan:

```bash
git status
```

2. Jalankan kembali:

```bash
git push origin main
```

3. Amati output.

### Expected Output

```text
Everything up-to-date
```

### Analisis

Mengapa Git menampilkan `Everything up-to-date`?

Karena tidak ada commit lokal baru yang perlu dikirim ke remote.

Remote sudah memiliki commit yang sama dengan local branch.

<details>
<summary>Hint / Solution</summary>

Git Push tidak harus selalu mengirim objek baru.

Jika remote sudah memiliki seluruh commit yang dibutuhkan, Git tidak perlu melakukan transfer tambahan.

</details>

---

## Task 8 — Additional Challenge: Push a New Feature Branch

**Objective:** Mengirimkan branch selain `main` ke GitHub.

> [!NOTE]
> Ini merupakan materi tambahan di luar fokus utama lesson.

### Steps

1. Buat branch baru:

```bash
git checkout -b feature/profile
```

2. Buat file:

```bash
echo "User Profile Feature" > profile.txt
```

3. Stage dan commit:

```bash
git add profile.txt
git commit -m "Add user profile feature"
```

4. Push branch ke remote:

```bash
git push -u origin feature/profile
```

5. Periksa branch di GitHub.

### Verification

Pastikan branch berikut tersedia:

```text
main
feature/profile
```

### Penjelasan Tambahan

Opsi `-u` atau `--set-upstream` mengatur upstream tracking branch.

Setelah upstream diatur, pada push berikutnya kamu dapat menggunakan:

```bash
git push
```

tanpa harus selalu menuliskan remote dan nama branch.

<details>
<summary>Hint / Solution</summary>

Command lengkap:

```bash
git push -u origin feature/profile
```

Pastikan kamu sedang berada di branch `feature/profile` sebelum menjalankan push.

</details>

---

## 5. Screenshot Checklist untuk GitHub

Ambil screenshot berikut sebagai bukti pengerjaan:

- [ ] Screenshot 1 — Konfigurasi remote menggunakan `git remote -v`.
- [ ] Screenshot 2 — File `app.txt` berhasil dibuat.
- [ ] Screenshot 3 — Commit `Add application information` berhasil dibuat.
- [ ] Screenshot 4 — Output `git push origin main` berhasil.
- [ ] Screenshot 5 — File `app.txt` terlihat pada GitHub.
- [ ] Screenshot 6 — Commit history di GitHub.
- [ ] Screenshot 7 — Perbandingan hash local dan remote.
- [ ] Screenshot 8 — Negative test `Everything up-to-date`.
- [ ] Screenshot 9 — Branch `feature/profile` berhasil di-push.

**Tips:** Pastikan screenshot menampilkan command dan output terminal. Untuk screenshot GitHub, tampilkan nama repository, branch, dan file atau commit yang sedang diverifikasi.

---

## 6. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `src refspec main does not match any` | Branch main belum tersedia atau belum memiliki commit | Periksa `git branch` dan `git log` |
| `Authentication failed` | Autentikasi GitHub gagal | Periksa Git Credential Manager |
| `Permission denied` | Akun tidak memiliki izin push | Periksa akses repository |
| `rejected (fetch first)` | Remote memiliki commit yang belum ada di lokal | Fetch dan integrasikan perubahan remote |
| `non-fast-forward` | Local branch tertinggal dari remote | Sinkronkan branch sebelum push |
| `Everything up-to-date` | Tidak ada commit baru | Tidak perlu melakukan push ulang |
| `origin does not appear to be a git repository` | Remote belum dikonfigurasi dengan benar | Periksa `git remote -v` |

### Troubleshooting Commands

```bash
# Memeriksa status repository
git status

# Memeriksa branch aktif
git branch

# Memeriksa remote
git remote -v

# Memeriksa commit history
git log --oneline

# Mengambil informasi terbaru dari remote
git fetch origin

# Mengintegrasikan perubahan remote ke branch lokal
git pull origin main
```

> [!WARNING]
> Jangan langsung menggunakan `git push --force` ketika push ditolak. Periksa terlebih dahulu apakah remote memiliki commit yang belum dimiliki lokal.

---

## 7. Cleanup

Jika lab sudah selesai dan semua bukti dokumentasi sudah disimpan:

Windows PowerShell:

```powershell
cd ..
Remove-Item -Recurse -Force .\remote-repository-lab
```

> [!WARNING]
> Menghapus folder lokal tidak menghapus repository GitHub. Pastikan kamu memahami perbedaan keduanya sebelum melakukan cleanup.

Jika ingin mempertahankan repository untuk portfolio, jangan hapus folder maupun repository GitHub.

---

## 8. Refleksi

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa fungsi utama `git push`?
2. Mengapa Git Push membutuhkan remote alias dan nama branch?
3. Apa perbedaan commit lokal dan commit remote?
4. Mengapa perubahan harus di-commit sebelum di-push?
5. Apa arti `Everything up-to-date`?
6. Apa yang terjadi jika remote memiliki commit baru yang belum dimiliki local?
7. Apa fungsi opsi `-u` pada `git push -u origin feature/profile`?
8. Mengapa force push berisiko dalam kolaborasi tim?

---

## 9. Checklist Penyelesaian

- [ ] Memeriksa konfigurasi remote.
- [ ] Membuat perubahan baru.
- [ ] Melakukan staging.
- [ ] Membuat commit.
- [ ] Menjalankan `git push origin main`.
- [ ] Memverifikasi file pada GitHub.
- [ ] Memverifikasi commit history.
- [ ] Membandingkan hash local dan remote.
- [ ] Melakukan negative test.
- [ ] Mengirim feature branch sebagai challenge.
- [ ] Mengambil screenshot.
- [ ] Menjawab refleksi.

---

## 10. Referensi

- KodeKloud — Pushing to Remote Repositories  
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/681c5152-7160-4d80-9b39-3a6248937daa

- KodeKloud — Practice Lab  
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/6be6dbca-63f7-48e2-96d5-7cd5e8af037c

- Git Documentation — git push  
  https://git-scm.com/docs/git-push

- GitHub Documentation  
  https://docs.github.com/
