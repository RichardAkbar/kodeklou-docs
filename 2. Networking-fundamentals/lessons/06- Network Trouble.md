# Lesson 06 — Network Troubleshooting

## 1. Tujuan Pembelajaran

Materi ini membahas cara melakukan troubleshooting konektivitas jaringan secara sistematis, dimulai dari pemeriksaan fisik hingga pemeriksaan DNS dan jalur paket. Prinsip utamanya adalah **mulai dari pemeriksaan paling sederhana, lalu naik bertahap**.

## 2. Prinsip Troubleshooting: Bottom-Up

Ketika koneksi bermasalah, periksa lapisan dari bawah ke atas. Jangan langsung menyimpulkan bahwa Internet atau ISP bermasalah sebelum memeriksa koneksi lokal.

| Tahap | Hal yang diperiksa | Perintah / alat |
|---|---|---|
| Physical | Daya, kabel, Wi-Fi, Airplane Mode, kekuatan sinyal | GUI / pemeriksaan perangkat |
| Link / Local Network | Apakah perangkat dapat menjangkau router? | `ping <router_ip>` |
| Network / Routing | Apakah perangkat dapat menjangkau IP publik? | `ping 8.8.8.8` |
| Application / DNS | Apakah hostname dapat diterjemahkan menjadi IP? | `ping google.com`, `nslookup`, `dig` |
| Path Analysis | Bagaimana jalur paket dan di hop mana terjadi keterlambatan/gangguan? | `traceroute`, `tracert` |

![Alur troubleshooting jaringan](../images/alur-network-troubleshooting.png)

## 3. Pemeriksaan Physical Layer

Mulai dengan pertanyaan sederhana:

- Apakah ikon Wi-Fi menunjukkan perangkat terhubung?
- Apakah Airplane Mode sudah dinonaktifkan?
- Apakah kabel jaringan terpasang dengan benar?
- Apakah router mendapatkan daya dan menyala?
- Apakah perangkat lain pada jaringan yang sama dapat mengakses Internet?

Interpretasi awal:

- Jika perangkat lain dapat terhubung, masalah kemungkinan berada pada perangkat yang sedang diperiksa.
- Jika semua perangkat tidak dapat terhubung, periksa router dan koneksi ISP.
- Coba restart komputer. Jika diperlukan, cabut daya router selama sekitar 10 detik, lalu sambungkan kembali.

Restart merupakan langkah awal sederhana, bukan pengganti diagnosis.

## 4. Memeriksa Koneksi ke Router

Gunakan `ping` ke alamat IP router atau Default Gateway. Contoh:

```bash
ping 192.168.0.1
```

Jika router memberikan reply, koneksi lokal perangkat ke router kemungkinan berfungsi. Output `ping` memperlihatkan waktu round-trip setiap paket. Ringkasan ketika perintah dihentikan dengan `Ctrl+C` dapat menunjukkan jumlah paket terkirim/diterima, packet loss, dan variasi latency.

Jika tidak ada reply, periksa Wi-Fi, kabel, network adapter, konfigurasi IP, dan router. Kegagalan ping saja tidak selalu membuktikan perangkat fisik rusak karena ICMP dapat dibatasi oleh konfigurasi jaringan.

## 5. Memeriksa Konfigurasi IP dan DHCP

Pastikan perangkat memiliki konfigurasi yang sesuai:

- IP address private, misalnya `192.168.x.x`, `10.x.x.x`, atau `172.16.x.x` sampai `172.31.x.x`.
- Default Gateway / Router, misalnya `192.168.0.1`.
- Konfigurasi diperoleh otomatis melalui DHCP atau diatur secara manual.

Perintah untuk melihat konfigurasi:

```powershell
ipconfig
```

```bash
ifconfig
ip addr
```

`ipconfig` digunakan pada Windows. `ifconfig` atau `ip addr` dapat digunakan pada macOS/Linux (ketersediaan `ifconfig` bergantung pada sistem).

Jika alamat perangkat berada pada rentang `169.254.x.x` (APIPA), perangkat tidak memperoleh alamat IP dari DHCP. Periksa koneksi lokal dan layanan/konfigurasi DHCP.

## 6. Menguji Koneksi ke Internet melalui IP Publik

Jika router dapat dijangkau dan konfigurasi IP tampak benar, uji alamat IP publik:

```bash
ping 8.8.8.8
```

Alamat `8.8.8.8` adalah contoh IP DNS publik Google. Pengujian dengan IP langsung membantu memeriksa konektivitas/routing tanpa bergantung pada DNS.

- Jika berhasil, perangkat memiliki jalur konektivitas ke alamat tersebut di luar jaringan lokal.
- Jika gagal, kemungkinan masalah berada pada jalur router ke ISP atau jaringan upstream.

Catatan: beberapa jaringan atau host memblokir ICMP. Karena itu, kegagalan `ping` bukan bukti mutlak bahwa seluruh akses Internet terputus.

## 7. Memeriksa DNS

Jika akses melalui IP berhasil tetapi hostname tidak dapat di-resolve, DNS patut dicurigai.

Contoh:

```bash
ping google.com
nslookup google.com
dig google.com
```

Jika muncul pesan seperti `cannot resolve` atau `Unknown host`, periksa alamat DNS server pada konfigurasi jaringan. Materi menyebut dua resolver publik sebagai contoh:

- `8.8.8.8` — Google Public DNS.
- `1.1.1.1` — Cloudflare DNS.

