# Lesson 04 — File Management Part 2

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu memahami:

- Tiga kategori pengguna dalam pengaturan permission file: user, group, dan other.
- Tiga jenis permission dasar: read, write, dan execute.
- Cara membaca permission melalui output `ls -l`.
- Hubungan permission simbolik (`rwx`) dengan nilai numerik (octal).
- Cara memeriksa dan mengubah permission menggunakan `ls` dan `chmod`.
- Cara memberikan permission execute pada script dengan aman.

> **Catatan sumber:** Dokumentasi yang diberikan membahas *File Management Part 2*. Transkrip video yang terlampir membahas threads, concurrency, parallelism, interrupts, dan device drivers (materi Resource Management), bukan file permissions. Oleh karena itu, README ini mengikuti dokumentasi File Management dan tidak mencampurkan materi transkrip yang berbeda topik.

## 2. Siapa yang Mengatur Akses File?

Pada sistem Unix-like, permission file dibagi berdasarkan tiga kategori:

| Kategori | Arti |
|---|---|
| `user` | Pemilik file (*file owner*) |
| `group` | Sekumpulan pengguna yang berbagi hak akses |
| `other` | Semua pengguna lain pada sistem |

Sistem operasi menerapkan aturan akses berdasarkan kategori tersebut.

### 2.1 Administrator dan Pengguna Biasa

Dokumentasi mengaitkan permission dengan jenis akun pengguna:

- **Administrator:** dapat menggunakan hak istimewa yang lebih tinggi untuk mengelola sistem.
- **Standard user:** menggunakan akun untuk aktivitas sehari-hari.
- **Guest:** memiliki akses yang dibatasi.

Pada Unix-like systems, administrator atau `root` dapat mengatasi pembatasan tertentu ketika menggunakan hak istimewa yang ditingkatkan, misalnya melalui `sudo`.

Pada Windows, permission umumnya dikelola menggunakan **Access Control Lists (ACLs)**, yang memungkinkan pengaturan akses lebih terperinci untuk akun dan grup tertentu.

## 3. Jenis Permission

Ada tiga jenis permission dasar:

| Permission | Simbol | Fungsi |
|---|---|---|
| Read | `r` | Membaca atau melihat isi file |
| Write | `w` | Mengubah atau menghapus file |
| Execute | `x` | Menjalankan file sebagai program atau script |

Ketiga jenis permission diterapkan secara terpisah pada tiga kategori pengguna (`user`, `group`, dan `other`).

Dengan demikian, terdapat sembilan permission bits.

## 4. Membaca Permission dengan `ls -l`

Perintah `ls -l` menampilkan informasi detail file, termasuk jenis file dan permission.

Contoh:

```bash
ls -l script.sh
```

Contoh permission string:

```text
-rwxr-xr--
```

Strukturnya:

```text
- | rwx | r-x | r--
  | user|group|other
```

Penjelasan:

| Bagian | Nilai | Arti |
|---|---|---|
| Karakter pertama | `-` | File biasa (*regular file*) |
| Karakter 2–4 | `rwx` | Owner dapat membaca, menulis, dan menjalankan |
| Karakter 5–7 | `r-x` | Group dapat membaca dan menjalankan, tetapi tidak menulis |
| Karakter 8–10 | `r--` | Other hanya dapat membaca |

Karakter pertama menunjukkan jenis file, misalnya:

| Simbol | Jenis |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link (symlink) |

Jika suatu permission tidak diberikan, posisinya ditampilkan sebagai tanda minus (`-`).

## 5. Permission Simbolik dan Numerik (Octal)

Permission dapat ditulis menggunakan huruf (`rwx`) atau angka octal.

Setiap permission memiliki nilai:

| Permission | Nilai |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

Nilai permission dijumlahkan untuk menghasilkan angka octal pada setiap kategori.

### 5.1 Tabel Konversi

| Simbol | Perhitungan | Nilai Octal | Arti |
|---|---:|---:|---|
| `rwx` | 4 + 2 + 1 | `7` | Read, write, execute |
| `rw-` | 4 + 2 | `6` | Read, write |
| `r-x` | 4 + 1 | `5` | Read, execute |
| `r--` | 4 | `4` | Read saja |
| `---` | 0 | `0` | Tidak ada permission |

### 5.2 Contoh `chmod 755`

Perintah:

```bash
chmod 755 filename
```

Angka `755` terdiri dari tiga bagian:

| Angka | Kategori | Permission |
|---:|---|---|
| `7` | User/owner | `rwx` |
| `5` | Group | `r-x` |
| `5` | Other | `r-x` |

Artinya, owner memiliki hak membaca, menulis, dan menjalankan file. Group dan other dapat membaca serta menjalankannya, tetapi tidak dapat menulis.

## 6. Mengubah Permission dengan `chmod`

`chmod` digunakan untuk mengubah permission file pada sistem Unix-like.

### 6.1 Menambahkan Execute Permission untuk Owner

Contoh langkah dari dokumentasi:

```bash
# Membuat script
echo 'echo "Hello, Kody!"' > script.sh

# Memeriksa permission
ls -l script.sh

# Menambahkan execute permission untuk owner
chmod u+x script.sh

# Memeriksa perubahan permission
ls -l script.sh

# Menjalankan script
./script.sh
```

