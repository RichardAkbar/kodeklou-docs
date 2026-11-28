# Lesson 03 — CPU FDE Cycle

---

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

1. Memahami hubungan transistor, binary, dan machine code.
2. Menjelaskan konsep von Neumann architecture.
3. Menjelaskan fungsi Control Unit dan ALU.
4. Memahami peran memory dalam pemrosesan instruksi.
5. Menjelaskan tahapan Fetch–Decode–Execute (FDE) Cycle.
6. Memahami hubungan clock speed, performa, dan overclocking.

## 2. Transistor, Binary, dan Machine Code

CPU dibangun dari miliaran **transistor**. Transistor dapat berperilaku seperti sakelar elektronik kecil yang memiliki dua kondisi:

| Kondisi transistor | Representasi binary |
|---|---|
| OFF | `0` |
| ON | `1` |

CPU memproses instruksi dalam bentuk pola binary, yaitu kombinasi angka `0` dan `1`. Ketika pola binary mengikuti format instruksi yang dapat dijalankan processor, pola tersebut disebut **machine code**.

Informasi komputer seperti angka, teks, gambar, dan instruksi program pada akhirnya direpresentasikan dalam bentuk binary.

### 2.1 Compiler dan Assembler

Manusia menulis program menggunakan bahasa yang lebih mudah dibaca. Untuk mengubahnya menjadi instruksi yang dapat dieksekusi CPU, digunakan compiler atau assembler.

| Tool | Fungsi |
|---|---|
| Compiler | Menerjemahkan high-level programming language seperti C, Rust, dan Go menjadi machine code |
| Assembler | Menerjemahkan assembly language menjadi machine code |

Keduanya menghasilkan instruksi binary yang dapat dijalankan CPU.

### Alur penerjemahan program

```mermaid
flowchart TD
    A["High-Level Language<br/>(C, Rust, Go)"] --> B["Compiler"]
    C["Assembly Language"] --> D["Assembler"]
    B --> E["Machine Code (Binary)"]
    D --> E
    E --> F["CPU Executes Instructions"]
```

## 3. Von Neumann Architecture

**Von Neumann architecture** merupakan model konseptual yang menjelaskan bagaimana processor, memory, dan instruksi bekerja bersama.

Dalam model dasar yang dijelaskan pada materi, terdapat tiga bagian utama:

1. Control Unit.
2. ALU (Arithmetic Logic Unit).
3. Memory.

```mermaid
flowchart LR
    M["Memory<br/>Instructions & Data"] <--> CU["Control Unit"]
    CU <--> ALU["ALU<br/>Arithmetic & Logic"]
    CU <--> IO["Input / Output"]
    ALU <--> M
```

Model von Neumann merupakan gambaran dasar untuk memahami cara kerja komputer. Dokumentasi KodeKloud juga menjelaskan bahwa CPU modern dapat menggunakan optimasi, seperti pemisahan instruction cache dan data cache yang menyerupai pendekatan Harvard, untuk meningkatkan performa.

### 3.1 Control Unit (CU)

**Control Unit** mengatur dan mengoordinasikan aktivitas processor.

Tanggung jawabnya antara lain:
- Mengambil instruksi dari memory.
- Menginterpretasikan atau melakukan decode terhadap instruksi.
- Mengirimkan sinyal agar bagian CPU yang sesuai menjalankan operasi.
- Mengatur aliran instruksi, termasuk penggunaan Program Counter.

### 3.2 ALU (Arithmetic Logic Unit)

**ALU** bertugas menjalankan operasi aritmatika dan logika.

| Jenis operasi | Contoh |
|---|---|
| Arithmetic | Addition, subtraction, increment |
| Logic | AND, OR |
| Comparison | Membandingkan nilai |

Contohnya, ketika CPU menjalankan instruksi penjumlahan, ALU melakukan operasi aritmatika tersebut.

### 3.3 Memory

Memory menyimpan instruksi dan data yang diperlukan selama pemrosesan. Materi memperkenalkan beberapa tingkat memory:

- Registers.
- Cache (L1, L2, L3).
- RAM.

