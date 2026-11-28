# Lesson 02 — CPU Introduction

**Course:** Computer Architecture  
**Module:** Computer Components  
**Lesson:** CPU Introduction  
**Sumber utama:** Dokumentasi dan transcript video KodeKloud  
**Fokus:** Komponen CPU, cara CPU memproses instruksi, cores, threads, multitasking, multithreading, dan clock speed.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

1. Mengidentifikasi komponen utama pada CPU.
2. Menjelaskan bagaimana CPU memproses instruksi.
3. Memahami konsep multitasking dan multithreading.
4. Menjelaskan perbedaan core dan thread.
5. Memahami arti jumlah core, thread, dan clock speed dalam spesifikasi CPU.

## 2. Pengertian CPU

**Central Processing Unit (CPU)** adalah komponen komputer yang menjalankan instruksi dan memproses data. CPU sering disebut sebagai *brain of the computer* karena menjalankan instruksi dari program dan mengoordinasikan pekerjaan pemrosesan.

CPU bekerja bersama komponen lain, seperti RAM dan perangkat input/output. Instruksi dan data yang diperlukan proses akan diambil dari memori, diproses oleh CPU, lalu hasilnya dapat disimpan kembali atau diteruskan ke komponen lain.

## 3. Komponen Utama CPU

CPU modern memiliki beberapa bagian penting yang bekerja bersama.

### 3.1 Cores

**Core** adalah unit pemrosesan di dalam CPU yang dapat menjalankan instruksi. CPU dengan beberapa core memiliki beberapa unit pemrosesan sehingga sejumlah pekerjaan dapat dijalankan secara paralel.

Contoh:
- Single-core: memiliki satu core pemrosesan.
- Quad-core: memiliki empat core pemrosesan.
- CPU dengan banyak core dapat menangani lebih banyak pekerjaan secara bersamaan, bergantung pada dukungan software dan karakteristik workload.

### 3.2 Processor Graphics

Sebagian CPU memiliki **integrated graphics**, yaitu kemampuan pemrosesan grafis yang terintegrasi di dalam processor. Komponen ini dapat menangani kebutuhan tampilan tanpa harus selalu menggunakan discrete graphics card terpisah.

### 3.3 System Agent / Memory Controller

**System agent** membantu mengatur komunikasi antara bagian CPU dan komponen sistem lainnya. Di dalam rancangan processor, memory controller berperan dalam mengelola komunikasi dengan RAM.

Bagian ini membantu perpindahan data antara CPU, memori, dan perangkat sistem lainnya.

### 3.4 Cache

**Cache** adalah memori berkecepatan tinggi yang berada di dalam atau sangat dekat dengan CPU. Cache menyimpan data dan instruksi yang kemungkinan akan digunakan kembali agar CPU tidak selalu harus mengambilnya dari RAM yang relatif lebih lambat.

Tingkatan cache yang umum:

| Jenis | Karakteristik umum |
|---|---|
| L1 Cache | Sangat cepat dan berukuran kecil; dekat dengan core |
| L2 Cache | Kapasitas lebih besar daripada L1, dengan kecepatan yang umumnya lebih rendah |
| L3 Cache | Kapasitas lebih besar dan umumnya dapat digunakan bersama oleh beberapa core |

Tujuan cache adalah mengurangi waktu tunggu CPU ketika membutuhkan data atau instruksi.

## 4. Core dan Thread

Core dan thread saling berhubungan, tetapi bukan hal yang sama.

- **Core** adalah unit pemrosesan fisik di dalam CPU.
- **Thread** adalah alur eksekusi instruksi. Dalam spesifikasi CPU, jumlah thread biasanya merujuk pada jumlah logical processor yang dapat dijadwalkan oleh operating system.

Teknologi seperti **Simultaneous Multithreading (SMT)** memungkinkan satu physical core menangani lebih dari satu thread secara bersamaan. Pada processor Intel, teknologi sejenis dikenal sebagai Hyper-Threading pada model yang mendukungnya.

SMT membantu memanfaatkan resource core dengan lebih baik. Namun, dua thread pada satu core tidak berarti performanya otomatis dua kali lipat dibandingkan satu thread.

### Contoh perhitungan core dan thread

Pada contoh processor hybrid yang digunakan dalam materi:

- 8 Performance-cores (P-cores), masing-masing mendukung 2 threads.
- 12 Efficient-cores (E-cores), masing-masing mendukung 1 thread.

Perhitungannya:

| Jenis core | Jumlah core | Thread per core | Total thread |
|---|---:|---:|---:|
| P-cores | 8 | 2 | 16 |
| E-cores | 12 | 1 | 12 |
| **Total** | **20** | — | **28** |

Jadi, processor dengan 20 physical cores pada contoh tersebut memiliki 28 logical threads.

## 5. Multitasking dan Multithreading

### 5.1 Multitasking

**Multitasking** adalah kemampuan operating system menjalankan beberapa program atau proses seolah-olah berjalan bersamaan.

Pada sistem dengan satu core, operating system dapat membagi waktu CPU untuk beberapa proses. Perpindahan CPU dari satu proses atau thread ke proses atau thread lain disebut **context switching**.

### 5.2 Multithreading

**Multithreading** memungkinkan sebuah program menjalankan beberapa thread. Thread-thread tersebut dapat mengerjakan bagian tugas yang berbeda.

Pada CPU yang mendukung SMT, satu physical core dapat menjalankan lebih dari satu logical thread. Tujuannya adalah meningkatkan pemanfaatan resource CPU ketika satu thread tidak menggunakan seluruh resource yang tersedia.

### 5.3 Perbedaan singkat

| Konsep | Penjelasan |
|---|---|
| Multitasking | Menjalankan atau menjadwalkan beberapa proses/program |
| Multithreading | Menjalankan beberapa thread dalam satu proses atau aplikasi |
| Context switching | Perpindahan eksekusi CPU dari satu proses/thread ke proses/thread lain |
| Parallel processing | Beberapa pekerjaan benar-benar dieksekusi pada core berbeda secara bersamaan |

## 6. Clock Speed

**Clock speed** menunjukkan frekuensi kerja clock CPU dan biasanya dinyatakan dalam Hertz (Hz), sering kali Gigahertz (GHz).

Contoh:
- 1 GHz = 1 miliar siklus clock per detik.
- 5.6 GHz = 5.6 miliar siklus clock per detik.

Clock cycle adalah satu siklus sinyal clock. Namun, bukan berarti setiap instruksi CPU selalu selesai dalam satu siklus. Satu instruksi dapat membutuhkan beberapa siklus, sementara CPU modern juga menggunakan teknik seperti pipelining dan beberapa execution units untuk menjalankan pekerjaan secara efisien.

### 6.1 Base Clock dan Boost Clock

Processor dapat memiliki frekuensi dasar dan frekuensi maksimum/boost. Boost clock adalah frekuensi yang dapat dicapai dalam kondisi tertentu, bergantung pada faktor seperti beban kerja, konsumsi daya, dan temperatur.

Karena itu, angka maksimum GHz tidak selalu dipertahankan sepanjang waktu.

### 6.2 Apakah GHz lebih tinggi selalu lebih cepat?

Tidak. Clock speed merupakan salah satu faktor performa, bukan satu-satunya.

Performa CPU juga dipengaruhi oleh:
- Arsitektur dan efisiensi processor.
- Jumlah core dan thread.
- Cache.
- Kecepatan dan bandwidth memori.
- Karakteristik aplikasi atau workload.
- Batas daya dan temperatur.

Dua CPU dengan clock speed sama dapat memiliki performa berbeda karena arsitektur dan karakteristik lainnya berbeda.

## 7. Memahami Spesifikasi CPU

Saat membaca spesifikasi CPU, perhatikan beberapa hal berikut:

| Spesifikasi | Makna |
|---|---|
| Cores | Jumlah unit pemrosesan fisik |
| Threads | Jumlah logical execution threads yang didukung |
| Clock speed | Frekuensi kerja CPU |
| Cache | Memori cepat untuk menyimpan data/instruksi yang sering digunakan |
| Integrated graphics | Kemampuan grafis yang terintegrasi pada processor |

Contoh pemilihan secara umum:
- Aktivitas office dan browsing dapat terbantu oleh performa single-thread yang baik dan integrated graphics.
- Compilation, virtualization, dan multitasking berat dapat memanfaatkan jumlah core/thread yang lebih banyak.
- Perlu juga mempertimbangkan batas daya, pendinginan, dukungan memori, dan hasil benchmark untuk workload yang akan dijalankan.

## 8. Ringkasan Cara Kerja CPU

Gambaran sederhana hubungan beberapa komponen:

```mermaid
flowchart TD
    A[Program / Instruksi] --> B[RAM]
    B <--> C[CPU]
    C --- D[CPU Cores]
    C --- E[Cache L1 / L2 / L3]
    C --- F[Memory Controller / System Agent]
    C --> G[Hasil Pemrosesan]
    F <--> B
```

Alur sederhananya:
1. Program dan data tersedia di memori.
2. CPU mengambil instruksi dan data yang dibutuhkan.
3. Cache membantu menyediakan data/instruksi yang sering digunakan.
4. Core menjalankan instruksi.
5. Hasil pemrosesan diteruskan ke memori atau komponen lain sesuai kebutuhan.

Diagram ini merupakan penyederhanaan untuk memahami hubungan komponen, bukan gambaran lengkap desain internal semua processor.

## 9. Kaitan dengan DevOps, Cloud, dan SRE

> Bagian ini merupakan penerapan praktis dari konsep CPU pada materi, bukan pembahasan langsung dari lesson KodeKloud.

Pemahaman CPU berguna ketika mengelola server, virtual machine, container, dan workload production.

### 9.1 DevOps

- Build dan compilation dapat memanfaatkan beberapa core jika proses build mendukung parallel execution.
- Banyak pipeline atau job yang berjalan bersamaan dapat meningkatkan kebutuhan CPU.
- Memahami core dan thread membantu memperkirakan kapasitas runner CI/CD.

### 9.2 Cloud Engineering

- Spesifikasi instance/virtual machine umumnya mencantumkan vCPU.
- Kapasitas CPU perlu disesuaikan dengan jenis workload.
- Clock speed bukan satu-satunya dasar untuk membandingkan performa instance; perhatikan generasi processor dan benchmark workload.

### 9.3 SRE dan Kubernetes

- CPU merupakan salah satu resource utama yang dipantau pada node dan workload.
- Pada Kubernetes, CPU requests digunakan untuk menyatakan kebutuhan resource yang diminta container, sedangkan CPU limits membatasi penggunaan CPU.
- Beban CPU yang tinggi dapat menyebabkan latency meningkat atau workload mengalami throttling ketika dibatasi oleh CPU limit.

Contoh pemeriksaan penggunaan CPU di Linux:

```bash
lscpu
```

Menampilkan informasi arsitektur dan CPU.

```bash
nproc
```

Menampilkan jumlah processing units yang tersedia bagi proses.

```bash
top
```

Memantau proses dan penggunaan CPU secara real-time.

## 10. Poin yang Wajib Diingat

1. CPU menjalankan instruksi dan memproses data.
2. Core adalah unit pemrosesan fisik di dalam CPU.
3. Thread adalah alur eksekusi; SMT memungkinkan satu core menangani beberapa logical threads.
4. Jumlah thread tidak selalu sama dengan jumlah core.
5. Cache membantu CPU mengakses data dan instruksi lebih cepat.
6. Multitasking berkaitan dengan pengelolaan beberapa proses/program oleh operating system.
7. Context switching adalah perpindahan eksekusi dari satu proses/thread ke proses/thread lain.
8. Clock speed diukur dalam Hz; 1 GHz setara dengan satu miliar siklus clock per detik.
9. GHz lebih tinggi tidak otomatis berarti CPU lebih cepat.
10. Performa dipengaruhi arsitektur, core/thread, cache, memori, workload, daya, dan temperatur.

## 11. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman.

1. Apa yang dimaksud dengan CPU core?
2. Sebuah processor memiliki 8 P-cores yang mendukung 2 threads per core dan 12 E-cores yang mendukung 1 thread per core. Berapa total logical threads?
3. Apa fungsi utama CPU cache?
4. Apa yang dimaksud dengan context switching?
5. Apa arti clock speed 5.6 GHz?
6. Apakah CPU dengan GHz lebih tinggi pasti memiliki performa lebih cepat? Jelaskan alasannya.

<details>
<summary><strong>Kunci Jawaban</strong></summary>

1. Core adalah unit pemrosesan fisik di dalam CPU yang menjalankan instruksi.
2. (8 × 2) + (12 × 1) = 16 + 12 = **28 threads**.
3. Cache menyimpan data dan instruksi yang sering atau kemungkinan akan digunakan agar CPU dapat mengaksesnya lebih cepat daripada mengambilnya dari RAM.
4. Context switching adalah perpindahan eksekusi CPU dari satu proses atau thread ke proses atau thread lain.
5. Artinya clock CPU beroperasi pada frekuensi 5.6 miliar siklus per detik. Itu bukan berarti setiap instruksi selesai dalam satu siklus.
6. Tidak. Performa juga dipengaruhi arsitektur, jumlah core/thread, cache, memori, jenis workload, serta batas daya dan temperatur.

</details>

## 12. Referensi

- KodeKloud — Computer Architecture, Module: Computer Components, Lesson: CPU Introduction.
- Dokumentasi dan transcript video KodeKloud yang digunakan dalam pembelajaran lesson ini.

---

**Status:** Lesson 02 selesai dipelajari dan didokumentasikan.
