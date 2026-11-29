# Lesson 04 — OS Resource Management Part 1

## 1. Tujuan Pembelajaran

Setelah mempelajari materi ini, kita diharapkan mampu:

- Memahami perbedaan sistem dengan satu proses dan sistem dengan banyak proses.
- Menjelaskan bagaimana OS membagi waktu CPU pada sistem single-core.
- Memahami konsep concurrency dan time slicing.
- Membandingkan algoritma CPU scheduling: Round-Robin, Priority, dan First-Come, First-Served (FCFS).
- Menjelaskan context switching dan dampaknya terhadap performa sistem.

> **Catatan cakupan sumber:** Dokumentasi lesson memperkenalkan topik threads, multi-core, parallelism, dan interrupts sebagai bagian dari pembahasan yang akan dipelajari. Namun, isi penjelasan dan transcript yang tersedia pada sumber ini terutama membahas single-core scheduling serta context switching. Karena itu, dokumentasi ini berfokus pada bagian yang benar-benar dijelaskan.

## 2. Dasar Resource Management dan CPU Scheduling

Pada sistem sederhana yang menjalankan satu aplikasi, CPU dapat berfokus pada satu tugas dan RAM menampung program tersebut. Tidak ada kebutuhan untuk berbagi CPU dengan banyak proses.

Pada komputer modern, beberapa aplikasi dapat berjalan atau aktif secara bersamaan, misalnya browser, pemutar musik, dan terminal. Berbagai proses tersebut bersaing untuk mendapatkan waktu CPU.

Untuk mengaturnya, sistem operasi menggunakan **scheduler**, yaitu bagian dari kernel OS yang menentukan:

- Proses mana yang dijalankan berikutnya.
- Berapa lama proses mendapatkan CPU.
- Urutan proses memperoleh CPU.

Pada single-core, satu core hanya dapat mengeksekusi satu instruction stream pada satu waktu. OS membagi waktu CPU menjadi bagian-bagian singkat agar beberapa proses dapat bergantian menggunakan CPU.

## 3. Concurrency dan Time Slicing

### 3.1 Time Slice atau Quantum

**Time slice** atau **quantum** adalah jatah waktu singkat ketika sebuah proses memperoleh kesempatan menggunakan CPU.

Setelah jatah waktunya habis, scheduler dapat memindahkan CPU ke proses lain. Pergantian ini berlangsung cepat sehingga beberapa proses sama-sama memperoleh kemajuan.

### 3.2 Concurrency

**Concurrency** adalah kondisi ketika beberapa tugas membuat kemajuan secara bergantian melalui pembagian waktu CPU.

Pada satu core:
- Hanya satu instruction stream yang dieksekusi pada satu waktu.
- Beberapa proses mendapatkan giliran CPU secara bergantian.
- Pergantian yang cepat membuat sistem terasa menjalankan banyak tugas sekaligus.

Concurrency pada single-core tidak berarti semua proses benar-benar dieksekusi secara bersamaan pada saat yang sama.

### 3.3 Contoh Proses

Materi menggunakan tiga proses yang datang pada waktu 0:

| Proses | Waktu CPU yang dibutuhkan |
|---|---:|
| P1 | 5 ms |
| P2 | 3 ms |
| P3 | 2 ms |

OS dapat mengatur urutan eksekusi proses menggunakan beberapa kebijakan scheduling. Tiga kebijakan yang dibahas adalah Round-Robin, Priority, dan FCFS.

## 4. Algoritma CPU Scheduling

### 4.1 Round-Robin

Round-Robin memberikan setiap proses jatah waktu CPU yang sama. Setelah time slice berakhir, CPU berpindah ke proses berikutnya.

Dengan quantum 2 ms dan proses P1, P2, P3 pada contoh materi, urutan rotasinya:

```text
P1 → P2 → P3 → P1 → P2 → P1
```

Proses selesai setelah memperoleh total waktu CPU yang dibutuhkannya.

**Kelebihan:**
- Adil karena setiap proses memperoleh jatah waktu.
- Memberikan perilaku yang relatif dapat diprediksi untuk tugas interaktif.

**Kekurangan:**
- Proses singkat dapat tertunda karena harus menunggu giliran rotasi.
- Pergantian proses menimbulkan context-switch overhead.

### 4.2 Priority Scheduling

Priority scheduling menjalankan proses dengan prioritas tertinggi terlebih dahulu.

Pada contoh materi, P2 memiliki prioritas tertinggi sehingga urutannya:

```text
P2 → P1 → P3
```

P2 berjalan selama 3 ms, kemudian P1 selama 5 ms, lalu P3 selama 2 ms.

**Kelebihan:**
- Cocok untuk tugas yang sensitif terhadap waktu atau membutuhkan respons cepat.
- Tugas penting dapat didahulukan.

**Kekurangan:**
- Proses dengan prioritas rendah dapat mengalami **starvation**, yaitu menunggu terlalu lama karena proses berprioritas lebih tinggi terus didahulukan.

