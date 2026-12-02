
# Lab: Configure IPv4 and IPv6 Networking and Hostname Resolution

> **Course:** Linux Foundation Certified System Administrator (LFCS)
>
> **Category:** Linux Networking
>
> **Level:** Beginner - Intermediate
>
> **Topic:** Configure IPv4 and IPv6 Networking and Hostname Resolution
>
> **Environment:** Ubuntu / Linux / KodeKloud Playground
>
> **Tools:** Linux, ip, CIDR Calculator, Subnet Calculator
>
> **Estimated Duration:** 90–120 minutes
>
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan konsep IPv4, IPv6, dan CIDR notation pada Linux server.

Kita akan memeriksa IP address yang digunakan oleh server, mengidentifikasi interface jaringan, memahami network prefix, dan mempelajari perbedaan IPv4 dengan IPv6.

Selanjutnya, kita akan melakukan perhitungan network range berdasarkan CIDR `/24`, `/16`, `/20`, dan IPv6 `/64`.

Praktik ini akan membantu memahami bagaimana IP addressing digunakan dalam komunikasi jaringan dan konfigurasi infrastruktur Linux.

## 2. Scenario

Kamu bekerja sebagai Junior Linux System Administrator pada sebuah perusahaan.

Tim Infrastructure meminta kamu melakukan pemeriksaan jaringan Linux server sebelum server digunakan untuk deployment aplikasi.

Tugas yang diberikan:

1. Mengidentifikasi IPv4 address server.
2. Mengidentifikasi IPv6 address server.
3. Memeriksa network interfaces.
4. Memahami network prefix dan host portion.
5. Menghitung network range berdasarkan CIDR.
6. Membandingkan IPv4 `/24` dan `/16`.
7. Memahami CIDR `/20`.
8. Memahami IPv6 address abbreviation.
9. Mengidentifikasi IPv6 `/64` network prefix.
10. Melakukan validasi hasil perhitungan jaringan.

### Lab Architecture

```text
Linux Server
│
├── Network Interfaces
│   ├── IPv4 Address
│   └── IPv6 Address
│
├── IPv4 Networking
│   ├── 192.168.1.101/24
│   ├── 192.168.1.101/16
│   └── CIDR /20
│
└── IPv6 Networking
    ├── 128-bit Address
    ├── Hexadecimal
    ├── Address Abbreviation
    └── CIDR /64
```

## 3. Learning Objectives

Setelah menyelesaikan lab, kamu mampu:

- Memeriksa network interfaces.
- Mengidentifikasi IPv4 address.
- Mengidentifikasi IPv6 address.
- Memahami binary dan decimal.
- Mengidentifikasi network prefix.
- Mengidentifikasi host portion.
- Menghitung IPv4 network range.
- Membandingkan CIDR `/24` dan `/16`.
- Memahami CIDR `/20`.
- Memahami IPv6 hexadecimal.
- Memperpendek IPv6 address.
- Memahami IPv6 `/64`.
- Menggunakan CIDR calculator.
- Melakukan network inspection pada Linux.

## 4. Prerequisites

Pastikan tersedia:

- Ubuntu Linux atau KodeKloud Playground.
- Terminal Linux.
- Akses user biasa.
- Akses sudo jika diperlukan.
- Koneksi jaringan aktif.

### Safety Rules

- Jangan mengubah IP address utama server.
- Jangan menghapus network interface.
- Jangan mengubah default route.
- Jangan menjalankan perintah yang dapat memutus koneksi playground.
- Gunakan perintah inspection terlebih dahulu.
- Semua contoh IP address pada perhitungan merupakan alamat latihan, bukan konfigurasi yang harus diterapkan pada server.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Linux server dan mengetahui sistem operasi yang digunakan.

## Steps

### Step 1 - Periksa user saat ini

```bash
whoami
```

### Step 2 - Periksa hostname

```bash
hostname
```

### Step 3 - Periksa operating system

```bash
cat /etc/os-release
```

### Step 4 - Periksa kernel

```bash
uname -r
```

### Step 5 - Periksa informasi sistem

