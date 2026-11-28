# Lesson 07 — Memory vs Storage

---

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

1. Menjelaskan perbedaan volatile dan non-volatile memory.
2. Mengklasifikasikan jenis memory dan storage, termasuk registers, cache, DRAM, SSD, HDD, virtual memory, dan cloud storage.
3. Menjelaskan trade-off access speed, latency, bandwidth, cost per GB, dan durability.
4. Memahami mengapa kekurangan RAM dapat menyebabkan sistem lambat meskipun CPU dan GPU tidak bekerja maksimal.

## 2. Mengapa Komputer Bisa Lambat Padahal CPU dan GPU Bagus?

Dokumentasi menggunakan skenario perusahaan yang membeli laptop dengan CPU dan GPU yang cukup kuat untuk tim desain. Namun, tim tersebut masih mengalami slowdown, freezing, dan lag ketika mengerjakan project besar.

Langkah awal investigasi adalah memeriksa performance monitor untuk melihat CPU, GPU, memory, dan disk activity.

Hasil pemeriksaan pada skenario:

- CPU dan GPU masih berada dalam batas penggunaan normal.
- RAM sudah penuh.
- Sistem mulai menggunakan virtual memory dengan memindahkan memory pages ke disk.

Ketika RAM tidak mencukupi, sistem dapat melakukan **swapping/paging** ke storage. Akses disk jauh lebih lambat daripada akses RAM, sehingga sistem secara keseluruhan terasa lambat.

### Contoh Kasus

| Komponen | Kapasitas |
|---|---:|
| Storage | 512 GB |
| RAM | 4 GB |

Storage 512 GB tidak menggantikan fungsi RAM. RAM dirancang untuk menyediakan data aktif kepada CPU dengan kecepatan jauh lebih tinggi daripada storage.

**Inti konsep:** bottleneck komputer tidak selalu berasal dari CPU atau GPU. Memory dan storage juga dapat membatasi performa.

## 3. Tujuan dan Fungsi RAM vs Storage

- **RAM:** menyimpan working set, yaitu data dan instruksi yang sedang digunakan oleh proses aktif. RAM bersifat volatile dan sangat cepat.
- **Storage:** menyimpan file dan aplikasi dalam jangka panjang. Storage bersifat non-volatile dan umumnya memiliki kapasitas lebih besar, tetapi latency lebih tinggi daripada RAM.

| Aspek | RAM | Storage |
|---|---|---|
| Fungsi | Temporary working memory | Long-term data storage |
| Kecepatan akses | Sangat cepat | Lebih lambat |
| Sifat | Volatile | Non-volatile |
| Ketika listrik mati | Isi RAM hilang | Data tetap tersimpan |
| Contoh | DRAM | SSD, HDD |

### 3.1 Volatile Memory

**Volatile Memory** kehilangan isinya ketika aliran listrik dimatikan.

Contoh yang dibahas dalam materi:
- DRAM / system RAM.
- CPU Cache.
- CPU Registers.

### 3.2 Non-Volatile Memory

**Non-Volatile Memory** mempertahankan data meskipun tidak ada aliran listrik.

Contoh:
- NAND Flash pada SSD.
- HDD.
- ROM atau flash-based firmware storage.

## 4. Tiga Aspek Perbandingan Memory dan Storage

Dokumentasi membandingkan RAM dan storage berdasarkan access method, physical composition, dan architecture.

### 4.1 Access Method

**Random Access Memory (RAM)** memungkinkan sistem mengakses alamat memory secara langsung. Waktu akses relatif konstan, tidak bergantung pada lokasi alamat yang diakses. Hal ini sesuai untuk workload CPU yang membutuhkan pembacaan dan penulisan data secara cepat dan acak.

**Sequential access** mengharuskan data dibaca dalam urutan tertentu. Magnetic tape merupakan contoh media sequential-access.

HDD tradisional relatif lambat untuk random access karena:
- **Mechanical seek time:** waktu yang diperlukan head untuk berpindah ke lokasi data.
- **Rotational latency:** waktu menunggu sektor disk berputar ke posisi yang tepat.

SSD meningkatkan throughput dan menghilangkan banyak keterlambatan mekanis, tetapi latency SSD tetap tidak menyamai DRAM.

### 4.2 Physical Composition

| Teknologi | Cara kerja / komponen | Karakteristik |
|---|---|---|
| DRAM | Capacitors dan transistors | Sangat cepat, volatile |
| NAND Flash | Menyimpan data dengan menjebak electrical charge di memory cells | Non-volatile; write endurance terbatas dibandingkan RAM |
| HDD | Magnetic platters dan moving heads | Kapasitas besar, cost per GB rendah, random access lebih lambat |

