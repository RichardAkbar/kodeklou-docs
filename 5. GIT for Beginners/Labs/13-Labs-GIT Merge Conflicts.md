
# Lab: Git Merge Conflicts — Conflict Resolution Simulation

> **Level:** Beginner  
> **Duration:** 60–90 menit  
> **Environment:** Windows PowerShell, Git  
> **Topic:** Git Branching, Git Merge, Merge Conflict Resolution

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Memahami penyebab merge conflict.
- Membuat dua branch dengan perubahan yang bertentangan.
- Menghasilkan merge conflict secara sengaja.
- Mengenali conflict markers.
- Memeriksa perubahan dari kedua branch.
- Menyelesaikan konflik secara manual.
- Melakukan staging dan menyelesaikan merge.
- Memverifikasi hasil akhir melalui Git history.

## 2. Skenario

Kamu bekerja sebagai developer dalam sebuah tim.

Ada dua developer:

| Developer | Tugas |
|---|---|
| Sarah | Mengembangkan Story 4 versi pertama |
| Max | Mengembangkan Story 4 versi kedua |

Keduanya bekerja pada file yang sama, tetapi tidak berkoordinasi.

Sarah menyelesaikan pekerjaannya terlebih dahulu dan melakukan merge ke branch `main`.

Ketika Max mencoba melakukan merge, Git menemukan perubahan yang bertentangan.

Git tidak bisa menentukan versi mana yang benar sehingga menghasilkan merge conflict.

Tugas kamu adalah menyelesaikan konflik tersebut dengan menggabungkan perubahan yang diperlukan dari Sarah dan Max.

## 3. Prasyarat

- Git sudah terinstal.
- Windows PowerShell tersedia.
- Memahami `git init`.
- Memahami `git branch`.
- Memahami `git switch`.
- Memahami `git merge`.
- Memahami `git add` dan `git commit`.

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Initialize Repository"] --> B["Create Story 4 File"]
    B --> C["Create Sarah Branch"]
    B --> D["Create Max Branch"]
    C --> E["Sarah Edits File"]
    D --> F["Max Edits Same File"]
    E --> G["Sarah Commit"]
    F --> H["Max Commit"]
    G --> I["Merge Sarah into Main"]
    I --> J["Merge Max into Main"]
    J --> K["Merge Conflict"]
    K --> L["Inspect Conflict Markers"]
    L --> M["Resolve Manually"]
    M --> N["Git Add"]
    N --> O["Complete Merge"]
    O --> P["Verify Final Result"]
```

---

## Task 1 — Initialize Git Repository

**Objective:** Membuat repository latihan untuk simulasi Sarah dan Max.

### Steps

1. Buka Windows PowerShell.

2. Buat direktori lab:

```powershell
cd "$HOME\Downloads\kodekloud"

mkdir git-merge-conflict-lab

cd git-merge-conflict-lab
```

3. Inisialisasi repository:

```bash
git init
```

4. Periksa branch aktif:

```bash
git branch --show-current
```

5. Jika branch utama belum bernama `main`, ubah:

```bash
git branch -M main
```

6. Periksa status:

```bash
git status
```

### Expected Result

```text
On branch main

No commits yet

nothing to commit
```

Output dapat berbeda sesuai versi Git.

---

## Task 2 — Create Initial Story File

**Objective:** Membuat file awal yang akan dikerjakan oleh Sarah dan Max.

### Steps

1. Buat file `fourth-story.txt`:

```powershell
@"
# Story 4

The team is preparing a new deployment workflow.

The application must be tested before deployment.
"@ | Set-Content fourth-story.txt
```

2. Periksa isi file:

```powershell
Get-Content fourth-story.txt
```

3. Tambahkan file ke staging area:

```bash
git add fourth-story.txt
```

4. Buat commit:

```bash
git commit -m "Add initial fourth story"
```

5. Periksa commit:

```bash
git log --oneline
```

### Verification

Pastikan file sudah tersimpan dalam Git history.

---

## Task 3 — Create Sarah and Max Branches

**Objective:** Membuat dua branch untuk mensimulasikan pekerjaan dua developer.

### Steps

1. Buat branch Sarah:

```bash
git branch sarah
```

2. Buat branch Max:

```bash
git branch max
```

3. Periksa seluruh branch:

```bash
git branch
```

### Expected Result

```text
* main
  max
  sarah
