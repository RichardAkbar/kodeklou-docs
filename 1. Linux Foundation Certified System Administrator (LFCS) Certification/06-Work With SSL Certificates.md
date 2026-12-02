# Theory: Work With SSL Certificates

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Essential Commands / Linux Security  
> **Level:** Beginner – Intermediate  
> **Topic:** SSL/TLS Certificates, X.509, CSR, OpenSSL  
> **Source:** KodeKloud Documentation & Video Transcript  
> **Status:** Theory

---

## 1. TL;DR

SSL (Secure Sockets Layer) merupakan protokol lama yang sudah digantikan oleh TLS (Transport Layer Security).

TLS certificates digunakan untuk dua kebutuhan utama:

1. **Authentication:** Membuktikan identitas website atau server.
2. **Encryption:** Membantu mengamankan komunikasi antara client dan server.

Di Linux, OpenSSL merupakan toolkit yang digunakan untuk membuat dan memeriksa private key, Certificate Signing Request (CSR), serta X.509 certificates.

Dua subcommand utama yang dipelajari:

| Command | Fungsi |
|---|---|
| `openssl req` | Membuat CSR dan self-signed certificate |
| `openssl x509` | Memeriksa informasi X.509 certificate |

---

## 2. Tujuan Pembelajaran

Setelah mempelajari materi ini, saya mampu:

1. Memahami perbedaan SSL dan TLS.
2. Memahami fungsi TLS certificates.
3. Menjelaskan authentication dan encryption.
4. Memahami kegunaan OpenSSL di Linux.
5. Memahami konsep X.509 certificate.
6. Memahami private key dan public key.
7. Memahami Certificate Signing Request (CSR).
8. Memahami peran Certificate Authority (CA).
9. Membedakan CSR dan self-signed certificate.
10. Membuat CSR menggunakan OpenSSL.
11. Membuat self-signed certificate.
12. Memeriksa informasi certificate menggunakan OpenSSL.
13. Memahami informasi Subject, Issuer, dan Validity.
14. Menggunakan manual page dan help OpenSSL.

---

## 3. Prasyarat

Sebelum mempelajari materi ini, disarankan memahami:

- Basic Linux commands.
- Linux file dan directory.
- Linux permissions.
- Basic networking.
- Konsep client dan server.
- Basic security concepts.

### Tools yang Digunakan

| Tool | Fungsi |
|---|---|
| Linux Terminal | Menjalankan command |
| OpenSSL | Mengelola cryptographic keys dan certificates |
| Man Pages | Membaca dokumentasi command OpenSSL |

Periksa apakah OpenSSL tersedia:

```bash
openssl version
```

Melihat bantuan OpenSSL:

```bash
openssl
```

---

## 4. Konsep Inti

### 4.1 SSL vs TLS

[Dokumentasi]

SSL merupakan singkatan dari **Secure Sockets Layer**, sedangkan TLS merupakan singkatan dari **Transport Layer Security**.

SSL adalah protokol lama yang memiliki berbagai masalah keamanan. TLS hadir sebagai penerus yang memperbaiki banyak kelemahan SSL.

Walaupun SSL sudah tidak digunakan sebagai protokol modern, istilah SSL masih sering ditemukan pada tools dan dokumentasi.

Contohnya adalah OpenSSL.

Perlu dipahami bahwa OpenSSL juga mendukung TLS modern.

| SSL | TLS |
|---|---|
| Secure Sockets Layer | Transport Layer Security |
| Protokol lama | Protokol modern |
| Memiliki berbagai kelemahan keamanan | Memperbaiki banyak kelemahan SSL |
| Sudah digantikan | Digunakan sebagai penerus SSL |

**Kesimpulan:**

Ketika membahas SSL certificates dalam konteks modern, yang dimaksud umumnya adalah TLS certificates.

### 4.2 What Do Certificates Do?

[Dokumentasi]

TLS/X.509 certificates menangani dua kebutuhan utama ketika data sensitif dikirim melalui jaringan.

**1. Authentication**

Authentication digunakan untuk membuktikan bahwa website yang diakses merupakan website yang benar.

Contoh:

Ketika user membuka `kodekloud.com`, browser perlu memastikan bahwa server yang dihubungi benar-benar server yang mewakili website tersebut, bukan website palsu.

