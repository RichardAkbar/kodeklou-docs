# Lesson 09 — Memory and Storage Working Together

**Course:** Computer Architecture — KodeKloud  
**Topik:** Hubungan CPU, memory, dan storage; registers, cache, RAM, virtual memory, ROM, serta persistensi data.

## 1. Learning Objectives

Setelah mempelajari lesson ini, kita diharapkan mampu:
- Memahami hubungan CPU, memory, dan storage.
- Menjelaskan fungsi Registers, Cache, RAM, dan ROM.
- Memahami Virtual Memory.
- Membedakan volatile dan non-volatile.
- Menjelaskan bagaimana data berpindah antara RAM dan storage.
- Memahami trade-off speed, capacity, dan persistence.

## 2. Bagaimana Memory dan Storage Bekerja Bersama?

Memory menyediakan workspace yang cepat dan mudah dijangkau CPU. Storage menyediakan tempat penyimpanan jangka panjang yang mempertahankan data ketika daya dimatikan.

Analogi dapur dalam materi:
- CPU adalah koki yang mengolah makanan.
- RAM adalah meja kerja untuk bahan yang sedang digunakan.
- Cache adalah bahan yang sudah disiapkan dan diletakkan dekat koki.
- Registers adalah catatan kecil yang langsung dipegang koki.
- Storage adalah lemari atau kulkas untuk menyimpan bahan.
- Cloud Storage seperti pemasok dari luar restoran.

Alur sederhananya:
1. Data dan instruksi disimpan di storage.
2. Saat program dijalankan, data yang dibutuhkan dimuat ke RAM.
3. CPU mengambil instruksi dan data dari memory untuk diproses.
4. Registers dan cache membantu mempercepat akses CPU.
5. Hasil dapat ditampilkan atau ditulis kembali ke storage jika perlu disimpan.

RAM yang lebih besar memungkinkan sistem mempertahankan lebih banyak program atau dataset aktif sekaligus. RAM bersifat volatile sehingga isinya hilang ketika daya dilepas.

## 3. Registers dan Cache

### 3.1 Registers

Registers adalah elemen penyimpanan berukuran sangat kecil dan sangat cepat di dalam CPU. Registers menampung nilai yang sedang digunakan CPU secara langsung, misalnya operand atau data untuk operasi yang sedang dijalankan.

Karakteristik:
- Sangat cepat.
- Kapasitas sangat kecil.
- Menyimpan data yang sedang diproses CPU.

### 3.2 Cache Memory

Cache adalah memory cepat yang menyimpan data atau instruksi yang sering digunakan CPU. Tujuannya mengurangi waktu tunggu CPU ketika membutuhkan data.

| Level | Karakteristik |
|---|---|
| L1 | Paling kecil dan paling cepat |
| L2 | Lebih besar, tetapi lebih lambat dari L1 |
| L3 | Lebih besar, tetapi lebih lambat dari L1 dan L2 |

Cache berada lebih jauh dari CPU core dibandingkan registers, tetapi lebih dekat daripada RAM. Cache yang efektif dapat mengurangi CPU stalls karena CPU tidak perlu selalu menunggu data dari RAM.

## 4. RAM: Working Memory

RAM (Random Access Memory) menyimpan program dan data yang sedang digunakan komputer.

Karakteristik:
- Menjadi working memory untuk aktivitas sistem.
- Lebih cepat daripada SSD dan HDD.
- Kapasitas lebih besar daripada cache dan registers.
- Bersifat volatile.

RAM yang lebih besar memungkinkan lebih banyak task dan dataset aktif berada di workspace cepat sehingga multitasking dan responsiveness dapat meningkat.

## 5. Virtual Memory

Ketika RAM tidak memiliki ruang yang cukup, Operating System dapat menggunakan sebagian storage sebagai Virtual Memory melalui mekanisme seperti:
- Swap file pada Linux.
- Pagefile pada Windows.

