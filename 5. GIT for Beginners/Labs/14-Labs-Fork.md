
# Lab: GitHub Fork Workflow — Contributing to an Open Source Project

> **Level:** Beginner – Intermediate  
> **Durasi:** 60–90 menit  
> **Environment:** Windows PowerShell, Git, GitHub  
> **Topik terkait:** Git Remote, Branching, Commit, Push, Pull Request, Upstream

---

## 1. Tujuan

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Memahami perbedaan Fork dan Clone.
- Membuat Fork dari repository original di GitHub.
- Melakukan Clone terhadap repository hasil Fork.
- Menghubungkan repository original menggunakan remote `upstream`.
- Membuat branch untuk perubahan.
- Melakukan perubahan file, commit, dan push ke repository Fork.
- Membuat Pull Request ke repository original.
- Memahami cara memperbarui Fork dari repository original.

## 2. Skenario

Kamu merupakan seorang developer yang ingin berkontribusi pada sebuah proyek Open Source di GitHub.

Namun, kamu tidak memiliki akses untuk melakukan push langsung ke repository original.

Untuk mengatasi hal tersebut, kamu akan menggunakan Fork Workflow.

Alur pekerjaan:

1. Fork repository original ke akun GitHub pribadi.
2. Clone repository hasil Fork ke komputer lokal.
3. Menghubungkan repository original sebagai `upstream`.
4. Membuat branch baru.
5. Melakukan perubahan dokumentasi.
6. Commit dan push perubahan ke repository Fork.
7. Membuat Pull Request ke repository original.
8. Memahami proses sinkronisasi Fork.

## 3. Arsitektur

```mermaid
flowchart TD
    A["Original Repository"] -->|"Fork"| B["Personal GitHub Fork"]
    B -->|"Clone"| C["Local Repository"]
    C --> D["Create Feature Branch"]
    D --> E["Modify Files"]
    E --> F["Commit Changes"]
    F -->|"Push"| B
    B -->|"Pull Request"| A
    A --> G["Review by Maintainer"]
    G --> H["Merge Pull Request"]
```

## 4. Prasyarat

Pastikan kamu sudah memiliki:

- Akun GitHub.
- Git terinstal di Windows.
- Git sudah dikonfigurasi.
- Windows PowerShell.
- Koneksi internet.

Periksa Git:

```powershell
git --version
```

Periksa konfigurasi Git:

```powershell
git config --global user.name
git config --global user.email
```

> [!NOTE]
> Gunakan repository publik yang mengizinkan Fork. Untuk latihan ini, tentukan satu repository Open Source yang ingin kamu jadikan target kontribusi.

---

## Task 1 — Memilih Repository Original

**Objective:** Menentukan repository original yang akan digunakan untuk latihan Fork Workflow.

### Steps

1. Buka GitHub.
2. Cari repository Open Source yang ingin kamu gunakan.
3. Buka halaman repository tersebut.
4. Periksa apakah repository menyediakan fitur Fork.
5. Catat URL repository original.

Contoh format URL:

```text
https://github.com/OWNER/REPOSITORY
```

Ganti `OWNER` dan `REPOSITORY` dengan informasi repository yang kamu pilih.

### Verification

Pastikan kamu sudah mengetahui:

- Nama repository.
- Pemilik repository original.
- URL repository original.
- Repository dapat di-Fork.

### Expected Result

Kamu memiliki satu repository original yang siap digunakan untuk latihan.

### Screenshot

Ambil screenshot halaman utama repository original.

**Bagian yang harus terlihat:**
- Nama repository.
- Nama pemilik repository.
- Tombol Fork.
- Deskripsi repository jika tersedia.

<details>
<summary>Hint</summary>

Pilih repository publik yang sederhana dan memiliki dokumentasi README agar perubahan yang dilakukan mudah diamati.

</details>

---

## Task 2 — Membuat Fork Repository

**Objective:** Membuat salinan repository original ke akun GitHub pribadi.

### Steps

1. Buka halaman repository original.
2. Klik tombol **Fork**.
3. Pilih akun GitHub pribadi sebagai Owner.
4. Isi nama repository jika ingin mengubah namanya.
5. Klik **Create Fork**.
6. Tunggu sampai GitHub selesai membuat Fork.

### Verification

Buka repository hasil Fork.

Perhatikan URL repository.

Repository original:

```text
https://github.com/OWNER/REPOSITORY
```

Repository Fork:

```text
https://github.com/USERNAME/REPOSITORY
```

Pastikan repository hasil Fork berada di akun GitHub pribadi.

### Expected Result

Repository original berhasil disalin ke akun GitHub pribadi.

### Screenshot

Ambil screenshot halaman repository hasil Fork.