**2. Encryption**

Encryption digunakan untuk melindungi data yang dikirim antara client dan server.

Contoh data sensitif:

- Username.
- Password.
- Credit card information.
- Informasi pribadi.

Dengan koneksi TLS, komunikasi antara client dan server dapat dilindungi menggunakan encryption.

### Ringkasan

| Function | Explanation |
|---|---|
| Authentication | Membuktikan identitas website atau server |
| Encryption | Melindungi data selama komunikasi jaringan |

### 4.3 OpenSSL

[Dokumentasi]

OpenSSL merupakan cryptography toolkit yang umum digunakan di Linux untuk membuat dan mengelola berbagai kebutuhan cryptography.

OpenSSL dapat digunakan untuk:

- Membuat private key dan public key.
- Membuat X.509 certificates.
- Membuat Certificate Signing Requests.
- Message digests.
- Encryption dan decryption.
- SSL/TLS testing.
- S/MIME handling.
- Timestamp requests.

Meskipun namanya menggunakan istilah SSL, OpenSSL juga mendukung TLS modern.

### Melihat Bantuan OpenSSL

```bash
openssl
```

OpenSSL mempunyai banyak subcommands. Beberapa di antaranya:

| Subcommand | Fungsi |
|---|---|
| `req` | Mengelola certificate request dan membuat self-signed certificate |
| `x509` | Memeriksa dan mengelola X.509 certificates |
| `rsa` | Operasi terkait RSA keys |
| `genpkey` | Membuat private key |
| `pkcs12` | Mengelola format PKCS#12 |

Untuk melihat bantuan subcommand:

```bash
openssl req -help
```

```bash
openssl x509 -help
```

Untuk membaca manual:

```bash
man openssl-req
```

```bash
man openssl-x509
```

### 4.4 Private Key

[Transcript]

Private key merupakan kunci rahasia yang digunakan dalam proses cryptography.

Pada proses pembuatan CSR, private key dibuat dan digunakan bersama dengan CSR.

Private key harus dijaga kerahasiaannya karena merupakan bagian penting dari keamanan certificate.

Hal yang perlu diperhatikan:

- Jangan membagikan private key kepada pihak yang tidak berwenang.
- Batasi akses file private key menggunakan Linux permissions.
- Jangan mengunggah private key ke GitHub.
- Gunakan penyimpanan yang aman.

### 4.5 Certificate Signing Request (CSR)

[Dokumentasi]

CSR merupakan singkatan dari **Certificate Signing Request**.

CSR adalah permintaan certificate yang dibuat menggunakan private key dan berisi informasi identitas yang diajukan kepada Certificate Authority (CA).

CSR digunakan ketika kita ingin memperoleh certificate yang ditandatangani oleh CA.

Informasi yang dapat dimasukkan ke dalam CSR meliputi:

- Country.
- State or Province.
- Locality.
- Organization.
- Organizational Unit.
- Common Name.
- Email Address.

### CSR Workflow

```mermaid
flowchart TD
    A["Generate Private Key"] --> B["Create CSR"]
    B --> C["Submit CSR to CA"]
    C --> D["CA Validates Identity"]
    D --> E["CA Signs Certificate"]
    E --> F["Receive Signed Certificate"]
```

[Transcript]

Dalam praktiknya, CSR dikirim kepada Certificate Authority.

CA akan memeriksa dan memvalidasi informasi identitas yang diajukan. Setelah validasi berhasil, CA dapat menerbitkan certificate yang telah ditandatangani.

### 4.6 Distinguished Name (DN)

[Dokumentasi]

Ketika membuat CSR, OpenSSL akan meminta beberapa informasi identitas yang disebut Distinguished Name (DN).

Contoh informasi:

| Field | Penjelasan |
|---|---|
| Country | Negara |
| State or Province | Provinsi atau wilayah |
| Locality | Kota atau lokasi |
| Organization | Nama organisasi |
| Organizational Unit | Unit atau departemen |
| Common Name | Nama atau hostname |
| Email Address | Alamat email |

### 4.7 Common Name (CN) dan Subject Alternative Name (SAN)

[Dokumentasi]

Common Name (CN) secara historis digunakan untuk menunjukkan hostname dari website atau server.

Namun, modern clients mengandalkan **Subject Alternative Name (SAN)** untuk hostname verification.