DRAM menggunakan proses charge/discharge untuk menyimpan dan membaca nilai. Karena bersifat volatile, DRAM kehilangan data ketika daya dimatikan.

NAND Flash mempertahankan data tanpa daya sehingga sesuai untuk penyimpanan jangka panjang pada SSD.

HDD menyimpan data secara magnetik pada platter dan menggunakan komponen mekanis untuk membaca serta menulis data.

### 4.3 Architecture dan Memory Channels

Cara memory terhubung ke CPU memengaruhi latency dan throughput. Bus yang lebih lebar dan beberapa memory channels dapat meningkatkan kemampuan transfer data.

Contoh konfigurasi:
- Dual-channel.
- Triple-channel.
- Quad-channel.

Memory channels bekerja secara paralel untuk mengirim lebih banyak bits per cycle. Analogi sederhananya seperti jalan raya: semakin banyak jalur yang tersedia, semakin banyak kendaraan yang dapat melewati jalan pada waktu yang sama.

Storage menggunakan interface seperti:
- **SATA**
- **NVMe over PCIe**

Interface tersebut dapat menyediakan sequential bandwidth yang tinggi. Namun, latency storage tetap lebih tinggi daripada DDR memory yang terhubung ke memory controller.

**Ingat:** bandwidth dan latency adalah dua metrik yang berbeda. Bandwidth menunjukkan jumlah data yang dapat ditransfer per satuan waktu, sedangkan latency menunjukkan waktu yang diperlukan untuk memulai atau menyelesaikan akses data.

## 5. CPU Memory Hierarchy

Walaupun RAM cepat, RAM tidak berada di dalam CPU core. Data harus melewati sistem bus dan proses tersebut menambahkan latency. Untuk mengurangi waktu tunggu, CPU menggunakan memory hierarchy.

Urutan dari paling cepat hingga paling lambat:

1. Registers.
2. CPU Cache (L1, L2, L3).
3. Main Memory / DRAM.
4. Local Storage (SSD/HDD).
5. Remote / Cloud Storage.

### 5.1 Registers

Registers berada di dalam CPU cores dan merupakan memory tercepat serta berkapasitas paling kecil.

Registers menyimpan data dan instruksi yang sedang diproses CPU, misalnya:
- Operands.
- Pointers.
- Nilai yang sedang digunakan oleh instruksi.

### 5.2 CPU Cache

Cache menyimpan data yang sering diakses agar CPU tidak perlu mengambilnya terus-menerus dari main memory.

Tingkat cache:
- **L1:** sangat cepat dan kecil.
- **L2:** lebih besar daripada L1.
- **L3:** umumnya lebih besar daripada L1 dan L2, tetapi lebih lambat.

Cache dan registers membantu menjaga agar CPU tetap mendapatkan data tanpa harus selalu menunggu akses ke RAM.

### 5.3 Main Memory / DRAM

DRAM merupakan main memory yang menyediakan working store lebih besar bagi proses aktif. Kapasitasnya lebih besar daripada cache, tetapi aksesnya lebih lambat daripada cache dan registers.

### 5.4 Local Storage

Contoh local storage:
- NVMe SSD.
- SATA SSD.
- HDD.

Local storage bersifat non-volatile dan menyediakan kapasitas besar, tetapi latency-nya lebih tinggi daripada DRAM.

### 5.5 Remote / Cloud Storage

Remote atau cloud storage menyimpan data melalui jaringan. Contoh dalam dokumentasi:
- Amazon S3.
- Network File Systems.

Kapasitasnya dapat sangat besar, tetapi akses jaringan menambah latency.

### 5.6 Ringkasan Memory Hierarchy

| Tier | Contoh | Typical latency dalam materi | Volatility | Typical capacity |
|---|---|---:|---|---:|
| Registers | CPU registers | Sub-nanosecond | Volatile | Bytes–KB |
| Cache | L1/L2/L3 | Single-digit ns | Volatile | KB–MB |
| Main memory | DRAM | Tens of ns | Volatile | GB |
| Local storage | NVMe SSD, SATA SSD, HDD | Hundreds of µs hingga ms | Non-volatile | GB–TB |
| Remote/cloud | S3, network file systems | ms hingga 10s+ ms | Non-volatile | Dapat mencapai PB |

<text color="secondary" size="xs">Angka latency dan kapasitas merupakan kisaran ilustratif dari materi, bukan spesifikasi tetap semua perangkat.</text>

**Prinsip memory hierarchy:** semakin dekat memory ke CPU, umumnya semakin cepat aksesnya, semakin kecil kapasitasnya, dan semakin tinggi cost per GB.

