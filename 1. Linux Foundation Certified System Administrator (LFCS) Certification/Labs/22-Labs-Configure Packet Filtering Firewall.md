
# HANDS-ON LAB
# Configure Packet Filtering Firewall

## 1. Lab Information

- **Course:** Linux Foundation Certified System Administrator (LFCS)
- **Category:** Linux Security / Networking
- **Topic:** Configure Packet Filtering Firewall
- **Level:** Beginner - Intermediate
- **Environment:** Ubuntu Server / KodeKloud Playground
- **Main Tool:** UFW (Uncomplicated Firewall)
- **Supporting Tools:** ip, ss, ping, systemctl
- **Estimated Duration:** 120–150 minutes
- **Status:** Not Started

---

## 2. Lab Overview

Lab ini berfokus pada konfigurasi host-based firewall menggunakan UFW.

Praktik yang akan dilakukan:

1. Memeriksa status firewall.
2. Memahami default firewall policies.
3. Membuat SSH allow rule.
4. Mengaktifkan UFW dengan aman.
5. Membatasi SSH berdasarkan source IP.
6. Mengizinkan traffic dari subnet.
7. Membuat deny rule.
8. Mengatur rule priority.
9. Mengontrol outgoing traffic.
10. Membuat firewall rules berdasarkan interface.
11. Membuat rule berdasarkan protocol dan port.
12. Melakukan audit dan cleanup.

---

## 3. Scenario

Kamu bekerja sebagai Junior Linux System Administrator.

Tim Infrastructure meminta kamu mengamankan Ubuntu Server yang digunakan untuk menjalankan beberapa layanan.

Server harus memiliki kebijakan firewall berikut:

| Requirement | Policy |
|---|---|
| SSH | Hanya sumber yang diizinkan |
| Incoming Traffic | Dikontrol menggunakan UFW |
| Outgoing Traffic | Dapat dibatasi |
| Internal Network | Mengizinkan subnet tertentu |
| Blocked IP | Menolak IP tertentu |
| HTTP | Mengizinkan TCP port 80 dari sumber tertentu |
| Rule Priority | Deny rule harus ditempatkan lebih dahulu |
| Firewall Audit | Semua rule harus diverifikasi |

### Contoh alamat untuk simulasi

| Component | Example |
|---|---|
| Server IP | 10.0.0.100 |
| Administrator IP | 10.0.0.192 |
| Internal Network | 10.0.0.0/24 |
| Blocked IP | 10.0.0.37 |
| Test Destination | 192.0.2.10 |
| Test Interface | enp0s3 |
| SSH Port | 22 |

**Penting:** Alamat di atas merupakan contoh dari skenario. Jangan langsung menggunakannya untuk membatasi koneksi server aktual. Identifikasi IP, interface, dan SSH port yang benar terlebih dahulu.

---

## 4. Lab Architecture

```text
                 Administrator
                 10.0.0.192
                      |
                      |
                Ubuntu Server
                 10.0.0.100
                      |
                UFW Firewall
                      |
          +-----------+-----------+
          |           |           |
        SSH         HTTP       Outgoing
       Port 22     Port 80      Traffic
          |           |           |
          +-----------+-----------+
                      |
                Network Interface
                    enp0s3
```

---

## 5. Safety Rules

Firewall merupakan konfigurasi yang dapat memutus koneksi remote.

Sebelum memulai:

1. Jangan mengaktifkan UFW sebelum SSH access rule dibuat.
2. Identifikasi source IP dari koneksi SSH aktual.
3. Jangan mengasumsikan SSH selalu menggunakan port 22.
4. Jangan menghapus SSH allow rule yang sedang digunakan.
5. Jangan membuat deny rule terhadap IP administrator aktual.
6. Jangan melakukan eksperimen outgoing block pada koneksi utama tanpa console recovery.
7. Jangan menjalankan `ufw reset` pada server yang sudah memiliki firewall configuration penting.
8. Catat kondisi firewall awal untuk keperluan cleanup.

**Untuk KodeKloud Playground:** Jika kamu menggunakan remote terminal dan tidak memiliki console recovery, lakukan konfigurasi dan pemeriksaan rules tanpa mengaktifkan firewall. Task enable dapat dipraktikkan hanya jika akses recovery tersedia.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Ubuntu Server sebelum melakukan firewall configuration.

## Steps

### Step 1 - Periksa user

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

### Step 4 - Periksa sudo privileges

```bash
sudo -l
```

