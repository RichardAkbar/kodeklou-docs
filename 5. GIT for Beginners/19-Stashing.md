
# Git Stashing

> **Level:** Beginner  
> **Category:** Git Fundamentals – Managing Work in Progress  
> **Course:** KodeKloud – Git for Beginners  
> **Video:** [Stashing](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/ba1e0661-e910-42d7-9b01-b7ec43cb83bb)  
> **Practice Lab:** [Stashing Lab](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/45ba4652-f090-46df-826f-787a596d2fd9)

---

## TL;DR

- `git stash` digunakan untuk menyimpan sementara perubahan yang belum siap di-commit.
- Stash memungkinkan developer berpindah branch tanpa harus membuat commit sementara.
- `git stash pop` mengambil kembali stash terbaru dan menghapusnya dari daftar stash jika berhasil diterapkan.
- `git stash list` menampilkan seluruh stash yang tersimpan.
- `git stash show` digunakan untuk melihat ringkasan perubahan dalam stash tertentu.
- Stash bekerja seperti tumpukan buku: perubahan dapat disimpan berkali-kali dan diambil kembali sesuai kebutuhan.

## Prasyarat

Sebelum mempelajari Git Stashing, pahami konsep berikut:

| Konsep | Penjelasan |
|---|---|
| Repository | Tempat Git menyimpan project dan riwayat perubahan. |
| Branch | Jalur perkembangan pekerjaan dalam repository. |
| Working Directory | Direktori tempat developer mengubah file project. |
| Commit | Snapshot perubahan yang disimpan dalam Git. |
| Working Tree | Kondisi file dalam working directory dibandingkan dengan commit yang sedang diperiksa. |

## Konsep Inti

### 1. Apa Itu Git Stash?

Git Stash adalah fitur Git untuk menyimpan sementara perubahan yang sedang dikerjakan tanpa harus membuat commit.

Fitur ini berguna ketika developer sedang mengerjakan suatu fitur, tetapi tiba-tiba harus berpindah ke pekerjaan lain yang lebih mendesak.

**Contoh skenario:**

Sarah sedang mengerjakan cerita ketiga pada branch `sarah`. Pekerjaannya belum selesai sehingga belum ingin membuat commit.

Tiba-tiba, seorang rekan menemukan kesalahan penulisan pada cerita pertama di branch `master`. Kesalahan tersebut harus segera diperbaiki.

Sebelum berpindah ke branch `master`, Sarah perlu menyimpan sementara perubahan pada cerita ketiga.

Solusinya adalah menggunakan:

```bash
git stash
```

Git menyimpan perubahan sementara sehingga working tree dapat kembali bersih.

Sarah kemudian dapat berpindah ke branch `master` untuk memperbaiki kesalahan tanpa harus membuat commit terhadap pekerjaan yang belum selesai.

### 2. Git Stash

Perintah:

```bash
git stash
```

Digunakan untuk menyimpan perubahan sementara dari working area.

Perubahan yang disimpan akan masuk ke dalam stash.

Contoh alur:

```text
Working Directory
       |
       | git stash
       v
Stash Storage
       |
       v
Working Tree Bersih
```

Setelah stash berhasil dibuat, developer dapat melanjutkan pekerjaan lain.

### 3. Git Stash Pop

Perintah:

```bash
git stash pop
```

Digunakan untuk mengambil kembali perubahan dari stash terbaru dan menerapkannya ke working directory.

Contoh:

```bash
git stash
git stash pop
```

Alurnya:

1. Perubahan disimpan ke stash.
2. Working tree menjadi bersih.
3. Developer berpindah ke pekerjaan lain.
4. Developer kembali ke pekerjaan sebelumnya.
5. `git stash pop` menerapkan kembali perubahan yang disimpan.

Jika penerapan berhasil, stash yang digunakan akan dihapus dari daftar stash.

### 4. Git Stash List

Ketika developer menyimpan beberapa perubahan, Git akan menyimpan beberapa entri stash.

Untuk melihat semua stash:

```bash
git stash list
```

Contoh output:

```text
stash@{0}: WIP on sarah: f4e8304 Added third story
stash@{1}: WIP on sarah: s53fwe4 Added fourth story
stash@{2}: WIP on sarah: k4e5432 Added fifth story
```

Keterangan:

- `stash@{0}`: Stash terbaru.
- `stash@{1}`: Stash sebelumnya.
- `stash@{2}`: Stash yang lebih lama.

Stash menggunakan urutan stack. Entri terbaru berada pada posisi paling atas.

### 5. Git Stash Show

Perintah:

```bash
git stash show stash@{1}
```

Digunakan untuk melihat ringkasan perubahan dari stash tertentu.

Contoh output:

```text
fourth_story.md | 1 +
1 file changed, 1 insertion(+)
```

