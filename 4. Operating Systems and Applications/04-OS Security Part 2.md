# Lesson 04 --- OS Security Part 2

## 1. Tujuan Pembelajaran

Setelah mempelajari materi ini, kita diharapkan mampu:

-   Menjelaskan perbedaan fungsi firewall dan antivirus.
-   Memahami konsep system hardening dan alasan mengurangi attack
    surface.
-   Mengidentifikasi langkah-langkah dasar untuk mengamankan sistem
    operasi.
-   Menjelaskan empat tanggung jawab keamanan utama sistem operasi.
-   Menghubungkan perlindungan sistem operasi dengan prinsip
    Confidentiality, Integrity, dan Availability (CIA Triad).

## 2. Firewall dan Antivirus

Keamanan sistem tidak hanya dilakukan dengan memperbaiki masalah setelah
terjadi. Perlindungan juga perlu mencegah ancaman masuk sejak awal.
Firewall dan antivirus merupakan dua lapisan pertahanan yang memiliki
fungsi berbeda dan saling melengkapi.

### 2.1 Firewall

Firewall berfungsi sebagai pertahanan dari sisi jaringan. Firewall
memeriksa dan memfilter lalu lintas jaringan yang masuk maupun keluar
berdasarkan:

-   IP address
-   Port
-   Protocol
-   Dalam beberapa kasus, aplikasi yang menggunakan koneksi

Firewall dapat mengizinkan, menolak, atau mencatat koneksi sebelum
koneksi tersebut mencapai layanan pada sistem.

**Tujuan utama:** mengendalikan akses jaringan dan mengurangi paparan
sistem terhadap jaringan eksternal.

### 2.2 Antivirus

Antivirus berfungsi mendeteksi dan merespons ancaman yang terdapat di
dalam sistem. Antivirus memantau:

-   File
-   Aplikasi yang terpasang
-   Proses yang sedang berjalan

Metode deteksi yang disebutkan dalam materi meliputi:

-   **Signature matching:** mencocokkan file atau aktivitas dengan pola
    malware yang telah dikenal.
-   **Heuristics:** mencari pola atau karakteristik yang mencurigakan.
-   **Runtime behavior monitoring:** mengamati perilaku yang tidak biasa
    ketika program berjalan.

Jika ancaman terdeteksi, antivirus dapat memblokir atau mengarantina
ancaman tersebut untuk mencegah kerusakan dan membantu proses pemulihan.

### 2.3 Perbedaan Firewall dan Antivirus

  -----------------------------------------------------------------------
  Aspek                   Firewall                Antivirus
  ----------------------- ----------------------- -----------------------
  Fokus perlindungan      Lalu lintas jaringan    File, aplikasi, dan
                                                  proses

  Peran                   Pertahanan dari sisi    Pemantauan dan deteksi
                          luar jaringan           di dalam sistem

  Aktivitas               Mengizinkan, menolak,   Mendeteksi, memblokir,
                          atau mencatat koneksi   atau mengarantina
                                                  ancaman

  Contoh dasar            Memfilter koneksi       Memindai file dan
                          berdasarkan IP, port,   perilaku aplikasi
                          dan protokol            
  -----------------------------------------------------------------------

Analogi dalam materi:

-   **Firewall** seperti pagar dan gerbang rumah yang mengatur siapa
    atau apa yang boleh masuk.
-   **Antivirus** seperti kamera dan sensor gerak di dalam rumah yang
    mendeteksi aktivitas mencurigakan setelah seseorang melewati pagar.

Keduanya merupakan lapisan keamanan yang saling melengkapi.

### 2.4 Perlindungan Bawaan Sistem Operasi

Sistem operasi modern umumnya telah menyediakan sejumlah perlindungan,
seperti:

-   Packet filtering.
-   Pemeriksaan signed driver.
-   Pemindaian otomatis terhadap file yang diunduh.

