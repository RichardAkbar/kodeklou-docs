
# Theory: Port Redirection and Network Address Translation (NAT)

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Networking  
> **Level:** Beginner – Intermediate  
> **Topic:** Port Redirection and Network Address Translation (NAT)  
> **Environment:** Linux / Ubuntu / KodeKloud Playground  
> **Tools:** Linux, Netfilter, iptables, nftables, UFW, sysctl  
> **Estimated Duration:** 60–90 minutes  
> **Status:** Not Started

---

## 1. Learning Overview

Pada materi ini, kita akan mempelajari Port Redirection dan Network Address Translation (NAT) pada Linux.

Kedua teknik ini digunakan untuk mengatur bagaimana network traffic diteruskan dari satu jaringan menuju jaringan lainnya, khususnya ketika server internal berada di belakang public-facing server atau firewall.

Kita akan mempelajari bagaimana Linux mengubah informasi source dan destination IP address pada network packet, serta bagaimana packet diteruskan menuju server yang tepat.

Materi ini juga membahas penggunaan Netfilter, iptables, nftables, dan konfigurasi IP Forwarding.

Setelah mempelajari teori, kita akan memahami bagaimana membangun konfigurasi port forwarding dan NAT menggunakan Linux.

## 2. Learning Objectives

Setelah menyelesaikan materi ini, diharapkan mampu:

1. Memahami konsep Port Redirection dan Port Forwarding.
2. Memahami konsep Network Address Translation (NAT).
3. Menjelaskan perbedaan DNAT dan Masquerading.
4. Memahami fungsi IP Forwarding pada Linux.
5. Mengaktifkan IP Forwarding menggunakan sysctl.
6. Memahami Netfilter framework.
7. Memahami struktur Tables dan Chains pada iptables.
8. Membuat Port Redirection menggunakan iptables.
9. Mengonfigurasi Masquerading untuk mengatur source IP.
10. Memeriksa NAT rules menggunakan iptables dan nftables.
11. Memahami cara menyimpan firewall rules secara persistent.
12. Memahami pembatasan packet forwarding menggunakan UFW.

## 3. Understanding Port Redirection

### 3.1 What is Port Redirection?

Port Redirection atau Port Forwarding adalah teknik untuk meneruskan incoming network connection dari satu port menuju server atau port lain.

Teknik ini digunakan ketika beberapa server berada di dalam private network dan tidak dapat diakses secara langsung dari Internet.

Sebuah public-facing server dapat digunakan sebagai perantara antara Internet dan private network.

Contoh:

- Incoming connection pada port 80 diteruskan ke Server 1.
- Incoming connection pada port 993 diteruskan ke Server 2.
- Incoming connection pada port 3306 diteruskan ke Server 3.

Dengan Port Redirection, public server dapat menentukan server internal mana yang harus menangani setiap koneksi berdasarkan port tujuan.

### 3.2 Port Redirection Architecture

Contoh arsitektur:

```text
                  INTERNET
                      |
                      |
               PUBLIC SERVER
                      |
             PORT REDIRECTION
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Port 80     Port 993    Port 3306
          |           |           |
          v           v           v
       Server 1    Server 2    Server 3
       Web Server  Mail Server Database
          |           |           |
          +-----------+-----------+
                 PRIVATE NETWORK
```

## 4. Understanding Network Address Translation (NAT)

### 4.1 What is NAT?

Network Address Translation (NAT) adalah teknik untuk mengubah informasi alamat IP pada network packet ketika melewati network device.

Setiap IPv4 packet memiliki informasi penting seperti:

- Source IP Address
- Destination IP Address
- Source Port
- Destination Port
- Data Payload

Source IP menunjukkan perangkat yang mengirim packet, sedangkan Destination IP menunjukkan perangkat yang menjadi tujuan packet.

Informasi tersebut membantu network device menentukan ke mana packet harus diteruskan dan bagaimana response dapat dikembalikan.

### 4.2 NAT Scenario

Misalkan terdapat tiga perangkat:

| Device | IP Address |
|---|---|
| External Client | 203.0.113.1 |
| Public Server | 1.2.3.4 |
| Private Server | 10.0.0.5 |

Ketika External Client mengirim request ke Public Server:

1. Client mengirim packet menuju 1.2.3.4.
2. Public Server menerima packet pada port 80.
3. Public Server mengubah Destination IP menjadi 10.0.0.5.
4. Packet diteruskan menuju Private Server.

Masalah dapat terjadi ketika Private Server mengirim response langsung menuju External Client.

Private Server mungkin tidak memiliki jalur routing yang sesuai untuk mencapai External Client.

### 4.3 Masquerading

Untuk mengatasi masalah tersebut, Public Server dapat mengubah Source IP Address menjadi alamat IP miliknya sendiri.

Proses ini disebut Masquerading.

Dengan demikian, Private Server menganggap packet berasal dari Public Server dan mengirim response kembali melalui Public Server.

Masquerading merupakan teknik Source NAT yang menggunakan alamat IP interface keluar secara dinamis.

Contoh penggunaan:

- Home router.
- Linux gateway.
- Private network yang membutuhkan akses Internet.
- Server yang meneruskan traffic dari jaringan internal.

## 5. Difference Between DNAT and Masquerading

DNAT dan Masquerading merupakan teknik NAT yang memiliki fungsi berbeda.

| Aspect | DNAT | Masquerading |
|---|---|---|
| Full Name | Destination NAT | Source NAT |
| Address Changed | Destination IP | Source IP |
| Purpose | Mengarahkan packet ke server tujuan | Mengubah source IP secara dinamis |
| Common Chain | PREROUTING | POSTROUTING |
| Example | Port Forwarding | Shared Internet Access |

### DNAT

Destination NAT mengubah Destination IP Address atau port tujuan.

Contoh:

```text
Before DNAT:
Destination: 1.2.3.4:8080

After DNAT:
Destination: 192.168.0.5:80
```

### Masquerading

Masquerading mengubah Source IP Address menjadi alamat IP interface keluar.

Contoh:

```text
Before Masquerading:
Source: 10.0.0.9

After Masquerading:
Source: Public Server IP
```

## 6. IP Forwarding

### 6.1 What is IP Forwarding?

IP Forwarding adalah kemampuan Linux untuk meneruskan network packet dari satu network interface menuju network interface lainnya.

Fitur ini diperlukan ketika Linux digunakan sebagai router atau gateway.

Secara default, IP Forwarding biasanya dinonaktifkan.

### 6.2 Check IP Forwarding

Memeriksa IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Memeriksa IPv6 forwarding:

```bash
sysctl net.ipv6.conf.all.forwarding
```

Nilai konfigurasi:

| Value | Meaning |
|---|---|
| 0 | Forwarding Disabled |
| 1 | Forwarding Enabled |

### 6.3 Enable IP Forwarding

Pada Ubuntu, konfigurasi dapat dilakukan melalui:

```bash
sudo vim /etc/sysctl.d/99-sysctl.conf
```

Aktifkan konfigurasi IPv4:

```bash
net.ipv4.ip_forward=1
```

Untuk IPv6 jika diperlukan:

```bash
net.ipv6.conf.all.forwarding=1
```

Reload konfigurasi:

```bash
sudo sysctl --system
```

Verifikasi:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

## 7. Netfilter, iptables, and nftables

### 7.1 Netfilter

Netfilter adalah framework di dalam Linux kernel yang bertanggung jawab terhadap pemrosesan network packet.

Netfilter digunakan untuk:

- Packet Filtering.
- Network Address Translation.
- Packet Forwarding.
- Firewall Processing.

### 7.2 iptables

iptables adalah command-line utility yang digunakan untuk mengelola firewall dan NAT rules melalui Netfilter.

iptables masih banyak digunakan pada berbagai sistem Linux.

### 7.3 nftables

nftables merupakan framework dan utility modern untuk mengelola packet filtering dan NAT.

Pada beberapa distribusi Linux, iptables dapat menggunakan backend nftables melalui compatibility layer.

### 7.4 Comparison

| Component | Function |
|---|---|
| Netfilter | Framework pemrosesan packet pada Linux kernel |
| iptables | Utility untuk mengelola Netfilter rules |
| nftables | Framework dan utility modern untuk firewall dan NAT |

## 8. Understanding iptables Tables and Chains

iptables menggunakan dua struktur utama:

- Tables: Mengelompokkan rules berdasarkan tujuan.
- Chains: Menentukan tahap pemrosesan packet.

Pada konfigurasi NAT, dua chain yang penting adalah PREROUTING dan POSTROUTING.

### 8.1 PREROUTING

PREROUTING memproses packet yang baru diterima sebelum proses routing menentukan jalur berikutnya.

Chain ini digunakan pada contoh DNAT.

Alur:

```text
Incoming Packet
      |
      v
  PREROUTING
      |
      v
Destination NAT
      |
      v
 Routing Decision
```

### 8.2 POSTROUTING

POSTROUTING memproses packet setelah keputusan routing dibuat dan sebelum packet meninggalkan sistem.

Chain ini digunakan pada contoh Masquerading.

Alur:

```text
Routing Decision
      |
      v
 POSTROUTING
      |
      v
Source NAT
      |
      v
Outgoing Packet
```

### 8.3 Difference Between PREROUTING and POSTROUTING

| Chain | Packet Processing | Common Usage |
|---|---|---|
| PREROUTING | Sebelum routing | DNAT |
| POSTROUTING | Setelah keputusan routing | Masquerading |

## 9. Configure Port Redirection Using iptables

### 9.1 Network Scenario

Contoh konfigurasi berdasarkan materi:

| Component | Configuration |
|---|---|
| Incoming Network | 10.0.0.0/24 |
| Incoming Interface | enp1s0 |
| Outgoing Interface | enp6s0 |
| Incoming Port | 8080 |
| Destination Server | 192.168.0.5 |
| Destination Port | 80 |
| Protocol | TCP |

Tujuannya adalah meneruskan incoming TCP connection pada port 8080 menuju private server 192.168.0.5 port 80.

### 9.2 Inspect Network Interfaces

Periksa network interface:

```bash
ip a
```

Periksa routing table:

```bash
ip route
```

Informasi ini diperlukan untuk menentukan incoming dan outgoing interface yang benar.

### 9.3 Create DNAT Rule

Contoh command:

```bash
sudo iptables -t nat -A PREROUTING \
-i enp1s0 \
-s 10.0.0.0/24 \
-p tcp \
--dport 8080 \
-j DNAT \
--to-destination 192.168.0.5:80
```

Penjelasan parameter:

| Option | Function |
|---|---|
| -t nat | Menggunakan NAT table |
| -A | Append rule |
| PREROUTING | Chain sebelum routing |
| -i enp1s0 | Incoming interface |
| -s 10.0.0.0/24 | Source network |
| -p tcp | Protocol TCP |
| --dport 8080 | Destination port |
| -j DNAT | Menggunakan target DNAT |
| --to-destination | Menentukan IP dan port tujuan baru |

### 9.4 TCP and UDP

Untuk menggunakan UDP, ubah protocol:

```bash
-p udp
```

Jika layanan membutuhkan TCP dan UDP, buat rules terpisah untuk masing-masing protocol.

## 10. Configure Masquerading

Setelah DNAT dikonfigurasi, response dari Private Server perlu diarahkan kembali melalui Public Server.

Masquerading dapat digunakan untuk mengubah source IP secara dinamis.

### 10.1 Create Masquerading Rule

Contoh command:

```bash
sudo iptables -t nat -A POSTROUTING \
-s 10.0.0.0/24 \
-o enp6s0 \
-j MASQUERADE
```

Penjelasan:

| Option | Function |
|---|---|
| -t nat | Menggunakan NAT table |
| -A POSTROUTING | Menambahkan rule ke POSTROUTING |
| -s 10.0.0.0/24 | Membatasi source network |
| -o enp6s0 | Outgoing interface |
| -j MASQUERADE | Mengaktifkan Masquerading |

