
# Lab: Git Merging Branches — Feature Integration Workflow

> **Level:** Beginner  
> **Durasi:** 60–90 menit  
> **Environment:** Windows PowerShell / Git Bash  
> **Topic:** Git Merging Branches  
> **Course:** KodeKloud — Git for Beginners

---

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu mampu:

- Memahami source branch dan target branch.
- Menggabungkan feature branch ke branch utama.
- Melakukan Fast-forward Merge.
- Melakukan No-fast-forward Merge.
- Memahami merge commit dan parent commit.
- Memeriksa hasil merge menggunakan Git log.
- Mengidentifikasi dan menyelesaikan merge conflict sebagai latihan tambahan.

## 2. Skenario

Kamu bekerja sebagai Junior DevOps Engineer dalam tim pengembangan aplikasi e-commerce.

Tim memiliki beberapa developer yang mengembangkan fitur secara paralel.

Kamu bertanggung jawab membantu proses integrasi perubahan ke branch utama.

Simulasi dibagi menjadi tiga bagian:

| Skenario | Aktivitas |
|---|---|
| 1 | Mengintegrasikan fitur signup menggunakan Fast-forward Merge |
| 2 | Mengintegrasikan fitur dashboard menggunakan No-fast-forward Merge |
| 3 | Menghadapi dan menyelesaikan Merge Conflict |

## 3. Prasyarat

Pastikan Git sudah terinstal:

```bash
git --version
```

Periksa konfigurasi Git:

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
flowchart TD
    A["Initial Commit"] --> B["main"]
    B --> C["feature/sign-up"]
    C --> D["Fast-forward Merge"]
    D --> E["main updated"]

    E --> F["feature/dashboard"]
    F --> G["Dashboard Commit"]
    E --> H["Main Configuration Commit"]
    G --> I["No-fast-forward Merge"]
    H --> I
    I --> J["Merge Commit"]
    J --> K["main contains both changes"]
```

---

## Task 1 — Initialize Git Repository

**Objective:** Membuat repository sebagai tempat simulasi pengembangan aplikasi.

### Steps

1. Buat folder lab:

```bash
mkdir git-merging-lab
cd git-merging-lab
```

2. Inisialisasi repository:

```bash
git init -b main
```

Jika Git tidak mendukung opsi `-b`:

```bash
git init
git branch -M main
```

3. Buat file aplikasi:

```bash
echo "E-Commerce Application v1.0" > app.txt
```

4. Periksa status:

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

7. Periksa commit history:

```bash
git log --oneline
```

### Verification

Jalankan:

```bash
git status
git branch
git log --oneline
```

### Expected Output

```text
* main
```

Status:

```text
nothing to commit, working tree clean
```

Commit:

```text
a1b2c3d Initial application setup
```

*Hash commit hanya contoh.*

<details>
<summary>Hint / Solution</summary>

Pastikan repository sudah memiliki satu initial commit.

Jika muncul error `Author identity unknown`, konfigurasi Git identity terlebih dahulu.

</details>

---

## Task 2 — Create Feature Signup Branch

**Objective:** Membuat branch terpisah untuk pengembangan fitur signup.

### Steps

1. Buat branch:

```bash
git branch feature/sign-up
```

2. Periksa semua branch:

```bash
git branch
```

3. Berpindah ke feature branch:

```bash
git checkout feature/sign-up
```

4. Periksa branch aktif:

```bash
git branch
```

### Verification

Expected:

```text
* feature/sign-up
  main
```

<details>
<summary>Hint / Solution</summary>

Command `git branch feature/sign-up` hanya membuat branch.

Command `git checkout feature/sign-up` memindahkan posisi kerja ke branch tersebut.

</details>

---

## Task 3 — Develop Signup Feature

**Objective:** Membuat perubahan dan commit pada feature branch.

### Steps

1. Pastikan branch aktif:

```bash
git branch
```

2. Buat file signup:

```bash
echo "User Signup Feature" > signup.txt
```

3. Periksa perubahan:

```bash
git status
```

4. Stage file:

```bash
git add signup.txt
```

5. Buat commit:

```bash
git commit -m "Add signup feature"
```

6. Periksa commit history:

```bash
git log --oneline
```

### Verification

Expected:

```text
Add signup feature
Initial application setup
```

Periksa file:

```bash
cat signup.txt
```

Expected:

```text
User Signup Feature
```

<details>
<summary>Hint / Solution</summary>

Commit `Add signup feature` harus dibuat ketika branch aktif adalah `feature/sign-up`.

Jangan berpindah ke `main` sebelum commit berhasil.

</details>

---

## Task 4 — Perform Fast-forward Merge

**Objective:** Menggabungkan fitur signup ke `main` menggunakan Fast-forward Merge.

### Steps

1. Berpindah ke branch utama:

```bash
git checkout main
```

2. Periksa commit history:

```bash
git log --oneline --graph --all
```

3. Lakukan merge:

```bash
git merge feature/sign-up
```

4. Periksa hasil merge:

```bash
git log --oneline --graph --all
```

5. Periksa file:

```bash
cat signup.txt
```

### Verification

Expected output merge kurang lebih:

```text
Updating a1b2c3d..b2c3d4e
Fast-forward
 signup.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 signup.txt
