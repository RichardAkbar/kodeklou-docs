# Lesson 04 — Operating Systems and Applications

> **Sumber:** KodeKloud — Operating Systems and Applications, *Evolution of Operating Systems* (dokumentasi dan transcript video).  
> **Fokus:** pengertian sistem operasi, fungsi dan tanggung jawab OS, arsitektur berlapis, jenis-jenis sistem operasi, serta evolusi sistem operasi dari era punch cards hingga komputasi modern dan cloud.

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

- Menjelaskan pengertian Operating System (OS) dan perannya dalam sistem komputer.
- Memahami fungsi utama sistem operasi dalam mengelola hardware dan aplikasi.
- Menjelaskan hubungan antara User, Applications, Operating System, Kernel, dan Hardware.
- Mengenali berbagai jenis sistem operasi berdasarkan lingkungan penggunaannya.
- Memahami perkembangan sistem operasi dari tahun 1940-an hingga era modern.
- Menjelaskan kontribusi Unix, MS-DOS, Windows, Linux, Android, dan iOS dalam perkembangan OS.
- Memahami hubungan sistem operasi dengan pekerjaan DevOps, Cloud, dan SRE.

## 2. Apa Itu Operating System?

**Operating System (OS)** atau sistem operasi adalah program sistem khusus yang mengelola seluruh sumber daya komputer dan mengatur bagaimana aplikasi berinteraksi dengan hardware.

Sistem operasi mengambil alih kendali pada tahap awal proses startup, setelah firmware dan bootloader, kemudian mengelola program dan layanan yang berjalan di dalam komputer.

OS berfungsi sebagai penghubung antara pengguna, aplikasi, dan hardware sehingga komputer dapat menjalankan berbagai tugas secara terkoordinasi.

Tanpa sistem operasi, hardware seperti CPU, RAM, storage, dan perangkat lainnya tidak memiliki mekanisme standar untuk bekerja bersama dalam menjalankan aplikasi.

### Fungsi Utama Operating System

| Fungsi | Penjelasan |
|---|---|
| **CPU Management** | Mengatur penggunaan waktu CPU dan penjadwalan proses. |
| **Memory Management** | Mengalokasikan dan melindungi memori yang digunakan aplikasi. |
| **Device Management** | Mengelola perangkat hardware melalui device drivers. |
| **File Management** | Mengatur penyimpanan, akses, dan pengelolaan file melalui filesystem. |
| **Process Management** | Mengelola siklus hidup proses dan thread. |
| **Security Management** | Mengatur hak akses, permissions, dan batas keamanan sistem. |
| **Inter-Process Communication** | Menyediakan mekanisme komunikasi antarproses. |

**Poin penting:** sistem operasi bukan hanya berfungsi menjalankan aplikasi, tetapi juga memastikan sumber daya hardware dapat digunakan secara efisien, aman, dan terkoordinasi.

## 3. Arsitektur Operating System

Sebagian besar sistem operasi modern menggunakan pendekatan arsitektur berlapis (*layered architecture*). Setiap lapisan memiliki tanggung jawab masing-masing dan bekerja sama untuk menjalankan sistem komputer.

### 3.1 Struktur Lapisan Operating System

```text
+------------------------------+
|            USER              |
|       (Pengguna Sistem)      |
+------------------------------+
               |
               v
+------------------------------+
|         APPLICATIONS         |
|   Browser, Editor, Services  |
+------------------------------+
               |
               v
+------------------------------+
|       OS SERVICES / LIBRARIES|
|   System Libraries, Services |
+------------------------------+
               |
               v
+------------------------------+
|            KERNEL            |
| CPU | Memory | Process | I/O  |
+------------------------------+
               |
               v
+------------------------------+
|           HARDWARE           |
| CPU | RAM | Disk | Devices    |
+------------------------------+
```

### 3.2 Komponen Arsitektur

| Komponen | Fungsi |
|---|---|
| **User** | Pengguna yang memberikan perintah atau berinteraksi dengan sistem. |
| **Applications** | Program yang digunakan untuk menjalankan tugas tertentu. |
| **OS Services** | Menyediakan layanan sistem dan library yang digunakan aplikasi. |
| **Kernel** | Inti sistem operasi yang memiliki akses istimewa untuk mengelola hardware dan sumber daya sistem. |
| **Hardware** | Komponen fisik komputer seperti CPU, RAM, storage, dan perangkat input/output. |

