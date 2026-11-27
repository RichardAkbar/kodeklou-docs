# Lesson 01 — Network Definition Types

> **Sumber utama:** KodeKloud — Networks and Communications, *Networking Fundamentals: Network Definition Types*.  
> **Fokus:** pengertian jaringan, jenis jaringan berdasarkan cakupan, media koneksi, latency, keamanan, serta model berbagi data.

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:
- Menjelaskan apa yang dimaksud dengan computer network.
- Membedakan jenis jaringan berdasarkan cakupannya.
- Memahami perbedaan koneksi wired dan wireless.
- Menjelaskan pengaruh skala jaringan terhadap penggunaan, performa, biaya, dan pengelolaan.
- Membedakan model Peer-to-Peer dan Client-Server serta memahami pendekatan hybrid.

## 2. Apa Itu Network?

**Network** adalah sekumpulan perangkat yang saling terhubung sehingga dapat berbagi sumber daya, seperti file, printer, pesan, atau akses Internet.

Contoh penggunaan:
- Ponsel mengirim musik ke speaker.
- Komputer dalam perusahaan mengakses penyimpanan bersama.
- Laptop mengirim dokumen ke printer melalui jaringan lokal.

**Hal penting:** jaringan tidak harus terhubung ke Internet. Perangkat dalam PAN atau LAN tetap dapat berkomunikasi secara lokal meskipun koneksi Internet tidak tersedia. Internet merupakan salah satu perluasan konektivitas, bukan syarat terbentuknya jaringan.

## 3. Wired dan Wireless

| Jenis koneksi | Cara kerja | Kelebihan / pertimbangan |
|---|---|---|
| **Wired (Ethernet)** | Menggunakan kabel fisik | Umumnya dipilih ketika kestabilan, kecepatan, dan latency rendah menjadi prioritas. |
| **Wireless (Wi-Fi, Bluetooth)** | Menggunakan koneksi nirkabel | Memberikan mobilitas dan kemudahan, tetapi keandalan dan jangkauannya dapat lebih terbatas. |

Pemilihan media koneksi bergantung pada kebutuhan. Lingkungan yang membutuhkan koneksi stabil dapat memilih Ethernet, sedangkan perangkat bergerak lebih cocok menggunakan koneksi wireless.

## 4. Jenis Jaringan Berdasarkan Cakupan

![Diagram jenis jaringan berdasarkan cakupan](../images/jenis-jaringan.png)

### 4.1 Personal Area Network (PAN)

- **Cakupan:** sangat dekat, umumnya sekitar 10 meter.
- **Penggunaan:** koneksi antarperangkat milik satu pengguna.
- **Contoh:** earbud Bluetooth, smartwatch, dan tethering ponsel.
- **Teknologi umum:** Bluetooth dan koneksi langsung berbasis USB.

### 4.2 Local Area Network (LAN)

- **Cakupan:** satu lokasi, seperti rumah, kantor, atau ruang kelas.
- **Penggunaan:** berbagi file, printer, dan local server dalam satu area.
- LAN dapat menggunakan kabel maupun wireless.

### 4.3 Wireless LAN (WLAN)

WLAN adalah LAN yang menggunakan Wi-Fi sebagai media koneksi nirkabel. WLAN memberi mobilitas di dalam area jaringan, tetapi kualitas sinyal dapat menurun karena jarak dan penghalang seperti dinding.

### 4.4 Wide Area Network (WAN)

- **Cakupan:** menghubungkan beberapa LAN yang berada di kota, wilayah, atau negara berbeda.
- **Penggunaan:** menghubungkan kantor cabang, data center, atau jaringan perusahaan yang tersebar.
- **Infrastruktur:** dapat melibatkan ISP, leased line, atau dedicated circuit.
- **Pertimbangan:** biaya dan kompleksitas pengelolaan umumnya lebih tinggi dibanding jaringan lokal.

Organisasi dapat menyewa koneksi WAN dari ISP. Koneksi khusus semacam ini dapat menawarkan throughput, keamanan, dan keandalan yang lebih baik daripada koneksi Internet umum, tetapi dengan biaya lebih tinggi.

### Ringkasan Perbandingan

| Jenis | Cakupan umum | Contoh penggunaan | Trade-off |
|---|---|---|---|
| PAN | Sekitar 10 meter | Earbud Bluetooth, sinkronisasi ponsel dan jam | Jangkauan dekat, daya dan throughput terbatas |
| LAN / WLAN | Satu gedung atau kampus | Berbagi file, printer, jaringan kantor, Wi-Fi rumah | LAN lokal berkecepatan tinggi; WLAN memberi mobilitas tetapi lebih dipengaruhi kondisi sinyal |
| WAN | Kota hingga global | Menghubungkan kantor cabang dan cloud data center | Latency dan biaya lebih tinggi serta membutuhkan routing dan pengelolaan |

## 5. Skala Jaringan, Latency, dan Internet

**Latency** adalah jeda waktu antara pengiriman data dan penerimaan respons.

Ketika jarak jaringan bertambah, latency umumnya meningkat karena data melewati lebih banyak router dan jalur fisik. Karena itu, WAN dan komunikasi melalui Internet dapat memiliki latency lebih tinggi dibanding komunikasi dalam LAN.

**Internet** merupakan WAN terbesar di dunia. Internet menghubungkan jutaan LAN dan WAN serta membawa berbagai layanan, seperti:
- Halaman web
- Email
- Streaming
- Gaming

Layanan tersebut menggunakan infrastruktur Internet yang sama, tetapi memiliki kebutuhan aplikasi yang berbeda.

![Ilustrasi hubungan skala jaringan](../images/jenis-jaringan.png)

## 6. Keamanan dan Pengelolaan Jaringan

Semakin besar jaringan dan semakin banyak perangkat yang terhubung, semakin besar pula paparan terhadap risiko keamanan dan privasi.

Jaringan yang lebih besar membutuhkan struktur dan kontrol yang lebih kuat, antara lain:
- **Routing dan addressing:** mengatur pengalamatan serta jalur komunikasi.
- **Access control:** membatasi siapa atau perangkat apa yang boleh mengakses sumber daya.
- **Segmentation:** memisahkan jaringan menjadi bagian-bagian yang lebih terkontrol.
- **Authentication:** memverifikasi identitas pengguna atau perangkat.
- **Logging dan monitoring:** mencatat aktivitas dan memantau kondisi jaringan.

Jaringan WAN yang terbuka atau dikelola dengan buruk dapat membuat banyak sistem terekspos sekaligus.

## 7. Model Berbagi Data

Cara perangkat berbagi data memengaruhi performa, kemudahan pengelolaan, dan keamanan.

![Perbandingan model komunikasi jaringan](../images/model-komunikasi.png)

### 7.1 Peer-to-Peer (P2P)

Pada model **Peer-to-Peer**, perangkat berkomunikasi langsung tanpa server pusat.

Contoh:
- Transfer file melalui Bluetooth.
- LAN gaming.
- Berbagi dokumen secara lokal.

**Keterbatasan:** membagikan data yang sama ke banyak penerima dapat menjadi tidak efisien, kecuali menggunakan protokol P2P khusus atau teknik multicast.

### 7.2 Client-Server

Pada model **Client-Server**:
- **Server** menyimpan data dan menyediakan layanan.
- **Client** (komputer, ponsel, atau smart TV) meminta layanan dari server.

Model ini efisien untuk skala besar: data dapat diunggah sekali lalu diunduh oleh banyak client.

**Trade-off:** server dapat menjadi *single point of failure*. Risiko ini dapat dikurangi dengan:
- Redundancy
- Load balancing
- Failover

Contoh yang disebut dalam materi:
- Netflix dan YouTube menggunakan server pusat serta CDN untuk melayani banyak pengguna.
- Layanan konferensi video seperti Zoom dapat meneruskan atau menggabungkan stream melalui server.

### 7.3 Hybrid

Sebagian besar sistem nyata dapat menggabungkan kedua model. Contohnya, video dikirim dari server pusat, sementara perangkat dalam LAN yang sama berbagi file secara P2P.