### Step 5 - Periksa UFW availability

```bash
command -v ufw
```

### Step 6 - Periksa UFW version

```bash
ufw version
```

Jika UFW tidak tersedia, catat hasilnya. Jangan langsung memasang package tambahan.

## Verification

- [ ] User diketahui.
- [ ] Hostname diketahui.
- [ ] OS diketahui.
- [ ] Sudo tersedia.
- [ ] UFW tersedia atau dicatat belum tersedia.

## Screenshot

`01-initial-system-inspection.png`

---

# TASK 2 - Inspect Network Configuration

## Objective

Mengidentifikasi IP address dan network interface sebelum membuat firewall rules.

## Steps

### Step 1 - Periksa IP address

```bash
ip addr
```

### Step 2 - Periksa interface secara ringkas

```bash
ip -br addr
```

### Step 3 - Periksa routing table

```bash
ip route
```

### Step 4 - Periksa interface

```bash
ip link
```

### Step 5 - Periksa active SSH connections

```bash
sudo ss -tnp
```

Cari koneksi SSH yang sedang digunakan.

Jika tersedia, identifikasi:

- Local Address.
- Local Port.
- Peer Address.
- Peer Port.

Peer Address dapat membantu mengidentifikasi source IP administrator.

## Verification

- [ ] Server IP diketahui.
- [ ] Interface utama diketahui.
- [ ] Default route diketahui.
- [ ] Source IP administrator diketahui jika dapat diidentifikasi.
- [ ] SSH port diketahui atau diverifikasi.

## Screenshot

`02-network-configuration.png`

---

# TASK 3 - Inspect Initial UFW Status

## Objective

Memeriksa kondisi awal firewall.

## Steps

### Step 1 - Periksa status

```bash
sudo ufw status
```

### Step 2 - Periksa status verbose

```bash
sudo ufw status verbose
```

### Step 3 - Periksa numbered rules

```bash
sudo ufw status numbered
```

### Step 4 - Periksa bantuan UFW

```bash
sudo ufw --help
```

## Expected Output

Jika firewall belum aktif:

```text
Status: inactive
```

Jika firewall sudah aktif, catat semua rules yang tersedia.

## Verification

- [ ] Status UFW diketahui.
- [ ] Default policies diketahui jika tersedia.
- [ ] Existing rules dicatat.
- [ ] Kondisi awal firewall sudah didokumentasikan.

## Screenshot

`03-initial-ufw-status.png`

---

# TASK 4 - Prepare SSH Allow Rule

## Objective

Membuat SSH allow rule sebelum firewall diaktifkan.

## Steps

### Step 1 - Identifikasi SSH service

```bash
systemctl status ssh.service
```

### Step 2 - Periksa SSH listening port

```bash
sudo ss -ltnp
```

Cari port yang digunakan SSH.

### Step 3 - Periksa konfigurasi SSH jika diperlukan

```bash
sudo sshd -T | grep '^port '
```

Command tersebut memeriksa konfigurasi efektif SSH daemon jika `sshd` tersedia.

### Step 4 - Izinkan SSH port 22 jika memang digunakan

```bash
sudo ufw allow 22/tcp
```

Jika SSH menggunakan port lain, sesuaikan port rule.

### Step 5 - Periksa rules

```bash
sudo ufw status numbered
```

## Expected Output

Contoh:

```text
22/tcp ALLOW IN Anywhere
```

## Important

Jangan mengasumsikan SSH menggunakan port 22. Gunakan port yang benar-benar digunakan server.

Jangan menghapus rule SSH yang diperlukan oleh koneksi administrator.

## Verification

- [ ] SSH service diperiksa.
- [ ] SSH listening port diketahui.
- [ ] SSH allow rule dibuat.
- [ ] Rule berhasil diverifikasi.

## Screenshot

`04-ssh-allow-rule.png`

---

# TASK 5 - Understand and Enable UFW

## Objective

Memahami cara mengaktifkan firewall dan memeriksa default policies.

## Steps

### Step 1 - Periksa SSH rule kembali

```bash
sudo ufw status numbered
```

### Step 2 - Periksa konfigurasi default

```bash
sudo ufw status verbose
```

### Step 3 - Aktifkan UFW hanya jika aman

```bash
sudo ufw enable
```

### Step 4 - Periksa status

```bash
sudo ufw status verbose
```

## Expected Output

