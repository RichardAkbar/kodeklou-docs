# Lab: Work With SSL Certificates

> **Level:** Beginner – Intermediate  
> **Category:** Linux Administration / Linux Security  
> **Duration:** 60–90 minutes  
> **Environment:** KodeKloud Linux Playground / Ubuntu Linux  
> **Source:** KodeKloud — Linux Foundation Certified System Administrator (LFCS)  
> **Related Topic:** SSL/TLS Certificates, X.509, CSR, OpenSSL

---

## 1. Tujuan

Setelah menyelesaikan lab ini, saya mampu:

1. Memeriksa ketersediaan OpenSSL pada Linux.
2. Memahami penggunaan OpenSSL subcommands.
3. Menggunakan manual dan help OpenSSL.
4. Membuat RSA private key.
5. Membuat Certificate Signing Request (CSR).
6. Memahami Distinguished Name (DN).
7. Memeriksa informasi CSR.
8. Membuat Self-Signed X.509 Certificate.
9. Memahami perbedaan CSR dan Self-Signed Certificate.
10. Memeriksa informasi X.509 Certificate.
11. Memeriksa Subject dan Issuer.
12. Memeriksa Validity Period.
13. Memeriksa Certificate Fingerprint.
14. Mengekstrak Public Key dari Certificate.
15. Mengamankan private key menggunakan Linux permissions.
16. Melakukan troubleshooting certificate.

---

## 2. Skenario

Kamu bekerja sebagai Junior Linux System Administrator pada perusahaan yang sedang mengembangkan aplikasi internal.

Senior Engineer meminta kamu menyiapkan certificate untuk kebutuhan komunikasi HTTPS pada environment internal.

Ada dua kebutuhan yang harus diselesaikan:

**Task A — Public Certificate Request**

Tim membutuhkan certificate yang nantinya akan diajukan kepada Certificate Authority (CA).

Kamu harus:

- Membuat private key.
- Membuat Certificate Signing Request.
- Memeriksa informasi CSR.
- Menyiapkan CSR untuk dikirim kepada CA.

**Task B — Internal Testing Certificate**

Tim juga membutuhkan certificate untuk kebutuhan development dan testing internal.

Kamu harus:

- Membuat private key.
- Membuat self-signed certificate.
- Memeriksa informasi certificate.
- Memeriksa Subject, Issuer, dan Validity.
- Memastikan private key tidak dapat diakses oleh user yang tidak berwenang.

**Target akhir:**

```text
                    Linux Server
                         |
                         v
                      OpenSSL
                         |
              +----------+----------+
              |                     |
              v                     v
        CSR Workflow          Self-Signed Workflow
              |                     |
              v                     v
        Private Key           Private Key
              |                     |
              v                     v
             CSR              Self-Signed Cert
              |                     |
              v                     v
        Submit to CA          Internal Testing
              |                     |
              v                     v
       Signed Certificate     Inspect Certificate
```

Working directory:

```text
/tmp/ssl-lab
```

---

## 3. Prasyarat

Sebelum memulai, pastikan:

- Linux Playground sudah tersedia.
- Terminal dapat digunakan.
- User memiliki akses `sudo`.
- Memahami basic Linux commands.
- Memahami file permissions.
- Memahami konsep client dan server.

### Periksa Environment

```bash
whoami
hostname
uname -a
```

Periksa akses administrator:

```bash
sudo -v
```

### Command yang Digunakan

| Command | Fungsi |
|---|---|
| `openssl` | Cryptography toolkit |
| `openssl version` | Memeriksa versi OpenSSL |
| `openssl req` | Membuat CSR dan self-signed certificate |
| `openssl x509` | Memeriksa X.509 certificate |
| `openssl pkey` | Memeriksa informasi private key |
| `openssl req -verify` | Memverifikasi signature CSR |
| `chmod` | Mengubah file permissions |
| `ls -l` | Memeriksa file dan permissions |
| `stat` | Memeriksa metadata file |
| `cat` | Membaca file |
| `mkdir` | Membuat directory |
| `find` | Mencari file |
| `file` | Memeriksa tipe file |

> `openssl pkey` digunakan sebagai tambahan untuk membantu memeriksa private key. Fokus utama materi KodeKloud tetap pada `openssl req` dan `openssl x509`.

---

## 4. Arsitektur Lab

### Certificate Architecture

```mermaid
flowchart TD
    A["Linux Server"] --> B["OpenSSL"]
    B --> C["CSR Workflow"]
    B --> D["Self-Signed Workflow"]

    C --> E["Private Key"]
    C --> F["Certificate Signing Request"]
    F --> G["Certificate Authority"]

    D --> H["Private Key"]
    D --> I["Self-Signed Certificate"]

    I --> J["X.509 Inspection"]
    G --> K["CA-Signed Certificate"]
    K --> J

    J --> L["Subject"]
    J --> M["Issuer"]
    J --> N["Validity"]
    J --> O["Fingerprint"]
```