Salah satu mitigasi yang disebutkan adalah **aging**, yaitu teknik untuk membantu mencegah starvation dengan menyesuaikan prioritas seiring waktu.

### 4.3 First-Come, First-Served (FCFS)

FCFS menjalankan proses berdasarkan urutan kedatangannya. Proses yang datang lebih dahulu akan dijalankan terlebih dahulu hingga selesai.

Jika P1 datang lebih dahulu, urutannya:

```text
P1 → P2 → P3
```

**Kelebihan:**
- Sederhana.
- Mudah diterapkan.

**Kekurangan:**
- Proses yang panjang dan datang lebih dahulu dapat menahan proses lain yang lebih singkat.
- Kondisi ini dikenal sebagai **convoy effect**.

### 4.4 Perbandingan Scheduling Policy

| Policy | Cara kerja | Kelebihan | Kekurangan |
|---|---|---|---|
| Round-Robin | Setiap proses mendapat time slice tetap; CPU berotasi | Adil dan relatif dapat diprediksi untuk tugas interaktif | Proses singkat dapat menunggu rotasi; ada context-switch overhead |
| Priority | Proses dengan prioritas tertinggi dijalankan lebih dahulu | Respons cepat untuk tugas penting | Proses berprioritas rendah dapat mengalami starvation |
| FCFS | Proses dijalankan berdasarkan urutan kedatangan hingga selesai | Sederhana dan mudah diterapkan | Proses panjang dapat menahan proses lain (convoy effect) |

Tidak ada satu kebijakan yang selalu paling baik untuk semua kondisi. Kebijakan scheduling memiliki trade-off antara fairness, latency, dan throughput.

## 5. Context Switching

### 5.1 Pengertian Context Switching

**Context switching** adalah proses ketika OS menghentikan sementara satu proses dan beralih menjalankan proses lain.

Contohnya, ketika P1 sedang berjalan dan time slice-nya berakhir, kernel menyimpan context P1. Setelah itu, OS memuat context proses P2 dan melanjutkan eksekusi P2 dari posisi terakhirnya.

Context dapat mencakup:
- CPU registers.
- Program counter atau instruction pointer.
- Stack pointer.
- State lain yang bergantung pada arsitektur prosesor.

Context tersebut berfungsi seperti bookmark yang memungkinkan proses melanjutkan eksekusi dari posisi sebelumnya.

### 5.2 Tahapan Context Switching

```text
P1 sedang berjalan
       ↓
Time slice P1 berakhir
       ↓
Kernel menyimpan context P1
       ↓
Kernel memuat context P2
       ↓
P2 melanjutkan eksekusi
```

Pergantian proses dapat terjadi ribuan kali per detik pada sistem yang sibuk.

### 5.3 Biaya Context Switching

Context switching diperlukan untuk mendukung concurrency, tetapi proses ini memiliki overhead.

Dampak yang dijelaskan dalam materi:

1. **Save and restore state:** menyimpan dan memulihkan state prosesor membutuhkan siklus CPU.
2. **Cache dan TLB:** pergantian dapat mengganggu atau mengosongkan sebagian cache CPU dan Translation Lookaside Buffer (TLB), sehingga performa dapat menurun.
3. **Perbedaan pergantian proses dan thread:** pergantian antar-thread dalam proses yang sama biasanya lebih murah daripada pergantian antar-process karena thread berbagi address space dan banyak struktur kernel.

Karena itu, scheduler perlu menyeimbangkan responsiveness, throughput, dan fairness.

## 6. Trade-off dalam Scheduling

Sistem operasi perlu mempertimbangkan beberapa kebutuhan:

| Aspek | Makna |
|---|---|
| Responsiveness | Seberapa cepat sistem merespons pekerjaan atau interaksi |
| Throughput | Jumlah pekerjaan yang dapat diselesaikan dalam suatu periode |
| Fairness | Seberapa adil CPU dibagikan kepada proses |

Materi juga menyebutkan beberapa variasi scheduling yang digunakan kernel modern, antara lain:

- Preemptive dan cooperative scheduling.
- Multi-level feedback queues.
- Real-time scheduling classes.

Variasi tersebut digunakan untuk memenuhi kebutuhan workload dan latency yang berbeda.

## 7. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep materi ke lingkungan DevOps, Cloud, dan SRE.

| Konsep materi | Relevansi praktis |
|---|---|
| CPU scheduler | Membantu memahami bagaimana OS membagi CPU di antara proses pada server |
| Time slice dan concurrency | Menjelaskan bagaimana banyak proses dapat membuat kemajuan pada sistem dengan jumlah core terbatas |
| Round-Robin | Memberikan gambaran tentang pembagian giliran CPU yang adil |
| Priority scheduling | Membantu memahami mengapa tugas dengan prioritas lebih tinggi dapat didahulukan |
| Starvation dan aging | Berguna untuk memahami risiko proses yang terus tertunda |
| FCFS dan convoy effect | Menjelaskan bagaimana pekerjaan panjang dapat menunda pekerjaan lain |
| Context switching | Membantu memahami bahwa multitasking memiliki overhead CPU |
| Responsiveness, throughput, fairness | Menjadi pertimbangan ketika menganalisis performa workload pada server |

