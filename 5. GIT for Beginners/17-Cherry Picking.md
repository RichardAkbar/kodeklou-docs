
# Git Cherry-Picking

> **Level:** Beginner – Intermediate  
> **Category:** Version Control / Git  
> **Topic:** Cherry-Picking  
> **Source:** KodeKloud — Git for Beginners  
> **Lesson:** Cherry Picking

## 1. TL;DR

- Cherry-Picking digunakan untuk mengambil perubahan dari satu commit tertentu pada branch lain.
- Cherry-Picking tidak menggabungkan seluruh perubahan dari source branch.
- Perintah utamanya adalah `git cherry-pick COMMIT_HASH`.
- Commit hash digunakan untuk menentukan commit yang ingin diambil.
- Teknik ini berguna ketika kita membutuhkan satu perubahan penting dari branch lain tanpa mengambil seluruh pekerjaan pada branch tersebut.

## 2. Prasyarat

Sebelum mempelajari Cherry-Picking, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat Git menyimpan file dan riwayat perubahan |
| Commit | Catatan perubahan yang disimpan dalam Git |
| Commit Hash | Identifier unik untuk setiap commit |
| Branch | Jalur pengembangan terpisah dalam repository |
| Master Branch | Branch utama dalam contoh materi |
| Feature Branch | Branch untuk mengembangkan fitur atau pekerjaan tertentu |
| Merge | Menggabungkan perubahan dari branch lain |
| Rebase | Menerapkan kembali commit di atas branch lain |
| Cherry-Pick | Mengambil perubahan dari commit tertentu ke branch yang sedang aktif |

## 3. Konsep Inti

### 3.1 Apa Itu Git Cherry-Picking?

[Dokumentasi]

Cherry-Picking merupakan teknik Git untuk menerapkan perubahan dari satu commit tertentu pada branch lain tanpa harus menggabungkan seluruh perubahan dari source branch.

Misalnya, kamu sedang bekerja pada branch `master` dan menemukan satu commit penting pada branch `sarah`.

Commit tersebut berisi perbaikan yang ingin kamu gunakan pada branch `master`.

Namun, kamu tidak ingin mengambil seluruh perubahan dari branch `sarah`.

Dalam kondisi tersebut, Cherry-Picking dapat digunakan.

[Transcript]

Video menjelaskan bahwa Cherry-Picking membuat salinan perubahan dari commit tertentu pada branch sumber ke branch tujuan.

Dengan demikian, perubahan yang dipilih dapat diterapkan tanpa harus menggabungkan seluruh branch.

### 3.2 Mengapa Cherry-Picking Digunakan?

[Dokumentasi]

Cherry-Picking berguna ketika kita membutuhkan perubahan tertentu dari branch lain, tetapi tidak ingin mengambil seluruh commit dan perubahan dari branch tersebut.

Contoh situasi:

- Branch `sarah` memiliki beberapa commit.
- Salah satu commit berisi perbaikan penting.
- Developer ingin mengambil perbaikan tersebut ke `master`.
- Commit lainnya pada branch `sarah` belum ingin digabungkan.

Cherry-Picking memungkinkan developer mengambil hanya perubahan yang dibutuhkan.

### 3.3 Kapan Menggunakan Cherry-Picking?

[Dokumentasi]

Gunakan Cherry-Picking ketika:

1. Sedang bekerja pada branch utama.
2. Menemukan satu commit penting pada feature branch.
3. Hanya membutuhkan perubahan dari commit tersebut.
4. Tidak ingin menggabungkan seluruh perubahan dari feature branch.

Sebelum melakukan Cherry-Picking, pastikan branch tujuan sudah diperbarui dan pahami bagaimana perubahan dari commit tersebut akan berintegrasi dengan kode saat ini.

## 4. Cara Kerja Git Cherry-Picking

### 4.1 Skenario

Misalnya terdapat dua branch:

- `master`: branch utama.
- `sarah`: branch pengembangan Sarah.

Sarah memiliki beberapa commit:

```text
A---B---C---D---E  sarah
 \
  F---G             master
```

Misalnya commit `C` berisi perbaikan penting yang dibutuhkan oleh branch `master`.

Kita tidak ingin menggabungkan seluruh branch `sarah`.

Kita hanya ingin mengambil perubahan dari commit `C`.

### 4.2 Langkah Cherry-Picking

[Dokumentasi]