```bash
uname -a
```

## Expected Output

Contoh:

```text
Linux
Ubuntu
```

Hasil aktual mengikuti environment playground.

## Verification

- [ ] Mengetahui user yang digunakan.
- [ ] Mengetahui hostname.
- [ ] Mengetahui distribusi Linux.
- [ ] Mengetahui kernel version.

---

# TASK 2 - Inspect Network Interfaces

## Objective

Mengidentifikasi network interfaces yang tersedia pada Linux server.

## Steps

### Step 1 - Tampilkan seluruh network interfaces

```bash
ip link show
```

### Step 2 - Tampilkan interface secara ringkas

```bash
ip -br link
```

### Step 3 - Identifikasi interface aktif

```bash
ip -br link show up
```

### Step 4 - Periksa nama interface

```bash
ls /sys/class/net/
```

## Expected Output

Contoh:

```text
lo
eth0
```

Nama interface aktual dapat berbeda, misalnya `ens33`, `enp0s3`, atau `eth0`.

## Verification

- [ ] Mengetahui seluruh interface.
- [ ] Mengetahui interface aktif.
- [ ] Dapat mengidentifikasi loopback interface.
- [ ] Dapat mengidentifikasi interface jaringan utama.

---

# TASK 3 - Inspect IPv4 Addresses

## Objective

Mengidentifikasi IPv4 address yang digunakan oleh server.

## Steps

### Step 1 - Tampilkan seluruh IP address

```bash
ip addr show
```

### Step 2 - Tampilkan IPv4 address saja

```bash
ip -4 addr show
```

### Step 3 - Tampilkan IPv4 secara ringkas

```bash
ip -br -4 addr
```

### Step 4 - Periksa IPv4 pada interface tertentu

Ganti `eth0` dengan nama interface aktual.

```bash
ip -4 addr show dev eth0
```

### Step 5 - Identifikasi CIDR notation

Contoh output:

```text
eth0    UP    192.168.1.101/24
```

Identifikasi:

| Component | Value |
|---|---|
| Interface | eth0 |
| IPv4 Address | 192.168.1.101 |
| CIDR Prefix | /24 |

## Verification

- [ ] IPv4 address berhasil ditemukan.
- [ ] Interface pemilik IP berhasil diidentifikasi.
- [ ] CIDR prefix berhasil diidentifikasi.
- [ ] Memahami format IPv4 address.

---

# TASK 4 - Inspect IPv6 Addresses

## Objective

Mengidentifikasi IPv6 address yang digunakan oleh server.

## Steps

### Step 1 - Tampilkan IPv6 address

```bash
ip -6 addr show
```

### Step 2 - Tampilkan IPv6 secara ringkas

```bash
ip -br -6 addr
```

### Step 3 - Periksa IPv6 pada interface

Ganti `eth0` dengan interface aktual.

```bash
ip -6 addr show dev eth0
```

### Step 4 - Identifikasi IPv6 address

Contoh:

```text
2001:db8:1::101/64
```

Identifikasi:

| Component | Value |
|---|---|
| IP Version | IPv6 |
| Address | 2001:db8:1::101 |
| Prefix | /64 |
| Address Size | 128-bit |

**Catatan:** Tidak semua playground menyediakan IPv6 global address. Jika tidak tersedia, catat hasilnya. Jangan menganggap tidak adanya IPv6 global address sebagai kesalahan.

## Verification

- [ ] IPv6 address berhasil diperiksa.
- [ ] Mengetahui interface yang memiliki IPv6.
- [ ] Dapat mengidentifikasi prefix.
- [ ] Memahami perbedaan IPv4 dan IPv6.

---

# TASK 5 - Understand IPv4 Octet

## Objective

Memahami struktur IPv4 yang terdiri dari empat octet.

## Steps

### Step 1 - Gunakan contoh IP address

```text
192.168.1.101
```

### Step 2 - Identifikasi empat octet

```text
192 . 168 . 1 . 101
```

### Step 3 - Identifikasi ukuran setiap octet

Setiap octet memiliki 8 bit.

