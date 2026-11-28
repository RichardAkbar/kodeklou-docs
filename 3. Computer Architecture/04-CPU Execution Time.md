# Lesson 04 — CPU Execution Time

---

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

1. Memahami hubungan jumlah CPU cores dengan execution time.
2. Menjelaskan mengapa penambahan core tidak selalu meningkatkan performa secara linear.
3. Memahami limited parallelism, resource contention, dan coordination overhead.
4. Menjelaskan konsep diminishing returns.
5. Memahami dasar Amdahl's Law.
6. Mengetahui kapan GPU lebih sesuai untuk workload yang membutuhkan parallelism besar.

## 2. Hubungan CPU Cores dengan Execution Time

Menambah processing power biasanya dapat meningkatkan performa, tetapi hubungannya tidak selalu linear.

Secara umum, beberapa CPU cores dapat mengerjakan bagian workload secara paralel. Namun, penambahan core tidak otomatis membuat waktu penyelesaian berkurang dengan proporsi yang sama.

Peningkatan performa bergantung pada:
- Seberapa banyak pekerjaan yang dapat dibagi dan dijalankan secara paralel.
- Bagian pekerjaan yang harus berjalan secara serial.
- Resource hardware yang digunakan bersama.
- Biaya koordinasi dan sinkronisasi antarbagian pekerjaan.

Karena itu, menggandakan jumlah core atau clock speed jarang sekali membuat execution time menjadi tepat setengahnya.

## 3. Analogi MOBO Restaurant

KodeKloud menggunakan analogi restoran MOBO untuk menjelaskan efek penambahan jumlah pekerja.

Cody memesan sashimi. Hasil contoh dalam materi:

| Hari | Jumlah chef | Waktu penyelesaian |
|---|---:|---:|
| Monday | 1 chef | 12 menit |
| Tuesday | 2 chefs | 7 menit |
| Friday | 3 chefs | 6 menit |

Mengapa dua chef tidak menyelesaikan pesanan dalam 6 menit dan tiga chef tidak menyelesaikannya dalam 4 menit?

Karena para chef harus berbagi:
- Bahan makanan.
- Peralatan.
- Ruang kerja dan meja persiapan.

Semakin banyak chef yang bekerja pada ruang dan resource yang sama, semakin besar kemungkinan mereka saling menunggu atau menghambat.

### Hubungannya dengan CPU

| Analogi restoran | Konsep CPU |
|---|---|
| Chef | CPU core |
| Pesanan yang dikerjakan | Workload |
| Bahan dan peralatan bersama | Shared hardware resources |
| Chef saling menghambat | Resource contention |
| Koordinasi antar-chef | Coordination overhead |

Analogi ini menunjukkan bahwa penambahan core dapat mempercepat pekerjaan yang bisa dibagi, tetapi resource bersama dan koordinasi membatasi peningkatan performa.

## 4. Demo: Mengukur Execution Time vs Number of Cores

Dokumentasi KodeKloud memperlihatkan demo program Python yang menjalankan workload komputasi menggunakan jumlah CPU cores berbeda, dari 1 hingga 8.

Perintah untuk menjalankan demo:

```bash
python3 cpu_demo.py
```

Program mengukur waktu penyelesaian workload pada setiap jumlah core, kemudian menampilkan hasilnya sebagai grafik.

### 4.1 Hasil Pengujian

Contoh hasil pengujian yang dicantumkan dalam dokumentasi:

| Jumlah cores | Execution time |
|---:|---:|
| 1 | 9.94 detik |
| 2 | 6.38 detik |
| 3 | 4.73 detik |
| 4 | 3.71 detik |
| 5 | 3.25 detik |
| 6 | 3.19 detik |
| 7 | 2.97 detik |
| 8 | 2.92 detik |

```mermaid
xychart-beta
    title "Execution Time vs Number of Cores"
    x-axis "Number of Cores" [1, 2, 3, 4, 5, 6, 7, 8]
    y-axis "Execution Time (seconds)" 0 --> 10
    line [9.94, 6.38, 4.73, 3.71, 3.25, 3.19, 2.97, 2.92]
```

### 4.2 Interpretasi Hasil

- Penurunan waktu dari 1 ke 2 cores cukup besar.
- Penambahan core berikutnya masih mengurangi execution time.
- Namun, pengurangan waktu semakin kecil ketika jumlah core bertambah.

Hal tersebut menunjukkan bahwa peningkatan performa tidak linear terhadap jumlah core.

**Catatan:** Angka tersebut merupakan contoh hasil satu kali pengujian pada dokumentasi KodeKloud. Hasil aktual dapat berbeda tergantung hardware, operating system, dan workload.

### 4.3 Peran Operating System

