
# THEORY: Configure Packet Filtering Firewall

## 1. Course Information

- **Course:** Linux Foundation Certified System Administrator (LFCS)
- **Category:** Linux Security / Networking
- **Topic:** Configure Packet Filtering Firewall
- **Level:** Beginner - Intermediate
- **Environment:** Ubuntu Server
- **Main Tool:** UFW (Uncomplicated Firewall)
- **Status:** Ready for Study

---

## 2. Overview

Firewall adalah mekanisme keamanan yang mengontrol network traffic yang masuk dan keluar dari server.

Firewall bertindak sebagai penghalang antara server dan jaringan eksternal.

Tujuannya adalah mencegah network traffic yang tidak diinginkan mencapai server.

### Contoh penggunaan

Misalnya, attacker mengirimkan malicious network packet untuk mengeksploitasi SSH daemon.

Tanpa packet filtering firewall, packet tersebut dapat mencapai SSH daemon dan berpotensi mengeksploitasi kerentanan service.

Dengan firewall, packet dapat diperiksa dan ditolak sebelum mencapai SSH daemon.

### Jenis Firewall

**1. Application Firewall**

Memantau aplikasi tertentu dan menentukan apakah aplikasi tersebut boleh menerima atau mengirim traffic.

**2. Packet Filtering Firewall**

Memeriksa network packets dan menentukan apakah traffic boleh diteruskan atau ditolak.

Materi ini berfokus pada packet filtering firewall di Linux.

---

## 3. Introduction to UFW

UFW merupakan singkatan dari **Uncomplicated Firewall**.

UFW adalah tool yang mempermudah konfigurasi packet filtering rules pada Ubuntu.

Secara default, UFW dalam kondisi disabled.

### 3.1 Check Firewall Status

```bash
sudo ufw status
```

Contoh output:

```text
Status: inactive
```

Artinya firewall belum aktif.

### 3.2 UFW Whitelist Approach

UFW menggunakan pendekatan whitelist untuk incoming traffic.

Artinya:

- Traffic yang secara eksplisit diizinkan dapat masuk.
- Traffic lainnya akan diblokir berdasarkan default policy.

Sebelum mengaktifkan UFW pada remote server, pastikan SSH sudah diizinkan.

### 3.3 Allow SSH Traffic

SSH secara default menggunakan TCP port 22.

```bash
sudo ufw allow 22
```

Command tersebut membuat rule untuk mengizinkan traffic pada port 22.

Jika ingin menentukan protokol secara eksplisit:

```bash
sudo ufw allow 22/tcp
```

### 3.4 Enable UFW

```bash
sudo ufw enable
```

UFW dapat memberikan peringatan bahwa koneksi SSH yang sedang aktif mungkin terganggu.

Pastikan SSH allow rule sudah benar sebelum mengaktifkan firewall.

### 3.5 Check Detailed Status

```bash
sudo ufw status verbose
```

Informasi yang ditampilkan meliputi:

- Firewall status.
- Active rules.
- Default incoming policy.
- Default outgoing policy.
- Routed traffic policy.

Default policies pada contoh materi:

| Traffic | Default Policy |
|---|---|
| Incoming | Deny |
| Outgoing | Allow |
| Routed | Deny |

---

## 4. Understanding UFW Rules

Firewall rules menentukan traffic yang boleh masuk atau keluar dari server.

Contoh rule:

```bash
sudo ufw allow 22
```

Artinya mengizinkan traffic pada port 22.

UFW dapat membuat rule berdasarkan:

- Port.
- Protocol.
- Source IP address.
- Destination IP address.
- Network interface.
- Traffic direction.

Jika informasi tertentu tidak ditentukan, UFW menggunakan nilai default untuk bagian tersebut.

---

## 5. Restricting SSH Access by IP Address

Dalam production environment, SSH sebaiknya tidak selalu terbuka untuk semua IP address.

Misalnya, administrator hanya ingin mengizinkan SSH dari:

```text
10.0.0.192
```

### 5.1 Allow SSH from Specific IP

```bash
sudo ufw allow from 10.0.0.192 to any port 22
```

Penjelasan:

| Parameter | Meaning |
|---|---|
| `allow` | Mengizinkan traffic |
| `from` | Source IP address |
| `10.0.0.192` | IP sumber |
| `to` | Destination |
| `any` | Semua IP/interface tujuan pada server |
| `port 22` | SSH port |

### 5.2 Display Numbered Rules

```bash
sudo ufw status numbered
```

Contoh:

```text
Status: active

To       Action    From
[1] 22   ALLOW IN  Anywhere
[2] 22   ALLOW IN  10.0.0.192
[3] 22   ALLOW IN  Anywhere (v6)
```

Masalahnya adalah rule pertama masih mengizinkan semua IP.

Rule kedua yang membatasi IP tidak memberikan pembatasan efektif selama rule umum tersebut masih berlaku lebih dahulu.

### 5.3 Delete Rule by Number

```bash
sudo ufw delete 1
```

UFW akan meminta konfirmasi.

Perhatikan bahwa nomor rule dapat berubah setelah penghapusan.

### 5.4 Delete Rule by Specification