Proses Cherry-Picking dalam materi terdiri dari dua langkah utama:

**Langkah 1 — Berpindah ke branch tujuan**

Misalnya ingin menerapkan perubahan pada `master`:

```bash
git switch master
```

**Langkah 2 — Menjalankan Cherry-Pick**

Gunakan commit hash dari commit yang ingin diambil:

```bash
git cherry-pick aaba5
```

`aaba5` merupakan contoh commit hash dari materi KodeKloud.

Git kemudian menerapkan perubahan dari commit tersebut ke branch `master`.

[Transcript]

Video memperlihatkan bahwa developer berada pada branch `master`, kemudian mengambil perubahan dari commit `changed first story` yang berada pada branch Sarah.

Setelah Cherry-Pick berhasil, perubahan commit tersebut tersedia pada branch `master`.

> [!NOTE]
> Nama branch pada dokumentasi adalah `Sarah`, sedangkan transcript menggunakan variasi penulisan `Sara` dan `Sarah`. Dalam README ini digunakan `sarah` secara konsisten sebagai nama branch contoh.

## 5. Perbedaan Cherry-Pick, Merge, dan Rebase

| Aspek | Cherry-Pick | Merge | Rebase |
|---|---|---|---|
| Tujuan | Mengambil commit tertentu | Menggabungkan perubahan branch | Menerapkan kembali commit di atas branch lain |
| Cakupan | Commit yang dipilih | Mengintegrasikan riwayat branch | Commit pada branch yang di-rebase |
| Riwayat | Membuat commit hasil penerapan perubahan | Mempertahankan riwayat dan dapat membuat merge commit | Menulis ulang riwayat commit yang diterapkan kembali |
| Commit hash | Commit hasil Cherry-Pick memiliki hash baru | Commit asli dipertahankan | Commit hasil Rebase memiliki hash baru |
| Use case | Mengambil hotfix tertentu | Menggabungkan feature branch | Memperbarui feature branch dengan riwayat linear |

[Tambahan]

Contoh sederhana pemilihan metode:

- Butuh satu hotfix dari branch lain: Cherry-Pick.
- Butuh menggabungkan seluruh pekerjaan branch: Merge.
- Butuh menyusun ulang commit feature branch di atas branch utama: Rebase.

## 6. Alur Kerja Cherry-Picking

```mermaid
flowchart TD
    A["Feature Branch Sarah"] --> B["Memiliki Beberapa Commit"]
    B --> C["Identifikasi Commit Penting"]
    C --> D["Ambil Commit Hash"]
    D --> E["Berpindah ke Master"]
    E --> F["git cherry-pick COMMIT_HASH"]
    F --> G["Perubahan Commit Diterapkan"]
    G --> H["Verifikasi Commit History"]
```

Cara membaca diagram:

1. Branch Sarah memiliki beberapa commit.
2. Developer mengidentifikasi commit yang dibutuhkan.
3. Developer mengambil commit hash.
4. Developer berpindah ke branch tujuan.
5. Developer menjalankan Cherry-Pick.
6. Perubahan dari commit terpilih diterapkan pada branch tujuan.

## 7. Cheat Sheet Command

```bash
# Melihat branch yang tersedia
git branch

# Melihat branch yang sedang digunakan
git branch --show-current

# Melihat seluruh commit history
git log --oneline --graph --all

# Melihat commit dari branch sarah
git log sarah --oneline

# Melihat detail commit tertentu
git show COMMIT_HASH

# Berpindah ke branch tujuan
git switch master

# Mengambil perubahan dari commit tertentu
git cherry-pick COMMIT_HASH

# Memeriksa hasil perubahan
git status

# Memeriksa commit history setelah Cherry-Pick
git log --oneline --graph --all
```

## 8. Penerapan di Production

### Skenario: Mengambil Hotfix dari Feature Branch

Misalnya tim DevOps mengelola aplikasi yang memiliki dua branch:

- `main`: branch utama yang digunakan untuk deployment.
- `feature/payment`: branch untuk pengembangan fitur pembayaran.

Developer menemukan bug penting dan memperbaikinya pada branch `feature/payment`.

Namun, branch tersebut masih memiliki beberapa perubahan lain yang belum siap untuk production.

Tim hanya ingin mengambil commit yang berisi perbaikan bug.

Dengan Cherry-Picking, tim dapat menerapkan commit perbaikan tersebut ke branch utama tanpa menggabungkan seluruh pekerjaan fitur pembayaran.

