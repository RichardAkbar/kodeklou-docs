# Lesson 05 — Protocols Part 2

## 1. Gambaran Umum

Lesson ini mengikuti perjalanan sebuah HTTPS request ketika pengguna mengetik URL di browser. Proses tersebut memperlihatkan bagaimana protokol pada berbagai layer TCP/IP bekerja bersama, mulai dari konfigurasi alamat, pencarian alamat server, pengiriman data, hingga penerimaan request oleh server.

Materi juga membahas TCP dan UDP, protokol email, file transfer, serta port umum.

## 2. Perjalanan HTTPS Request

Ketika pengguna membuka alamat seperti `https://example.com`, proses utamanya adalah:

1. Browser membuat HTTPS request. HTTPS merupakan versi HTTP yang mengamankan komunikasi dengan enkripsi.
2. DHCP memberikan konfigurasi jaringan kepada perangkat, termasuk private IP address.
3. DNS menerjemahkan nama domain menjadi IP address tujuan melalui DNS resolver.
4. TCP mempersiapkan koneksi dan membagi data menjadi segments.
5. IP menambahkan alamat sumber dan tujuan pada packet.
6. ARP membantu perangkat menemukan MAC address router untuk local hop pertama.
7. Frame dikirim sebagai bits melalui kabel atau media wireless.
8. Router memproses packet dan membuat frame baru untuk hop berikutnya.
9. Server melakukan decapsulation dan meneruskan request ke aplikasi.

## 3. Protokol dan Fungsinya

| Protokol | Layer | Fungsi |
|---|---|---|
| HTTPS | Application | Komunikasi web terenkripsi |
| DHCP | Application | Memberikan konfigurasi jaringan, termasuk IP address |
| DNS | Application | Menerjemahkan domain menjadi IP address |
| TCP | Transport | Pengiriman andal dan berurutan |
| UDP | Transport | Transport connectionless dengan overhead rendah |
| IP | Network | Pengalamatan dan routing packet |
| ARP | Data Link / penghubung ke IPv4 lokal | Menemukan MAC address berdasarkan IPv4 address pada local network |
| SMTP | Application | Mengirim email |
| IMAP | Application | Mengambil dan menyinkronkan mailbox |
| FTP / SFTP | Application | Transfer file |

## 4. TCP, Segments, dan Three-Way Handshake

TCP membagi data menjadi TCP segments. Header TCP dapat berisi:
- Source dan destination port.
- Sequence number.
- Flags seperti SYN dan ACK.
- Checksum untuk membantu mendeteksi kerusakan data.

Sebelum pertukaran data utama, TCP membangun koneksi menggunakan **Three-Way Handshake**:

1. Client mengirim `SYN`.
2. Server membalas `SYN-ACK`.
3. Client mengirim `ACK`.

TCP mendukung pengiriman yang andal dan berurutan. Jika data hilang atau tidak diterima sebagaimana mestinya, mekanisme TCP dapat melakukan retransmission.

### Port number

Port mengarahkan data ke service atau proses yang tepat pada host. Analogi materi: IP address seperti alamat gedung, sedangkan port seperti nomor ruangan.

Contoh: port `443` umum digunakan untuk HTTPS.

## 5. IP Address, MAC Address, dan ARP

### IP address
- Private IP digunakan di jaringan lokal.
- Public IP digunakan untuk reachability di Internet.
- IP packet membawa alamat sumber dan tujuan untuk membantu routing antarjaringan.

### MAC address
- Digunakan untuk pengiriman pada local link.
- Frame pertama dari laptop ke router menggunakan MAC laptop sebagai source dan MAC router sebagai destination.
- MAC address tidak digunakan untuk routing packet melintasi jaringan global.

### ARP
ARP membantu perangkat menemukan MAC address berdasarkan IPv4 address pada jaringan lokal. Laptop dapat mengirim permintaan seperti “Who has this IP?” dan perangkat pemilik IP tersebut membalas dengan MAC address-nya.

### Apa yang berubah di setiap hop?

Pada routing normal:
- IP packet diteruskan dari router ke router dengan alamat IP sumber dan tujuan yang umumnya tetap.
- Frame dibuat ulang untuk local link berikutnya, sehingga source dan destination MAC address berubah pada setiap hop.

**Pengecualian penting:** NAT atau proxy dapat mengubah alamat IP ketika traffic melewati batas jaringan atau perantara tertentu.