## 8. Kaitan dengan DevOps, Cloud, dan SRE

Bagian ini merupakan **penerapan praktis dari konsep lesson**, bukan kutipan langsung dari materi KodeKloud.

| Konsep | Kaitan dengan pekerjaan |
|---|---|
| LAN / WLAN | Memahami konektivitas perangkat dalam kantor, lab, dan lingkungan lokal. |
| WAN | Memahami koneksi antar lokasi, jaringan perusahaan, dan konektivitas ke cloud. |
| Latency | Membantu menganalisis aplikasi yang lambat ketika layanan berada di lokasi atau jaringan berbeda. |
| Segmentation dan access control | Menjadi dasar pembatasan akses antarbagian jaringan dan perlindungan workload. |
| Client-Server | Membantu memahami pola umum aplikasi: client mengirim request ke service/server. |
| Redundancy, load balancing, failover | Berkaitan dengan upaya mengurangi dampak kegagalan server dan menjaga ketersediaan layanan. |
| Logging dan monitoring | Membantu mendeteksi gangguan dan memahami kondisi jaringan. |

## 9. Poin yang Wajib Diingat

1. Network menghubungkan perangkat agar dapat berbagi data, layanan, dan sumber daya.
2. Network lokal tidak membutuhkan koneksi Internet agar perangkat dapat saling berkomunikasi.
3. Urutan skala yang dibahas: **PAN → LAN/WLAN → WAN → Internet**.
4. WLAN adalah LAN yang menggunakan Wi-Fi.
5. WAN menghubungkan jaringan yang berjauhan dan umumnya menambah latency, biaya, serta kompleksitas.
6. P2P tidak memerlukan server pusat; Client-Server menggunakan server untuk menyediakan layanan.
7. Model Client-Server dapat menghadapi single point of failure, sehingga redundancy, load balancing, dan failover menjadi strategi mitigasi.
8. Sistem nyata dapat menggunakan pendekatan hybrid.

## 10. Knowledge Check

Coba jawab sebelum melihat kunci jawaban.

1. Apakah dua komputer dalam LAN tetap dapat berkomunikasi ketika koneksi Internet terputus? Jelaskan.
2. Apa perbedaan LAN dan WLAN?
3. Mengapa WAN umumnya memiliki latency lebih tinggi daripada LAN?
4. Apa perbedaan utama Peer-to-Peer dan Client-Server?
5. Apa risiko utama model Client-Server dan bagaimana cara menguranginya?
6. Mengapa jaringan yang lebih besar membutuhkan segmentation, authentication, logging, dan monitoring?

<details>
<summary><strong>Kunci jawaban</strong></summary>

1. Ya. LAN dapat beroperasi secara lokal tanpa Internet.
2. LAN dapat menggunakan kabel atau wireless, sedangkan WLAN secara khusus menggunakan Wi-Fi.
3. Karena komunikasi jarak jauh umumnya melewati lebih banyak router dan jalur fisik.
4. P2P menghubungkan perangkat secara langsung tanpa server pusat; Client-Server menggunakan server untuk menyediakan layanan kepada client.
5. Server dapat menjadi single point of failure. Redundancy, load balancing, dan failover dapat membantu mengurangi risiko tersebut.
6. Karena semakin banyak perangkat dan semakin luas jangkauan jaringan meningkatkan paparan risiko keamanan dan privasi.

</details>

## 11. Referensi

- KodeKloud — *Network Definition Types*.
- [Cloudflare — What is a LAN?](https://www.cloudflare.com/learning/ddos/glossary/local-area-network-lan/)
- [Cisco — What is a WAN?](https://www.cisco.com/c/en/us/solutions/enterprise-networks/what-is-a-wan.html)
- [Wikipedia — Peer-to-peer](https://en.wikipedia.org/wiki/Peer-to-peer)
- [Wikipedia — Client–server model](https://en.wikipedia.org/wiki/Client–server_model)

---

**Selesai — Lesson 01: Network Definition Types.**