```

Urutan dapat berbeda.

### Understanding

Sekarang tersedia tiga branch:

| Branch | Fungsi |
|---|---|
| `main` | Branch utama |
| `sarah` | Branch pekerjaan Sarah |
| `max` | Branch pekerjaan Max |

Keduanya dimulai dari commit awal yang sama.

---

## Task 4 — Sarah Modifies the File

**Objective:** Sarah membuat perubahan pada file `fourth-story.txt`.

### Steps

1. Pindah ke branch Sarah:

```bash
git switch sarah
```

2. Ubah isi file:

```powershell
@"
# Story 4

This is Sarah's version of the fourth story.

Sarah completed the deployment documentation.

The application must be tested before deployment.
"@ | Set-Content fourth-story.txt
```

3. Periksa isi file:

```powershell
Get-Content fourth-story.txt
```

4. Periksa perubahan:

```bash
git diff
```

5. Commit perubahan Sarah:

```bash
git add fourth-story.txt
git commit -m "Update fourth story by Sarah"
```

6. Periksa commit:

```bash
git log --oneline
```

### Verification

Pastikan commit Sarah berhasil dibuat pada branch `sarah`.

---

## Task 5 — Max Modifies the Same File

**Objective:** Max membuat perubahan berbeda pada file yang sama.

### Steps

1. Pindah ke branch Max:

```bash
git switch max
```

2. Periksa isi file:

```powershell
Get-Content fourth-story.txt
```

Perhatikan bahwa branch Max masih memiliki isi awal.

3. Ubah file:

```powershell
@"
# Story 4

This is Max's version of the fourth story.

Max completed the application testing documentation.

The application must be tested before deployment.
"@ | Set-Content fourth-story.txt
```

4. Periksa perubahan:

```bash
git diff
```

5. Commit perubahan Max:

```bash
git add fourth-story.txt
git commit -m "Update fourth story by Max"
```

6. Periksa commit:

```bash
git log --oneline
```

### Verification

Pastikan:

- Sarah memiliki commit sendiri.
- Max memiliki commit sendiri.
- Kedua branch memiliki perubahan berbeda pada bagian yang sama.

---

## Task 6 — Merge Sarah into Main

**Objective:** Menggabungkan perubahan Sarah terlebih dahulu ke branch utama.

### Steps

1. Pindah ke branch utama:

```bash
git switch main
```

2. Merge branch Sarah:

```bash
git merge sarah
```

3. Periksa isi file:

```powershell
Get-Content fourth-story.txt
```

4. Periksa Git history:

```bash
git log --oneline --graph --all
```

### Expected Result

Merge Sarah berhasil tanpa konflik.

Branch `main` sekarang berisi perubahan Sarah.

---

## Task 7 — Trigger Merge Conflict with Max

**Objective:** Menghasilkan merge conflict dengan mencoba menggabungkan perubahan Max.

### Steps

1. Pastikan berada di branch utama:

```bash
git branch --show-current
```

2. Jalankan merge:

```bash
git merge max
```

### Expected Result

Git mendeteksi konflik pada file `fourth-story.txt`.

Contoh:

```text
Auto-merging fourth-story.txt
CONFLICT (content): Merge conflict in fourth-story.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Pesan aktual dapat berbeda.

3. Periksa status:

```bash
git status
```

### Verification

Pastikan Git menunjukkan bahwa `fourth-story.txt` mengalami konflik atau berada dalam kondisi unmerged.

---

## Task 8 — Inspect Conflict Markers

**Objective:** Memeriksa perubahan Sarah dan Max yang bertentangan.

### Steps

1. Buka file:

```powershell
Get-Content fourth-story.txt
```

2. Perhatikan conflict markers.

Contoh:

```text
# Story 4

<<<<<<< HEAD
This is Sarah's version of the fourth story.

Sarah completed the deployment documentation.
=======
This is Max's version of the fourth story.

Max completed the application testing documentation.
>>>>>>> max

The application must be tested before deployment.
```

