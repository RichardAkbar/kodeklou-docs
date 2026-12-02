
# Lab: Git Fetching and Pulling — Remote Repository Synchronization

> **Level:** Beginner  
> **Duration:** 60–90 minutes  
> **Environment:** Windows PowerShell, Git, GitHub  
> **Topic:** Git Fetch, Git Merge, Git Pull

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Memahami bagaimana perubahan remote masuk ke repository lokal.
- Menggunakan `git fetch` untuk mengambil perubahan.
- Memahami remote-tracking branch.
- Memeriksa commit terbaru dari remote.
- Menggabungkan perubahan menggunakan `git merge`.
- Menggunakan `git pull` untuk mengambil dan menggabungkan perubahan.
- Membandingkan workflow Fetch dan Pull.
- Mengidentifikasi masalah saat melakukan sinkronisasi repository.

## 2. Skenario

Kamu bekerja dalam tim DevOps yang memiliki satu repository GitHub.

Ada dua developer:

| Developer | Tugas |
|---|---|
| Developer A | Membuat perubahan dan push ke GitHub |
| Developer B | Mengambil perubahan dari GitHub |

Developer B belum mengetahui bahwa Developer A telah memperbarui repository remote.

Kamu harus membuktikan perbedaan antara:

**Workflow 1:**

```text
git fetch
    |
Inspect Changes
    |
git merge
```

**Workflow 2:**

```text
git pull
    |
Fetch + Merge
```

## 3. Prasyarat

- Git sudah terinstal.
- Memiliki akun GitHub.
- Memiliki repository GitHub yang dapat digunakan untuk praktik.
- Repository sudah di-clone.
- Memiliki akses push ke repository.

> [!IMPORTANT]
> Gunakan repository latihan milik sendiri. Jangan gunakan repository production.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["GitHub Remote Repository"] --> B["Developer A"]
    A --> C["Developer B"]
    B --> D["Create Changes"]
    D --> E["Git Commit"]
    E --> F["Git Push"]
    F --> A
    A --> G["Remote Updated"]
    G --> H["Developer B: git fetch"]
    H --> I["Inspect origin/main"]
    I --> J["git merge origin/main"]
    J --> K["Developer B Updated"]
    G --> L["Alternative: git pull"]
    L --> M["Fetch + Merge"]
```

---

## Task 1 — Prepare Two Working Directories

**Objective:** Membuat dua working directory untuk mensimulasikan dua developer.

### Steps

1. Buka PowerShell.

2. Buat direktori lab:

```powershell
cd "$HOME\Downloads\kodekloud"

mkdir git-fetch-pull-lab

cd git-fetch-pull-lab
```

3. Clone repository GitHub untuk Developer A:

```bash
git clone SSH-URL developer-a
```

Ganti `SSH-URL` dengan URL repository milikmu.

4. Clone repository yang sama untuk Developer B:

```bash
git clone SSH-URL developer-b
```

5. Periksa direktori:

```powershell
Get-ChildItem
```

Expected structure:

```text
git-fetch-pull-lab/
├── developer-a/
└── developer-b/
```

6. Masuk ke direktori Developer A:

```powershell
cd developer-a
```

7. Periksa repository:

```bash
git status
git branch --show-current
git remote -v
```

8. Kembali ke folder lab dan periksa Developer B:

```powershell
cd ..
cd developer-b
```

Jalankan:

```bash
git status
git branch --show-current
git remote -v
```

### Verification

Pastikan:

- Kedua folder merupakan Git repository.
- Keduanya menggunakan remote GitHub yang sama.
- Keduanya berada pada branch utama yang sama.
- Working tree keduanya bersih.

---

## Task 2 — Developer A Creates Changes

**Objective:** Membuat perubahan pada repository Developer A.

### Steps

1. Masuk ke direktori Developer A:

```powershell
cd ..\developer-a
```

2. Pastikan berada di branch utama.

Jika branch utama bernama `main`:

```bash
git switch main
```

Jika branch utama bernama `master`:

```bash
git switch master
```

3. Buat file baru:

```powershell
@"
# Team Update

This update was created by Developer A.

## Changes