CPU juga berkomunikasi dengan memory dan perangkat input/output melalui **buses** dan **memory-mapped I/O**. Pembahasan lebih rinci tentang bus akan dipelajari pada bagian course berikutnya.

## 4. Fetch–Decode–Execute (FDE) Cycle

**Fetch–Decode–Execute Cycle** adalah rangkaian tahapan berulang yang digunakan CPU untuk menjalankan instruksi.

Siklus ini berjalan mengikuti ritme internal CPU clock.

```mermaid
flowchart TD
    A["Fetch<br/>Ambil instruksi dari memory"] --> B["Decode<br/>Interpretasikan instruksi"]
    B --> C["Execute<br/>Jalankan operasi"]
    C --> A
```

### 4.1 Fetch

Pada tahap Fetch, CPU mengambil instruksi berikutnya dari memory, yang sering kali dapat diperoleh melalui cache.

Prosesnya:
1. Program Counter (PC) menunjukkan lokasi instruksi berikutnya.
2. Control Unit menggunakan lokasi tersebut untuk mengambil instruksi.
3. Instruksi dibawa ke dalam CPU dan disimpan sementara untuk tahap berikutnya.

### 4.2 Decode

Pada tahap Decode, Control Unit menginterpretasikan bit-bit instruksi untuk mengetahui:

- Operasi apa yang harus dilakukan.
- Operand apa yang dibutuhkan.
- Register atau lokasi memory mana yang digunakan.

Contoh instruksi:

```asm
ADD R1, R2, R3
```

Secara konseptual, instruksi tersebut meminta CPU melakukan operasi penjumlahan menggunakan nilai pada `R2` dan `R3`, lalu menempatkan hasilnya pada `R1`.

### 4.3 Execute

Pada tahap Execute, ALU atau execution unit yang sesuai menjalankan operasi yang diminta.

Untuk operasi penjumlahan, ALU menghitung nilai operand dan menulis hasilnya ke register tujuan atau lokasi yang sesuai.

### Ringkasan FDE

| Tahap | Aktivitas | Bagian yang berperan |
|---|---|---|
| Fetch | Mengambil instruksi berikutnya dari memory | Control Unit, Program Counter, memory |
| Decode | Menginterpretasikan instruksi dan operand | Control Unit |
| Execute | Menjalankan operasi | ALU atau execution unit |

## 5. Contoh FDE Cycle: Program 2 + 2

Materi menggunakan contoh program sederhana yang menghitung `2 + 2`.

### 5.1 Program dimuat ke RAM

- Program awalnya tersimpan pada disk dalam bentuk binary.
- Ketika program dijalankan, Operating System memuat program ke RAM.
- RAM digunakan agar instruksi dan data dapat diakses CPU lebih cepat dibandingkan mengambilnya langsung dari storage.

### 5.2 CPU menjalankan FDE

**Fetch**
- Control Unit menentukan lokasi instruksi berikutnya menggunakan Program Counter.
- Instruksi penjumlahan diambil dari memory dan ditempatkan sementara di dalam CPU.

**Decode**
- Control Unit menginterpretasikan instruksi.
- CPU mengetahui bahwa operasi yang diminta adalah penjumlahan.
- Nilai `2` dan `2` disiapkan pada register untuk diproses.

**Execute**
- ALU menjumlahkan kedua nilai.
- Hasilnya adalah `4`.
- Hasil disimpan sementara di register dan dapat diteruskan ke RAM atau perangkat output seperti monitor.

### Alur contoh

```mermaid
flowchart TD
    A["Program tersimpan di disk"] --> B["OS memuat program ke RAM"]
    B --> C["Fetch: CPU mengambil instruksi"]
    C --> D["Decode: Control Unit memahami instruksi ADD"]
    D --> E["Execute: ALU menghitung 2 + 2"]
    E --> F["Hasil: 4"]
    F --> G["Hasil disimpan atau diteruskan ke output"]
```

CPU mengulangi proses instruksi seperti ini terus-menerus untuk menjalankan program.

## 6. Analogi MOBO Restaurant

Untuk mempermudah pemahaman, KodeKloud menggunakan analogi restoran.

