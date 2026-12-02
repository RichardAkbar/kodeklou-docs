
# Lab: Git Branches — Feature Development Workflow

> **Level:** Beginner  
> **Durasi:** 45–60 menit  
> **Environment:** Windows PowerShell / Git Bash  
> **Topik:** Git Branches  
> **Course:** KodeKloud — Git for Beginners

---

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Memahami fungsi Git Branches dalam development workflow.
- Membuat branch baru menggunakan `git branch`.
- Berpindah branch menggunakan `git checkout`.
- Membuat sekaligus berpindah branch menggunakan `git checkout -b`.
- Memahami hubungan antara branch, commit, dan `HEAD`.
- Mengidentifikasi perubahan yang terisolasi di setiap branch.
- Menghapus branch yang sudah tidak diperlukan.

## 2. Skenario

Kamu bekerja sebagai Junior Developer dalam sebuah tim pengembangan aplikasi.

Tim memiliki dua developer:

- Sarah: mengembangkan fitur login.
- Max: mengembangkan fitur dashboard.

Repository memiliki branch utama `main`.

Kedua developer harus bekerja secara terpisah agar perubahan yang sedang dikembangkan tidak langsung memengaruhi branch utama.

Kamu bertugas menyiapkan dan mengelola branch untuk kedua developer tersebut.

## 3. Prasyarat

Pastikan Git sudah terinstal.

Periksa versi Git:

```bash
git --version
```

Konfigurasi identitas Git jika belum pernah dilakukan:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["main<br/>Initial Commit"] --> B["Sarah Branch"]
    A --> C["Max Branch"]

    B --> D["Sarah: Login Feature"]
    C --> E["Max: Dashboard Feature"]

    D -. "Terisolasi" .-> B
    E -. "Terisolasi" .-> C
```

**Cara membaca:**

- `main` merupakan branch utama.
- Sarah membuat branch dari `main`.
- Max juga membuat branch dari `main`.
- Masing-masing developer memiliki commit sendiri.
- Perubahan pada satu branch tidak otomatis masuk ke branch lainnya.

---

## Task 1 — Initialize Repository

**Objective:** Membuat repository Git untuk simulasi pengembangan aplikasi.

### Steps

1. Buat folder lab:

```bash
mkdir git-branches-lab
cd git-branches-lab
```

2. Inisialisasi repository:

```bash
git init -b main
```

> Jika Git versi lama tidak mendukung `-b`, gunakan `git init`, kemudian `git branch -M main`.

3. Buat file aplikasi:

```bash
echo "Application Version 1.0" > app.txt
```

4. Periksa status repository:

```bash
git status
```

5. Stage file:

```bash
git add app.txt
```

6. Buat initial commit:

```bash
git commit -m "Initial application setup"
```

7. Periksa commit:

```bash
git log --oneline
```

### Verification

Jalankan:

```bash
git branch
git status
git log --oneline
```

### Expected Output

Contoh:

```text
* main
```

Status repository:

```text
nothing to commit, working tree clean
```

Commit:

```text
a1b2c3d Initial application setup
```

*Hash commit akan berbeda pada repository kamu.*

<details>
<summary>Hint / Solution</summary>

Pastikan initial commit sudah berhasil dibuat sebelum melanjutkan ke Task 2.

Jika Git menampilkan error identitas belum dikonfigurasi, jalankan `git config` seperti pada bagian prasyarat.

</details>

---

## Task 2 — Create Sarah's Branch

**Objective:** Membuat branch untuk Sarah yang akan mengembangkan fitur login.

### Steps

1. Buat branch Sarah:

```bash
git branch sarah
```

2. Periksa daftar branch:

```bash
git branch
```

3. Perhatikan tanda `*`.

### Verification

Jalankan:

```bash
git branch
```

### Expected Output

```text
* main
  sarah
```

**Pertanyaan penting:**

Mengapa tanda `*` masih berada di `main`, bukan `sarah`?

<details>
<summary>Hint / Solution</summary>

`git branch sarah` hanya membuat branch baru. Command tersebut tidak otomatis memindahkan posisi kerja ke branch yang baru dibuat.

Kamu masih berada di `main`.

</details>

---

## Task 3 — Switch to Sarah's Branch

**Objective:** Berpindah dari branch `main` ke branch `sarah`.

### Steps

1. Berpindah branch:

```bash
git checkout sarah
```

2. Periksa branch aktif:

```bash
git branch
```

3. Periksa posisi HEAD:

```bash
git log --oneline
```

### Verification

Jalankan:

```bash
git branch
```

### Expected Output

```text
  main