```

Hash commit akan berbeda pada repository kamu.

### Expected Understanding

Sebelum merge:

```text
A --- B  feature/sign-up
|
main
```

Setelah merge:

```text
A --- B  main, feature/sign-up
```

- `main` sekarang menunjuk ke commit signup.
- Tidak ada merge commit baru.
- Git hanya memindahkan pointer `main`.

<details>
<summary>Hint / Solution</summary>

Pastikan kamu berada di `main` sebelum menjalankan:

```bash
git merge feature/sign-up
```

Fast-forward dapat dilakukan karena `main` belum memiliki commit tambahan setelah branch feature dibuat.

</details>

---

## Task 5 — Verify Fast-forward Merge

**Objective:** Memastikan hasil merge sudah terintegrasi dengan benar.

### Steps

1. Periksa isi repository:

```bash
ls
```

2. Periksa isi signup:

```bash
cat signup.txt
```

3. Periksa commit history:

```bash
git log --oneline
```

4. Periksa graph:

```bash
git log --oneline --graph --all
```

5. Periksa status:

```bash
git status
```

### Verification

Pastikan:

- `signup.txt` tersedia pada branch `main`.
- Commit signup muncul dalam history `main`.
- Tidak ada merge commit tambahan.
- Working tree bersih.

<details>
<summary>Hint / Solution</summary>

Fast-forward merge tidak membuat commit baru. Karena itu, commit signup yang sebelumnya berada pada feature branch sekarang juga menjadi bagian dari history `main`.

</details>

---

## Task 6 — Create Dashboard Feature Branch

**Objective:** Membuat branch baru untuk pengembangan dashboard.

### Steps

1. Pastikan berada di `main`:

```bash
git checkout main
```

2. Buat branch sekaligus berpindah:

```bash
git checkout -b feature/dashboard
```

3. Periksa branch:

```bash
git branch
```

### Verification

Expected:

```text
* feature/dashboard
  feature/sign-up
  main
```

<details>
<summary>Hint / Solution</summary>

Branch dashboard dibuat dari kondisi `main` saat ini.

Artinya, branch dashboard sudah memiliki history signup yang sebelumnya digabungkan.

</details>

---

## Task 7 — Develop Dashboard Feature

**Objective:** Membuat commit dashboard pada feature branch.

### Steps

1. Buat file dashboard:

```bash
echo "E-Commerce Dashboard" > dashboard.txt
```

2. Stage perubahan:

```bash
git add dashboard.txt
```

3. Commit:

```bash
git commit -m "Add dashboard feature"
```

4. Periksa commit history:

```bash
git log --oneline
```

### Verification

Expected:

```text
Add dashboard feature
Add signup feature
Initial application setup
```

<details>
<summary>Hint / Solution</summary>

Pastikan commit dashboard berada pada branch `feature/dashboard`.

</details>

---

## Task 8 — Create Unique Commit on Main

**Objective:** Membuat perubahan unik pada branch `main` sehingga riwayat kedua branch menjadi diverged.

### Steps

1. Berpindah ke `main`:

```bash
git checkout main
```

2. Buat file konfigurasi:

```bash
echo "Environment=Production" > config.txt
```

3. Stage perubahan:

```bash
git add config.txt
```

4. Commit:

```bash
git commit -m "Add production configuration"
```

5. Periksa history semua branch:

```bash
git log --oneline --graph --all
```

### Verification

Sekarang:

- `feature/dashboard` memiliki commit dashboard.
- `main` memiliki commit konfigurasi production.
- Kedua branch memiliki commit unik.

Expected graph secara konseptual:

```text
          C  feature/dashboard
         /
A --- B
       \
        D  main