| Analogi restoran | Konsep komputer |
|---|---|
| Customer memesan makanan | User memberikan input atau perintah |
| Waiter mengambil pesanan | Fetch |
| Waiter | Control Unit |
| Order slip | Instruction |
| Chef membaca pesanan | Decode |
| Chef | ALU dalam analogi |
| Bahan makanan | Data |
| Pantry | Storage/RAM dalam analogi |
| Worktop | Registers/Cache dalam analogi |
| Chef memasak | Execute |
| Makanan disajikan | Output |

Analogi ini membantu menggambarkan bahwa instruksi harus diambil, dipahami, dan dijalankan sebelum hasilnya diberikan.

Catatan: analogi ini digunakan untuk mempermudah pemahaman, bukan pemetaan teknis yang benar-benar identik antara setiap bagian restoran dan hardware komputer.

## 7. CPU Clock Speed dan Overclocking

FDE Cycle berlangsung berulang kali dan disinkronkan dengan **CPU internal clock**.

**Clock speed** menunjukkan jumlah siklus clock per detik dan diukur dalam Hertz (Hz).

| Clock speed | Siklus clock per detik |
|---|---:|
| 1 GHz | 1 miliar |
| 2 GHz | 2 miliar |
| 3 GHz | 3 miliar |
| 5 GHz | 5 miliar |

Clock speed yang lebih tinggi dapat meningkatkan throughput dalam kondisi tertentu. Namun, peningkatan frekuensi juga dapat meningkatkan konsumsi daya dan panas.

### 7.1 Overclocking

**Overclocking** adalah tindakan meningkatkan clock speed CPU di atas pengaturan standar yang ditentukan.

Tujuannya adalah meningkatkan performa processor. Namun, terdapat konsekuensi:

- Konsumsi daya meningkat.
- Panas yang dihasilkan meningkat.
- Membutuhkan cooling yang lebih baik.
- Sistem dapat menjadi tidak stabil jika batas thermal, electrical, atau timing terlampaui.
- Overclocking yang tidak aman dapat merusak hardware dan memengaruhi garansi.

Karena itu, peningkatan clock speed harus mempertimbangkan pendinginan, batas daya, dan stabilitas sistem.

## 8. Ringkasan Konsep CPU

| Konsep | Peran |
|---|---|
| Transistor | Sakelar elektronik dasar yang merepresentasikan kondisi binary |
| Machine Code | Instruksi binary yang dapat dieksekusi CPU |
| Compiler | Mengubah high-level language menjadi machine code |
| Assembler | Mengubah assembly language menjadi machine code |
| Control Unit | Mengatur aliran instruksi dan mengoordinasikan aktivitas CPU |
| ALU | Menjalankan operasi aritmatika dan logika |
| Memory | Menyimpan instruksi dan data |
| FDE Cycle | Siklus Fetch, Decode, dan Execute |
| Clock Speed | Jumlah siklus clock per detik |
| Overclocking | Meningkatkan frekuensi kerja CPU di atas pengaturan standar |

## 9. Kaitan dengan DevOps, Cloud, dan SRE

> Bagian ini merupakan penerapan praktis dari konsep lesson, bukan pembahasan langsung dari materi KodeKloud.

### 9.1 DevOps

- Source code perlu melalui proses build atau compilation sebelum menjadi executable atau artifact.
- Compiler dan assembler merupakan bagian dari proses penerjemahan kode pada toolchain.
- Build pipeline menjalankan instruksi pada CPU; beban kerja yang tinggi dapat memengaruhi durasi build.

### 9.2 Cloud Engineering

- Aplikasi yang berjalan pada Virtual Machine atau cloud instance pada akhirnya dieksekusi sebagai instruksi oleh CPU.
- Pemahaman FDE membantu menjelaskan hubungan antara program, memory, CPU, dan output.
- Clock speed dan konsumsi daya merupakan bagian dari pertimbangan performa dan efisiensi komputasi.

### 9.3 SRE

- CPU adalah salah satu resource yang perlu dipantau saat melakukan troubleshooting performa.
- Beban CPU yang tinggi dapat berkaitan dengan banyaknya instruksi atau pekerjaan yang sedang diproses.
- Analisis CPU perlu dilihat bersama kondisi aplikasi, memory, dan workload, bukan hanya berdasarkan angka clock speed.