Alternatifnya:

```bash
sudo ufw delete allow 22
```

Command tersebut menghapus rule berdasarkan spesifikasinya.

Jika rule tidak ditemukan, UFW akan memberikan pesan bahwa rule tidak tersedia.

---

## 6. Allow Traffic from an IP Range

Selain satu IP address, UFW dapat mengizinkan satu subnet.

Contoh subnet:

```text
10.0.0.0/24
```

### 6.1 Allow SSH from Subnet

```bash
sudo ufw allow from 10.0.0.0/24 to any port 22
```

Rule ini mengizinkan koneksi SSH dari jaringan:

```text
10.0.0.0 - 10.0.0.255
```

### 6.2 Understanding CIDR

`/24` menunjukkan panjang network prefix.

Contoh:

```text
10.0.0.0/24
```

Digunakan untuk mengidentifikasi jaringan yang memiliki alamat IPv4 dalam rentang tersebut.

---

## 7. Allow a Network Range but Exclude Specific IPs

Skenario:

Administrator ingin mengizinkan seluruh jaringan:

```text
10.0.0.0/24
```

Tetapi ingin memblokir:

```text
10.0.0.37
```

### 7.1 Add Allow Rule

```bash
sudo ufw allow from 10.0.0.0/24
```

### 7.2 Add Deny Rule

```bash
sudo ufw deny from 10.0.0.37
```

### 7.3 Understanding Rule Order

Contoh:

```text
[1] Anywhere ALLOW IN 10.0.0.0/24
[2] Anywhere DENY IN  10.0.0.37
```

Masalahnya:

IP `10.0.0.37` termasuk dalam subnet `10.0.0.0/24`.

Karena rule allow diproses lebih dahulu, traffic dapat diizinkan sebelum mencapai deny rule.

### 7.4 Insert Deny Rule at the Top

Hapus deny rule lama jika diperlukan, kemudian masukkan deny rule sebagai rule pertama:

```bash
sudo ufw insert 1 deny from 10.0.0.37
```

Periksa kembali:

```bash
sudo ufw status numbered
```

Contoh:

```text
[1] Anywhere DENY IN  10.0.0.37
[2] Anywhere ALLOW IN 10.0.0.0/24
```

Dengan posisi tersebut, traffic dari `10.0.0.37` akan ditolak terlebih dahulu.

### Important Concept: Rule Order

Firewall rules diproses berdasarkan urutan.

Rule yang cocok dan diproses lebih dahulu menentukan tindakan terhadap traffic tersebut.

Karena itu, urutan rule merupakan bagian penting dari firewall configuration.

---

## 8. Blocking Outgoing Traffic on a Specific Interface

UFW juga dapat mengontrol outgoing traffic.

Contoh server memiliki beberapa interfaces:

- Satu interface untuk Internet.
- Satu interface untuk internal network.

Misalnya interface yang digunakan adalah:

```text
enp0s3
```

### 8.1 Test External Connectivity

```bash
ping -c 4 8.8.8.8
```

Command tersebut mengirim empat ICMP echo requests ke Google DNS.

### 8.2 Block Outgoing Traffic

```bash
sudo ufw deny out on enp0s3 to 8.8.8.8
```

Artinya menolak outgoing traffic melalui interface `enp0s3` menuju IP `8.8.8.8`.

### 8.3 Test Again

```bash
ping -c 4 8.8.8.8
```

Jika rule bekerja dan tidak ada jalur alternatif, ping seharusnya gagal.

### 8.4 Understanding Incoming and Outgoing Direction

Untuk incoming traffic:

- `from`: IP sumber eksternal.
- `to`: IP tujuan pada server.

Untuk outgoing traffic:

- `from`: IP sumber pada server.
- `to`: IP tujuan eksternal.

Perbedaan ini penting ketika membuat firewall rules.

---

## 9. Building Complex UFW Rules

UFW memungkinkan pembuatan rules dengan detail lebih spesifik.

Kita dapat menentukan:

- Direction.
- Network interface.
- Source IP.
- Destination IP.
- Port.
- Protocol.

### 9.1 Inspect IP Configuration

```bash
ip a
```

Contoh konfigurasi dari materi:

```text
enp0s3:
inet 10.0.0.100/24
```

Server menggunakan IP:

```text
10.0.0.100
```

### 9.2 Allow Incoming TCP Traffic

Skenario:

Mengizinkan koneksi TCP dari:

```text
Source:      10.0.0.192
Destination: 10.0.0.100
Interface:   enp0s3
Protocol:    TCP
Port:        80
```

Command:

```bash
sudo ufw allow in on enp0s3 from 10.0.0.192 to 10.0.0.100 port 80 proto tcp
```

Penjelasan:

| Parameter | Meaning |
|---|---|
| `allow` | Mengizinkan traffic |
| `in` | Incoming traffic |
| `on enp0s3` | Interface yang digunakan |
| `from` | Source IP |
| `to` | Destination IP |
| `port 80` | Destination port |
| `proto tcp` | TCP protocol |

### 9.3 Allow Outgoing TCP Traffic

Untuk outgoing traffic, source dan destination dibalik.