Secara sederhana:
1. RAM mulai kekurangan ruang.
2. OS memindahkan sebagian memory pages dari RAM ke storage.
3. Ruang RAM dapat digunakan untuk kebutuhan lain.
4. Ketika pages tersebut diperlukan lagi, OS mengambilnya kembali dari storage.

Virtual Memory membantu sistem tetap menjalankan lebih banyak program dan mengurangi risiko kehabisan RAM, tetapi performanya jauh lebih lambat daripada DRAM karena storage memiliki latency lebih tinggi.

Penggunaan swap yang intensif dapat menyebabkan aplikasi lambat, lag, dan waktu respons meningkat. Virtual Memory bukan pengganti RAM dari sisi performa.

## 6. ROM: Persistent Firmware

ROM (Read-Only Memory) menyimpan instruksi firmware penting untuk startup, seperti BIOS atau UEFI.

Karakteristik:
- Non-volatile.
- Mempertahankan instruksi ketika komputer dimatikan.
- Membantu menginisialisasi hardware saat sistem boot.

Catatan: Materi menggunakan istilah ROM untuk firmware storage. Pada komputer modern, firmware umumnya disimpan dalam flash memory yang dapat diperbarui.

## 7. Storage: Long-Term Persistence

Storage menyimpan data jangka panjang dan mempertahankannya ketika daya dimatikan. Contohnya:
- SSD
- HDD
- Optical media
- Cloud storage

Storage memiliki kapasitas lebih besar daripada RAM, tetapi latency-nya lebih tinggi. Storage digunakan untuk menyimpan operating system, aplikasi, file, dan backup.

## 8. Cloud Storage

Cloud Storage menyimpan data pada server remote dan menyediakannya melalui internet.

Contoh:
- AWS S3
- Google Drive
- OneDrive

Kelebihan:
- Kapasitas dapat disesuaikan.
- Mendukung backup dan file sharing.
- Dapat diakses dari lokasi berbeda.

Kekurangan:
- Bergantung pada koneksi jaringan.
- Latency dan bandwidth dipengaruhi koneksi internet.

## 9. Demo: Perbedaan RAM dan Storage

Materi menunjukkan demonstrasi file editor:

**Ketika file disimpan:**
1. Buat file baru.
2. Tulis teks `Hello Kody`.
3. Tekan Save.
4. Isi file ditulis ke non-volatile storage.
5. Setelah editor ditutup dan file dibuka kembali, teks yang disimpan tetap ada.

**Ketika perubahan belum disimpan:**
1. Buka file yang sudah tersimpan.
2. Tambahkan teks baru.
3. Jangan menekan Save.
4. Tutup editor tanpa menyimpan.
5. Ketika file dibuka kembali, perubahan terakhir tidak ada.

Perubahan yang belum disimpan masih berada dalam memory aplikasi (RAM), sedangkan storage berisi versi terakhir yang disimpan. Karena RAM volatile, perubahan sementara tersebut dapat hilang ketika aplikasi ditutup atau sistem kehilangan daya.

## 10. Ringkasan Memory vs Storage

| Komponen | Fungsi | Volatility |
|---|---|---|
| Registers | Menyimpan data yang sedang digunakan CPU | Volatile |
| Cache | Menyimpan data/instruksi yang sering digunakan CPU | Volatile |
| RAM | Menyimpan program dan data aktif | Volatile |
| ROM / firmware storage | Menyimpan instruksi startup | Non-volatile |
| SSD | Penyimpanan jangka panjang | Non-volatile |
| HDD | Penyimpanan jangka panjang | Non-volatile |
| Optical media | Penyimpanan jangka panjang | Non-volatile |
| Cloud storage | Penyimpanan remote | Non-volatile |

Prinsip utama:
- Memory memberikan kecepatan untuk pemrosesan.
- Storage memberikan persistensi untuk penyimpanan jangka panjang.
- Keduanya memiliki peran berbeda dan saling melengkapi.

## 11. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep materi.