## 6. ROM dan Firmware

**ROM (Read-Only Memory)** atau flash-based firmware storage merupakan non-volatile memory yang menyimpan instruksi penting untuk proses startup komputer.

Contoh firmware:
- BIOS.
- UEFI.

ROM/firmware storage mempertahankan data tanpa daya dan tidak dirancang untuk penulisan ulang secara sering. Firmware membantu komputer menjalankan instruksi awal saat proses booting.

## 7. Virtual Memory, Swapping, dan Paging

**Virtual Memory** memungkinkan operating system menggunakan storage sebagai pendukung ketika kapasitas RAM fisik tidak mencukupi.

Ketika sistem kekurangan RAM, operating system dapat memindahkan memory pages ke storage. Aktivitas ini dikenal sebagai **paging** atau **swapping**.

### 7.1 Alur Sederhana

```text
Aplikasi menggunakan RAM
          |
          v
RAM mulai penuh / memory pressure
          |
          v
Operating System memindahkan
sebagian memory pages ke storage
          |
          v
Data yang dipindahkan dibutuhkan lagi
          |
          v
Sistem mengambilnya kembali dari storage
          |
          v
Akses lebih lambat dibandingkan RAM
```

Disk-based swapping jauh lebih lambat daripada akses DRAM. Akibatnya:
- Aplikasi merespons lebih lambat.
- Sistem mengalami lag.
- Dapat terjadi freezing atau poor responsiveness.

Virtual memory membantu sistem menangani keterbatasan RAM, tetapi storage bukan pengganti RAM dari sisi kecepatan.

## 8. Trade-off: Latency, Bandwidth, Cost, dan Durability

| Metrik | Makna |
|---|---|
| Latency | Waktu yang dibutuhkan untuk mengakses data |
| Bandwidth | Jumlah data yang dapat ditransfer dalam satuan waktu |
| Cost per GB | Biaya untuk setiap gigabyte kapasitas |
| Durability | Kemampuan media mempertahankan data dalam jangka panjang |

Secara umum, memory yang lebih cepat memiliki cost per GB lebih tinggi. Storage yang lebih lambat menyediakan kapasitas lebih besar dengan biaya per GB lebih rendah.

Pemilihan memory/storage perlu mempertimbangkan kebutuhan performa, kapasitas, biaya, dan persistensi data.

## 9. Troubleshooting Sistem yang Lambat

Dokumentasi menyarankan beberapa prioritas saat mendiagnosis sistem yang lambat:

1. Periksa RAM usage.
2. Periksa paging metrics.
3. Pastikan working set aplikasi penting dapat ditampung dalam RAM.
4. Periksa disk activity dan penggunaan virtual memory.
5. Pertimbangkan RAM dengan kapasitas yang cukup serta konfigurasi frequency/channel yang sesuai sebelum hanya meningkatkan kapasitas storage.

Jika CPU dan GPU tidak menunjukkan penggunaan tinggi tetapi sistem terasa lambat, periksa memory pressure dan disk activity. CPU mungkin sedang menunggu data yang lambat tersedia.

**Contoh:** laptop dengan storage 512 GB dan RAM 4 GB masih dapat mengalami lag pada workload besar. Mengganti storage 512 GB menjadi 1 TB tidak otomatis mengatasi kekurangan RAM.

## 10. Relevansi Praktis untuk DevOps, Cloud, dan SRE

Bagian ini merupakan konteks penerapan praktis dari konsep lesson.

### 10.1 Server Performance Monitoring

Pantau:
- RAM utilization.
- Disk usage dan disk I/O.
- Paging atau swapping activity.
- Working set aplikasi.

### 10.2 Capacity Planning

Perkirakan kebutuhan memory aplikasi dan service sebelum deployment. Pastikan kapasitas RAM sesuai dengan beban kerja agar memory pressure tidak mengganggu performa.

### 10.3 Cloud Infrastructure

Saat memilih cloud instance, jangan hanya melihat vCPU dan storage. Perhatikan juga kapasitas RAM serta karakteristik workload yang akan dijalankan.

### 10.4 Troubleshooting

Jika aplikasi lambat sementara CPU usage tidak tinggi, periksa RAM, paging, dan disk I/O. Sumber bottleneck tidak selalu CPU.

## 11. Key Takeaways

