# Lesson 04 — OS Resource Management Part 2

## 1. Tujuan Pembelajaran

Setelah mempelajari materi ini, kita diharapkan mampu:

- Menjelaskan pengertian thread dan hubungannya dengan process.
- Memahami perbedaan concurrency dan parallelism.
- Menjelaskan bagaimana OS menjadwalkan thread pada satu atau beberapa CPU core.
- Memahami cara kerja interrupt dan Interrupt Service Routine (ISR).
- Menjelaskan peran device driver dalam menangani komunikasi antara OS dan hardware.

## 2. Thread dan Process

Pada materi sebelumnya, kita mempelajari bagaimana OS melakukan context switching antar-process. Aplikasi modern juga dapat membagi pekerjaannya menjadi beberapa bagian yang disebut **thread**.

### 2.1 Pengertian Thread

Thread adalah unit eksekusi ringan (*lightweight unit of execution*) di dalam sebuah process.

Thread yang berada dalam process yang sama berbagi:
- Memory atau address space.
- Open files.
- Resource milik process.

Karena berbagi memory dan resource, perpindahan antar-thread biasanya lebih murah dibandingkan perpindahan antar-process.

### 2.2 Contoh Thread dalam Browser

Sebuah browser dapat menjalankan beberapa pekerjaan melalui thread yang berbeda. Contohnya:

- Thread untuk mengambil dan menampilkan konten halaman.
- Thread untuk menangani input pengguna, seperti scroll dan klik.
- Thread untuk melakukan decoding video.

Thread-thread tersebut dapat berjalan di dalam process yang sama dan berbagi memory process tersebut.

### 2.3 Implikasi Penggunaan Thread

| Karakteristik | Penjelasan |
|---|---|
| Context switch lebih ringan | Thread berbagi memory dan resource dalam process yang sama |
| Komunikasi lebih mudah | Thread dapat berkomunikasi melalui shared memory |
| Membutuhkan synchronization | Akses bersama ke data perlu diatur agar tidak terjadi race condition |
| Dapat dijadwalkan OS | Scheduler dapat menjadwalkan thread secara individual |

### 2.4 Race Condition dan Synchronization

Karena thread berbagi memory, dua thread dapat mengakses atau mengubah data yang sama pada waktu yang berdekatan. Jika akses tersebut tidak diatur, hasilnya dapat menjadi tidak konsisten. Kondisi ini disebut **race condition**.

Untuk mengendalikan akses ke data bersama, developer dapat menggunakan mekanisme synchronization, seperti:

- Locks.
- Mutexes.
- Semaphores.
- Condition variables.

Synchronization membantu memastikan akses ke shared data berlangsung dengan aman dan terkoordinasi.

## 3. Concurrency vs. Parallelism

Concurrency dan parallelism sama-sama berkaitan dengan pengerjaan banyak tugas, tetapi cara pelaksanaannya berbeda.

### 3.1 Concurrency

Concurrency adalah kondisi ketika beberapa tugas membuat kemajuan dengan cara bergantian menggunakan CPU, misalnya melalui time-slicing pada satu core.

Pada single-core, hanya satu instruction stream yang berjalan pada satu waktu. OS berpindah dengan cepat dari satu tugas ke tugas lainnya sehingga semua tugas dapat membuat kemajuan.

Analogi: berpindah-pindah channel televisi dengan cepat.

### 3.2 Parallelism

Parallelism adalah kondisi ketika beberapa tugas benar-benar dieksekusi secara bersamaan pada CPU core yang berbeda.

Dengan beberapa core, OS dapat menempatkan thread yang berbeda pada core yang berbeda sehingga thread tersebut berjalan pada waktu yang sama.

Analogi: menonton beberapa layar yang berbeda secara bersamaan.

### 3.3 Hubungan Jumlah Thread dan CPU Core

Ketika OS memetakan runnable thread ke CPU core:

- Jika jumlah runnable thread lebih banyak daripada jumlah core, OS menggunakan time-slicing sehingga thread bergantian berjalan (concurrency).
- Jika jumlah runnable thread tidak lebih banyak daripada jumlah core, OS dapat menempatkan thread pada core yang berbeda agar berjalan bersamaan (parallelism).

### 3.4 Mengamati Penggunaan Multi-Core

Materi menyarankan penggunaan Activity Monitor atau Task Manager untuk melihat grafik penggunaan CPU. Setiap core biasanya memiliki grafik utilisasi tersendiri.

Ketika beberapa workload berjalan, misalnya download besar dan video call, beberapa core dapat menunjukkan peningkatan penggunaan secara bersamaan. Hal ini dapat memperlihatkan aktivitas parallelism.