Saat melakukan troubleshooting performa server, konsep scheduling dan context switching membantu menjelaskan mengapa banyak proses yang bersaing untuk CPU dapat memengaruhi respons sistem.

## 8. Poin yang Wajib Diingat

1. Scheduler merupakan bagian dari kernel OS yang menentukan proses yang memperoleh CPU.
2. Satu core hanya menjalankan satu instruction stream pada satu waktu.
3. Time slice atau quantum adalah jatah waktu CPU untuk sebuah proses.
4. Concurrency memungkinkan beberapa proses membuat kemajuan dengan bergantian menggunakan CPU.
5. Round-Robin memberikan jatah waktu secara bergiliran.
6. Priority scheduling mendahulukan proses dengan prioritas tertinggi, tetapi dapat menyebabkan starvation.
7. Aging dapat digunakan sebagai salah satu mitigasi starvation.
8. FCFS menjalankan proses berdasarkan urutan kedatangan dan dapat menimbulkan convoy effect.
9. Context switching menyimpan context proses yang sedang berjalan dan memuat context proses berikutnya.
10. Context switching memiliki overhead karena CPU perlu menyimpan dan memulihkan state.
11. Pergantian antar-thread dalam proses yang sama biasanya lebih murah daripada pergantian antar-process.
12. Scheduler menyeimbangkan responsiveness, throughput, dan fairness.

## 9. Knowledge Check

1. Apa tugas scheduler dalam sistem operasi?
2. Mengapa OS perlu membagi waktu CPU ketika banyak proses berjalan pada satu core?
3. Apa yang dimaksud dengan time slice atau quantum?
4. Apa perbedaan concurrency dan eksekusi paralel secara bersamaan?
5. Bagaimana cara kerja Round-Robin?
6. Apa kelebihan dan kekurangan Priority Scheduling?
7. Apa yang dimaksud dengan starvation dan aging?
8. Apa yang dimaksud dengan convoy effect pada FCFS?
9. Informasi apa saja yang disimpan ketika context switching?
10. Mengapa context switching dapat menurunkan performa?
11. Mengapa pergantian antar-thread dalam proses yang sama biasanya lebih murah?
12. Apa tiga aspek yang perlu diseimbangkan scheduler?

## 10. Kunci Jawaban

1. Menentukan proses yang berjalan berikutnya, berapa lama proses berjalan, dan urutan penggunaan CPU.
2. Karena satu core hanya dapat menjalankan satu instruction stream pada satu waktu, sehingga proses perlu memperoleh giliran secara bergantian.
3. Jatah waktu singkat yang diberikan kepada proses untuk menggunakan CPU.
4. Concurrency adalah beberapa tugas membuat kemajuan dengan bergantian; pada single-core hanya satu instruction stream berjalan pada satu waktu. Parallelism berarti pekerjaan benar-benar dieksekusi secara bersamaan pada beberapa core.
5. Setiap proses memperoleh time slice tetap, kemudian CPU berpindah ke proses berikutnya secara bergiliran.
6. Kelebihannya, proses penting dapat memperoleh respons cepat. Kekurangannya, proses berprioritas rendah dapat mengalami starvation.
7. Starvation adalah kondisi proses menunggu terlalu lama karena terus didahului proses lain. Aging merupakan salah satu teknik untuk membantu mencegahnya.
8. Kondisi ketika proses panjang yang datang lebih dahulu menahan proses lain sehingga proses yang lebih singkat harus menunggu.
9. CPU registers, program counter/instruction pointer, stack pointer, dan state lain yang bergantung pada arsitektur.
10. Karena menyimpan dan memulihkan state membutuhkan siklus CPU serta dapat mengganggu cache dan TLB.
11. Karena thread dalam proses yang sama berbagi address space dan banyak struktur kernel.
12. Responsiveness, throughput, dan fairness.

## 11. Referensi

Referensi yang dicantumkan dalam dokumentasi KodeKloud:

- [Linux Scheduler Documentation](https://www.kernel.org/doc/html/latest/scheduler/index.html) — dokumentasi scheduler Linux.
- [Scheduling (Computing)](https://en.wikipedia.org/wiki/Scheduling_(computing)) — pengantar konsep scheduling.
- Tanenbaum, A. S., & Bos, H. — *Modern Operating Systems*, untuk pembahasan lebih lanjut tentang algoritma scheduling dan context switching.

Materi utama: KodeKloud — *Operating Systems and Applications*, Lesson: **OS Resource Management Part 1**.

---

**Selesai — Lesson 04: OS Resource Management Part 1.**