**Bagian yang harus terlihat:**
- Nama repository.
- Username akun pribadi sebagai Owner.
- Keterangan `forked from`.
- File dan struktur repository.

<details>
<summary>Hint</summary>

Fork membuat repository baru di akun GitHub kamu. Fork bukan sekadar menyalin file ke komputer lokal.

</details>

---

## Task 3 — Clone Repository Fork ke Komputer Lokal

**Objective:** Mengunduh repository hasil Fork ke komputer lokal.

### Steps

1. Buka repository hasil Fork.
2. Klik tombol **Code**.
3. Salin URL HTTPS.
4. Buka Windows PowerShell.
5. Tentukan direktori untuk menyimpan project.

Contoh:

```powershell
cd $HOME\Documents
```

Clone repository:

```powershell
git clone https://github.com/USERNAME/REPOSITORY.git
```

Masuk ke direktori repository:

```powershell
cd REPOSITORY
```

Periksa isi repository:

```powershell
ls
```

Periksa status Git:

```powershell
git status
```

Periksa remote:

```powershell
git remote -v
```

### Verification

Pastikan repository berhasil di-clone dan remote `origin` mengarah ke akun GitHub pribadi.

Contoh:

```text
origin  https://github.com/USERNAME/REPOSITORY.git (fetch)
origin  https://github.com/USERNAME/REPOSITORY.git (push)
```

### Expected Result

Repository Fork tersedia di komputer lokal dan terhubung melalui remote `origin`.

### Screenshot

Ambil screenshot PowerShell yang memperlihatkan:

- Perintah `git clone`.
- Direktori repository.
- Hasil `git status`.
- Hasil `git remote -v`.

<details>
<summary>Hint</summary>

`origin` secara default merupakan nama remote untuk repository yang kamu Clone. Dalam workflow ini, `origin` seharusnya mengarah ke Fork milikmu.

</details>

---

## Task 4 — Menghubungkan Repository Original sebagai Upstream

**Objective:** Menghubungkan repository original agar perubahan dari repository sumber dapat diambil ke repository Fork.

### Steps

Tambahkan remote `upstream`:

```powershell
git remote add upstream https://github.com/OWNER/REPOSITORY.git
```

Ganti URL dengan URL repository original yang kamu pilih pada Task 1.

Periksa seluruh remote:

```powershell
git remote -v
```

Ambil informasi terbaru dari repository original:

```powershell
git fetch upstream
```

### Verification

Pastikan terdapat dua remote:

```text
origin
upstream
```

Perbedaannya:

| Remote | Fungsi |
|---|---|
| origin | Repository Fork milikmu |
| upstream | Repository original |

### Expected Result

Repository lokal terhubung ke repository Fork dan repository original.

### Screenshot

Ambil screenshot hasil:

```powershell
git remote -v
git fetch upstream
```

Pastikan nama `origin` dan `upstream` terlihat.

<details>
<summary>Hint</summary>

Jika `git remote add upstream` menampilkan error bahwa remote sudah ada, periksa konfigurasi dengan:

```powershell
git remote -v
```

Jangan langsung menghapus remote sebelum memeriksa URL-nya.

</details>

---

## Task 5 — Membuat Feature Branch

**Objective:** Membuat branch terpisah untuk mengembangkan perubahan tanpa mengubah branch utama secara langsung.

### Steps

Periksa branch saat ini:

```powershell
git branch
```

Periksa nama branch default repository:

```powershell
git branch -r
```

Pastikan kamu berada pada branch utama yang sesuai, misalnya `main`.

Buat feature branch:

```powershell
git switch -c docs/add-contributor-note
```

Periksa branch:

```powershell
git branch
```

### Verification

Pastikan branch aktif adalah:

```text
docs/add-contributor-note
```

### Expected Result

Feature branch berhasil dibuat dan menjadi branch aktif.

### Screenshot

Ambil screenshot terminal yang menunjukkan:

- Perintah `git switch -c`.
- Hasil `git branch`.
- Tanda `*` pada feature branch.

<details>
<summary>Hint</summary>

Gunakan branch terpisah untuk setiap pekerjaan atau fitur. Hindari melakukan perubahan langsung pada branch utama.

</details>

---

## Task 6 — Melakukan Perubahan dan Commit

**Objective:** Membuat perubahan dokumentasi sebagai kontribusi terhadap repository Open Source.

### Steps

1. Periksa file yang tersedia:

```powershell
ls
```

2. Buat file baru bernama `CONTRIBUTOR-NOTE.md`:

```powershell
@"
# Contributor Note

This file was added as part of a GitHub Fork Workflow practice.

## Contribution

I practiced creating a fork, working on a feature branch,
and preparing changes for a Pull Request.

## Purpose

To understand how developers contribute to open source projects
without having direct write access to the original repository.
"@ | Set-Content -Encoding utf8 CONTRIBUTOR-NOTE.md
```