### Contoh Workflow

```bash
# Melihat commit pada feature branch
git log feature/payment --oneline

# Mengambil commit hash yang berisi hotfix
# Berpindah ke branch utama
git switch main

# Menerapkan hotfix tertentu
git cherry-pick COMMIT_HASH

# Memverifikasi hasil
git log --oneline
git status
```

### Manfaat dalam Workflow DevOps

- Mengambil hotfix tertentu tanpa menggabungkan seluruh feature branch.
- Memisahkan perubahan yang sudah siap dengan perubahan yang masih dikembangkan.
- Membantu mengintegrasikan perbaikan secara lebih terarah.
- Mengurangi kebutuhan untuk menggabungkan pekerjaan yang belum selesai.

> [!IMPORTANT]
> Cherry-Picking tidak otomatis menjamin perubahan aman untuk production. Perubahan tetap perlu diuji dan melalui proses review serta deployment yang sesuai.

## 9. Perbandingan dengan Alternatif

| Pendekatan | Kelebihan | Kekurangan | Use Case |
|---|---|---|---|
| Cherry-Pick | Mengambil perubahan spesifik | Dapat membuat duplikasi perubahan jika digunakan berulang tanpa perencanaan | Mengambil hotfix tertentu |
| Merge | Menggabungkan perubahan branch secara keseluruhan | Dapat membawa perubahan lain yang belum dibutuhkan | Menggabungkan feature branch |
| Rebase | Menghasilkan riwayat yang lebih linear | Menulis ulang commit history | Memperbarui feature branch |

## 10. Troubleshooting dan Catatan Penting

| Kondisi | Penjelasan |
|---|---|
| Commit hash tidak ditemukan | Hash yang digunakan salah atau commit tidak tersedia pada repository |
| Cherry-Pick berhasil | Perubahan dari commit terpilih sudah diterapkan |
| Cherry-Pick mengalami konflik | Perubahan commit bertentangan dengan kondisi branch tujuan |
| Perubahan lain tidak ikut diambil | Normal, karena Cherry-Pick hanya menerapkan commit yang dipilih |
| Commit history memiliki commit baru | Normal, karena Git membuat commit hasil penerapan perubahan |

### Best Practices

[Dokumentasi]

- Pastikan branch tujuan sudah diperbarui.
- Pastikan commit hash yang dipilih benar.
- Pahami perubahan yang akan diterapkan sebelum melakukan Cherry-Pick.

[Tambahan]

- Periksa commit menggunakan `git show` sebelum mengambilnya.
- Jalankan pengujian setelah Cherry-Pick.
- Hindari mengambil commit yang sama berulang kali tanpa memahami riwayatnya.
- Koordinasikan Cherry-Pick dengan tim agar tidak menimbulkan duplikasi perubahan.

## 11. Konsep yang Belum Dibahas dalam Materi

| Konsep | Keterangan |
|---|---|
| Cherry-Pick Conflict | Tidak dibahas di materi ini |
| `git cherry-pick --continue` | Tidak dibahas di materi ini |
| `git cherry-pick --abort` | Tidak dibahas di materi ini |
| Cherry-Picking Multiple Commits | Tidak dibahas di materi ini |
| Cherry-Picking Range of Commits | Tidak dibahas di materi ini |
| Cherry-Picking dengan `--no-commit` | Tidak dibahas di materi ini |
| Cherry-Picking Merge Commit | Tidak dibahas di materi ini |

## 12. Relevansi untuk Cloud / DevOps Engineer

Cherry-Picking dapat membantu dalam pengelolaan perubahan pada repository yang digunakan untuk:

- Application source code.
- Infrastructure as Code.
- Kubernetes manifests.
- Helm charts.
- CI/CD pipeline.
- Configuration management.

Contoh penggunaan yang relevan adalah mengambil satu commit perbaikan konfigurasi Kubernetes dari feature branch ke branch yang digunakan untuk deployment, tanpa menggabungkan seluruh perubahan yang belum siap.

## 13. Glossary

| Istilah | Pengertian |
|---|---|
| Cherry-Picking | Mengambil perubahan dari commit tertentu ke branch lain |
| Source Branch | Branch asal commit yang ingin diambil |
| Target Branch | Branch tujuan penerapan commit |
| Commit Hash | Identifier unik sebuah commit |
| Feature Branch | Branch untuk pengembangan fitur |
| Hotfix | Perbaikan cepat untuk masalah tertentu |
| Merge | Menggabungkan perubahan branch |
| Rebase | Menerapkan kembali commit di atas branch lain |