### Step 4 - Hitung jumlah kemungkinan nilai

```text
2^8 = 256
```

Rentang nilai:

```text
0 - 255
```

### Step 5 - Isi tabel berikut

| Octet | Decimal Value | Binary |
|---|---:|---|
| 1 | 192 | 11000000 |
| 2 | 168 | 10101000 |
| 3 | 1 | 00000001 |
| 4 | 101 | 01100101 |

## Verification

- [ ] Memahami empat octet.
- [ ] Memahami ukuran 8-bit.
- [ ] Memahami rentang 0–255.
- [ ] Dapat membaca binary IPv4.

---

# TASK 6 - Practice Binary to Decimal Conversion

## Objective

Melatih konversi binary ke decimal berdasarkan nilai setiap bit.

## Steps

### Step 1 - Pahami nilai setiap posisi bit

| Bit | Value |
|---|---:|
| 1 | 128 |
| 2 | 64 |
| 3 | 32 |
| 4 | 16 |
| 5 | 8 |
| 6 | 4 |
| 7 | 2 |
| 8 | 1 |

### Step 2 - Konversi binary pertama

```text
11000000
```

Perhitungan:

```text
128 + 64 = 192
```

### Step 3 - Konversi binary kedua

```text
10101000
```

Perhitungan:

```text
128 + 32 + 8 = 168
```

### Step 4 - Konversi binary ketiga

```text
00000001
```

Hasil:

```text
1
```

### Step 5 - Konversi binary keempat

```text
01100101
```

Perhitungan:

```text
64 + 32 + 4 + 1 = 101
```

### Step 6 - Gabungkan hasil

```text
192.168.1.101
```

## Verification

- [ ] Dapat mengonversi binary ke decimal.
- [ ] Memahami nilai setiap posisi bit.
- [ ] Dapat membaca IPv4 dalam binary.

---

# TASK 7 - Understand IPv4 CIDR /24

## Objective

Memahami network prefix dan host portion pada IPv4 `/24`.

## Steps

### Step 1 - Gunakan IP address berikut

```text
192.168.1.101/24
```

### Step 2 - Identifikasi total bit

IPv4 memiliki:

```text
32 bits
```

### Step 3 - Identifikasi network prefix

```text
/24 = 24 network bits
```

### Step 4 - Hitung host bits

```text
32 - 24 = 8 bits
```

### Step 5 - Identifikasi network dan host

| Component | Value |
|---|---|
| Network Prefix | 192.168.1 |
| Host Portion | 101 |
| Network Bits | 24 |
| Host Bits | 8 |

### Step 6 - Tentukan network range

```text
192.168.1.0 - 192.168.1.255
```

### Step 7 - Tentukan apakah IP berikut satu network

```text
192.168.1.50
192.168.1.200
192.168.2.101
```

Jawab:

- Apakah 192.168.1.50 satu network dengan 192.168.1.101/24?
- Apakah 192.168.1.200 satu network?
- Apakah 192.168.2.101 satu network?

## Expected Result

Dua IP pertama berada dalam network yang sama.

IP ketiga berada pada network berbeda.

## Verification

- [ ] Memahami `/24`.
- [ ] Dapat mengidentifikasi network prefix.
- [ ] Dapat mengidentifikasi host portion.
- [ ] Dapat menentukan IP yang berada pada network sama.

---

# TASK 8 - Understand IPv4 CIDR /16

## Objective

Membandingkan pembagian network pada `/24` dan `/16`.

## Steps

### Step 1 - Gunakan IP berikut

```text
192.168.1.101/16
```

### Step 2 - Identifikasi network bits

```text
/16 = 16 network bits
```

### Step 3 - Hitung host bits

```text
32 - 16 = 16 bits
```

### Step 4 - Identifikasi network prefix

```text
192.168
```

### Step 5 - Tentukan network range

```text
192.168.0.0 - 192.168.255.255
```

### Step 6 - Bandingkan dengan `/24`

| Item | /24 | /16 |
|---|---|---|
| Network Bits | 24 | 16 |
| Host Bits | 8 | 16 |
| Prefix | 192.168.1 | 192.168 |
| Network Range | 192.168.1.0–192.168.1.255 | 192.168.0.0–192.168.255.255 |

### Step 7 - Tentukan apakah IP berikut satu network

```text
192.168.1.101/16
192.168.2.101
192.168.100.50
172.16.1.10
```

## Verification

- [ ] Memahami `/16`.
- [ ] Memahami perbedaan `/16` dan `/24`.
- [ ] Dapat menentukan network prefix.
- [ ] Dapat menentukan network range.

---

# TASK 9 - Practice CIDR /20

## Objective

Memahami CIDR yang tidak berhenti pada batas octet.

## Steps

### Step 1 - Gunakan IP berikut

```text
192.168.1.101/20
```

### Step 2 - Identifikasi network bits

```text
20 bits
```

### Step 3 - Hitung host bits

```text
32 - 20 = 12 bits
```

### Step 4 - Gunakan subnet calculator

Masukkan:

```text
IP Address: 192.168.1.101
Prefix:     20
```

### Step 5 - Periksa hasil perhitungan

Hasil network:

```text
192.168.0.0/20
```

Network range:

```text
192.168.0.0 - 192.168.15.255
```

### Step 6 - Identifikasi IP yang berada dalam network

```text
192.168.5.10
192.168.10.20
192.168.20.10
```

## Expected Result

Dua IP pertama berada dalam network `192.168.0.0/20`.

IP ketiga berada pada network berbeda.

## Verification

- [ ] Memahami prefix `/20`.
- [ ] Dapat menghitung host bits.
- [ ] Memahami mengapa `/20` lebih sulit dihitung manual.
- [ ] Berhasil memvalidasi network range menggunakan calculator.

---

# TASK 10 - Inspect IPv6 Address Structure

## Objective

Memahami struktur IPv6 yang terdiri dari delapan kelompok hexadecimal.

## Steps

### Step 1 - Gunakan contoh IPv6

```text
2001:0db8:0000:0000:ff00:0042:8329
```

### Step 2 - Identifikasi hexadecimal groups

```text
2001
0db8
0000
0000
ff00
0042
8329
```

Perhatikan bahwa alamat tersebut merupakan contoh dari materi. Untuk latihan struktur delapan kelompok, gunakan alamat lengkap berikut:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

### Step 3 - Identifikasi jumlah kelompok

IPv6 terdiri dari 8 kelompok.

### Step 4 - Identifikasi ukuran alamat

```text
128 bits
```

### Step 5 - Identifikasi hexadecimal characters

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

## Verification

- [ ] Memahami IPv6 128-bit.
- [ ] Memahami delapan kelompok.
- [ ] Memahami hexadecimal.
- [ ] Dapat membedakan format IPv4 dan IPv6.

---

# TASK 11 - Practice IPv6 Abbreviation

## Objective

Mempraktikkan penghilangan leading zeros dan penggunaan `::`.

## Steps

### Step 1 - Gunakan IPv6 lengkap

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

### Step 2 - Hilangkan leading zeros

```text
2001:db8:0:0:0:ff00:42:8329
```

### Step 3 - Ganti kelompok zero berurutan

```text
2001:db8::ff00:42:8329
```

### Step 4 - Bandingkan kedua bentuk

Bentuk lengkap:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Bentuk singkat:

```text
2001:db8::ff00:42:8329
```

Kedua alamat tersebut memiliki arti yang sama.

### Step 5 - Latihan mandiri

Persingkat alamat berikut:

```text
2001:0db8:0000:0000:0000:0000:0000:0001
```

## Expected Result

```text
2001:db8::1
```

## Verification

- [ ] Dapat menghilangkan leading zeros.
- [ ] Dapat menggunakan `::`.
- [ ] Memahami bahwa `::` hanya digunakan satu kali dalam satu alamat.

---

# TASK 12 - Understand IPv6 CIDR /64

## Objective

Memahami network prefix pada IPv6 `/64`.

## Steps

### Step 1 - Gunakan IPv6 berikut