Pada macOS, tersedia firewall tingkat aplikasi serta opsi seperti *Block
all incoming connections* dan *Stealth mode*. Materi juga menjelaskan
bahwa firewall macOS mungkin tidak aktif secara default.

Pada perangkat mobile, perlindungan lebih banyak mengandalkan:

-   Sandboxing aplikasi.
-   Kontrol aplikasi melalui toko resmi.
-   Pemindaian otomatis terhadap unduhan.

Karena itu, perangkat mobile biasanya tidak menampilkan pengaturan
firewall terpisah atau aplikasi antivirus tradisional seperti pada
desktop.

## 3. System Hardening

### 3.1 Pengertian System Hardening

System hardening adalah proses mengurangi risiko keamanan dengan
menonaktifkan fitur, layanan, akun, atau akses yang tidak diperlukan.

Prinsip utamanya adalah **semakin sedikit titik akses yang tersedia,
semakin kecil peluang penyerang untuk masuk**.

System hardening bukan berarti menghilangkan semua fitur. Tujuannya
adalah mempertahankan fitur yang dibutuhkan dan mengurangi komponen yang
tidak diperlukan.

### 3.2 Langkah-Langkah System Hardening

  -----------------------------------------------------------------------
  Kontrol                 Tujuan                  Contoh
  ----------------------- ----------------------- -----------------------
  Menonaktifkan layanan   Mengurangi titik masuk  Menonaktifkan remote
  yang tidak diperlukan   dan area yang harus     login, file sharing,
                          diperbarui              atau print service yang
                                                  tidak digunakan

  Menutup port yang tidak Mencegah akses jarak    Menutup port melalui
  digunakan dan memeriksa jauh ke layanan yang    firewall dan memeriksa
  listener                tidak dibutuhkan        listener menggunakan
                                                  `netstat` atau `ss`

  Menghapus atau          Mencegah akses tanpa    Menonaktifkan guest
  menonaktifkan akun      autentikasi atau dengan account dan akun admin
  guest/default           autentikasi lemah       default yang tidak
                                                  diperlukan

  Menerapkan prinsip      Membatasi dampak jika   Memberikan izin hanya
  least privilege         akun berhasil diambil   sesuai kebutuhan
                          alih                    pengguna dan layanan

  Menggunakan autentikasi Melindungi akun dari    Mengaktifkan
  kuat dan 2FA            pencurian kredensial    autentikasi dua faktor
                                                  untuk akun dan akses
                                                  administrator

  Account lockout dan     Mencegah percobaan      Mengunci akun sementara
  rate limiting           login brute-force       setelah beberapa kali
                                                  login gagal

  Logging dan monitoring  Mendukung deteksi serta Menyimpan audit log,
                          respons insiden         menggunakan centralized
                                                  logging, dan
                                                  mengaktifkan alert
  -----------------------------------------------------------------------

### 3.3 Mengapa Mengurangi Fitur Dapat Meningkatkan Keamanan?

Setiap fitur atau layanan yang aktif dapat menjadi jalur potensial bagi
penyerang. Komponen yang tidak digunakan juga berisiko terlewat ketika
proses patching dan audit dilakukan.

Contoh dari materi: jika sistem menjalankan 20 layanan, tetapi hanya 5
yang dibutuhkan, 15 layanan lainnya menjadi komponen tambahan yang
berpotensi tidak terpantau atau tidak diperbarui.

Dengan menjalankan hanya layanan yang diperlukan:

-   Jumlah target serangan berkurang.
-   Sistem lebih sederhana untuk diperbarui.
-   Pemantauan dan audit menjadi lebih mudah.
-   Risiko dari layanan yang tidak diperlukan dapat dikurangi.

### 3.4 Contoh Penerapan

Materi memberikan beberapa contoh penerapan hardening:

1.  Menonaktifkan akun guest jika tidak diperlukan.
2.  Mengaktifkan autentikasi dua faktor sebagai lapisan verifikasi
    tambahan.
3.  Membatasi percobaan login yang gagal agar percobaan menebak kata
    sandi tidak dapat dilakukan tanpa batas.

## 4. Empat Tanggung Jawab Keamanan Sistem Operasi

Sistem operasi menjalankan empat tanggung jawab utama untuk menjaga
keamanan sistem.

  -----------------------------------------------------------------------
  Tanggung jawab          Penjelasan              Contoh
  ----------------------- ----------------------- -----------------------
  Manage access           Mengelola akun, izin,   User/group permissions,
                          dan penerapan least     ACLs, role-based access
                          privilege               

  Fix vulnerabilities     Memperbaiki kerentanan  Automatic updates,
                          pada komponen sistem    signed packages, patch
                          operasi                 management

  Block threats           Menghalangi ancaman     Firewalls, IDS/IPS,
                          dari sisi jaringan      antivirus, application
                          maupun di dalam sistem  whitelisting

  Reduce risk             Mengurangi risiko       Menonaktifkan layanan,
                          melalui hardening dan   configuration
                          konfigurasi yang aman   baselines, logging
  -----------------------------------------------------------------------

Keempat tanggung jawab tersebut bekerja bersama. Pengelolaan akses
membatasi siapa yang dapat menggunakan sumber daya, patching memperbaiki
kerentanan, mekanisme pertahanan memblokir ancaman, dan hardening
mengurangi risiko dari konfigurasi yang tidak diperlukan.

## 5. Hubungan dengan CIA Triad

Lapisan keamanan sistem operasi mendukung tiga prinsip utama keamanan
informasi yang dikenal sebagai CIA Triad.

  -----------------------------------------------------------------------
  Prinsip                 Makna                   Fokus perlindungan
  ----------------------- ----------------------- -----------------------
  Confidentiality         Kerahasiaan             Memastikan hanya pihak
                                                  yang berwenang dapat
                                                  melihat data

  Integrity               Integritas              Memastikan data tidak
                                                  diubah atau dirusak
                                                  tanpa izin

  Availability            Ketersediaan            Memastikan sistem dan
                                                  layanan tetap dapat
                                                  digunakan
  -----------------------------------------------------------------------

Contoh hubungan dengan materi:

-   **Manage access** membantu menjaga confidentiality dengan membatasi
    akses berdasarkan akun dan izin.
-   **Fix vulnerabilities** dan **block threats** membantu menjaga
    integrity dari perubahan atau aktivitas berbahaya.
-   **Reduce risk**, patching, serta pemblokiran ancaman membantu
    menjaga availability agar layanan tetap berjalan.

Contoh tersebut merupakan pengaitan konsep dari tanggung jawab keamanan
OS dengan CIA Triad yang dijelaskan dalam materi.

## 6. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep materi ke lingkungan
kerja DevOps, Cloud, dan SRE.

  -----------------------------------------------------------------------
  Konsep materi                       Penerapan praktis
  ----------------------------------- -----------------------------------
  Firewall                            Mengatur akses jaringan ke server,
                                      VM, dan layanan cloud hanya pada
                                      port serta sumber yang diperlukan

  Antivirus dan deteksi ancaman       Menggunakan perlindungan endpoint
                                      atau mekanisme pemantauan keamanan
                                      pada host dan workload yang sesuai

  Menonaktifkan layanan yang tidak    Mengurangi service yang aktif pada
  diperlukan                          server, VM, dan image container

  Menutup port yang tidak digunakan   Memeriksa port yang listening dan
                                      membatasi akses melalui firewall
                                      atau aturan jaringan

  Least privilege                     Memberikan hak akses minimum pada
                                      user, service account, dan workload

  2FA dan autentikasi kuat            Melindungi akses administrator,
                                      akun cloud, dan platform
                                      operasional

  Account lockout dan rate limiting   Membatasi percobaan autentikasi
                                      berulang

  Logging dan monitoring              Mengirim log ke sistem terpusat
                                      serta membuat alert untuk aktivitas
                                      yang mencurigakan

  Patch management                    Menjaga sistem operasi dan komponen
                                      yang digunakan tetap mendapatkan
                                      pembaruan keamanan
  -----------------------------------------------------------------------

Dalam praktik DevOps dan SRE, hardening perlu menjadi bagian dari
konfigurasi awal dan pemeliharaan sistem, bukan hanya dilakukan setelah
insiden terjadi.

## 7. Poin yang Wajib Diingat

1.  Firewall memfilter lalu lintas jaringan yang masuk dan keluar.
2.  Antivirus memantau file, aplikasi, dan proses untuk mendeteksi
    ancaman.
3.  Firewall dan antivirus memiliki fungsi berbeda, tetapi saling
    melengkapi.
4.  System hardening mengurangi attack surface dengan menonaktifkan
    akses dan komponen yang tidak diperlukan.
5.  Least privilege berarti memberikan izin minimum sesuai kebutuhan.
6.  2FA menambahkan lapisan verifikasi untuk melindungi akun.
7.  Logging dan monitoring membantu mendeteksi serta menangani insiden.
8.  Sistem operasi memiliki empat tanggung jawab keamanan: manage
    access, fix vulnerabilities, block threats, dan reduce risk.
9.  Semua lapisan keamanan tersebut mendukung Confidentiality,
    Integrity, dan Availability.

## 8. Knowledge Check

Jawablah pertanyaan berikut untuk menguji pemahaman.

1.  Apa fungsi utama firewall?
2.  Apa perbedaan peran firewall dan antivirus?
3.  Sebutkan tiga hal yang dipantau oleh antivirus.
4.  Apa yang dimaksud dengan system hardening?
5.  Mengapa menonaktifkan layanan yang tidak diperlukan dapat
    meningkatkan keamanan?
6.  Apa tujuan prinsip least privilege?
7.  Mengapa account lockout atau rate limiting digunakan?
8.  Sebutkan empat tanggung jawab keamanan utama sistem operasi.
9.  Apa kepanjangan CIA dan apa makna setiap prinsipnya?
10. Mengapa logging dan monitoring penting dalam keamanan sistem?

## 9. Kunci Jawaban

1.  Memfilter dan memantau lalu lintas jaringan yang masuk maupun
    keluar, serta mengizinkan, menolak, atau mencatat koneksi.
2.  Firewall berfokus pada lalu lintas jaringan, sedangkan antivirus
    memantau file, aplikasi, dan proses untuk mendeteksi ancaman.
3.  File, aplikasi yang terpasang, dan proses yang sedang berjalan.
4.  Proses mengurangi risiko keamanan dengan menonaktifkan fitur,
    layanan, akun, atau akses yang tidak diperlukan.
5.  Karena setiap layanan dapat menjadi jalur potensial bagi penyerang.
    Mengurangi layanan aktif memperkecil attack surface dan beban
    pemeliharaan.
6.  Membatasi izin pengguna dan layanan hanya pada hal yang benar-benar
    dibutuhkan.
7.  Untuk membatasi percobaan login berulang dan membantu mencegah
    brute-force.
8.  Manage access, fix vulnerabilities, block threats, dan reduce risk.
9.  Confidentiality (kerahasiaan), Integrity (integritas), dan
    Availability (ketersediaan).
10. Karena log dan monitoring membantu mendeteksi aktivitas mencurigakan
    serta mendukung investigasi dan respons insiden.

## 10. Referensi

Referensi yang dicantumkan pada dokumentasi KodeKloud:

-   [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
    --- kerangka kerja dan praktik keamanan siber.
-   [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/) ---
    panduan hardening berdasarkan platform.
-   [Apple macOS Security
    Overview](https://support.apple.com/guide/security/welcome/web) ---
    gambaran fitur keamanan macOS.
-   [OWASP](https://owasp.org/) --- prinsip umum keamanan aplikasi.

Materi utama: KodeKloud --- *Operating Systems and Applications*,
Lesson: **OS Security Part 2**.

------------------------------------------------------------------------

**Selesai --- Lesson 04: OS Security Part 2.**