### Target Directory Structure

```text
/tmp/ssl-lab/
│
├── csr/
│   ├── private/
│   │   └── server.key
│   │
│   └── server.csr
│
├── self-signed/
│   ├── private/
│   │   └── server.key
│   │
│   └── server.crt
│
└── reports/
    ├── csr-info.txt
    └── certificate-info.txt
```

### Target Certificate Information

| Component | Target |
|---|---|
| Organization | Richard DevOps Lab |
| Organizational Unit | Linux Administration |
| Country | ID |
| Common Name | internal.example.local |
| RSA Key Size — CSR | 2048 bits |
| RSA Key Size — Self-Signed | 4096 bits |
| Self-Signed Validity | 365 days |
| Certificate Format | X.509 |
| File Format | PEM |

> Nama domain `internal.example.local` hanya digunakan sebagai contoh lab, bukan domain publik yang benar-benar dimiliki.

---

# 5. Task 1 — Prepare OpenSSL Environment

## Objective

Memeriksa apakah OpenSSL tersedia dan memahami command dasar untuk mengakses dokumentasinya.

### Step 1: Check OpenSSL Version

```bash
openssl version
```

### Expected Result

Contoh:

```text
OpenSSL 3.x.x ...
```

Versi aktual dapat berbeda tergantung Linux Playground.

### Step 2: Display OpenSSL Help

```bash
openssl
```

Perhatikan daftar subcommands yang tersedia.

### Step 3: Display Request Help

```bash
openssl req -help
```

### Step 4: Display X.509 Help

```bash
openssl x509 -help
```

### Step 5: Inspect OpenSSL Manual

```bash
man openssl-req
```

Tekan `/`, masukkan:

```text
EXAMPLES
```

Tekan Enter untuk mencari bagian examples.

Keluar dari manual dengan:

```text
q
```

Lanjutkan:

```bash
man openssl-x509
```

### Step 6: Verify OpenSSL Installation

```bash
command -v openssl
openssl version
```

### Expected Result

- OpenSSL dapat dijalankan.
- Subcommand `req` tersedia.
- Subcommand `x509` tersedia.
- Manual OpenSSL dapat dibuka jika paket manual tersedia.

### Checkpoint

- [ ] OpenSSL berhasil diperiksa.
- [ ] Versi OpenSSL berhasil ditampilkan.
- [ ] Help `openssl req` berhasil dibuka.
- [ ] Help `openssl x509` berhasil dibuka.
- [ ] Memahami penggunaan manual page.

---

# 6. Task 2 — Create Lab Directory Structure

## Objective

Mempersiapkan directory untuk menyimpan private key, CSR, certificate, dan report.

### Step 1: Create Working Directory

```bash
mkdir -p /tmp/ssl-lab/csr/private
mkdir -p /tmp/ssl-lab/self-signed/private
mkdir -p /tmp/ssl-lab/reports
```

### Step 2: Inspect Directory Structure

```bash
find /tmp/ssl-lab -maxdepth 3 -type d
```

### Expected Output

```text
/tmp/ssl-lab
/tmp/ssl-lab/csr
/tmp/ssl-lab/csr/private
/tmp/ssl-lab/self-signed
/tmp/ssl-lab/self-signed/private
/tmp/ssl-lab/reports
```

### Step 3: Set Private Directory Permissions

```bash
chmod 700 /tmp/ssl-lab/csr/private
chmod 700 /tmp/ssl-lab/self-signed/private
```

### Step 4: Verify Permissions

```bash
ls -ld /tmp/ssl-lab/csr/private
ls -ld /tmp/ssl-lab/self-signed/private
```

Expected permissions:

```text
drwx------ ... private
drwx------ ... private
```

### Checkpoint

- [ ] Working directory berhasil dibuat.
- [ ] CSR directory berhasil dibuat.
- [ ] Self-signed directory berhasil dibuat.
- [ ] Reports directory berhasil dibuat.
- [ ] Private directory permissions berhasil diatur.

---

# 7. Task 3 — Generate Private Key and CSR

## Objective

Membuat RSA private key dan Certificate Signing Request menggunakan OpenSSL.

### Scenario

Perusahaan membutuhkan CSR untuk mengajukan certificate kepada Certificate Authority.

Kamu diminta membuat private key dan CSR untuk hostname:

```text
internal.example.local
```

### Step 1: Generate Private Key and CSR

Jalankan:

```bash
openssl req -newkey rsa:2048 \
-keyout /tmp/ssl-lab/csr/private/server.key \
-out /tmp/ssl-lab/csr/server.csr
```

### Step 2: Enter Passphrase