Contohnya, ketika certificate digunakan untuk `www.example.com`, hostname tersebut harus tercantum pada SAN.

CN dapat tetap disertakan untuk kompatibilitas, tetapi tidak menggantikan kebutuhan SAN pada client modern.

### 4.8 Self-Signed Certificate

[Dokumentasi]

Self-signed certificate merupakan certificate yang dibuat dan ditandatangani menggunakan key sendiri.

Berbeda dengan certificate yang diterbitkan CA, self-signed certificate tidak memerlukan proses pengajuan dan penandatanganan oleh CA publik.

Penggunaan self-signed certificate:

- Development environment.
- Testing environment.
- Internal network.
- Closed environment yang trust store client-nya dapat dikelola.

**Catatan:**

Self-signed certificate tidak otomatis dipercaya oleh browser publik.

Jika digunakan pada internal environment, client perlu dikonfigurasi agar mempercayai certificate tersebut.

---

## 5. CSR vs Self-Signed Certificate

Keduanya memiliki tujuan dan workflow yang berbeda.

| Aspek | CSR | Self-Signed Certificate |
|---|---|---|
| Tujuan | Meminta certificate dari CA | Membuat certificate yang ditandatangani sendiri |
| Penandatangan | CA menandatangani certificate hasil penerbitan | Menggunakan key sendiri |
| Public trust | Dapat dipercaya jika diterbitkan CA yang dipercaya client | Tidak otomatis dipercaya browser publik |
| Penggunaan | Website dan service yang membutuhkan certificate CA | Development dan internal testing |
| OpenSSL command | `openssl req -newkey ...` | `openssl req -x509 ...` |

### Pemilihan Certificate

```mermaid
flowchart TD
    A["Need TLS Certificate"] --> B{"What is the Use Case?"}
    B -->|"Public Website"| C["Generate CSR"]
    C --> D["Submit to CA"]
    D --> E["Receive CA-Signed Certificate"]
    B -->|"Internal Testing"| F["Create Self-Signed Certificate"]
    E --> G["Inspect Certificate"]
    F --> G
```

---

## 6. Generate Private Key and CSR

[Dokumentasi]

OpenSSL dapat membuat private key dan CSR dalam satu command.

### Command

```bash
openssl req -newkey rsa:2048 -keyout key.pem -out req.pem
```

### Penjelasan Command

| Option | Fungsi |
|---|---|
| `req` | Menggunakan subcommand certificate request |
| `-newkey rsa:2048` | Membuat RSA key dengan ukuran 2048 bit |
| `-keyout key.pem` | Menyimpan private key |
| `-out req.pem` | Menyimpan CSR |

### Proses yang Terjadi

1. OpenSSL membuat RSA private key.
2. OpenSSL membuat CSR.
3. OpenSSL meminta passphrase untuk mengenkripsi private key.
4. OpenSSL meminta informasi Distinguished Name.
5. File private key dan CSR dibuat.

### Output Files

```text
key.pem
req.pem
```

### Format CSR

CSR menggunakan format PEM.

Contoh:

```text
-----BEGIN CERTIFICATE REQUEST-----
Base64 Encoded Data
-----END CERTIFICATE REQUEST-----
```

Isi CSR menggunakan Base64 encoding sehingga tidak langsung dapat dibaca seperti file konfigurasi biasa.

### Penggunaan di Dunia Nyata

CSR dikirim kepada Certificate Authority untuk proses validasi dan penerbitan certificate.

---

## 7. Generate Self-Signed Certificate

[Dokumentasi]

Untuk kebutuhan development dan internal testing, OpenSSL dapat membuat self-signed certificate.

### Command

```bash
openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout myprivate.key -out mycertificate.crt
```

### Penjelasan Option

| Option | Fungsi |
|---|---|
| `req` | Subcommand certificate request |
| `-x509` | Membuat self-signed X.509 certificate |
| `-newkey rsa:4096` | Membuat RSA private key berukuran 4096 bit |
| `-nodes` | Tidak mengenkripsi private key dengan passphrase |
| `-days 365` | Masa berlaku certificate selama 365 hari |
| `-keyout` | Menentukan nama file private key |
| `-out` | Menentukan nama file certificate |

### Output Files

```text
myprivate.key
mycertificate.crt
```

