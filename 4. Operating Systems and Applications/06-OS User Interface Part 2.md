# Lesson 04 — OS User Interface Part 2

## 1. Tujuan Pembelajaran

Setelah mempelajari materi ini, kita diharapkan mampu:

- Menjelaskan bagaimana aplikasi meminta akses ke hardware melalui OS.
- Memahami hubungan API, system calls, kernel, device drivers, dan hardware.
- Menjelaskan alasan OS menjadi perantara akses hardware.
- Memahami bagaimana OS menormalkan input dan mengatur output.
- Mengidentifikasi berbagai input modality dan fitur accessibility pada sistem operasi.

## 2. Bagaimana Aplikasi Mengakses Hardware?

Aplikasi tidak mendapatkan akses langsung dan tanpa batas ke hardware. Aplikasi tidak dapat begitu saja menulis data ke disk, memutar audio melalui speaker, atau menggambar tampilan pada layar tanpa melalui sistem operasi.

OS bertindak sebagai **gatekeeper** yang mengatur setiap permintaan aplikasi terhadap hardware.

Aplikasi meminta layanan melalui dua lapisan yang saling berhubungan:

### 2.1 Application Programming Interface (API)

API adalah kumpulan fungsi dan aturan yang dapat digunakan aplikasi untuk meminta layanan dari sistem operasi.

Contoh permintaan melalui API:
- Menyimpan file.
- Memutar suara.
- Mengakses kamera.

API menyediakan cara yang lebih mudah dan konsisten bagi aplikasi untuk meminta layanan tanpa harus memahami detail hardware.

### 2.2 System Calls

System calls adalah titik masuk tingkat rendah yang disediakan kernel untuk menjalankan operasi yang membutuhkan layanan sistem, termasuk operasi yang berhubungan dengan hardware.

Ketika aplikasi memanggil fungsi API, fungsi tersebut biasanya akan memicu satu atau beberapa system calls. Kernel kemudian memeriksa permission dan menggunakan device driver untuk berkomunikasi dengan hardware.

### 2.3 Alur Akses Hardware

Alur umum yang dijelaskan dalam materi:

```text
Application
    ↓
API / Library
    ↓
System Call
    ↓
Kernel
    ↓
Device Driver
    ↓
Hardware
```

Penjelasan alur:

1. Aplikasi meminta suatu layanan melalui API atau library.
2. API/library meneruskan permintaan melalui system call.
3. Kernel memvalidasi permission dan mengatur operasi.
4. Kernel menggunakan device driver untuk berkomunikasi dengan perangkat.
5. Hardware menjalankan operasi yang diminta.

Device driver umumnya berjalan di kernel space, meskipun beberapa driver dapat berjalan di user space.

### 2.4 Contoh System Call dalam C

Materi memberikan contoh operasi file menggunakan `open()`, `write()`, dan `close()`:

```c
int fd = open("file.txt", O_WRONLY | O_CREAT, 0644);
write(fd, "Hello\n", 6);
close(fd);
```

Fungsi tingkat lebih tinggi seperti `fopen()` atau `std::ofstream` dapat memanggil `open()` dan `write()` di balik layar.

### 2.5 Mengamati System Calls dengan strace

Di Linux, `strace` dapat digunakan untuk mengamati system calls yang dilakukan suatu program.

Contoh:

```bash
strace -e trace=open,write ls
```

Utilitas seperti `ls` juga mengandalkan system calls, misalnya `getdents`, `stat`, dan `write`, untuk membaca informasi direktori dan menampilkan hasilnya.

## 3. Mengapa OS Menjadi Perantara?

Pemisahan antara aplikasi dan hardware memiliki tiga tujuan utama:

| Tujuan | Penjelasan |
|---|---|
| Safety | Mencegah aplikasi melakukan operasi sembarangan atau berbahaya yang dapat mengganggu sistem maupun aplikasi lain |
| Simplicity | Developer dapat menggunakan API yang stabil dan terdokumentasi tanpa harus memahami detail setiap hardware |
| Stability | OS tetap mengendalikan sumber daya sehingga mengurangi risiko crash dan kerusakan data ketika aplikasi mengalami kegagalan |

Dengan desain ini, aplikasi tidak mengendalikan hardware secara langsung. Aplikasi mengajukan permintaan, OS memutuskan apakah dan bagaimana permintaan dijalankan.