```bash
sudo ufw allow out on enp0s3 from 10.0.0.100 to 10.0.0.192 port 80 proto tcp
```

Dalam outgoing rule:

- Source adalah server.
- Destination adalah perangkat tujuan.

### 9.4 Verify All Rules

```bash
sudo ufw status numbered
```

Contoh hasil:

```text
[1] Anywhere DENY IN 10.0.0.37
[2] Anywhere ALLOW IN 10.0.0.0/24
[3] 8.8.8.8 DENY OUT Anywhere on enp0s3
[4] 10.0.0.100 80/tcp ALLOW IN 10.0.0.192
[5] 10.0.0.192 80/tcp ALLOW OUT 10.0.0.100
```

---

## 10. Important UFW Commands

| Command | Function |
|---|---|
| `sudo ufw status` | Memeriksa firewall status |
| `sudo ufw status verbose` | Melihat detail firewall |
| `sudo ufw status numbered` | Menampilkan rules bernomor |
| `sudo ufw allow 22` | Mengizinkan port 22 |
| `sudo ufw allow 22/tcp` | Mengizinkan TCP port 22 |
| `sudo ufw deny 22` | Menolak port 22 |
| `sudo ufw allow from IP` | Mengizinkan source IP |
| `sudo ufw delete 1` | Menghapus rule nomor 1 |
| `sudo ufw delete allow 22` | Menghapus rule berdasarkan spesifikasi |
| `sudo ufw insert 1 deny from IP` | Memasukkan deny rule di posisi pertama |
| `sudo ufw enable` | Mengaktifkan firewall |
| `sudo ufw disable` | Menonaktifkan firewall |
| `sudo ufw --help` | Melihat bantuan UFW |

---

## 11. Production Relevance

### Linux System Administrator

- Mengamankan server Linux.
- Mengontrol incoming dan outgoing traffic.
- Membatasi akses SSH.
- Mengelola firewall rules.

### DevOps Engineer

- Mengamankan application servers.
- Mengontrol akses aplikasi berdasarkan port.
- Mengatur komunikasi antarkomponen.

### Cloud Engineer

- Mengelola host-level firewall pada VM.
- Membatasi akses dari IP tertentu.
- Memahami perbedaan host firewall dan cloud network firewall.

### SRE

- Melakukan network security troubleshooting.
- Menginvestigasi koneksi yang diblokir.
- Memastikan firewall rules tidak mengganggu availability.

---

## 12. Important Security Practices

1. Jangan mengaktifkan UFW sebelum memastikan SSH access rule tersedia pada remote server.
2. Hindari membuka semua port tanpa kebutuhan.
3. Batasi akses administratif berdasarkan source IP jika memungkinkan.
4. Periksa urutan firewall rules.
5. Pastikan incoming dan outgoing policies sesuai kebutuhan.
6. Gunakan interface yang benar ketika membuat rule spesifik.
7. Dokumentasikan setiap perubahan firewall.
8. Verifikasi konektivitas setelah perubahan.

**Catatan tambahan:** UFW adalah host-based firewall. Pada lingkungan cloud, firewall host seperti UFW dapat berjalan bersama network firewall milik provider, misalnya Security Groups atau Network ACLs.

---

## 13. Knowledge Check

Jawab pertanyaan berikut setelah mempelajari materi.

1. Apa fungsi firewall?
2. Apa perbedaan application firewall dan packet filtering firewall?
3. Apa kepanjangan UFW?
4. Bagaimana cara memeriksa status UFW?
5. Mengapa SSH rule harus dibuat sebelum mengaktifkan UFW?
6. Apa yang dimaksud whitelist approach?
7. Apa perbedaan incoming dan outgoing traffic?
8. Bagaimana cara mengizinkan SSH dari satu IP?
9. Apa fungsi `ufw status numbered`?
10. Bagaimana cara menghapus rule berdasarkan nomor?
11. Mengapa rule order penting?
12. Apa fungsi `ufw insert 1`?
13. Bagaimana cara mengizinkan traffic dari satu subnet?
14. Bagaimana cara mengecualikan satu IP dari subnet yang diizinkan?
15. Bagaimana cara memblokir outgoing traffic melalui interface tertentu?
16. Apa fungsi parameter `in` dan `out`?
17. Apa fungsi parameter `from` dan `to`?
18. Bagaimana cara membuat rule TCP untuk port 80?
19. Mengapa firewall rules harus diverifikasi setelah perubahan?

---

## 14. Summary

Hal utama yang harus dikuasai dari lesson ini:

1. UFW digunakan untuk mengelola packet filtering firewall di Ubuntu.
2. UFW secara default disabled.
3. SSH harus diizinkan sebelum UFW diaktifkan pada remote server.
4. Firewall rules dapat membatasi source IP, subnet, port, protocol, dan interface.
5. Rule order memengaruhi keputusan firewall.
6. `ufw insert` dapat digunakan untuk menempatkan rule pada urutan tertentu.
7. UFW dapat mengontrol incoming dan outgoing traffic.
8. `ufw status numbered` digunakan untuk memeriksa rule secara berurutan.

**Status:** Theory - Ready for Study.