* sarah
```

**Analisis:**

- Sekarang kamu berada di branch mana?
- Apakah commit awal masih sama dengan `main`?

<details>
<summary>Hint / Solution</summary>

Ketika berpindah branch, Git mengubah posisi `HEAD` agar mengarah ke branch yang dipilih.

Karena Sarah belum membuat commit baru, `sarah` dan `main` masih menunjuk ke commit yang sama.

</details>

---

## Task 4 — Sarah Develops Login Feature

**Objective:** Membuat perubahan dan commit khusus pada branch Sarah.

### Steps

1. Pastikan berada di branch Sarah:

```bash
git branch
```

2. Tambahkan fitur login ke aplikasi:

```bash
echo "Login Feature developed by Sarah" >> app.txt
```

3. Periksa perubahan:

```bash
git status
git diff
```

4. Stage perubahan:

```bash
git add app.txt
```

5. Commit perubahan:

```bash
git commit -m "Add login feature"
```

6. Periksa commit history:

```bash
git log --oneline
```

### Verification

Jalankan:

```bash
git branch
git log --oneline
cat app.txt
```

### Expected Output

Isi file:

```text
Application Version 1.0
Login Feature developed by Sarah
```

Commit history:

```text
b2c3d4e Add login feature
a1b2c3d Initial application setup
```

*Hash hanya contoh.*

<details>
<summary>Hint / Solution</summary>

Perubahan ini dibuat ketika branch aktif adalah `sarah`. Commit baru akan menggerakkan pointer branch Sarah ke commit tersebut.

Branch `main` belum mendapatkan commit login.

</details>

---

## Task 5 — Verify Branch Isolation

**Objective:** Membuktikan bahwa commit Sarah tidak otomatis mengubah branch `main`.

### Steps

1. Pindah ke branch utama:

```bash
git checkout main
```

2. Periksa isi file:

```bash
cat app.txt
```

3. Periksa commit history:

```bash
git log --oneline
```

4. Periksa posisi branch:

```bash
git branch
```

### Verification

Bandingkan isi `app.txt` pada `main` dengan isi file pada `sarah`.

### Expected Output

Pada branch `main`:

```text
Application Version 1.0
```

Pada branch `sarah`:

```text
Application Version 1.0
Login Feature developed by Sarah
```

**Kesimpulan:** Commit Sarah hanya berada pada branch Sarah. Branch `main` belum memiliki perubahan tersebut.

<details>
<summary>Hint / Solution</summary>

Gunakan:

```bash
git checkout sarah
cat app.txt

git checkout main
cat app.txt
```

Kamu akan melihat isi file yang berbeda karena kedua branch sekarang menunjuk ke commit yang berbeda.

</details>

---

## Task 6 — Create Max's Branch

**Objective:** Membuat branch Max langsung dari branch utama.

### Steps

1. Pastikan berada di `main`:

```bash
git checkout main
```

2. Buat branch Max sekaligus berpindah ke sana:

```bash
git checkout -b max
```

3. Periksa branch aktif:

```bash
git branch
```

4. Periksa isi aplikasi:

```bash
cat app.txt
```

### Verification

```bash
git branch
git log --oneline
```

### Expected Output

```text
  main
  sarah
