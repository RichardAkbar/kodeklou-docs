
# Pull Requests

> **Level:** Beginner  
> **Category:** Git & GitHub Collaboration  
> **Course:** KodeKloud — Git for Beginners  
> **Topic:** Pull Requests (PR)

## 1. TL;DR

- Pull Request (PR) digunakan untuk mengajukan perubahan dari satu branch ke branch lain.
- Developer melakukan `git push` untuk mengirim perubahan ke GitHub.
- Setelah perubahan tersedia di GitHub, developer membuat Pull Request.
- Team members dapat melakukan review, memberikan komentar, dan menyetujui perubahan.
- Setelah disetujui, perubahan dapat di-merge ke branch tujuan melalui GitHub.

## 2. Prasyarat

Sebelum mempelajari Pull Requests, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat menyimpan project dan riwayat perubahan |
| Branch | Jalur pengembangan yang terpisah |
| Remote Repository | Repository yang tersimpan di platform seperti GitHub |
| Git Push | Mengirim commit lokal ke remote repository |
| Git Merge | Menggabungkan perubahan dari satu branch ke branch lain |
| GitHub | Platform untuk hosting repository dan kolaborasi |

## 3. Konsep Inti

### 3.1 Apa Itu Pull Request?

Pull Request (PR) adalah mekanisme untuk mengajukan perubahan dari satu branch ke branch lainnya melalui platform seperti GitHub.

Dalam kolaborasi tim, developer biasanya tidak langsung menggabungkan perubahan ke branch utama. Sebaliknya, developer membuat Pull Request agar anggota tim lain dapat memeriksa perubahan terlebih dahulu.

Contoh:

- `master` — branch utama.
- `feature` — branch tempat developer mengembangkan fitur baru.

Developer mengerjakan perubahan di branch `feature`, kemudian mengajukan Pull Request untuk menggabungkannya ke `master`.

**Tujuan Pull Request:**

1. Memungkinkan code review.
2. Memberikan kesempatan kepada tim untuk berdiskusi.
3. Memeriksa perubahan sebelum digabungkan.
4. Menjaga kualitas kode.
5. Menyediakan riwayat kolaborasi dan keputusan penggabungan.

### 3.2 Workflow Pull Request

Pull Request melibatkan beberapa tahapan:

| Tahap | Aktivitas |
|---|---|
| 1 | Developer membuat perubahan di feature branch |
| 2 | Developer melakukan commit |
| 3 | Developer melakukan push ke GitHub |
| 4 | Developer membuat Pull Request |
| 5 | Team members melakukan review |
| 6 | Perubahan disetujui |
| 7 | Pull Request di-merge ke branch tujuan |

### 3.3 Source Branch dan Target Branch

Dalam Pull Request, terdapat dua branch penting.

| Istilah | Penjelasan | Contoh |
|---|---|---|
| Source Branch | Branch yang berisi perubahan yang diajukan | `feature` |
| Target Branch | Branch tujuan tempat perubahan akan digabungkan | `master` |

Contoh:

```text
feature  ──────────────┐
                       │
                       ▼
                    Pull Request
                       │
                       ▼
master  ◄──────────────┘
```

Pada contoh tersebut, perubahan dari `feature` diajukan untuk digabungkan ke `master`.

## 4. Diagram Workflow

```mermaid
flowchart TD
    A["Developer membuat perubahan"] --> B["Commit changes"]
    B --> C["git push origin feature"]
    C --> D["Feature branch tersedia di GitHub"]
    D --> E["Create Pull Request"]
    E --> F["Code Review"]
    F --> G{"Approved?"}
    G -->|No| H["Developer melakukan perbaikan"]
    H --> B
    G -->|Yes| I["Merge Pull Request"]
    I --> J["Perubahan masuk ke master"]
```

**Cara membaca diagram:**

1. Developer mengembangkan fitur di branch terpisah.
2. Perubahan disimpan dalam commit.
3. Commit dikirim ke GitHub.
4. Developer mengajukan Pull Request.
5. Tim memeriksa perubahan.
6. Jika belum disetujui, developer memperbaiki perubahan.
7. Jika disetujui, perubahan di-merge ke branch tujuan.

## 5. Cara Kerja Pull Request

### 5.1 Push Changes to GitHub

Sebelum membuat Pull Request, developer harus mengirim perubahan terbaru ke remote repository.

Contoh dari materi:

```bash
git push origin feature
```

Penjelasan:

| Bagian | Fungsi |
|---|---|
| `git push` | Mengirim commit ke remote repository |
| `origin` | Nama remote repository |
| `feature` | Branch yang akan dikirim |

Contoh lainnya dari dokumentasi:

```bash
git push origin sarah
```

Perbedaan nama `feature` dan `sarah` hanya merupakan contoh nama branch. Keduanya menunjukkan prinsip yang sama: push branch yang sedang digunakan ke remote.

Setelah push berhasil, branch tersebut tersedia di GitHub.

### 5.2 Create Pull Request

Setelah push, buka repository di GitHub.

Langkah-langkah:

1. Buka repository di GitHub.
2. Pilih menu **Pull requests** di bagian navigasi.
3. Klik **New pull request** atau tombol yang tersedia.
4. Pilih source branch.
5. Pilih target branch.
6. Periksa perubahan yang ditampilkan.
7. Klik **Create pull request**.

Contoh:

```text
base: master
compare: feature
```

Artinya perubahan dari `feature` akan diajukan untuk digabungkan ke `master`.

### 5.3 Review Changes

Sebelum Pull Request di-merge, anggota tim dapat memeriksa perubahan.

Informasi yang dapat ditambahkan pada Pull Request:

| Informasi | Fungsi |
|---|---|
| Title | Menjelaskan tujuan perubahan |
| Description | Memberikan detail perubahan |
| Labels | Mengategorikan Pull Request |
| Reviewers | Menentukan anggota tim yang melakukan review |
| Assignees | Menentukan orang yang bertanggung jawab terhadap Pull Request |

Reviewer dapat:

- Memeriksa perubahan kode.
- Memberikan komentar.
- Meminta perbaikan.
- Menyetujui perubahan.

### 5.4 Merge Pull Request

Jika perubahan sudah disetujui, Pull Request dapat di-merge.

Langkah-langkah:

1. Buka Pull Request.
2. Periksa status review.
3. Pastikan perubahan siap digabungkan.
4. Klik **Merge pull request**.
5. Konfirmasi proses merge jika diminta.

Setelah merge berhasil, perubahan dari source branch masuk ke target branch.

**Poin penting dari materi:**

Proses merge dapat dilakukan langsung di GitHub. Developer tidak harus melakukan checkout ke branch `master` secara lokal untuk menjalankan merge tersebut.

## 6. Cheat Sheet Command

```bash
# Melihat branch lokal
git branch

# Melihat seluruh branch lokal dan remote-tracking
git branch -a

# Berpindah ke feature branch
git switch feature

# Melihat status perubahan
git status

# Membuat commit
git add .
git commit -m "Add new feature"

# Mengirim feature branch ke GitHub
git push origin feature

# Melihat remote repository
git remote -v

# Memeriksa commit history
git log --oneline
```

> [!NOTE]
> Command untuk membuat dan melakukan merge Pull Request melalui GitHub dilakukan menggunakan antarmuka GitHub pada materi ini, bukan melalui command Git lokal.

## 7. Hands-on Lab

**Skenario:** Kamu adalah developer yang mengembangkan fitur baru pada sebuah project. Perubahan harus dikirim ke GitHub dan diajukan melalui Pull Request agar dapat diperiksa oleh anggota tim.

Gambaran aktivitas:

1. Membuat feature branch.
2. Membuat perubahan.
3. Melakukan commit.
4. Push branch ke GitHub.
5. Membuat Pull Request.
6. Melakukan review.
7. Merge Pull Request.

Detail praktik akan dibuat pada sesi Hands-on Lab setelah materi teori selesai dipelajari.

## 8. Penerapan di Production

Pull Request merupakan bagian penting dari software development workflow, khususnya dalam tim DevOps dan software engineering.

Contoh workflow pada tim:

- Developer mengembangkan fitur pada feature branch.
- Developer mengirim perubahan ke GitHub.
- Pull Request dibuat untuk meminta code review.
- Reviewer memeriksa kode dan memberikan feedback.
- Automated tests dan CI pipeline dapat dijalankan.
- Setelah persyaratan terpenuhi, perubahan di-merge ke branch utama.