OpenSSL akan meminta passphrase untuk melindungi private key.

Masukkan passphrase yang kuat dan simpan secara aman untuk keperluan lab.

> Terminal biasanya tidak menampilkan karakter ketika passphrase diketik. Ini merupakan perilaku normal.

### Step 3: Enter Distinguished Name

Isi informasi berikut ketika OpenSSL meminta input:

```text
Country Name: ID
State or Province Name: West Java
Locality Name: Bandung
Organization Name: Richard DevOps Lab
Organizational Unit Name: Linux Administration
Common Name: internal.example.local
Email Address: devops@example.local
```

Nilai ini merupakan identitas contoh untuk lab.

### Step 4: Inspect Generated Files

```bash
ls -l /tmp/ssl-lab/csr/
ls -l /tmp/ssl-lab/csr/private/
```

### Expected Result

```text
/tmp/ssl-lab/csr/
├── private/
│   └── server.key
└── server.csr
```

### Step 5: Inspect CSR Format

```bash
head -n 2 /tmp/ssl-lab/csr/server.csr
```

Expected output:

```text
-----BEGIN CERTIFICATE REQUEST-----
Base64 Encoded Data
```

Akhir file:

```bash
tail -n 2 /tmp/ssl-lab/csr/server.csr
```

Expected:

```text
Base64 Encoded Data
-----END CERTIFICATE REQUEST-----
```

### Step 6: Inspect Private Key Header

```bash
head -n 1 /tmp/ssl-lab/csr/private/server.key
```

Header dapat menunjukkan bahwa private key menggunakan format encrypted PEM.

### Checkpoint

- [ ] RSA private key berhasil dibuat.
- [ ] CSR berhasil dibuat.
- [ ] Passphrase berhasil ditentukan.
- [ ] DN berhasil diisi.
- [ ] File `server.key` tersedia.
- [ ] File `server.csr` tersedia.
- [ ] Format PEM berhasil diperiksa.

---

# 8. Task 4 — Inspect and Verify CSR

## Objective

Memeriksa informasi CSR dan memverifikasi signature menggunakan OpenSSL.

### Step 1: Display CSR Information

```bash
openssl req -in /tmp/ssl-lab/csr/server.csr -text -noout
```

Masukkan passphrase private key jika diminta oleh OpenSSL.

### Expected Information

Perhatikan bagian:

```text
Certificate Request:
    Data:
        Version: ...
        Subject: ...
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
```

### Step 2: Inspect CSR Subject

```bash
openssl req -in /tmp/ssl-lab/csr/server.csr -subject -noout
```

Expected information:

```text
subject=...
```

Pastikan Subject menunjukkan informasi identitas yang sudah dimasukkan.

### Step 3: Verify CSR Signature

```bash
openssl req -in /tmp/ssl-lab/csr/server.csr -verify -noout
```

Expected output:

```text
Certificate request self-signature verify OK
```

### Step 4: Save CSR Information

```bash
openssl req -in /tmp/ssl-lab/csr/server.csr -text -noout > /tmp/ssl-lab/reports/csr-info.txt
```

### Step 5: Inspect Report

```bash
less /tmp/ssl-lab/reports/csr-info.txt
```

Tekan `q` untuk keluar.

### Checkpoint

- [ ] CSR berhasil dibaca.
- [ ] Subject berhasil diperiksa.
- [ ] RSA public key size berhasil diperiksa.
- [ ] CSR signature berhasil diverifikasi.
- [ ] CSR report berhasil dibuat.

---

# 9. Task 5 — Generate Self-Signed X.509 Certificate

## Objective

Membuat self-signed X.509 certificate menggunakan OpenSSL.

### Scenario

Tim internal membutuhkan certificate untuk development dan testing.

Certificate ini tidak akan diajukan ke CA publik.

### Step 1: Generate Self-Signed Certificate

Jalankan:

```bash
openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
-keyout /tmp/ssl-lab/self-signed/private/server.key \
-out /tmp/ssl-lab/self-signed/server.crt
```

### Step 2: Enter Distinguished Name

Masukkan informasi:

```text
Country Name: ID
State or Province Name: West Java
Locality Name: Bandung
Organization Name: Richard DevOps Lab
Organizational Unit Name: Linux Administration
Common Name: internal.example.local
Email Address: devops@example.local
```

### Step 3: Inspect Generated Files

```bash
ls -l /tmp/ssl-lab/self-signed/
ls -l /tmp/ssl-lab/self-signed/private/
```

### Expected Result

```text
/tmp/ssl-lab/self-signed/
├── private/
│   └── server.key
└── server.crt
```

### Step 4: Inspect Certificate Header

```bash
head -n 1 /tmp/ssl-lab/self-signed/server.crt
```

Expected:

```text
-----BEGIN CERTIFICATE-----
```

### Step 5: Inspect Private Key Header