- Updated team documentation.
- Added remote synchronization information.
"@ | Set-Content TEAM-UPDATE.md
```

4. Periksa file:

```powershell
Get-Content TEAM-UPDATE.md
```

5. Periksa Git status:

```bash
git status
```

6. Tambahkan file ke staging area:

```bash
git add TEAM-UPDATE.md
```

7. Buat commit:

```bash
git commit -m "Add team update documentation"
```

8. Periksa commit terbaru:

```bash
git log -1 --oneline
```

### Verification

Pastikan:

- File berhasil dibuat.
- File berhasil di-commit.
- Working tree bersih.

---

## Task 3 — Developer A Pushes Changes

**Objective:** Mengirim commit Developer A ke remote repository.

### Steps

Jalankan:

```bash
git push origin main
```

Jika branch utama bernama `master`, gunakan:

```bash
git push origin master
```

Periksa hasil push.

### Expected Output

Contoh:

```text
Enumerating objects: ...
Counting objects: 100% ...
Writing objects: 100% ...
To github.com:USERNAME/REPOSITORY.git
   oldhash..newhash  main -> main
```

Angka dan hash dapat berbeda.

### Verification

1. Buka repository GitHub.
2. Periksa branch utama.
3. Pastikan `TEAM-UPDATE.md` tersedia.

Developer A sekarang sudah mengirim perubahan ke remote.

---

## Task 4 — Developer B Checks Local Repository

**Objective:** Membuktikan bahwa perubahan Developer A belum otomatis tersedia di repository lokal Developer B.

### Steps

1. Buka PowerShell baru atau gunakan terminal yang tersedia.

2. Masuk ke direktori Developer B:

```powershell
cd "$HOME\Downloads\kodekloud\git-fetch-pull-lab\developer-b"
```

3. Periksa status:

```bash
git status
```

4. Periksa apakah file tersedia:

```powershell
Test-Path TEAM-UPDATE.md
```

5. Periksa commit terbaru:

```bash
git log -1 --oneline
```

### Expected Result

Jika Developer B belum mengambil perubahan, hasil pemeriksaan file biasanya:

```text
False
```

Artinya file belum tersedia di working directory Developer B.

### Analysis

Mengapa file belum tersedia?

Karena perubahan yang dikirim Developer A ke GitHub tidak otomatis memperbarui repository lokal Developer B.

---

## Task 5 — Developer B Uses Git Fetch

**Objective:** Mengambil perubahan remote tanpa langsung menggabungkannya ke working branch.

### Steps

1. Pastikan berada di repository Developer B:

```bash
git status
```

2. Jalankan:

```bash
git fetch origin
```

3. Periksa remote-tracking branch:

```bash
git branch -r
```

4. Periksa commit terbaru dari remote:

```bash
git log origin/main --oneline -5
```

Sesuaikan `main` dengan nama branch utama repository.

5. Bandingkan local branch dengan remote-tracking branch:

```bash
git log --oneline main..origin/main
```

### Expected Result

Git akan menampilkan commit yang tersedia di `origin/main` tetapi belum ada di local `main`.

Contoh:

```text
abc1234 Add team update documentation
```

Hash hanya contoh.

### Verification

Pastikan:

- Fetch berhasil.
- Remote-tracking branch diperbarui.
- Commit Developer A terlihat pada `origin/main`.
- File `TEAM-UPDATE.md` belum otomatis muncul di working directory Developer B.

---

## Task 6 — Developer B Merges Fetched Changes

**Objective:** Menggabungkan perubahan remote yang sudah di-fetch ke local branch.

### Steps

1. Pastikan working tree bersih:

```bash
git status
```

2. Pastikan berada pada branch utama:

```bash
git switch main
```

3. Merge perubahan dari remote-tracking branch:

```bash
git merge origin/main
```

4. Periksa file:

```powershell
Get-ChildItem TEAM-UPDATE.md
```

5. Periksa isi file:

```powershell
Get-Content TEAM-UPDATE.md
```

6. Periksa commit history:

```bash
git log --oneline -5
```

### Verification

Pastikan:

- File `TEAM-UPDATE.md` tersedia.
- Isi file sesuai perubahan Developer A.
- Commit Developer A terlihat dalam local history.

---

## Task 7 — Developer A Creates Another Change

**Objective:** Menyiapkan perubahan kedua untuk praktik Git Pull.

### Steps

1. Masuk ke direktori Developer A:

```powershell
cd "$HOME\Downloads\kodekloud\git-fetch-pull-lab\developer-a"
```

2. Buat file kedua:

```powershell
@"
# Monitoring Update

