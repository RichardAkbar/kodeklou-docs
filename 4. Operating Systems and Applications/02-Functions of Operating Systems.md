# Lesson 04 --- Operating Systems and Applications

## Functions of Operating Systems

> **Sumber:** KodeKloud --- Operating Systems and Applications,
> *Functions of Operating Systems* (dokumentasi dan transcript video).\
> **Fokus:** fungsi internal sistem operasi, proses booting, serta
> subsystem yang mengelola proses, memori, perangkat, filesystem,
> keamanan, dan startup sistem.

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

-   Memahami fungsi utama Operating System.
-   Menjelaskan proses startup atau booting komputer.
-   Memahami peran Kernel dalam sistem operasi.
-   Mengenali komponen utama OS dan tanggung jawabnya.
-   Memahami Process Management dan Memory Management.
-   Memahami fungsi File System, Device Drivers, serta Authentication &
    Security.
-   Menjelaskan hubungan antarbagian OS ketika aplikasi dijalankan.

## 2. Fungsi Utama Operating System

Operating System (OS) mengelola hardware dan menjalankan aplikasi. OS
bukan hanya satu program besar, melainkan kumpulan subsystem yang
bekerja sama untuk memastikan komputer berjalan dengan baik.

  -----------------------------------------------------------------------
  Komponen                Analogi                 Fungsi
  ----------------------- ----------------------- -----------------------
  **Kernel**              Boss                    Mengatur hardware,
                                                  scheduling, memory, dan
                                                  kontrol sistem.

  **Process Manager /     Juggler                 Mengelola proses dan
  Scheduler**                                     thread serta membagi
                                                  waktu CPU.

  **Memory Manager**      Organizer               Mengatur alokasi dan
                                                  penggunaan memory,
                                                  virtual memory, dan
                                                  paging.

  **File System**         Librarian               Mengatur penyimpanan,
                                                  pengambilan file,
                                                  permissions, dan
                                                  metadata.

  **Device Drivers**      Translator              Menghubungkan OS dengan
                                                  perangkat hardware.

  **Authentication &      Guard                   Memverifikasi identitas
  Security**                                      dan mengatur hak akses.
  -----------------------------------------------------------------------

**Poin penting:** kernel merupakan inti OS, tetapi tanggung jawab sistem
operasi dijalankan oleh beberapa subsystem. Sebagian fungsi berjalan di
kernel-space dan sebagian lainnya di user-space.

## 3. Kernel --- The Boss

**Kernel** adalah inti sistem operasi yang bertanggung jawab mengatur
komunikasi antara software dan hardware.

Tanggung jawab Kernel:

-   Hardware abstraction.
-   CPU scheduling.
-   Memory control.
-   Mengelola proses dan interrupt.
-   Menyediakan mekanisme keamanan inti.

Kernel memiliki akses istimewa terhadap hardware dan sumber daya sistem.
Kesalahan pada kernel dapat memengaruhi keseluruhan sistem.

**Contoh:** ketika aplikasi membutuhkan CPU dan RAM, kernel mengatur
akses terhadap resource tersebut.

**Relevansi DevOps:** kernel penting ketika bekerja dengan Linux Server,
Docker, dan Kubernetes karena teknologi tersebut memanfaatkan kemampuan
kernel untuk mengelola resource dan proses.

## 4. Process Manager --- The Juggler

**Process Manager** bertugas mengelola aplikasi atau program yang sedang
berjalan. Process manager dan scheduler membuat proses/thread serta
mengalokasikan waktu CPU agar beberapa program dapat berjalan secara
bersamaan.

Tanggung jawab:

-   Membuat dan menghentikan proses.
-   Mengelola thread.
-   Membagikan waktu CPU.
-   Mengatur eksekusi proses secara bersamaan.

**Process** adalah program yang sedang dieksekusi oleh sistem operasi.

Contoh proses: browser, Nginx, MySQL, dan aplikasi lain yang sedang
berjalan.

### Contoh perintah Linux

Melihat proses:

``` bash
ps aux
```

Melihat proses secara interaktif:

``` bash
top
```

Mencari proses berdasarkan nama:

``` bash
pgrep nginx
```

Menghentikan proses berdasarkan PID:

``` bash
kill <PID>
```

