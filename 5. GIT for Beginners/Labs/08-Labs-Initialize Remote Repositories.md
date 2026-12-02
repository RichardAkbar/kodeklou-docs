
# Lab: Initialize Remote Repositories — Connect Local Git to GitHub

> **Level:** Beginner  
> **Durasi:** 45–60 menit  
> **Environment:** Windows PowerShell / Git Bash  
> **Platform:** GitHub  
> **Topic:** Initialize Remote Repositories  
> **Course:** KodeKloud — Git for Beginners

---

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Memahami hubungan Local Repository dan Remote Repository.
- Membuat repository baru di GitHub.
- Memahami fungsi Remote URL dan alias `origin`.
- Menghubungkan Local Repository dengan GitHub.
- Menggunakan `git remote add`.
- Memverifikasi remote menggunakan `git remote` dan `git remote -v`.
- Mengidentifikasi kesalahan konfigurasi remote.

## 2. Skenario

Kamu bekerja sebagai Junior DevOps Engineer.

Kamu memiliki sebuah project aplikasi yang sudah disimpan di komputer lokal. Tim meminta agar project tersebut juga tersedia di GitHub sehingga nantinya developer lain dapat mengaksesnya.

Tugas kamu adalah:

1. Membuat Local Repository.
2. Membuat initial commit.
3. Membuat repository kosong di GitHub.
4. Mengambil HTTPS Remote URL.
5. Menghubungkan Local Repository dengan GitHub menggunakan alias `origin`.
6. Memverifikasi konfigurasi remote.

**Target akhir:**

Local Repository berhasil memiliki konfigurasi remote yang menunjuk ke repository GitHub milikmu.

## 3. Prasyarat

Pastikan tersedia:

- Git sudah terinstal.
- GitHub account.
- Internet connection.
- Windows PowerShell atau Git Bash.

Periksa instalasi Git:

```bash
git --version
```

Periksa identitas Git:

```bash
git config --global user.name
git config --global user.email
```

Jika belum dikonfigurasi:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## 4. Arsitektur Lab

```mermaid
flowchart LR
    A["Developer Computer"] --> B["Local Repository"]
    B --> C["Git Remote Configuration"]
    C --> D["origin"]
    D --> E["GitHub Remote Repository"]
```

**Target konfigurasi:**

| Component | Value |
|---|---|
| Local folder | `remote-repository-lab` |
| Local branch | `main` |
| Remote platform | GitHub |
| Remote alias | `origin` |
| Remote URL | HTTPS GitHub URL |
| Verification | `git remote -v` |

---

## Task 1 — Create Local Git Repository

**Objective:** Membuat repository lokal untuk project yang akan dihubungkan ke GitHub.

### Steps

1. Buka Windows PowerShell atau Git Bash.

2. Buat folder project:

```bash
mkdir remote-repository-lab
```

3. Masuk ke folder:

```bash
cd remote-repository-lab
```

4. Inisialisasi repository:

```bash
git init -b main
```

Jika Git tidak mendukung opsi `-b`:

```bash
git init
git branch -M main
```

5. Periksa status repository:

```bash
git status
```

6. Periksa branch:

```bash
git branch
```

### Verification

Expected output branch:

```text
* main
```

Expected status:

```text
On branch main

No commits yet

nothing to commit
```

### Hint

<details>
<summary>Hint / Solution</summary>

Pastikan kamu berada di dalam folder `remote-repository-lab`.

Gunakan:

```bash
pwd
git status
git branch
```

`git init` membuat repository Git lokal, sedangkan `git branch` membantu memastikan branch aktif.

</details>

---

## Task 2 — Create Project File and Initial Commit

**Objective:** Menyiapkan project lokal yang nantinya akan dihubungkan dengan GitHub.

### Steps

1. Buat file README:

Windows PowerShell:

```powershell
Set-Content README.md "# Remote Repository Lab"
```

Git Bash:

```bash
echo "# Remote Repository Lab" > README.md
```

2. Periksa file:

```bash
git status
```

3. Stage file:

```bash
git add README.md
```

4. Buat initial commit:

```bash
git commit -m "Initial project setup"
```

5. Periksa commit:

```bash
git log --oneline
```

6. Periksa status:

```bash
git status
```

### Verification

Expected commit:

```text
a1b2c3d Initial project setup
```

Hash akan berbeda pada repository kamu.

Expected status:

```text
nothing to commit, working tree clean
```

### Hint

<details>
<summary>Hint / Solution</summary>

Pastikan file sudah masuk staging area sebelum membuat commit.

Urutannya:

```bash
git add README.md
git commit -m "Initial project setup"
```

</details>

---

## Task 3 — Create Remote Repository on GitHub

**Objective:** Membuat repository remote sebagai tempat penyimpanan project.

### Steps

1. Buka:

https://github.com

2. Login ke GitHub account.

3. Klik tombol **New repository**.

4. Isi informasi berikut:

| Field | Value |
|---|---|
| Repository name | `remote-repository-lab` |
| Description | Git Remote Repository Practice |
| Visibility | Public |
| Add README | Jangan dicentang |
| Add .gitignore | None |
| Choose a license | None |

5. Klik **Create repository**.

6. Setelah repository berhasil dibuat, GitHub akan menampilkan halaman repository.

7. Pilih opsi HTTPS dan salin URL repository.

Contoh URL:

```text
https://github.com/USERNAME/remote-repository-lab.git
```

Ganti `USERNAME` dengan username GitHub milikmu.

### Verification

Pastikan:

- Repository berhasil dibuat.
- Nama repository adalah `remote-repository-lab`.
- Repository masih kosong.
- Kamu sudah mendapatkan HTTPS Remote URL.

### Hint

<details>
<summary>Hint / Solution</summary>

Repository dibuat kosong karena source code sudah tersedia di local repository.

Kita tidak perlu membuat README dari GitHub karena file README sudah dibuat dan di-commit secara lokal.

Jangan menggunakan SSH URL untuk latihan ini. Pilih HTTPS agar sesuai dengan materi.

</details>

---

## Task 4 — Add Remote Repository

**Objective:** Menghubungkan Local Repository dengan Remote Repository menggunakan alias `origin`.

### Steps

1. Kembali ke terminal.

2. Pastikan berada di folder project:

```bash
pwd
```

3. Periksa repository lokal:

```bash
git status
```

4. Tambahkan remote repository:

```bash
git remote add origin https://github.com/USERNAME/remote-repository-lab.git
```

Ganti URL dengan URL GitHub milikmu.

Contoh:

```bash
git remote add origin https://github.com/RichardAkbar/remote-repository-lab.git
```

5. Periksa daftar remote:

```bash
git remote
```

### Verification

Expected output:

```text
origin
```

### Analisis

Perhatikan command:

```bash
git remote add origin <REMOTE-URL>
```

| Component | Fungsi |
|---|---|
| `git remote` | Mengelola konfigurasi remote |
| `add` | Menambahkan remote baru |
| `origin` | Alias remote |
| Remote URL | Alamat repository GitHub |

### Hint

<details>
<summary>Hint / Solution</summary>

Pastikan URL yang digunakan merupakan URL HTTPS repository milikmu.

Jika muncul:

```text
error: remote origin already exists.
```

Artinya alias `origin` sudah terdaftar. Periksa terlebih dahulu menggunakan:

```bash
git remote -v
```

Jangan langsung menghapus konfigurasi remote sebelum memeriksa URL-nya.

</details>

---

## Task 5 — Verify Remote Connection Configuration

**Objective:** Memverifikasi bahwa remote repository sudah terdaftar dengan benar.

### Steps

1. Jalankan:

```bash
git remote -v
```

2. Perhatikan informasi yang ditampilkan.

3. Identifikasi URL untuk fetch dan push.

### Verification

Expected output:

```text
origin  https://github.com/USERNAME/remote-repository-lab.git (fetch)
origin  https://github.com/USERNAME/remote-repository-lab.git (push)
```

### Analisis

| Output | Meaning |
|---|---|
| `origin` | Alias remote |
| HTTPS URL | Lokasi repository GitHub |
| `fetch` | URL untuk mengambil data dari remote |
| `push` | URL untuk mengirim data ke remote |

**Penting:** `git remote -v` memverifikasi konfigurasi URL remote yang tersimpan di lokal. Command ini sendiri belum membuktikan bahwa autentikasi atau akses jaringan ke GitHub berhasil.

### Hint

<details>
<summary>Hint / Solution</summary>

Jika output menampilkan URL yang benar sebanyak dua baris, konfigurasi fetch dan push sudah terdaftar.

Jika URL salah, periksa kembali URL repository GitHub.

</details>

---

## Task 6 — Negative Test: Add the Same Remote Twice

**Objective:** Memahami bagaimana Git menangani alias remote yang sudah digunakan.

### Steps

1. Pastikan remote `origin` sudah tersedia:

```bash
git remote -v
```

2. Coba tambahkan remote dengan alias yang sama:

```bash
git remote add origin https://github.com/example/another-project.git
```

3. Amati error yang ditampilkan.

### Expected Output

```text
error: remote origin already exists.
```

### Analisis

Mengapa Git menolak command tersebut?

Karena nama remote `origin` sudah digunakan pada repository lokal.

Satu nama alias tidak dapat didaftarkan dua kali dalam konfigurasi remote yang sama.

### Verification

Periksa konfigurasi:

```bash
git remote -v
```

Pastikan URL remote yang sebelumnya benar tidak berubah.

<details>
<summary>Hint / Solution</summary>

Git menggunakan nama remote sebagai identifier.

Jika ingin menambahkan repository remote lain, gunakan alias berbeda, misalnya:

```bash
git remote add backup https://github.com/example/another-project.git
```

Perintah ini merupakan tambahan untuk memahami pengelolaan remote.