```bash
head -n 1 /tmp/ssl-lab/self-signed/private/server.key
```

Karena command menggunakan `-nodes`, private key dibuat tanpa passphrase.

### Step 6: Set Private Key Permissions

```bash
chmod 600 /tmp/ssl-lab/self-signed/private/server.key
```

### Step 7: Verify Permissions

```bash
ls -l /tmp/ssl-lab/self-signed/private/server.key
```

Expected permission:

```text
-rw------- ... server.key
```

### Checkpoint

- [ ] Self-signed certificate berhasil dibuat.
- [ ] RSA 4096-bit private key berhasil dibuat.
- [ ] Certificate berhasil dibuat.
- [ ] Common Name berhasil diisi.
- [ ] Certificate PEM header berhasil diperiksa.
- [ ] Private key permissions berhasil diatur menjadi 600.

---

# 10. Task 6 — Inspect X.509 Certificate

## Objective

Memeriksa informasi certificate menggunakan subcommand `openssl x509`.

### Step 1: Display Full Certificate Information

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-text -noout
```

### Expected Information

```text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            ...
        Signature Algorithm: ...
        Issuer: ...
        Validity
            Not Before: ...
            Not After : ...
        Subject: ...
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (4096 bit)
```

### Step 2: Inspect Certificate Subject

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-subject -noout
```

### Step 3: Inspect Certificate Issuer

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-issuer -noout
```

### Expected Result

Pada self-signed certificate, Subject dan Issuer umumnya menunjukkan identitas yang sama.

### Step 4: Inspect Certificate Validity

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-dates -noout
```

Expected information:

```text
notBefore=...
notAfter=...
```

### Step 5: Inspect Certificate Fingerprint

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-fingerprint -noout
```

### Step 6: Inspect Certificate Public Key

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-pubkey -noout
```

### Step 7: Save Certificate Information

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-text -noout > /tmp/ssl-lab/reports/certificate-info.txt
```

### Step 8: Verify Report

```bash
ls -l /tmp/ssl-lab/reports/
```

```bash
less /tmp/ssl-lab/reports/certificate-info.txt
```

### Checkpoint

- [ ] Certificate berhasil dibaca.
- [ ] Subject berhasil diperiksa.
- [ ] Issuer berhasil diperiksa.
- [ ] Validity period berhasil diperiksa.
- [ ] Fingerprint berhasil ditampilkan.
- [ ] Public key berhasil ditampilkan.
- [ ] Certificate report berhasil dibuat.

---

# 11. Task 7 — Verify Certificate and Private Key

## Objective

Memeriksa apakah certificate dan private key yang dibuat dapat dibaca serta memiliki public key yang saling cocok.

### Step 1: Inspect Private Key

```bash
openssl pkey \
-in /tmp/ssl-lab/self-signed/private/server.key \
-check -noout
```

Expected output:

```text
Key is valid
```

### Step 2: Extract Public Key from Certificate

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-pubkey -noout > /tmp/ssl-lab/reports/certificate-public.pem
```

### Step 3: Extract Public Key from Private Key

```bash
openssl pkey \
-in /tmp/ssl-lab/self-signed/private/server.key \
-pubout > /tmp/ssl-lab/reports/private-key-public.pem
```

### Step 4: Compare Public Keys

```bash
diff /tmp/ssl-lab/reports/certificate-public.pem \
/tmp/ssl-lab/reports/private-key-public.pem
```

Expected result:

```text
```

Tidak ada output berarti kedua file memiliki isi public key yang sama.

### Step 5: Verify Certificate Self-Signature

```bash
openssl verify \
-CAfile /tmp/ssl-lab/self-signed/server.crt \
/tmp/ssl-lab/self-signed/server.crt
```

Expected output:

```text
/tmp/ssl-lab/self-signed/server.crt: OK
```

> Pengujian ini memverifikasi certificate terhadap certificate yang sama sebagai trust anchor. Ini tidak berarti browser publik otomatis mempercayai certificate tersebut.

### Checkpoint

- [ ] Private key berhasil diperiksa.
- [ ] Public key dari certificate berhasil diekstrak.
- [ ] Public key dari private key berhasil diekstrak.
- [ ] Kedua public key berhasil dibandingkan.
- [ ] Self-signed certificate berhasil diverifikasi menggunakan dirinya sendiri.

---

# 12. Task 8 — Understand Certificate Validity and Trust

## Objective

Memahami masa berlaku certificate dan perbedaan antara certificate yang valid secara struktur dengan certificate yang dipercaya client.

### Step 1: Inspect Validity Period

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-dates -noout
```

### Step 2: Inspect Subject and Issuer

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-subject -issuer -noout
```

### Step 3: Inspect Certificate Details

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-text -noout
```

### Step 4: Understand Self-Signed Trust

Self-signed certificate dibuat dan ditandatangani menggunakan key sendiri.

Certificate tersebut dapat digunakan pada environment internal jika client dikonfigurasi untuk mempercayainya.

Namun, browser publik tidak otomatis mempercayainya.

### Step 5: Compare CSR and Self-Signed Files

```bash
find /tmp/ssl-lab -maxdepth 4 -type f
```

### Comparison

| Item | CSR Workflow | Self-Signed Workflow |
|---|---|---|
| Private Key | Ada | Ada |
| CSR | Ada | Tidak wajib |
| Certificate | Menunggu CA | Dibuat langsung |
| Signer | CA | Key sendiri |
| Typical Use | Certificate issuance | Internal testing |

### Checkpoint

- [ ] Validity period berhasil diperiksa.
- [ ] Subject berhasil diperiksa.
- [ ] Issuer berhasil diperiksa.
- [ ] Memahami self-signed trust.
- [ ] Memahami perbedaan CSR dan self-signed certificate.

---

# 13. Task 9 — Negative Test: Certificate Investigation

## Objective

Melakukan troubleshooting ketika certificate atau private key tidak dapat dibaca atau tidak sesuai.

### Scenario

Developer melaporkan bahwa aplikasi internal gagal menggunakan certificate.

Kamu diminta melakukan investigation sebelum memberikan certificate pengganti.

### Step 1: Inspect Certificate File

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-text -noout
```

### Step 2: Test Invalid Certificate Path

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/not-found.crt \
-text -noout
```

Expected result:

OpenSSL memberikan error karena file tidak ditemukan.

### Step 3: Test Invalid Certificate Content

Buat file yang bukan certificate:

```bash
echo "This is not a certificate" > /tmp/ssl-lab/invalid.crt
```

Coba periksa:

```bash
openssl x509 -in /tmp/ssl-lab/invalid.crt -text -noout
```

Expected result:

OpenSSL gagal membaca file sebagai X.509 certificate.

### Step 4: Investigate Private Key Permission

```bash
ls -l /tmp/ssl-lab/self-signed/private/server.key
```

Pastikan permission:

```text
-rw-------
```

### Step 5: Test CSR Verification

```bash
openssl req \
-in /tmp/ssl-lab/csr/server.csr \
-verify -noout
```

Jika berhasil, OpenSSL akan menampilkan:

```text
Certificate request self-signature verify OK
```

### Step 6: Inspect Certificate Expiration Information

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-dates -noout
```

Periksa nilai `notAfter`.

### Step 7: Investigate Hostname Information

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-text -noout
```

Periksa informasi Subject Alternative Name jika tersedia.

> Certificate yang dibuat menggunakan command dasar pada materi KodeKloud belum tentu memiliki SAN. Common Name saja tidak boleh dianggap cukup untuk hostname verification pada modern clients.

### Checkpoint

- [ ] Invalid file path berhasil diinvestigasi.
- [ ] Invalid certificate berhasil dikenali.
- [ ] Private key permissions berhasil diperiksa.
- [ ] CSR signature berhasil diverifikasi.
- [ ] Certificate validity berhasil diperiksa.
- [ ] Memahami pentingnya SAN untuk hostname verification.

---

# 14. Task 10 — Final Certificate Investigation

## Objective

Menggabungkan seluruh kemampuan OpenSSL untuk menyelesaikan investigation certificate.

### Scenario

Senior Engineer meminta laporan akhir yang mencakup:

1. Informasi OpenSSL.
2. Informasi CSR.
3. CSR signature verification.
4. Informasi self-signed certificate.
5. Subject dan Issuer.
6. Validity period.
7. Fingerprint.
8. Private key permission.
9. Public key comparison.

### Investigation 1: Check OpenSSL

```bash
openssl version
```

### Investigation 2: Verify CSR

```bash
openssl req \
-in /tmp/ssl-lab/csr/server.csr \
-verify -noout
```

### Investigation 3: Inspect CSR Subject

```bash
openssl req \
-in /tmp/ssl-lab/csr/server.csr \
-subject -noout
```

### Investigation 4: Inspect Certificate Subject

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-subject -noout
```

### Investigation 5: Inspect Certificate Issuer

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-issuer -noout
```

### Investigation 6: Inspect Validity

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-dates -noout
```

### Investigation 7: Inspect Fingerprint

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-fingerprint -noout
```

### Investigation 8: Verify Private Key

```bash
openssl pkey \
-in /tmp/ssl-lab/self-signed/private/server.key \
-check -noout
```

### Investigation 9: Inspect Permissions

```bash
ls -l /tmp/ssl-lab/csr/private/
ls -l /tmp/ssl-lab/self-signed/private/
```

### Investigation 10: Inspect Final Files

```bash
find /tmp/ssl-lab -maxdepth 4 -type f
```

### Final Expected Directory Structure

```text
/tmp/ssl-lab/
│
├── csr/
│   ├── private/
│   │   └── server.key
│   └── server.csr
│
├── self-signed/
│   ├── private/
│   │   └── server.key
│   └── server.crt
│
├── reports/
│   ├── csr-info.txt
│   ├── certificate-info.txt
│   ├── certificate-public.pem
│   └── private-key-public.pem
│
└── invalid.crt
```

### Checkpoint

- [ ] OpenSSL version berhasil diperiksa.
- [ ] CSR signature berhasil diverifikasi.
- [ ] CSR Subject berhasil diperiksa.
- [ ] Certificate Subject berhasil diperiksa.
- [ ] Certificate Issuer berhasil diperiksa.
- [ ] Validity berhasil diperiksa.
- [ ] Fingerprint berhasil diperiksa.
- [ ] Private key berhasil diperiksa.
- [ ] Permissions berhasil diperiksa.
- [ ] Final investigation selesai.

---

# 15. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `openssl: command not found` | OpenSSL belum tersedia | Periksa instalasi OpenSSL |
| Error membaca certificate | File salah atau bukan certificate | Periksa path dan format file |
| CSR tidak dapat diverifikasi | CSR rusak atau signature tidak valid | Periksa CSR dan private key |
| Certificate expired | Masa berlaku sudah berakhir | Periksa `-dates` |
| Hostname mismatch | SAN tidak sesuai hostname | Periksa SAN certificate |
| Private key tidak dapat dibaca | Permission atau passphrase bermasalah | Periksa file permissions dan passphrase |
| Certificate tidak dipercaya | Self-signed atau CA tidak dipercaya | Periksa trust configuration |
| Subject tidak sesuai | DN salah ketika membuat CSR | Periksa informasi CSR |

### Useful Investigation Commands

```bash
openssl version
```

```bash
openssl req -help
```

```bash
openssl x509 -help
```

```bash
openssl req -in server.csr -text -noout
```

```bash
openssl req -in server.csr -verify -noout
```

```bash
openssl x509 -in server.crt -text -noout
```

```bash
openssl x509 -in server.crt -dates -noout
```

```bash
openssl pkey -in server.key -check -noout
```

---

# 16. Cheat Sheet

| Command | Fungsi |
|---|---|
| `openssl version` | Memeriksa versi OpenSSL |
| `openssl` | Menampilkan bantuan OpenSSL |
| `openssl req -help` | Bantuan subcommand req |
| `openssl x509 -help` | Bantuan subcommand x509 |
| `man openssl-req` | Manual CSR |
| `man openssl-x509` | Manual X.509 |
| `openssl req -newkey rsa:2048 -keyout key.pem -out req.pem` | Membuat private key dan CSR |
| `openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout key.pem -out cert.crt` | Membuat self-signed certificate |
| `openssl req -in req.pem -text -noout` | Memeriksa CSR |
| `openssl req -in req.pem -verify -noout` | Memverifikasi CSR |
| `openssl x509 -in cert.crt -text -noout` | Memeriksa certificate |
| `openssl x509 -in cert.crt -subject -noout` | Memeriksa Subject |
| `openssl x509 -in cert.crt -issuer -noout` | Memeriksa Issuer |
| `openssl x509 -in cert.crt -dates -noout` | Memeriksa Validity |
| `openssl x509 -in cert.crt -fingerprint -noout` | Memeriksa Fingerprint |
| `openssl x509 -in cert.crt -pubkey -noout` | Mengambil Public Key |
| `openssl pkey -in key.pem -check -noout` | Memeriksa Private Key |

---

# 17. Additional Challenge

## Challenge 1 — Generate a Second CSR

Buat CSR baru menggunakan RSA 2048-bit untuk hostname:

```text
api.example.local
```

Simpan sebagai:

```text
/tmp/ssl-lab/csr/api.csr
```

Private key disimpan di:

```text
/tmp/ssl-lab/csr/private/api.key
```

<details>
<summary>Show Solution</summary>

```bash
openssl req -newkey rsa:2048 \
-keyout /tmp/ssl-lab/csr/private/api.key \
-out /tmp/ssl-lab/csr/api.csr
```

Masukkan DN sesuai informasi yang diminta.

Verifikasi:

```bash
openssl req \
-in /tmp/ssl-lab/csr/api.csr \
-verify -noout
```

</details>

## Challenge 2 — Inspect Certificate Validity

Tampilkan hanya tanggal mulai dan berakhirnya certificate.

<details>
<summary>Show Solution</summary>

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-dates -noout
```

</details>

## Challenge 3 — Extract Certificate Fingerprint

Tampilkan fingerprint certificate.

<details>
<summary>Show Solution</summary>

```bash
openssl x509 \
-in /tmp/ssl-lab/self-signed/server.crt \
-fingerprint -noout
```

</details>

## Challenge 4 — Verify Private Key

Periksa apakah private key dapat digunakan.

<details>
<summary>Show Solution</summary>

```bash
openssl pkey \
-in /tmp/ssl-lab/self-signed/private/server.key \
-check -noout
```

</details>

## Challenge 5 — Secure Private Key

Pastikan hanya owner yang dapat membaca dan menulis private key.

<details>
<summary>Show Solution</summary>

```bash
chmod 600 /tmp/ssl-lab/self-signed/private/server.key
```

Verifikasi:

```bash
ls -l /tmp/ssl-lab/self-signed/private/server.key
```

</details>

---

# 18. Cleanup

## Objective

Menghapus seluruh file dan directory yang dibuat selama lab.

> [!WARNING]
> Pastikan path yang akan dihapus benar. Jangan menghapus directory certificate sistem seperti `/etc/ssl` atau `/etc/pki`.

### Step 1: Inspect Lab Directory

```bash
find /tmp/ssl-lab -maxdepth 4 -print
```

### Step 2: Remove Lab Directory

```bash
rm -r /tmp/ssl-lab
```

Jika file dimiliki oleh user lain atau tidak dapat dihapus, periksa ownership terlebih dahulu sebelum menggunakan `sudo`.

### Step 3: Verify Cleanup

```bash
ls -ld /tmp/ssl-lab
```

Expected result:

```text
No such file or directory
```

### Checkpoint

- [ ] CSR sudah diperiksa.
- [ ] Certificate sudah diperiksa.
- [ ] Reports sudah diperiksa.
- [ ] Lab directory berhasil dihapus.
- [ ] Cleanup berhasil diverifikasi.

---

# 19. Screenshot Documentation Guide

Screenshot harus diambil dari terminal setelah command berhasil dijalankan.

Pastikan screenshot memperlihatkan command dan output yang relevan.

| No. | Screenshot | Command / Aktivitas | Bagian yang Harus Terlihat |
|---|---|---|---|
| 1 | Environment Check | `openssl version` | Versi OpenSSL |
| 2 | OpenSSL Help | `openssl req -help` | Daftar option req |
| 3 | Lab Directory | `find /tmp/ssl-lab -maxdepth 3 -type d` | Struktur directory |
| 4 | Generate CSR | Command `openssl req -newkey` | Proses pembuatan CSR |
| 5 | CSR Files | `ls -l` | Private key dan CSR |
| 6 | CSR Inspection | `openssl req -text -noout` | Subject dan public key information |
| 7 | CSR Verification | `openssl req -verify -noout` | Signature verification result |
| 8 | Generate Self-Signed | Command `openssl req -x509` | Proses pembuatan certificate |
| 9 | Certificate Inspection | `openssl x509 -text -noout` | Certificate details |
| 10 | Certificate Subject | `openssl x509 -subject -noout` | Subject |
| 11 | Certificate Issuer | `openssl x509 -issuer -noout` | Issuer |
| 12 | Certificate Validity | `openssl x509 -dates -noout` | notBefore dan notAfter |
| 13 | Certificate Fingerprint | `openssl x509 -fingerprint -noout` | Fingerprint |
| 14 | Private Key Permission | `ls -l` | Permission private key |
| 15 | Final Investigation | Seluruh final verification | Hasil investigation |
| 16 | Cleanup | `ls -ld /tmp/ssl-lab` | Konfirmasi cleanup |

### Screenshot Naming Convention

```text
screenshots/
│
├── 01-openssl-environment.png
├── 02-openssl-help.png
├── 03-lab-directory.png
├── 04-generate-csr.png
├── 05-csr-files.png
├── 06-csr-inspection.png
├── 07-csr-verification.png
├── 08-generate-self-signed.png
├── 09-certificate-inspection.png
├── 10-certificate-subject.png
├── 11-certificate-issuer.png
├── 12-certificate-validity.png
├── 13-certificate-fingerprint.png
├── 14-private-key-permission.png
├── 15-final-investigation.png
└── 16-cleanup.png
```

> Jangan mengambil screenshot yang memperlihatkan passphrase, private key content, atau credential rahasia.

---

# 20. Production Relevance

OpenSSL dan TLS certificates merupakan bagian penting dari pekerjaan Linux System Administrator, DevOps Engineer, Cloud Engineer, dan Site Reliability Engineer.

### 1. HTTPS Configuration

Certificate digunakan untuk mengaktifkan HTTPS pada web server.

### 2. Reverse Proxy

Nginx dan HAProxy dapat menggunakan TLS certificates untuk mengamankan komunikasi dengan client.

### 3. Kubernetes

TLS certificates digunakan untuk mengamankan komunikasi pada Kubernetes API dan service tertentu.

