# Lesson 10 — Motherboard

## Fokus Pembelajaran
Memahami motherboard sebagai papan utama yang menghubungkan dan mengoordinasikan komponen komputer, termasuk daya, pendinginan, antarmuka, controller, proses boot, dan system bus.

## 1. Pengertian Motherboard

Motherboard adalah papan sirkuit utama komputer yang menjadi tempat komponen-komponen terhubung dan berkomunikasi. Motherboard membantu mengoordinasikan hubungan antara CPU, RAM, storage, GPU, perangkat input/output, serta sumber daya listrik.

Motherboard bukan sekadar tempat memasang komponen. Jalur sirkuit, konektor, slot, dan controller pada motherboard memungkinkan komponen bertukar data dan menerima daya sesuai kebutuhannya.

## 2. Pemasangan RAM pada Motherboard

RAM dipasang pada slot DIMM yang tersedia di motherboard. Saat memasang RAM, perhatikan hal berikut:

1. Cocokkan notch atau celah pada RAM dengan tonjolan pada slot.
2. Pastikan posisi RAM sudah sejajar dengan slot.
3. Tekan secara merata sampai retention clips atau pengunci di sisi slot terkunci.
4. Jangan memaksa RAM jika posisinya tidak sesuai.

Notch dibuat agar modul RAM hanya dapat dipasang dengan orientasi yang benar. Memaksa RAM dalam posisi yang salah dapat merusak modul atau slot.

## 3. Power pada Motherboard

Motherboard menerima dan mendistribusikan daya ke berbagai komponen melalui konektor dan rangkaian pengatur daya.

### 3.1 Sumber daya dan konektor
- Pada laptop, baterai terhubung ke motherboard melalui konektor baterai.
- Daya dari adaptor masuk melalui DC power input.
- Konektor daya motherboard menyalurkan daya ke komponen yang membutuhkannya.

### 3.2 Voltage Regulator Module (VRM)
VRM mengatur tegangan agar sesuai dengan kebutuhan komponen seperti CPU, GPU, dan chipset. Rangkaian VRM terdiri dari komponen seperti:
- **MOSFETs** — membantu mengendalikan aliran daya.
- **Inductors** — membantu mengatur dan meratakan arus.
- **Capacitors** — membantu menstabilkan tegangan.

Tegangan yang stabil penting agar komponen dapat bekerja dengan benar.

### 3.3 Memori volatile dan non-volatile
- **RAM dan cache** bersifat volatile. Isinya hilang ketika daya terputus.
- **SSD, HDD, dan NVMe storage** bersifat non-volatile. Data tetap tersimpan meskipun komputer dimatikan.
- **CMOS/RTC battery** membantu mempertahankan real-time clock dan state minimum ketika komputer tidak mendapat daya utama.
- Pengaturan firmware umumnya disimpan pada flash memory non-volatile.

Sebelum memasang atau melepas komponen, putuskan sumber daya terlebih dahulu. Hal ini membantu mengurangi risiko short circuit dan kerusakan akibat electrostatic discharge (ESD).

## 4. Cooling pada Motherboard dan Komponen

Sistem pendinginan membantu menjaga temperatur komponen agar tetap berada dalam batas operasional.

### 4.1 Passive cooling
Pendinginan pasif membuang panas tanpa kipas atau pompa. Contohnya:
- Heat spreaders.
- Heat pipes.
- Thermal interface materials, seperti thermal paste dan thermal pads.

### 4.2 Active cooling
Pendinginan aktif menggunakan komponen yang menggerakkan udara atau cairan, seperti:
- Fans.
- Pumps.
- Liquid cooling pada sistem tertentu, termasuk sistem high-end.

Pendinginan yang buruk dapat menyebabkan **thermal throttling**. Dalam kondisi ini, CPU atau GPU menurunkan clock speed untuk mengurangi panas. Akibatnya, performa sistem dapat menurun.

## 5. Interfaces, Ports, Connectors, dan Expansion Slots

Motherboard menyediakan berbagai jalur koneksi untuk perangkat eksternal maupun internal.

| Jenis | Contoh | Fungsi |
|---|---|---|
| External ports | HDMI, USB, Ethernet, audio | Menghubungkan perangkat eksternal dan jaringan |
| Internal connectors | SATA, M.2 sockets, power headers | Menghubungkan storage dan komponen internal |
| Expansion slots | DIMM, PCIe, M.2 WLAN | Memasang atau menambahkan komponen |

Contoh penggunaan:
- HDMI menghubungkan komputer ke monitor atau display.
- USB menghubungkan perangkat seperti keyboard, mouse, dan media penyimpanan.
- Ethernet menyediakan koneksi jaringan kabel.
- SATA menghubungkan perangkat storage yang menggunakan antarmuka SATA.
- M.2 dapat digunakan untuk perangkat seperti NVMe SSD atau modul WLAN, bergantung pada dukungan slot.
- PCIe dapat digunakan untuk GPU atau adapter tertentu.

USB-C merupakan bentuk konektor yang dapat mendukung beberapa protokol. Kemampuan aktualnya bergantung pada implementasi port dan perangkat yang terhubung.

## 6. Controllers, Chipset, dan Buses

Controller membantu mengelola komunikasi antara CPU, memory, storage, dan perangkat I/O. Controller dapat berada pada chipset, embedded controller, atau chip I/O khusus.

Tugas controller dapat mencakup:
- **Device enumeration** — mendeteksi dan mengidentifikasi perangkat, terutama saat proses boot.
- **Protocol conversion** — menjembatani protokol yang berbeda, misalnya PCIe ke SATA.
- **Interrupt handling** — membantu perangkat memberi tahu CPU bahwa suatu kejadian membutuhkan perhatian.
- **DMA (Direct Memory Access)** — memungkinkan perangkat melakukan transfer data ke atau dari memory tanpa CPU harus menangani setiap langkah transfer.
- **Power-state management** — membantu mengatur kondisi daya perangkat.

Jalur sirkuit atau traces pada motherboard membentuk jalur komunikasi yang membawa sinyal antarbagian sistem.

## 7. Boot Sequence dan POST

Saat komputer dinyalakan, sistem menjalankan beberapa tahap sebelum operating system siap digunakan.

Urutan umum yang dijelaskan dalam materi:

1. **BIOS/UEFI** memulai inisialisasi CPU dan chipset.
2. Sistem menyiapkan RAM.
3. Sistem mendeteksi dan melakukan enumeration terhadap storage, GPU, serta perangkat I/O.
4. Firmware mencari bootloader.
5. **Bootloader** memuat operating system ke RAM.
6. Operating system memuat driver, services, dan user interface.

**POST (Power-On Self-Test)** adalah pemeriksaan awal saat komputer dinyalakan untuk memeriksa kondisi dasar perangkat keras sebelum proses boot berlanjut.

Jika proses boot gagal, tahap-tahap tersebut dapat membantu mempersempit area pemeriksaan, misalnya daya, RAM, perangkat yang terdeteksi, firmware, atau boot device.

## 8. System Buses

System bus adalah jalur komunikasi yang membawa informasi antara CPU, memory, dan perangkat lain. Materi membaginya menjadi tiga jenis utama.

| Jenis bus | Arah komunikasi | Informasi yang dibawa |
|---|---|---|
| Address Bus | Satu arah, CPU menuju memory/perangkat | Alamat lokasi yang akan diakses |
| Data Bus | Dua arah | Data yang dikirim atau diterima |
| Control Bus | Dua arah | Sinyal kendali seperti read/write, interrupt, dan clock/control |

### 8.1 Bus width dan word size
- **Bus width** adalah jumlah jalur paralel yang tersedia pada bus.
- **Word size** adalah ukuran unit data yang dapat diproses CPU, misalnya 32-bit atau 64-bit.

Analogi:
- Bus width dapat dibayangkan seperti jumlah lajur jalan.
- Word size dapat dibayangkan seperti ukuran muatan yang dibawa kendaraan.

Keduanya berkaitan dengan kemampuan sistem, tetapi bukan istilah yang sama.

### 8.2 Contoh alur data
Ketika CPU perlu mengambil data, address bus membawa alamat lokasi yang dituju. Control bus membawa sinyal operasi yang diperlukan, misalnya read. Data kemudian bergerak melalui data bus.

## 9. Penerapan dalam DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep motherboard dan hardware pada lingkungan infrastruktur.

### 9.1 Infrastruktur cloud tetap menggunakan hardware fisik
Virtual machine dan layanan cloud berjalan di atas server fisik pada data center. Server tersebut memiliki motherboard, CPU, RAM, storage, controller, jalur komunikasi, serta sistem pendinginan.