3. Periksa file:

```powershell
Get-Content CONTRIBUTOR-NOTE.md
```

4. Periksa perubahan:

```powershell
git status
```

5. Tambahkan file ke staging area:

```powershell
git add CONTRIBUTOR-NOTE.md
```

6. Periksa staging area:

```powershell
git status
```

7. Buat commit:

```powershell
git commit -m "docs: add contributor practice note"
```

8. Periksa riwayat commit:

```powershell
git log --oneline -3
```

### Verification

Pastikan commit berhasil dibuat dan file baru tercatat dalam commit.

### Expected Result

Feature branch memiliki satu commit baru berisi file `CONTRIBUTOR-NOTE.md`.

### Screenshot

Ambil screenshot terminal yang memperlihatkan:

- Pembuatan file.
- `git status`.
- `git add`.
- `git commit`.
- `git log --oneline`.

<details>
<summary>Hint</summary>

Commit menyimpan perubahan di repository lokal. Perubahan tersebut belum otomatis muncul di GitHub sebelum kamu melakukan push.

</details>

---

## Task 7 — Push Feature Branch ke Repository Fork

**Objective:** Mengirim feature branch dari komputer lokal ke repository Fork di GitHub.

### Steps

Push branch:

```powershell
git push -u origin docs/add-contributor-note
```

Periksa branch pada GitHub:

1. Buka repository Fork.
2. Klik menu branch.
3. Cari `docs/add-contributor-note`.
4. Buka branch tersebut.
5. Pastikan file `CONTRIBUTOR-NOTE.md` tersedia.

### Verification

Periksa status lokal:

```powershell
git status
```

Pastikan branch sudah terhubung dengan remote tracking branch dan tidak ada perubahan yang belum di-commit.

### Expected Result

Feature branch dan file kontribusi berhasil dikirim ke repository Fork.

### Screenshot

Ambil screenshot:

- Terminal setelah `git push`.
- Halaman GitHub yang menampilkan feature branch.
- File `CONTRIBUTOR-NOTE.md` pada branch tersebut.

<details>
<summary>Hint</summary>

Gunakan `origin` karena perubahan harus dikirim ke Fork milikmu, bukan langsung ke repository original.

</details>

---

## Task 8 — Membuat Pull Request

**Objective:** Mengajukan perubahan dari repository Fork ke repository original.

### Steps

1. Buka repository Fork di GitHub.
2. Pilih branch `docs/add-contributor-note`.
3. Klik **Contribute** atau **Open pull request** jika tersedia.
4. Pastikan target Pull Request sudah benar.

Perhatikan konfigurasi:

| Field | Nilai |
|---|---|
| Base repository | Repository original |
| Base branch | Branch utama original, biasanya `main` |
| Head repository | Repository Fork milikmu |
| Compare branch | `docs/add-contributor-note` |

5. Isi judul Pull Request:

```text
docs: add contributor practice note
```

6. Isi deskripsi:

```text
## Summary

- Add CONTRIBUTOR-NOTE.md.
- Document the GitHub Fork Workflow practice.

## Purpose

This contribution demonstrates how to work through a personal
fork and submit changes to an original repository.
```

7. Klik **Create pull request**.

### Verification

Pastikan Pull Request berhasil dibuat dan menunjukkan perbandingan perubahan dari Fork menuju repository original.

### Expected Result

Pull Request berhasil diajukan dan menunggu review dari maintainer.

> [!IMPORTANT]
> Jangan menganggap Pull Request otomatis diterima. Maintainer repository original berhak melakukan review, meminta perubahan, menyetujui, atau menolak kontribusi.

### Screenshot

Ambil screenshot halaman Pull Request yang memperlihatkan:

- Judul Pull Request.
- Base repository dan branch.
- Head repository dan branch.
- Deskripsi Pull Request.
- Status Pull Request.

<details>
<summary>Hint</summary>

Pastikan arah Pull Request adalah:

`Fork milikmu → Repository original`

Jangan sampai terbalik.

</details>

---

## Task 9 — Negative Test: Mencoba Push Langsung ke Upstream

**Objective:** Memahami mengapa contributor yang tidak memiliki write permission tidak dapat melakukan push langsung ke repository original.

### Steps

Jangan mengubah remote secara permanen. Coba perintah berikut:

```powershell
git push upstream docs/add-contributor-note
```

### Verification

Jika akunmu tidak memiliki permission, GitHub akan menolak push dan menampilkan pesan error terkait permission atau authorization.

Contoh pesan yang mungkin muncul:

```text
remote: Permission to OWNER/REPOSITORY.git denied
fatal: unable to access ... The requested URL returned error: 403
```

Pesan aktual dapat berbeda tergantung autentikasi dan konfigurasi repository.

