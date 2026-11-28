# Lesson 01 — Hardware

> **Sumber utama:** KodeKloud — Computer Architecture, *Computer Components: Hardware*.  
> **Fokus:** komponen hardware eksternal dan internal, fungsi setiap komponen, serta alur pemrosesan input keyboard hingga tampil pada monitor.

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:
- Mengidentifikasi komponen hardware eksternal dan internal.
- Menjelaskan fungsi input devices, output devices, dan peripherals.
- Memahami peran motherboard, CPU, GPU, RAM, dan storage.
- Menjelaskan representasi data menggunakan sistem biner.
- Menelusuri proses ketika tombol keyboard ditekan hingga karakter muncul pada monitor.

## 2. Apa Itu Hardware?

**Hardware** adalah komponen fisik komputer yang dapat dilihat dan disentuh. Hardware menjadi fondasi sistem komputer untuk menerima input, memproses data, menyimpan informasi, dan menghasilkan output.

Materi menggunakan analogi tubuh manusia untuk membantu memahami fungsi komponen:
- CPU dianalogikan sebagai otak yang memproses instruksi.
- RAM sebagai ingatan jangka pendek.
- Storage sebagai ingatan jangka panjang.
- Motherboard sebagai sistem saraf yang menghubungkan komponen.

## 3. External Hardware: Input, Output, dan Peripherals

External hardware dikelompokkan menjadi input devices, output devices, dan peripherals. Beberapa perangkat dapat memiliki fungsi yang saling berkaitan.

| Kategori | Fungsi | Contoh |
|---|---|---|
| **Input** | Menangkap data atau instruksi dari pengguna/lingkungan | Keyboard, mouse, touchpad, webcam, microphone |
| **Output** | Menyajikan hasil pemrosesan kepada pengguna | Monitor, speakers |
| **Peripherals** | Menambahkan atau memperluas fungsi komputer | External drive, game controller, USB hub |

### 3.1 Input Devices

Input devices memasukkan data ke komputer.
- Keyboard dan mouse digunakan untuk mengetik, memilih, dan berinteraksi.
- Touchpad merupakan pointing device yang umum tersedia pada laptop.
- Webcam menangkap gambar.
- Microphone menangkap suara.

Keyboard dapat menggunakan koneksi kabel atau wireless. Ketika tombol ditekan, keyboard menghasilkan sinyal yang kemudian diterjemahkan oleh sistem.

### 3.2 Output Devices

Output devices menyajikan hasil pemrosesan komputer.
- Monitor menampilkan teks dan gambar.
- Speakers mengubah sinyal listrik menjadi suara.
- Cooling system membantu menjaga temperatur komponen agar tidak mengalami overheating.

### 3.3 Peripherals dan Ports

Port memungkinkan perangkat tambahan terhubung ke komputer.

| Port | Fungsi | Keterangan |
|---|---|---|
| VGA | Mengirimkan video analog | Teknologi lama dan hanya membawa video |
| HDMI | Mengirimkan video digital dan audio | Umum digunakan pada monitor dan TV |
| USB | Transfer data dan daya | Digunakan oleh berbagai perangkat |
| Ethernet | Koneksi jaringan kabel | Digunakan untuk konektivitas LAN |

## 4. Power dan Cooling System

**Power Supply**

Power merupakan kebutuhan dasar agar komponen komputer dapat bekerja.
- Laptop umumnya menggunakan baterai internal dan power adapter.
- Desktop menggunakan Power Supply Unit (PSU) untuk mengubah daya listrik dari sumber utama menjadi tegangan yang dibutuhkan komponen.

**Cooling System**

Komputer menghasilkan panas ketika bekerja. Cooling system membantu membuang panas dan menjaga temperatur komponen.

Komponen yang dijelaskan dalam lesson:
- **Fan:** mengalirkan udara untuk membuang panas.
- **Heat sink:** menghantarkan panas menjauh dari komponen.
- **Thermal paste:** membantu meningkatkan kontak perpindahan panas antara processor dan cooler.

Saat melakukan pemeriksaan atau upgrade hardware, lepaskan sumber daya dan perhatikan risiko listrik statis agar komponen tidak rusak dan pengguna tidak cedera.

## 5. Internal Hardware

### 5.1 Motherboard

Motherboard adalah papan sirkuit utama atau **Printed Circuit Board (PCB)** yang menghubungkan CPU, memory, storage, dan perangkat lainnya. Motherboard menyediakan jalur komunikasi agar komponen dapat bertukar data.

Istilah lain untuk motherboard:
- Mainboard
- Baseboard
- MOBO

### 5.2 CPU (Central Processing Unit)

CPU merupakan processor utama yang menjalankan instruksi dan mengoordinasikan aktivitas komputer.

Secara konseptual, CPU memiliki beberapa bagian:
- **Control Unit (CU):** mengatur dan mengendalikan jalannya instruksi.
- **Arithmetic Logic Unit (ALU):** melakukan operasi aritmatika dan logika.
- **Registers:** menyimpan data sementara yang sedang diproses.

### 5.3 GPU (Graphics Processing Unit)

GPU merupakan processor khusus yang menangani rendering grafis dan parallel calculations.

Dua bentuk GPU yang disebutkan:
- **Integrated graphics:** terintegrasi dengan CPU.
- **Discrete GPU:** menggunakan unit GPU terpisah.

### 5.4 RAM (Random Access Memory)

RAM merupakan short-term memory yang digunakan untuk menyimpan data dan instruksi yang sedang aktif digunakan.

Karakteristik RAM:
- Bersifat **volatile memory**.
- Menyimpan data sementara selama proses berjalan.
- Data yang tersimpan akan hilang ketika komputer dimatikan atau kehilangan daya.

### 5.5 Storage: HDD dan SSD

Storage digunakan untuk menyimpan data dalam jangka panjang atau secara persisten.

| HDD | SSD |
|---|---|
| Menggunakan komponen mekanis | Menggunakan flash memory |
| Umumnya lebih lambat | Umumnya lebih cepat |
| Sering lebih ekonomis untuk kapasitas besar | Tidak memiliki bagian bergerak dan lebih tahan terhadap guncangan mekanis |

**Perbedaan penting:** RAM menyimpan data sementara (volatile), sedangkan HDD dan SSD menyimpan data secara persisten.

## 6. Binary Representation

Komputer merepresentasikan data menggunakan sistem biner yang terdiri dari dua nilai, yaitu `0` dan `1`. Secara sederhana, nilai tersebut dianalogikan dengan kondisi OFF dan ON pada rangkaian elektronik.

Contoh huruf kecil `k` dalam ASCII:

```text
01101011
```

Data direpresentasikan sebagai rangkaian bit agar dapat diproses oleh komputer.

## 7. How It Works: Journey of a Keystroke

Lesson ini mengikuti proses ketika pengguna menekan tombol `K` pada keyboard hingga karakter terlihat pada monitor.

1. **Keyboard switch matrix** mendeteksi tombol yang ditekan.
2. **Keyboard controller** mengodekan kejadian tombol menjadi scan code.
3. **Host connection** mengirimkan data ke komputer melalui USB, Bluetooth, atau PS/2.
4. **Operating System:** device driver dan input subsystem memetakan scan code menjadi karakter berdasarkan keyboard layout dan character encoding.
5. **CPU** menjalankan instruksi yang diperlukan untuk memproses input.
6. **RAM** menyimpan data sementara yang diperlukan selama proses berlangsung.
7. **GPU / integrated graphics** membantu merender karakter menjadi tampilan visual.
8. **Display controller** mengirimkan sinyal gambar ke monitor, kemudian monitor menampilkan karakter `K`.

![Alur perjalanan input keyboard hingga tampil di monitor](../images/keyboard-to-screen-flow.png)

Alur ringkas:

```text
Keyboard
   |
   v
Keyboard Switch Matrix
   |
   v
Keyboard Controller
   |
   v
Scan Code → Host Connection
   |
   v
Operating System / Input Subsystem
   |
   v
CPU + RAM
   |
   v
GPU / Integrated Graphics
   |
   v
Display Controller
   |
   v
Monitor → Visible Character: K
```

> **Catatan:** Alur tersebut merupakan gambaran konseptual dari proses yang dijelaskan dalam lesson. Implementasi aktual dapat berbeda bergantung pada perangkat dan sistem operasi.

## 8. Ringkasan Komponen

| Komponen | Fungsi utama |
|---|---|
| Keyboard / Mouse | Menerima input pengguna |
| Motherboard | Menghubungkan komponen komputer |
| CPU | Menjalankan instruksi dan mengoordinasikan proses |
| GPU | Menangani grafis dan komputasi paralel |
| RAM | Menyimpan data sementara |
| HDD / SSD | Menyimpan data secara persisten |
| Power Supply | Menyediakan daya listrik |
| Cooling System | Membantu membuang panas |
| Monitor | Menampilkan output visual |
| Ethernet | Menyediakan konektivitas jaringan kabel |

## 9. Kaitan dengan DevOps, Cloud, dan SRE

Bagian ini merupakan **penerapan praktis dari konsep lesson**, bukan kutipan langsung dari materi KodeKloud.

| Konsep hardware | Kaitan dengan pekerjaan |
|---|---|
| CPU | Memahami kapasitas pemrosesan server dan workload. |
| RAM | Memahami kapasitas memory untuk aplikasi dan proses. |
| Storage | Memahami penyimpanan operating system, aplikasi, database, dan logs. |
| Network Interface / Ethernet | Memahami komunikasi server dengan jaringan. |
| GPU | Mengenali kebutuhan workload grafis dan komputasi paralel. |
| Cooling dan Power | Memahami kebutuhan keandalan perangkat fisik di data center. |

Dalam cloud computing, pengguna memilih kapasitas virtual CPU, memory, dan storage. Pemahaman fungsi resource fisik membantu ketika menentukan kapasitas dan menganalisis performa workload.

## 10. Poin yang Wajib Diingat

1. Hardware adalah fondasi fisik sistem komputer.
2. External hardware mencakup input devices, output devices, dan peripherals.
3. Motherboard menghubungkan komponen utama dan menyediakan jalur komunikasi.
4. CPU menjalankan instruksi; GPU dioptimalkan untuk grafis dan komputasi paralel.
5. RAM bersifat volatile, sedangkan HDD dan SSD merupakan persistent storage.
6. Komputer merepresentasikan data menggunakan bit `0` dan `1`.
7. Input keyboard diproses melalui keyboard controller, host, operating system, CPU, memory, graphics, dan display.
8. CPU, RAM, storage, dan network merupakan resource penting dalam infrastruktur server.

## 11. Knowledge Check

Coba jawab sebelum melihat kunci jawaban.

1. Apa perbedaan utama antara RAM dan storage?
2. Komponen apa yang menghubungkan CPU, RAM, dan storage?
3. Apa perbedaan fungsi CPU dan GPU?
4. Mengapa komputer menggunakan representasi biner?
5. Apa yang terjadi setelah keyboard controller menghasilkan scan code?
6. Apa fungsi Ethernet pada komputer?

<details>
<summary><strong>Kunci jawaban</strong></summary>

1. RAM menyimpan data sementara dan bersifat volatile, sedangkan HDD/SSD menyimpan data secara persisten.
2. Motherboard.
3. CPU menjalankan instruksi umum dan mengoordinasikan proses; GPU dioptimalkan untuk grafis dan perhitungan paralel.
4. Karena rangkaian elektronik komputer bekerja dengan dua kondisi dasar yang secara sederhana direpresentasikan sebagai 0 dan 1.
5. Scan code dikirim ke host melalui koneksi seperti USB, Bluetooth, atau PS/2, lalu diproses oleh OS input subsystem.
6. Menyediakan konektivitas jaringan kabel.

</details>

## 12. Referensi

- KodeKloud — *Computer Architecture, Computer Components: Hardware*.
- [HowStuffWorks — How Computers Work](https://computer.howstuffworks.com/).
- [Wikipedia — Motherboard](https://en.wikipedia.org/wiki/Motherboard).

---

**Selesai — Lesson 01: Hardware.**
