
# Fetching and Pulling

> **Level:** Beginner  
> **Category:** Git & Remote Repository  
> **Course:** KodeKloud — Git for Beginners  
> **Topic:** Git Fetch and Git Pull

## 1. TL;DR

- `git fetch` mengambil perubahan terbaru dari remote repository.
- Git Fetch memperbarui remote-tracking branches tanpa langsung mengubah working branch.
- Setelah fetch, perubahan dapat digabungkan secara manual menggunakan Git Merge.
- `git pull` menjalankan proses fetch dan merge dalam satu perintah.
- Git Fetch memberikan kontrol lebih besar sebelum perubahan remote digabungkan ke branch lokal.

## 2. Prasyarat

Sebelum mempelajari materi ini, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Local Repository | Repository Git yang tersimpan di komputer |
| Remote Repository | Repository yang tersimpan di server seperti GitHub |
| Remote | Referensi koneksi ke repository remote |
| `origin` | Nama remote yang umum digunakan |
| Branch | Jalur pengembangan dalam repository |
| Remote-tracking Branch | Referensi lokal terhadap kondisi branch remote |
| Git Merge | Menggabungkan perubahan dari satu branch ke branch lainnya |

## 3. Konsep Inti

### 3.1 Mengapa Fetching and Pulling Dibutuhkan?

Ketika bekerja dalam tim, anggota tim lain dapat melakukan perubahan dan mengirimkannya ke GitHub.

Contoh:

1. Developer A membuat perubahan.
2. Developer A melakukan commit.
3. Developer A melakukan push ke GitHub.
4. Perubahan berhasil masuk ke remote branch.
5. Developer B masih memiliki repository lokal dengan kondisi sebelumnya.

Perubahan yang dilakukan Developer A tidak otomatis tersedia pada working branch Developer B.

Developer B harus mengambil perubahan terbaru dari remote repository.

Ada dua command utama untuk melakukan hal tersebut:

- `git fetch`
- `git pull`

### 3.2 Git Fetch

`git fetch` digunakan untuk mengambil informasi dan perubahan terbaru dari remote repository.

Command:

```bash
git fetch
```

Atau menentukan remote dan branch:

```bash
git fetch origin master
```

Penjelasan:

| Bagian | Fungsi |
|---|---|
| `git fetch` | Mengambil perubahan dari remote |
| `origin` | Nama remote repository |
| `master` | Branch remote yang ingin diambil |

**Apa yang terjadi setelah Git Fetch?**

- Git mengunduh perubahan terbaru dari remote.
- Remote-tracking branch diperbarui.
- Commit history terbaru tersedia secara lokal.
- Working branch tidak otomatis digabungkan dengan perubahan tersebut.
- Developer dapat memeriksa perubahan sebelum melakukan merge.

Poin penting: Git Fetch tidak melakukan merge secara otomatis.

### 3.3 Merge Fetched Changes

Setelah menjalankan fetch, perubahan remote belum otomatis masuk ke local working branch.

Developer perlu melakukan merge secara eksplisit.

Contoh workflow:

```bash
git fetch origin master
```

Kemudian pindah ke local master:

```bash
git switch master
```

Gabungkan remote-tracking branch ke local master:

```bash
git merge origin/master
```

Dengan demikian, perubahan dari `origin/master` akan digabungkan ke branch lokal `master`.

**Alur:**

1. Fetch mengambil perubahan dari remote.
2. Git memperbarui referensi remote-tracking branch.
3. Developer memeriksa perubahan.
4. Merge menggabungkan perubahan ke local branch.

### 3.4 Git Pull

`git pull` merupakan cara yang lebih singkat untuk mengambil dan menggabungkan perubahan dari remote repository.

Command:

```bash
git pull origin master
```

Git Pull pada dasarnya menjalankan dua operasi:

```text
git fetch
     +
git merge
     =
git pull
```

Artinya:

- Git Fetch mengambil perubahan terbaru.
- Git Merge menggabungkan perubahan tersebut ke branch lokal yang sedang digunakan.

### 3.5 Perbedaan Git Fetch dan Git Pull