### Expected Result

Push langsung ke repository original ditolak karena akun contributor tidak memiliki izin menulis.

> [!NOTE]
> Jika push justru berhasil, berarti akunmu memiliki akses tulis ke repository original. Itu bukan kegagalan Git. Hasil ini hanya berarti skenario permission terbatas tidak berlaku pada repository yang kamu pilih.

### Screenshot

Jika push ditolak, ambil screenshot pesan error.

Jangan menampilkan token, password, atau informasi autentikasi pribadi.

<details>
<summary>Hint</summary>

Perbedaan utama workflow ini adalah contributor melakukan push ke `origin`, kemudian mengajukan Pull Request ke `upstream`.

</details>

---

## Task 10 — Memahami Sinkronisasi Fork

**Objective:** Memahami cara mengambil perubahan terbaru dari repository original.

### Steps

Ambil perubahan terbaru:

```powershell
git fetch upstream
```

Periksa branch remote:

```powershell
git branch -r
```

Periksa commit terbaru dari repository original:

```powershell
git log upstream/main --oneline -5
```

> [!NOTE]
> Jika branch utama repository original bernama `master`, gunakan `upstream/master`, bukan `upstream/main`.

Untuk memperbarui branch utama lokal ketika tidak ada perubahan lokal yang menghalangi:

```powershell
git switch main
git merge upstream/main
```

Jika ingin memperbarui Fork di GitHub:

```powershell
git push origin main
```

### Verification

Periksa riwayat commit:

```powershell
git log --oneline --graph --all -10
```

### Expected Result

Kamu memahami proses mengambil perubahan dari original dan mengirim pembaruan ke Fork.

<details>
<summary>Hint</summary>

`git fetch upstream` hanya mengambil informasi dan commit terbaru. Perintah tersebut tidak otomatis menggabungkan perubahan ke branch lokal.

</details>

---

## 5. Cleanup

Setelah semua Task selesai, kamu dapat membersihkan branch lokal jika sudah tidak dibutuhkan.

Pastikan Pull Request sudah selesai atau kamu tidak lagi memerlukan branch tersebut.

Kembali ke branch utama:

```powershell
git switch main
```

Hapus branch lokal:

```powershell
git branch -d docs/add-contributor-note
```

> [!WARNING]
> Jangan menghapus branch sebelum memastikan pekerjaan dan Pull Request tidak lagi membutuhkannya. Jika Pull Request masih dalam proses review, sebaiknya pertahankan branch.

Repository Fork di GitHub dapat tetap disimpan sebagai dokumentasi latihan.

---

## 6. Troubleshooting

| Kendala | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Repository tidak bisa di-Fork | Fork dinonaktifkan atau kebijakan organisasi membatasi Fork | Pilih repository publik lain |
| Authentication failed | Autentikasi GitHub bermasalah | Periksa metode autentikasi Git |
| Remote upstream already exists | Remote sudah pernah ditambahkan | Periksa dengan `git remote -v` |
| src refspec does not match | Nama branch tidak sesuai atau belum ada commit | Periksa `git branch` dan `git log` |
| Push rejected | Branch remote memiliki perubahan baru atau permission tidak cukup | Periksa remote dan status branch |
| Nothing to compare | Tidak ada perbedaan antara branch yang dibandingkan | Pastikan commit sudah di-push dan base/head benar |
| Pull Request tidak dapat dibuat | Repository atau branch tujuan salah | Periksa base repository dan compare branch |

---

## 7. Refleksi

Setelah menyelesaikan lab, jawab pertanyaan berikut:

1. Apa perbedaan Fork dan Clone?
2. Mengapa contributor Open Source menggunakan Fork?
3. Apa perbedaan remote `origin` dan `upstream`?
4. Mengapa perubahan dilakukan pada feature branch?
5. Mengapa Pull Request diperlukan?
6. Apa perbedaan `git fetch upstream` dan `git merge upstream/main`?
7. Mengapa push langsung ke repository original dapat ditolak?

## 8. Checklist Penyelesaian

- [ ] Memilih repository original.
- [ ] Membuat Fork di GitHub.
- [ ] Melakukan Clone repository Fork.
- [ ] Menghubungkan remote upstream.
- [ ] Membuat feature branch.
- [ ] Membuat dan mengubah file.
- [ ] Melakukan commit.
- [ ] Push branch ke Fork.
- [ ] Membuat Pull Request.
- [ ] Melakukan negative test.
- [ ] Memahami sinkronisasi Fork.
- [ ] Mengambil screenshot dokumentasi.
- [ ] Menjawab pertanyaan refleksi.

## 9. Referensi

- GitHub Docs — About Forks: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks
- GitHub Docs — About Pull Requests: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests
- Git Documentation: https://git-scm.com/docs