* max
```

Isi file:

```text
Application Version 1.0
```

**Analisis:**

Max tidak melihat fitur login Sarah. Mengapa?

<details>
<summary>Hint / Solution</summary>

Max dibuat dari `main`, bukan dari `sarah`.

Karena itu, branch Max dimulai dari commit yang sama dengan `main`, sebelum Sarah membuat commit login.

</details>

---

## Task 7 — Max Develops Dashboard Feature

**Objective:** Membuat commit baru untuk fitur dashboard pada branch Max.

### Steps

1. Pastikan branch aktif adalah `max`:

```bash
git branch
```

2. Tambahkan fitur dashboard:

```bash
echo "Dashboard Feature developed by Max" >> app.txt
```

3. Periksa perubahan:

```bash
git diff
```

4. Stage perubahan:

```bash
git add app.txt
```

5. Commit:

```bash
git commit -m "Add dashboard feature"
```

6. Periksa commit history:

```bash
git log --oneline
```

### Verification

```bash
cat app.txt
git branch
git log --oneline
```

### Expected Output

```text
Application Version 1.0
Dashboard Feature developed by Max
```

Commit history:

```text
c3d4e5f Add dashboard feature
a1b2c3d Initial application setup
```

*Hash hanya contoh.*

<details>
<summary>Hint / Solution</summary>

Pastikan branch aktif adalah `max` sebelum melakukan perubahan dan commit.

Commit dashboard akan menggerakkan pointer branch Max, bukan branch Sarah atau main.

</details>

---

## Task 8 — Understand HEAD and Branch Pointers

**Objective:** Memahami bagaimana `HEAD` berpindah mengikuti branch aktif.

### Steps

1. Periksa posisi sekarang:

```bash
git branch
git log --oneline
```

2. Pindah ke Sarah:

```bash
git checkout sarah
```

3. Periksa commit history:

```bash
git log --oneline
```

4. Pindah ke Max:

```bash
git checkout max
```

5. Periksa commit history:

```bash
git log --oneline
```

6. Pindah ke main:

```bash
git checkout main
```

7. Periksa kembali:

```bash
git log --oneline
```

### Verification

Buat tabel hasil pengamatan:

| Branch | Commit yang dimiliki |
|---|---|
| main | Initial application setup |
| sarah | Initial setup + Login feature |
| max | Initial setup + Dashboard feature |

### Expected Understanding

- `HEAD` menunjukkan posisi kerja saat ini.
- `HEAD` biasanya menunjuk ke branch aktif.
- Branch menunjuk ke commit terakhir pada branch tersebut.
- Ketika berpindah branch, `HEAD` mengikuti branch tujuan.

<details>
<summary>Hint / Solution</summary>

Untuk melihat posisi `HEAD` secara langsung:

```bash
cat .git/HEAD
```

Contoh ketika berada di main:

```text
ref: refs/heads/main
```

Ketika berada di Sarah:

```text
ref: refs/heads/sarah
```

</details>

---

## Task 9 — Negative Test: Switch Branch with Uncommitted Changes

**Objective:** Mengamati bagaimana Git menangani perubahan yang belum di-commit saat berpindah branch.

### Steps

1. Pastikan berada di `main`:

```bash
git checkout main
```

2. Ubah file:

```bash
echo "Temporary unfinished change" >> app.txt
```

3. Periksa status:

```bash
git status
```

4. Coba berpindah ke branch Sarah:

```bash
git checkout sarah
```

5. Amati hasilnya.

### Verification

Periksa pesan Git dan status repository:

```bash
git status
```

### Expected Behavior

Dalam skenario ini, Git biasanya mengizinkan perpindahan branch karena perubahan tersebut tidak menimpa perubahan pada branch tujuan.

Perubahan yang belum di-commit dapat tetap terbawa ke branch tujuan.

> [!IMPORTANT]
> Git tidak selalu menolak perpindahan branch ketika terdapat uncommitted changes. Git akan menolak jika perpindahan tersebut berisiko menimpa perubahan lokal.

### Cleanup Negative Test

Jika perubahan sementara terbawa ke branch Sarah, kembalikan file ke kondisi commit terakhir:

```bash
git restore app.txt
```

Periksa:

```bash
git status
```

Expected:

```text
nothing to commit, working tree clean
```

<details>
<summary>Hint / Solution</summary>

Negative test ini bertujuan memahami bahwa Git melindungi perubahan lokal yang berisiko tertimpa.

Jangan menggunakan `git restore` sebelum memahami bahwa perubahan yang belum di-commit akan dibuang oleh command tersebut.

</details>

---

## Task 10 — Delete an Unneeded Branch

**Objective:** Menghapus branch yang sudah tidak diperlukan.

### Steps

1. Kembali ke main:

```bash
git checkout main
```

2. Hapus branch Max:

```bash
git branch -d max
```

3. Periksa daftar branch:

```bash
git branch
```

### Verification

Expected:

```text
* main
  sarah