| Aspek | Git Fetch | Git Pull |
|---|---|---|
| Mengambil perubahan remote | Ya | Ya |
| Memperbarui remote-tracking branch | Ya | Ya |
| Menggabungkan perubahan otomatis | Tidak | Ya, secara default |
| Kontrol sebelum merge | Lebih besar | Lebih sedikit |
| Jumlah langkah | Fetch lalu merge jika dibutuhkan | Satu command |

**Kesimpulan:**

Gunakan Git Fetch ketika ingin memeriksa perubahan remote terlebih dahulu sebelum menggabungkannya.

Gunakan Git Pull ketika ingin mengambil dan menggabungkan perubahan remote secara langsung.

## 4. Diagram Workflow

### 4.1 Git Fetch Workflow

```mermaid
flowchart TD
    A["Remote Repository: origin/master"] --> B["git fetch origin master"]
    B --> C["Update origin/master"]
    C --> D["Local master Belum Berubah"]
    D --> E["git merge origin/master"]
    E --> F["Local master Updated"]
```

Cara membaca:

1. Remote repository memiliki commit terbaru.
2. Git Fetch mengambil perubahan tersebut.
3. Remote-tracking branch `origin/master` diperbarui.
4. Local `master` belum otomatis berubah.
5. Developer menjalankan Git Merge.
6. Local `master` menerima perubahan terbaru.

### 4.2 Git Pull Workflow

```mermaid
flowchart TD
    A["Remote Repository"] --> B["git pull origin master"]
    B --> C["Git Fetch"]
    C --> D["Git Merge"]
    D --> E["Local Branch Updated"]
```

Git Pull menggabungkan operasi fetch dan merge dalam satu command.

## 5. Cara Kerja Step by Step

### Workflow A — Menggunakan Git Fetch

**Step 1: Fetch remote changes**

```bash
git fetch origin master
```

Mengambil perubahan terbaru dari remote branch `master`.

**Step 2: Periksa remote-tracking branch**

```bash
git log origin/master --oneline
```

Menampilkan commit history pada remote-tracking branch.

**Step 3: Pindah ke local master**

```bash
git switch master
```

**Step 4: Merge perubahan remote**

```bash
git merge origin/master
```

**Step 5: Periksa hasilnya**

```bash
git log --oneline
```

Local branch sekarang telah menggabungkan perubahan dari remote branch.

### Workflow B — Menggunakan Git Pull

Untuk menjalankan proses fetch dan merge secara langsung:

```bash
git pull origin master
```

Git akan mengambil perubahan remote dan menggabungkannya ke branch lokal yang sedang aktif.

> [!IMPORTANT]
> Pastikan kamu berada di branch lokal yang ingin diperbarui sebelum menjalankan `git pull`.

## 6. Cheat Sheet Command

```bash
# Mengambil perubahan dari remote default
git fetch

# Mengambil perubahan dari remote dan branch tertentu
git fetch origin master

# Melihat commit history remote-tracking branch
git log origin/master --oneline

# Berpindah ke branch lokal master
git switch master

# Menggabungkan perubahan dari origin/master
git merge origin/master

# Mengambil dan menggabungkan perubahan sekaligus
git pull origin master

# Melihat seluruh branch lokal dan remote-tracking
git branch -a

# Memeriksa status repository
git status

# Melihat remote repository
git remote -v
```

> [!NOTE]
> Materi menggunakan nama `master`. Jika repository menggunakan `main`, sesuaikan nama branch menjadi `main`.

## 7. Hands-on Lab

**Skenario:** Developer lain telah melakukan perubahan pada remote repository GitHub. Repository lokal kamu masih memiliki kondisi sebelumnya.

Kamu harus mengambil perubahan tersebut dan memperbarui repository lokal.

Praktik akan mencakup:

1. Menyiapkan dua working environment untuk mensimulasikan dua developer.
2. Developer pertama melakukan perubahan dan push.
3. Developer kedua menjalankan `git fetch`.
4. Memeriksa remote-tracking branch.
5. Melakukan merge secara manual.
6. Mengulangi workflow menggunakan `git pull`.
7. Membandingkan hasil Fetch dan Pull.

Detail praktik akan dibuat setelah materi teori selesai dipelajari.

## 8. Penerapan di Production

Dalam tim DevOps dan software engineering, developer sering bekerja pada repository yang sama.

Contoh situasi:

- Developer A memperbarui konfigurasi aplikasi.
- Developer B memperbarui dokumentasi.
- Kedua developer mengirim perubahan ke GitHub.
- Developer perlu mengambil perubahan terbaru sebelum melanjutkan pekerjaannya.

Git Fetch membantu developer memeriksa perubahan remote terlebih dahulu.

Git Pull membantu developer memperbarui working branch dengan lebih praktis.

### Contoh dalam Workflow Tim

```mermaid
flowchart TD
    A["Developer A"] --> B["Commit Changes"]
    B --> C["Push to GitHub"]
    C --> D["Remote Repository Updated"]
    D --> E["Developer B: git fetch"]
    E --> F["Inspect Remote Changes"]
    F --> G["git merge origin/master"]
    G --> H["Local Repository Updated"]
```

[Tambahan] Dalam praktik production, developer juga perlu memperhatikan:

- Perubahan yang belum di-commit.
- Merge conflict.
- Branch yang sedang aktif.
- Remote-tracking branch.
- Perubahan yang sudah masuk ke branch utama.

## 9. Perbandingan dengan Alternatif

| Approach | Kelebihan | Kekurangan | Use Case |
|---|---|---|---|
| `git fetch` | Bisa memeriksa perubahan sebelum merge | Membutuhkan langkah merge terpisah | Review perubahan remote |
| `git pull` | Fetch dan merge dalam satu command | Perubahan digabungkan langsung ke branch aktif | Memperbarui working branch |
| `git fetch` + `git merge` | Kontrol lebih besar terhadap proses integrasi | Lebih banyak langkah | Workflow tim yang membutuhkan pemeriksaan sebelum merge |

## 10. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Local branch belum berubah setelah fetch | Fetch tidak melakukan merge | Jalankan `git merge origin/master` |
| `git pull` menghasilkan merge conflict | Perubahan lokal dan remote bertentangan | Selesaikan conflict |
| Remote branch tidak ditemukan | Nama remote atau branch salah | Periksa `git remote -v` dan `git branch -r` |
| `git pull` ditolak | Ada perubahan lokal yang belum di-commit | Periksa `git status` dan simpan perubahan dengan aman |
| Repository tidak berubah setelah pull | Tidak ada commit baru di remote atau branch yang dipilih salah | Periksa remote dan branch tujuan |

## 11. Glossary

| Term | Definition |
|---|---|
| Git Fetch | Mengambil perubahan dari remote tanpa otomatis menggabungkannya ke working branch |
| Git Pull | Mengambil perubahan remote dan menggabungkannya ke branch lokal |
| Git Merge | Menggabungkan perubahan dari branch lain |
| Remote Repository | Repository yang berada di server |
| Remote-tracking Branch | Referensi lokal terhadap branch remote |
| Origin | Nama remote repository yang umum digunakan |
| Local Branch | Branch yang tersedia di repository lokal |
| Commit History | Riwayat perubahan yang disimpan dalam commit |
| Working Branch | Branch lokal yang sedang digunakan |

## 12. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

- Repository lokal tidak otomatis menerima perubahan yang masuk ke GitHub.
- Git Fetch digunakan untuk mengambil perubahan remote.
- Git Fetch tidak langsung mengubah working branch.
- Perubahan hasil fetch dapat digabungkan dengan Git Merge.
- Git Pull menggabungkan proses fetch dan merge.
- Git Fetch memberikan kontrol lebih besar untuk memeriksa perubahan sebelum merge.

## 13. Checklist

- [ ] Memahami alasan melakukan fetching dan pulling.
- [ ] Memahami fungsi `git fetch`.
- [ ] Memahami remote-tracking branch.
- [ ] Memahami bahwa fetch tidak otomatis melakukan merge.
- [ ] Memahami fungsi `git merge`.
- [ ] Memahami fungsi `git pull`.
- [ ] Memahami perbedaan Git Fetch dan Git Pull.
- [ ] Memahami workflow memperbarui local repository.
- [ ] Memahami potensi merge conflict.
- [ ] Memahami penerapan Fetch dan Pull dalam kolaborasi tim.

## 14. Referensi

- KodeKloud — Fetching and Pulling:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/7b4998ea-792b-4faf-9aad-78b5ba937af3

- KodeKloud — Practice Lab:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/f4f5af52-339c-449f-a291-663bcc7bbca9
