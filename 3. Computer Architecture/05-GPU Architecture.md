# Lesson 05 — GPU Architecture



---

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

1. Menjelaskan perbedaan arsitektur dan processing model CPU dengan GPU.
2. Memahami bagaimana GPU cores dikelompokkan ke dalam clusters.
3. Menjelaskan fungsi specialized AI hardware seperti Tensor Cores dan Matrix Cores.
4. Memahami peran VRAM capacity dan memory bandwidth.
5. Menjelaskan hubungan clock speed, jumlah cores, dan parallelism.
6. Mempertimbangkan power consumption, cooling, dan performance-per-watt saat memilih GPU.

## 2. Mengapa GPU Dibutuhkan?

Dalam skenario KodeKloud, tim R&D sebuah perusahaan sedang melatih internal chatbot menggunakan data perusahaan. Proses training berjalan lambat ketika hanya mengandalkan CPU.

Penyebabnya, training AI membutuhkan banyak operasi matematika yang dilakukan terhadap dataset berukuran besar. CPU memiliki beberapa core yang kuat, sedangkan GPU dirancang untuk menjalankan banyak operasi serupa secara bersamaan.

GPU cocok untuk workload seperti:

- Rendering pixels pada gambar.
- Menjalankan shaders pada banyak vertices.
- Dense matrix calculations dalam Machine Learning.
- AI model training yang membutuhkan banyak operasi matematika paralel.

Dokumentasi menjelaskan bahwa penggunaan GPU dapat memangkas proses deep learning yang memerlukan waktu berhari-hari pada CPU menjadi hitungan jam dalam konteks workload yang sesuai. Hasil aktual tetap bergantung pada model, dataset, hardware, dan konfigurasi.

## 3. Perbedaan Arsitektur CPU dan GPU

CPU dan GPU dirancang untuk karakteristik pekerjaan yang berbeda.

| Aspek | CPU | GPU |
|---|---|---|
| Cores | Beberapa core yang kuat | Ribuan core yang lebih sederhana |
| Processing model | Serial dan branching; dioptimalkan untuk latency rendah | SIMD/SIMT dan massive parallelism; dioptimalkan untuk throughput tinggi |
| Workload | Complex control flow dan general-purpose tasks | Operasi serupa dalam jumlah besar, misalnya rendering dan matrix math |
| Specialized units | General-purpose dan vector units | Tensor Cores, Matrix Cores, atau AI units |
| Memory | System RAM | High-bandwidth VRAM |
| Clock speed per core | Umumnya lebih tinggi | Umumnya lebih rendah, tetapi core jauh lebih banyak |
| Fokus | Respons cepat untuk tugas individual | Menyelesaikan banyak operasi secara paralel |

### 3.1 Cara Kerja Secara Sederhana

- **CPU:** memiliki sejumlah kecil core yang kuat. Setiap core dapat menangani instruksi kompleks, branching, dan berbagai jenis pekerjaan.
- **GPU:** memiliki sangat banyak core yang lebih sederhana. Banyak core dapat mengerjakan operasi serupa pada bagian data yang berbeda secara bersamaan.

Contoh: ketika sebuah gambar perlu dirender, banyak pixel dapat diproses secara paralel. Dalam Machine Learning, operasi matrix multiplication yang besar juga dapat dibagi ke banyak unit komputasi.

**Inti konsep:** GPU bukan pengganti CPU untuk semua jenis pekerjaan. GPU unggul ketika workload dapat dibagi menjadi banyak operasi paralel, sedangkan CPU tetap penting untuk mengatur alur program dan menangani pekerjaan yang kompleks atau bercabang.

## 4. GPU Cores dan Clusters

GPU memiliki ribuan GPU cores. Agar core-core tersebut bekerja secara efisien, GPU mengelompokkannya ke dalam clusters.

Nama cluster dapat berbeda berdasarkan vendor:

- **Streaming Multiprocessors (SM):** istilah yang digunakan pada arsitektur NVIDIA.
- **Compute Units (CU):** istilah yang digunakan pada arsitektur AMD.

Cluster mengatur kelompok core agar dapat bekerja secara terkoordinasi atau *in lockstep* untuk meningkatkan throughput dan mengurangi coordination overhead.

### Analogi Pabrik

Bayangkan sebuah pabrik memiliki beberapa tim:

- Tim pertama menangani packaging.
- Tim kedua melakukan assembly.
- Tim ketiga melakukan quality checking.

Setiap tim memiliki tugas yang terkoordinasi dan dapat bekerja secara paralel. Dengan pembagian kerja tersebut, throughput pabrik meningkat dibandingkan jika semua pekerja bekerja sendiri-sendiri tanpa koordinasi.

Pada GPU, clusters membantu mengatur core dan mendistribusikan workload agar banyak kalkulasi dapat dikerjakan secara efisien.

## 5. Specialized AI Hardware

GPU modern dapat memiliki unit khusus untuk mempercepat operasi AI dan Machine Learning, misalnya:

- **Tensor Cores**
- **Matrix Cores**
- **Vendor-specific AI units**

Unit tersebut dirancang untuk mempercepat dense matrix operations yang banyak digunakan dalam neural networks.

### 5.1 Matrix Operations dan Mixed Precision

Training Machine Learning melibatkan banyak matrix multiplication. Specialized AI units dapat menjalankan operasi tersebut dengan throughput yang lebih tinggi.

Materi juga menyebut mixed-precision math, termasuk:

- **FP16:** 16-bit floating-point format.
- **BF16:** 16-bit brain floating-point format.

Penggunaan specialized cores dan mixed precision dapat mempercepat neural-network operations. Materi memberikan ilustrasi: pekerjaan training yang membutuhkan sekitar 12 jam pada GPU tanpa specialized cores dapat selesai dalam sekitar 3 jam atau kurang pada GPU dengan specialized cores. Angka ini merupakan contoh ilustratif, bukan jaminan benchmark untuk semua model atau GPU.

Transcript juga menjelaskan bahwa beberapa consumer-grade GPUs sudah memiliki specialized AI cores sehingga AI training skala lebih kecil dapat dilakukan di komputer pribadi.

## 6. VRAM: Memory untuk GPU

**VRAM (Video RAM)** adalah memory berkecepatan tinggi yang didedikasikan untuk GPU. VRAM menyimpan data yang sedang diproses GPU, misalnya:

- Textures dan frame buffers untuk graphics.
- Matrices dan data berukuran besar untuk Machine Learning.

VRAM memiliki dua karakteristik penting.

### 6.1 VRAM Capacity

Capacity menentukan seberapa besar model atau batch yang dapat disimpan dan diproses di GPU.

- VRAM lebih besar memungkinkan penggunaan model atau batch yang lebih besar.
- Jika kapasitas tidak mencukupi, workload dapat mengalami kehabisan memory.
- Kondisi tersebut dapat memaksa penggunaan batch yang lebih kecil atau transfer data, sehingga proses menjadi lebih lambat.

### 6.2 Memory Bandwidth

Memory bandwidth menunjukkan seberapa cepat data dapat dipindahkan antara VRAM dan GPU compute cores.

Bandwidth tinggi membantu menyediakan data bagi core dengan lebih cepat. Jika data tidak dapat dikirim cukup cepat, GPU cores dapat menghabiskan waktu menunggu data dan throughput menurun.

**Analogi jalan raya:** VRAM capacity menggambarkan seberapa banyak muatan yang dapat ditampung, sedangkan bandwidth menggambarkan seberapa cepat dan banyak data dapat melewati jalur dalam suatu waktu.

> **Ingat:** VRAM capacity dan memory bandwidth adalah dua hal berbeda. Capacity berkaitan dengan jumlah data yang dapat ditampung; bandwidth berkaitan dengan kecepatan perpindahan data.

## 7. Clock Speed vs Parallelism

Clock speed menunjukkan frekuensi kerja core, biasanya dinyatakan dalam GHz. Pada CPU, clock speed per core sering menjadi salah satu indikator performa penting.

GPU menggunakan pendekatan berbeda: GPU mengandalkan jumlah core yang besar dan parallelism. Karena itu, clock speed per core GPU umumnya lebih rendah daripada CPU, tetapi GPU dapat memproses jauh lebih banyak operasi secara bersamaan.

Contoh ilustratif dalam materi:

| Komponen | Clock speed | Jumlah cores |
|---|---:|---:|
| CPU | 5 GHz | 16 CPU cores |
| GPU | 2.5 GHz | 16,000 GPU cores |

Angka tersebut digunakan untuk menjelaskan perbedaan pendekatan arsitektur, bukan perbandingan benchmark langsung antara dua produk tertentu.

Analogi materi: CPU seperti satu mobil balap yang bergerak sangat cepat, sedangkan GPU seperti kereta yang bergerak lebih lambat tetapi membawa banyak penumpang sekaligus.

### 7.1 Boost Clock

Modern GPUs dapat menggunakan **boost clocks**, yaitu menaikkan clock speed secara dinamis ketika kondisi memungkinkan dan performa tambahan dibutuhkan. Mekanisme ini membantu menyeimbangkan performa dan efisiensi daya.

## 8. Power Consumption dan Efficiency

High-performance GPUs dapat menggunakan daya hingga ratusan watt. Untuk data center yang menjalankan AI workloads secara terus-menerus, konsumsi listrik dan kebutuhan cooling menjadi pertimbangan penting.

Modern GPU architectures berusaha meningkatkan **performance-per-watt**, yaitu jumlah performa yang dapat dihasilkan untuk setiap watt daya yang digunakan.

Beberapa hal yang perlu diperhatikan ketika merencanakan penggunaan GPU:

- **Power delivery:** infrastruktur harus mampu menyediakan daya yang dibutuhkan GPU.
- **Cooling:** GPU memerlukan pendinginan yang memadai agar dapat beroperasi dengan stabil.
- **Dynamic power scaling:** penggunaan daya dapat disesuaikan dengan kebutuhan workload.
- **Cost efficiency:** konsumsi listrik menjadi bagian dari biaya operasional, terutama pada AI workloads yang berjalan terus-menerus.

## 9. Memilih GPU untuk AI Workloads

Materi KodeKloud menyarankan beberapa faktor saat memilih GPU untuk training atau inference.

| Faktor | Hal yang perlu dipertimbangkan |
|---|---|
| VRAM capacity | Apakah cukup untuk ukuran model dan batch yang akan dijalankan? |
| Memory bandwidth | Seberapa cepat data dapat dikirim ke GPU cores? |
| Specialized cores | Apakah GPU memiliki Tensor Cores, Matrix Cores, atau AI units yang sesuai? |
| Power and cooling | Apakah server atau data center mampu menyediakan daya dan pendinginan? |
| Price vs performance | Apakah performanya sebanding dengan biaya? |
| Workload type | Apakah GPU akan digunakan untuk training, inference, atau graphics? |

GPU termahal belum tentu menjadi pilihan terbaik. Pemilihan harus mempertimbangkan karakteristik workload dan kebutuhan infrastruktur.

## 10. Relevansi Praktis untuk DevOps, Cloud, dan SRE

Bagian ini merupakan konteks penerapan praktis berdasarkan konsep lesson, bukan tambahan materi teknis yang diklaim berasal langsung dari dokumentasi KodeKloud.

### 10.1 Cloud Infrastructure

Saat menyediakan GPU instances di cloud untuk AI workloads, engineer perlu memperhatikan jenis GPU, VRAM, memory bandwidth, biaya penggunaan, serta ketersediaan resource.

### 10.2 Capacity Planning

Kapasitas VRAM dan kebutuhan compute memengaruhi apakah model dan batch tertentu dapat dijalankan pada satu GPU. Informasi ini membantu memperkirakan kebutuhan resource sebelum deployment.

### 10.3 Reliability dan Operations

GPU server yang digunakan untuk workload berkelanjutan memerlukan power delivery dan cooling yang memadai. Keduanya merupakan bagian dari perencanaan operasional infrastruktur.

### 10.4 Cost Optimization

Memilih GPU berdasarkan workload dan performance-per-watt membantu menghindari pembelian resource yang terlalu besar atau biaya operasional yang tidak sebanding dengan kebutuhan.

## 11. Key Takeaways

1. CPU memiliki beberapa core kuat untuk complex control flow dan pekerjaan general-purpose; GPU memiliki ribuan core sederhana untuk massive parallelism.
2. GPU cocok untuk workload yang menjalankan operasi serupa pada data dalam jumlah besar, seperti rendering dan matrix calculations.
3. GPU cores dikelompokkan dalam clusters, seperti NVIDIA Streaming Multiprocessors (SM) dan AMD Compute Units (CU).
4. Tensor Cores, Matrix Cores, dan AI units mempercepat operasi neural networks, terutama matrix operations.
5. VRAM capacity menentukan seberapa banyak data atau model yang dapat ditampung, sedangkan memory bandwidth menentukan kecepatan perpindahan data.
6. GPU dapat memiliki clock speed per core lebih rendah daripada CPU, tetapi mengimbanginya dengan jumlah core dan parallelism yang jauh lebih besar.
7. Power consumption, cooling, dan performance-per-watt penting ketika GPU digunakan secara terus-menerus di data center.
8. Pemilihan GPU harus disesuaikan dengan workload, bukan hanya berdasarkan harga atau angka clock speed.

## 12. Knowledge Check

### Pertanyaan

**1. Apa perbedaan utama CPU dan GPU berdasarkan arsitekturnya?**

A. CPU memiliki ribuan core sederhana, sedangkan GPU hanya memiliki beberapa core kuat.  
B. CPU memiliki beberapa core kuat, sedangkan GPU memiliki ribuan core yang lebih sederhana.  
C. CPU dan GPU memiliki arsitektur serta workload yang selalu sama.  
D. GPU hanya digunakan untuk menyimpan data.

**2. Mengapa GPU cocok untuk Machine Learning workloads?**

A. Karena GPU hanya menjalankan satu instruksi dalam satu waktu.  
B. Karena GPU memiliki system RAM yang lebih besar.  
C. Karena GPU dapat menjalankan banyak operasi matematika secara paralel.  
D. Karena GPU tidak membutuhkan memory.

**3. Apa fungsi GPU clusters seperti NVIDIA SM dan AMD CU?**

A. Mengelompokkan dan mengoordinasikan GPU cores agar bekerja secara efisien.  
B. Menggantikan fungsi VRAM.  
C. Menyimpan operating system.  
D. Mengatur koneksi internet.

**4. Apa fungsi Tensor Cores atau Matrix Cores?**

A. Mengatur cooling GPU.  
B. Mempercepat dense matrix operations yang digunakan dalam AI dan Machine Learning.  
C. Menambah kapasitas system RAM.  
D. Mengatur clock speed CPU.

**5. Apa perbedaan VRAM capacity dan memory bandwidth?**

A. Capacity adalah kecepatan transfer, bandwidth adalah ukuran kapasitas penyimpanan.  
B. Keduanya memiliki arti yang sama.  
C. Capacity menentukan jumlah data yang dapat ditampung, bandwidth menentukan kecepatan perpindahan data.  
D. Keduanya hanya berpengaruh pada CPU.

**6. Mengapa GPU dapat memiliki clock speed lebih rendah daripada CPU tetapi tetap memiliki throughput tinggi?**

A. Karena GPU tidak memerlukan clock.  
B. Karena GPU memiliki banyak core yang menjalankan operasi secara paralel.  
C. Karena GPU tidak menggunakan memory.  
D. Karena setiap GPU hanya menjalankan satu proses.

**7. Mengapa power consumption dan cooling penting dalam penggunaan GPU di data center?**

A. Karena GPU tidak dapat bekerja tanpa internet.  
B. Karena GPU berkinerja tinggi dapat menggunakan daya besar dan menghasilkan panas.  
C. Karena VRAM harus selalu kosong.  
D. Karena CPU harus dimatikan.

### Kunci Jawaban dan Pembahasan

| No. | Jawaban | Pembahasan |
|---:|:---:|---|
| 1 | B | CPU memiliki beberapa core kuat; GPU memiliki banyak core sederhana untuk parallel workloads. |
| 2 | C | GPU dapat menjalankan ribuan operasi serupa secara bersamaan. |
| 3 | A | Clusters mengelompokkan dan mengoordinasikan core untuk meningkatkan throughput. |
| 4 | B | Specialized AI units mempercepat matrix operations yang umum digunakan dalam neural networks. |
| 5 | C | Capacity adalah jumlah data yang dapat ditampung; bandwidth adalah kecepatan perpindahan data. |
| 6 | B | Banyak GPU cores memungkinkan banyak operasi diproses secara paralel. |
| 7 | B | GPU berkinerja tinggi dapat menggunakan daya besar sehingga membutuhkan power delivery dan cooling yang memadai. |

## 13. Referensi

- KodeKloud — Computer Architecture, Lesson: GPU Architecture.
- [NVIDIA CUDA Documentation](https://docs.nvidia.com/cuda/).
- [NVIDIA Tensor Cores](https://www.nvidia.com/en-us/data-center/tensor-cores/).
- [AMD GPUOpen](https://gpuopen.com/).

---