### 3.5 Perbandingan Process, Thread, Concurrency, dan Parallelism

| Konsep | Deskripsi | Contoh |
|---|---|---|
| Process | Unit eksekusi terisolasi dengan address space sendiri | Menjalankan Chrome dan Terminal sebagai aplikasi berbeda |
| Thread | Unit eksekusi ringan di dalam process yang berbagi memory | Thread rendering browser dan thread networking |
| Concurrency | Eksekusi yang diselingi pada core yang sama melalui time-slicing | Single-core menjalankan beberapa aplikasi secara bergantian |
| Parallelism | Eksekusi simultan pada beberapa core | CPU multi-core menjalankan video encoding dan download pada saat yang sama |

## 4. Interrupts dan Alur Scheduling OS

Interrupt adalah sinyal yang meminta perhatian CPU/OS ketika suatu peristiwa membutuhkan penanganan, misalnya penekanan tombol keyboard.

Ketika interrupt terjadi, OS menjalankan urutan penanganan yang singkat dan terstruktur.

### 4.1 Tahapan Penanganan Interrupt

1. Menyimpan context task yang sedang berjalan, termasuk registers, program counter, dan stack pointer.
2. Memindahkan kontrol ke **Interrupt Service Routine (ISR)**.
3. ISR dan device driver menangani peristiwa, misalnya membaca scancode dari keyboard.
4. Memulihkan context yang sebelumnya disimpan.
5. Melanjutkan kembali task yang sempat dihentikan.

Alur sederhana:

```text
Task sedang berjalan
       ↓
Hardware mengirim interrupt
       ↓
OS menyimpan context task
       ↓
Kontrol dialihkan ke ISR
       ↓
ISR / driver menangani event
       ↓
OS memulihkan context
       ↓
Task dilanjutkan kembali
```

Mekanisme ini membantu sistem tetap responsif. Task yang sedang berjalan hanya dihentikan sementara agar OS dapat menangani event yang membutuhkan perhatian.

### 4.2 Jenis-Jenis Interrupt

| Jenis interrupt | Sumber | Penggunaan umum |
|---|---|---|
| Hardware interrupt | Keyboard, mouse, NIC, disk controller | Meminta penanganan segera untuk event I/O |
| Timer interrupt | CPU timer/tick | Mendukung preemptive scheduling dan pengaturan time slice |
| Software interrupt / syscall | Permintaan user space terhadap layanan kernel | System calls seperti `read`, `write`, dan process control |

## 5. Device Drivers

Device driver adalah program yang bertindak sebagai penerjemah antara sistem operasi dan hardware.

Peran device driver:

- Menerjemahkan sinyal khusus perangkat menjadi operasi standar yang dapat dipahami OS.
- Menerjemahkan permintaan OS menjadi instruksi atau komunikasi yang sesuai dengan perangkat.
- Membantu OS mengenali dan mengendalikan perangkat.
- Berperan dalam penanganan interrupt, termasuk implementasi ISR handler dan mengantrekan pekerjaan untuk diproses kemudian.

Driver sering berjalan di **kernel space**, meskipun penempatan driver dapat berbeda bergantung pada sistem.

Tanpa driver yang sesuai, OS mungkin tidak dapat mengenali perangkat atau menginterpretasikan sinyal hardware dengan benar.

## 6. Hubungan Thread, Scheduling, Interrupt, dan Driver

Keempat konsep tersebut bekerja bersama untuk membuat sistem dapat menjalankan banyak pekerjaan dan tetap responsif.

```text
Process
  ├── Thread 1
  ├── Thread 2
  └── Thread 3
        ↓
OS Scheduler mengatur thread ke CPU core
        ↓
Concurrency atau Parallelism

Ketika ada event perangkat:
Hardware → Interrupt → ISR / Driver
                         ↓
                Context dipulihkan
                         ↓
                 Task dilanjutkan
```

- Thread membagi pekerjaan dalam satu process menjadi unit eksekusi yang lebih kecil.
- Scheduler menentukan thread yang memperoleh CPU.
- Concurrency memungkinkan beberapa tugas membuat kemajuan melalui pergantian giliran.
- Parallelism memungkinkan beberapa tugas berjalan simultan pada core berbeda.
- Interrupt memungkinkan perangkat meminta perhatian OS ketika suatu event terjadi.
- Driver menerjemahkan komunikasi antara OS dan perangkat.

## 7. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep materi dalam lingkungan DevOps, Cloud, dan SRE.

