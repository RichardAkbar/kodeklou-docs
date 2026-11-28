# Lesson 02 — The Internet

> **Sumber utama:** KodeKloud — Networking Fundamentals, *The Internet*.  
> **Fokus:** bagaimana data dikirim melalui Internet, serta peran packet, DNS, IP address, MAC address, router, dan switch.

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:
- Menjelaskan gambaran umum perjalanan request dari client menuju server.
- Memahami fungsi packet, header, payload, dan checksum.
- Menjelaskan peran DNS, IP address, dan MAC address.
- Membedakan tugas router dan switch.
- Memahami packet switching dan circuit switching.
- Menggunakan beberapa perintah Linux untuk pemeriksaan jaringan dasar.

## 2. Gambaran Umum Cara Kerja Internet

Ketika pengguna membuka sebuah website, browser perlu menemukan server tujuan dan mengirim request melalui jaringan. Data dikirim dalam bentuk paket, melewati perangkat jaringan dan jaringan penyedia layanan, lalu menuju server. Server mengirimkan response kembali ke client.

![Alur akses Internet](../images/alur-akses-internet.png)

Gambaran sederhananya:
1. Pengguna memasukkan nama domain ke browser.
2. DNS membantu menemukan alamat IP yang terkait dengan domain.
3. Client mengirim data melalui jaringan lokal.
4. Router meneruskan paket ke jaringan berikutnya.
5. Paket melewati jaringan ISP dan jaringan Internet menuju server.
6. Server memproses request dan mengirim response kembali.

**Catatan:** komunikasi web nyata juga melibatkan protokol dan tahapan lain, misalnya TCP atau QUIC, TLS, serta mekanisme resolusi alamat lokal. Detail tersebut dibahas lebih lanjut pada materi jaringan berikutnya.

## 3. Packet: Cara Data Dikirim

Internet menggunakan **packet switching**. Data yang akan dikirim dapat dipecah menjadi bagian-bagian lebih kecil yang disebut **packets**. Paket-paket tersebut dikirim melalui jaringan dan disusun kembali di sisi penerima sesuai mekanisme protokol.

Bagian packet yang dijelaskan dalam lesson:

![Struktur paket data](../images/struktur-paket-data.png)

- **Header:** informasi kontrol dan pengiriman, termasuk informasi alamat yang diperlukan oleh protokol.
- **Payload:** data utama yang dibawa packet.
- **Checksum:** nilai yang digunakan untuk membantu mendeteksi kerusakan atau kesalahan data.

Mengapa data dipecah menjadi packet? Pemecahan memungkinkan jaringan mengirim data dalam unit yang lebih kecil. Jika terjadi masalah pada bagian tertentu, mekanisme protokol dapat menangani bagian yang terdampak tanpa selalu mengirim ulang keseluruhan data.

## 4. DNS — Domain Name System

Manusia lebih mudah mengingat nama domain seperti `www.example.com` dibanding alamat IP numerik. **DNS** menerjemahkan nama domain menjadi alamat IP yang dapat digunakan untuk menemukan server tujuan.

Alur sederhananya:
1. Client meminta resolusi nama domain.
2. Resolver DNS mencari jawaban yang sesuai.
3. Client memperoleh alamat IP.
4. Client dapat melanjutkan koneksi ke alamat tujuan.

Perintah pemeriksaan:

```bash
# Melihat alamat IP hasil resolusi domain
dig +short example.com

# Alternatif untuk melakukan query DNS
nslookup example.com
```

**Troubleshooting:** jika website tidak dapat diakses menggunakan nama domain, tetapi dapat diakses menggunakan alamat IP, periksa kemungkinan masalah resolusi DNS. Ini adalah petunjuk diagnosis, bukan bukti tunggal bahwa DNS pasti menjadi penyebab.

## 5. IP Address

**IP Address** adalah alamat logis yang digunakan untuk mengidentifikasi interface/perangkat pada jaringan IP dan membantu paket diarahkan menuju jaringan tujuan.

Dua kelompok alamat yang perlu dikenali:
- **Private IP:** digunakan di jaringan privat, misalnya jaringan rumah, kantor, atau VPC.
- **Public IP:** alamat yang dapat dirutekan pada Internet publik.

**NAT (Network Address Translation)** memungkinkan perangkat dengan alamat private berkomunikasi ke jaringan luar melalui penerjemahan alamat, sesuai konfigurasi jaringan.