Contoh perintah Linux untuk melihat informasi CPU dan memantau proses:

```bash
lscpu
```

Menampilkan informasi arsitektur dan CPU.

```bash
top
```

Memantau proses dan penggunaan resource secara real-time.

## 10. Poin yang Wajib Diingat

1. CPU dibangun dari transistor yang bekerja sebagai sakelar elektronik.
2. Kondisi transistor ON dan OFF direpresentasikan sebagai `1` dan `0`.
3. CPU mengeksekusi machine code dalam bentuk binary.
4. Compiler menerjemahkan high-level language menjadi machine code.
5. Assembler menerjemahkan assembly language menjadi machine code.
6. Model dasar von Neumann terdiri dari Control Unit, ALU, dan Memory.
7. Control Unit mengatur aliran instruksi, sedangkan ALU menjalankan operasi aritmatika dan logika.
8. FDE Cycle terdiri dari Fetch, Decode, dan Execute.
9. CPU mengulangi FDE Cycle untuk menjalankan instruksi program.
10. Clock speed menunjukkan jumlah siklus clock per detik.
11. Overclocking dapat meningkatkan performa, tetapi juga meningkatkan panas dan konsumsi daya serta berisiko menyebabkan ketidakstabilan.

## 11. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman.

1. Mengapa CPU menggunakan binary dan bagaimana transistor berkaitan dengan representasi `0` dan `1`?
2. Apa perbedaan fungsi compiler dan assembler?
3. Sebutkan tiga bagian utama pada model von Neumann architecture.
4. Apa perbedaan tugas Control Unit dan ALU?
5. Jelaskan tiga tahapan Fetch–Decode–Execute Cycle.
6. Pada contoh instruksi `ADD R1, R2, R3`, apa yang dilakukan CPU?
7. Mengapa program yang dijalankan dimuat ke RAM dari storage?
8. Apa yang dimaksud dengan overclocking dan apa risiko utamanya?

<details>
<summary><strong>Kunci Jawaban</strong></summary>

1. Transistor berperilaku seperti sakelar elektronik dengan dua kondisi: OFF direpresentasikan sebagai `0` dan ON sebagai `1`. Kombinasi binary digunakan untuk merepresentasikan data dan instruksi.
2. Compiler menerjemahkan high-level programming language menjadi machine code, sedangkan assembler menerjemahkan assembly language menjadi machine code.
3. Control Unit, ALU (Arithmetic Logic Unit), dan Memory.
4. Control Unit mengatur dan mengoordinasikan aliran instruksi. ALU menjalankan operasi aritmatika dan logika.
5. Fetch mengambil instruksi dari memory; Decode menginterpretasikan instruksi dan operand; Execute menjalankan operasi menggunakan ALU atau execution unit.
6. CPU memahami instruksi sebagai operasi penjumlahan, menggunakan nilai dari `R2` dan `R3`, kemudian menempatkan hasilnya pada `R1`.
7. RAM menyediakan akses yang lebih cepat bagi CPU dibandingkan mengambil instruksi langsung dari storage.
8. Overclocking meningkatkan clock speed di atas pengaturan standar. Risikonya meliputi konsumsi daya dan panas yang lebih tinggi, ketidakstabilan, kerusakan hardware, dan kemungkinan dampak pada garansi.

</details>

## 12. Referensi

- KodeKloud — Computer Architecture, Module: Computer Components, Lesson: CPU FDE Cycle.
- Dokumentasi dan transcript video KodeKloud yang digunakan dalam pembelajaran lesson ini.
- [Von Neumann Architecture — Wikipedia](https://en.wikipedia.org/wiki/Von_Neumann_architecture)
- [CPU Cache — Wikipedia](https://en.wikipedia.org/wiki/CPU_cache)
- [Compiler — Wikipedia](https://en.wikipedia.org/wiki/Compiler)
- [Assembler — Wikipedia](https://en.wikipedia.org/wiki/Assembly_language#Assembler)

---

**Status:** Lesson 03 selesai dipelajari dan didokumentasikan.