```text
2001:0db8:0000:0000:0000:ff00:0042:8329/64
```

### Step 2 - Identifikasi total bits

```text
128 bits
```

### Step 3 - Identifikasi network prefix

```text
/64 = 64 network bits
```

### Step 4 - Hitung remaining bits

```text
128 - 64 = 64 bits
```

### Step 5 - Identifikasi pembagian kelompok

Empat kelompok pertama merupakan network prefix:

```text
2001:0db8:0000:0000
```

### Step 6 - Identifikasi remaining portion

```text
0000:ff00:0042:8329
```

### Step 7 - Periksa bentuk singkat

```text
2001:db8::ff00:42:8329/64
```

Prefix `/64` tetap sama setelah address abbreviation.

## Verification

- [ ] Memahami IPv6 `/64`.
- [ ] Dapat menghitung 64 network bits.
- [ ] Dapat menghitung 64 remaining bits.
- [ ] Dapat mengidentifikasi network prefix.

---

# TASK 13 - Inspect Network Routes

## Objective

Melihat informasi routing Linux sebagai bagian dari network inspection.

**[Tambahan Praktik Linux]** Task ini menggunakan command Linux untuk melihat routing table. Routing table belum dibahas secara rinci dalam dokumentasi lesson.

## Steps

### Step 1 - Periksa IPv4 routes

```bash
ip -4 route show
```

### Step 2 - Periksa IPv6 routes

```bash
ip -6 route show
```

### Step 3 - Periksa default route

```bash
ip route show default
```

### Step 4 - Periksa alamat source yang digunakan menuju internet

```bash
ip route get 1.1.1.1
```

## Verification

- [ ] Dapat melihat IPv4 route.
- [ ] Dapat melihat IPv6 route.
- [ ] Dapat mengidentifikasi default route jika tersedia.
- [ ] Memahami bahwa routing table berbeda dengan IP addressing.

---

# TASK 14 - Final Network Inspection

## Objective

Menggabungkan seluruh pemeriksaan IPv4 dan IPv6 pada Linux server.

## Steps

### Step 1 - Periksa interface

```bash
ip -br link
```

### Step 2 - Periksa IPv4

```bash
ip -br -4 addr
```

### Step 3 - Periksa IPv6

```bash
ip -br -6 addr
```

### Step 4 - Periksa IPv4 routes

```bash
ip -4 route
```

### Step 5 - Periksa IPv6 routes

```bash
ip -6 route
```

### Step 6 - Catat hasil pemeriksaan

| Item | Result |
|---|---|
| Linux Hostname | Isi hasil aktual |
| Main Interface | Isi hasil aktual |
| IPv4 Address | Isi hasil aktual |
| IPv4 Prefix | Isi hasil aktual |
| IPv6 Address | Isi hasil aktual |
| IPv6 Prefix | Isi hasil aktual |
| IPv4 Default Route | Isi hasil aktual |
| IPv6 Default Route | Isi hasil aktual |

## Verification

- [ ] Network interface berhasil diidentifikasi.
- [ ] IPv4 address berhasil diperiksa.
- [ ] IPv6 address berhasil diperiksa.
- [ ] CIDR prefix berhasil diidentifikasi.
- [ ] Routing table berhasil diperiksa.

---

## 5. Troubleshooting Guide

### Problem 1 - No IPv4 Address Found

Periksa:

```bash
ip -4 addr show
```

Pastikan interface tersedia dan memiliki status yang sesuai.

### Problem 2 - No IPv6 Address Found

Periksa:

```bash
ip -6 addr show
```

Tidak semua environment menyediakan IPv6 global address.

### Problem 3 - Interface Name Is Different

Periksa:

```bash
ip link show
```

Gunakan nama interface aktual. Jangan selalu mengasumsikan interface bernama `eth0`.

### Problem 4 - CIDR Calculation Is Incorrect

Gunakan CIDR calculator atau subnet calculator untuk memvalidasi:

- Network address.
- Network prefix.
- Host bits.
- Network range.

### Problem 5 - IPv6 Abbreviation Is Incorrect