Kaitan Cloud: di AWS VPC, resource seperti EC2 dapat memiliki private IP untuk komunikasi internal. Akses dari Internet memerlukan desain konektivitas dan kontrol yang sesuai, misalnya public IP, route, gateway, serta security control.

## 6. MAC Address

**MAC Address** adalah alamat pada lapisan link/data-link yang digunakan untuk komunikasi pada jaringan lokal (local link).

Perbedaan ringkas:
- IP Address membantu pengiriman paket antarjaringan.
- MAC Address digunakan untuk pengiriman frame pada segmen jaringan lokal.

Switch mempelajari MAC address dan port tempat perangkat terlihat, lalu menggunakan informasi tersebut untuk meneruskan frame.

MAC address sering melekat pada interface jaringan, tetapi dapat diubah atau dipalsukan melalui konfigurasi perangkat lunak. Karena itu, MAC address bukan identitas keamanan yang tidak dapat diubah.

## 7. Router dan Routing

**Router** menghubungkan jaringan yang berbeda. Router memeriksa alamat IP tujuan dan menggunakan **routing table** untuk menentukan ke mana paket harus diteruskan, biasanya menuju next hop atau interface keluar.

![Perbedaan switch dan router](../images/switch-dan-router.png)

Konsep penting:
- **Routing table:** informasi jalur yang digunakan router untuk mengambil keputusan forwarding.
- **Next hop:** router atau perangkat berikutnya yang menjadi tujuan penerusan.
- **Hop:** satu langkah penerusan paket melalui perangkat jaringan Layer 3.

Protokol routing yang disebut dalam pembahasan:
- **BGP (Border Gateway Protocol):** digunakan untuk pertukaran informasi routing antar Autonomous Systems (AS).
- **OSPF (Open Shortest Path First):** protokol routing interior yang umum digunakan dalam sebuah AS.
- **IS-IS:** protokol routing interior lainnya.

Perintah Linux yang berguna:

```bash
# Melihat alamat IP interface
ip addr

# Melihat routing table
ip route
```

## 8. Switch dan Switching

**Switch** menghubungkan perangkat-perangkat dalam jaringan lokal. Switch mempelajari pasangan MAC address dan port melalui frame yang diterimanya, kemudian menggunakan tabel tersebut untuk meneruskan frame ke port yang sesuai.

Jika switch belum mengetahui port tujuan untuk MAC address tertentu, frame dapat di-flood ke port lain dalam VLAN yang sama (kecuali port asal), sesuai perilaku switching normal.

Perintah Linux untuk melihat informasi tetangga jaringan:

```bash
ip neigh
```

Perintah tersebut menampilkan neighbor table, seperti pemetaan alamat IP ke alamat link-layer yang diketahui oleh host.

### Router vs Switch

| Perangkat | Informasi utama | Peran |
|---|---|---|
| Switch | MAC Address | Meneruskan frame di jaringan lokal |
| Router | IP Address dan routing table | Meneruskan paket antarjaringan |

## 9. Packet Switching vs Circuit Switching

| Packet Switching | Circuit Switching |
|---|---|
| Data dipecah menjadi packet | Membentuk jalur/sirkuit khusus selama sesi komunikasi |
| Packet dapat melewati jalur yang berbeda sesuai kondisi dan routing | Sumber daya/jalur komunikasi dialokasikan untuk koneksi |
| Efisien untuk berbagi kapasitas jaringan | Memberikan jalur yang didedikasikan selama koneksi |
| Digunakan oleh Internet modern | Contoh klasik: jaringan telepon tradisional berbasis circuit |

Internet menggunakan packet switching. Model ini memungkinkan banyak komunikasi berbagi infrastruktur jaringan tanpa harus menyediakan satu sirkuit fisik khusus untuk setiap komunikasi.

## 10. Troubleshooting Jaringan Dasar

Gunakan perintah berdasarkan gejala yang sedang diperiksa. Jangan menganggap satu hasil command sebagai bukti lengkap.

