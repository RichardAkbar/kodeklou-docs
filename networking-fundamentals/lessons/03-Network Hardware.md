# Lesson 03 — Network Hardware

> **Sumber:** KodeKloud — Networks and Communications, *Network Hardware* (dokumentasi dan transcript video).  
> **Fokus:** perkembangan hardware jaringan, fungsi perangkat, topology, media transmisi, dan faktor performa jaringan.

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:
- Menjelaskan fungsi Network Interface Card (NIC).
- Membedakan Hub, Switch, Router, Modem, Bridge, dan Wireless Access Point (WAP).
- Memahami Bus, Star, Mesh, dan Hybrid Topology.
- Mengenali media jaringan seperti Coaxial, Cat5e, Cat6, Fiber Optic, dan Wi-Fi.
- Memahami Bandwidth, Latency, Jitter, dan Congestion.
- Menjelaskan perkembangan perangkat jaringan dari 1980-an hingga 2020-an.

## 2. Empat Faktor Performa Jaringan

![Empat faktor performa jaringan](../images/faktor-performa-jaringan.png)

| Faktor | Pengertian | Dampak yang dirasakan |
|---|---|---|
| **Bandwidth** | Kapasitas data yang dapat dipindahkan dalam suatu periode | Kapasitas lebih besar memungkinkan lebih banyak data ditransfer |
| **Latency** | Waktu tunda perjalanan data | Latency tinggi terasa sebagai lag atau respons lambat |
| **Jitter** | Variasi waktu kedatangan paket | Audio/video dapat tersendat karena paket tiba tidak konsisten |
| **Congestion** | Kepadatan ketika banyak perangkat menggunakan jalur yang sama | Jaringan melambat meskipun kecepatan nominal terlihat tinggi |

Analogi dari materi: bandwidth seperti lebar jalan, latency seperti waktu menunggu sebelum kendaraan bergerak, jitter seperti jalan yang membuat perjalanan tidak rata, dan congestion seperti kemacetan.

**Poin penting:** kualitas jaringan tidak ditentukan oleh bandwidth saja. Latency, jitter, congestion, tata letak jaringan, interferensi, dan jumlah perangkat juga memengaruhi pengalaman pengguna.

## 3. Network Interface Card (NIC)

**NIC (Network Interface Card)**, juga disebut network adapter atau LAN adapter, adalah interface yang memungkinkan perangkat terhubung ke jaringan.

- NIC wired menyediakan koneksi seperti Ethernet.
- NIC wireless menyediakan koneksi seperti Wi-Fi.
- Sistem operasi berinteraksi dengan interface jaringan melalui NIC.

NIC adalah salah satu komponen dasar jaringan: tanpa interface jaringan yang sesuai, perangkat tidak dapat terhubung ke media jaringan tersebut.

## 4. Perangkat Jaringan dan Fungsinya

| Perangkat | Fungsi utama |
|---|---|
| **Hub** | Meneruskan frame yang diterima ke semua port; tidak memilih port berdasarkan MAC address tujuan |
| **Switch** | Mempelajari MAC address dan port, lalu meneruskan frame ke port tujuan |
| **Bridge** | Menghubungkan dan memfilter lalu lintas di antara segmen jaringan |
| **Router** | Mengarahkan lalu lintas antarjaringan |
| **Modem** | Menghubungkan jaringan pelanggan ke ISP melalui media akses yang disediakan |
| **Wireless Access Point (WAP)** | Menyediakan akses jaringan nirkabel bagi perangkat Wi-Fi |

### Perbedaan Hub dan Switch

- Hub mengirim frame ke semua port, sehingga perangkat yang tidak membutuhkan frame tersebut tetap menerima lalu lintas.
- Switch menggunakan MAC address table untuk mengirim frame ke port yang sesuai. Ini mengurangi lalu lintas yang tidak diperlukan dan meningkatkan efisiensi jaringan lokal.

## 5. Perangkat Router Rumah Multifungsi

![Fungsi perangkat router rumah](../images/fungsi-router-rumah.png)

Perangkat yang biasa disebut “router rumah” sering kali menggabungkan beberapa fungsi dalam satu kotak:

1. **Modem:** menghubungkan jaringan rumah ke ISP.
2. **Router:** mengarahkan lalu lintas dan menangani NAT.
3. **Switch:** menyediakan beberapa port Ethernet untuk perangkat kabel.
4. **WAP:** menyediakan koneksi Wi-Fi.

Fungsi tambahan yang disebut dalam pembahasan:
- **DHCP:** router dapat memberikan alamat IP secara otomatis kepada perangkat.
- **NAT (Network Address Translation):** menerjemahkan alamat jaringan agar perangkat di jaringan privat dapat berkomunikasi keluar melalui koneksi yang tersedia.

