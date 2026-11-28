# Lesson 04 — Protocols Part 1

## 1. Gambaran Umum

Protokol adalah aturan yang memungkinkan perangkat dan aplikasi berbeda berkomunikasi dengan cara yang dipahami bersama. TCP/IP menyediakan struktur umum agar sistem yang dibuat oleh vendor atau platform berbeda tetap dapat saling bertukar data.

Materi ini membahas model TCP/IP lima layer, fungsi TCP dan IP, serta proses encapsulation dan decapsulation.

## 2. Mengapa Model Jaringan Dibutuhkan?

Sistem komputer dapat menggunakan perangkat keras, sistem operasi, dan aplikasi yang berbeda. Tanpa aturan komunikasi bersama, sistem-sistem tersebut akan sulit bertukar data.

TCP/IP menyediakan struktur komunikasi yang umum:
- **TCP** menangani pengiriman data yang andal dan berurutan antara proses.
- **IP** menyediakan pengalamatan dan membantu paket dirutekan melintasi jaringan.

## 3. Model TCP/IP Lima Layer

| Layer | Data Unit | Fungsi utama | Contoh protokol/teknologi |
|---|---|---|---|
| Application | Message | Layanan dan format komunikasi aplikasi | HTTP, SMTP, DNS, FTP, SSH |
| Transport | Segment | Komunikasi antarproses menggunakan port; reliability dan flow control | TCP, UDP |
| Network | Packet | Pengalamatan logis dan routing | IPv4, IPv6, ICMP |
| Data Link | Frame | Pengiriman pada jaringan lokal, MAC addressing, framing | Ethernet, ARP, PPP |
| Physical | Bits | Mengirimkan bit melalui media listrik, radio, atau optik | Ethernet PHY, Wi-Fi PHY |

### Peran setiap layer

1. **Application** — protokol yang digunakan aplikasi untuk bertukar pesan atau meminta layanan.
2. **Transport** — komunikasi dari proses ke proses. Port membantu mengidentifikasi aplikasi tujuan. TCP menyediakan pengiriman byte stream yang andal dan berurutan; UDP juga berada pada layer ini.
3. **Network** — pengalamatan logis dan routing paket antarjaringan. IP bekerja pada layer ini.
4. **Data Link** — pengiriman frame pada satu link/jaringan lokal dan penggunaan alamat MAC.
5. **Physical** — representasi dan transmisi bit melalui media fisik atau nirkabel.

## 4. Encapsulation dan Decapsulation

### Encapsulation

Ketika data dikirim, data bergerak dari Application menuju Physical. Setiap layer menambahkan informasi kontrolnya sendiri, umumnya berupa header; pada beberapa layer dapat terdapat trailer. Data yang dibungkus pada satu layer menjadi payload bagi layer di bawahnya.

Urutan sederhananya:

`Message → Segment → Packet → Frame → Bits`

### Decapsulation

Di sisi penerima, proses berjalan terbalik. Data diterima sebagai bit, kemudian diproses naik melalui layer. Informasi kontrol pada setiap layer diperiksa dan header/trailer yang relevan dilepas hingga pesan dapat diteruskan ke aplikasi tujuan.

**Catatan penting:** Encapsulation adalah proses penambahan pembungkus saat data turun melalui stack. Decapsulation adalah proses kebalikannya di sisi penerima. Pada transkrip video terdapat bagian yang tertukar dalam penjelasan/penilaian istilah ini; definisi di atas mengikuti penjelasan konsep yang benar pada materi dan dokumentasinya.

## 5. OSI Model dan TCP/IP Model

- **OSI** memiliki tujuh layer dan memisahkan Session serta Presentation sebagai layer tersendiri.
- **TCP/IP** pada materi ini menggunakan model lima layer dan lebih dekat dengan implementasi komunikasi Internet.
- OSI berguna sebagai model referensi untuk belajar dan troubleshooting.
- TCP/IP digunakan untuk menjelaskan struktur praktis komunikasi jaringan.
- Istilah **Layer 4** umumnya merujuk pada Transport Layer.

| TCP/IP (5 layer) | OSI (7 layer) |
|---|---|
| Application | Application, Presentation, Session |
| Transport | Transport |
| Network | Network |
| Data Link | Data Link |
| Physical | Physical |

## 6. Relevansi untuk DevOps, Cloud, dan SRE

- Saat aplikasi tidak dapat diakses, pemahaman layer membantu mengelompokkan masalah: aplikasi, port/transport, IP/routing, link lokal, atau media fisik.
- Saat melakukan troubleshooting koneksi service, bedakan alamat IP (tujuan host/jaringan) dan port (tujuan proses/aplikasi).
- Saat membaca packet capture, kenali bahwa data aplikasi dibungkus bertingkat menjadi segment, packet, dan frame.
- Saat bekerja dengan Kubernetes atau cloud networking, konsep IP, transport, dan encapsulation membantu memahami komunikasi antar-service dan antarjaringan.

## 7. Ringkasan

- Protokol menetapkan aturan komunikasi bersama.
- TCP menyediakan byte stream yang andal dan berurutan; IP menangani pengalamatan dan routing.
- Model TCP/IP pada materi ini memiliki lima layer.
- Encapsulation menambahkan informasi kontrol saat data turun melalui layer.
- Decapsulation memproses dan melepas informasi tersebut di sisi penerima.
- OSI adalah model referensi tujuh layer; TCP/IP menggambarkan struktur praktis komunikasi Internet.

## 8. Knowledge Check

1. Layer mana yang menggunakan port untuk komunikasi antarproses?
2. Apa perbedaan fungsi utama TCP dan IP?
3. Urutkan data unit dari Application hingga Physical.
4. Apa yang terjadi selama decapsulation?
5. Layer berapa yang biasanya dimaksud ketika seseorang menyebut Layer 4?

### Jawaban singkat

1. Transport.
2. TCP menyediakan pengiriman byte stream yang andal dan berurutan; IP menangani pengalamatan dan routing.
3. Message → Segment → Packet → Frame → Bits.
4. Data diproses dari Physical naik ke Application dan informasi kontrol tiap layer dilepas/diperiksa.
5. Transport Layer.

## Sumber

- KodeKloud — Networking Fundamentals, *Protocols Part 1* (dokumentasi dan transkrip pembelajaran yang diberikan).