### Penjelasan File

| File | Fungsi |
|---|---|
| `myprivate.key` | Private key |
| `mycertificate.crt` | X.509 certificate |

### Catatan Keamanan

Option `-nodes` membuat private key tidak dilindungi passphrase.

Oleh karena itu:

- Batasi permission private key.
- Jangan membagikan private key.
- Jangan menyimpan private key pada repository publik.
- Gunakan secret management untuk kebutuhan production.

---

## 8. Inspecting X.509 Certificates

[Dokumentasi]

Certificate dalam format PEM menggunakan Base64 encoding sehingga tidak mudah dibaca secara langsung.

OpenSSL menyediakan subcommand `x509` untuk menampilkan informasi certificate.

### Command

```bash
openssl x509 -in mycertificate.crt -text -noout
```

### Penjelasan Option

| Option | Fungsi |
|---|---|
| `x509` | Mengelola atau membaca X.509 certificate |
| `-in` | Menentukan file certificate |
| `-text` | Menampilkan informasi dalam bentuk human-readable |
| `-noout` | Tidak menampilkan encoded certificate |

### Informasi Certificate

Contoh output:

```text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            ...
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: ...
        Validity
            Not Before: ...
            Not After : ...
        Subject: ...
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (4096 bit)
```

### Penjelasan Informasi

| Field | Fungsi |
|---|---|
| Version | Versi format certificate |
| Serial Number | Nomor identifikasi certificate |
| Signature Algorithm | Algoritma digital signature |
| Issuer | Pihak yang menerbitkan atau menandatangani certificate |
| Validity | Periode certificate berlaku |
| Not Before | Waktu mulai certificate berlaku |
| Not After | Waktu berakhirnya certificate |
| Subject | Identitas pemilik certificate |
| Subject Public Key Info | Informasi public key |

### Useful X.509 Options

**Menampilkan Subject:**

```bash
openssl x509 -in mycertificate.crt -subject -noout
```

**Menampilkan Issuer:**

```bash
openssl x509 -in mycertificate.crt -issuer -noout
```

**Menampilkan Validity Period:**

```bash
openssl x509 -in mycertificate.crt -dates -noout
```

**Menampilkan Fingerprint:**

```bash
openssl x509 -in mycertificate.crt -fingerprint -noout
```

**Menampilkan Public Key:**

```bash
openssl x509 -in mycertificate.crt -pubkey -noout
```

---

## 9. Workflow / Cara Kerja

### Workflow 1: Publicly Trusted Certificate

```mermaid
flowchart TD
    A["Determine Certificate Requirements"] --> B["Generate Private Key"]
    B --> C["Generate CSR"]
    C --> D["Submit CSR to CA"]
    D --> E["CA Validates Identity"]
    E --> F["CA Issues Certificate"]
    F --> G["Inspect X.509 Certificate"]
    G --> H["Configure Server"]
```

### Workflow 2: Self-Signed Certificate

```mermaid
flowchart TD
    A["Determine Internal Use Case"] --> B["Generate Private Key"]
    B --> C["Create Self-Signed Certificate"]
    C --> D["Inspect Certificate"]
    D --> E["Configure Internal Server"]
    E --> F["Configure Client Trust"]
```

### Mental Model

Ingat dua command utama:

```bash
openssl req
```

Digunakan untuk membuat CSR atau self-signed certificate.

```bash
openssl x509
```

Digunakan untuk memeriksa dan mengelola X.509 certificate.

---

## 10. Cheat Sheet Command

| Command | Fungsi |
|---|---|
| `openssl` | Menampilkan bantuan OpenSSL |
| `openssl req -help` | Menampilkan bantuan subcommand req |
| `openssl x509 -help` | Menampilkan bantuan subcommand x509 |
| `man openssl-req` | Membuka manual req |
| `man openssl-x509` | Membuka manual x509 |
| `openssl req -newkey rsa:2048 -keyout key.pem -out req.pem` | Membuat private key dan CSR |
| `openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout myprivate.key -out mycertificate.crt` | Membuat self-signed certificate |
| `openssl x509 -in mycertificate.crt -text -noout` | Menampilkan detail certificate |
| `openssl x509 -in mycertificate.crt -subject -noout` | Menampilkan Subject |
| `openssl x509 -in mycertificate.crt -issuer -noout` | Menampilkan Issuer |
| `openssl x509 -in mycertificate.crt -dates -noout` | Menampilkan masa berlaku |
| `openssl x509 -in mycertificate.crt -fingerprint -noout` | Menampilkan fingerprint |
| `openssl x509 -in mycertificate.crt -pubkey -noout` | Menampilkan public key |