**Catatan troubleshooting:** jika modem/router ISP dan router pribadi sama-sama menjalankan NAT, konfigurasi dapat menimbulkan **Double NAT**. Hal ini dapat mengganggu beberapa skenario koneksi dan perlu diperiksa saat troubleshooting.

## 6. Network Topology

**Topology** adalah susunan atau bentuk hubungan antarperangkat dalam jaringan.

![Perbandingan jenis topology](../images/jenis-topology.png)

### 6.1 Bus Topology

- Semua perangkat berbagi satu kabel utama.
- Sederhana untuk jaringan awal.
- Satu kerusakan pada kabel utama dapat mengganggu seluruh jaringan.

### 6.2 Star Topology

- Perangkat terhubung ke perangkat pusat seperti hub atau switch.
- Umum digunakan untuk jaringan kabel.
- Lebih mudah menambah perangkat dan mengisolasi gangguan pada satu koneksi endpoint.
- Kegagalan perangkat pusat dapat memengaruhi banyak perangkat yang terhubung kepadanya.

### 6.3 Mesh Topology

- Node saling terhubung dengan beberapa jalur komunikasi.
- Mesh Wi-Fi menggunakan beberapa node yang berkomunikasi dengan node tetangga.
- Jika satu node tidak tersedia, pada desain yang memiliki jalur alternatif, trafik dapat melewati node lain.

### 6.4 Hybrid Topology

- Menggabungkan dua atau lebih bentuk topology.
- Contoh modern: koneksi kabel berbentuk star untuk perangkat tetap, digabung dengan zona wireless mesh untuk perangkat bergerak.

## 7. Media Transmisi Jaringan

| Media | Penjelasan dalam konteks lesson |
|---|---|
| **Coaxial Cable** | Banyak digunakan pada jaringan era awal |
| **Cat5e** | Kabel Ethernet yang menjadi standar umum pada 2000-an dan mampu mendukung Gigabit Ethernet untuk penggunaan yang sesuai spesifikasi |
| **Cat6** | Kabel Ethernet yang populer pada 2010-an untuk kebutuhan bandwidth lebih tinggi dan mengurangi crosstalk |
| **Fiber Optic** | Media berbasis cahaya yang semakin umum untuk kebutuhan kapasitas tinggi |
| **Wi-Fi** | Media wireless yang menjadi umum untuk perangkat bergerak |
| **5G** | Alternatif konektivitas seluler, termasuk melalui 5G router |

Koneksi Ethernet kabel tetap menjadi pilihan yang baik untuk perangkat tetap dan kebutuhan koneksi stabil, misalnya gaming, streaming, dan transfer data besar. Wi-Fi memberikan mobilitas, tetapi pengalaman pengguna dipengaruhi jarak, penghalang, interferensi, dan kepadatan perangkat.

## 8. Evolusi Network Hardware

| Periode | Media umum | Topology umum | Hardware dan perkembangan |
|---|---|---|---|
| **1980-an** | Coaxial dan twisted pair awal | Bus | NIC, Hub; konektivitas LAN dasar |
| **1990-an** | Saluran telepon untuk dial-up dan twisted pair | Bus, mulai bergeser ke Star | Modem, Switch, Bridge; akses Internet dan switching |
| **2000-an** | Cat5e, DSL/cable broadband | Star dengan router sebagai pusat | Modem/router/switch/WAP terintegrasi; broadband selalu aktif |
| **2010-an** | Cat6 dan Wi-Fi yang berkembang | Hybrid: wired star dan beberapa WAP | Managed switch, router lebih canggih, QoS |
| **2020-an** | Cat6/fiber, Wi-Fi 6, 5G | Mesh dan wired star hybrid | Mesh node, router Wi-Fi 6; cakupan dan dukungan perangkat lebih padat |

### Inti evolusi

- **1980-an:** kebutuhan utama adalah menghubungkan komputer secara lokal.
- **1990-an:** rumah mulai terhubung ke Internet melalui modem dan ISP.
- **2000-an:** broadband dan router membuat koneksi Internet dapat dibagikan ke banyak perangkat.
- **2010-an:** Wi-Fi menjadi umum dan perangkat jaringan bertambah.
- **2020-an:** mesh, Wi-Fi 6, fiber, dan 5G mendukung kebutuhan perangkat serta cakupan yang lebih besar.

## 9. Troubleshooting yang Dibahas

| Gejala | Hal yang perlu diperiksa |
|---|---|
| Wi-Fi lambat | Interferensi, lokasi access point, congestion, dan jumlah perangkat |
| Sinyal hilang di ruangan tertentu | Jarak, penghalang fisik, dan penempatan WAP atau mesh node |
| Perangkat tidak terhubung | NIC, kabel, konfigurasi perangkat, atau perangkat jaringan |
| Double NAT | Apakah modem/router ISP dan router tambahan sama-sama melakukan NAT |
| Throughput extender menurun | Posisi extender dan kualitas jalur wireless |