Setelah execute permission diberikan, script dapat dijalankan oleh owner sesuai permission yang berlaku.

### 6.2 Perbedaan `chmod u+x` dan `chmod +x`

| Perintah | Fungsi |
|---|---|
| `chmod u+x filename` | Menambahkan execute permission hanya untuk user/owner |
| `chmod +x filename` | Menambahkan execute permission untuk user, group, dan other |
| `chmod 755 filename` | Mengatur owner menjadi `rwx`, group dan other menjadi `r-x` |

Contoh output ketika script berhasil dijalankan:

```text
Hello, Kody!
```

### 6.3 Perhatian Keamanan

Jangan sembarangan memberikan execute permission. Hanya script atau binary yang dipercaya yang sebaiknya ditandai sebagai executable. Menjalankan kode yang tidak dipercaya dapat menimbulkan risiko keamanan.

## 7. Ringkasan Perintah

| Kebutuhan | Perintah | Fungsi |
|---|---|---|
| Melihat permission | `ls -l filename` | Menampilkan jenis file dan permission bits |
| Menambahkan execute untuk owner | `chmod u+x filename` | Memberikan execute kepada owner |
| Menambahkan execute untuk semua kategori | `chmod +x filename` | Memberikan execute kepada user, group, dan other |
| Mengatur permission secara numerik | `chmod 755 filename` | Owner `rwx`, group dan other `r-x` |

## 8. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep permission dalam dokumentasi, bukan materi tambahan yang diklaim berasal dari lesson.

### 8.1 DevOps Engineer

- Memahami permission membantu ketika menjalankan script deployment atau automation.
- Kesalahan execute permission dapat menyebabkan script gagal dijalankan.
- Memeriksa permission membantu memastikan file hanya dapat diakses sesuai kebutuhan.

### 8.2 Cloud Engineer

- Saat mengelola VM Linux di cloud, engineer perlu memahami owner, group, dan other.
- Permission yang sesuai membantu membatasi akses terhadap file konfigurasi dan script.
- Penggunaan hak istimewa seperti `sudo` perlu dilakukan secara tepat.

### 8.3 SRE / System Administrator

- Permission merupakan salah satu hal yang perlu diperiksa ketika aplikasi atau service gagal membaca atau menjalankan file.
- `ls -l` membantu mengidentifikasi permission yang sedang diterapkan.
- `chmod` dapat digunakan untuk memperbaiki permission, tetapi perubahan harus sesuai kebutuhan dan prinsip pembatasan akses.

## 9. Poin yang Wajib Diingat

1. Permission mengatur siapa yang dapat mengakses file dan tindakan apa yang boleh dilakukan.
2. Tiga kategori permission adalah `user`, `group`, dan `other`.
3. Tiga jenis permission adalah read (`r`), write (`w`), dan execute (`x`).
4. Permission diterapkan pada tiga kategori sehingga terdapat sembilan permission bits.
5. Karakter pertama pada output `ls -l` menunjukkan jenis file; sembilan karakter berikutnya menunjukkan permission.
6. Nilai octal read adalah 4, write adalah 2, dan execute adalah 1.
7. `chmod u+x` menambahkan execute permission untuk owner.
8. `chmod +x` menambahkan execute permission untuk user, group, dan other.
9. `chmod 755` berarti owner `rwx`, sedangkan group dan other `r-x`.
10. Execute permission hanya boleh diberikan kepada script atau binary yang dipercaya.

## 10. Knowledge Check

Coba jawab pertanyaan berikut tanpa melihat kunci jawaban.

1. Apa arti kategori `user`, `group`, dan `other`?
2. Apa fungsi permission read, write, dan execute?
3. Berapa jumlah permission bits untuk tiga kategori pengguna?
4. Apa arti karakter pertama `d` pada output `ls -l`?
5. Bagaimana membaca permission string `-rwxr-xr--`?
6. Berapa nilai octal untuk permission `rwx`?
7. Apa hasil dari perintah `chmod u+x script.sh`?
8. Apa perbedaan `chmod u+x` dan `chmod +x`?
9. Apa arti perintah `chmod 755 filename`?
10. Mengapa execute permission tidak boleh diberikan sembarangan?

## 11. Kunci Jawaban

1. `user` adalah owner file, `group` adalah kelompok pengguna yang berbagi akses, dan `other` adalah pengguna lain di sistem.
2. Read untuk membaca isi file, write untuk mengubah atau menghapus file, dan execute untuk menjalankan file sebagai program atau script.
3. Sembilan permission bits.
4. `d` menunjukkan directory.
5. File biasa; owner memiliki `rwx`, group memiliki `r-x`, dan other memiliki `r--`.
6. `7` (4 + 2 + 1).
7. Menambahkan execute permission hanya untuk owner.
8. `chmod u+x` hanya menambahkan execute untuk owner, sedangkan `chmod +x` menambahkannya untuk user, group, dan other.
9. Owner mendapat `rwx`, sedangkan group dan other mendapat `r-x`.
10. Karena menjalankan script atau binary yang tidak dipercaya dapat menimbulkan risiko keamanan.

## 12. Referensi

- KodeKloud — Operating Systems and Applications: **File Management Part 2**.
- Dokumentasi lesson yang diberikan pada materi pembelajaran.

---

**Selesai — Lesson 04: File Management Part 2.**