Operating System menjadwalkan pekerjaan pada core yang tersedia. Proses background atau layanan OS dapat berjalan pada core lain, sehingga core yang tidak secara khusus digunakan oleh demo masih dapat menunjukkan aktivitas.

## 5. Penyebab Diminishing Returns

Dokumentasi menjelaskan dua sumber utama diminishing returns.

### 5.1 Limited Parallelism

Tidak semua bagian workload dapat dijalankan secara paralel.

Sebagian pekerjaan harus menunggu hasil pekerjaan sebelumnya. Bagian yang harus berjalan secara berurutan disebut bagian **serial**.

Contoh konseptual:

```text
Task A → Task B → Task C
```

Jika Task B membutuhkan hasil Task A, keduanya tidak dapat sepenuhnya dijalankan bersamaan.

Menambahkan core tidak otomatis mempercepat bagian pekerjaan yang memang harus berjalan secara serial.

### 5.2 Shared Resource Contention

Beberapa core dapat membutuhkan resource yang sama, misalnya:

- Memory bandwidth.
- Cache.
- Buses.

Ketika beberapa core bersaing menggunakan resource tersebut, terjadi **resource contention**. Core dapat menghabiskan waktu menunggu akses ke resource yang dibutuhkan.

### 5.3 Coordination dan Synchronization Overhead

Pekerjaan yang dibagi ke beberapa core membutuhkan koordinasi. Misalnya, bagian pekerjaan harus dibagi, hasilnya disinkronkan, dan hasil akhir digabungkan.

Aktivitas koordinasi ini juga membutuhkan waktu. Jika overhead terlalu besar, keuntungan dari penambahan core menjadi lebih kecil.

## 6. Diminishing Returns

**Diminishing returns** adalah kondisi ketika penambahan resource masih meningkatkan performa, tetapi peningkatan tambahan yang diperoleh semakin kecil.

Berdasarkan contoh demo:

- 1 core membutuhkan 9.94 detik.
- 2 cores membutuhkan 6.38 detik.
- 4 cores membutuhkan 3.71 detik.
- 8 cores membutuhkan 2.92 detik.

Penambahan core tetap membantu workload pada demo, tetapi hasilnya tidak sebanding secara linear dengan jumlah core.

Kesimpulannya, jumlah core harus dipertimbangkan bersama kemampuan workload untuk diparalelkan dan ketersediaan resource sistem.

## 7. Amdahl's Law

**Amdahl's Law** menjelaskan batas teoritis peningkatan performa ketika sebagian pekerjaan dapat dijalankan secara paralel dan sebagian lainnya harus berjalan secara serial.

Rumus dasar:

\[
S(N)=\frac{1}{(1-P)+\frac{P}{N}}
\]

Keterangan:

| Simbol | Arti |
|---|---|
| \(S(N)\) | Speedup teoritis |
| \(P\) | Proporsi pekerjaan yang dapat diparalelkan |
| \(N\) | Jumlah processor atau core |
| \(1-P\) | Proporsi pekerjaan yang harus berjalan secara serial |

### 7.1 Contoh Perhitungan

Misalnya:
- 80% workload dapat diparalelkan.
- 20% workload harus berjalan secara serial.
- Workload dijalankan dengan 4 cores.

Maka:

\[
S(4)=\frac{1}{(1-0.8)+\frac{0.8}{4}}
\]

\[
S(4)=\frac{1}{0.2+0.2}
\]

\[
S(4)=2.5
\]

Speedup teoritisnya adalah **2.5 kali**, bukan 4 kali.

Contoh ini menunjukkan bahwa bagian serial membatasi speedup yang bisa diperoleh, walaupun jumlah core ditambah.

## 8. CPU dan GPU untuk Parallel Processing

Pada akhir lesson, KodeKloud menjelaskan bahwa beberapa workload membutuhkan parallelism yang sangat besar.

| CPU | GPU |
|---|---|
| Memiliki core yang relatif lebih sedikit dibandingkan GPU modern | GPU modern memiliki ribuan parallel execution units |
| Dirancang untuk menangani beragam jenis instruksi dan workload | Cocok untuk jenis pekerjaan yang dapat dibagi menjadi banyak operasi paralel |
| Digunakan untuk pemrosesan umum dan pekerjaan sistem | Banyak digunakan untuk graphics dan workload machine learning |

Contoh workload yang dapat memanfaatkan GPU:
- Graphics processing.
- Machine learning.
- Simulasi dan komputasi paralel berskala besar.

GPU tidak selalu lebih cepat daripada CPU untuk setiap pekerjaan. Kesesuaiannya bergantung pada karakteristik workload dan seberapa banyak pekerjaan yang dapat dijalankan secara paralel.