1. RAM menyimpan working data sementara, sedangkan storage menyimpan data jangka panjang.
2. Volatile memory kehilangan data ketika daya dimatikan; non-volatile memory mempertahankan data tanpa daya.
3. DRAM menggunakan capacitors dan transistors; SSD menggunakan NAND flash; HDD menggunakan magnetic platters dan moving heads.
4. Dual-, triple-, dan quad-channel memory meningkatkan throughput transfer data.
5. Memory hierarchy terdiri dari registers, cache, DRAM, local storage, dan remote/cloud storage.
6. Registers merupakan memory tercepat dan terkecil di dalam CPU cores.
7. Cache menyimpan data yang sering diakses agar CPU tidak selalu mengambilnya dari RAM.
8. ROM atau firmware storage menyimpan instruksi penting untuk startup.
9. Virtual memory dapat menggunakan storage ketika RAM tidak cukup, tetapi swapping jauh lebih lambat daripada akses RAM.
10. Saat troubleshooting, periksa RAM usage, paging metrics, working set, dan disk activity.

## 12. Knowledge Check

### Pertanyaan

**1. Apa perbedaan utama RAM dan Storage?**

A. RAM menyimpan data permanen, sedangkan Storage hanya sementara.  
B. RAM digunakan sebagai working memory, sedangkan Storage menyimpan data jangka panjang.  
C. RAM dan Storage memiliki kecepatan yang sama.  
D. Storage selalu lebih cepat daripada RAM.

**2. Apa arti Volatile Memory?**

A. Data tetap tersimpan ketika listrik mati.  
B. Data hanya dapat dibaca satu kali.  
C. Data hilang ketika aliran listrik dimatikan.  
D. Data disimpan melalui jaringan.

**3. Teknologi apa yang digunakan DRAM?**

A. Magnetic platters dan moving heads.  
B. Capacitors dan transistors.  
C. NAND flash cells.  
D. Optical discs.

**4. Apa fungsi Dual-Channel atau Quad-Channel RAM?**

A. Menambah kapasitas storage.  
B. Mengurangi jumlah CPU cores.  
C. Meningkatkan throughput transfer data melalui beberapa memory channels.  
D. Mengubah RAM menjadi Non-Volatile Memory.

**5. Manakah urutan Memory Hierarchy dari paling cepat hingga paling lambat?**

A. HDD → SSD → RAM → Cache → Registers.  
B. Registers → Cache → RAM → Local Storage → Remote/Cloud Storage.  
C. RAM → Registers → HDD → Cache → SSD.  
D. Cloud Storage → RAM → Cache → Registers → SSD.

**6. Apa fungsi CPU Cache?**

A. Menyimpan data permanen seperti HDD.  
B. Menyimpan data yang sering diakses agar CPU dapat mengambilnya lebih cepat.  
C. Menggantikan fungsi GPU.  
D. Menyimpan firmware BIOS saja.

**7. Apa yang terjadi ketika sistem kehabisan RAM dan menggunakan swapping?**

A. Storage menjadi lebih cepat daripada RAM.  
B. CPU otomatis berhenti bekerja.  
C. Memory pages dipindahkan ke storage dan aksesnya menjadi lebih lambat.  
D. Semua data aplikasi langsung terhapus.

**8. Mengapa laptop dengan storage 512 GB dan RAM 4 GB masih bisa lambat?**

A. Karena kapasitas storage tidak dapat menggantikan kecepatan dan kapasitas RAM.  
B. Karena storage terlalu besar.  
C. Karena RAM dan storage memiliki fungsi identik.  
D. Karena CPU tidak membutuhkan RAM.

### Kunci Jawaban dan Pembahasan

| No. | Jawaban | Pembahasan |
|---:|:---:|---|
| 1 | B | RAM menampung working data aplikasi, sedangkan storage menyimpan data jangka panjang. |
| 2 | C | Volatile memory kehilangan isi ketika daya dimatikan. |
| 3 | B | DRAM menggunakan capacitors dan transistors. |
| 4 | C | Multiple memory channels meningkatkan throughput transfer data. |
| 5 | B | Registers, Cache, RAM, Local Storage, kemudian Remote/Cloud Storage. |
| 6 | B | Cache menyimpan data yang sering diakses agar CPU tidak selalu mengambilnya dari RAM. |
| 7 | C | Swapping memindahkan memory pages ke storage yang memiliki latency lebih tinggi daripada RAM. |
| 8 | A | Storage besar tidak dapat menggantikan RAM yang cepat untuk menampung working set aplikasi. |

## 13. Referensi

- KodeKloud — Computer Architecture, Lesson: Memory vs Storage.
- [Understanding Virtual Memory and Paging](https://en.wikipedia.org/wiki/Virtual_memory).
- [DRAM](https://en.wikipedia.org/wiki/DRAM).
- [SSD vs HDD](https://www.howtogeek.com/356275/ssd-vs-hdd-whats-the-difference/).
- [Memory Hierarchy](https://en.wikipedia.org/wiki/Memory_hierarchy).

---