## 14. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Cherry-Picking memungkinkan pengambilan perubahan dari commit tertentu.
2. Cherry-Picking tidak menggabungkan seluruh perubahan dari source branch.
3. Commit hash digunakan untuk menentukan perubahan yang ingin diterapkan.
4. Branch tujuan harus dipilih sebelum menjalankan Cherry-Pick.
5. Teknik ini berguna ketika hanya satu perubahan penting yang dibutuhkan dari branch lain.

## 15. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa yang dimaksud dengan Git Cherry-Picking?
2. Mengapa developer menggunakan Cherry-Picking daripada Merge?
3. Apa fungsi commit hash dalam proses Cherry-Picking?
4. Apa yang terjadi ketika menjalankan `git cherry-pick aaba5` pada branch `master`?
5. Apa perbedaan Cherry-Pick dan Merge?
6. Mengapa branch tujuan perlu diperbarui sebelum melakukan Cherry-Picking?

## 16. Technical Interview Simulation

**Question 1**

Jelaskan apa itu Git Cherry-Picking dan kapan kamu akan menggunakannya dalam workflow pengembangan aplikasi.

**Question 2**

Kamu sedang bekerja pada branch `main`. Ada satu commit hotfix pada branch `feature/payment` yang perlu segera diterapkan. Bagaimana kamu melakukannya tanpa menggabungkan seluruh branch?

**Question 3**

Apa perbedaan Cherry-Pick, Merge, dan Rebase dari sisi perubahan serta commit history?

## 17. Mini Lab — Simulasi Cherry-Picking

**Objective:** Mengambil satu commit tertentu dari branch `sarah` ke branch `master`.

### Membuat Repository

```bash
mkdir git-cherry-pick-practice
cd git-cherry-pick-practice
git init
git branch -M master
```

Buat file awal:

```bash
echo "Initial project" > story.txt
git add story.txt
git commit -m "Initial project"
```

### Membuat Branch Sarah

```bash
git switch -c sarah
```

Buat beberapa commit:

```bash
echo "First story" >> story.txt
git add story.txt
git commit -m "Add first story"

echo "Second story" >> story.txt
git add story.txt
git commit -m "Add second story"

echo "Third story" >> story.txt
git add story.txt
git commit -m "Add third story"
```

### Memeriksa Commit

```bash
git log --oneline
```

Identifikasi commit `Add first story`.

### Melakukan Cherry-Pick

Kembali ke master:

```bash
git switch master
```

Ambil commit hash dari `Add first story`:

```bash
git cherry-pick COMMIT_HASH
```

Ganti `COMMIT_HASH` dengan hash commit yang sebenarnya.

### Verifikasi

```bash
git log --oneline --graph --all
git show HEAD
cat story.txt
```

### Expected Result

- Branch `master` mendapatkan perubahan `Add first story`.
- Perubahan `Add second story` dan `Add third story` tidak ikut diterapkan.
- Branch `sarah` tetap memiliki seluruh commit aslinya.

### Pertanyaan Eksperimen

1. Mengapa hanya perubahan `Add first story` yang muncul pada master?
2. Apakah commit `Add second story` ikut diambil?
3. Apa perbedaan riwayat commit pada branch Sarah dan master?
4. Mengapa Cherry-Pick menghasilkan commit baru?

> [!WARNING]
> Gunakan repository lokal khusus latihan agar tidak mengubah repository pekerjaan atau branch production.

## 18. Checklist

- [ ] Memahami pengertian Cherry-Picking.
- [ ] Memahami fungsi commit hash.
- [ ] Memahami source branch dan target branch.
- [ ] Memahami perbedaan Cherry-Pick dan Merge.
- [ ] Memahami perbedaan Cherry-Pick dan Rebase.
- [ ] Memahami workflow mengambil satu commit.
- [ ] Menyelesaikan Knowledge Check.
- [ ] Menjawab Technical Interview Simulation.
- [ ] Menyelesaikan Mini Lab.

## 19. Referensi

- KodeKloud — Git for Beginners: Cherry Picking
- Git Documentation: https://git-scm.com/doc
- Git Cherry-Pick: https://git-scm.com/docs/git-cherry-pick