**Relevansi DevOps:** Process Management digunakan untuk memeriksa
aplikasi yang hang, service yang berhenti, atau proses yang menggunakan
CPU terlalu tinggi.

## 5. Memory Manager --- The Organizer

**Memory Manager** bertanggung jawab mengelola penggunaan memori
komputer, terutama RAM.

Tanggung jawab:

-   Mengalokasikan memory untuk aplikasi.
-   Melacak penggunaan memory.
-   Mengelola virtual memory.
-   Mengatur memory paging.
-   Melindungi address space setiap proses.

### Konsep penting

-   **RAM:** memori utama untuk menyimpan data dan instruksi yang sedang
    digunakan.
-   **Virtual Memory:** mekanisme yang memberikan ruang alamat virtual
    kepada proses dan memetakannya ke memori fisik atau penyimpanan
    sesuai kebutuhan.
-   **Paging:** mekanisme pengelolaan memori dengan membagi ruang alamat
    menjadi unit berukuran tetap yang disebut pages.
-   **Swap:** ruang penyimpanan yang dapat digunakan sebagai pendukung
    virtual memory ketika RAM mengalami tekanan penggunaan.

### Contoh perintah Linux

Melihat penggunaan RAM:

``` bash
free -h
```

Melihat penggunaan memory secara interaktif:

``` bash
top
```

Melihat informasi memory:

``` bash
cat /proc/meminfo
```

**Relevansi DevOps dan SRE:** Memory Management penting ketika server
kehabisan RAM, aplikasi mengalami memory leak, container mengalami
OOMKilled, atau Kubernetes Pod mengalami tekanan penggunaan memory.

## 6. File System --- The Librarian

**File System** mengatur bagaimana data disimpan, diorganisasikan, dan
diakses melalui media penyimpanan.

Tanggung jawab:

-   Menyimpan dan mengambil file.
-   Mengatur nama file dan direktori.
-   Mengelola timestamps.
-   Mengatur permissions.
-   Mengelola metadata direktori.
-   Mengatur alokasi penyimpanan.

### Contoh struktur filesystem Linux

``` text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── opt
├── root
├── tmp
├── usr
└── var
```

  Direktori   Fungsi
  ----------- ---------------------------------------------------
  `/etc`      Menyimpan file konfigurasi sistem.
  `/home`     Direktori pengguna.
  `/var`      Menyimpan data yang sering berubah, termasuk log.
  `/tmp`      Menyimpan file sementara.
  `/usr`      Berisi berbagai program dan resource sistem.
  `/boot`     Berisi file yang diperlukan untuk proses boot.
  `/dev`      Menyediakan representasi perangkat.

### Contoh perintah Linux

Melihat isi direktori:

``` bash
ls -lah
```

Melihat penggunaan disk:

``` bash
df -h
```

Melihat ukuran direktori:

``` bash
du -sh /var/log
```

**Relevansi DevOps:** filesystem digunakan untuk mengelola konfigurasi
aplikasi, log files, Docker volumes, database storage, dan Persistent
Volumes pada Kubernetes.

## 7. Device Drivers --- The Translator

**Device Drivers** adalah software yang memungkinkan sistem operasi
berkomunikasi dan mengendalikan perangkat hardware.

Contoh perangkat yang menggunakan driver:

-   Keyboard dan mouse.
-   Network Interface Card.
-   Storage controller.
-   GPU.
-   USB devices.

### Bagaimana Device Driver Bekerja?

Contohnya ketika pengguna menekan tombol keyboard:

1.  Keyboard menerima input dari pengguna.
2.  Hardware mengirimkan sinyal kepada sistem.
3.  Interrupt memberi tahu CPU bahwa terdapat kejadian yang perlu
    ditangani.
4.  Kernel menangani interrupt tersebut.
5.  Driver membantu menerjemahkan komunikasi perangkat.
6.  Sistem operasi memproses input yang diterima.

### Apa itu Interrupt?

**Interrupt** adalah sinyal yang digunakan hardware atau software untuk
memberi tahu CPU bahwa suatu kejadian membutuhkan perhatian.

Contoh: - Keyboard menerima input. - Network card menerima paket. -
Perangkat hardware mengirimkan notifikasi tertentu.

**Relevansi DevOps:** device drivers penting dalam pengelolaan server,
network interface, storage devices, dan hardware infrastructure.

## 8. Authentication & Security --- The Guard

**Authentication & Security** bertanggung jawab memverifikasi identitas
pengguna dan mengatur hak akses terhadap sistem.

Tanggung jawab:

-   Memverifikasi identitas pengguna.
-   Mengelola user accounts.
-   Mengatur permissions.
-   Mengontrol privileges.
-   Melindungi akses terhadap resource sistem.

### Authentication vs Authorization

  -----------------------------------------------------------------------
  Konsep                  Pengertian              Contoh
  ----------------------- ----------------------- -----------------------
  **Authentication**      Memastikan siapa        Login menggunakan
                          pengguna tersebut.      username dan password.

  **Authorization**       Menentukan apa yang     User boleh membaca file
                          boleh dilakukan         tetapi tidak boleh
                          pengguna.               mengubahnya.
  -----------------------------------------------------------------------

### Contoh perintah Linux

Melihat pengguna yang sedang login:

``` bash
who
```

Melihat identitas pengguna:

``` bash
id
```

Melihat permission file:

``` bash
ls -l
```

Mengubah permission:

``` bash
chmod 755 script.sh
```

Mengubah kepemilikan file:

``` bash
chown user:user file.txt
```

**Relevansi DevOps:** security penting dalam SSH access, Linux user
management, file permissions, server hardening, secrets management, dan
least privilege access.

## 9. Boot and Startup Sequence

Boot process merupakan tahapan yang terjadi ketika komputer dinyalakan
hingga sistem operasi siap digunakan.

### Tahapan Boot Process

1.  **Power-on and Hardware Checks**\
    Firmware BIOS atau UEFI menjalankan POST (*Power-On Self Test*)
    untuk memeriksa CPU, RAM, dan perangkat yang terhubung.

2.  **Bootloader and Kernel Load**\
    Setelah POST, kontrol berpindah ke bootloader. Bootloader menemukan
    dan memuat kernel ke RAM.

    -   Legacy BIOS: proses boot menggunakan MBR.
    -   UEFI: menggunakan EFI System Partition.

3.  **Kernel Takes Charge**\
    Kernel mulai mengambil kendali, menginisialisasi hardware
    abstraction, memasang filesystem penting, dan memulai layanan inti.

4.  **Authentication and User Session**\
    Sistem autentikasi memverifikasi kredensial pengguna dan membuat
    user session dengan permission yang sesuai.

5.  **Device Drivers and Interrupts**\
    Driver menghubungkan sistem operasi dengan hardware. Interrupt
    memungkinkan kernel merespons kejadian seperti input keyboard dan
    paket jaringan.

6.  **Process Management**\
    Process Manager dan scheduler mengatur proses dan thread serta
    membagikan waktu CPU.

7.  **Memory Management**\
    Memory Manager mengatur alokasi memori, virtual memory, paging, dan
    swap.

8.  **File System**\
    File System mengatur penyimpanan data, nama file, timestamps,
    permissions, dan metadata direktori.

### Ringkasan Boot Process

``` text
POWER ON
    |
    v
BIOS / UEFI
    |
    v
POST
    |
    v
BOOTLOADER
    |
    v
KERNEL LOADED INTO RAM
    |
    v
KERNEL INITIALIZATION
    |
    v
SYSTEM SERVICES
    |
    v
AUTHENTICATION
    |
    v
USER SESSION
    |
    v
SYSTEM READY
```

**Catatan:** delapan bagian di atas merupakan tahapan dan tanggung jawab
yang dijelaskan dalam materi. Dalam implementasi OS sebenarnya, beberapa
subsystem mulai bekerja secara bersamaan dan tidak selalu berjalan
sebagai urutan linear yang kaku.

## 10. Hubungan Antar-Subsystem Operating System

Setiap komponen OS tidak bekerja sendiri. Ketika pengguna membuka
browser, beberapa komponen sistem operasi bekerja sama.

  Aktivitas                             Komponen yang Terlibat
  ------------------------------------- ---------------------------
  Memverifikasi pengguna                Authentication & Security
  Menjalankan browser                   Process Manager
  Mengalokasikan RAM                    Memory Manager
  Menggunakan keyboard dan mouse        Device Drivers
  Mengakses file                        File System
  Mengatur komunikasi dengan hardware   Kernel

Dengan demikian, Operating System merupakan kumpulan subsystem yang
saling berkoordinasi untuk menjalankan sistem komputer.

## 11. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan pengaitan konsep lesson dengan praktik kerja, bukan
kutipan langsung dari KodeKloud.

  -----------------------------------------------------------------------
  Komponen OS                         Penerapan DevOps / Cloud / SRE
  ----------------------------------- -----------------------------------
  Kernel                              Memahami Linux kernel dan container
                                      runtime.

  Process Manager                     Troubleshooting aplikasi dan
                                      service.

  Memory Manager                      Analisis RAM, memory leak, dan
                                      OOMKilled.

  File System                         Mengelola konfigurasi, logs, dan
                                      persistent storage.

  Device Drivers                      Mengelola network interface dan
                                      storage hardware.

  Authentication & Security           User management, SSH, permissions,
                                      dan akses server.

  Boot Process                        Menganalisis kegagalan startup
                                      server dan service.
  -----------------------------------------------------------------------

### Contoh Skenario Industri

**Skenario 1 --- Aplikasi tidak berjalan**

Sebagai DevOps Engineer, periksa proses dan status service:

``` bash
ps aux
systemctl status nginx
```

**Skenario 2 --- Server kehabisan RAM**

Periksa penggunaan memori:

``` bash
free -h
top
```

**Skenario 3 --- Disk server penuh**

Periksa kapasitas penyimpanan:

``` bash
df -h
du -sh /var/log/*
```

**Skenario 4 --- Pengguna tidak dapat mengakses file**

Periksa permission dan identitas pengguna:

``` bash
ls -l file.txt
id
```

## 12. Poin yang Wajib Diingat

1.  Operating System terdiri dari berbagai subsystem yang bekerja sama.
2.  Kernel merupakan inti sistem operasi dan mengoordinasikan resource
    hardware.
3.  Process Manager mengelola proses dan membagikan waktu CPU.
4.  Memory Manager mengelola RAM, virtual memory, paging, dan swap.
5.  File System mengatur penyimpanan, file, direktori, dan metadata.
6.  Device Drivers memungkinkan OS berkomunikasi dengan hardware.
7.  Interrupt membantu CPU merespons kejadian dari hardware atau
    software.
8.  Authentication memverifikasi identitas pengguna, sedangkan
    Authorization mengatur hak akses.
9.  Boot process dimulai dari firmware, POST, bootloader, hingga kernel
    dan user session.
10. OS bukan satu program besar, melainkan kumpulan komponen yang saling
    bekerja sama.

## 13. Knowledge Check

Coba jawab pertanyaan berikut tanpa melihat kembali penjelasan di atas.

1.  Apa fungsi utama Kernel dalam sistem operasi?
2.  Apa perbedaan Kernel dan Process Manager?
3.  Mengapa sistem operasi membutuhkan Memory Manager?
4.  Apa yang dimaksud dengan Virtual Memory dan Swap?
5.  Apa fungsi File System dalam Linux?
6.  Apa peran Device Drivers?
7.  Apa yang dimaksud dengan Interrupt?
8.  Apa perbedaan Authentication dan Authorization?
9.  Apa fungsi POST dalam proses booting?
10. Apa perbedaan BIOS/UEFI dan Bootloader?
11. Komponen OS apa yang bertanggung jawab mengelola aplikasi yang
    berjalan?
12. Jika server mengalami kehabisan RAM, subsystem apa yang perlu
    diperiksa?
13. Jika aplikasi gagal berjalan karena permission file, bagian OS apa
    yang perlu diperiksa?

## 14. Referensi

-   KodeKloud --- Operating Systems and Applications: *Functions of
    Operating Systems*.
-   [The Linux Kernel Archives](https://www.kernel.org/)
-   [UEFI Forum](https://uefi.org/)
-   [IBM Developer --- Operating System
    Basics](https://developer.ibm.com/articles/os-basics/)
-   [LWN --- Kernel Documentation](https://lwn.net/Kernel/Index/)

------------------------------------------------------------------------

**Selesai --- Functions of Operating Systems.**