This update was created by Developer A.

## Monitoring Components

- Prometheus
- Grafana
- Node Exporter
"@ | Set-Content MONITORING-UPDATE.md
```

3. Tambahkan file:

```bash
git add MONITORING-UPDATE.md
```

4. Commit perubahan:

```bash
git commit -m "Add monitoring update documentation"
```

5. Push perubahan:

```bash
git push origin main
```

Sesuaikan nama branch jika menggunakan `master`.

### Verification

Periksa GitHub dan pastikan file `MONITORING-UPDATE.md` tersedia pada branch utama.

---

## Task 8 — Developer B Uses Git Pull

**Objective:** Mengambil dan menggabungkan perubahan remote menggunakan satu command.

### Steps

1. Masuk ke direktori Developer B:

```powershell
cd "$HOME\Downloads\kodekloud\git-fetch-pull-lab\developer-b"
```

2. Pastikan berada pada branch utama:

```bash
git switch main
```

3. Periksa status:

```bash
git status
```

4. Jalankan:

```bash
git pull origin main
```

5. Periksa file:

```powershell
Get-ChildItem MONITORING-UPDATE.md
```

6. Periksa isi:

```powershell
Get-Content MONITORING-UPDATE.md
```

7. Periksa history:

```bash
git log --oneline -5
```

### Expected Output

Git dapat menampilkan informasi seperti:

```text
From github.com:USERNAME/REPOSITORY
 * branch            main       -> FETCH_HEAD
Updating oldhash..newhash
Fast-forward
 MONITORING-UPDATE.md | ...
```

Output aktual bergantung pada repository dan jenis merge.

### Verification

Pastikan:

- Pull berhasil.
- File `MONITORING-UPDATE.md` tersedia.
- Commit Developer A sudah masuk ke local branch Developer B.

---

## Task 9 — Compare Fetch and Pull

**Objective:** Memahami perbedaan workflow Fetch dan Pull berdasarkan praktik.

### Comparison

| Activity | Git Fetch | Git Pull |
|---|---|---|
| Download remote changes | Yes | Yes |
| Update remote-tracking branch | Yes | Yes |
| Automatically integrate changes | No | Yes, by default |
| Manual merge required | Yes | No, under normal configuration |
| Inspect before merge | Yes | Not as a separate step |

### Practical Understanding

**Git Fetch:**

```bash
git fetch origin
git log main..origin/main --oneline
git merge origin/main
```

**Git Pull:**

```bash
git pull origin main
```

Keduanya dapat membuat local branch menerima perubahan remote. Perbedaannya terletak pada kontrol dan jumlah langkah.

---

## Task 10 — Negative Test: Local Changes Conflict with Remote Changes

**Objective:** Mengamati apa yang terjadi ketika perubahan lokal dan remote saling bertentangan.

> [!WARNING]
> Task ini membuat perubahan yang sengaja bertentangan. Gunakan hanya repository latihan dan jangan melakukan force push.

### Steps

1. Pada Developer B, buat file:

```powershell
@"
# Environment Configuration

APP_ENV=development
"@ | Set-Content environment.txt
```

2. Commit perubahan:

```bash
git add environment.txt
git commit -m "Add local environment configuration"
```

3. Pada Developer A, buat file dengan nama sama:

```powershell
@"
# Environment Configuration

APP_ENV=production
"@ | Set-Content environment.txt
```

4. Commit dan push dari Developer A:

```bash
git add environment.txt
git commit -m "Add production environment configuration"
git push origin main
```

5. Kembali ke Developer B.

6. Jalankan:

```bash
git pull origin main
```

### Expected Result

Git dapat menolak integrasi karena perubahan lokal dan remote memiliki riwayat yang berbeda dan tidak dapat digabungkan secara otomatis.

Contoh pesan:

```text
CONFLICT (add/add): Merge conflict in environment.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Pesan aktual dapat berbeda.

### Analysis

Dalam kondisi ini:

- Developer B membuat file lokal.
- Developer A juga membuat file dengan nama yang sama.
- Perubahan keduanya berbeda.
- Git tidak dapat menentukan isi mana yang harus dipertahankan secara otomatis.

### Resolve Conflict

1. Periksa status:

```bash
git status
```

2. Buka file `environment.txt`.

3. Jika file berisi conflict markers, bentuknya dapat seperti:

```text
<<<<<<< HEAD
APP_ENV=development
=======
APP_ENV=production
>>>>>>> ...
```

4. Tentukan isi akhir yang benar berdasarkan kebutuhan project.

Contoh untuk latihan:

```text
# Environment Configuration

APP_ENV=production
```

5. Simpan file.

6. Tandai conflict sudah diselesaikan:

```bash
git add environment.txt
```

7. Selesaikan merge:

```bash
git commit -m "Resolve environment configuration conflict"
```

8. Periksa status:

```bash
git status
```

> [!NOTE]
> Jika proses pull menggunakan rebase atau merge conflict terjadi pada tahap berbeda, prosedur penyelesaiannya dapat berbeda. Pada lab ini, kita menggunakan workflow merge.

---

## Screenshot Checklist

- [ ] Screenshot 1 — Dua folder developer berhasil dibuat.
- [ ] Screenshot 2 — Developer A membuat commit.
- [ ] Screenshot 3 — Developer A berhasil push.
- [ ] Screenshot 4 — Developer B belum memiliki file baru.
- [ ] Screenshot 5 — Developer B menjalankan git fetch.
- [ ] Screenshot 6 — Commit terlihat pada origin/main.
- [ ] Screenshot 7 — Developer B melakukan git merge.
- [ ] Screenshot 8 — File hasil merge tersedia.
- [ ] Screenshot 9 — Developer A melakukan push perubahan kedua.
- [ ] Screenshot 10 — Developer B melakukan git pull.
- [ ] Screenshot 11 — File perubahan kedua tersedia.
- [ ] Screenshot 12 — Negative test conflict.
- [ ] Screenshot 13 — Conflict berhasil diselesaikan.

---

## Cleanup

Pastikan seluruh proses merge sudah selesai dan repository dalam kondisi bersih.

Periksa kedua repository:

```bash
git status
```

Jika tidak lagi membutuhkan lab, kembali ke direktori induk:

```powershell
cd "$HOME\Downloads\kodekloud"
```

Hapus folder latihan:

```powershell
Remove-Item -Recurse -Force .\git-fetch-pull-lab
```

> [!WARNING]
> Perintah ini menghapus kedua working directory lokal. Repository GitHub tidak ikut terhapus.

---

## Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| File tidak muncul setelah fetch | Fetch tidak melakukan merge | Merge remote-tracking branch |
| `git pull` rejected | Local dan remote memiliki perubahan yang belum terintegrasi | Periksa status dan integrasikan perubahan |
| `CONFLICT` | Perubahan lokal dan remote bertentangan | Selesaikan conflict |
| `origin/main` tidak ditemukan | Branch menggunakan nama berbeda | Periksa `git branch -r` |
| Push rejected | Remote lebih maju daripada local | Fetch dan integrasikan perubahan |
| Working tree not clean | Ada perubahan lokal | Commit atau simpan perubahan dengan aman |

## Refleksi

1. Mengapa perubahan Developer A tidak otomatis masuk ke Developer B?
2. Apa yang berubah setelah menjalankan `git fetch`?
3. Apakah Git Fetch mengubah working directory?
4. Apa fungsi `origin/main`?
5. Mengapa diperlukan Git Merge setelah Fetch?
6. Apa yang dilakukan Git Pull?
7. Dalam kondisi apa kamu lebih memilih Git Fetch?
8. Apa yang menyebabkan merge conflict?

## Checklist Penyelesaian

- [ ] Membuat dua working directory.
- [ ] Developer A membuat perubahan.
- [ ] Developer A melakukan push.
- [ ] Developer B memeriksa kondisi lokal.
- [ ] Developer B menjalankan fetch.
- [ ] Memeriksa remote-tracking branch.
- [ ] Melakukan merge secara manual.
- [ ] Developer A mengirim perubahan kedua.
- [ ] Developer B menggunakan pull.
- [ ] Membandingkan Fetch dan Pull.
- [ ] Melakukan negative test.
- [ ] Menyelesaikan merge conflict.
- [ ] Mengambil screenshot.
- [ ] Menjawab refleksi.

## Referensi

- KodeKloud — Fetching and Pulling:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/7b4998ea-792b-4faf-9aad-78b5ba937af3

- KodeKloud — Practice Lab:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/f4f5af52-339c-449f-a291-663bcc7bbca9