Alternatifnya, gunakan router sebagai DNS resolver/forwarder jika router dikonfigurasi untuk meneruskan permintaan DNS ke ISP atau resolver publik. Setelah perubahan, ulangi lookup untuk memastikan hostname berhasil di-resolve.

## 8. Melihat Jalur Paket dengan Traceroute

Gunakan:

```bash
traceroute google.com
```

Pada Windows:

```powershell
tracert google.com
```

`traceroute` / `tracert` menampilkan hop demi hop antara perangkat dan tujuan. Hasilnya membantu memperkirakan bagian jalur yang mengalami keterlambatan atau tidak memberikan respons.

**Penting:** tanda `*` pada satu hop tidak selalu berarti jaringan rusak. Router perantara dapat dikonfigurasi untuk tidak merespons ICMP atau pesan TTL-expired.

## 9. Referensi Perintah

| Perintah | Platform | Kegunaan |
|---|---|---|
| `ping <ip\|host>` | Semua platform umum | Menguji reachability dan mengukur latency |
| `ipconfig` | Windows | Melihat konfigurasi interface dan gateway |
| `ifconfig` / `ip addr` | macOS / Linux | Melihat interface dan alamat IP |
| `nslookup <host>` | Umum | Menguji DNS lookup |
| `dig <host>` | Umumnya Linux / macOS | Menguji DNS dan melihat detail jawaban |
| `traceroute <dest>` | macOS / Linux | Melihat jalur hop demi hop |
| `tracert <dest>` | Windows | Melihat jalur hop demi hop |

## 10. Studi Kasus dari Materi

### Kasus A — DNS bermasalah

**Gejala:** Browser tidak dapat membuka halaman, tetapi Wi-Fi terhubung dan perangkat lain berfungsi.

Urutan pemeriksaan:

1. Wi-Fi aktif, sinyal baik, dan perangkat lain online.
2. `ping` ke router berhasil — koneksi lokal berfungsi.
3. Perangkat memiliki IP `192.168.0.148` dan router `192.168.0.1` — konfigurasi tampak masuk akal.
4. `ping 8.8.8.8` berhasil — konektivitas ke Internet melalui IP tersedia.
5. `ping google.com` gagal dengan pesan tidak dapat me-resolve hostname — indikasi masalah DNS.

**Perbaikan dalam contoh materi:** ubah DNS ke resolver yang diketahui, misalnya `8.8.8.8`, atau gunakan router sebagai DNS forwarder. Ulangi DNS lookup setelah perubahan.

### Kasus B — DHCP / konfigurasi IP keliru

**Gejala:** Wi-Fi menunjukkan connected, perangkat lain online, tetapi perangkat tidak dapat menjangkau router.

1. `ping 192.168.0.1` tidak mendapatkan reply.
2. Periksa konfigurasi IP dan gateway; bisa jadi IP atau gateway diatur manual ke jaringan yang salah.
3. Ubah konfigurasi interface kembali ke DHCP / automatic configuration.
4. Perangkat meminta IP, gateway, dan DNS yang sesuai dari router.
5. Ulangi `ping 192.168.0.1` untuk memverifikasi koneksi lokal.

![Diagnosis DNS dan DHCP](../images/diagnosis-dns-dhcp.png)

## 11. Relevansi untuk DevOps, Cloud, dan SRE

Pola troubleshooting ini berguna ketika mendiagnosis:

- VM atau server yang tidak dapat menjangkau gateway atau layanan lain.
- Workload/container yang gagal mengakses endpoint karena DNS resolution.
- Node yang memiliki konfigurasi IP, route, atau gateway yang keliru.
- Gangguan konektivitas yang perlu dilokalisasi antara host, jaringan lokal, ISP, dan tujuan.
- Latency atau packet loss yang perlu ditelusuri melalui pengujian berulang dan analisis jalur.

Urutan praktis yang dapat diingat: **periksa interface dan koneksi lokal → gateway → konektivitas IP eksternal → DNS → jalur hop**. Sesuaikan perintah dengan sistem operasi dan kebijakan jaringan yang digunakan.

## 12. Knowledge Check

**Pertanyaan:** Pernyataan manakah yang benar?

A. `ping google.com` yang berhasil membuktikan DNS server bermasalah.  
B. Jika ping ke router gagal, masalah pasti berasal dari ISP.  
C. `traceroute` menunjukkan perjalanan paket melalui jaringan secara hop demi hop.  
D. IP `169.254.x.x` berarti router pasti tidak terhubung dengan benar.

**Jawaban: C.** `traceroute` memperlihatkan jalur hop demi hop. Jawaban lainnya tidak tepat: keberhasilan ping hostname menunjukkan lookup berhasil untuk pengujian tersebut; kegagalan ping router lebih mengarah ke pemeriksaan lokal; dan alamat APIPA menunjukkan perangkat tidak memperoleh alamat melalui DHCP, bukan bukti pasti bahwa router tidak terhubung.

## 13. Catatan Terminologi

Dokumentasi KodeKloud menempatkan pengujian `ping 8.8.8.8` pada tahap **Network / Routing** dalam tabel troubleshooting. Pada salah satu bagian transkrip video, istilah “transport layer” terdengar digunakan untuk pengujian tersebut. Untuk konsistensi dengan tabel dokumentasi dan fungsi pengujian IP/routing, catatan repository ini mengikuti pengelompokan **Network / Routing**.

---

**Sumber utama:** KodeKloud — *Networks and Communications, Applied Networking: Network Troubleshooting* (dokumentasi dan transkrip video yang dipelajari).
