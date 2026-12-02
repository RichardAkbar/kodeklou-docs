
# Git Merge Conflicts

> **Level:** Beginner  
> **Category:** Git Branching & Collaboration  
> **Course:** KodeKloud — Git for Beginners  
> **Topic:** Git Merge Conflicts

## 1. TL;DR

- Merge conflict terjadi ketika Git tidak dapat menentukan perubahan mana yang harus dipertahankan saat menggabungkan branch.
- Konflik dapat terjadi ketika beberapa developer mengubah bagian yang sama pada file yang sama.
- Git menampilkan conflict markers untuk menunjukkan perubahan dari kedua sisi.
- Developer harus memeriksa konflik dan menentukan perubahan yang ingin dipertahankan.
- Setelah konflik diselesaikan, file harus disimpan dan dimasukkan kembali ke staging area menggunakan `git add`.
- Setelah seluruh konflik selesai, proses merge dapat diselesaikan.

## 2. Prasyarat

Sebelum mempelajari merge conflict, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Git Repository | Tempat menyimpan project dan riwayat perubahan |
| Branch | Jalur pengembangan yang terpisah |
| Git Merge | Menggabungkan perubahan dari branch lain |
| Git Commit | Menyimpan perubahan ke Git history |
| Git Add | Memasukkan perubahan ke staging area |
| Working Directory | Tempat file project dikerjakan |
| Staging Area | Tempat perubahan dipersiapkan sebelum commit |

## 3. Konsep Inti

### 3.1 Apa Itu Git Merge Conflict?

Git Merge Conflict adalah kondisi ketika Git tidak dapat menggabungkan perubahan dari dua branch secara otomatis.

Dalam kondisi normal, Git mampu menggabungkan perubahan dari beberapa branch.

Namun, ketika dua developer mengubah bagian yang sama pada file yang sama, Git mungkin tidak dapat menentukan perubahan mana yang harus dipertahankan.

Akibatnya, Git menghentikan proses merge dan meminta developer menyelesaikan konflik secara manual.

### 3.2 Mengapa Merge Conflict Terjadi?

Materi KodeKloud menggunakan skenario dua developer bernama Sarah dan Max.

Situasinya:

1. Sarah mulai mengerjakan story keempat.
2. Max juga mulai mengerjakan story keempat tanpa mengetahui perubahan Sarah.
3. Sarah menyelesaikan pekerjaannya lebih dahulu.
4. Sarah menggabungkan perubahan ke branch `master`.
5. Max kemudian mencoba menggabungkan perubahan miliknya ke `master`.
6. Git menemukan bahwa file yang sedang digabungkan memiliki perubahan berbeda.
7. Git tidak dapat menentukan versi yang harus dipertahankan.

Hasilnya adalah merge conflict.

### 3.3 Contoh Konflik

Misalnya terdapat file `fourth story.txt`.

Sarah mengubah isinya menjadi:

```text
This is Sarah's version.
```

Sementara Max mengubah file yang sama menjadi:

```text
This is Max's version.
```

Ketika Max mencoba menggabungkan perubahan ke `master`, Git menemukan dua perubahan yang bertentangan.

Git tidak mengetahui versi mana yang diinginkan oleh developer.

Oleh karena itu, diperlukan penyelesaian manual.

## 4. Conflict Markers

Ketika konflik terjadi, Git menambahkan karakter khusus ke dalam file yang mengalami konflik.

Contoh:

```text
<<<<<<< HEAD
This is Sarah's version.
=======
This is Max's version.
>>>>>>> max
```

Conflict markers memiliki fungsi berikut:

| Marker | Fungsi |
|---|---|
| `<<<<<<< HEAD` | Menandai awal bagian dari sisi current branch |
| `=======` | Memisahkan perubahan dari kedua sisi |
| `>>>>>>> max` | Menandai akhir bagian dari branch yang sedang digabungkan |

**Cara membaca:**

```text
<<<<<<< HEAD
This is Sarah's version.
```

Bagian ini menunjukkan isi dari current branch dalam contoh tersebut.

```text
=======
This is Max's version.
```

Bagian setelah separator menunjukkan perubahan dari branch yang sedang di-merge.

```text
>>>>>>> max
```

Menandai akhir bagian perubahan dari branch tersebut.

> [!NOTE]
> Nama branch dan posisi HEAD dapat berbeda sesuai kondisi repository. Pada contoh materi, Sarah sudah menggabungkan perubahan ke master, sedangkan Max mencoba menggabungkan branch miliknya.

## 5. Diagram Workflow Merge Conflict