### 4. API Security

API menggunakan TLS untuk melindungi komunikasi antara client dan backend.

### 5. Certificate Expiration Monitoring

Administrator perlu memonitor masa berlaku certificate agar aplikasi tidak mengalami gangguan ketika certificate expired.

### 6. Secret Management

Private key harus dilindungi dan dikelola secara aman. Pada environment production, secret management dapat digunakan untuk mengontrol akses terhadap sensitive files.

---

# 21. Reflection Questions

Jawab pertanyaan berikut setelah menyelesaikan lab.

1. Apa perbedaan SSL dan TLS?
2. Apa fungsi utama OpenSSL?
3. Apa perbedaan `openssl req` dan `openssl x509`?
4. Apa fungsi private key?
5. Apa fungsi CSR?
6. Mengapa CSR dikirim kepada Certificate Authority?
7. Apa perbedaan CSR dan self-signed certificate?
8. Apa fungsi option `-newkey rsa:2048`?
9. Apa fungsi option `-x509`?
10. Apa fungsi option `-nodes`?
11. Mengapa private key harus dilindungi?
12. Apa fungsi Subject dan Issuer?
13. Apa fungsi Validity Period?
14. Apa fungsi Certificate Fingerprint?
15. Mengapa self-signed certificate tidak otomatis dipercaya browser publik?
16. Mengapa SAN penting untuk hostname verification?
17. Bagaimana cara memeriksa certificate yang hampir expired?
18. Bagaimana OpenSSL membantu troubleshooting TLS certificate?

---

# 22. Completion Checklist

## Environment

- [ ] OpenSSL berhasil diperiksa.
- [ ] OpenSSL help berhasil dibuka.
- [ ] Manual OpenSSL berhasil dibuka.
- [ ] Lab directory berhasil dibuat.

## CSR

- [ ] Private key berhasil dibuat.
- [ ] CSR berhasil dibuat.
- [ ] DN berhasil diisi.
- [ ] CSR berhasil diperiksa.
- [ ] CSR signature berhasil diverifikasi.

## Self-Signed Certificate

- [ ] Private key berhasil dibuat.
- [ ] Self-signed certificate berhasil dibuat.
- [ ] Certificate berhasil diperiksa.
- [ ] Subject berhasil diperiksa.
- [ ] Issuer berhasil diperiksa.
- [ ] Validity berhasil diperiksa.
- [ ] Fingerprint berhasil diperiksa.
- [ ] Public key berhasil diekstrak.

## Security

- [ ] Private key permissions berhasil diatur.
- [ ] Private key berhasil diperiksa.
- [ ] Public key berhasil dibandingkan.
- [ ] Sensitive information tidak dibagikan.

## Investigation

- [ ] Negative test berhasil dilakukan.
- [ ] Invalid certificate berhasil dikenali.
- [ ] Certificate trust dipahami.
- [ ] Final investigation selesai.

## Documentation

- [ ] Screenshot environment sudah diambil.
- [ ] Screenshot CSR sudah diambil.
- [ ] Screenshot self-signed certificate sudah diambil.
- [ ] Screenshot certificate inspection sudah diambil.
- [ ] Screenshot final investigation sudah diambil.
- [ ] Reflection questions sudah dijawab.
- [ ] Cleanup berhasil dilakukan.

---

# 23. Final Notes

Pada lab ini saya mempelajari penggunaan OpenSSL untuk mengelola TLS/X.509 certificates di Linux.

Saya memahami bahwa:

- OpenSSL merupakan toolkit cryptography.
- `openssl req` digunakan untuk membuat CSR dan self-signed certificate.
- CSR digunakan untuk mengajukan certificate kepada CA.
- Self-signed certificate dapat digunakan untuk development dan internal testing.
- `openssl x509` digunakan untuk memeriksa certificate.
- Certificate memiliki informasi Subject, Issuer, Validity, dan Fingerprint.
- Private key harus dilindungi menggunakan Linux permissions.
- Certificate trust dan hostname verification merupakan bagian penting dari keamanan TLS.

Kemampuan ini relevan untuk pekerjaan Linux Administration, DevOps, Cloud Engineering, dan SRE.

## Source Notes

**Primary Source:** KodeKloud — Linux Foundation Certified System Administrator (LFCS)

**Lesson:** Work With SSL Certificates

**Topics Covered:**

- SSL vs TLS
- What Do Certificates Do?
- OpenSSL
- Certificate Signing Requests
- Self-Signed Certificates
- Inspecting X.509 Certificates

**Additional Lab Scenario:** CSR generation, self-signed certificate generation, certificate inspection, private key security, dan troubleshooting.

**Note:** Expected outputs pada lab merupakan contoh. Hasil aktual dapat berbeda tergantung versi OpenSSL dan environment Linux.