## 4. Input dan Output: Normalized Events

### 4.1 Pengolahan Input

Setiap tindakan pengguna, seperti mengetuk layar, mengetik, mengeklik, atau menggeser, dimulai sebagai input mentah dari device driver.

OS kemudian:
1. Menerima input mentah.
2. Menginterpretasikan input, misalnya menentukan posisi sentuhan atau tombol keyboard yang ditekan.
3. Mengubahnya menjadi event dengan format standar.
4. Mengirimkan event kepada aplikasi yang sedang fokus atau subsistem sistem yang sesuai.

Dengan format event yang konsisten, aplikasi tidak harus menangani setiap detail perangkat secara terpisah.

### 4.2 Pengolahan Output

Output juga dikelola melalui OS. Ketika aplikasi ingin menampilkan teks, menggambar grafik, memutar audio, atau menghasilkan getaran, aplikasi meminta layanan kepada OS.

OS menentukan bagaimana:
- Pixel ditampilkan pada layar.
- Audio dicampur dan diarahkan ke speaker atau headphone.
- Haptic atau getaran diteruskan ke hardware yang sesuai.

## 5. Modern Input Modalities

Sistem operasi mendukung berbagai jenis input dan menormalkannya agar dapat digunakan aplikasi dengan cara yang konsisten.

| Input modality | Peran OS |
|---|---|
| Mouse / Touch / Keyboard | Diterjemahkan menjadi pointer dan keyboard events, termasuk koordinat serta informasi tombol atau status |
| Voice | Diubah menjadi teks atau perintah melalui speech recognition frameworks |
| Stylus | Menyediakan informasi tekanan, kemiringan, dan koordinat presisi melalui API umum |
| Game controllers | Disediakan melalui gamepad APIs standar, termasuk pemetaan tombol dan sumbu |
| Eye tracking / Face tracking | Data gaze atau face landmarks disediakan sebagai event atau state object |

Karena OS menyediakan format event dan API yang konsisten, developer aplikasi biasanya tidak perlu membuat kode khusus untuk setiap model hardware. Developer cukup menangani event standar, sedangkan OS menangani detail perangkat.

## 6. Accessibility sebagai Fitur Inti OS

Accessibility merupakan bagian penting dari sistem operasi modern, bukan sekadar fitur tambahan. Tujuannya adalah membuat perangkat dapat digunakan oleh lebih banyak orang dengan kebutuhan yang berbeda.

Contoh fitur accessibility:

| Fitur | Manfaat |
|---|---|
| High contrast dan large text | Membantu pengguna dengan keterbatasan penglihatan |
| Screen reader dan text-to-speech | Membantu pengguna tunanetra mengakses informasi |
| Closed captions dan audio descriptions | Membantu pengguna dengan keterbatasan pendengaran |
| Voice control dan alternative input methods | Membantu pengguna dengan keterbatasan motorik |
| Speech-to-text dan dictation | Menyediakan metode input alternatif bagi pengguna dengan perbedaan kemampuan berbicara |

Fitur accessibility juga bermanfaat bagi pengguna secara umum. Contohnya dark mode, captions, dictation, dan system-wide zoom.

## 7. Ringkasan Alur Interaksi

Konsep utama dalam materi dapat diringkas sebagai berikut:

```text
Pengguna
   ↓
Input device / modality
   ↓
Device Driver
   ↓
Operating System
   ↓
Normalized Event
   ↓
Aplikasi

Aplikasi
   ↓
API / Library
   ↓
System Call
   ↓
Kernel
   ↓
Device Driver
   ↓
Hardware Output
```

Inti konsepnya: **aplikasi meminta, OS memutuskan, dan kernel melalui system calls serta driver berkomunikasi dengan hardware.**

## 8. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep materi dalam lingkungan DevOps, Cloud, dan SRE.