```

Branch Max sudah tidak ada.

> [!IMPORTANT]
> Git biasanya menolak `git branch -d` jika branch memiliki commit yang belum digabungkan ke branch lain. Jangan menggunakan `-D` secara sembarangan karena dapat menghapus referensi branch yang belum terintegrasi.

<details>
<summary>Hint / Solution</summary>

Kamu harus berada di branch selain branch yang akan dihapus.

Itulah alasan kita berpindah ke `main` sebelum menghapus `max`.

</details>

---

## 5. Challenge Tambahan

Coba selesaikan tanpa melihat hint.

1. Buat branch baru bernama `feature/profile`.
2. Berpindah ke branch tersebut.
3. Tambahkan baris `Profile Feature developed by Developer`.
4. Buat commit dengan pesan `Add profile feature`.
5. Kembali ke `main`.
6. Buktikan bahwa fitur profile belum terdapat di `main`.
7. Periksa semua branch yang masih tersedia.

**Bonus:** Jelaskan mengapa branch `feature/profile` tidak otomatis memiliki commit dari branch `sarah`.

---

## 6. Screenshot Checklist untuk GitHub

Ambil screenshot terminal berikut untuk dokumentasi lab:

- [ ] Screenshot 1 — Repository berhasil diinisialisasi dan initial commit dibuat.
- [ ] Screenshot 2 — Output `git branch` yang menunjukkan `main` dan `sarah`.
- [ ] Screenshot 3 — Sarah berhasil membuat commit login.
- [ ] Screenshot 4 — Perbandingan isi `app.txt` pada `main` dan `sarah`.
- [ ] Screenshot 5 — Max berhasil membuat commit dashboard.
- [ ] Screenshot 6 — Output `cat .git/HEAD` saat berada di branch berbeda.
- [ ] Screenshot 7 — Hasil negative test dan pesan Git.
- [ ] Screenshot 8 — Hasil penghapusan branch Max.

**Tips:** Pastikan command dan output terlihat dalam satu screenshot. Jangan memotong bagian terminal yang menunjukkan command yang dijalankan.

---

## 7. Cleanup

Jika lab sudah selesai dan screenshot sudah disimpan:

1. Kembali ke folder induk:

```bash
cd ..
```

2. Hapus folder lab jika sudah tidak diperlukan.

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .\git-branches-lab
```

> [!WARNING]
> Command tersebut menghapus seluruh folder lab beserta repository Git di dalamnya. Pastikan screenshot dan dokumentasi sudah disimpan.

---

## 8. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `fatal: not a git repository` | Berada di luar repository | Masuk ke folder repository |
| `Author identity unknown` | Git identity belum dikonfigurasi | Jalankan `git config` |
| Branch tidak berpindah | Salah nama branch | Periksa `git branch` |
| Branch tidak bisa dihapus | Branch belum di-merge | Periksa commit yang belum terintegrasi |
| Perubahan terbawa ke branch lain | Ada uncommitted changes | Periksa `git status` |
| `pathspec did not match` | Nama branch tidak ditemukan | Periksa ejaan nama branch |

---

## 9. Refleksi

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa perbedaan `git branch sarah` dan `git checkout sarah`?
2. Apa perbedaan `git checkout -b max` dengan dua command terpisah?
3. Mengapa commit Sarah tidak muncul pada branch Max?
4. Apa hubungan antara `HEAD` dan branch aktif?
5. Mengapa Git menggunakan branch dalam software development?
6. Apa risiko menghapus branch yang belum di-merge?

## 10. Checklist Penyelesaian

- [ ] Membuat repository Git.
- [ ] Membuat branch Sarah.
- [ ] Berpindah ke branch Sarah.
- [ ] Membuat commit login.
- [ ] Memverifikasi branch isolation.
- [ ] Membuat branch Max menggunakan `git checkout -b`.
- [ ] Membuat commit dashboard.
- [ ] Memahami pergerakan `HEAD`.
- [ ] Melakukan negative test.
- [ ] Menghapus branch Max.
- [ ] Menyelesaikan challenge tambahan.
- [ ] Mengambil screenshot dokumentasi.
- [ ] Menjawab refleksi.

## 11. Referensi

- KodeKloud — Git for Beginners: Git Branches  
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/b8fc40dc-f319-45a0-a0be-463e9f21281e
- Git Documentation — Branches  
  https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell
