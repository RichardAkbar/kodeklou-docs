# Lesson 06 — GPU Applications

---

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

1. Menjelaskan mengapa GPU penting untuk AI workloads.
2. Memahami perbedaan peran CPU dan GPU dalam pemrosesan aplikasi.
3. Menjelaskan hubungan Transformer Architecture dengan GPU.
4. Mengidentifikasi penggunaan GPU di berbagai industri.
5. Memahami cara CPU dan GPU bekerja bersama saat menjalankan aplikasi.
6. Menjelaskan peran DevOps dan platform teams dalam mengelola GPU workloads.

## 2. Mengapa GPU Penting untuk AI?

Dokumentasi membandingkan fitur prediksi kata pada smartphone dengan cara kerja Large Language Models (LLMs).

Smartphone dapat menyarankan kata berikutnya menggunakan pola teks yang relatif pendek dan lokal. Sebaliknya, LLM menganalisis kalimat, konteks, dan hubungan statistik dari data dalam jumlah sangat besar untuk menghasilkan respons yang koheren.

AI workloads membutuhkan banyak operasi matematika, terutama:

- **Linear algebra**
- **Matrix multiplication**
- **Tensor operations**

GPU cocok untuk pekerjaan tersebut karena mampu menjalankan banyak kalkulasi serupa secara paralel dan memiliki memory bandwidth yang tinggi.

### 2.1 Analogi CPU dan GPU

- **CPU:** seperti seseorang yang membaca kamus satu entri demi satu entri. CPU unggul dalam complex, branching logic dan low-latency tasks.
- **GPU:** seperti ribuan orang yang memindai banyak halaman secara bersamaan. GPU dioptimalkan untuk menjalankan banyak kalkulasi serupa secara paralel.

Dokumentasi menjelaskan bahwa training model yang dapat membutuhkan berhari-hari atau berminggu-minggu pada GPU bisa memerlukan waktu berbulan-bulan atau bertahun-tahun jika hanya mengandalkan CPU. Perbandingan waktu aktual bergantung pada model, data, hardware, dan workload.

## 3. Transformer Architecture dan GPU

Sebelum 2017, beberapa sequence models, misalnya Recurrent Neural Networks (RNN) dan Long Short-Term Memory (LSTM), memproses token secara berurutan.

Pada 2017, Transformer Architecture diperkenalkan melalui paper *Attention Is All You Need*. Transformer menggunakan mekanisme **Self-Attention**, yang memungkinkan model membandingkan hubungan antar token dalam input secara paralel.

### 3.1 Mengapa Transformer Sesuai dengan GPU?

1. Self-Attention memungkinkan pemrosesan hubungan antar token dalam input.
2. Proses tersebut menghasilkan banyak matrix operations.
3. Operasi matrix dapat dijalankan secara paralel.
4. GPU dirancang untuk mempercepat operasi komputasi paralel dalam skala besar.

Kemampuan GPU untuk menjalankan dense linear algebra dengan cepat membantu penggunaan model conversational berskala besar, seperti:

- Chatbots.
- Voice assistants.
- Semantic search.

GPU menyediakan compute density dan VRAM bandwidth yang diperlukan untuk menjalankan model-model tersebut secara interaktif.

**Inti konsep:** Transformer menghasilkan operasi komputasi yang dapat diparalelkan, sedangkan GPU memiliki arsitektur yang sesuai untuk mempercepat operasi tersebut.

## 4. Penerapan GPU di Berbagai Industri

GPU tidak hanya digunakan untuk AI dan gaming. Dokumentasi KodeKloud menjelaskan beberapa bidang lain yang memanfaatkan GPU.

| Bidang | Penerapan GPU |
|---|---|
| Scientific research | Climate simulations, molecular dynamics, dan genomics pipelines |
| Autonomous vehicles | Sensor fusion dari camera, LiDAR, dan radar serta perception inference secara real-time |
| Medical imaging | MRI reconstruction dan CT scan processing |
| Cybersecurity | Anomaly detection pada dataset network logs berukuran besar |
| Graphics and gaming | Real-time rendering, shading, dan ray tracing |

GPU mempercepat berbagai scientific dan engineering workloads dengan menjalankan komputasi paralel dalam skala besar. Pekerjaan yang sebelumnya membutuhkan beberapa hari atau minggu dapat, pada workload yang sesuai, diselesaikan jauh lebih cepat.

## 5. Praktik: Pembagian Tugas CPU dan GPU Saat Gaming

Video memperlihatkan demonstrasi game dengan graphics-intensive workload sambil memantau aktivitas CPU dan GPU.

### 5.1 Sebelum Game Dijalankan

- CPU menangani background tasks.
- GPU hampir tidak digunakan.
- Kedua komponen berada pada tingkat aktivitas yang relatif rendah.

### 5.2 Ketika Game Dijalankan

GPU usage meningkat tajam karena GPU menangani:

- Rendering 3D geometry dan models.
- Shading.
- Lighting effects.
- Textures secara real-time.

CPU juga menjadi lebih aktif, tetapi biasanya peningkatannya tidak sebesar GPU dalam demonstrasi rendering tersebut.

### 5.3 Mengapa CPU Tetap Bekerja?

CPU masih menangani pekerjaan lain yang dibutuhkan game:

| Tugas CPU | Penjelasan |
|---|---|
| Game logic | Mengelola aturan dan alur permainan |
| AI decision-making | Menangani keputusan karakter dalam game |
| Physics coordination | Mengatur simulasi fisika |
| Collision handling | Menangani tabrakan antar objek |
| Input processing | Memproses input keyboard dan perangkat lain |
| OS interactions | Berinteraksi dengan operating system |
| Asset streaming | Mengelola pemuatan asset dan file |
| Data flow | Mengatur aliran data antara game engine dan GPU |

Dengan demikian, GPU fokus pada graphics rendering, sedangkan CPU mengelola game logic, input, koordinasi, dan aliran data.

Ketika game ditutup, aktivitas CPU dan GPU turun dengan cepat karena rendering dan tugas-tugas terkait berhenti.

### 5.4 Alur Kerja Sederhana

```text
                    Game Application
                           |
                 Workload dibagi sesuai tugas
                           |
              +------------+------------+
              |                         |
             CPU                       GPU
              |                         |
       Game logic                 Graphics rendering
       Physics                    Shading
       Input processing           Lighting
       OS interactions            Textures
       Data coordination           3D geometry
              |                         |
              +------------+------------+
                           |
                    Tampilan Game
                       di Monitor
```

**Inti konsep:** CPU dan GPU bekerja bersama, bukan saling menggantikan. Masing-masing menangani jenis pekerjaan yang sesuai dengan arsitekturnya.

## 6. Perbandingan CPU dan GPU

| Karakteristik | GPU | CPU |
|---|---|---|
| Best for | Thousands of similar, parallel computations | Complex, branching, low-latency tasks |
| Architecture | Many parallel cores; high memory bandwidth | Few powerful cores; deep pipelines and caches |
| Typical workloads | Matrix multiplications, image/vision inference, rendering | OS tasks, scheduling, control logic, sequential code |
| Memory | High-bandwidth VRAM | System RAM dengan bandwidth lebih rendah per channel |
| Examples | AI training/inference, scientific kernels, graphics | Game logic, I/O, database coordination |

Komponen hardware yang penting untuk GPU workloads meliputi:

- Banyak parallel CUDA/OpenCL cores atau Tensor Cores.
- High-bandwidth VRAM untuk akses data yang cepat.
- High throughput untuk compute-intensive kernels.

## 7. Relevansi Praktis untuk DevOps, Cloud, dan SRE

Bagian ini menghubungkan materi KodeKloud dengan penerapan di bidang DevOps, Cloud, dan SRE. Dokumentasi secara khusus menyebut platform teams dan DevOps engineers sebagai pihak yang membantu menjaga GPU workloads tetap efisien dan cost-effective.

Tanggung jawab yang disebutkan meliputi:

| Area | Peran |
|---|---|
| Scheduling | Mengatur penjadwalan GPU workloads |
| Multi-tenant sharing | Mengelola penggunaan GPU bersama oleh beberapa workload |
| Scaling | Menyesuaikan kapasitas dengan kebutuhan workload |
| Monitoring | Memantau penggunaan dan performa GPU |
| Cost-effectiveness | Menjaga pemakaian resource tetap efisien dari sisi biaya |

### Contoh Konteks Cloud

Sebuah perusahaan menjalankan AI application pada infrastruktur cloud. Aplikasi tersebut membutuhkan GPU untuk memproses workload. Platform team dan DevOps Engineer perlu membantu memastikan:

1. GPU workloads mendapatkan resource yang dibutuhkan.
2. Penggunaan GPU dapat dipantau.
3. Workload dapat dijadwalkan dan dibagikan dengan tepat.
4. Kapasitas dapat disesuaikan dengan kebutuhan.
5. Penggunaan GPU tetap efisien dan cost-effective.

## 8. Key Takeaways

1. GPU penting untuk AI karena mampu menjalankan banyak operasi matematika secara paralel.
2. LLM membutuhkan linear algebra, matrix multiplication, dan tensor operations dalam jumlah besar.
3. Transformer Architecture menggunakan Self-Attention untuk memproses hubungan antar token secara paralel.
4. GPU digunakan di scientific research, autonomous vehicles, medical imaging, cybersecurity, serta graphics and gaming.
5. Dalam gaming, GPU menangani rendering, sedangkan CPU mengelola game logic, physics, input, dan koordinasi data.
6. CPU dan GPU bekerja bersama dengan tanggung jawab yang berbeda.
7. DevOps dan platform teams membantu mengelola scheduling, multi-tenant sharing, scaling, monitoring, dan efisiensi biaya GPU workloads.

## 9. Knowledge Check

### Pertanyaan

**1. Mengapa GPU cocok untuk AI workloads?**

A. Karena GPU hanya menjalankan instruksi secara berurutan.  
B. Karena GPU dapat memproses banyak operasi matematika secara paralel.  
C. Karena GPU menggantikan seluruh fungsi CPU.  
D. Karena GPU hanya digunakan untuk menyimpan data.

**2. Apa perubahan penting yang diperkenalkan Transformer Architecture?**

A. Menghilangkan kebutuhan memory.  
B. Menggunakan Self-Attention sehingga hubungan antar token dapat diproses secara paralel.  
C. Menggantikan GPU dengan CPU.  
D. Menghentikan penggunaan matrix operations.

**3. Apa yang membuat Transformer cocok dijalankan pada GPU?**

A. Transformer tidak membutuhkan komputasi.  
B. Transformer hanya memproses satu angka.  
C. Transformer menghasilkan banyak matrix operations yang dapat diparalelkan.  
D. Transformer hanya digunakan untuk graphics.

**4. Manakah contoh penggunaan GPU di bidang autonomous vehicles?**

A. Sensor fusion dari camera, LiDAR, dan radar.  
B. Mengatur administrasi kendaraan.  
C. Mengelola dokumen kendaraan.  
D. Mengatur jadwal pengisian bahan bakar.

**5. Apa tugas GPU ketika game dijalankan?**

A. Mengelola seluruh input operating system.  
B. Menangani game logic saja.  
C. Merender 3D geometry, shading, lighting, dan textures.  
D. Mengelola database aplikasi.

**6. Mengapa CPU masih aktif ketika game berjalan?**

A. CPU menangani game logic, physics, input, dan koordinasi data.  
B. CPU menggantikan GPU untuk semua rendering.  
C. CPU menyimpan seluruh textures.  
D. CPU hanya mengatur cooling GPU.

**7. Apa peran DevOps Engineer dalam pengelolaan GPU workloads menurut materi?**

A. Mengganti semua hardware GPU.  
B. Mengelola scheduling, sharing, scaling, monitoring, dan efisiensi biaya.  
C. Menjalankan semua matrix calculations secara manual.  
D. Menghilangkan kebutuhan monitoring.

### Kunci Jawaban dan Pembahasan

| No. | Jawaban | Pembahasan |
|---:|:---:|---|
| 1 | B | GPU dirancang untuk menjalankan banyak kalkulasi serupa secara paralel. |
| 2 | B | Self-Attention memungkinkan model membandingkan hubungan antar token dalam input. |
| 3 | C | Transformer menghasilkan banyak matrix operations yang sesuai dengan kemampuan parallel processing GPU. |
| 4 | A | GPU membantu memproses sensor fusion dari camera, LiDAR, dan radar serta perception inference secara real-time. |
| 5 | C | GPU menangani graphics rendering, termasuk geometry, shading, lighting, dan textures. |
| 6 | A | CPU tetap mengelola game logic, physics, input, OS interactions, dan aliran data. |
| 7 | B | Platform teams dan DevOps engineers menjaga GPU workloads efisien melalui scheduling, sharing, scaling, dan monitoring. |

## 10. Referensi

- KodeKloud — Computer Architecture, Lesson: GPU Applications.
- Vaswani et al. (2017), [Attention Is All You Need](https://arxiv.org/abs/1706.03762).
- [NVIDIA CUDA Documentation](https://developer.nvidia.com/cuda-zone).

---

**Materi selanjutnya:** Memory and Storage — membahas bagaimana CPU dan GPU menyimpan, memindahkan, dan mengakses data, termasuk VRAM, System RAM, caches, dan I/O paths.