---

## 11. Penerapan di Production

[Tambahan]

Materi certificate ini sangat relevan dengan pekerjaan DevOps Engineer, Cloud Engineer, dan Site Reliability Engineer.

### 11.1 Web Server

TLS certificate digunakan untuk mengaktifkan HTTPS pada web server seperti Nginx dan Apache.

### 11.2 Reverse Proxy

Reverse proxy dapat menggunakan TLS untuk mengamankan koneksi antara client dan server.

### 11.3 Kubernetes

TLS certificates digunakan untuk mengamankan komunikasi pada Kubernetes, termasuk komunikasi API dan service tertentu.

### 11.4 API Security

API menggunakan HTTPS untuk melindungi komunikasi antara client dan backend service.

### 11.5 Internal Services

Certificate dapat digunakan untuk mengamankan komunikasi antar-service pada internal network.

### Contoh Production Scenario

Sebagai DevOps Engineer, kamu menerima laporan bahwa website internal tidak dapat diakses menggunakan HTTPS.

Hal yang perlu diperiksa:

1. Apakah certificate tersedia?
2. Apakah private key tersedia?
3. Apakah certificate sudah expired?
4. Apakah hostname sesuai?
5. Apakah Issuer sesuai?
6. Apakah client mempercayai certificate?

---

## 12. Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Certificate tidak dipercaya browser | Self-signed atau CA tidak dipercaya | Periksa Issuer dan trust configuration |
| Certificate expired | Masa berlaku berakhir | Periksa `-dates` |
| Hostname mismatch | Hostname tidak sesuai SAN | Periksa SAN |
| Private key tidak dapat digunakan | File salah atau permission bermasalah | Periksa file key dan permission |
| OpenSSL command tidak dipahami | Banyaknya subcommand dan option | Gunakan `-help` atau manual |
| CSR tidak diterima CA | Informasi atau validasi identitas bermasalah | Periksa CSR dan persyaratan CA |

### Useful Investigation Commands

```bash
openssl req -help
```

```bash
openssl x509 -help
```

```bash
man openssl-req
```

```bash
man openssl-x509
```

---

## 13. Glossary

| Term | Definition |
|---|---|
| SSL | Secure Sockets Layer, protokol lama |
| TLS | Transport Layer Security |
| X.509 | Standar format digital certificate |
| OpenSSL | Cryptography toolkit |
| Certificate | Identitas digital yang memuat informasi pemilik dan public key |
| Private Key | Kunci rahasia yang harus dilindungi |
| Public Key | Kunci publik yang dapat dibagikan |
| CSR | Certificate Signing Request |
| CA | Certificate Authority |
| DN | Distinguished Name |
| CN | Common Name |
| SAN | Subject Alternative Name |
| PEM | Format penyimpanan certificate, key, dan CSR berbasis Base64 |
| Self-Signed | Certificate yang ditandatangani menggunakan key sendiri |
| Fingerprint | Nilai hash untuk mengidentifikasi certificate |
| Issuer | Pihak yang menerbitkan atau menandatangani certificate |
| Subject | Identitas pemilik certificate |
| Validity | Periode berlakunya certificate |

---

## 14. Knowledge Check

Jawab pertanyaan berikut setelah mempelajari materi.

1. Apa perbedaan SSL dan TLS?
2. Apa dua fungsi utama TLS certificate?
3. Apa kegunaan OpenSSL di Linux?
4. Apa perbedaan `openssl req` dan `openssl x509`?
5. Apa fungsi CSR?
6. Apa peran Certificate Authority?
7. Apa perbedaan CSR dan self-signed certificate?
8. Apa fungsi option `-newkey rsa:2048`?
9. Apa fungsi option `-nodes`?
10. Mengapa private key harus dijaga kerahasiaannya?
11. Apa fungsi Common Name?
12. Mengapa SAN penting untuk hostname verification?
13. Apa fungsi `openssl x509 -text -noout`?
14. Bagaimana cara memeriksa masa berlaku certificate?
15. Mengapa self-signed certificate tidak otomatis dipercaya browser publik?