### Understanding Conflict Markers

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Awal perubahan dari current branch |
| `=======` | Pemisah kedua versi |
| `>>>>>>> max` | Akhir perubahan dari branch Max |

Dalam kasus ini:

- `HEAD` menunjukkan versi Sarah yang sudah berada di `main`.
- `max` menunjukkan perubahan yang sedang dicoba untuk digabungkan.

### Verification

Pastikan kamu dapat membedakan kedua versi tersebut sebelum melakukan perubahan.

---

## Task 9 — Resolve Merge Conflict Manually

**Objective:** Menggabungkan informasi penting dari Sarah dan Max.

### Steps

1. Buka file `fourth-story.txt` menggunakan VS Code atau editor teks.

Jika menggunakan VS Code:

```powershell
code fourth-story.txt
```

2. Periksa bagian yang bertentangan.

3. Tentukan isi akhir yang ingin dipertahankan.

Untuk skenario ini, kita ingin mempertahankan kedua kontribusi.

4. Ganti seluruh isi file menjadi:

```text
# Story 4

This is the combined version of the fourth story.

Sarah completed the deployment documentation.

Max completed the application testing documentation.

The application must be tested before deployment.
```

5. Simpan file.

6. Periksa kembali:

```powershell
Get-Content fourth-story.txt
```

7. Pastikan tidak ada conflict markers:

```powershell
Select-String -Path fourth-story.txt -Pattern '<<<<<<<|=======|>>>>>>>'
```

### Expected Result

Jika tidak ada conflict markers, PowerShell tidak menampilkan hasil pencarian.

> [!IMPORTANT]
> Menghapus conflict markers saja tidak cukup. Pastikan isi akhir tetap mempertahankan perubahan yang memang dibutuhkan.

---

## Task 10 — Stage and Complete the Merge

**Objective:** Memberi tahu Git bahwa konflik telah diselesaikan dan menyelesaikan proses merge.

### Steps

1. Periksa status:

```bash
git status
```

2. Tambahkan file yang sudah diselesaikan:

```bash
git add fourth-story.txt
```

3. Periksa kembali:

```bash
git status
```

4. Selesaikan merge:

```bash
git commit -m "Resolve merge conflict between Sarah and Max"
```

5. Periksa commit history:

```bash
git log --oneline --graph --all
```

### Verification

Pastikan:

- Commit merge berhasil dibuat.
- Tidak ada file yang masih unmerged.
- Branch utama sudah berisi hasil gabungan.

---

## Task 11 — Verify Final Result

**Objective:** Memastikan hasil akhir sudah benar.

### Steps

1. Periksa isi file:

```powershell
Get-Content fourth-story.txt
```

2. Periksa status repository:

```bash
git status
```

3. Periksa graph:

```bash
git log --oneline --graph --all
```

4. Periksa branch:

```bash
git branch
```

### Expected Result

Isi akhir harus mempertahankan kontribusi Sarah dan Max.

Working tree seharusnya bersih.

Contoh:

```text
On branch main
nothing to commit, working tree clean
```

---

## Task 12 — Negative Test: Abort a Merge

**Objective:** Memahami cara membatalkan merge yang sedang mengalami konflik.

> [!NOTE]
> Task ini dilakukan setelah Task 11 berhasil. Kita akan membuat konflik baru agar hasil merge yang sudah selesai tetap aman.

### Steps

1. Buat branch tambahan:

```bash
git switch -c conflict-abort-test
```

2. Ubah file:

```powershell
@"
# Story 4

This is the temporary branch version.
"@ | Set-Content fourth-story.txt
```

3. Commit:

```bash
git add fourth-story.txt
git commit -m "Add temporary conflict test change"
```

4. Kembali ke main:

```bash
git switch main
```

5. Ubah file yang sama:

```powershell
@"
# Story 4

This is the main branch version.
"@ | Set-Content fourth-story.txt
```

6. Commit:

```bash
git add fourth-story.txt
git commit -m "Add main conflict test change"
```

7. Coba merge branch tambahan:

```bash
git merge conflict-abort-test
```

8. Jika terjadi konflik, batalkan merge:

```bash
git merge --abort
```

9. Periksa status:

```bash
git status
```

10. Periksa isi file:

```powershell
Get-Content fourth-story.txt
```

### Expected Understanding

`git merge --abort` membatalkan proses merge yang sedang berlangsung dan mengembalikan working tree ke kondisi sebelum merge dimulai, selama Git dapat melakukannya dengan aman.

Pastikan perubahan commit yang sudah ada tidak hilang.

---

## Screenshot Checklist

- [ ] Screenshot 1 — Repository berhasil diinisialisasi.
- [ ] Screenshot 2 — Branch Sarah dan Max tersedia.
- [ ] Screenshot 3 — Sarah membuat commit.
- [ ] Screenshot 4 — Max membuat commit.
- [ ] Screenshot 5 — Sarah berhasil di-merge ke main.
- [ ] Screenshot 6 — Merge conflict muncul.
- [ ] Screenshot 7 — Conflict markers terlihat.
- [ ] Screenshot 8 — File hasil resolusi.
- [ ] Screenshot 9 — `git add` dan merge commit berhasil.
- [ ] Screenshot 10 — Git history graph.
- [ ] Screenshot 11 — Negative test `git merge --abort`.

Pastikan screenshot menampilkan command dan output yang relevan. Jangan memotong bagian conflict markers ketika mengambil bukti konflik.

---

## Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Merge tidak menghasilkan konflik | Perubahan tidak saling bertentangan | Periksa apakah kedua branch mengubah bagian yang sama |
| File tidak memiliki conflict markers | Konflik belum terjadi atau menggunakan metode merge berbeda | Periksa `git status` |
| `git commit` tidak bisa menyelesaikan merge | Masih ada file unmerged | Periksa dan selesaikan semua konflik |
| Conflict markers masih terlihat | File belum dibersihkan | Edit file dan hapus semua marker |
| Merge abort gagal | Kondisi working tree berubah atau ada perubahan yang tidak aman untuk dibuang | Periksa status dan simpan perubahan terlebih dahulu |
| Hasil akhir kehilangan perubahan | Salah memilih bagian saat resolusi | Bandingkan kembali kontribusi kedua branch |

## Cleanup

Setelah semua task selesai, periksa:

```bash
git status
```

Jika ingin menghapus branch latihan:

```bash
git branch -d sarah
git branch -d max
git branch -d conflict-abort-test
```

Kembali ke folder induk:

```powershell
cd ..
```

Jika ingin menghapus seluruh repository latihan:

```powershell
Remove-Item -Recurse -Force .\git-merge-conflict-lab
```

> [!WARNING]
> Perintah penghapusan folder menghapus seluruh repository dan commit history lokal dalam folder latihan.

## Refleksi

1. Mengapa Git tidak dapat menggabungkan perubahan Sarah dan Max secara otomatis?
2. Apa fungsi conflict markers?
3. Mengapa `HEAD` menunjukkan versi Sarah dalam skenario ini?
4. Apa yang terjadi setelah menjalankan `git add` pada file yang konflik?
5. Mengapa kita harus memeriksa isi akhir sebelum menyelesaikan merge?
6. Apa fungsi `git merge --abort`?
7. Bagaimana cara menghindari merge conflict dalam kerja tim?

## Checklist Penyelesaian

- [ ] Repository berhasil dibuat.
- [ ] File awal berhasil dibuat.
- [ ] Branch Sarah dan Max berhasil dibuat.
- [ ] Sarah membuat perubahan dan commit.
- [ ] Max membuat perubahan dan commit.
- [ ] Sarah berhasil di-merge ke main.
- [ ] Merge conflict berhasil dihasilkan.
- [ ] Conflict markers berhasil diidentifikasi.
- [ ] Konflik berhasil diselesaikan.
- [ ] File berhasil di-stage.
- [ ] Merge berhasil diselesaikan.
- [ ] Hasil akhir berhasil diverifikasi.
- [ ] Negative test berhasil dilakukan.
- [ ] Screenshot dikumpulkan.
- [ ] Refleksi diselesaikan.

## Referensi

- KodeKloud — Git Merge Conflicts:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/434d73dd-06d1-4aed-a34b-71f6fb9d6d8f

- KodeKloud — Practice Lab:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/b3cbb4c5-fcf2-4684-ab67-e420c906bf00