| Gejala / tujuan | Perintah | Kegunaan |
|---|---|---|
| Memeriksa resolusi nama domain | `dig +short example.com` | Melihat hasil alamat IP dari DNS |
| Alternatif pemeriksaan DNS | `nslookup example.com` | Melakukan query DNS |
| Menguji keterjangkauan host | `ping <alamat-ip-atau-domain>` | Mengirim ICMP Echo Request jika diizinkan |
| Melihat alamat interface | `ip addr` | Memeriksa IP dan interface lokal |
| Memeriksa jalur keluar | `ip route` | Melihat routing table host |
| Melihat neighbor lokal | `ip neigh` | Melihat pemetaan IP dan alamat link-layer |

Contoh alur diagnosis awal:
1. Periksa apakah interface memiliki alamat IP yang sesuai dengan `ip addr`.
2. Periksa default route dan rute tujuan dengan `ip route`.
3. Periksa resolusi domain dengan `dig` atau `nslookup`.
4. Uji keterjangkauan tujuan dengan `ping`, jika ICMP tidak diblokir.
5. Periksa neighbor table dengan `ip neigh` jika masalah diduga terjadi pada komunikasi lokal.

## 11. Kaitan dengan DevOps, Cloud, dan SRE

Bagian ini merupakan **penerapan praktis dari konsep lesson**, bukan kutipan langsung dari materi KodeKloud.

| Konsep | Penerapan |
|---|---|
| DNS | Menganalisis kegagalan akses service karena nama domain tidak ter-resolve atau record tidak sesuai. |
| IP Address dan NAT | Memahami private/public addressing dan komunikasi resource di VPC atau jaringan internal. |
| MAC Address dan Switch | Memahami komunikasi pada jaringan lokal dan lapisan link. |
| Router dan routing table | Menganalisis konektivitas antar-subnet, antar-VPC, atau ke jaringan eksternal. |
| Packet dan latency | Membantu memahami perjalanan data dan sumber keterlambatan komunikasi. |
| Perintah Linux | Menjadi alat diagnosis awal saat workload atau server tidak dapat terhubung ke layanan lain. |

## 12. Poin yang Wajib Diingat

1. DNS menerjemahkan nama domain menjadi alamat IP.
2. Packet terdiri dari informasi kontrol pada header dan data pada payload; checksum membantu mendeteksi kesalahan.
3. IP Address digunakan untuk pengalamatan dan routing antarjaringan.
4. MAC Address digunakan untuk komunikasi pada link/jaringan lokal.
5. Switch meneruskan frame berdasarkan MAC address.
6. Router meneruskan paket berdasarkan IP address dan routing table.
7. Internet menggunakan packet switching.
8. `dig`, `nslookup`, `ping`, `ip addr`, `ip route`, dan `ip neigh` membantu troubleshooting pada lapisan yang berbeda.

## 13. Knowledge Check

Coba jawab sebelum melihat kunci jawaban.

1. Apa fungsi DNS ketika pengguna membuka website menggunakan nama domain?
2. Apa perbedaan fungsi IP Address dan MAC Address?
3. Informasi apa yang digunakan switch untuk meneruskan frame?
4. Informasi apa yang digunakan router untuk menentukan next hop?
5. Apa perbedaan packet switching dan circuit switching?
6. Perintah Linux apa yang digunakan untuk memeriksa routing table?
7. Jika nama domain gagal diakses, pemeriksaan awal apa yang dapat dilakukan?

<details>
<summary><strong>Kunci jawaban</strong></summary>

1. DNS menerjemahkan nama domain menjadi alamat IP.
2. IP Address digunakan untuk pengalamatan dan routing antarjaringan; MAC Address digunakan untuk komunikasi pada link lokal.
3. MAC address dan tabel MAC-to-port.
4. IP tujuan dan routing table.
5. Packet switching membagi data menjadi paket yang berbagi infrastruktur; circuit switching mengalokasikan jalur/sirkuit khusus selama sesi komunikasi.
6. `ip route`.
7. Periksa resolusi menggunakan `dig` atau `nslookup`, lalu lanjutkan pemeriksaan interface, route, dan konektivitas sesuai gejala.

</details>

## 14. Referensi

- KodeKloud — *Networking Fundamentals: The Internet*.
- [Cloudflare Learning — What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Cloudflare Learning — What is an IP Address?](https://www.cloudflare.com/learning/network-layer/internet-protocol/)
- [Linux man-pages — ip(8)](https://man7.org/linux/man-pages/man8/ip.8.html)

---

**Selesai — Lesson 02: The Internet.**