### DevOps Engineer
- Memahami kebutuhan RAM dan storage saat menjalankan build pipeline.
- Mengelola file konfigurasi, build artifacts, dan data aplikasi.
- Memahami bahwa perubahan file perlu disimpan agar persisten.

### Cloud Engineer
- Memilih kapasitas RAM dan storage yang sesuai untuk virtual machines.
- Membedakan instance memory dengan persistent disk.
- Mempertimbangkan cloud storage untuk backup dan data aplikasi.

### Site Reliability Engineer (SRE)
- Memantau penggunaan RAM dan swap.
- Mengidentifikasi memory pressure yang menyebabkan aplikasi melambat.
- Memantau disk capacity dan I/O performance.
- Menjaga persistensi data melalui backup dan recovery.

Contoh perintah Linux untuk pemeriksaan dasar:

```bash
# Melihat penggunaan RAM dan swap
free -h

# Melihat penggunaan memory dan proses
top

# Melihat penggunaan disk filesystem
df -h

# Melihat ukuran direktori
du -sh /var/log

# Melihat block devices
lsblk
```

Jika sistem mengalami lag, periksa apakah RAM hampir penuh dan apakah swap digunakan secara intensif. Jangan langsung menyimpulkan kapasitas SSD/HDD sebagai penyebabnya.

## 12. Key Takeaways

1. CPU membutuhkan memory sebagai workspace cepat untuk memproses data.
2. Registers merupakan penyimpanan sangat cepat dan kecil di dalam CPU.
3. Cache menyimpan data yang sering digunakan CPU.
4. RAM menyimpan program dan data aktif serta bersifat volatile.
5. Virtual Memory menggunakan storage ketika RAM tidak mencukupi, tetapi jauh lebih lambat.
6. ROM menyimpan firmware startup dan bersifat non-volatile.
7. Storage menyimpan data jangka panjang dan bersifat non-volatile.
8. Perubahan yang belum disimpan dapat hilang karena belum ditulis ke storage.
9. Memory dan storage memiliki fungsi berbeda tetapi saling melengkapi.

## 13. Knowledge Check

### Pertanyaan

1. Apa fungsi utama Registers?
2. Cache memory digunakan untuk apa?
3. Apa yang dapat dilakukan OS ketika RAM tidak mencukupi?
4. Mengapa Virtual Memory lebih lambat daripada RAM?
5. Apa fungsi ROM dalam komputer?
6. Mengapa perubahan file yang belum disimpan bisa hilang ketika editor ditutup?

### Jawaban dan Pembahasan

1. **Menyimpan data yang sedang digunakan CPU.** Registers menampung nilai yang dipakai langsung dalam pemrosesan.
2. **Menyimpan data atau instruksi yang sering digunakan CPU.** Cache mengurangi waktu tunggu CPU.
3. **Menggunakan Virtual Memory pada storage.** OS dapat memindahkan memory pages ke swap file atau pagefile.
4. **Storage memiliki latency lebih tinggi daripada DRAM.** Karena itu akses Virtual Memory lebih lambat.
5. **Menyimpan firmware startup.** Firmware seperti BIOS/UEFI membantu inisialisasi hardware ketika boot.
6. **Perubahan masih berada di RAM dan belum ditulis ke storage.** Ketika aplikasi ditutup tanpa menyimpan, perubahan tersebut dapat hilang.

## Referensi

- KodeKloud — Computer Architecture, Lesson: Memory and Storage Working Together (documentation dan video transcript yang dipelajari).
- Kubernetes Documentation: https://kubernetes.io/docs/
- Wikipedia — Computer Memory: https://en.wikipedia.org/wiki/Computer_memory
- Wikipedia — CPU Cache: https://en.wikipedia.org/wiki/CPU_cache
- Wikipedia — Virtual Memory: https://en.wikipedia.org/wiki/Virtual_memory
- How-To Geek — Understanding SSD vs HDD: https://www.howtogeek.com/356198/what-is-the-difference-between-ssd-and-hdd/
