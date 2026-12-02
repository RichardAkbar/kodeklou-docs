
# Final Lab: Git Workflow End-to-End

> **Level:** Beginner – Intermediate  
> **Durasi:** 2–3 jam (bertahap)  
> **Environment:** Windows PowerShell, Git, GitHub  
> **Related Course:** KodeKloud — Git for Beginners  
> **Project:** DevOps Documentation Project

## 1. Tujuan

Setelah menyelesaikan lab ini, saya mampu:

- Membuat dan mengelola Git repository.
- Memahami working directory, staging area, dan commit.
- Mengelola local repository dan remote repository.
- Menggunakan branch untuk memisahkan pekerjaan.
- Mengintegrasikan perubahan menggunakan merge dan rebase.
- Menangani merge conflict.
- Menggunakan Pull Request untuk code review.
- Membatalkan perubahan menggunakan revert dan reset.
- Menggunakan stash, reflog, dan cherry-pick.
- Memeriksa Git object menggunakan plumbing commands.

## 2. Skenario

Kamu berperan sebagai Junior DevOps Engineer yang sedang membuat dokumentasi infrastruktur untuk sebuah project.

Project dikerjakan menggunakan Git dan nantinya disimpan di GitHub.

Simulasi pekerjaan:

1. Membuat repository dokumentasi.
2. Membuat file dokumentasi dan commit.
3. Mengembangkan fitur melalui branch.
4. Mengirim perubahan ke GitHub.
5. Melakukan code review melalui Pull Request.
6. Menangani konflik antarperubahan.
7. Mengelola commit menggunakan rebase dan cherry-pick.
8. Menyimpan sementara perubahan menggunakan stash.
9. Membatalkan perubahan menggunakan reset dan revert.
10. Memeriksa riwayat repository menggunakan reflog dan Git plumbing commands.

## 3. Prasyarat

Pastikan sudah tersedia:

- Git terinstal.
- Windows PowerShell.
- Akun GitHub.
- Browser untuk membuka GitHub.
- Koneksi internet.

Periksa instalasi:

```powershell
git --version
git config --global user.name
git config --global user.email
```

Jika identitas Git belum dikonfigurasi, gunakan identitas GitHub milikmu:

```powershell
git config --global user.name "Nama Kamu"
git config --global user.email "EMAIL_GITHUB_KAMU"
```

Jangan membagikan password atau Personal Access Token dalam dokumentasi maupun screenshot.

## 4. Arsitektur Workflow

```mermaid
flowchart TD
    A["Local Repository"] --> B["Create Main Branch"]
    B --> C["Create Feature Branch"]
    C --> D["Make Changes"]
    D --> E["Commit"]
    E --> F["Push to GitHub"]
    F --> G["Pull Request"]
    G --> H["Code Review"]
    H --> I["Merge to Main"]
    I --> J["Updated Repository"]
    J --> K["Recovery and History Management"]
```

## 5. Struktur Project

Target struktur repository:

```text
git-workflow-lab/
│
├── README.md
│
├── infrastructure/
│   └── architecture.md
│
├── deployment/
│   └── deployment.md
│
└── monitoring/
    └── monitoring.md
```

## 6. Task 1 — Initialize Git Repository

### Objective

Membuat repository Git lokal sebagai tempat penyimpanan dokumentasi project.

### Steps

Buka Windows PowerShell.

Pindah ke direktori Documents:

```powershell
cd $HOME\Documents
```

Buat direktori project:

```powershell
mkdir git-workflow-lab
cd git-workflow-lab
```

Inisialisasi repository:

```powershell
git init
```

Ubah nama branch utama menjadi `main`:

```powershell
git branch -M main
```

Periksa branch aktif:

```powershell
git branch --show-current
```

Periksa status repository:

```powershell
git status
```

Periksa struktur direktori Git:

```powershell
Get-ChildItem .git -Force
```

### Verification

Pastikan:

- Repository berhasil diinisialisasi.
- Branch aktif bernama `main`.
- Direktori `.git` tersedia.
- Repository belum memiliki commit.

### Expected Output