```mermaid
flowchart TD
    A["Sarah and Max Work on Same File"] --> B["Sarah Commits Changes"]
    B --> C["Sarah Merges to Master"]
    C --> D["Max Attempts Merge"]
    D --> E{"Can Git Merge Automatically?"}
    E -->|Yes| F["Merge Completed"]
    E -->|No| G["Merge Conflict"]
    G --> H["Git Adds Conflict Markers"]
    H --> I["Developer Opens Conflicting File"]
    I --> J["Review Both Changes"]
    J --> K["Choose or Combine Changes"]
    K --> L["Remove Conflict Markers"]
    L --> M["Save and git add"]
    M --> N["Complete Merge"]
```

Cara membaca diagram:

1. Dua developer mengerjakan file yang sama.
2. Sarah menggabungkan perubahan terlebih dahulu.
3. Max mencoba menggabungkan perubahannya.
4. Git memeriksa apakah perubahan dapat digabungkan otomatis.
5. Jika tidak bisa, Git menghasilkan merge conflict.
6. Developer membuka file yang bermasalah.
7. Developer memeriksa perubahan dari kedua sisi.
8. Developer menentukan isi akhir.
9. Conflict markers dihapus.
10. File disimpan dan dimasukkan ke staging area.
11. Proses merge diselesaikan.

## 6. Cara Menyelesaikan Merge Conflict

Berdasarkan materi, terdapat lima langkah utama.

### Step 1 — Open the Conflicting File

Buka file yang mengalami konflik menggunakan code editor.

Contoh:

```text
fourth story.txt
```

### Step 2 — Examine the Conflict Markers

Periksa bagian yang memiliki conflict markers.

Contoh:

```text
<<<<<<< HEAD
This is Sarah's version.
=======
This is Max's version.
>>>>>>> max
```

Pahami perubahan dari kedua branch sebelum menentukan versi akhir.

### Step 3 — Remove Conflict Markers

Tentukan perubahan yang ingin dipertahankan.

Ada tiga kemungkinan:

1. Mempertahankan versi Sarah.
2. Mempertahankan versi Max.
3. Menggabungkan perubahan dari keduanya.

Contoh hasil akhir jika ingin menggabungkan keduanya:

```text
This is Sarah's version.
This is Max's version.
```

Pastikan seluruh conflict markers sudah dihapus.

### Step 4 — Save and Stage the File

Simpan file yang sudah diperbaiki.

Kemudian masukkan file ke staging area:

```bash
git add "fourth story.txt"
```

Perintah ini memberi tahu Git bahwa file tersebut sudah diselesaikan.

### Step 5 — Complete the Merge

Setelah semua file yang mengalami konflik diselesaikan dan di-stage, proses merge dapat diselesaikan.

Dalam workflow merge biasa:

```bash
git status
git commit
```

Jika Git masih menunggu merge commit, jalankan `git commit` untuk menyelesaikannya.

## 7. Cheat Sheet Command

```bash
# Memeriksa kondisi repository
git status

# Melihat branch yang tersedia
git branch

# Melakukan merge
git merge branch-name

# Membuka daftar perubahan
git diff

# Memeriksa file yang mengalami konflik
git status

# Menandai file yang konfliknya sudah diselesaikan
git add "fourth story.txt"

# Memeriksa staging area
git diff --cached

# Menyelesaikan merge jika Git menunggu merge commit
git commit

# Memeriksa commit history
git log --oneline --graph --all
```

## 8. Hands-on Lab

**Skenario:** Sarah dan Max merupakan dua developer yang mengerjakan file dokumentasi yang sama.

Sarah mengubah isi file terlebih dahulu dan menggabungkannya ke branch utama.

Max kemudian mencoba menggabungkan perubahan yang berbeda pada bagian file yang sama.

Git menghasilkan merge conflict.

Praktik akan mencakup:

1. Membuat repository latihan.
2. Membuat branch Sarah dan Max.
3. Mengubah file yang sama pada kedua branch.
4. Melakukan commit pada kedua branch.
5. Menggabungkan perubahan Sarah terlebih dahulu.
6. Mencoba merge branch Max.
7. Mengamati conflict markers.
8. Menyelesaikan konflik secara manual.
9. Melakukan staging dan menyelesaikan merge.
10. Memverifikasi hasil akhir.

Detail praktik dibuat setelah materi teori selesai dipelajari.

## 9. Penerapan di Production

Merge conflict merupakan bagian dari aktivitas kolaborasi dalam pengembangan software.

Contoh situasi production:

- Dua developer memperbarui konfigurasi aplikasi yang sama.
- Dua engineer mengubah file Kubernetes YAML yang sama.
- Developer memperbarui dokumentasi yang juga sedang dikerjakan anggota tim lain.
- Perubahan pada branch feature bertentangan dengan perubahan branch utama.

Dalam lingkungan kerja, developer perlu memeriksa perubahan dari kedua sisi sebelum menentukan isi akhir.

### Contoh pada DevOps

Misalnya dua engineer mengubah file `deployment.yaml`.

Engineer A:

```yaml
replicas: 2
```

Engineer B:

```yaml
replicas: 4
```

Jika kedua perubahan bertentangan pada bagian yang sama, Git dapat meminta penyelesaian manual.

Engineer harus memahami kebutuhan deployment sebelum menentukan nilai akhir.

[Tambahan] Dalam production, penyelesaian konflik konfigurasi harus mempertimbangkan:

- Dampak perubahan terhadap aplikasi.
- Kebutuhan kapasitas.
- Konsistensi konfigurasi.
- Review oleh anggota tim terkait.
- Validasi YAML dan automated testing.

## 10. Perbandingan dengan Alternatif

| Approach | Pros | Cons | Use Case |
|---|---|---|---|
| Manual Conflict Resolution | Developer dapat mengontrol isi akhir | Membutuhkan pemeriksaan teliti | Konflik sederhana atau kompleks |
| VS Code Merge Editor | Memudahkan perbandingan kedua perubahan | Membutuhkan pemahaman hasil merge | Konflik pada banyak file |
| Git GUI | Menampilkan perubahan secara visual | Bergantung pada fitur aplikasi | Developer yang menggunakan GUI |

## 11. Troubleshooting

| Symptom | Possible Cause | Solution |
|---|---|---|
| Merge conflict muncul | Perubahan pada dua branch bertentangan | Periksa kedua perubahan |
| Conflict markers masih ada | Marker belum dihapus seluruhnya | Periksa file kembali |
| Git belum menyelesaikan merge | File konflik belum di-stage | Jalankan `git add` |
| Perubahan penting hilang | Salah memilih versi | Periksa kembali kedua sisi perubahan |
| Masih ada file unmerged | Tidak semua konflik diselesaikan | Periksa `git status` |
| Merge tidak dapat diselesaikan | Masih terdapat konflik | Selesaikan seluruh konflik terlebih dahulu |

## 12. Glossary

| Term | Definition |
|---|---|
| Merge Conflict | Kondisi ketika Git tidak dapat menggabungkan perubahan secara otomatis |
| Conflict Marker | Karakter khusus yang menunjukkan bagian file yang bertentangan |
| Current Branch | Branch yang sedang aktif |
| Incoming Changes | Perubahan yang berasal dari branch yang sedang di-merge |
| Working Directory | Tempat file project dikerjakan |
| Staging Area | Area untuk menyiapkan perubahan sebelum commit |
| Conflict Resolution | Proses menyelesaikan perubahan yang bertentangan |
| Merge Commit | Commit yang menyelesaikan proses merge |

## 13. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

- Merge conflict dapat terjadi ketika perubahan pada dua branch saling bertentangan.
- Git tidak selalu dapat menentukan perubahan mana yang harus dipertahankan.
- Git menggunakan conflict markers untuk menampilkan bagian yang mengalami konflik.
- Developer harus memeriksa perubahan dari kedua branch.
- Conflict markers harus dihapus sebelum file di-stage.
- File yang sudah diselesaikan harus ditambahkan menggunakan `git add`.
- Merge dapat diselesaikan setelah seluruh konflik ditangani.

## 14. Checklist

- [ ] Memahami pengertian merge conflict.
- [ ] Memahami penyebab merge conflict.
- [ ] Memahami skenario Sarah dan Max.
- [ ] Mengenali conflict markers.
- [ ] Memahami bagian current branch dan incoming changes.
- [ ] Memahami cara memilih atau menggabungkan perubahan.
- [ ] Memahami cara menghapus conflict markers.
- [ ] Memahami fungsi `git add` setelah penyelesaian konflik.
- [ ] Memahami cara menyelesaikan merge.
- [ ] Memahami pentingnya pemeriksaan hasil akhir.

## 15. Referensi

- KodeKloud — Git Merge Conflicts:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/434d73dd-06d1-4aed-a34b-71f6fb9d6d8f

- KodeKloud — Practice Lab:
  https://learn.kodekloud.com/user/courses/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/b3cbb4c5-fcf2-4684-ab67-e420c906bf00