```

Keterangan:

- `A` = Initial application setup.
- `B` = Add signup feature.
- `C` = Add dashboard feature.
- `D` = Add production configuration.

<details>
<summary>Hint / Solution</summary>

Penting: commit konfigurasi harus dibuat di `main`, bukan di `feature/dashboard`.

Tujuannya adalah menciptakan dua jalur pengembangan yang berbeda.

</details>

---

## Task 9 — Perform No-fast-forward Merge

**Objective:** Menggabungkan dashboard ke `main` ketika kedua branch memiliki commit unik.

### Steps

1. Pastikan berada di `main`:

```bash
git branch
```

2. Periksa graph sebelum merge:

```bash
git log --oneline --graph --all
```

3. Merge dashboard:

```bash
git merge feature/dashboard
```

4. Periksa hasil merge:

```bash
git log --oneline --graph --all
```

5. Periksa semua file:

```bash
ls
```

### Verification

Git seharusnya membuat merge commit.

Contoh graph:

```text
*   M Merge branch 'feature/dashboard'
|\
| * C Add dashboard feature
* | D Add production configuration
|/
* B Add signup feature
* A Initial application setup
```

### Expected Understanding

- Git menggabungkan dua jalur commit.
- Commit konfigurasi tetap ada.
- Commit dashboard tetap ada.
- Merge commit mencatat integrasi keduanya.
- Merge commit memiliki dua parent commit.

<details>
<summary>Hint / Solution</summary>

Jalankan merge dari `main`:

```bash
git checkout main
git merge feature/dashboard
```

Karena `main` dan `feature/dashboard` memiliki commit unik, Git tidak dapat melakukan fast-forward biasa.

</details>

---

## Task 10 — Inspect Merge Commit

**Objective:** Memeriksa struktur merge commit dan kedua parent commit-nya.

### Steps

1. Periksa graph:

```bash
git log --oneline --graph --all
```

2. Tampilkan detail commit terbaru:

```bash
git log -1
```

3. Periksa parent commit:

```bash
git rev-list --parents -n 1 HEAD
```

### Verification

Output `git rev-list --parents -n 1 HEAD` akan menampilkan:

```text
<merge-commit-hash> <first-parent-hash> <second-parent-hash>
```

Pastikan terdapat tiga hash:

- Hash merge commit.
- Hash parent pertama.
- Hash parent kedua.

### Expected Understanding

Merge commit memiliki dua parent karena mengintegrasikan dua jalur riwayat commit.

<details>
<summary>Hint / Solution</summary>

Perintah:

```bash
git rev-list --parents -n 1 HEAD
```

Menampilkan hash commit beserta parent commit secara langsung.

</details>

---

## Task 11 — Negative Test: Merge the Same Branch Again

**Objective:** Mengamati perilaku Git ketika mencoba menggabungkan branch yang sudah terintegrasi.

### Steps

1. Pastikan berada di `main`:

```bash
git checkout main
```

2. Jalankan merge ulang:

```bash
git merge feature/dashboard
```

3. Amati hasilnya.

### Expected Output

```text
Already up to date.
```

### Analisis

Mengapa Git mengatakan `Already up to date`?

Karena seluruh commit dari `feature/dashboard` sudah menjadi bagian dari history `main`.

Git tidak perlu mengintegrasikan perubahan yang sama untuk kedua kalinya.

<details>
<summary>Hint / Solution</summary>

Periksa hubungan commit menggunakan:

```bash
git log --oneline --graph --all
```

Branch `feature/dashboard` sudah berada dalam riwayat branch `main`.

</details>

---

## Task 12 — Additional Challenge: Merge Conflict

**Objective:** Memahami kondisi ketika Git tidak dapat menggabungkan perubahan secara otomatis.

> [!NOTE]
> Merge Conflict merupakan materi tambahan untuk memperluas praktik. Penanganannya tidak dibahas secara rinci pada lesson utama.

### Steps

1. Pastikan berada di `main`:

```bash
git checkout main
```

2. Ubah isi `app.txt`:

```bash
echo "Application Name: E-Commerce Platform" > app.txt
```

3. Stage dan commit:

```bash
git add app.txt
git commit -m "Update application name"
```

4. Buat branch conflict:

```bash
git checkout -b feature/application-name
```

5. Ubah baris yang sama:

```bash
echo "Application Name: Online Shopping Platform" > app.txt
```

6. Commit:

```bash
git add app.txt
git commit -m "Change application name in feature branch"
```

7. Kembali ke main:

```bash
git checkout main
```

8. Ubah baris yang sama dengan isi berbeda:

```bash
echo "Application Name: Enterprise E-Commerce" > app.txt
```

9. Commit:

```bash
git add app.txt
git commit -m "Change application name in main"
```

10. Coba merge:

```bash
git merge feature/application-name
```

### Expected Output

Git kemungkinan menampilkan:

```text
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### Resolve Conflict

1. Buka file `app.txt`.
2. Perhatikan conflict marker:

```text
<<<<<<< HEAD
Application Name: Enterprise E-Commerce
=======
Application Name: Online Shopping Platform
>>>>>>> feature/application-name
```

3. Tentukan isi akhir yang ingin dipertahankan. Untuk latihan ini, gunakan:

```text
Application Name: Enterprise E-Commerce Platform
```

4. Hapus seluruh conflict marker.
5. Stage file:

```bash
git add app.txt
```

6. Selesaikan merge dengan commit:

```bash
git commit -m "Resolve application name merge conflict"
```

7. Periksa hasil:

```bash
git status
git log --oneline --graph --all
cat app.txt
```

### Verification

Pastikan:

- Conflict marker sudah tidak ada.
- Isi file sudah sesuai.
- Merge selesai.
- Working tree bersih.

<details>
<summary>Hint / Solution</summary>

Conflict terjadi karena kedua branch mengubah bagian yang sama pada file.

Git tidak dapat menentukan perubahan mana yang harus dipilih.

Developer harus menentukan hasil akhir secara manual, menghapus marker, melakukan staging, dan menyelesaikan merge.

</details>

---

## 5. Screenshot Checklist untuk GitHub

Ambil screenshot terminal untuk bukti pengerjaan:

- [ ] Screenshot 1 — Repository berhasil diinisialisasi dan initial commit dibuat.
- [ ] Screenshot 2 — Branch `feature/sign-up` berhasil dibuat.
- [ ] Screenshot 3 — Commit signup berhasil dibuat.
- [ ] Screenshot 4 — Output Fast-forward Merge.
- [ ] Screenshot 5 — `git log --graph` setelah Fast-forward Merge.
- [ ] Screenshot 6 — Main dan dashboard memiliki commit unik.
- [ ] Screenshot 7 — Output No-fast-forward Merge.
- [ ] Screenshot 8 — Merge commit dengan dua parent commit.
- [ ] Screenshot 9 — Negative test `Already up to date`.
- [ ] Screenshot 10 — Merge Conflict dan proses penyelesaiannya.

**Tips dokumentasi:**

Pastikan screenshot menampilkan command yang dijalankan dan hasilnya. Untuk graph commit, gunakan ukuran terminal yang cukup lebar agar struktur percabangan terlihat jelas.

---

## 6. Cleanup

Jika semua task dan screenshot sudah selesai:

1. Kembali ke folder induk:

```bash
cd ..
```

2. Hapus repository lab jika tidak diperlukan.

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .\git-merging-lab
```

> [!WARNING]
> Command tersebut menghapus seluruh repository dan commit history lab. Pastikan hasil dokumentasi sudah disimpan.

---

## 7. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| `Already up to date` | Semua perubahan sudah terintegrasi | Periksa commit history |
| `Fast-forward` | Target branch belum memiliki commit unik | Periksa graph sebelum merge |
| Merge commit tidak terbentuk | Fast-forward dapat dilakukan | Periksa struktur branch |
| `CONFLICT (content)` | Perubahan pada bagian yang sama | Selesaikan konflik secara manual |
| `Automatic merge failed` | Git tidak dapat menyelesaikan merge otomatis | Periksa file konflik |
| `Not something we can merge` | Nama branch tidak ditemukan | Periksa `git branch` |
| `You have not concluded your merge` | Merge sebelumnya belum diselesaikan | Selesaikan atau batalkan merge yang sedang berlangsung |

---

## 8. Refleksi

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Mengapa kita harus berpindah ke `main` sebelum melakukan merge?
2. Mengapa Task 4 menghasilkan Fast-forward Merge?
3. Mengapa Task 9 menghasilkan merge commit?
4. Apa perbedaan riwayat commit kedua jenis merge?
5. Mengapa merge commit memiliki dua parent commit?
6. Apa arti pesan `Already up to date`?
7. Mengapa Git tidak dapat menyelesaikan merge conflict secara otomatis?

---

## 9. Checklist Penyelesaian

- [ ] Membuat repository Git.
- [ ] Membuat feature branch signup.
- [ ] Membuat commit signup.
- [ ] Melakukan Fast-forward Merge.
- [ ] Memverifikasi hasil Fast-forward Merge.
- [ ] Membuat feature branch dashboard.
- [ ] Membuat commit unik pada dashboard.
- [ ] Membuat commit unik pada main.
- [ ] Melakukan No-fast-forward Merge.
- [ ] Memeriksa merge commit.
- [ ] Memeriksa dua parent commit.
- [ ] Melakukan negative test.
- [ ] Menyelesaikan additional challenge merge conflict.
- [ ] Mengambil screenshot.
- [ ] Menjawab refleksi.

## 10. Referensi

- KodeKloud — Git for Beginners: GIT Merging Branches  
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/30180df2-3a58-4fec-b79d-0df9d4306444

- Git Documentation — Basic Branching and Merging  
  https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging

- Git Documentation — git merge  
  https://git-scm.com/docs/git-merge