## 6. TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Menggunakan handshake | Tidak menggunakan TCP handshake |
| Menyediakan pengiriman andal dan berurutan | Tidak menjamin delivery atau urutan seperti TCP |
| Dapat melakukan retransmission | Tidak menyediakan retransmission bawaan seperti TCP |
| Cocok ketika keutuhan dan urutan data penting | Sering dipilih ketika latency rendah lebih diutamakan |

Contoh penggunaan UDP dalam materi:
- Streaming
- Voice/video calls
- Gaming

Aplikasi real-time dapat memilih UDP karena overhead lebih rendah dan respons lebih cepat, dengan toleransi terhadap sebagian packet loss.

**Catatan:** UDP tetap menggunakan TCP/IP stack. UDP hanya merupakan pilihan protokol pada Transport Layer, bukan model jaringan yang terpisah.

## 7. Email dan File Transfer

### Email
- **SMTP (Simple Mail Transfer Protocol):** digunakan untuk mengirim email.
- **IMAP (Internet Message Access Protocol):** digunakan untuk mengambil dan menyinkronkan mailbox di berbagai perangkat.

Keduanya merupakan protokol Application Layer dan umumnya menggunakan TCP.

### File transfer
- **FTP (File Transfer Protocol):** protokol transfer file.
- **SFTP (SSH File Transfer Protocol):** transfer file melalui SSH.

FTP dan SFTP berada pada Application Layer dan menggunakan TCP sebagai transport pada penggunaan umumnya.

## 8. Port Umum

| Service | Port umum | Transport |
|---|---:|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| SSH / SFTP | 22 | TCP |
| SMTP | 25 | TCP |
| SMTP Submission | 587 | TCP |
| IMAP | 143 | TCP |
| IMAPS | 993 | TCP |
| FTP Control | 21 | TCP |
| DNS | 53 | UDP/TCP |

Port dapat memiliki konfigurasi khusus pada lingkungan tertentu. Tabel ini berisi pemetaan umum yang ditampilkan dalam materi.

## 9. Relevansi untuk DevOps, Cloud, dan SRE

- **DNS troubleshooting:** ketika domain tidak dapat diakses, periksa apakah nama domain berhasil di-resolve.
- **Service connectivity:** ketika service tidak dapat dijangkau, periksa IP tujuan, port, firewall/security rules, dan apakah service sedang listening.
- **Cloud networking:** pahami perbedaan private/public IP, routing, dan perubahan alamat oleh NAT.
- **Kubernetes:** komunikasi antar-service bergantung pada addressing, DNS/service discovery, dan transport port.
- **Observability:** pemahaman TCP/UDP dan port membantu membaca metrik koneksi, log, serta packet capture.

Contoh pemeriksaan dasar di Linux:

```bash
ip addr
nslookup example.com
ping example.com
ip route
ss -tulnp
```

## 10. Ringkasan

- HTTPS mengamankan komunikasi web dengan enkripsi.
- DHCP memberikan konfigurasi jaringan; DNS menerjemahkan domain menjadi IP.
- TCP menggunakan handshake, sequence number, dan mekanisme reliability.
- UDP mengutamakan overhead rendah dan sering digunakan untuk traffic real-time.
- IP membantu routing antarjaringan; MAC digunakan untuk local-link delivery.
- ARP mencari MAC address berdasarkan IPv4 address pada jaringan lokal.
- SMTP mengirim email; IMAP mengambil dan menyinkronkan mailbox.
- FTP dan SFTP digunakan untuk transfer file.
- Port mengarahkan traffic ke service yang tepat pada host.

## 11. Knowledge Check

1. Apa perbedaan fungsi DHCP dan DNS?
2. Sebutkan tiga tahap TCP Three-Way Handshake.
3. Mengapa MAC address berubah pada setiap local hop?
4. Mengapa aplikasi real-time sering memilih UDP?
5. Apa perbedaan fungsi SMTP dan IMAP?
6. Port umum apa yang digunakan HTTPS dan SSH?

### Jawaban singkat
1. DHCP memberikan konfigurasi jaringan termasuk IP; DNS menerjemahkan domain menjadi IP.
2. SYN → SYN-ACK → ACK.
3. Karena setiap router membuat frame baru untuk link berikutnya.
4. Karena UDP memiliki overhead lebih rendah dan dapat mengutamakan latency rendah.
5. SMTP mengirim email; IMAP mengambil dan menyinkronkan mailbox.
6. HTTPS: 443; SSH: 22.

## Sumber
- KodeKloud — Networking Fundamentals, *Protocols Part 2* (dokumentasi dan transkrip pembelajaran yang diberikan).