### 3.3 Kernel

**Kernel** merupakan bagian inti dari sistem operasi yang bertanggung jawab mengelola komunikasi antara software dan hardware.

Kernel memiliki akses istimewa terhadap sumber daya hardware dan menjalankan fungsi penting seperti:

- CPU scheduling.
- Memory management.
- Process management.
- Device management.
- Input/Output management.

Kernel menjadi komponen yang sangat penting karena kesalahan atau konfigurasi yang tidak tepat pada tingkat kernel dapat menyebabkan sistem mengalami crash atau gangguan keamanan.

**Catatan penting:** perubahan pada kernel dan device drivers perlu dilakukan dengan hati-hati karena dapat memengaruhi keseluruhan sistem.

## 4. Types of Operating Systems

Sistem operasi dikembangkan dengan karakteristik yang berbeda sesuai kebutuhan perangkat dan lingkungan penggunaannya.

### 4.1 Desktop Operating System

<details>
<summary><strong>Penjelasan Desktop OS</strong></summary>

Desktop OS dirancang untuk komputer pribadi dengan antarmuka pengguna yang lengkap dan mendukung penggunaan umum.

**Karakteristik:**
- Memiliki Graphical User Interface (GUI).
- Mendukung berbagai aplikasi.
- Digunakan untuk pekerjaan sehari-hari.
- Mendukung berbagai perangkat hardware.

**Contoh:**
- Windows
- macOS
- Linux Desktop

</details>

### 4.2 Mobile Operating System

<details>
<summary><strong>Penjelasan Mobile OS</strong></summary>

Mobile OS dirancang untuk perangkat seperti smartphone dan tablet dengan fokus pada efisiensi energi, touchscreen, dan sensor.

**Karakteristik:**
- Mengoptimalkan penggunaan baterai.
- Mendukung touchscreen.
- Mengelola sensor dan konektivitas perangkat.
- Dirancang untuk perangkat mobile.

**Contoh:**
- Android
- iOS

</details>

### 4.3 Server Operating System

<details>
<summary><strong>Penjelasan Server OS</strong></summary>

Server OS dirancang untuk menjalankan layanan dan aplikasi yang melayani banyak pengguna atau sistem lain.

**Karakteristik:**
- Mengutamakan stabilitas.
- Mendukung banyak proses dan koneksi secara bersamaan.
- Memiliki kemampuan networking.
- Dirancang untuk ketersediaan dan skalabilitas.

**Contoh:**
- Linux Server
- Windows Server

</details>

### 4.4 Embedded Operating System

<details>
<summary><strong>Penjelasan Embedded OS</strong></summary>

Embedded OS digunakan pada perangkat khusus yang memiliki keterbatasan sumber daya dan kebutuhan operasional tertentu.

**Karakteristik:**
- Memiliki ukuran sistem yang relatif kecil.
- Dirancang untuk perangkat dengan fungsi khusus.
- Mengoptimalkan penggunaan sumber daya.
- Dapat digunakan pada perangkat IoT dan perangkat elektronik.

**Contoh penggunaan:**
- Router.
- Perangkat IoT.
- Sistem elektronik kendaraan.
- Perangkat rumah tangga pintar.

</details>

### 4.5 Real-Time Operating System (RTOS)

<details>
<summary><strong>Penjelasan Real-Time OS</strong></summary>

Real-Time Operating System dirancang untuk menjalankan tugas dengan batas waktu respons yang dapat diprediksi (*deterministic timing*).

**Karakteristik:**
- Memprioritaskan ketepatan waktu eksekusi.
- Memiliki respons yang dapat diprediksi.
- Digunakan untuk sistem kontrol dan perangkat yang membutuhkan respons tepat waktu.

**Contoh:**
- VxWorks
- FreeRTOS

</details>

### Perbandingan Jenis Operating System

| Jenis OS | Fokus Utama | Contoh |
|---|---|---|
| Desktop | Antarmuka pengguna dan penggunaan umum | Windows, macOS, Linux |
| Mobile | Efisiensi baterai dan touchscreen | Android, iOS |
| Server | Stabilitas, skalabilitas, dan networking | Linux Server, Windows Server |
| Embedded | Ukuran kecil dan keterbatasan sumber daya | RTOS, embedded Linux |
| Real-Time | Ketepatan waktu eksekusi | VxWorks, FreeRTOS |

**Poin penting:** setiap sistem operasi memiliki tujuan yang berbeda, tetapi prinsip dasarnya tetap sama, yaitu mengelola sumber daya hardware dan menyediakan lingkungan bagi aplikasi untuk berjalan.

## 5. Evolution of Operating Systems

Sistem operasi modern merupakan hasil perkembangan teknologi komputer selama beberapa dekade. Perubahan ini terjadi karena kebutuhan komputasi semakin kompleks, mulai dari penggunaan komputer secara manual hingga layanan cloud dan perangkat pintar.

### 5.1 Era 1940-an–1950-an: Belum Ada Operating System

Pada periode ini, komputer belum menggunakan sistem operasi seperti sekarang.

**Karakteristik:**
- Programmer berinteraksi langsung dengan hardware.
- Instruksi diberikan menggunakan punch cards, switches, dan physical wiring.
- Setiap pekerjaan harus diprogram secara manual.
- Debugging dapat membutuhkan perubahan atau pengkabelan ulang hardware.

Pada masa ini, komputer belum memiliki mekanisme otomatis untuk mengelola berbagai pekerjaan.

### 5.2 Era 1960-an: Awal Munculnya Operating System

Pada tahun 1960-an, mulai muncul konsep sistem operasi untuk mengotomatisasi pekerjaan komputer.

Dua perkembangan penting:

**1. Batch Processing**

- Digunakan untuk menjalankan pekerjaan secara berurutan.
- IBM mengembangkan sistem batch processor.
- Mengurangi kebutuhan interaksi manual untuk setiap pekerjaan.

**2. Time-Sharing**

- Memungkinkan beberapa pengguna menggunakan komputer yang sama.
- MIT mengembangkan Compatible Time-Sharing System (CTSS).
- Menjadi salah satu fondasi awal multitasking dan penggunaan komputer secara interaktif.

### 5.3 Era 1970-an–1980-an: Unix dan Personal Computing

Periode ini menjadi salah satu tahap penting dalam perkembangan sistem operasi modern.

**Unix**

Unix memperkenalkan dan mempopulerkan berbagai konsep yang masih digunakan hingga saat ini:

- Hierarchical Filesystem.
- Shell Commands.
- User Permissions.
- Multitasking.
- Process Management.

Konsep-konsep tersebut memengaruhi perkembangan banyak sistem operasi dan tools yang digunakan oleh engineer.

**Personal Computing**

Pada periode yang sama, komputer pribadi mulai berkembang.

Contohnya:
- Apple II.
- MS-DOS (1981).

MS-DOS memiliki kemampuan menjalankan satu tugas pada satu waktu dalam penggunaan utamanya, tetapi membuat komputer lebih mudah diakses oleh pengguna rumahan.

### 5.4 Era 1990-an: Graphical User Interface (GUI)

Pada tahun 1990-an, Graphical User Interface (GUI) semakin populer dan mengubah cara manusia menggunakan komputer.

Sebelumnya, pengguna banyak berinteraksi melalui command line. GUI memperkenalkan tampilan visual yang lebih mudah dipahami.

**Karakteristik:**
- Menggunakan windows.
- Menggunakan icons.
- Menggunakan menus.
- Mendukung interaksi menggunakan mouse.
- Mempermudah penggunaan komputer bagi masyarakat umum.

**Contoh:**
- Windows 95.
- Classic Mac OS.

### 5.5 Era 2000-an–Sekarang: Modern Operating Systems

Pada era modern, sistem operasi berkembang dan digunakan pada berbagai jenis perangkat.

**Perkembangan utama:**

- Laptop dan komputer pribadi menggunakan berbagai sistem operasi.
- Linux berkembang menjadi platform penting untuk web server dan server infrastructure.
- Android dan iOS menjadi sistem operasi utama pada perangkat mobile.
- Sistem operasi digunakan pada smartwatch, router, dan perangkat IoT.
- Sistem operasi mendukung lingkungan virtualization, containerization, dan cloud computing.
- Keamanan, networking, dan pengelolaan perangkat menjadi bagian penting dari sistem operasi modern.

### Timeline Evolusi Operating Systems

| Periode | Perkembangan | Karakteristik |
|---|---|---|
| 1940-an–1950-an | Belum ada OS | Interaksi langsung dengan hardware menggunakan punch cards dan switches |
| 1960-an | Batch Processing dan Time-Sharing | Otomatisasi pekerjaan dan penggunaan komputer oleh beberapa pengguna |
| 1970-an–1980-an | Unix dan Personal Computing | Shell, filesystem, permissions, multitasking, MS-DOS |
| 1990-an | Graphical User Interface | Windows, icons, menus, dan interaksi visual |
| 2000-an–sekarang | Modern Operating Systems | Linux server, Android, iOS, virtualization, containerization, dan cloud |

### Inti Evolusi

- **1940–1950-an:** komputer masih dioperasikan secara manual.
- **1960-an:** sistem operasi mulai mengotomatisasi pekerjaan.
- **1970–1980-an:** Unix memperkenalkan konsep penting yang menjadi dasar sistem modern.
- **1990-an:** GUI membuat komputer lebih mudah digunakan.
- **2000-an–sekarang:** OS berkembang untuk mendukung server, mobile, embedded, virtualization, dan cloud computing.

## 6. Operating System dalam Modern Computing

Peran sistem operasi semakin luas seiring berkembangnya teknologi komputasi.

OS modern tidak hanya menjalankan aplikasi, tetapi juga bertanggung jawab terhadap pengelolaan sumber daya, keamanan, konektivitas, dan lingkungan eksekusi.

### Tanggung Jawab OS Modern

| Tanggung Jawab | Penjelasan |
|---|---|
| Application Execution | Menjalankan aplikasi dan layanan sistem. |
| Resource Management | Mengatur CPU, RAM, storage, dan perangkat. |
| Security | Melindungi data serta mengatur akses pengguna dan aplikasi. |
| Networking | Mengelola konektivitas dan komunikasi jaringan. |
| Device Management | Mengelola berbagai perangkat yang terhubung. |
| Virtualization Support | Menyediakan fitur kernel yang mendukung virtualisasi. |
| Containerization Support | Menyediakan fitur kernel yang digunakan teknologi container. |

**Catatan:** virtualisasi dan containerization merupakan teknologi yang memanfaatkan kemampuan sistem operasi dan platform komputasi. Keduanya bukan berarti seluruh proses tersebut dijalankan oleh OS secara mandiri.

## 7. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan pengaitan konsep lesson dengan praktik kerja, bukan kutipan langsung dari KodeKloud.

Operating System merupakan fondasi utama dalam pekerjaan DevOps, Cloud Engineering, dan Site Reliability Engineering karena sebagian besar aplikasi dan infrastruktur berjalan di atas sistem operasi.

| Konsep | Kaitan dengan Pekerjaan |
|---|---|
| Operating System | Memahami lingkungan tempat aplikasi dan service berjalan. |
| Kernel | Memahami dasar pengelolaan resource dan fitur sistem. |
| Process Management | Mengelola proses aplikasi dan service yang berjalan pada server. |
| Memory Management | Menganalisis penggunaan RAM dan permasalahan memory. |
| CPU Scheduling | Memahami penggunaan CPU dan persaingan resource. |
| Filesystem | Mengelola file konfigurasi, log, dan data aplikasi. |
| Permissions | Mengatur hak akses file, direktori, dan pengguna. |
| Device Drivers | Memahami interaksi sistem dengan perangkat hardware. |
| Networking | Memahami konektivitas server dan komunikasi antarservice. |
| Virtualization | Memahami fondasi sistem virtual machine dan infrastruktur cloud. |
| Containerization | Memahami penggunaan fitur kernel untuk menjalankan container. |

### Contoh Penerapan dalam Pekerjaan

**DevOps Engineer**
- Mengelola Linux server.
- Menjalankan aplikasi menggunakan Docker.
- Mengelola service dan proses aplikasi.
- Mengotomatisasi konfigurasi sistem menggunakan Ansible.

**Cloud Engineer**
- Mengelola virtual machine pada AWS, Azure, atau Google Cloud.
- Memahami sistem operasi yang digunakan pada instance cloud.
- Mengelola resource dan konfigurasi server.

**Site Reliability Engineer (SRE)**
- Menganalisis penggunaan CPU dan memory.
- Melakukan troubleshooting pada service.
- Mengidentifikasi masalah sistem yang menyebabkan downtime.
- Menjaga stabilitas dan ketersediaan infrastruktur.

## 8. Poin yang Wajib Diingat

1. Operating System adalah program sistem yang mengelola hardware dan aplikasi.
2. OS menjadi penghubung antara user, applications, dan hardware.
3. Kernel merupakan inti sistem operasi yang berkomunikasi langsung dengan hardware.
4. OS mengelola CPU, memory, process, storage, devices, dan security.
5. Jenis OS meliputi Desktop, Mobile, Server, Embedded, dan Real-Time.
6. Batch Processing dan Time-Sharing merupakan perkembangan penting pada era 1960-an.
7. Unix memperkenalkan konsep penting seperti shell, hierarchical filesystem, permissions, dan multitasking.
8. GUI berkembang pesat pada era 1990-an melalui sistem seperti Windows 95 dan Classic Mac OS.
9. Linux menjadi platform penting dalam server dan lingkungan komputasi modern.
10. Android dan iOS mendominasi lingkungan sistem operasi mobile.
11. Virtualization dan Containerization memanfaatkan kemampuan sistem operasi untuk mendukung komputasi modern.
12. Pemahaman OS merupakan fondasi penting untuk DevOps, Cloud Engineering, dan SRE.

## 9. Knowledge Check

Coba jawab pertanyaan berikut sebelum melihat kunci jawaban.

1. Apa yang dimaksud dengan Operating System?
2. Mengapa komputer membutuhkan sistem operasi?
3. Apa fungsi utama Kernel dalam sebuah sistem operasi?
4. Sebutkan lima fungsi utama Operating System.
5. Apa perbedaan Desktop OS, Mobile OS, Server OS, Embedded OS, dan Real-Time OS?
6. Apa yang dimaksud dengan Batch Processing?
7. Apa kontribusi CTSS terhadap perkembangan sistem operasi?
8. Mengapa Unix menjadi salah satu sistem operasi yang berpengaruh terhadap perkembangan OS modern?
9. Apa perubahan utama yang dibawa Graphical User Interface (GUI) pada era 1990-an?
10. Mengapa Linux banyak digunakan dalam lingkungan server?
11. Apa hubungan Operating System dengan Virtualization dan Containerization?
12. Mengapa pemahaman Operating System penting bagi DevOps Engineer dan SRE?

<details>
<summary><strong>Kunci jawaban</strong></summary>

1. Operating System adalah program sistem yang mengelola sumber daya hardware dan menyediakan lingkungan untuk menjalankan aplikasi.
2. Karena OS mengoordinasikan hardware, aplikasi, dan pengguna agar komputer dapat menjalankan pekerjaan secara teratur.
3. Kernel merupakan inti OS yang mengelola CPU, memory, process, perangkat, dan komunikasi dengan hardware.
4. CPU Management, Memory Management, Device Management, File Management, dan Security Management.
5. Desktop berfokus pada penggunaan umum, Mobile pada perangkat bergerak, Server pada stabilitas dan skalabilitas, Embedded pada perangkat khusus, dan Real-Time pada ketepatan waktu eksekusi.
6. Batch Processing adalah metode menjalankan kumpulan pekerjaan secara berurutan dengan proses yang diotomatisasi.
7. CTSS memperkenalkan time-sharing sehingga beberapa pengguna dapat menggunakan komputer secara interaktif.
8. Unix memopulerkan hierarchical filesystem, shell commands, permissions, dan multitasking.
9. GUI memperkenalkan windows, icons, dan menus sehingga komputer lebih mudah digunakan tanpa harus mengandalkan command line.
10. Linux banyak digunakan karena menjadi platform penting untuk server dan mendukung kebutuhan networking, stabilitas, serta layanan komputasi.
11. Virtualization dan Containerization memanfaatkan kemampuan sistem operasi dan kernel untuk menyediakan lingkungan eksekusi yang terisolasi.
12. Karena pekerjaan DevOps dan SRE melibatkan pengelolaan server, aplikasi, proses, resource, konfigurasi, dan troubleshooting sistem.

</details>

## 10. Referensi

- KodeKloud — *Operating Systems and Applications: Evolution of Operating Systems*.
- [The Linux Kernel Archives](https://www.kernel.org/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Microsoft Learn — Windows Documentation](https://learn.microsoft.com/en-us/windows/)
- [Unix History and Legacy](https://en.wikipedia.org/wiki/Unix)

---

**Selesai — Lesson 04: Operating Systems and Applications.**