### 9.2 Stabilitas daya dan temperatur
Gangguan daya atau temperatur berlebih dapat memengaruhi kestabilan server. Thermal throttling dapat menurunkan performa CPU/GPU, sedangkan masalah daya dapat menyebabkan sistem tidak stabil atau gagal menyala.

### 9.3 Troubleshooting hardware dan boot
Pemahaman tentang POST, RAM, koneksi storage, firmware, dan boot sequence membantu saat menganalisis server yang gagal boot atau tidak mendeteksi perangkat.

### 9.4 Hubungan dengan pekerjaan SRE/Infrastructure
Dalam pekerjaan SRE dan infrastructure, pemahaman hardware membantu menghubungkan gejala pada level aplikasi atau operating system dengan kemungkinan masalah pada lapisan fisik. Contohnya, performa server yang menurun dapat berkaitan dengan temperatur dan thermal throttling, bukan hanya konfigurasi aplikasi.

## 10. Key Takeaways

- Motherboard menghubungkan dan mengoordinasikan komponen komputer.
- RAM harus dipasang sesuai notch dan tidak boleh dipaksa.
- VRM mengatur tegangan untuk komponen seperti CPU, GPU, dan chipset.
- RAM/cache bersifat volatile, sedangkan SSD/HDD/NVMe menyimpan data secara non-volatile.
- Sistem pendinginan yang buruk dapat memicu thermal throttling.
- Ports, connectors, dan expansion slots menyediakan koneksi untuk perangkat eksternal maupun internal.
- Controller mengelola deteksi perangkat, transfer data, interrupt, dan power state.
- BIOS/UEFI, POST, dan bootloader berperan dalam proses awal sebelum operating system berjalan.
- Address Bus membawa alamat, Data Bus membawa data, dan Control Bus membawa sinyal kendali.
- Infrastruktur cloud tetap bergantung pada server dan hardware fisik.

## 11. Knowledge Check

**1. Apa fungsi utama motherboard?**

A. Menyimpan seluruh file pengguna secara permanen  
B. Menghubungkan dan mengoordinasikan komponen komputer  
C. Menggantikan fungsi operating system  
D. Menampilkan gambar ke monitor saja

**2. Mengapa RAM tidak boleh dipaksa saat dipasang?**

A. Karena RAM tidak membutuhkan slot  
B. Karena notch harus sejajar dengan slot agar orientasinya benar  
C. Karena RAM hanya dapat dipasang saat komputer menyala  
D. Karena retention clips harus dilepas permanen

**3. Apa fungsi VRM?**

A. Mengatur tegangan untuk komponen  
B. Menyimpan operating system  
C. Menghubungkan komputer ke internet  
D. Mendinginkan seluruh casing secara langsung

**4. Apa yang terjadi pada isi RAM ketika daya terputus?**

A. Tetap tersimpan selamanya  
B. Dipindahkan otomatis ke SSD  
C. Hilang karena RAM bersifat volatile  
D. Disimpan di CMOS battery

**5. Apa yang dapat terjadi ketika CPU atau GPU terlalu panas?**

A. Thermal throttling  
B. Device enumeration  
C. POST  
D. DMA

**6. Apa fungsi POST?**

A. Menghapus data storage  
B. Melakukan pemeriksaan awal hardware saat komputer dinyalakan  
C. Menginstal aplikasi  
D. Mengatur alamat IP

**7. Bus mana yang membawa alamat lokasi yang akan diakses?**

A. Data Bus  
B. Control Bus  
C. Address Bus  
D. Expansion Bus

**8. Apa peran bootloader?**

A. Memuat operating system ke RAM  
B. Mengatur tegangan CPU  
C. Mengendalikan kipas motherboard  
D. Menghubungkan keyboard ke USB

### Answer Key

1. **B** — Motherboard menghubungkan dan mengoordinasikan komponen.
2. **B** — Notch memastikan RAM dipasang dengan orientasi yang benar.
3. **A** — VRM mengatur tegangan untuk komponen.
4. **C** — RAM bersifat volatile sehingga isinya hilang saat daya terputus.
5. **A** — Thermal throttling menurunkan clock speed untuk mengurangi panas.
6. **B** — POST memeriksa kondisi dasar hardware saat startup.
7. **C** — Address Bus membawa alamat lokasi yang akan diakses.
8. **A** — Bootloader memuat operating system ke RAM.
