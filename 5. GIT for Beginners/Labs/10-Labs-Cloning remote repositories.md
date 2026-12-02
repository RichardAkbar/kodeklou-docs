
# Lab: Cloning Remote Repositories — Clone GitHub Project

> **Level:** Beginner  
> **Durasi:** 45–60 menit  
> **Environment:** Windows PowerShell / Git Bash  
> **Platform:** GitHub  
> **Topic:** Git Clone  
> **Course:** KodeKloud — Git for Beginners

---

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Memahami fungsi `git clone`.
- Mengambil SSH URL repository dari GitHub.
- Melakukan cloning repository remote ke komputer lokal.
- Memahami struktur folder hasil cloning.
- Memeriksa branch dan commit history.
- Memeriksa remote configuration.
- Memahami perbedaan Git Clone dan Git Pull.
- Mengidentifikasi masalah umum ketika cloning.

## 2. Skenario

Kamu baru bergabung sebagai Junior DevOps Engineer dalam sebuah tim.

Tim memiliki repository project yang sudah disimpan di GitHub. Kamu belum memiliki source code tersebut di komputer lokal.

Senior Engineer meminta kamu mengambil seluruh project beserta Git history agar bisa mulai bekerja.

Tugas kamu:

1. Menyiapkan working directory.
2. Mengambil SSH URL repository GitHub.
3. Melakukan cloning.
4. Memeriksa hasil cloning.
5. Memeriksa commit history.
6. Memverifikasi remote repository.

## 3. Prasyarat

Pastikan:

- Git sudah terinstal.
- Memiliki akun GitHub.
- Memiliki akses ke repository yang akan di-clone.
- Memiliki koneksi internet.
- Menggunakan PowerShell atau Git Bash.

Periksa Git:

```bash
git --version
```

Untuk SSH, periksa apakah SSH key sudah tersedia:

```powershell
Get-ChildItem ~/.ssh
```

Jika menggunakan SSH, pastikan public key sudah terdaftar di GitHub.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["GitHub Remote Repository"] --> B["Copy SSH URL"]
    B --> C["Developer Terminal"]
    C --> D["git clone"]
    D --> E["Local Repository Created"]
    E --> F["Inspect Project Files"]
    F --> G["Inspect Git History"]
    G --> H["Verify Remote Configuration"]
```

---

## Task 1 — Prepare Working Directory

**Objective:** Membuat direktori lokal sebagai tempat menyimpan repository hasil cloning.

### Steps

1. Buka Windows PowerShell.

2. Masuk ke folder tempat kamu menyimpan project KodeKloud.

Contoh:

```powershell
cd "$HOME\Downloads\kodekloud"
```

3. Buat folder lab:

```powershell
mkdir git-clone-lab
```

4. Masuk ke folder tersebut:

```powershell
cd git-clone-lab
```

5. Periksa lokasi saat ini:

```powershell
Get-Location
```

6. Periksa isi folder:

```powershell
Get-ChildItem
```

### Verification

Pastikan kamu berada di dalam folder:

```text
git-clone-lab
```

Folder tersebut belum berisi repository hasil cloning.

---

## Task 2 — Obtain Repository URL from GitHub

**Objective:** Mengambil alamat repository yang akan di-clone.

### Steps

1. Buka GitHub:

https://github.com

2. Pilih repository yang ingin kamu gunakan.

Untuk latihan, kamu boleh menggunakan repository portfolio milikmu yang sudah tersedia atau repository publik lainnya.

3. Klik tombol hijau `Code`.

4. Pilih tab `SSH`.

5. Salin SSH URL.

Contoh:

```text
git@github.com:USERNAME/REPOSITORY.git
```

6. Simpan URL tersebut untuk digunakan pada Task 3.

### Verification

Pastikan:

- Repository dapat dibuka.
- Kamu memiliki akses ke repository.
- SSH URL sudah disalin.
- URL menggunakan format SSH.

> [!NOTE]
> Jika SSH belum dikonfigurasi, kamu dapat menggunakan HTTPS URL sebagai alternatif. Namun, praktik utama mengikuti materi KodeKloud yang menggunakan SSH.

---

## Task 3 — Clone Remote Repository

**Objective:** Mengambil salinan repository GitHub ke komputer lokal.

### Steps

1. Pastikan terminal berada di folder `git-clone-lab`.

```powershell
Get-Location
```

2. Jalankan cloning:

```bash
git clone git@github.com:USERNAME/REPOSITORY.git
```

Ganti URL dengan SSH URL repository milikmu.

3. Tunggu sampai proses cloning selesai.

4. Perhatikan output terminal.

### Verification

Git biasanya menampilkan informasi seperti:

```text
Cloning into 'REPOSITORY'...
remote: Enumerating objects: ...
remote: Counting objects: 100% ...
Receiving objects: 100% ...
Resolving deltas: 100% ...
```

Angka dan output dapat berbeda tergantung ukuran repository.

### Expected Result

Git berhasil membuat folder lokal dengan nama repository.

Contoh:

```text
git-clone-lab/
└── kubernetes-production-operations/
    ├── .git/
    ├── README.md
    ├── manifests/
    └── ...