</details>

---

## Task 7 — Verify GitHub Repository Access

**Objective:** Menguji apakah Git dapat membaca remote repository melalui URL yang sudah dikonfigurasi.

> [!NOTE]
> Task ini merupakan tambahan di luar inti lesson. `git remote -v` hanya memeriksa konfigurasi, sedangkan task ini menguji akses ke remote.

### Steps

1. Jalankan:

```bash
git ls-remote origin
```

2. Amati hasilnya.

### Expected Behavior

Karena repository GitHub masih kosong, command dapat berhasil tanpa menampilkan daftar commit atau reference.

Jika repository tidak kosong, Git dapat menampilkan informasi reference dan commit.

Jika diminta autentikasi, ikuti mekanisme login GitHub yang disediakan Git Credential Manager atau browser.

### Troubleshooting

Jika muncul:

```text
Repository not found
```

Periksa:

- URL remote.
- Nama repository.
- Username pemilik repository.
- Permission akses repository.

Jangan menaruh password atau Personal Access Token langsung di URL maupun command terminal.

<details>
<summary>Hint / Solution</summary>

Periksa URL:

```bash
git remote -v
```

Kemudian coba kembali:

```bash
git ls-remote origin
```

Jika repository private, pastikan akun yang digunakan memiliki akses dan autentikasi berhasil.

</details>

---

## 5. Screenshot Checklist untuk GitHub

Ambil screenshot terminal dan GitHub sebagai bukti pengerjaan.

- [ ] Screenshot 1 — Local repository berhasil dibuat dengan branch `main`.
- [ ] Screenshot 2 — File README berhasil dibuat dan initial commit berhasil.
- [ ] Screenshot 3 — Repository kosong berhasil dibuat di GitHub.
- [ ] Screenshot 4 — HTTPS Remote URL pada halaman GitHub.
- [ ] Screenshot 5 — Command `git remote add origin` berhasil.
- [ ] Screenshot 6 — Output `git remote -v` menampilkan fetch dan push.
- [ ] Screenshot 7 — Negative test `remote origin already exists`.
- [ ] Screenshot 8 — Hasil `git ls-remote origin`.

**Panduan screenshot:**

- Untuk screenshot terminal, tampilkan command dan output dalam satu frame.
- Untuk screenshot GitHub, tampilkan nama repository dan URL HTTPS.
- Jangan tampilkan credential, token, atau informasi rahasia.

---

## 6. Cleanup

Jika lab sudah selesai dan screenshot sudah disimpan, kamu dapat menghapus repository lokal jika tidak ingin mempertahankannya.

Windows PowerShell:

```powershell
cd ..
Remove-Item -Recurse -Force .\remote-repository-lab
```

Repository GitHub tidak ikut terhapus ketika folder lokal dihapus.

> [!WARNING]
> Pastikan tidak ada file atau dokumentasi penting yang belum disimpan sebelum menghapus folder lokal.

---

## 7. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `not a git repository` | Berada di luar folder Git | Masuk ke folder project |
| `remote origin already exists` | Alias origin sudah terdaftar | Periksa `git remote -v` |
| URL tidak sesuai | Salah menyalin HTTPS URL | Periksa URL di GitHub |
| `Repository not found` | URL salah atau akses tidak tersedia | Periksa URL dan permission |
| Authentication failed | Autentikasi GitHub gagal | Gunakan Git Credential Manager |
| `No such remote` | Alias remote belum dibuat | Jalankan `git remote add` |

---

## 8. Refleksi

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa perbedaan Local Repository dan Remote Repository?
2. Mengapa kita membutuhkan Remote Repository?
3. Apa fungsi Connection String?
4. Mengapa alias `origin` sering digunakan?
5. Apa fungsi `git remote add origin`?
6. Apa perbedaan output `git remote` dan `git remote -v`?
7. Apakah `git remote -v` membuktikan bahwa autentikasi ke GitHub sudah berhasil? Jelaskan.
8. Mengapa Git menolak penambahan remote dengan nama `origin` yang sama?

---

## 9. Checklist Penyelesaian

- [ ] Membuat Local Repository.
- [ ] Membuat README.md.
- [ ] Membuat initial commit.
- [ ] Membuat Remote Repository di GitHub.
- [ ] Mengambil HTTPS Remote URL.
- [ ] Menambahkan remote dengan alias `origin`.
- [ ] Memverifikasi menggunakan `git remote`.
- [ ] Memverifikasi menggunakan `git remote -v`.
- [ ] Melakukan negative test.
- [ ] Menguji akses remote dengan `git ls-remote`.
- [ ] Mengambil screenshot dokumentasi.
- [ ] Menjawab refleksi.

## 10. Referensi

- KodeKloud — Initialize Remote Repositories  
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/7bca094f-7ebc-42f7-9606-40636f6cc313

- Git Documentation — git remote  
  https://git-scm.com/docs/git-remote

- GitHub Documentation  
  https://docs.github.com/
