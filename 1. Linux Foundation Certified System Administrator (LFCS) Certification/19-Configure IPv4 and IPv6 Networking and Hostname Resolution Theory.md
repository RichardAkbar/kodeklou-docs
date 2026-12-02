
# Theory: Configure IPv4 and IPv6 Networking and Hostname Resolution

> **Course:** Linux Foundation Certified System Administrator (LFCS)
>
> **Category:** Linux Networking
>
> **Level:** Beginner
>
> **Topic:** Configure IPv4 and IPv6 Networking and Hostname Resolution
>
> **Environment:** Ubuntu / Linux
>
> **Tools:** IP Addressing, CIDR, Subnet Calculator
>
> **Learning Duration:** 45–60 minutes
>
> **Status:** Not Started

---

## 1. Learning Overview

Pada materi ini, kita akan mempelajari dasar konfigurasi jaringan Linux dengan memahami konsep IP addressing, khususnya IPv4 dan IPv6.

Setiap perangkat yang terhubung ke jaringan membutuhkan IP address agar dapat berkomunikasi dengan perangkat lainnya.

Kita akan mempelajari struktur IPv4, konversi binary ke decimal, CIDR notation, network prefix, host portion, serta karakteristik IPv6.

Pemahaman ini merupakan dasar penting sebelum melakukan konfigurasi IP address, subnetting, dan troubleshooting jaringan pada Linux server.

## 2. Learning Objectives

Setelah menyelesaikan materi ini, diharapkan mampu:

1. Memahami fungsi IP address.
2. Memahami perbedaan IPv4 dan IPv6.
3. Memahami struktur IPv4 address.
4. Memahami konversi binary ke decimal.
5. Memahami CIDR notation.
6. Mengidentifikasi network prefix dan host portion.
7. Memahami pembagian network berdasarkan CIDR.
8. Memahami struktur IPv6 address.
9. Memahami hexadecimal notation.
10. Memahami cara memperpendek IPv6 address.
11. Memahami CIDR pada IPv6.
12. Mengetahui penggunaan CIDR calculator dan subnet calculator.

---

## 3. Understanding IP Addresses

### 3.1 What is an IP Address?

[Documentation] IP address merupakan alamat yang dibutuhkan perangkat agar dapat berkomunikasi melalui jaringan.

IP merupakan singkatan dari Internet Protocol.

Setiap perangkat yang terhubung ke jaringan membutuhkan IP address untuk melakukan komunikasi dengan perangkat lainnya.

Terdapat dua versi utama Internet Protocol:

- IPv4 (Internet Protocol version 4)
- IPv6 (Internet Protocol version 6)

[Transcript] Sebuah perangkat membutuhkan IP address agar dapat berkomunikasi melalui jaringan.

Contohnya, ketika sebuah Linux server berkomunikasi dengan server lain, perangkat tersebut menggunakan IP address sebagai alamat tujuan komunikasi.

---

## 4. Understanding IPv4 Addressing

### 4.1 What is IPv4?

[Documentation] IPv4 merupakan versi keempat dari Internet Protocol.

IPv4 menggunakan alamat berukuran 32-bit.

Format IPv4 terdiri dari empat angka decimal yang dipisahkan menggunakan tanda titik.

Contoh:

```text
192.168.1.101
```

Empat bagian angka tersebut disebut **octet**.

Struktur:

```text
192 . 168 . 1 . 101
  |     |    |    |
Octet Octet Octet Octet
```

Setiap octet memiliki ukuran 8-bit.

### 4.2 IPv4 Octet Range

[Documentation] Setiap octet memiliki nilai antara 0 sampai 255.

Mengapa rentangnya 0–255?

Karena satu octet terdiri dari 8 bit.

Jumlah kemungkinan nilai:

```text
2^8 = 256
```

Karena perhitungan dimulai dari 0, nilai yang dapat direpresentasikan adalah:

```text
0 - 255
```

### 4.3 Binary to Decimal Conversion

[Transcript] Komputer menggunakan binary untuk merepresentasikan informasi.

Satu octet IPv4 memiliki 8 bit.

Setiap posisi bit mempunyai nilai:

| Bit Position | Decimal Value |
|---|---:|
| Bit 1 | 128 |
| Bit 2 | 64 |
| Bit 3 | 32 |
| Bit 4 | 16 |
| Bit 5 | 8 |
| Bit 6 | 4 |
| Bit 7 | 2 |
| Bit 8 | 1 |

Contoh binary:

```text
00000000
```

Hasil decimal:

```text
0
```

Contoh lainnya:

```text
11111111
```

Hasil decimal:

```text
255
```

Contoh IP address:

```text
192.168.1.101
```

Representasi binary:

```text
192       168       1         101

11000000.10101000.00000001.01100101
```

[Transcript] Representasi binary penting untuk memahami network segmentation dan CIDR notation.

---

## 5. Understanding CIDR Notation in IPv4

### 5.1 What is CIDR?

[Documentation] CIDR merupakan singkatan dari **Classless Inter-Domain Routing**.

CIDR digunakan untuk menunjukkan berapa banyak bit dari IP address yang digunakan sebagai network prefix.

Contoh:

```text
192.168.1.101/24
```

Angka `/24` menunjukkan bahwa 24 bit pertama digunakan sebagai network prefix.

Sementara 8 bit sisanya digunakan untuk bagian host.

### 5.2 Network Prefix and Host Portion

Contoh:

```text
192.168.1.101/24
```

Representasi binary:

```text
11000000.10101000.00000001.01100101
<------------- 24 bits ------------>
```

Pembagian:

| Component | Value |
|---|---|
| Network Prefix | 192.168.1 |
| Host Portion | 101 |
| CIDR Prefix | /24 |

Artinya:

- 24 bit pertama menunjukkan network.
- 8 bit terakhir menunjukkan host pada network tersebut.

### 5.3 Network Range with /24

[Documentation] Dengan CIDR `/24`, alamat berikut berada dalam network yang sama:

```text
192.168.1.0
192.168.1.1
192.168.1.2
...
192.168.1.255
```

Contoh:

```text
192.168.1.101/24
192.168.1.200/24
192.168.1.50/24
```

Ketiganya memiliki network prefix yang sama.

Sebaliknya:

```text
192.168.2.101
```

Berada pada network berbeda karena network prefix-nya berbeda.

### 5.4 Understanding /16 Prefix

CIDR tidak selalu menggunakan `/24`.

Contoh:

```text
192.168.1.101/16
```

Dengan `/16`, hanya 16 bit pertama yang digunakan sebagai network prefix.

Pembagian:

| Component | Value |
|---|---|
| Network Prefix | 192.168 |
| Host Portion | 1.101 |
| CIDR Prefix | /16 |

Network range menurut materi:

```text
192.168.0.0
-
192.168.255.255
```

Artinya IP address yang dimulai dengan `192.168` termasuk dalam network tersebut.

### 5.5 Comparison Between /24 and /16

| Item | /24 | /16 |
|---|---|---|
| Network Bits | 24 | 16 |
| Host Bits | 8 | 16 |
| Network Prefix | 192.168.1 | 192.168 |
| Network Range | 192.168.1.0–192.168.1.255 | 192.168.0.0–192.168.255.255 |

Semakin kecil nilai prefix IPv4, semakin banyak bit yang tersisa untuk host portion.

---

## 6. Understanding IPv6 Addressing

### 6.1 What is IPv6?

[Documentation] IPv6 merupakan versi Internet Protocol yang menggunakan alamat berukuran 128-bit.

IPv6 memiliki ruang alamat yang jauh lebih besar dibandingkan IPv4 yang menggunakan 32-bit.

Contoh IPv6 address:

```text
2001:0db8:0000:0000:ff00:0042:8329
```

### 6.2 IPv6 Address Structure

[Documentation] IPv6 memiliki karakteristik:

1. Menggunakan 128-bit.
2. Terdiri dari 8 kelompok hexadecimal.
3. Setiap kelompok dipisahkan dengan tanda titik dua (`:`).
4. Menggunakan hexadecimal digit.

Hexadecimal menggunakan 16 simbol:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

Nilai hexadecimal:

| Hexadecimal | Decimal |
|---|---:|
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 14 |
| F | 15 |

Contoh:

```text
FFFF
```

Nilai decimal:

```text
65535
```

### 6.3 IPv4 vs IPv6

| Characteristic | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32-bit | 128-bit |
| Number of Groups | 4 octets | 8 groups |
| Number System | Decimal | Hexadecimal |
| Separator | Dot (.) | Colon (:) |
| Example | 192.168.1.101 | 2001:0db8:0000:0000:ff00:0042:8329 |

---

## 7. IPv6 Address Abbreviation

### 7.1 Why Shorten IPv6?

[Transcript] IPv6 address memiliki ukuran yang panjang sehingga sering ditampilkan dalam bentuk singkat.

IPv6 mendukung dua teknik abbreviation:

1. Menghilangkan leading zeros.
2. Mengganti kelompok zero yang berurutan menggunakan `::`.

### 7.2 Remove Leading Zeros

Contoh:

```text
0DB8
```

Dapat dipersingkat menjadi:

```text
DB8
```

Leading zeros merupakan angka nol yang berada di bagian awal suatu kelompok hexadecimal.

### 7.3 Replace Consecutive Zero Groups

Kelompok nol yang berurutan dapat digantikan dengan:

```text
::
```

Contoh:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Bentuk singkat:

```text
2001:db8::ff00:42:8329
```

Kedua bentuk tersebut merepresentasikan alamat IPv6 yang sama.

**Important:** Dalam satu alamat IPv6, penggunaan `::` hanya boleh dilakukan satu kali karena digunakan untuk menggantikan kelompok nol yang berurutan.

---

## 8. CIDR Notation in IPv6

### 8.1 Understanding IPv6 Prefix

[Documentation] IPv6 juga mendukung CIDR notation.

Contoh:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329/64
```

Angka `/64` menunjukkan bahwa 64 bit pertama merupakan network prefix.

Sementara 64 bit sisanya merupakan bagian interface identifier.

### 8.2 Understanding /64 Prefix

IPv6 menggunakan 128-bit.

Dengan prefix `/64`:

| Component | Bit Size |
|---|---:|
| Network Prefix | 64 bits |
| Remaining Portion | 64 bits |
| Total | 128 bits |

Setiap kelompok hexadecimal terdiri dari 16 bit.

Dengan demikian, 64 bit pertama mencakup empat kelompok pertama.

Contoh:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329/64
```

Network prefix:

```text
2001:0db8:0000:0000
```

### 8.3 Abbreviated IPv6 with CIDR

CIDR tetap digunakan ketika IPv6 address dipersingkat.

Contoh:

```text
2001:db8::ff00:42:8329/64
```

Prefix `/64` tidak berubah meskipun alamat ditampilkan dalam bentuk singkat.

---

## 9. Tools for Network Configuration

### 9.1 CIDR Calculator

[Documentation] CIDR notation yang tidak mengikuti batas kelipatan 8 bit dapat lebih sulit dihitung secara manual.

Contoh:

```text
192.168.1.101/20
```

Prefix `/20` tidak berhenti tepat pada batas satu octet.

Karena itu, CIDR calculator dapat membantu menentukan pembagian network dan host secara akurat.

### 9.2 Subnet Calculator

Subnet calculator digunakan untuk membantu perhitungan network berdasarkan IP address dan prefix.

Kegunaannya antara lain:

- Mengidentifikasi network range.
- Menghitung network prefix.
- Memahami pembagian subnet.
- Mengurangi kesalahan konfigurasi CIDR.

[Transcript] KodeKloud menyarankan pencarian online menggunakan istilah:

```text
CIDR Calculator
Subnet Calculator
```

**Important:** Selalu periksa kembali hasil perhitungan sebelum menerapkan konfigurasi jaringan.

---

## 10. Common Networking Terminology

