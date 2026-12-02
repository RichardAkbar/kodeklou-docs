
# Fork — Contributing to Open Source Projects

> **Level:** Beginner  
> **Category:** Git & GitHub Collaboration  
> **Course:** KodeKloud — Git for Beginners  
> **Topic:** Fork

## 1. TL;DR

- Fork adalah membuat salinan independen dari repository milik orang lain ke akun GitHub kita.
- Fork memungkinkan developer berkontribusi tanpa memiliki write permission pada repository asli.
- Developer dapat melakukan eksperimen dan mengembangkan fitur tanpa memengaruhi original repository.
- Perubahan dilakukan pada branch di dalam fork milik sendiri.
- Setelah selesai, developer mengajukan Pull Request ke original repository.
- Maintainers akan melakukan review sebelum perubahan diintegrasikan.

## 2. Prasyarat

Sebelum mempelajari Fork, pahami beberapa konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat menyimpan source code dan riwayat perubahan |
| GitHub | Platform hosting Git repository |
| Branch | Jalur pengembangan yang terpisah |
| Git Push | Mengirim commit ke remote repository |
| Pull Request | Mengajukan perubahan untuk digabungkan ke branch lain |
| Code Review | Pemeriksaan perubahan oleh developer lain |
| Maintainer | Orang yang bertanggung jawab mengelola project |

## 3. Konsep Inti

### 3.1 Apa Itu Fork?

Fork adalah proses membuat salinan independen dari repository yang dimiliki oleh pengguna atau organisasi lain ke akun GitHub kita.

Contohnya:

Kamu menemukan sebuah Open Source Project di GitHub yang ingin kamu perbaiki.

Namun, kamu bukan anggota project tersebut dan tidak memiliki permission untuk melakukan push langsung ke repository aslinya.

Solusinya adalah melakukan Fork.

Dengan Fork, kamu mendapatkan repository sendiri yang berasal dari original repository.

Kamu dapat:

- Mengubah source code.
- Membuat branch baru.
- Menambahkan fitur.
- Memperbaiki bug.
- Melakukan commit dan push.
- Mengajukan Pull Request ke repository asli.

**Poin penting:** Fork tidak mengubah original repository. Perubahan dilakukan pada salinan repository milikmu.

### 3.2 Mengapa Fork Dibutuhkan?

Pada tim kecil, anggota biasanya diberikan permission untuk melakukan push langsung ke remote repository.

Namun, Open Source Project populer dapat memiliki ribuan contributor.

Tidak semua contributor tersebut merupakan anggota project atau memiliki write permission.

Jika semua orang diberikan akses untuk mengubah original repository, keamanan dan kualitas project akan sulit dikendalikan.

Fork menyediakan mekanisme kontribusi yang lebih terkontrol.

Perbandingan:

| Small Team | Open Source Project |
|---|---|
| Developer biasanya memiliki akses repository | Contributor umumnya tidak memiliki write permission |
| Dapat push ke remote repository tim | Tidak dapat push langsung ke original repository |
| Membuat branch pada repository tim | Membuat branch pada fork sendiri |
| Mengajukan PR untuk review | Mengajukan PR ke original repository |

### 3.3 Original Repository dan Forked Repository

Dalam workflow Fork, terdapat dua repository penting.

**Original Repository**

Repository asli yang dimiliki oleh project owner atau organisasi.

**Forked Repository**

Salinan independen dari original repository yang berada di akun GitHub contributor.

Contoh:

```text
Original Repository:
github.com/opensource/project

Forked Repository:
github.com/richardakbar/project
```

Original repository tetap dikelola oleh pemilik project.

Forked repository digunakan oleh contributor untuk mengembangkan perubahan.

### 3.4 Bagaimana Fork Bekerja?

Berdasarkan materi KodeKloud, workflow Fork terdiri dari empat tahap utama.

#### Step 1 — Fork the Repository

Buat salinan original repository ke akun GitHub sendiri.

Hasilnya adalah repository baru yang dapat kamu kelola.

#### Step 2 — Create a New Branch

Di dalam fork milikmu, buat branch baru untuk mengembangkan perubahan.

Contoh:

```bash
git switch -c feature/fix-documentation
```

Branch ini memisahkan pekerjaan contributor dari branch utama pada fork.

#### Step 3 — Submit a Pull Request

Setelah perubahan selesai:

1. Commit perubahan.
2. Push branch ke fork milikmu.
3. Buat Pull Request.
4. Pilih original repository sebagai tujuan Pull Request.

Maintainers original repository akan memeriksa perubahan tersebut.

#### Step 4 — Integration

Jika Pull Request disetujui, maintainers dapat menggabungkan perubahan ke original repository.

Dengan demikian, kontribusimu menjadi bagian dari project Open Source tersebut.

## 4. Diagram Fork Workflow

```mermaid
flowchart TD
    A["Original Open Source Repository"] --> B["Fork Repository"]
    B --> C["Contributor's GitHub Account"]
    C --> D["Create Feature Branch"]
    D --> E["Develop Changes"]
    E --> F["Commit Changes"]
    F --> G["Push to Fork"]
    G --> H["Create Pull Request"]
    H --> I["Original Project Maintainers"]
    I --> J{"Approved?"}
    J -->|No| K["Provide Feedback"]
    K --> E
    J -->|Yes| L["Merge into Original Repository"]
    L --> M["Contribution Integrated"]
```

**Cara membaca diagram:**

1. Contributor memilih original repository.
2. Contributor melakukan Fork.
3. GitHub membuat salinan repository di akun contributor.
4. Contributor membuat branch baru.
5. Contributor mengembangkan perubahan.
6. Perubahan di-commit dan di-push ke fork.
7. Contributor mengajukan Pull Request.
8. Maintainers melakukan review.
9. Jika disetujui, perubahan di-merge ke original repository.

## 5. Cara Kerja Fork Step by Step

### 5.1 Fork the Repository

Buka original repository di GitHub.

Contoh:

```text
https://github.com/opensource/project
```

Langkah-langkah:

1. Buka original repository.
2. Klik tombol **Fork**.
3. Pilih akun GitHub sebagai tujuan fork.
4. Konfirmasi proses fork.
5. Tunggu sampai repository selesai disalin.

Hasilnya:

```text
Original:
github.com/opensource/project

Fork:
github.com/USERNAME/project
```

### 5.2 Create a New Branch

Setelah fork tersedia, contributor dapat melakukan cloning fork ke komputer lokal.

[Tambahan] Contoh command:

```bash
git clone git@github.com:USERNAME/project.git
```

Masuk ke repository:

```bash
cd project
```

Buat feature branch:

```bash
git switch -c feature/my-contribution
```

Sekarang perubahan dapat dikerjakan pada branch tersebut.

### 5.3 Develop and Push Changes

Setelah selesai melakukan perubahan:

```bash
# Memeriksa perubahan
git status

# Menambahkan perubahan
git add .

# Membuat commit
git commit -m "Add project improvement"

# Push ke fork milik sendiri
git push -u origin feature/my-contribution
```

Pada workflow ini, `origin` biasanya menunjuk ke fork milik contributor.

### 5.4 Submit Pull Request

Setelah branch berhasil di-push:

1. Buka fork repository di GitHub.
2. Pilih menu Pull Requests.
3. Klik New Pull Request.
4. Pilih original repository sebagai base repository.
5. Pilih branch yang menjadi tujuan.
6. Pilih fork milik sendiri sebagai head repository.
7. Periksa perubahan.
8. Klik Create Pull Request.

Contoh:

```text
base repository:
opensource/project

base branch:
main

head repository:
USERNAME/project

compare branch:
feature/my-contribution
```

Artinya perubahan dari fork milik contributor akan diajukan ke branch `main` pada original repository.

### 5.5 Review and Integration

Setelah Pull Request dibuat:

- Maintainers dapat memeriksa perubahan.
- Maintainers dapat memberikan komentar.
- Contributor dapat melakukan perbaikan.
- Jika perubahan disetujui, maintainers dapat melakukan merge.

Setelah merge berhasil, kontribusi tersebut menjadi bagian dari original project.

## 6. Fork vs Clone

Fork dan Clone merupakan dua konsep berbeda.

| Aspek | Fork | Clone |
|---|---|---|
| Proses | Membuat salinan repository di akun GitHub | Mengunduh repository ke komputer lokal |
| Lokasi hasil | GitHub account | Local machine |
| Tujuan | Kontribusi pada repository yang tidak dapat diakses untuk push langsung | Mendapatkan working copy repository |
| Platform | GitHub | Git |
| Contoh | Fork repository Open Source | `git clone URL` |

**Contoh workflow:**

```text
Original Repository
        |
       Fork
        |
Contributor's GitHub Repository
        |
       Clone
        |
Local Machine
```

Fork membuat salinan repository pada akun GitHub.

Clone mengambil repository tersebut ke komputer lokal.

## 7. Cheat Sheet Command

Command berikut merupakan tambahan untuk praktik workflow Fork. Dokumentasi materi utama menjelaskan proses Fork melalui GitHub.

```bash
# Clone fork milik sendiri
git clone git@github.com:USERNAME/project.git

# Masuk ke repository
cd project

# Membuat feature branch
git switch -c feature/my-contribution

# Memeriksa perubahan
git status

# Menambahkan perubahan
git add .

# Membuat commit
git commit -m "Add project improvement"

# Push branch ke fork
git push -u origin feature/my-contribution

# Melihat remote repository
git remote -v
```

## 8. Penerapan di Production dan Open Source

Fork banyak digunakan dalam pengembangan Open Source.

Contoh skenario:

Kamu menemukan sebuah project di GitHub yang memiliki bug pada dokumentasinya.

Namun, kamu bukan anggota organisasi pemilik project tersebut.

Workflow yang dapat dilakukan:

1. Fork repository.
2. Clone fork ke komputer lokal.
3. Buat feature branch.
4. Perbaiki dokumentasi.
5. Commit perubahan.
6. Push ke fork.
7. Ajukan Pull Request ke original repository.
8. Tunggu review maintainer.
9. Jika disetujui, perubahan di-merge.