Periksa kembali:

- Leading zeros sudah dihilangkan.
- Kelompok zero berurutan diganti dengan benar.
- `::` hanya digunakan satu kali.

---

## 6. Production Relevance

| Area | Implementation |
|---|---|
| Linux Administration | Memeriksa IP address server |
| Cloud Engineering | Memahami CIDR pada VPC dan subnet |
| DevOps | Memahami network addressing antar-service |
| SRE | Membantu network troubleshooting |
| Infrastructure | Merencanakan network prefix dan IP allocation |

CIDR merupakan konsep penting ketika bekerja dengan cloud networking, termasuk ketika merancang network range dan subnet.

---

## 7. Screenshot Documentation Guide

Ambil screenshot setelah setiap task berhasil diverifikasi.

| No. | Screenshot | Bagian yang Ditampilkan |
|---|---|---|
| 01 | Initial Inspection | OS dan hostname |
| 02 | Network Interfaces | Output `ip -br link` |
| 03 | IPv4 Inspection | Output `ip -br -4 addr` |
| 04 | IPv6 Inspection | Output `ip -br -6 addr` |
| 05 | IPv4 Octet | Tabel empat octet |
| 06 | Binary Conversion | Perhitungan binary |
| 07 | CIDR /24 | Network prefix dan range |
| 08 | CIDR /16 | Perbandingan network |
| 09 | CIDR /20 | Hasil subnet calculator |
| 10 | IPv6 Structure | Delapan kelompok IPv6 |
| 11 | IPv6 Abbreviation | Bentuk lengkap dan singkat |
| 12 | IPv6 /64 | Network prefix |
| 13 | Routing Inspection | Output routing table |
| 14 | Final Inspection | Hasil pemeriksaan akhir |

Struktur folder:

```text
screenshots/
├── 01-initial-inspection.png
├── 02-network-interfaces.png
├── 03-ipv4-inspection.png
├── 04-ipv6-inspection.png
├── 05-ipv4-octet.png
├── 06-binary-conversion.png
├── 07-cidr-24.png
├── 08-cidr-16.png
├── 09-cidr-20.png
├── 10-ipv6-structure.png
├── 11-ipv6-abbreviation.png
├── 12-ipv6-64.png
├── 13-routing-inspection.png
└── 14-final-inspection.png
```

---

## 8. Knowledge Check

1. Berapa ukuran IPv4 dalam bit?
2. Berapa ukuran IPv6 dalam bit?
3. Mengapa setiap IPv4 octet memiliki nilai 0–255?
4. Apa fungsi CIDR?
5. Apa arti `/24`?
6. Apa perbedaan `/24` dan `/16`?
7. Apa network range dari `192.168.1.101/24`?
8. Apa network range dari `192.168.1.101/20`?
9. Apa fungsi network prefix?
10. Apa fungsi host portion?
11. Apa perbedaan decimal dan hexadecimal?
12. Bagaimana cara memperpendek IPv6 address?
13. Apa fungsi `::`?
14. Apa arti `/64` pada IPv6?
15. Mengapa CIDR calculator berguna?

---

## 9. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Inspect network interfaces.
- [ ] Inspect IPv4 addresses.
- [ ] Inspect IPv6 addresses.
- [ ] Understand IPv4 octets.
- [ ] Practice binary to decimal.
- [ ] Understand CIDR /24.
- [ ] Understand CIDR /16.
- [ ] Practice CIDR /20.
- [ ] Inspect IPv6 structure.
- [ ] Practice IPv6 abbreviation.
- [ ] Understand IPv6 /64.
- [ ] Inspect network routes.
- [ ] Perform final network inspection.
- [ ] Capture screenshots.
- [ ] Complete knowledge check.

---

## 10. Lab Status

**Topic:** Configure IPv4 and IPv6 Networking and Hostname Resolution

**Status:** Not Started

**Current Task:** Task 1 - Initial System Inspection.

Kerjakan satu task pada satu waktu. Kirimkan output terminal untuk diperiksa sebelum melanjutkan ke task berikutnya.