### Contoh dalam CI/CD

```mermaid
flowchart TD
    A["Developer Push Feature Branch"] --> B["Create Pull Request"]
    B --> C["CI Pipeline"]
    C --> D["Automated Tests"]
    D --> E{"Checks Passed?"}
    E -->|No| F["Fix Code"]
    F --> A
    E -->|Yes| G["Code Review"]
    G --> H["Merge to Main"]
    H --> I["Build and Deploy Pipeline"]
```

[Tambahan] Dalam praktik industri, Pull Request dapat diintegrasikan dengan:

- Jenkins.
- GitHub Actions.
- GitLab CI/CD.
- SonarQube.
- Trivy.
- Automated testing tools.

Integrasi tersebut memungkinkan tim menjalankan pemeriksaan otomatis sebelum perubahan digabungkan.

## 9. Perbandingan dengan Alternatif

| Approach | Kelebihan | Kekurangan | Use Case |
|---|---|---|---|
| Direct Merge | Proses sederhana dan cepat | Review dapat terlewat | Project pribadi atau perubahan sederhana |
| Pull Request | Mendukung review dan diskusi | Membutuhkan waktu tambahan | Kolaborasi tim |
| GitHub Pull Request with CI | Review dan pemeriksaan otomatis | Membutuhkan konfigurasi tambahan | Production software development |

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Branch tidak muncul di GitHub | Branch belum di-push | Jalankan `git push origin branch-name` |
| Pull Request tidak menampilkan perubahan | Source dan target branch salah atau tidak ada commit baru | Periksa branch yang dipilih |
| Tidak dapat merge | Terjadi merge conflict | Selesaikan conflict sebelum merge |
| Tidak dapat melakukan merge di GitHub | Tidak memiliki permission | Minta bantuan anggota tim yang memiliki akses |
| Review belum selesai | Reviewer belum memberikan persetujuan | Tunggu review atau koordinasikan dengan reviewer |

## 11. Glossary

| Term | Definition |
|---|---|
| Pull Request (PR) | Pengajuan perubahan dari satu branch ke branch lainnya |
| Source Branch | Branch yang berisi perubahan yang diajukan |
| Target Branch | Branch tujuan penggabungan |
| Code Review | Proses pemeriksaan kode oleh developer lain |
| Reviewer | Orang yang memeriksa Pull Request |
| Assignee | Orang yang ditugaskan menangani Pull Request |
| Labels | Penanda kategori Pull Request |
| Merge | Proses menggabungkan perubahan antar-branch |
| Feature Branch | Branch khusus untuk mengembangkan fitur |
| CI Pipeline | Proses otomatis untuk membangun dan menguji perubahan kode |

## 12. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

- Pull Request digunakan untuk mengajukan perubahan sebelum digabungkan ke branch utama.
- Perubahan harus di-push ke remote branch sebelum diajukan melalui Pull Request.
- Pull Request memungkinkan anggota tim melakukan code review.
- Reviewer dapat memberikan komentar dan meminta perbaikan.
- Merge Pull Request dapat dilakukan langsung melalui GitHub.
- Permission diperlukan untuk melakukan merge sesuai aturan repository.

## 13. Checklist

- [ ] Memahami pengertian Pull Request.
- [ ] Memahami alasan penggunaan Pull Request.
- [ ] Memahami source branch dan target branch.
- [ ] Memahami `git push origin branch-name`.
- [ ] Memahami cara membuat Pull Request di GitHub.
- [ ] Memahami fungsi title, description, labels, reviewers, dan assignees.
- [ ] Memahami proses code review.
- [ ] Memahami proses merge Pull Request.
- [ ] Memahami pentingnya permission dalam kolaborasi tim.
- [ ] Memahami hubungan Pull Request dengan CI/CD.

## 14. Referensi

- KodeKloud — Git for Beginners: Pull Requests
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/11e3e56d-e32d-4594-981f-0d66d8380fe0

- KodeKloud — Practice Lab
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/180214d6-c269-41dc-87e8-753a0b852823