### Relevansi dengan DevOps Engineer

Fork dapat digunakan ketika:

- Berkontribusi pada Open Source DevOps tools.
- Memperbaiki dokumentasi Kubernetes.
- Mengusulkan perbaikan pada Terraform provider.
- Mengembangkan perubahan pada project Ansible.
- Mengirim perbaikan pada monitoring tools.
- Berkontribusi pada project CI/CD.

Contoh project Open Source yang menggunakan workflow kontribusi melalui GitHub:

- Kubernetes
- Terraform
- Ansible
- Prometheus
- Grafana

## 9. Menjaga Fork Tetap Up-to-Date

Materi KodeKloud juga menekankan pentingnya melakukan sinkronisasi fork dengan original repository secara berkala.

Mengapa?

Original repository dapat terus menerima perubahan dari contributor lain.

Jika fork terlalu lama tidak diperbarui, perbedaan antara fork dan original repository dapat semakin besar dan meningkatkan kemungkinan merge conflict.

[Tambahan] Salah satu pendekatan adalah menambahkan original repository sebagai remote bernama `upstream`.

```bash
# Melihat remote yang tersedia
git remote -v

# Menambahkan original repository sebagai upstream
git remote add upstream https://github.com/opensource/project.git

# Mengambil perubahan dari original repository
git fetch upstream

# Memperbarui branch main dengan upstream
git switch main
git merge upstream/main
```

Setelah itu, perubahan dapat dikirim kembali ke fork:

```bash
git push origin main
```

> [!NOTE]
> `origin` biasanya menunjuk ke fork milik contributor, sedangkan `upstream` menunjuk ke original repository. Nama remote tersebut merupakan konvensi yang umum digunakan.

## 10. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| Direct Push | Cepat dan sederhana | Membutuhkan write permission | Tim internal |
| Fork and Pull Request | Contributor tidak membutuhkan write permission ke original repository | Membutuhkan proses sinkronisasi fork | Open Source |
| Clone and Branch | Praktis jika sudah memiliki akses repository | Tidak memberikan akses push dengan sendirinya | Tim yang memiliki akses repository |

## 11. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Tidak dapat push ke original repository | Tidak memiliki write permission | Push ke fork sendiri |
| Fork tidak muncul pada akun | Proses Fork belum selesai atau salah akun | Periksa GitHub account |
| Pull Request mengarah ke repository sendiri | Base repository salah | Pilih original repository sebagai base |
| Branch tidak muncul saat membuat PR | Branch belum di-push | Jalankan `git push origin branch-name` |
| Fork tertinggal dari original | Belum melakukan sinkronisasi | Fetch dari upstream |
| Merge conflict saat sinkronisasi | Perubahan fork dan original bertentangan | Selesaikan konflik sebelum merge |

## 12. Glossary

| Term | Definition |
|---|---|
| Fork | Salinan independen repository ke akun GitHub sendiri |
| Original Repository | Repository asli milik project owner |
| Forked Repository | Repository hasil Fork milik contributor |
| Contributor | Orang yang memberikan kontribusi pada project |
| Maintainer | Orang yang mengelola dan memelihara project |
| Open Source | Software yang source code-nya tersedia untuk digunakan dan dikembangkan sesuai lisensinya |
| Pull Request | Pengajuan perubahan untuk digabungkan ke repository tujuan |
| Base Repository | Repository tujuan Pull Request |
| Head Repository | Repository sumber perubahan yang diajukan |
| Upstream | Remote yang biasanya menunjuk ke original repository |
| Origin | Remote yang biasanya menunjuk ke fork milik contributor |

## 13. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

- Fork digunakan untuk membuat salinan independen dari repository.
- Fork memungkinkan contributor berkontribusi tanpa write permission pada original repository.
- Pengembangan dilakukan pada branch di dalam fork.
- Perubahan dikirim ke fork menggunakan Git Push.
- Pull Request diajukan ke original repository.
- Maintainers melakukan review sebelum mengintegrasikan perubahan.
- Fork perlu disinkronkan dengan original repository agar tetap up-to-date.

## 14. Checklist

- [ ] Memahami pengertian Fork.
- [ ] Memahami alasan Fork digunakan pada Open Source Project.
- [ ] Memahami original repository.
- [ ] Memahami forked repository.
- [ ] Memahami workflow Fork.
- [ ] Memahami perbedaan Fork dan Clone.
- [ ] Memahami pembuatan branch pada fork.
- [ ] Memahami push ke fork.
- [ ] Memahami Pull Request ke original repository.
- [ ] Memahami peran maintainer.
- [ ] Memahami pentingnya sinkronisasi fork.
- [ ] Memahami fungsi origin dan upstream.

## 15. Referensi

- KodeKloud — Git for Beginners: Fork
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/3fc830e6-b97a-408f-9f8f-0a369a834267

- KodeKloud — Practice Lab
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/c217cde1-3717-4057-8397-9fdec7b78a13

- GitHub — About Pull Requests
  https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests
