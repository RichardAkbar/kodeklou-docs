# Lesson 08 — Types of Storage

**Course:** Computer Architecture — KodeKloud  
**Topik:** Jenis-jenis storage, karakteristik, trade-off, dan pemilihan media penyimpanan.

## 1. Learning Objectives

Setelah mempelajari lesson ini, kita diharapkan mampu:
- Menjelaskan perbedaan memory dan storage.
- Mengidentifikasi Magnetic, Optical, Solid-State/Flash, dan Cloud Storage.
- Memahami satuan kapasitas data dan perbedaan decimal dengan binary prefixes.
- Membandingkan storage berdasarkan speed, cost per GB, capacity, dan durability.
- Menentukan storage yang sesuai dengan kebutuhan.

## 2. Memory vs. Storage

**Memory (primary memory)** adalah penyimpanan cepat dan sementara yang digunakan CPU secara langsung, seperti registers, CPU caches, dan RAM. Memory umumnya bersifat *volatile*: isinya hilang ketika daya dimatikan.

**Storage (secondary storage)** digunakan untuk menyimpan data jangka panjang, seperti file, operating system, aplikasi, dan backup. Storage berfokus pada kapasitas dan persistensi, bukan kecepatan setara RAM.

| Aspek | Memory | Storage |
|---|---|---|
| Tujuan | Data yang sedang diproses | Data jangka panjang |
| Kecepatan | Sangat cepat | Relatif lebih lambat |
| Kapasitas | Umumnya lebih kecil | Umumnya lebih besar |
| Sifat | Umumnya volatile | Non-volatile |
| Contoh | Registers, cache, RAM | SSD, HDD, optical media, cloud |

**Pengecualian:** ROM dan firmware storage non-volatile seperti EEPROM atau SPI flash tetap menyimpan data tanpa daya, tetapi fungsi dan performanya tidak sama dengan RAM.

## 3. Core Storage Families

Materi membahas tiga keluarga media fisik dan satu model layanan cloud.

### 3.1 Magnetic Storage

Contoh: Hard Disk Drive (HDD), floppy disk, dan magnetic tape.

Pada HDD, data disimpan secara magnetik pada platter yang berputar. Read/write head bergerak menuju lokasi data untuk membaca atau menulis.

**Kelebihan:**
- Kapasitas besar.
- Biaya per gigabyte relatif rendah.
- Cocok untuk bulk storage, arsip, dan backup.

**Kekurangan:**
- Memiliki komponen mekanis yang dapat aus atau rusak.
- Seek latency lebih tinggi daripada SSD.
- Lebih rentan terhadap guncangan fisik dibandingkan media tanpa komponen bergerak.

Magnetic tape juga termasuk magnetic storage, tetapi aksesnya cenderung sequential, sehingga lazim untuk arsip dan backup, bukan akses acak yang sering.

### 3.2 Optical Storage

Contoh: CD, DVD, dan Blu-ray.

Optical storage menggunakan laser untuk membaca pola fisik pada disc (sering dijelaskan sebagai pits dan lands).

**Kelebihan:**
- Media dapat diproduksi dengan biaya relatif rendah.
- Dapat memiliki masa simpan panjang jika dirawat dan disimpan dengan benar.

**Kekurangan:**
- Random access relatif lambat.
- Kapasitas lebih rendah dibandingkan media modern.
- Rentan terhadap goresan, panas, dan debu.

Penggunaan: distribusi media dan offline backup/arsip tertentu.

### 3.3 Solid-State / Flash Storage

Contoh: SSD, USB flash drive, dan SD/memory card.

Solid-state storage menggunakan komponen elektronik dan Flash Memory untuk menyimpan data, tanpa moving mechanical parts. SSD umumnya jauh lebih cepat dalam mengakses data dibanding HDD dan optical media.

**Kelebihan:**
- Akses data cepat.
- Tidak memiliki bagian mekanis yang bergerak.
- Lebih tahan terhadap guncangan fisik.
- Cocok untuk operating system, aplikasi, dan workload yang sensitif terhadap performa.

**Kekurangan:**
- Biaya per GB umumnya lebih tinggi daripada HDD.
- Sel flash memiliki jumlah write/erase cycles yang terbatas.