| Konsep materi | Relevansi praktis |
|---|---|
| API | Aplikasi dan layanan menggunakan API OS atau library untuk meminta layanan sistem |
| System calls | Membantu memahami bagaimana proses aplikasi berinteraksi dengan layanan kernel |
| Kernel dan device drivers | Menjadi dasar pemahaman interaksi sistem operasi dengan perangkat dan sumber daya host |
| `strace` | Membantu troubleshooting dengan mengamati system calls yang dilakukan proses Linux |
| Normalized events | Menunjukkan bagaimana OS menyederhanakan variasi perangkat melalui antarmuka yang konsisten |
| Accessibility | Mengingatkan bahwa desain sistem dan aplikasi perlu mempertimbangkan aksesibilitas pengguna |

Dalam troubleshooting Linux, `strace` dapat membantu menelusuri operasi sistem yang dilakukan suatu program. Pemahaman API dan system calls juga membantu menjelaskan bahwa aplikasi bergantung pada layanan OS, bukan mengakses hardware secara bebas.

## 9. Poin yang Wajib Diingat

1. Aplikasi tidak memiliki akses langsung dan tanpa batas ke hardware.
2. OS bertindak sebagai gatekeeper untuk permintaan aplikasi.
3. API menyediakan fungsi dan aturan bagi aplikasi untuk meminta layanan.
4. System calls merupakan jalur tingkat rendah menuju layanan kernel.
5. Alur umumnya adalah app → API/library → system call → kernel → device driver → hardware.
6. Pemisahan akses hardware bertujuan menjaga safety, simplicity, dan stability.
7. OS mengubah input mentah menjadi event standar yang dapat diproses aplikasi.
8. OS juga mengatur output seperti tampilan, audio, dan haptics.
9. Berbagai input modality mencakup mouse, touch, keyboard, voice, stylus, game controller, eye tracking, dan face tracking.
10. Accessibility merupakan tanggung jawab inti OS agar perangkat dapat digunakan lebih banyak orang.

## 10. Knowledge Check

1. Mengapa aplikasi tidak diperbolehkan mengakses hardware secara langsung dan tanpa batas?
2. Apa fungsi API dalam interaksi aplikasi dengan OS?
3. Apa yang dimaksud dengan system call?
4. Sebutkan urutan alur aplikasi hingga hardware yang dijelaskan dalam materi.
5. Apa tiga tujuan utama pemisahan akses aplikasi dan hardware?
6. Apa fungsi kernel dalam alur permintaan hardware?
7. Untuk apa perintah `strace -e trace=open,write ls` digunakan?
8. Apa yang dimaksud dengan normalized events?
9. Sebutkan minimal empat input modality yang dapat ditangani OS.
10. Mengapa accessibility disebut sebagai fitur inti sistem operasi?

## 11. Kunci Jawaban

1. Untuk menjaga keamanan dan stabilitas sistem serta mencegah aplikasi melakukan operasi yang dapat merusak sistem atau aplikasi lain.
2. API menyediakan fungsi dan aturan yang digunakan aplikasi untuk meminta layanan OS.
3. System call adalah titik masuk tingkat rendah yang disediakan kernel untuk menjalankan operasi sistem.
4. Application → API/library → system call → kernel → device driver → hardware.
5. Safety, simplicity, dan stability.
6. Kernel memvalidasi permission dan mengatur operasi, termasuk menggunakan device driver untuk berkomunikasi dengan hardware.
7. Untuk mengamati system calls `open` dan `write` yang dilakukan program `ls`.
8. Event standar hasil interpretasi OS terhadap input mentah agar aplikasi dapat memproses input secara konsisten.
9. Mouse/touch/keyboard, voice, stylus, game controllers, eye tracking, atau face tracking.
10. Karena accessibility membantu membuat perangkat dapat digunakan oleh lebih banyak orang dengan kebutuhan yang berbeda.

## 12. Referensi

Referensi yang dicantumkan dalam dokumentasi KodeKloud:

- [Kernel and System Calls Overview](https://en.wikipedia.org/wiki/System_call) — pengantar kernel dan system calls.
- [strace](https://strace.io/) — alat untuk melacak system calls dan signals.
- [Kubernetes Documentation](https://kubernetes.io/docs/) — dokumentasi Kubernetes.
- [W3C Accessibility Standards and Guidelines](https://www.w3.org/WAI/standards-guidelines/) — standar dan panduan accessibility.

Materi utama: KodeKloud — *Operating Systems and Applications*, Lesson: **OS User Interface Part 2**.

---

**Selesai — Lesson 04: OS User Interface Part 2.**