Contoh:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
```

## Safety Checkpoint

Jika kamu menggunakan remote playground tanpa console recovery:

- Jangan menjalankan `sudo ufw enable`.
- Cukup lakukan pemeriksaan dan dokumentasikan command.
- Lanjutkan task berikutnya dalam kondisi UFW inactive.

## Verification

- [ ] Memahami cara enable UFW.
- [ ] SSH rule sudah diverifikasi.
- [ ] Default incoming policy diketahui.
- [ ] Default outgoing policy diketahui.
- [ ] Firewall status berhasil diperiksa.

## Screenshot

`05-ufw-enable-verification.png`

---

# TASK 6 - Restrict SSH Access by Source IP

## Objective

Membuat SSH allow rule berdasarkan source IP tertentu.

## Scenario

Administrator hanya ingin mengizinkan koneksi SSH dari:

```text
10.0.0.192
```

## Steps

### Step 1 - Periksa rules

```bash
sudo ufw status numbered
```

### Step 2 - Tambahkan source IP rule

Untuk simulasi, gunakan alamat dokumentasi TEST-NET jika tidak ingin membuat rule terhadap jaringan aktual:

```bash
sudo ufw allow from 192.0.2.10 to any port 22 proto tcp
```

Alamat `192.0.2.10` merupakan alamat dokumentasi, bukan IP administrator aktual.

### Step 3 - Periksa hasil

```bash
sudo ufw status numbered
```

## Expected Output

Contoh:

```text
22/tcp ALLOW IN 192.0.2.10
```

### Step 4 - Pahami rule produksi

Contoh command berdasarkan IP administrator aktual:

```bash
sudo ufw allow from ADMIN_IP to any port 22 proto tcp
```

Ganti `ADMIN_IP` dengan alamat administrator yang telah diverifikasi. Jangan menjalankan placeholder tersebut secara literal.

## Verification

- [ ] Memahami source IP restriction.
- [ ] Rule berhasil ditambahkan.
- [ ] Source IP terlihat pada status UFW.

## Screenshot

`06-ssh-source-ip-restriction.png`

---

# TASK 7 - Allow Traffic from a Network Range

## Objective

Mengizinkan traffic dari subnet tertentu.

## Scenario

Tim Infrastructure meminta akses dari internal subnet:

```text
10.0.0.0/24
```

## Steps

### Step 1 - Tambahkan rule subnet

```bash
sudo ufw allow from 10.0.0.0/24 to any port 22 proto tcp
```

### Step 2 - Periksa rule

```bash
sudo ufw status numbered
```

### Step 3 - Analisis CIDR

Subnet `/24` mencakup:

```text
10.0.0.0/24
```

Rentang alamatnya adalah `10.0.0.0` sampai `10.0.0.255`, dengan alamat network dan broadcast yang memiliki fungsi khusus.

## Verification

- [ ] Rule subnet berhasil dibuat.
- [ ] Memahami source subnet.
- [ ] Memahami CIDR `/24`.
- [ ] Rule dapat ditemukan pada status UFW.

## Screenshot

`07-subnet-firewall-rule.png`

---

# TASK 8 - Delete Firewall Rules

## Objective

Menghapus firewall rules menggunakan nomor dan spesifikasi rule.

## Steps

### Step 1 - Periksa numbered rules

```bash
sudo ufw status numbered
```

### Step 2 - Identifikasi rule latihan

Pilih rule yang memang dibuat oleh lab dan tidak digunakan untuk akses administrator.

### Step 3 - Hapus berdasarkan nomor

Contoh:

```bash
sudo ufw delete 2
```

Gunakan nomor aktual dari output kamu.

### Step 4 - Periksa kembali

```bash
sudo ufw status numbered
```

### Step 5 - Pahami penghapusan berdasarkan spesifikasi

Contoh:

```bash
sudo ufw delete allow 22
```

Jangan menjalankan command tersebut jika SSH allow rule dibutuhkan untuk koneksi aktif.

## Important

Setelah satu rule dihapus, nomor rule lainnya dapat berubah.

Selalu periksa ulang `ufw status numbered` sebelum menghapus rule berikutnya.

## Verification

- [ ] Memahami delete by number.
- [ ] Memahami delete by specification.
- [ ] Rule latihan berhasil dihapus.
- [ ] SSH rule penting tetap tersedia.

## Screenshot

`08-delete-firewall-rules.png`

---

# TASK 9 - Understand Deny Rule and Rule Priority

## Objective

Memahami bagaimana rule allow dan deny memengaruhi keputusan firewall.

## Scenario

Administrator ingin:

- Mengizinkan traffic dari `10.0.0.0/24`.
- Memblokir `10.0.0.37`.

## Steps

### Step 1 - Tambahkan subnet allow rule

```bash
sudo ufw allow from 10.0.0.0/24
```

### Step 2 - Tambahkan deny rule

```bash
sudo ufw deny from 10.0.0.37
```

### Step 3 - Periksa numbered rules

```bash
sudo ufw status numbered
```

### Step 4 - Masukkan deny rule pada posisi pertama

```bash
sudo ufw insert 1 deny from 10.0.0.37
```

### Step 5 - Periksa kembali

```bash
sudo ufw status numbered
```

## Expected Output

Contoh:

```text
[1] Anywhere DENY IN 10.0.0.37
[2] Anywhere ALLOW IN 10.0.0.0/24
```

## Analysis

Alamat `10.0.0.37` termasuk dalam subnet `10.0.0.0/24`.

Karena itu, deny rule harus ditempatkan pada posisi yang tepat agar kebijakan pemblokiran dapat diterapkan.

Materi KodeKloud menjelaskan pentingnya rule order dan penggunaan `ufw insert`.

**Catatan teknis:** UFW menerjemahkan rules ke aturan firewall backend. Perilaku evaluasi akhirnya bergantung pada struktur rules backend dan mekanisme UFW, sehingga jangan menganggap tampilan nomor rule sebagai satu-satunya bukti bahwa traffic nyata telah diblokir.

## Verification

- [ ] Allow rule subnet tersedia.
- [ ] Deny rule IP tersedia.
- [ ] Deny rule ditempatkan pada posisi yang dimaksud.
- [ ] Memahami alasan rule priority penting.

## Screenshot

`09-firewall-rule-priority.png`

---

# TASK 10 - Block Outgoing Traffic

## Objective

Memahami cara membatasi outgoing traffic ke destination tertentu.

## Scenario

Server memiliki interface:

```text
enp0s3
```

Administrator ingin menolak outgoing traffic menuju:

```text
8.8.8.8
```

## Steps

### Step 1 - Identifikasi interface

```bash
ip link
```

### Step 2 - Periksa routing

```bash
ip route
```

### Step 3 - Periksa konektivitas awal

```bash
ping -c 4 8.8.8.8
```

### Step 4 - Pahami command deny outgoing

```bash
sudo ufw deny out on enp0s3 to 8.8.8.8
```

### Step 5 - Periksa rule

```bash
sudo ufw status numbered
```

### Step 6 - Pahami pengujian setelah rule

```bash
ping -c 4 8.8.8.8
```

## Safety

Jangan menerapkan deny rule pada jalur Internet utama jika server sedang mengandalkan koneksi tersebut.

Untuk remote playground tanpa recovery, cukup pelajari sintaks dan verifikasi rule secara konseptual. Jika ingin praktik perubahan, gunakan lingkungan lab terisolasi.

## Verification

- [ ] Interface diketahui.
- [ ] Memahami outgoing traffic.
- [ ] Memahami destination IP.
- [ ] Memahami cara membaca deny outgoing rule.

## Screenshot

`10-outgoing-traffic-rule.png`

---

# TASK 11 - Build Complex Incoming Firewall Rule

## Objective

Membuat rule yang menentukan interface, source IP, destination IP, port, dan protocol.

## Scenario

Contoh konfigurasi:

| Parameter | Value |
|---|---|
| Interface | enp0s3 |
| Source IP | 10.0.0.192 |
| Destination IP | 10.0.0.100 |
| Protocol | TCP |
| Destination Port | 80 |

## Steps

### Step 1 - Periksa alamat IP aktual

```bash
ip a
```

### Step 2 - Pahami command

```bash
sudo ufw allow in on enp0s3 from 10.0.0.192 to 10.0.0.100 port 80 proto tcp
```

### Step 3 - Sesuaikan dengan environment

Untuk rule simulasi yang menggunakan TEST-NET:

```bash
sudo ufw allow in on enp0s3 from 192.0.2.10 to 192.0.2.20 port 80 proto tcp
```

Gunakan interface aktual yang tersedia.

Alamat dokumentasi tersebut digunakan untuk mempelajari struktur rule, bukan untuk membuktikan konektivitas nyata.

### Step 4 - Periksa rule

```bash
sudo ufw status numbered
```

## Verification

- [ ] Memahami parameter `in`.
- [ ] Memahami interface.
- [ ] Memahami source IP.
- [ ] Memahami destination IP.
- [ ] Memahami port dan protocol.

## Screenshot

`11-complex-incoming-rule.png`

---

# TASK 12 - Build Complex Outgoing Firewall Rule

## Objective

Membuat outgoing rule dengan source dan destination yang sesuai.

## Scenario

Server mengirim traffic TCP dari:

```text
10.0.0.100
```

Menuju:

```text
10.0.0.192
```

Pada interface:

```text
enp0s3
```

## Steps

### Step 1 - Pahami command

```bash
sudo ufw allow out on enp0s3 from 10.0.0.100 to 10.0.0.192 port 80 proto tcp
```

### Step 2 - Pahami perbedaan incoming dan outgoing

Incoming:

- Source adalah perangkat yang mengirim.
- Destination adalah server.

Outgoing:

- Source adalah server.
- Destination adalah perangkat tujuan.

### Step 3 - Periksa rule

```bash
sudo ufw status numbered
```

## Verification

- [ ] Memahami outgoing direction.
- [ ] Memahami source dan destination.
- [ ] Memahami protocol TCP.
- [ ] Rule dapat diperiksa.

## Screenshot

`12-complex-outgoing-rule.png`

---

# TASK 13 - Final Firewall Audit

## Objective

Memeriksa seluruh firewall configuration.

## Steps

### Step 1 - Periksa status

```bash
sudo ufw status
```

### Step 2 - Periksa status verbose

```bash
sudo ufw status verbose
```

### Step 3 - Periksa numbered rules

```bash
sudo ufw status numbered
```

### Step 4 - Periksa interface

```bash
ip -br addr
```

### Step 5 - Periksa SSH listening port

```bash
sudo ss -ltnp
```

### Step 6 - Periksa routing

```bash
ip route
```

### Step 7 - Analisis konfigurasi

Pastikan:

- SSH access tidak terblokir.
- Tidak ada deny rule yang tidak disengaja.
- Rule source IP sesuai kebutuhan.
- Rule subnet sesuai kebutuhan.
- Outgoing rules tidak mengganggu koneksi penting.
- Interface yang digunakan benar.

## Verification

- [ ] UFW status diketahui.
- [ ] Default policies diketahui.
- [ ] Firewall rules terdokumentasi.
- [ ] SSH access rule diverifikasi.
- [ ] Tidak ada rule yang tidak disengaja.

## Screenshot

`13-final-firewall-audit.png`

---

# TASK 14 - Cleanup and Restore

## Objective

Menghapus firewall rules latihan dan mengembalikan kondisi awal.

## Steps

### Step 1 - Periksa seluruh rules

```bash
sudo ufw status numbered
```

### Step 2 - Identifikasi rule yang dibuat selama lab

Jangan menghapus rule yang sudah ada sebelum lab.

### Step 3 - Hapus rule latihan

```bash
sudo ufw delete <RULE_NUMBER>
```

Ganti dengan nomor aktual.

Setelah setiap penghapusan, periksa ulang:

```bash
sudo ufw status numbered
```

### Step 4 - Periksa kembali SSH access rule

```bash
sudo ufw status numbered
```

Pastikan rule yang dibutuhkan untuk akses remote tetap ada.

### Step 5 - Jika firewall awalnya inactive

Jika UFW awalnya inactive dan kamu mengaktifkannya selama lab, nonaktifkan kembali hanya setelah memastikan itu aman:

```bash
sudo ufw disable
```

### Step 6 - Final verification

```bash
sudo ufw status verbose
sudo ss -ltnp
```

## Important

Jika UFW sudah aktif sebelum lab, jangan menonaktifkannya saat cleanup.

Jangan gunakan `ufw reset` untuk membersihkan lab karena dapat menghapus konfigurasi firewall yang sudah ada sebelumnya.

## Verification

- [ ] Rules latihan sudah dibersihkan.
- [ ] Existing rules dipertahankan.
- [ ] SSH access tetap aman.
- [ ] Firewall kembali ke kondisi awal jika memang dilakukan perubahan.
- [ ] Tidak ada perubahan yang tidak disengaja.

---

## 6. Troubleshooting Guide

### Problem 1 - UFW Command Not Found

```bash
command -v ufw
```

Periksa apakah UFW tersedia pada sistem.

### Problem 2 - SSH Connection Lost

Jika firewall mengunci akses:

- Gunakan console recovery jika tersedia.
- Periksa UFW rules.
- Pulihkan rule SSH yang benar.
- Jangan mengubah firewall secara membabi buta melalui sesi yang masih tersisa.

### Problem 3 - Rule Tidak Sesuai

```bash
sudo ufw status numbered
```

Periksa nomor, source IP, destination IP, interface, dan protocol.

### Problem 4 - Rule Tidak Dapat Dihapus

```bash
sudo ufw status numbered
```

Nomor dapat berubah setelah penghapusan rule lain. Identifikasi ulang nomor rule.

### Problem 5 - Traffic Tidak Dapat Keluar

```bash
sudo ufw status verbose
ip route
```

Periksa outgoing rules dan routing.

### Problem 6 - Port Tidak Dapat Diakses

```bash
sudo ss -ltnp
sudo ufw status numbered
```

Pastikan service benar-benar listening dan firewall mengizinkan traffic yang diperlukan.

---

## 7. Production Relevance

| Role | Application |
|---|---|
| Linux System Administrator | Host firewall management |
| DevOps Engineer | Secure application servers |
| Cloud Engineer | VM network access control |
| SRE | Network security troubleshooting |
| Infrastructure Engineer | Access policy management |

### Real Production Scenarios

1. Membatasi SSH hanya dari IP administrator.
2. Mengizinkan HTTP/HTTPS untuk web server.
3. Memblokir IP yang tidak dipercaya.
4. Mengizinkan komunikasi dari internal subnet.
5. Mengontrol outgoing traffic.
6. Memastikan firewall tidak mengganggu service availability.

---

## 8. Screenshot Documentation Guide

Simpan screenshot pada direktori:

```text
screenshots/
├── 01-initial-system-inspection.png
├── 02-network-configuration.png
├── 03-initial-ufw-status.png
├── 04-ssh-allow-rule.png
├── 05-ufw-enable-verification.png
├── 06-ssh-source-ip-restriction.png
├── 07-subnet-firewall-rule.png
├── 08-delete-firewall-rules.png
├── 09-firewall-rule-priority.png
├── 10-outgoing-traffic-rule.png
├── 11-complex-incoming-rule.png
├── 12-complex-outgoing-rule.png
├── 13-final-firewall-audit.png
└── 14-cleanup-verification.png
```

Pastikan screenshot memperlihatkan:

- Command yang dijalankan.
- Output UFW.
- Nomor dan urutan rules.
- Status firewall.
- Informasi interface yang relevan.

Jangan menampilkan credential, token, private key, atau informasi sensitif.

---

## 9. Knowledge Check

1. Apa fungsi firewall?
2. Apa perbedaan packet filtering firewall dan application firewall?
3. Apa fungsi UFW?
4. Mengapa SSH rule perlu dibuat sebelum enable UFW?
5. Apa arti default incoming deny?
6. Apa arti default outgoing allow?
7. Bagaimana membatasi SSH berdasarkan source IP?
8. Bagaimana mengizinkan traffic dari subnet?
9. Apa fungsi `ufw status numbered`?
10. Bagaimana menghapus rule berdasarkan nomor?
11. Mengapa rule priority penting?
12. Apa fungsi `ufw insert 1`?
13. Bagaimana memblokir outgoing traffic?
14. Apa perbedaan `in` dan `out`?
15. Apa perbedaan source dan destination pada incoming dan outgoing rules?
16. Bagaimana membuat rule TCP port 80?
17. Mengapa firewall configuration harus diaudit setelah perubahan?

---

## 10. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Inspect network configuration.
- [ ] Inspect UFW status.
- [ ] Prepare SSH allow rule.
- [ ] Understand and enable UFW.
- [ ] Restrict SSH by source IP.
- [ ] Allow subnet traffic.
- [ ] Delete firewall rules.
- [ ] Understand deny rules.
- [ ] Understand rule priority.
- [ ] Block outgoing traffic.
- [ ] Create complex incoming rule.
- [ ] Create complex outgoing rule.
- [ ] Perform firewall audit.
- [ ] Cleanup and restore.
- [ ] Capture screenshots.
- [ ] Complete knowledge check.

---

## 11. Lab Status

**Topic:** Configure Packet Filtering Firewall

**Status:** Not Started

**Current Task:** Task 1 - Initial System Inspection.

Kerjakan satu task pada satu waktu. Kirimkan output terminal aktual untuk diperiksa sebelum melanjutkan.