```

Struktur file mengikuti repository yang kamu clone.

---

## Task 4 — Navigate to Cloned Repository

**Objective:** Masuk ke direktori repository hasil cloning.

### Steps

1. Periksa folder:

```powershell
Get-ChildItem
```

2. Masuk ke folder repository:

```powershell
cd REPOSITORY
```

Ganti `REPOSITORY` dengan nama folder hasil cloning.

3. Periksa lokasi:

```powershell
Get-Location
```

4. Periksa isi folder:

```powershell
Get-ChildItem
```

### Verification

Pastikan:

- Kamu sudah berada di folder repository.
- File project terlihat.
- Folder `.git` tersedia.

Untuk memeriksa folder `.git`:

```powershell
Get-ChildItem -Force
```

---

## Task 5 — Verify Cloned Repository

**Objective:** Memastikan hasil cloning merupakan Git repository yang valid.

### Steps

1. Periksa status:

```bash
git status
```

2. Periksa branch lokal:

```bash
git branch
```

3. Periksa remote:

```bash
git remote -v
```

4. Periksa commit terbaru:

```bash
git log -1
```

### Verification

Pastikan:

- `git status` mengenali repository.
- Branch lokal aktif ditandai `*`.
- Remote tersedia.
- Commit history dapat dibaca.

Contoh remote:

```text
origin  git@github.com:USERNAME/REPOSITORY.git (fetch)
origin  git@github.com:USERNAME/REPOSITORY.git (push)
```

---

## Task 6 — Inspect Git Commit History

**Objective:** Memahami riwayat pengembangan project yang sudah di-clone.

### Steps

1. Tampilkan seluruh commit history:

```bash
git log
```

2. Tampilkan versi ringkas:

```bash
git log --oneline
```

3. Tampilkan commit graph:

```bash
git log --oneline --graph --all
```

4. Identifikasi informasi berikut:

- Commit hash.
- Author.
- Date.
- Commit message.

### Verification

Pastikan Git menampilkan riwayat commit repository.

### Expected Understanding

Repository hasil clone memiliki Git history yang tersedia pada remote ketika proses cloning dilakukan.

Developer dapat menggunakan history tersebut untuk memahami perkembangan project.

---

## Task 7 — Understand Remote Tracking Branch

**Objective:** Mengenali hubungan branch lokal dengan remote-tracking branch.

> [!NOTE]
> Ini merupakan tambahan untuk memperdalam pemahaman setelah cloning.

### Steps

1. Periksa branch lokal:

```bash
git branch
```

2. Periksa seluruh branch termasuk remote-tracking branch:

```bash
git branch -a
```

3. Periksa branch beserta upstream:

```bash
git branch -vv
```

4. Periksa referensi remote:

```bash
git remote show origin
```

### Verification

Amati perbedaan:

| Type | Example | Meaning |
|---|---|---|
| Local branch | `main` | Branch lokal |
| Remote-tracking branch | `origin/main` | Referensi lokal terhadap branch remote |
| HEAD | `HEAD -> main` | Posisi branch lokal aktif |

### Expected Understanding

- `main` adalah local branch.
- `origin/main` adalah remote-tracking branch.
- `HEAD` menunjukkan posisi kerja saat ini.
- Remote-tracking branch membantu Git mengetahui kondisi branch remote berdasarkan informasi yang telah diambil.

---

## Task 8 — Negative Test: Clone into an Existing Non-empty Directory

**Objective:** Mengamati bagaimana Git menangani cloning ke direktori tujuan yang sudah berisi file.

### Steps

1. Kembali ke folder lab:

```powershell
cd ..
```

2. Buat folder tujuan:

```powershell
mkdir clone-conflict
```

3. Buat file di dalamnya:

```powershell
Set-Content clone-conflict\test.txt "Existing directory"
```

4. Coba clone ke folder tersebut:

```bash
git clone SSH-URL clone-conflict
```

Ganti `SSH-URL` dengan URL repository yang benar.

### Expected Output

Git akan menolak proses cloning karena direktori tujuan sudah ada dan tidak kosong.

Contoh:

```text
fatal: destination path 'clone-conflict' already exists and is not an empty directory.
```

### Analisis

Mengapa Git menolak?

Karena cloning ke direktori yang sudah berisi file berisiko mencampurkan isi repository dengan file yang sudah tersedia.

### Cleanup

Setelah mengamati error, hapus folder latihan:

```powershell
Remove-Item -Recurse -Force clone-conflict
```

> [!WARNING]
> Pastikan folder tersebut hanya berisi file latihan sebelum menghapusnya.

---

## 9. Additional Challenge — Clone into a Custom Directory

**Objective:** Mencoba menentukan nama folder tujuan secara manual.

### Steps

1. Kembali ke folder `git-clone-lab`.

2. Jalankan:

```bash
git clone SSH-URL custom-project
```

3. Ganti `SSH-URL` dengan URL repository milikmu.

4. Masuk ke folder:

```powershell
cd custom-project
```

5. Periksa repository:

```bash
git status
git remote -v
git log --oneline
```

### Expected Result

Repository berhasil di-clone ke folder:

```text
custom-project/
```

Meskipun nama folder berbeda, remote repository tetap menunjuk ke repository GitHub sumber.

---

## 10. Screenshot Checklist untuk GitHub

Ambil screenshot sebagai bukti praktik:

- [ ] Screenshot 1 — Working directory `git-clone-lab` berhasil dibuat.
- [ ] Screenshot 2 — SSH URL pada menu Code GitHub.
- [ ] Screenshot 3 — Output `git clone` berhasil.
- [ ] Screenshot 4 — Struktur folder hasil cloning.
- [ ] Screenshot 5 — Output `git status`.
- [ ] Screenshot 6 — Output `git remote -v`.
- [ ] Screenshot 7 — Output `git log --oneline`.
- [ ] Screenshot 8 — Output `git branch -a`.
- [ ] Screenshot 9 — Negative test direktori tidak kosong.
- [ ] Screenshot 10 — Additional challenge custom directory.

**Tips screenshot:**

Pastikan terminal menampilkan command dan hasilnya dalam satu frame. Jangan menampilkan credential atau private key.

---

## 11. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `Permission denied (publickey)` | SSH key belum dikonfigurasi | Periksa SSH key dan GitHub |
| `Repository not found` | URL salah atau tidak memiliki akses | Periksa URL dan permission |
| `destination path already exists` | Folder tujuan sudah ada | Gunakan folder kosong atau nama lain |
| `Could not resolve hostname` | Masalah koneksi atau DNS | Periksa koneksi internet |
| `fatal: not a git repository` | Berada di luar repository | Masuk ke folder hasil cloning |
| `git is not recognized` | Git belum tersedia di PATH | Periksa instalasi Git |

---

## 12. Cleanup

Jika lab dan screenshot sudah selesai, kamu dapat menghapus folder latihan.

Windows PowerShell:

```powershell
cd ..
Remove-Item -Recurse -Force .\git-clone-lab
```

> [!WARNING]
> Perintah ini menghapus repository lokal hasil cloning beserta seluruh Git history lokalnya. Repository sumber di GitHub tidak ikut terhapus.

Jika repository digunakan untuk portfolio, kamu boleh mempertahankan folder hasil cloning.

---

## 13. Refleksi

Jawab pertanyaan berikut:

1. Apa fungsi utama `git clone`?
2. Apa perbedaan Git Clone dan Git Init?
3. Mengapa Git Clone membawa commit history?
4. Apa fungsi SSH URL?
5. Mengapa Git membuat folder dengan nama repository?
6. Apa perbedaan `main` dan `origin/main`?
7. Apa perbedaan Git Clone dan Git Pull?
8. Mengapa cloning ke folder non-empty ditolak?

---

## 14. Checklist Penyelesaian

- [ ] Membuat working directory.
- [ ] Mengambil SSH URL GitHub.
- [ ] Melakukan Git Clone.
- [ ] Memeriksa folder hasil cloning.
- [ ] Masuk ke repository.
- [ ] Memeriksa status.
- [ ] Memeriksa remote.
- [ ] Memeriksa commit history.
- [ ] Memeriksa branch lokal dan remote-tracking.
- [ ] Melakukan negative test.
- [ ] Menyelesaikan additional challenge.
- [ ] Mengambil screenshot.
- [ ] Menjawab refleksi.

---

## 15. Referensi

- KodeKloud — Cloning Remote Repositories  
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/ccf54d0a-57ff-4001-a710-d4129f1708c7

- KodeKloud — Practice Lab  
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/98603f2e-51a0-4029-bea4-5f53c7a1cd42

- Git Documentation — git clone  
  https://git-scm.com/docs/git-clone

- GitHub — Connecting to GitHub with SSH  
  https://docs.github.com/en/authentication/connecting-to-github-with-ssh