| Konsep materi | Relevansi praktis |
|---|---|
| Process dan thread | Membantu memahami bagaimana aplikasi server menjalankan beberapa pekerjaan |
| Shared memory | Penting ketika menganalisis komunikasi dan akses data antar-thread |
| Race condition | Membantu memahami bug akibat akses bersamaan terhadap data bersama |
| Synchronization | Relevan untuk menjaga konsistensi data pada aplikasi multithread |
| Concurrency | Membantu memahami bagaimana workload berbagi waktu CPU |
| Parallelism | Menjelaskan pemanfaatan beberapa CPU core untuk menjalankan workload secara simultan |
| Interrupts | Membantu memahami bagaimana OS merespons event perangkat dan timer |
| Device drivers | Menjadi dasar pemahaman interaksi OS dengan perangkat keras host |

Dalam troubleshooting, pemahaman process, thread, concurrency, dan parallelism membantu menganalisis perilaku aplikasi serta pemanfaatan CPU. Konsep synchronization juga penting ketika aplikasi multithread menunjukkan masalah akibat akses data bersama.

## 8. Poin yang Wajib Diingat

1. Thread adalah unit eksekusi ringan di dalam sebuah process.
2. Thread dalam process yang sama berbagi address space, memory, dan resource tertentu.
3. Context switch antar-thread dalam process yang sama biasanya lebih murah daripada antar-process.
4. Shared memory membuat komunikasi antar-thread lebih mudah, tetapi membutuhkan synchronization.
5. Race condition dapat terjadi ketika beberapa thread mengakses data bersama tanpa pengaturan yang tepat.
6. Concurrency berarti beberapa tugas membuat kemajuan dengan bergantian menggunakan CPU.
7. Parallelism berarti beberapa tugas berjalan secara simultan pada CPU core yang berbeda.
8. Interrupt memungkinkan perangkat meminta perhatian OS ketika event membutuhkan penanganan.
9. ISR menangani interrupt, kemudian OS memulihkan context dan melanjutkan task sebelumnya.
10. Device driver menerjemahkan komunikasi antara OS dan hardware.
11. Hardware interrupt, timer interrupt, dan software interrupt/syscall memiliki sumber serta kegunaan yang berbeda.

## 9. Knowledge Check

1. Apa yang dimaksud dengan thread?
2. Apa saja resource yang dibagikan oleh thread dalam process yang sama?
3. Mengapa context switching antar-thread biasanya lebih murah daripada antar-process?
4. Mengapa penggunaan shared memory membutuhkan synchronization?
5. Apa perbedaan concurrency dan parallelism?
6. Apa yang terjadi jika jumlah runnable thread lebih banyak daripada jumlah CPU core?
7. Apa fungsi Activity Monitor atau Task Manager dalam mengamati parallelism?
8. Apa yang dimaksud dengan interrupt?
9. Sebutkan tahapan penanganan interrupt oleh OS.
10. Apa perbedaan hardware interrupt, timer interrupt, dan software interrupt/syscall?
11. Apa fungsi device driver?
12. Mengapa driver berperan penting dalam penanganan interrupt?

## 10. Kunci Jawaban

1. Thread adalah unit eksekusi ringan di dalam sebuah process.
2. Thread berbagi memory/address space, open files, dan resource process lainnya.
3. Karena thread dalam process yang sama berbagi address space dan banyak resource, sehingga lebih sedikit state yang perlu diganti.
4. Karena beberapa thread dapat mengakses atau mengubah data yang sama, sehingga perlu pengaturan untuk mencegah race condition dan state yang tidak konsisten.
5. Concurrency adalah beberapa tugas membuat kemajuan dengan bergantian menggunakan CPU; parallelism adalah beberapa tugas berjalan simultan pada core berbeda.
6. OS menggunakan time-slicing agar thread memperoleh giliran CPU secara bergantian.
7. Untuk melihat grafik penggunaan CPU per core dan mengamati aktivitas workload pada core yang berbeda.
8. Interrupt adalah sinyal yang meminta perhatian OS/CPU untuk menangani suatu event.
9. Menyimpan context, menjalankan ISR, menangani event melalui ISR/driver, memulihkan context, lalu melanjutkan task.
10. Hardware interrupt berasal dari perangkat seperti keyboard atau NIC; timer interrupt berasal dari timer CPU; software interrupt/syscall berasal dari permintaan program terhadap layanan kernel.
11. Menerjemahkan sinyal dan operasi khusus perangkat agar OS dan hardware dapat berkomunikasi.
12. Driver membantu menangani sinyal perangkat dan dapat mengimplementasikan ISR handler serta mengantrekan pekerjaan untuk diproses kemudian.

## 11. Referensi

Materi utama: KodeKloud — *Operating Systems and Applications*, Lesson: **OS Resource Management Part 2**.

---

**Selesai — Lesson 04: OS Resource Management Part 2.**