Output tersebut menunjukkan bahwa stash yang diperiksa berisi penambahan satu baris pada `fourth_story.md`.

### 6. Git Stash Pop dengan Stash Tertentu

Secara default, `git stash pop` mengambil stash terbaru.

Namun, jika ingin mengambil stash tertentu, gunakan identifier stash.

Contoh:

```bash
git stash pop 'stash@{1}'
```

Perintah tersebut mengambil dan menerapkan stash dengan identifier `stash@{1}`.

Jika berhasil diterapkan, stash tersebut akan dihapus dari daftar stash.

> **Penting:** Pastikan kamu berada di branch yang benar sebelum menerapkan stash. Perubahan yang diterapkan pada branch yang salah dapat menyebabkan pekerjaan tercampur dengan konteks yang tidak sesuai.

## Diagram

### Alur Git Stash

```mermaid
flowchart TD
    A["Developer mengerjakan fitur"] --> B["Perubahan belum siap di-commit"]
    B --> C["git stash"]
    C --> D["Perubahan disimpan sementara"]
    D --> E["Working Tree Bersih"]
    E --> F["Berpindah ke pekerjaan lain"]
    F --> G["Kembali ke pekerjaan sebelumnya"]
    G --> H["git stash pop"]
    H --> I["Perubahan diterapkan kembali"]
```

### Mengelola Beberapa Stash

```mermaid
flowchart TD
    A["Perubahan pertama"] --> B["git stash"]
    C["Perubahan kedua"] --> D["git stash"]
    E["Perubahan ketiga"] --> F["git stash"]
    B --> G["Stash List"]
    D --> G
    F --> G
    G --> H["git stash list"]
    H --> I["git stash show"]
    I --> J["git stash pop"]
```

## Cara Kerja / Alur

Contoh alur kerja Sarah:

1. Sarah bekerja pada branch `sarah`.
2. Sarah mengubah file cerita ketiga.
3. Perubahan belum selesai sehingga belum ingin di-commit.
4. Rekan kerja meminta Sarah memperbaiki typo pada branch `master`.
5. Sarah menjalankan `git stash`.
6. Perubahan cerita ketiga tersimpan sementara.
7. Working tree menjadi bersih.
8. Sarah berpindah ke branch `master`.
9. Sarah memperbaiki typo.
10. Sarah kembali ke branch `sarah`.
11. Sarah menjalankan `git stash pop`.
12. Perubahan cerita ketiga diterapkan kembali.

## Cheat Sheet Command

```bash
# Menyimpan perubahan sementara
git stash

# Mengambil kembali stash terbaru dan menghapusnya jika berhasil diterapkan
git stash pop

# Melihat seluruh stash yang tersimpan
git stash list

# Melihat ringkasan perubahan stash tertentu
git stash show 'stash@{1}'

# Mengambil stash tertentu dan menghapusnya jika berhasil diterapkan
git stash pop 'stash@{1}'

# Memeriksa kondisi working tree
git status

# Melihat branch aktif
git branch --show-current
```

## Penerapan di Production

### 1. Berpindah dari Feature Development ke Hotfix

Developer sedang mengerjakan fitur baru, tetapi tim menemukan bug yang harus segera diperbaiki.

Daripada membuat commit sementara terhadap pekerjaan yang belum selesai, developer dapat menyimpan perubahan menggunakan Git Stash.

Dengan begitu, developer dapat berpindah ke branch hotfix dan mengerjakan perbaikan terlebih dahulu.

### 2. Mengelola Beberapa Pekerjaan

Developer dapat menyimpan beberapa pekerjaan sementara menggunakan stash.

Misalnya:
- Pekerjaan pertama: pengembangan fitur login.
- Pekerjaan kedua: perubahan konfigurasi aplikasi.
- Pekerjaan ketiga: perbaikan tampilan.

Dengan `git stash list`, developer dapat melihat daftar pekerjaan yang tersimpan.

### 3. Menjaga Working Tree Tetap Bersih

Dalam workflow Git, working tree yang bersih memudahkan developer berpindah branch dan mengerjakan tugas lain.

Git Stash membantu menyimpan perubahan sementara tanpa harus memasukkannya ke commit history.

## Perbandingan dengan Alternatif