| Term | Explanation |
|---|---|
| IP Address | Alamat perangkat pada jaringan |
| IPv4 | Internet Protocol versi 4 |
| IPv6 | Internet Protocol versi 6 |
| Bit | Satuan dasar binary |
| Octet | Kelompok 8 bit pada IPv4 |
| Binary | Sistem bilangan berbasis 0 dan 1 |
| Decimal | Sistem bilangan berbasis 0–9 |
| Hexadecimal | Sistem bilangan berbasis 0–9 dan A–F |
| CIDR | Classless Inter-Domain Routing |
| Network Prefix | Bagian alamat yang menunjukkan network |
| Host Portion | Bagian alamat yang menunjukkan host |
| Subnet | Pembagian jaringan menjadi network yang lebih kecil |

---

## 11. Practical DevOps and Cloud Relevance

Pemahaman IPv4, IPv6, dan CIDR sangat penting dalam pekerjaan:

### Linux System Administration

Administrator perlu memahami IP address dan network prefix ketika mengonfigurasi jaringan server.

### Cloud Engineering

Dalam lingkungan cloud, CIDR digunakan untuk menentukan network range pada komponen seperti Virtual Private Cloud (VPC) dan subnet.

### DevOps Engineering

Pemahaman networking membantu ketika menghubungkan aplikasi, server, container, dan layanan infrastruktur.

### SRE

Pemahaman IP addressing dan subnet membantu proses network troubleshooting serta analisis konektivitas antar-service.

---

## 12. Important Notes

Beberapa konsep penting dari lesson ini:

1. IPv4 menggunakan 32-bit.
2. IPv4 terdiri dari empat octet.
3. Setiap octet menggunakan 8-bit dan memiliki nilai 0–255.
4. CIDR menunjukkan jumlah bit network prefix.
5. `/24` menggunakan 24 bit sebagai network prefix.
6. `/16` menggunakan 16 bit sebagai network prefix.
7. IPv6 menggunakan 128-bit.
8. IPv6 terdiri dari delapan kelompok hexadecimal.
9. IPv6 menggunakan colon sebagai separator.
10. Leading zeros dapat dihilangkan.
11. Kelompok zero berurutan dapat digantikan dengan `::`.
12. IPv6 juga mendukung CIDR notation.
13. Subnet calculator dapat membantu menghitung prefix yang tidak mudah dihitung secara manual.

---

## 13. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman materi.

1. Apa fungsi IP address?
2. Apa perbedaan IPv4 dan IPv6?
3. Berapa ukuran IPv4 dalam bit?
4. Berapa ukuran IPv6 dalam bit?
5. Mengapa satu octet IPv4 memiliki nilai 0–255?
6. Apa arti CIDR?
7. Apa arti `/24` pada IPv4 address?
8. Apa perbedaan network prefix dan host portion?
9. Apa network range dari `192.168.1.101/24` menurut materi?
10. Apa perbedaan `/24` dan `/16`?
11. Apa format hexadecimal?
12. Mengapa IPv6 menggunakan colon?
13. Bagaimana cara menghilangkan leading zeros pada IPv6?
14. Apa fungsi `::` pada IPv6?
15. Apa arti `/64` pada IPv6?
16. Mengapa CIDR calculator berguna?
17. Mengapa pemahaman CIDR penting dalam Cloud Engineering?

---

## 14. Learning Completion Checklist

- [ ] Memahami IP address.
- [ ] Memahami IPv4.
- [ ] Memahami IPv4 octet.
- [ ] Memahami binary to decimal.
- [ ] Memahami CIDR notation.
- [ ] Memahami network prefix.
- [ ] Memahami host portion.
- [ ] Memahami network range `/24`.
- [ ] Memahami network range `/16`.
- [ ] Memahami IPv6.
- [ ] Memahami hexadecimal.
- [ ] Memahami IPv6 abbreviation.
- [ ] Memahami IPv6 CIDR `/64`.
- [ ] Memahami CIDR calculator.
- [ ] Memahami subnet calculator.
- [ ] Menyelesaikan knowledge check.

---

## 15. Learning Status

**Topic:** Configure IPv4 and IPv6 Networking and Hostname Resolution

**Status:** Theory - Not Started

**Next Step:** Study the theory and complete the knowledge check.

Setelah selesai, kita akan melanjutkan dengan hands-on lab untuk memahami IP addressing, CIDR, dan konfigurasi networking pada Linux.