## 9. Kaitan dengan DevOps, Cloud, dan SRE

> Bagian ini merupakan penerapan praktis dari konsep lesson, bukan pembahasan langsung dari materi KodeKloud.

### 9.1 DevOps

- Build dan test dalam CI/CD dapat dijalankan paralel jika pipeline dan tool mendukungnya.
- Menambah core pada runner dapat membantu workload yang dapat diparalelkan.
- Jika pipeline memiliki tahapan serial atau bottleneck lain, menambah core belum tentu memberikan peningkatan signifikan.

### 9.2 Cloud Engineering

- Jumlah vCPU bukan satu-satunya faktor dalam memilih instance.
- Pertimbangkan karakteristik aplikasi, kemampuan parallelism, memory, dan resource bersama.
- Lakukan pengukuran workload sebelum dan sesudah perubahan kapasitas untuk mengetahui dampak scaling.

### 9.3 SRE

- Ketika aplikasi lambat, identifikasi bottleneck sebelum menambah CPU.
- Periksa apakah workload bersifat serial atau paralel.
- Evaluasi kemungkinan resource contention dan penggunaan resource bersama.
- Bandingkan execution time dan throughput sebelum serta sesudah perubahan.

Tujuannya adalah melakukan capacity planning berdasarkan kebutuhan workload, bukan hanya memperbesar jumlah core.

## 10. Poin yang Wajib Diingat

1. Penambahan CPU cores dapat meningkatkan performa workload yang bisa diparalelkan.
2. Peningkatan performa tidak selalu linear terhadap jumlah core.
3. Diminishing returns terjadi ketika manfaat tambahan dari penambahan resource semakin kecil.
4. Limited parallelism membatasi jumlah pekerjaan yang dapat berjalan bersamaan.
5. Resource contention terjadi ketika beberapa core bersaing menggunakan resource bersama.
6. Coordination dan synchronization membutuhkan waktu tambahan.
7. Amdahl's Law menjelaskan batas speedup akibat bagian pekerjaan yang harus berjalan secara serial.
8. GPU cocok untuk workload yang membutuhkan parallelism sangat besar.
9. GPU tidak otomatis lebih cepat daripada CPU untuk semua jenis workload.
10. Bottleneck perlu diidentifikasi sebelum menambah resource.

## 11. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman.

1. Mengapa penambahan CPU cores tidak selalu membuat execution time berkurang secara linear?
2. Dalam analogi MOBO Restaurant, apa yang digambarkan oleh chef?
3. Apa yang dimaksud dengan resource contention?
4. Mengapa penambahan core dari 1 ke 2 pada demo memberikan pengurangan waktu yang lebih besar daripada beberapa penambahan core berikutnya?
5. Apa yang dimaksud dengan diminishing returns?
6. Menurut Amdahl's Law, mengapa bagian pekerjaan yang berjalan secara serial membatasi speedup?
7. Mengapa GPU cocok untuk workload yang membutuhkan parallelism sangat besar?
8. Jika CI/CD pipeline berjalan lambat, mengapa menambah CPU runner belum tentu menyelesaikan masalah?

<details>
<summary><strong>Kunci Jawaban</strong></summary>

1. Karena tidak semua pekerjaan dapat diparalelkan dan beberapa core berbagi resource serta membutuhkan koordinasi.
2. Chef menggambarkan CPU core yang mengerjakan bagian dari workload.
3. Resource contention adalah kondisi ketika beberapa core atau proses membutuhkan resource yang sama pada waktu bersamaan.
4. Karena peningkatan core berikutnya tetap dibatasi oleh bagian serial, resource contention, dan coordination overhead.
5. Kondisi ketika penambahan resource masih meningkatkan performa, tetapi manfaat tambahannya semakin kecil.
6. Karena bagian serial harus diselesaikan secara berurutan dan tidak dapat dipercepat hanya dengan menambah core.
7. GPU modern memiliki banyak execution units yang dapat menjalankan operasi paralel dalam jumlah besar.
8. Karena bottleneck dapat berasal dari proses serial, resource contention, memory bandwidth, atau faktor lain, bukan hanya jumlah CPU cores.

</details>

## 12. Referensi

- KodeKloud — Computer Architecture, Module: Computer Components, Lesson: CPU Execution Time.
- Dokumentasi dan transcript video KodeKloud yang digunakan dalam pembelajaran lesson ini.
- [Amdahl's Law — Wikipedia](https://en.wikipedia.org/wiki/Amdahl%27s_law)
- [Graphics Processing Unit — Wikipedia](https://en.wikipedia.org/wiki/Graphics_processing_unit)

---

**Status:** Lesson 04 selesai dipelajari dan didokumentasikan.