| Metode | Kelebihan | Kekurangan | Penggunaan |
|---|---|---|---|
| Git Stash | Menyimpan perubahan sementara tanpa membuat commit. | Perubahan tidak langsung tercatat sebagai commit. | Berpindah pekerjaan sementara. |
| Git Commit | Menyimpan perubahan secara permanen dalam history. | Commit sementara dapat membuat history kurang rapi. | Menyimpan pekerjaan yang sudah siap. |
| Git Branch | Memisahkan pekerjaan berdasarkan jalur pengembangan. | Membutuhkan pengelolaan branch. | Mengembangkan fitur secara terpisah. |

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Stash tidak terlihat | Tidak ada perubahan yang berhasil disimpan. | Periksa `git status` dan `git stash list`. |
| Perubahan tidak muncul setelah pop | Stash yang dipilih bukan stash yang diharapkan. | Periksa daftar stash dan identifier-nya. |
| Stash diterapkan pada branch yang salah | Developer tidak memeriksa branch aktif. | Periksa `git branch --show-current` sebelum pop. |
| Pop mengalami conflict | Perubahan stash bertabrakan dengan perubahan pada branch saat ini. | Selesaikan conflict dan periksa status repository. |

## Glossary

| Istilah | Penjelasan |
|---|---|
| Stash | Penyimpanan sementara perubahan yang belum di-commit. |
| Working Directory | Direktori tempat developer bekerja. |
| Working Tree | Kondisi file project dibandingkan dengan commit saat ini. |
| Stash Stack | Kumpulan stash yang disimpan secara berurutan. |
| Stash Identifier | Identitas stash, misalnya `stash@{0}`. |
| Pop | Mengambil dan menerapkan stash serta menghapus entri stash jika berhasil. |
| WIP (Work in Progress) | Pekerjaan yang masih berlangsung dan belum selesai. |
| Hotfix | Perbaikan mendesak terhadap masalah pada aplikasi. |

## Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. Git Stash membantu menyimpan sementara perubahan yang belum siap di-commit.
2. Git Stash berguna ketika harus berpindah branch untuk mengerjakan pekerjaan lain.
3. `git stash pop` digunakan untuk mengambil kembali perubahan dari stash terbaru.
4. `git stash list` membantu melihat semua perubahan yang tersimpan.
5. `git stash show` membantu memeriksa isi perubahan dari stash tertentu.

## Checklist

- [ ] Memahami tujuan Git Stash.
- [ ] Memahami fungsi `git stash`.
- [ ] Memahami fungsi `git stash pop`.
- [ ] Memahami fungsi `git stash list`.
- [ ] Memahami fungsi `git stash show`.
- [ ] Memahami identifier seperti `stash@{0}`.
- [ ] Mengetahui pentingnya memeriksa branch sebelum menerapkan stash.
- [ ] Memahami penggunaan stash dalam workflow kolaborasi.

## Referensi

- [KodeKloud – Stashing](https://learn.kodekloud.com/user/courses/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/ba1e0661-e910-42d7-9b01-b7ec43cb83bb)
- [Git Documentation](https://git-scm.com/doc)

## Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali penjelasan di atas.

1. Apa tujuan utama Git Stash?
2. Mengapa developer menggunakan `git stash` sebelum berpindah branch?
3. Apa perbedaan `git stash pop` dan `git stash list`?
4. Bagaimana cara melihat ringkasan perubahan dari stash tertentu?
5. Mengapa penting memeriksa branch aktif sebelum menjalankan `git stash pop`?

## Technical Interview Simulation

Bayangkan kamu sedang mengikuti interview untuk posisi Junior DevOps Engineer.

**Pertanyaan 1:** Apa itu Git Stash dan kapan kamu menggunakannya dalam workflow development?

**Pertanyaan 2:** Seorang developer sedang mengerjakan fitur yang belum selesai, kemudian diminta memperbaiki bug mendesak pada branch lain. Bagaimana Git Stash membantu situasi tersebut?

**Pertanyaan 3:** Jika terdapat beberapa stash dalam repository, bagaimana kamu melihat dan mengambil stash tertentu?

## Mini Lab

**Skenario:** Kamu sedang mengembangkan fitur ketiga pada branch `sarah`. Tiba-tiba kamu diminta memperbaiki typo pada branch `master`.

Praktikkan alur berikut:

1. Buat perubahan pada branch `sarah`.
2. Simpan perubahan menggunakan `git stash`.
3. Periksa stash menggunakan `git stash list`.
4. Berpindah ke branch `master`.
5. Kembali ke branch `sarah`.
6. Terapkan kembali perubahan menggunakan `git stash pop`.

**Petunjuk:** Amati kondisi file sebelum dan sesudah stash menggunakan `git status`.

## Important Notes

- Git Stash digunakan untuk menyimpan perubahan sementara tanpa membuat commit.
- `git stash pop` mengambil stash terbaru dan menghapus entri stash jika berhasil diterapkan.
- `git stash list` menampilkan daftar stash yang tersedia.
- `git stash show` menampilkan ringkasan perubahan dari stash tertentu.
- Stash terbaru biasanya berada pada posisi `stash@{0}`.
- Selalu periksa branch aktif sebelum menerapkan stash.