**Catatan dari materi:** wireless extender yang ditempatkan kurang tepat dapat mengurangi throughput. Untuk mesh node, wired backhaul dapat dipilih ketika infrastruktur kabel memungkinkan.

## 10. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan pengaitan konsep lesson dengan praktik kerja, bukan kutipan langsung dari KodeKloud.

| Konsep | Kaitan dengan pekerjaan |
|---|---|
| NIC | Memahami interface jaringan pada server dan virtual machine |
| Switch | Memahami konektivitas perangkat dalam jaringan lokal |
| Router | Memahami komunikasi antarjaringan |
| Modem dan ISP | Memahami jalur konektivitas dari jaringan organisasi ke penyedia layanan |
| WAP dan Wi-Fi | Memahami akses jaringan untuk perangkat pengguna |
| Bandwidth | Menganalisis kapasitas transfer data |
| Latency | Menganalisis keterlambatan komunikasi antarservice |
| Jitter | Memahami ketidakstabilan komunikasi real-time |
| Congestion | Mengidentifikasi kemungkinan bottleneck jaringan |
| Topology dan redundancy | Memahami desain konektivitas, cakupan, dan jalur alternatif |

Dalam pekerjaan DevOps/SRE, gangguan aplikasi tidak selalu berasal dari CPU, RAM, atau kode aplikasi. Kualitas konektivitas dan jalur jaringan juga dapat memengaruhi ketersediaan serta pengalaman pengguna.

## 11. Poin yang Wajib Diingat

1. NIC menghubungkan perangkat ke jaringan melalui Ethernet atau Wi-Fi.
2. Hub meneruskan frame ke semua port; Switch menggunakan MAC address table.
3. Router mengarahkan lalu lintas antarjaringan.
4. Modem menghubungkan jaringan pelanggan ke ISP.
5. WAP menyediakan akses wireless.
6. Bus menggunakan kabel utama bersama; Star menggunakan perangkat pusat; Mesh menyediakan beberapa jalur; Hybrid menggabungkan beberapa topology.
7. Bandwidth, Latency, Jitter, dan Congestion adalah empat faktor performa yang perlu dibedakan.
8. Router rumah sering menggabungkan fungsi modem, router, switch, dan WAP.
9. Double NAT dan penempatan wireless extender yang buruk merupakan contoh masalah yang perlu dikenali.

## 12. Knowledge Check

Coba jawab sebelum melihat kunci jawaban.

1. Apa fungsi NIC dan apa dua jenis koneksi yang dapat disediakannya?
2. Mengapa switch lebih efisien daripada hub?
3. Apa empat fungsi yang sering digabungkan dalam perangkat router rumah?
4. Apa perbedaan Bus, Star, Mesh, dan Hybrid Topology?
5. Apa perbedaan Bandwidth, Latency, Jitter, dan Congestion?
6. Mengapa Star Topology lebih mudah untuk mengisolasi gangguan pada satu koneksi endpoint dibanding Bus Topology?
7. Apa yang dimaksud Double NAT?
8. Mengapa wired backhaul dapat menjadi pilihan yang baik untuk mesh node?

<details>
<summary><strong>Kunci jawaban</strong></summary>

1. NIC menyediakan interface agar perangkat dapat terhubung ke jaringan; koneksinya dapat wired (Ethernet) atau wireless (Wi-Fi).
2. Switch mempelajari MAC address dan port sehingga frame dapat diteruskan ke port tujuan, bukan disebarkan ke semua port.
3. Modem, Router, Switch, dan Wireless Access Point (WAP).
4. Bus berbagi satu kabel utama; Star menggunakan perangkat pusat; Mesh memiliki beberapa jalur antar-node; Hybrid menggabungkan beberapa topology.
5. Bandwidth adalah kapasitas data; Latency adalah waktu tunda; Jitter adalah variasi waktu kedatangan paket; Congestion adalah kepadatan lalu lintas jaringan.
6. Gangguan pada satu kabel endpoint umumnya hanya memengaruhi perangkat tersebut, bukan seluruh kabel utama bersama.
7. Kondisi ketika dua perangkat jaringan melakukan NAT secara berlapis.
8. Wired backhaul menggunakan koneksi kabel antar-node sehingga tidak bergantung sepenuhnya pada jalur wireless untuk komunikasi antar-node.

</details>

## 13. Referensi

- KodeKloud — *Networks and Communications: Network Hardware*.
- [Wi-Fi Alliance — Wi-Fi 6](https://www.wi-fi.org/discover-wi-fi/wi-fi-6)
- [IEEE 802.11 — Wi-Fi standards](https://en.wikipedia.org/wiki/IEEE_802.11)
- [Ethernet cabling — Cat5e dan Cat6](https://en.wikipedia.org/wiki/Ethernet_cabling)

---

**Selesai — Lesson 03: Network Hardware.**