### 10.2 Network Flow

```text
External Client
      |
      v
Public Server
      |
      | DNAT
      v
Private Server
      |
      | Response
      v
Public Server
      |
      | Masquerading / NAT
      v
External Client
```

## 11. Understanding Network Interfaces

iptables menyediakan opsi untuk menentukan interface yang digunakan oleh packet.

### Input Interface (-i)

Digunakan untuk menentukan interface yang menerima packet.

Contoh:

```bash
-i enp1s0
```

### Output Interface (-o)

Digunakan untuk menentukan interface yang mengirim packet.

Contoh:

```bash
-o enp6s0
```

Perbandingan:

| Option | Meaning |
|---|---|
| -i | Input Interface |
| -o | Output Interface |

Pada contoh konfigurasi:

- PREROUTING menggunakan incoming interface.
- POSTROUTING menggunakan outgoing interface.

## 12. Inspect iptables NAT Rules

Untuk melihat NAT rules:

```bash
sudo iptables -t nat -L
```

Untuk melihat informasi lebih detail:

```bash
sudo iptables -t nat -L -n -v
```

Untuk menampilkan rules dalam format command:

```bash
sudo iptables -t nat -S
```

Chain yang perlu diperhatikan:

- PREROUTING
- POSTROUTING

## 13. Introduction to nftables

nftables merupakan alternatif modern untuk mengelola firewall dan NAT rules.

Untuk melihat konfigurasi nftables:

```bash
sudo nft list ruleset
```

Contoh konfigurasi:

```nft
table ip nat {
    chain PREROUTING {
        type nat hook prerouting priority dnat; policy accept;

        iifname "enp1s0" meta l4proto tcp \
        ip saddr 10.0.0.0/24 tcp dport 8080 \
        dnat to 192.168.0.5:80
    }

    chain POSTROUTING {
        type nat hook postrouting priority srcnat; policy accept;

        oifname "enp6s0" ip saddr 10.0.0.0/24 \
        masquerade
    }
}
```

Beberapa istilah penting:

| Keyword | Function |
|---|---|
| table ip nat | NAT table untuk IPv4 |
| PREROUTING | Chain sebelum routing |
| POSTROUTING | Chain setelah routing |
| iifname | Incoming interface |
| oifname | Outgoing interface |
| dnat | Destination NAT |
| masquerade | Source NAT dinamis |
| counter | Menghitung packet dan byte |

## 14. Persistent iptables Rules

Secara default, iptables rules yang dibuat melalui command line bersifat sementara dan dapat hilang setelah reboot.

Untuk menyimpan rules secara persistent pada Ubuntu, dokumentasi memperkenalkan package iptables-persistent.

### 14.1 Install Package

```bash
sudo apt install iptables-persistent
```

### 14.2 Save Rules

Setelah melakukan perubahan rules:

```bash
sudo netfilter-persistent save
```

Dengan persistence, konfigurasi rules dapat dipertahankan setelah sistem melakukan reboot.

## 15. Configure Forwarding with UFW

UFW merupakan utility firewall yang mempermudah pengelolaan firewall pada Ubuntu.

Secara default, UFW menolak packet forwarding.

Contoh konfigurasi dari materi:

```bash
sudo ufw allow 22
sudo ufw enable
sudo ufw route allow from 10.0.0.0/24 to 192.168.0.5
```

Penjelasan:

| Command | Function |
|---|---|
| ufw allow 22 | Mengizinkan SSH port 22 |
| ufw enable | Mengaktifkan UFW |
| ufw route allow | Mengizinkan traffic forwarding |

Untuk melihat manual:

```bash
man ufw-framework
```

**Security Note:**

Sebelum mengaktifkan UFW pada remote server, pastikan akses SSH sudah diizinkan menggunakan port yang benar dan tersedia jalur pemulihan.

## 16. Important Commands Reference

| Purpose | Command |
|---|---|
| Check IPv4 Forwarding | `sysctl net.ipv4.ip_forward` |
| Check IPv6 Forwarding | `sysctl net.ipv6.conf.all.forwarding` |
| Reload sysctl | `sudo sysctl --system` |
| Inspect Network Interface | `ip a` |
| Inspect Routing Table | `ip route` |
| List NAT Rules | `sudo iptables -t nat -L` |
| List Detailed NAT Rules | `sudo iptables -t nat -L -n -v` |
| List iptables Rules | `sudo iptables -t nat -S` |
| List nftables Rules | `sudo nft list ruleset` |
| Install Persistent Rules | `sudo apt install iptables-persistent` |
| Save Persistent Rules | `sudo netfilter-persistent save` |

## 17. Troubleshooting

| Problem | Possible Cause |
|---|---|
| Port forwarding tidak berfungsi | DNAT rule salah |
| Packet tidak diteruskan | IP Forwarding belum aktif |
| Connection masuk tetapi response gagal | Masquerading atau routing bermasalah |
| Rule tidak cocok dengan traffic | Source IP, protocol, port, atau interface salah |
| Rules hilang setelah reboot | Konfigurasi belum disimpan secara persistent |
| UFW memblokir forwarding | Route rules atau forwarding policy belum sesuai |

Hal penting saat troubleshooting:

1. Periksa network interface menggunakan `ip a`.
2. Periksa routing table menggunakan `ip route`.
3. Periksa IP Forwarding.
4. Periksa NAT rules.
5. Periksa firewall policy.
6. Periksa jalur request dan response.

## 18. Production Relevance

Konsep Port Redirection dan NAT digunakan dalam berbagai infrastruktur production.

### DevOps Engineer

- Memahami alur traffic menuju application server.
- Melakukan troubleshooting koneksi aplikasi.
- Memahami konfigurasi port forwarding.

### Cloud Engineer

- Memahami public dan private network.
- Memahami konsep NAT dan routing.
- Menghubungkan konsep Linux NAT dengan cloud networking.

### Site Reliability Engineer (SRE)

- Menganalisis masalah konektivitas.
- Memeriksa jalur request dan response.
- Memastikan konfigurasi jaringan tidak menyebabkan service unreachable.

### Real-World Use Cases

- Linux server sebagai network gateway.
- Port forwarding menuju private application server.
- Shared Internet access melalui NAT.
- Pengelolaan traffic antar-network interface.

## 19. Knowledge Check

Sebelum melanjutkan ke Lab, pastikan kamu mampu menjawab pertanyaan berikut:

1. Apa yang dimaksud dengan Port Redirection?
2. Apa fungsi Network Address Translation?
3. Apa perbedaan DNAT dan Masquerading?
4. Mengapa IP Forwarding diperlukan?
5. Apa fungsi Netfilter?
6. Apa perbedaan iptables dan nftables?
7. Apa perbedaan PREROUTING dan POSTROUTING?
8. Apa fungsi parameter `-i` dan `-o`?
9. Mengapa Masquerading diperlukan pada skenario NAT tertentu?
10. Mengapa iptables rules perlu disimpan secara persistent?

## 20. Theory Completion Checklist

- [ ] Memahami Port Redirection.
- [ ] Memahami Network Address Translation.
- [ ] Memahami DNAT.
- [ ] Memahami Masquerading.
- [ ] Memahami IP Forwarding.
- [ ] Memahami Netfilter.
- [ ] Memahami iptables Tables dan Chains.
- [ ] Memahami PREROUTING dan POSTROUTING.
- [ ] Memahami konfigurasi Port Redirection.
- [ ] Memahami konfigurasi Masquerading.
- [ ] Memahami nftables.
- [ ] Memahami persistent firewall rules.
- [ ] Memahami forwarding menggunakan UFW.
- [ ] Menyelesaikan Knowledge Check.

---

**Theory Status:** Not Started

**Next Step:** Setelah menyelesaikan teori, lanjutkan ke Hands-on Lab: Port Redirection and Network Address Translation (NAT).