Nama branch:

```text
main
```

Status repository:

```text
On branch main

No commits yet

nothing to commit
```

<details>
<summary>Hint Task 1</summary>

Jika perintah `git branch --show-current` belum menampilkan `main`, pastikan kamu sudah menjalankan:

```powershell
git branch -M main
```

</details>

## 7. Task 2 — Create Files and Make First Commit

### Objective

Membuat dokumentasi project dan memahami proses staging serta commit.

### Steps

Buat file README:

```powershell
@"
# Git Workflow Lab

This project demonstrates Git version control workflows.

## Objectives

- Repository management
- Branch management
- Remote collaboration
- Version history
"@ | Set-Content README.md
```

Periksa status:

```powershell
git status
```

Tambahkan file ke staging area:

```powershell
git add README.md
```

Periksa kembali:

```powershell
git status
```

Buat commit:

```powershell
git commit -m "Initial project documentation"
```

Periksa riwayat:

```powershell
git log --oneline
```

### Verification

Pastikan:

- README.md berhasil dibuat.
- File masuk staging area setelah `git add`.
- Commit berhasil dibuat.
- Git history menampilkan commit pertama.

## 8. Task 3 — Create Feature Branch

### Objective

Mengembangkan fitur dokumentasi melalui branch terpisah.

### Steps

Buat branch:

```powershell
git switch -c feature/infrastructure
```

Buat direktori dan file:

```powershell
New-Item -ItemType Directory -Force infrastructure
```

```powershell
@"
# Infrastructure Architecture

## Components

- Virtual Private Cloud
- Public Subnet
- Private Subnet
- Compute Instance
"@ | Set-Content infrastructure/architecture.md
```

Periksa branch:

```powershell
git branch
```

Periksa perubahan:

```powershell
git status
```

Commit perubahan:

```powershell
git add infrastructure/architecture.md
git commit -m "Add infrastructure architecture documentation"
```

### Verification

Pastikan branch `feature/infrastructure` aktif dan commit sudah tercatat.

## 9. Task 4 — Connect Remote Repository and Push

### Objective

Menghubungkan repository lokal ke GitHub dan mengirim perubahan.

### Steps

1. Buka GitHub.
2. Buat repository baru bernama `git-workflow-lab`.
3. Jangan tambahkan README, license, atau .gitignore karena repository lokal sudah memiliki README.
4. Salin HTTPS repository URL.

Hubungkan remote:

```powershell
git remote add origin https://github.com/USERNAME/git-workflow-lab.git
```

Periksa remote:

```powershell
git remote -v
```

Push branch utama:

```powershell
git push -u origin main
```

Push feature branch:

```powershell
git push -u origin feature/infrastructure
```

### Verification

Pastikan kedua branch tersedia di GitHub.

## 10. Task 5 — Create Pull Request and Merge

### Objective

Memahami kolaborasi menggunakan Pull Request.

### Steps

1. Buka repository di GitHub.
2. Pilih menu Pull requests.
3. Klik New pull request.
4. Pilih base branch `main`.
5. Pilih compare branch `feature/infrastructure`.
6. Buat Pull Request.
7. Periksa perubahan pada bagian Files changed.
8. Lakukan review.
9. Merge Pull Request.

Setelah merge, kembali ke PowerShell:

```powershell
git switch main
git pull origin main
```

Periksa riwayat:

```powershell
git log --oneline --graph --all
```

### Verification

Pastikan dokumentasi infrastructure sudah masuk ke branch `main`.

## 11. Task 6 — Simulate Merge Conflict

### Objective

Memahami penyebab dan penyelesaian merge conflict.

### Steps

Buat branch pertama:

```powershell
git switch -c feature/deployment
```

Buat file:

```powershell
@"
# Deployment

Deployment method: Docker
"@ | Set-Content deployment.md
```

Commit:

```powershell
git add deployment.md
git commit -m "Add deployment documentation"
```

Buat branch kedua dari `main`:

```powershell
git switch main
git switch -c feature/deployment-update
```

Buat file dengan nama yang sama tetapi isi berbeda:

```powershell
@"
# Deployment

Deployment method: Kubernetes
"@ | Set-Content deployment.md
```

Commit:

```powershell
git add deployment.md
git commit -m "Update deployment documentation"
```

Kembali ke branch pertama:

```powershell
git switch feature/deployment
```

Merge branch kedua:

```powershell
git merge feature/deployment-update
```

Periksa status dan amati pesan conflict.

### Resolve Conflict

Buka `deployment.md` menggunakan editor:

```powershell
notepad deployment.md
```

Pilih isi final yang ingin dipertahankan. Hapus conflict markers jika muncul:

```text
<<<<<<< HEAD
=======
>>>>>>> feature/deployment-update
```

Setelah selesai:

```powershell
git add deployment.md
git commit -m "Resolve deployment merge conflict"
```

### Verification

Pastikan:

- Merge conflict berhasil diselesaikan.
- File tidak lagi memiliki conflict markers.
- Commit penyelesaian conflict tercatat.

## 12. Task 7 — Practice Rebase

### Objective

Memahami bagaimana rebase mengintegrasikan perubahan dari branch lain.

### Steps

Buat branch baru dari `main`:

```powershell
git switch main
git switch -c feature/monitoring
```

Buat file:

```powershell
New-Item -ItemType Directory -Force monitoring
```

```powershell
@"
# Monitoring

Monitoring tools:

- Prometheus
- Grafana
"@ | Set-Content monitoring/monitoring.md
```

Commit:

```powershell
git add monitoring/monitoring.md
git commit -m "Add monitoring documentation"
```

Kembali ke `main` dan buat perubahan baru:

```powershell
git switch main
```

```powershell
@"
# Git Workflow Lab

This project demonstrates Git version control workflows.

## Objectives

- Repository management
- Branch management
- Remote collaboration
- Version history

## Team Workflow

Changes are reviewed before merging.
"@ | Set-Content README.md
```

```powershell
git add README.md
git commit -m "Update team workflow documentation"
```

Kembali ke feature branch:

```powershell
git switch feature/monitoring
```

Jalankan rebase:

```powershell
git rebase main
```

Periksa riwayat:

```powershell
git log --oneline --graph --all
```

### Verification

Pastikan commit feature berada di atas perubahan terbaru dari `main`.

## 13. Task 8 — Practice Stash

### Objective

Menyimpan sementara perubahan yang belum ingin di-commit.

### Steps

Buat perubahan pada README:

```powershell
Add-Content README.md "`n## Temporary Work"
```

Buat file baru:

```powershell
"Temporary monitoring configuration" | Set-Content temp-config.txt
```

Periksa status:

```powershell
git status
```

Simpan tracked dan untracked changes:

```powershell
git stash push -u -m "Temporary monitoring work"
```

Periksa stash:

```powershell
git stash list
```

Pulihkan perubahan:

```powershell
git stash pop
```

### Verification

Pastikan perubahan README dan file temporary kembali muncul.

> Catatan: `git stash` biasa tidak menyimpan untracked files. Gunakan `-u` untuk menyertakannya.

## 14. Task 9 — Practice Cherry-Pick

### Objective

Mengambil satu commit dari branch lain tanpa menggabungkan seluruh branch.

### Steps

Buat branch:

```powershell
git switch main
git switch -c feature/extra-documentation
```

Buat file:

```powershell
"Additional Git workflow notes" | Set-Content extra-notes.txt
```

Commit:

```powershell
git add extra-notes.txt
git commit -m "Add extra Git workflow notes"
```

Salin hash commit:

```powershell
git log -1 --oneline
```

Kembali ke main:

```powershell
git switch main
```

Jalankan cherry-pick menggunakan hash commit yang sudah disalin:

```powershell
git cherry-pick HASH_COMMIT
```

### Verification

Pastikan file `extra-notes.txt` tersedia di branch `main` dan commit baru tercatat.

## 15. Task 10 — Practice Revert and Reset

### Objective

Memahami perbedaan pembatalan perubahan menggunakan revert dan reset.

### Part A — Revert

Buat perubahan:

```powershell
"Temporary release note" | Set-Content release-note.txt
```

Commit:

```powershell
git add release-note.txt
git commit -m "Add temporary release note"
```

Lihat commit terakhir:

```powershell
git log -1 --oneline
```

Salin hash commit tersebut.

Batalkan commit:

```powershell
git revert HASH_COMMIT
```

Periksa riwayat:

```powershell
git log --oneline -5
```

Pastikan terdapat commit baru yang membatalkan perubahan sebelumnya.

### Part B — Soft Reset

Buat commit latihan:

```powershell
"Soft reset practice" | Set-Content reset-practice.txt
git add reset-practice.txt
git commit -m "Practice soft reset"
```

Jalankan:

```powershell
git reset --soft HEAD~1
```

Periksa:

```powershell
git status
```

Pastikan perubahan masih berada di staging area.

Kembalikan kondisi repository dengan membuat commit lagi:

```powershell
git commit -m "Restore reset practice commit"
```

### Part C — Hard Reset

> [!WARNING]
> Bagian ini hanya untuk repository latihan. Hard reset dapat membuang perubahan tracked yang belum di-commit.

Buat commit latihan:

```powershell
"Hard reset practice" | Set-Content hard-reset-practice.txt
git add hard-reset-practice.txt
git commit -m "Practice hard reset"
```

Jalankan:

```powershell
git reset --hard HEAD~1
```

Periksa:

```powershell
git status
git log --oneline -5
```

Pastikan commit latihan sudah tidak berada pada riwayat branch saat ini dan file tracked tersebut kembali ke kondisi commit sebelumnya.

## 16. Task 11 — Inspect Git Reflog

### Objective

Melihat catatan perpindahan HEAD dan mempelajari cara menemukan posisi commit sebelumnya.

### Steps

Jalankan:

```powershell
git reflog
```

Amati aktivitas seperti:

- Commit.
- Reset.
- Rebase.
- Checkout atau switch.
- Perubahan posisi HEAD lainnya.

Cari hash commit sebelum hard reset.

Periksa commit tersebut:

```powershell
git show HASH_COMMIT
```

> Jangan langsung melakukan reset atau recovery menggunakan hash yang belum diperiksa.

### Verification

Pastikan kamu dapat menemukan riwayat perpindahan HEAD dan mengidentifikasi commit yang pernah menjadi posisi HEAD.

## 17. Task 12 — Inspect Git Internals

### Objective

Memahami objek internal Git menggunakan plumbing commands.

### Steps

Periksa commit:

```powershell
git cat-file -t HEAD
git cat-file -p HEAD
```

Periksa tree:

```powershell
git cat-file -t "HEAD^{tree}"
git cat-file -p "HEAD^{tree}"
```

Periksa daftar objek:

```powershell
git count-objects -v
```

Buat file untuk percobaan blob:

```powershell
"Git object inspection" | Set-Content object-demo.txt
```

Hitung hash:

```powershell
$blobHash = git hash-object object-demo.txt
$blobHash
```

Periksa tipe objek:

```powershell
git cat-file -t $blobHash
```

Jika objek belum tersimpan, perintah tersebut dapat menghasilkan error.

Simpan objek:

```powershell
git hash-object -w object-demo.txt
```

Periksa kembali:

```powershell
git cat-file -t $blobHash
git cat-file -p $blobHash
```

### Verification

Pastikan kamu memahami:

- Commit object.
- Tree object.
- Blob object.
- Perbedaan `git hash-object` dan `git hash-object -w`.

## 18. Challenge Tambahan

Coba lakukan tanpa mengikuti instruksi langkah demi langkah:

1. Buat branch `feature/security`.
2. Tambahkan file `security.md`.
3. Buat minimal dua commit.
4. Lakukan interactive rebase untuk mengatur commit.
5. Push branch ke GitHub.
6. Buat Pull Request.
7. Review perubahan sebelum merge.

## 19. Cleanup

Jika semua latihan sudah selesai dan tidak ada data yang perlu dipertahankan:

```powershell
cd $HOME\Documents
```

Hapus direktori latihan:

```powershell
Remove-Item -Recurse -Force git-workflow-lab
```

> [!WARNING]
> Perintah cleanup menghapus seluruh direktori latihan secara permanen dari komputer lokal. Pastikan tidak ada file yang masih diperlukan.

## 20. Troubleshooting

| Masalah | Kemungkinan penyebab | Solusi |
|---|---|---|
| `git is not recognized` | Git belum terinstal atau PATH belum diperbarui | Instal Git dan buka ulang PowerShell |
| `Author identity unknown` | Identitas Git belum dikonfigurasi | Atur `user.name` dan `user.email` |
| `remote origin already exists` | Remote sudah terdaftar | Periksa `git remote -v` |
| `failed to push` | Remote memiliki commit yang belum ada secara lokal atau masalah autentikasi | Periksa remote dan sinkronkan perubahan |
| `CONFLICT` | Perubahan pada bagian file yang sama | Edit file, hapus conflict markers, lalu add dan commit |
| `nothing to commit` | Tidak ada perubahan yang perlu di-commit | Periksa `git status` |
| `pathspec did not match` | Nama file atau branch tidak ditemukan | Periksa nama dan lokasi |

## 21. Screenshot Documentation Checklist

Ambil screenshot berikut untuk dokumentasi GitHub:

- [ ] **Screenshot 1:** PowerShell setelah `git init`, tampilkan branch `main` dan direktori `.git`.
- [ ] **Screenshot 2:** `git status` setelah file masuk staging area.
- [ ] **Screenshot 3:** `git log --oneline` yang memperlihatkan commit.
- [ ] **Screenshot 4:** Daftar branch lokal.
- [ ] **Screenshot 5:** `git remote -v` dan hasil push.
- [ ] **Screenshot 6:** Pull Request di GitHub.
- [ ] **Screenshot 7:** Merge conflict sebelum diselesaikan.
- [ ] **Screenshot 8:** File setelah conflict diselesaikan.
- [ ] **Screenshot 9:** Hasil rebase dan commit graph.
- [ ] **Screenshot 10:** `git stash list` dan hasil pemulihan.
- [ ] **Screenshot 11:** Hasil cherry-pick.
- [ ] **Screenshot 12:** Perbandingan hasil revert dan reset.
- [ ] **Screenshot 13:** Output `git reflog`.
- [ ] **Screenshot 14:** Output `git cat-file` untuk commit, tree, dan blob.

Pastikan screenshot memperlihatkan perintah dan hasilnya dengan jelas. Jangan tampilkan token, password, atau informasi autentikasi.

## 22. Refleksi

Setelah menyelesaikan lab, jawab pertanyaan berikut:

1. Apa perbedaan local repository dan remote repository?
2. Kapan kamu menggunakan merge dibandingkan rebase?
3. Bagaimana cara menangani merge conflict?
4. Mengapa revert lebih aman untuk membatalkan perubahan pada branch bersama?
5. Bagaimana reflog membantu ketika commit tidak lagi terlihat dalam Git log?
6. Apa perbedaan blob, tree, dan commit object?

## 23. Final Checklist

- [ ] Initialize repository.
- [ ] Membuat file dan commit.
- [ ] Mengelola feature branch.
- [ ] Menghubungkan remote repository.
- [ ] Push dan Pull Request.
- [ ] Merge branch.
- [ ] Menyelesaikan merge conflict.
- [ ] Melakukan rebase.
- [ ] Menggunakan stash.
- [ ] Menggunakan cherry-pick.
- [ ] Menggunakan revert.
- [ ] Menggunakan soft reset dan hard reset.
- [ ] Memeriksa reflog.
- [ ] Memeriksa Git internals.
- [ ] Mengambil screenshot dokumentasi.

## 24. Referensi

- [Git Documentation](https://git-scm.com/docs)
- [GitHub Documentation](https://docs.github.com/)
- [KodeKloud — Git for Beginners](https://learn.kodekloud.com/user/courses/git-for-beginners)

---

**Lab Status:** In Progress  
**Next Action:** Complete Task 1 — Initialize Git Repository.