---

## 15. Yang Saya Pelajari

Setelah mempelajari materi ini, saya memahami bahwa:

1. SSL merupakan protokol lama yang telah digantikan TLS.
2. TLS certificates membantu authentication dan encryption.
3. OpenSSL merupakan toolkit cryptography yang digunakan di Linux.
4. CSR digunakan untuk meminta certificate dari Certificate Authority.
5. Private key harus dijaga kerahasiaannya.
6. Self-signed certificate dapat digunakan untuk development dan internal testing.
7. `openssl req` digunakan untuk membuat CSR dan self-signed certificate.
8. `openssl x509` digunakan untuk memeriksa informasi certificate.
9. Certificate memiliki informasi Subject, Issuer, Serial Number, dan Validity.
10. SAN penting untuk hostname verification pada modern clients.

---

## 16. Checklist Pembelajaran

### SSL/TLS Concepts

- [ ] Memahami SSL.
- [ ] Memahami TLS.
- [ ] Memahami authentication.
- [ ] Memahami encryption.
- [ ] Memahami X.509 certificate.

### OpenSSL

- [ ] Memahami fungsi OpenSSL.
- [ ] Memahami subcommand `req`.
- [ ] Memahami subcommand `x509`.
- [ ] Memahami penggunaan `-help`.
- [ ] Memahami penggunaan manual page.

### CSR and Certificates

- [ ] Memahami private key.
- [ ] Memahami public key.
- [ ] Memahami CSR.
- [ ] Memahami CA.
- [ ] Memahami Distinguished Name.
- [ ] Memahami Common Name.
- [ ] Memahami Subject Alternative Name.
- [ ] Memahami self-signed certificate.
- [ ] Memahami perbedaan CSR dan self-signed certificate.

### Certificate Inspection

- [ ] Memahami Subject.
- [ ] Memahami Issuer.
- [ ] Memahami Validity.
- [ ] Memahami Fingerprint.
- [ ] Memahami Public Key information.

---

## 17. Hands-on Lab

> **Status:** Belum dikerjakan.

Hands-on Lab akan dibuat setelah seluruh materi Theory selesai dipelajari.

Rencana praktik:

1. Memeriksa OpenSSL pada Linux.
2. Melihat bantuan dan manual OpenSSL.
3. Membuat private key dan CSR.
4. Memeriksa isi CSR.
5. Membuat self-signed certificate.
6. Memeriksa informasi X.509 certificate.
7. Memeriksa Subject dan Issuer.
8. Memeriksa Validity Period.
9. Memeriksa Fingerprint dan Public Key.
10. Memverifikasi file dan Linux permissions.

---

## 18. Referensi

**Primary Source:**

KodeKloud — Linux Foundation Certified System Administrator (LFCS)

**Lesson:** Work With SSL Certificates

**Documentation Topics:**

- SSL vs TLS
- What Do Certificates Do?
- OpenSSL
- Certificate Signing Requests
- Self-Signed Certificates
- Inspecting X.509 Certificates

**Official References:**

- OpenSSL: https://www.openssl.org/
- X.509 Certificate Standard (RFC 5280): https://datatracker.ietf.org/doc/html/rfc5280
- TLS 1.3 (RFC 8446): https://datatracker.ietf.org/doc/html/rfc8446
- Let's Encrypt: https://letsencrypt.org/

---

## 19. Source Notes

- **[Dokumentasi]** Menjadi sumber utama penjelasan SSL/TLS, OpenSSL, CSR, self-signed certificate, dan pemeriksaan X.509.
- **[Transcript]** Digunakan untuk memperjelas alur kerja certificate, peran CA, pembuatan private key dan CSR, serta penggunaan manual OpenSSL.
- **[Tambahan]** Penerapan production dan troubleshooting diberikan sebagai konteks untuk menghubungkan materi dengan pekerjaan DevOps, Cloud, dan SRE.
- **[Dokumentasi]** Materi menekankan penggunaan `openssl req` dan `openssl x509` sebagai dua subcommand utama.
- **Catatan:** Hands-on Lab belum dikerjakan. Lab akan dibuat setelah Theory selesai dipelajari.