Dua istilah terkait endurance:
- **Wear leveling:** mendistribusikan operasi penulisan ke sel flash agar pemakaian lebih merata.
- **Over-provisioning:** menyediakan kapasitas flash tambahan untuk membantu pengelolaan internal dan ketahanan SSD.

Untuk workload dengan aktivitas penulisan tinggi, misalnya database logs, pertimbangkan SSD dengan endurance yang sesuai dan konfigurasi yang menghindari penulisan tidak perlu.

### 3.4 Cloud Storage

Cloud storage menyediakan penyimpanan pada infrastruktur datacenter pihak ketiga yang diakses melalui jaringan. Di balik layanan cloud, penyedia tetap menggunakan media fisik seperti HDD dan SSD.

Contoh layanan:
- AWS S3
- Google Drive
- Microsoft OneDrive

**Kelebihan:**
- Kapasitas dapat ditingkatkan sesuai kebutuhan.
- Tidak perlu membeli dan mengelola perangkat storage fisik sendiri.
- Mendukung akses jarak jauh.
- Dapat menyediakan replication, versioning, dan geographic redundancy untuk meningkatkan durability.

**Kekurangan:**
- Bergantung pada koneksi jaringan.
- Kecepatan dipengaruhi bandwidth dan latency.
- Dapat menimbulkan biaya berulang sesuai kapasitas dan penggunaan.

Penggunaan: backup, kolaborasi, remote access, dan penyimpanan aplikasi yang membutuhkan kapasitas scalable. Cloud storage tidak selalu ideal untuk kebutuhan local I/O dengan latency sangat rendah.

## 4. Data Sizes and Binary Prefixes

Komputer menyimpan informasi dalam bit dan byte.

| Unit | Nilai |
|---|---:|
| 1 bit | 0 atau 1 |
| 1 nibble | 4 bits |
| 1 byte | 8 bits |
| 1 KiB | 1.024 bytes |
| 1 MiB | 1.024 KiB |
| 1 GiB | 1.024 MiB |
| 1 TiB | 1.024 GiB |

Contoh satu byte dalam bentuk biner: `01101000`.

Perbedaan prefix:
- **Decimal/SI:** kilo, mega, giga secara formal menggunakan kelipatan 1.000.
- **Binary:** kibi, mebi, gibi menggunakan kelipatan 1.024.

Produsen drive biasanya mengiklankan kapasitas menggunakan satuan decimal, sedangkan sebagian operating system melaporkan ukuran berbasis binary tetapi tetap menampilkan label GB. Karena itu, kapasitas yang terlihat pada OS dapat berbeda dari angka pada kemasan drive.

## 5. Storage Trade-offs

Pemilihan storage melibatkan beberapa pertimbangan:

- **Speed:** seberapa cepat data dapat dibaca atau ditulis.
- **Cost per GB:** biaya untuk setiap gigabyte kapasitas.
- **Capacity:** jumlah data yang dapat disimpan.
- **Durability:** ketahanan media dan kemampuan mempertahankan data.

| Jenis | Mekanisme | Kelebihan | Kekurangan | Penggunaan umum |
|---|---|---|---|---|
| Optical | Laser membaca pola pada disc | Media relatif murah; dapat tahan lama jika dirawat | Random access lambat; kapasitas terbatas; rentan goresan | Distribusi media, offline backup |
| Magnetic (HDD/tape) | Platter/tape magnetik dan head | Kapasitas besar; biaya per GB rendah | Komponen mekanis; seek latency lebih tinggi pada HDD | Bulk storage, arsip, backup |
| Solid-State/Flash | Data disimpan secara elektronik | Akses cepat; tahan guncangan | Biaya per GB lebih tinggi; write/erase cycles terbatas | OS, aplikasi, workload performa |
| Cloud | Media fisik remote diakses melalui jaringan | Scalable; dapat memiliki replication; tanpa pengelolaan hardware lokal | Bergantung jaringan; biaya berulang | Backup, kolaborasi, aplikasi scalable |

Secara umum, semakin turun dalam hierarchy storage, kapasitas dan efisiensi biaya per GB cenderung meningkat, sedangkan kecepatan akses cenderung menurun. Ini adalah kecenderungan umum, bukan aturan mutlak untuk setiap produk atau layanan.

## 6. Storage dalam Memory Hierarchy

Urutan dari komponen yang paling dekat dengan CPU ke media penyimpanan yang lebih jauh:

1. **Registers dan CPU Cache** — paling cepat, kapasitas sangat kecil, untuk komputasi segera.
2. **RAM** — menyimpan working set aktif dan bersifat volatile.
3. **SSD** — non-volatile, lebih cepat daripada spinning disk, untuk OS dan aplikasi.
4. **HDD** — non-volatile, kapasitas besar dan biaya per GB lebih rendah.
5. **Optical Media** — non-volatile dan relatif lambat, digunakan untuk distribusi atau arsip tertentu.

Cloud storage juga merupakan storage non-volatile, tetapi diakses melalui jaringan sehingga latency-nya dipengaruhi koneksi dan layanan yang digunakan.

## 7. Memilih Storage

| Kebutuhan | Pilihan yang disarankan dalam materi |
|---|---|
| Workload yang sensitif terhadap performa | NVMe / SSD |
| Kapasitas besar dengan biaya per GB rendah | HDD atau cloud object storage |
| Retensi offline jangka panjang | Optical media atau magnetic tape, dengan penyimpanan yang tepat |
| Transfer data portabel | USB flash drive atau SD card |
| Penyimpanan scalable dan akses global | Cloud storage |

## 8. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis dari konsep dalam materi.

### DevOps Engineer
- Menyimpan build artifacts dan file pipeline.
- Menentukan lokasi penyimpanan backup.
- Memahami kebutuhan storage untuk container images dan data aplikasi.

### Cloud Engineer
- Memilih layanan cloud storage sesuai kebutuhan kapasitas dan akses.
- Memperhitungkan biaya penyimpanan dan biaya penggunaan layanan.
- Memahami replication, versioning, dan ketergantungan pada jaringan.

### Site Reliability Engineer (SRE)
- Memantau kapasitas disk dan performa I/O.
- Memperhatikan latency storage pada aplikasi dan database.
- Menyiapkan backup serta strategi recovery.
- Memperhitungkan durability dan risiko kegagalan media.

Contoh: ketika database melambat, pemeriksaan tidak cukup hanya melihat kapasitas disk yang masih tersedia. Performa I/O dan latency storage juga dapat menjadi faktor penting.

## 9. Key Takeaways

1. Memory digunakan untuk data sementara yang sedang diproses; storage menyimpan data jangka panjang.
2. Magnetic storage mencakup HDD dan tape; HDD menggunakan platter dan read/write head.
3. Optical storage seperti CD, DVD, dan Blu-ray menggunakan laser.
4. Solid-state storage menggunakan flash memory tanpa bagian mekanis yang bergerak.
5. Cloud storage menyimpan data pada infrastruktur remote dan diakses melalui jaringan.
6. KiB, MiB, GiB, dan TiB menggunakan kelipatan 1.024.
7. Pilih storage berdasarkan speed, capacity, durability, dan cost per GB.

## 10. Knowledge Check

### Pertanyaan

1. Storage mana yang menggunakan spinning platters dan read/write head?
2. Teknologi apa yang digunakan optical storage untuk membaca data?
3. Apa keunggulan utama solid-state storage dibandingkan HDD?
4. Berapa nilai 1 GiB dalam MiB?
5. Mengapa cloud storage tidak selalu cocok untuk workload yang membutuhkan local access dengan latency sangat rendah?
6. Jenis storage apa yang sesuai untuk kapasitas besar dengan biaya per GB rendah?

### Jawaban dan Pembahasan

1. **Magnetic Storage (HDD).** HDD menggunakan platter magnetik yang berputar dan read/write head.
2. **Laser.** Laser membaca pola pada permukaan optical disc.
3. **Tidak memiliki moving mechanical parts dan akses lebih cepat.** SSD menggunakan flash memory.
4. **1.024 MiB.** Satu GiB sama dengan 1.024 MiB.
5. **Karena bergantung pada jaringan.** Bandwidth dan latency jaringan memengaruhi kecepatan akses.
6. **HDD.** HDD cocok untuk bulk storage karena kapasitas besar dan biaya per GB relatif rendah.

## Referensi

- KodeKloud — Computer Architecture, Lesson: Types of Storage (documentation dan video transcript yang dipelajari).
- Kubernetes Documentation: https://kubernetes.io/docs/
- Amazon S3: https://aws.amazon.com/s3/
- Google Drive: https://www.google.com/drive/
- Microsoft OneDrive: https://www.microsoft.com/en-us/microsoft-365/onedrive/
