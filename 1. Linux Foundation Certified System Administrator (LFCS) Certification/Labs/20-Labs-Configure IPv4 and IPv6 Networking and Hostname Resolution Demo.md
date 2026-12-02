
# Lab: Configure IPv4 and IPv6 Networking and Hostname Resolution

> **Course:** Linux Foundation Certified System Administrator (LFCS)
>
> **Category:** Linux Networking
>
> **Level:** Beginner - Intermediate
>
> **Environment:** Ubuntu Server / KodeKloud Playground
>
> **Tools:** ip, Netplan, systemd-networkd, systemd-resolved, resolvectl
>
> **Estimated Duration:** 120–150 minutes
>
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan konfigurasi jaringan Linux menggunakan `ip` dan Netplan.

Praktik mencakup:

- Network interface inspection.
- IPv4 dan IPv6 configuration.
- Temporary IP configuration.
- Static IP configuration menggunakan Netplan.
- DHCP configuration.
- DNS resolver configuration.
- Network routes dan default gateway.
- Local hostname resolution menggunakan `/etc/hosts`.

Kita juga akan mempelajari cara memvalidasi konfigurasi dan melakukan recovery jika terjadi kesalahan.

## 2. Scenario

Kamu bertugas sebagai Linux System Administrator.

Sebuah Ubuntu Server memiliki dua network interfaces:

- `enp0s3`: interface utama yang digunakan untuk koneksi server.
- `enp0s8`: interface tambahan untuk jaringan internal.

Tim Infrastructure meminta kamu mengonfigurasi interface tambahan menggunakan static IP, menambahkan DNS resolver, membuat routing, dan mengatur hostname resolution untuk database server.

### Target Network Configuration

| Component | Configuration |
|---|---|
| Main Interface | enp0s3 |
| Additional Interface | enp0s8 |
| IPv4 | 10.0.0.9/24 |
| IPv6 | fe80::921b:eff:fe3d:abcd/64 |
| DNS 1 | 8.8.4.4 |
| DNS 2 | 8.8.8.8 |
| Internal Network | 192.168.0.0/24 |
| Internal Gateway | 10.0.0.100 |
| Default Gateway | 10.0.0.1 |
| Local Hostname | dbserver |
| Local Host IP | 127.0.123.123 |

**Catatan:** Semua alamat di atas merupakan contoh untuk lab. Jangan menerapkannya secara langsung pada interface utama atau jaringan yang sudah digunakan. Kita akan memastikan interface tambahan dan kondisi jaringan terlebih dahulu.

## 3. Lab Architecture

```text
Ubuntu Linux Server
│
├── enp0s3
│   └── Main Network
│       └── DHCP
│
└── enp0s8
    └── Internal Network
        ├── IPv4: 10.0.0.9/24
        ├── IPv6: fe80::921b:eff:fe3d:abcd/64
        ├── DNS: 8.8.4.4 / 8.8.8.8
        └── Routes
            ├── 192.168.0.0/24
            └── Default Gateway
```

## 4. Prerequisites and Safety Rules

- Ubuntu Server atau KodeKloud Playground.
- User dengan sudo privileges.
- Netplan tersedia.
- Terminal Linux.
- Minimal satu network interface aktif.

### Safety Rules

1. Jangan mengubah interface utama yang digunakan untuk akses playground.
2. Jangan menambahkan default route yang berpotensi mengalihkan koneksi utama.
3. Backup konfigurasi sebelum mengubah Netplan.
4. Gunakan `netplan try` sebelum menerima konfigurasi.
5. Jangan menjalankan `netplan apply` secara sembarangan.
6. Periksa nama interface aktual sebelum menjalankan command.
7. Jangan mengasumsikan `enp0s8` tersedia.
8. Jika interface tambahan tidak tersedia, gunakan simulasi konfigurasi dan jangan memaksakan perubahan jaringan.

---

# TASK 1 - Initial System Inspection

## Objective

Memeriksa kondisi awal Ubuntu Server sebelum melakukan konfigurasi jaringan.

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

### Step 4 - Periksa kernel

```bash
uname -r
```

### Step 5 - Periksa sudo privileges

```bash
sudo -l
```

## Expected Output

Contoh:

```text
Ubuntu
Linux
```

Hasil aktual bergantung pada playground.

## Verification

- [ ] Mengetahui user.
- [ ] Mengetahui hostname.
- [ ] Mengetahui distribusi Linux.
- [ ] Memastikan sudo dapat digunakan.

## Checkpoint

Kirimkan output Task 1 sebelum melanjutkan.

---

# TASK 2 - Inspect Network Interfaces

## Objective

Mengidentifikasi semua network interfaces yang tersedia.

## Steps

### Step 1 - Tampilkan network interfaces

```bash
ip link
```

### Step 2 - Tampilkan interface dan IP address

```bash
ip addr
```

### Step 3 - Gunakan output berwarna

```bash
ip -c addr
```

### Step 4 - Tampilkan interface secara ringkas

```bash
ip -br link
```

### Step 5 - Periksa interface yang aktif

```bash
ip link show up
```

### Step 6 - Identifikasi nama interface

```bash
ls /sys/class/net/
```

## Expected Output

Contoh:

```text
lo
enp0s3
enp0s8
```

Status interface dapat berbeda.

## Verification

- [ ] Mengetahui interface utama.
- [ ] Mengetahui interface tambahan jika tersedia.
- [ ] Mengidentifikasi loopback.
- [ ] Mengetahui interface yang UP atau DOWN.

## Screenshot

`01-network-interface-inspection.png`

---

# TASK 3 - Inspect IPv4 and IPv6 Addresses

## Objective

Memeriksa IP addresses yang telah dikonfigurasi pada setiap interface.

## Steps

### Step 1 - Periksa seluruh IP address

```bash
ip addr show
```

### Step 2 - Periksa IPv4

```bash
ip -4 addr show
```

### Step 3 - Periksa IPv6

```bash
ip -6 addr show
```

### Step 4 - Periksa interface utama

Gunakan nama interface aktual.

```bash
ip addr show dev enp0s3
```

### Step 5 - Periksa interface tambahan jika tersedia

```bash
ip addr show dev enp0s8
```

## Expected Output

Contoh:

```text
inet 10.0.0.201/24
inet6 2601:1c0:5400:71b0::c56f/128
```

Alamat tersebut hanya contoh dari materi.

## Verification

- [ ] IPv4 address berhasil diidentifikasi.
- [ ] IPv6 address berhasil diidentifikasi.
- [ ] CIDR prefix berhasil dibaca.
- [ ] Interface pemilik IP diketahui.

## Screenshot

`02-ip-address-inspection.png`

---

# TASK 4 - Inspect Netplan Configuration

## Objective

Memahami konfigurasi jaringan yang saat ini digunakan oleh Ubuntu Server.

## Steps

### Step 1 - Periksa konfigurasi Netplan

```bash
sudo netplan get
```

### Step 2 - Lihat direktori Netplan

```bash
ls -l /etc/netplan/
```

### Step 3 - Baca konfigurasi YAML

```bash
sudo cat /etc/netplan/*.yaml
```

### Step 4 - Periksa contoh konfigurasi

```bash
ls /usr/share/doc/netplan/examples/
```

### Step 5 - Periksa Netplan manual

```bash
man netplan
```

Keluar dari manual dengan menekan `q`.

## Verification

- [ ] Memahami file Netplan yang tersedia.
- [ ] Mengetahui interface yang dikonfigurasi.
- [ ] Mengetahui apakah DHCP digunakan.
- [ ] Mengetahui konfigurasi awal sebelum perubahan.

## Screenshot

`03-netplan-initial-configuration.png`

---

# TASK 5 - Backup Network Configuration

## Objective

Membuat backup sebelum mengubah konfigurasi Netplan.

## Steps

### Step 1 - Buat direktori backup

```bash
sudo mkdir -p /root/netplan-backup
```

### Step 2 - Backup konfigurasi

```bash
sudo cp -a /etc/netplan/. /root/netplan-backup/
```

### Step 3 - Periksa backup

```bash
sudo ls -la /root/netplan-backup/
```

### Step 4 - Catat file konfigurasi awal

```bash
sudo find /etc/netplan -maxdepth 1 -type f
```

## Verification

- [ ] Direktori backup tersedia.
- [ ] File YAML berhasil disalin.
- [ ] Konfigurasi awal sudah diamankan.

## Checkpoint

Jangan lanjut ke perubahan konfigurasi sebelum backup berhasil.

## Screenshot

`04-netplan-backup.png`

---

# TASK 6 - Activate an Inactive Network Interface

## Objective

Mengaktifkan interface tambahan jika tersedia.

## Steps

### Step 1 - Periksa status interface

```bash
ip link show enp0s8
```

### Step 2 - Jika interface tersedia dan DOWN, aktifkan

```bash
sudo ip link set dev enp0s8 up
```

### Step 3 - Periksa status kembali

```bash
ip link show enp0s8
```

### Step 4 - Periksa IP address

```bash
ip addr show dev enp0s8
```

## Expected Output

Interface akan menunjukkan flag:

```text
<BROADCAST,MULTICAST,UP,LOWER_UP>
```

Interface mungkin belum memiliki IP address.

**Jika `enp0s8` tidak tersedia:** jangan menjalankan command tersebut. Catat hasilnya dan tunggu arahan untuk menggunakan interface lain atau mode simulasi.

## Verification

- [ ] Interface tambahan ditemukan.
- [ ] Status interface berhasil diperiksa.
- [ ] Interface berhasil diaktifkan jika memungkinkan.

## Screenshot

`05-interface-activation.png`

---

# TASK 7 - Add Temporary IPv4 Address

## Objective

Menambahkan IPv4 address sementara menggunakan command `ip`.

## Steps

Pastikan interface tambahan tersedia dan aman digunakan.

### Step 1 - Periksa kondisi awal

```bash
ip addr show dev enp0s8
```

### Step 2 - Tambahkan IPv4 address

```bash
sudo ip addr add 10.0.0.40/24 dev enp0s8
```

### Step 3 - Verifikasi

```bash
ip -4 addr show dev enp0s8
```

### Step 4 - Periksa seluruh konfigurasi

```bash
ip addr show
```

## Expected Output

```text
inet 10.0.0.40/24
```

## Verification

- [ ] IPv4 address berhasil ditambahkan.
- [ ] Prefix `/24` terlihat.
- [ ] Address berada pada interface yang benar.

## Screenshot

`06-temporary-ipv4.png`

---

# TASK 8 - Add Temporary IPv6 Address

## Objective

Menambahkan IPv6 address secara manual.

## Steps

### Step 1 - Tambahkan IPv6

```bash
sudo ip addr add fe80::921b:eff:fe3d:abcd/64 dev enp0s8
```

### Step 2 - Verifikasi IPv6

```bash
ip -6 addr show dev enp0s8
```

### Step 3 - Periksa IPv4 dan IPv6

```bash
ip addr show dev enp0s8
```

## Expected Output

```text
inet 10.0.0.40/24
inet6 fe80::921b:eff:fe3d:abcd/64
```

Catatan: alamat `fe80::/10` merupakan IPv6 link-local. IPv6 link-local tidak dapat digunakan sebagai gateway umum untuk jaringan lain.

## Verification

- [ ] IPv6 address berhasil ditambahkan.
- [ ] Prefix `/64` terlihat.
- [ ] Interface memiliki IPv4 dan IPv6.

## Screenshot

`07-temporary-ipv6.png`

---

# TASK 9 - Remove Temporary IP Addresses

## Objective

Menghapus IP address sementara sebelum membuat konfigurasi permanen.

## Steps

### Step 1 - Hapus IPv4

```bash
sudo ip addr delete 10.0.0.40/24 dev enp0s8
```

### Step 2 - Hapus IPv6

```bash
sudo ip addr delete fe80::921b:eff:fe3d:abcd/64 dev enp0s8
```

### Step 3 - Verifikasi

```bash
ip addr show dev enp0s8
```

## Verification

- [ ] IPv4 sementara berhasil dihapus.
- [ ] IPv6 sementara berhasil dihapus.
- [ ] Interface tidak lagi memiliki alamat latihan tersebut.

---

# TASK 10 - Create Static IP Configuration with Netplan

## Objective

Membuat konfigurasi static IPv4 dan IPv6 menggunakan Netplan.

**Prasyarat:** Lakukan task ini hanya jika interface tambahan tersedia dan konfigurasi awal sudah diamankan.

## Steps

### Step 1 - Buat file baru

```bash
sudo nano /etc/netplan/99-mysettings.yaml
```

### Step 2 - Tambahkan konfigurasi

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.0.0.9/24
        - fe80::921b:eff:fe3d:abcd/64
```

### Step 3 - Perhatikan YAML indentation

- `network` merupakan root.
- `ethernets` merupakan child dari network.
- `enp0s8` merupakan child dari ethernets.
- `addresses` merupakan child dari interface.
- Setiap IP address merupakan list element dengan tanda `-`.

### Step 4 - Simpan file

Pada Nano:

- `Ctrl + O` untuk menyimpan.
- ENTER untuk konfirmasi.
- `Ctrl + X` untuk keluar.

### Step 5 - Periksa konfigurasi

```bash
sudo cat /etc/netplan/99-mysettings.yaml
```

### Step 6 - Periksa permission

```bash
sudo chmod 600 /etc/netplan/99-mysettings.yaml
```

## Verification

- [ ] File YAML tersedia.
- [ ] Nama interface benar.
- [ ] DHCP dinonaktifkan pada interface tambahan.
- [ ] IPv4 dan IPv6 tercantum.
- [ ] Permission file sudah aman.

## Screenshot

`08-static-ip-netplan.png`

---

# TASK 11 - Validate and Apply Netplan Configuration

## Objective

Memvalidasi konfigurasi dan menerapkannya dengan mekanisme rollback.

## Steps

### Step 1 - Periksa syntax

```bash
sudo netplan generate
```

Jika terdapat error, jangan lanjutkan.

### Step 2 - Uji konfigurasi

```bash
sudo netplan try
```

### Step 3 - Periksa hasil

Jika interface dan konektivitas berjalan normal, konfirmasi perubahan sebelum countdown habis.

Jika ada masalah, tekan `Ctrl + C` atau biarkan timeout agar konfigurasi dicoba dikembalikan.

### Step 4 - Verifikasi IP address

```bash
ip addr show dev enp0s8
```

### Step 5 - Periksa konfigurasi Netplan

```bash
sudo netplan get
```

## Verification

- [ ] YAML berhasil diproses.
- [ ] Netplan try berhasil.
- [ ] Perubahan dikonfirmasi hanya setelah pemeriksaan.
- [ ] Static IP terlihat pada interface.

## Screenshot

`09-netplan-apply-verification.png`

---

# TASK 12 - Configure DNS Resolvers in Netplan

## Objective

Mengatur DNS resolvers untuk interface tambahan.

## Steps

### Step 1 - Buka konfigurasi

```bash
sudo nano /etc/netplan/99-mysettings.yaml
```

### Step 2 - Tambahkan nameservers

Tambahkan di bawah konfigurasi interface:

```yaml
      nameservers:
        addresses:
          - 8.8.4.4
          - 8.8.8.8
```

Contoh konfigurasi lengkap:

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.0.0.9/24
        - fe80::921b:eff:fe3d:abcd/64
      nameservers:
        addresses:
          - 8.8.4.4
          - 8.8.8.8
```

### Step 3 - Periksa konfigurasi

```bash
sudo cat /etc/netplan/99-mysettings.yaml
```

### Step 4 - Validasi

```bash
sudo netplan generate
```

### Step 5 - Terapkan secara aman

```bash
sudo netplan try
```

### Step 6 - Periksa DNS

```bash
resolvectl status
```

## Verification

- [ ] DNS resolver tercantum.
- [ ] YAML valid.
- [ ] Konfigurasi diterapkan.
- [ ] DNS interface dapat diperiksa.

## Screenshot

`10-netplan-dns.png`

---

# TASK 13 - Configure Network Routes

## Objective

Memahami konfigurasi specific route dan default route menggunakan Netplan.

**Penting:** Gateway pada contoh sumber merupakan topologi latihan. Jangan menambahkan default route pada server aktif jika gateway tersebut tidak benar-benar tersedia. Task ini dapat dilakukan sebagai simulasi YAML jika jaringan playground tidak sesuai.

## Steps

### Step 1 - Periksa routing table saat ini

```bash
ip route
```

### Step 2 - Buka file Netplan

```bash
sudo nano /etc/netplan/99-mysettings.yaml
```

### Step 3 - Tambahkan specific route

```yaml
      routes:
        - to: 192.168.0.0/24
          via: 10.0.0.100
```

### Step 4 - Tambahkan default route hanya jika gateway benar-benar tersedia

```yaml
        - to: default
          via: 10.0.0.1
```

### Step 5 - Validasi YAML

```bash
sudo netplan generate
```

### Step 6 - Uji perubahan jika topologi sesuai

```bash
sudo netplan try
```

### Step 7 - Periksa routing table

```bash
ip route
```

## Expected Output

Contoh:

```text
default via 10.0.0.1 dev enp0s8
192.168.0.0/24 via 10.0.0.100 dev enp0s8
```

## Verification

- [ ] Memahami specific route.
- [ ] Memahami default route.
- [ ] Memahami gateway.
- [ ] Dapat membaca routing table.

## Screenshot

`11-network-routing.png`

---

# TASK 14 - Configure Global DNS

## Objective

Mengatur DNS resolver secara global menggunakan systemd-resolved.

## Steps

### Step 1 - Backup resolver configuration

```bash
sudo cp -a /etc/systemd/resolved.conf /root/resolved.conf.lab-backup
```

### Step 2 - Edit file

```bash
sudo nano /etc/systemd/resolved.conf
```

### Step 3 - Atur DNS

Di bagian `[Resolve]`, aktifkan atau tambahkan:

```ini
[Resolve]
DNS=1.1.1.1 9.9.9.9
```

Pastikan tidak ada konfigurasi DNS lain yang bertentangan.

### Step 4 - Restart resolver

```bash
sudo systemctl restart systemd-resolved.service
```

### Step 5 - Periksa service

```bash
systemctl status systemd-resolved.service
```

### Step 6 - Periksa DNS

```bash
resolvectl status
```

```bash
resolvectl dns
```

## Verification

- [ ] File resolver berhasil dikonfigurasi.
- [ ] Service aktif.
- [ ] DNS resolver dapat diperiksa.

## Screenshot

`12-global-dns.png`

---

# TASK 15 - Configure Local Hostname Resolution

## Objective

Menghubungkan hostname `dbserver` dengan IP address menggunakan `/etc/hosts`.

## Steps

### Step 1 - Backup hosts file

```bash
sudo cp -a /etc/hosts /root/hosts.lab-backup
```

### Step 2 - Edit hosts file

```bash
sudo nano /etc/hosts
```

### Step 3 - Tambahkan entry

```text
127.0.123.123 dbserver
```

### Step 4 - Simpan file

### Step 5 - Periksa konfigurasi

```bash
cat /etc/hosts
```

### Step 6 - Test hostname

```bash
getent hosts dbserver
```

### Step 7 - Test menggunakan ping

```bash
ping -c 3 dbserver
```

## Expected Output

```text
127.0.123.123 dbserver
```

## Verification

- [ ] Entry dbserver tersedia.
- [ ] Hostname berhasil di-resolve.
- [ ] IP address sesuai konfigurasi.

## Screenshot

`13-local-hostname-resolution.png`

---

# TASK 16 - Map a Domain Name Locally

## Objective

Memahami penggunaan `/etc/hosts` untuk pengujian domain secara lokal.

## Steps

### Step 1 - Tambahkan mapping

Edit:

```bash
sudo nano /etc/hosts
```

Tambahkan:

```text
1.2.3.4 example.com
```

### Step 2 - Verifikasi mapping

```bash
getent hosts example.com
```

Expected:

```text
1.2.3.4 example.com
```

### Step 3 - Hapus mapping setelah pengujian

Hapus baris:

```text
1.2.3.4 example.com
```

Jangan biarkan mapping latihan tersebut mengganggu akses domain sebenarnya.

## Verification

- [ ] Mapping domain berhasil diuji.
- [ ] Memahami fungsi local hosts mapping.
- [ ] Entry latihan dihapus setelah pengujian.

---

# TASK 17 - Negative Testing

## Objective

Menguji beberapa kesalahan konfigurasi secara aman.

## Test 1 - Check Nonexistent Interface

```bash
ip link show fake0
```

Expected: interface tidak ditemukan.

## Test 2 - Check Nonexistent Hostname

```bash
getent hosts nonexistent-lab-host
```

Expected: tidak ada hasil jika hostname tidak terdaftar.

## Test 3 - Validate Netplan Syntax

```bash
sudo netplan generate
```

Jika terdapat syntax error, perbaiki YAML sebelum melanjutkan.

Jangan sengaja merusak file Netplan aktif hanya untuk menghasilkan error.

## Test 4 - Check DNS Resolver

```bash
resolvectl status
```

Periksa apakah DNS resolver yang diharapkan tersedia.

## Verification

- [ ] Memahami interface not found.
- [ ] Memahami hostname tidak terdaftar.
- [ ] Dapat memeriksa validitas YAML.
- [ ] Dapat memeriksa DNS resolver.

---

# TASK 18 - Final Network Audit

## Objective

Memeriksa keseluruhan konfigurasi jaringan setelah praktik.

## Steps

### Step 1 - Periksa interface

```bash
ip -br link
```

### Step 2 - Periksa IP address

```bash
ip -br addr
```

### Step 3 - Periksa Netplan

```bash
sudo netplan get
```

### Step 4 - Periksa routing

```bash
ip route
```

### Step 5 - Periksa DNS

```bash
resolvectl status
```

### Step 6 - Periksa hostname resolution

```bash
getent hosts dbserver
```

### Step 7 - Periksa service resolver

```bash
systemctl is-active systemd-resolved
```

## Verification

- [ ] Interface berhasil diperiksa.
- [ ] IPv4 dan IPv6 berhasil diperiksa.
- [ ] Netplan configuration valid.
- [ ] Routing table dapat dibaca.
- [ ] DNS resolver dapat diperiksa.
- [ ] Hostname resolution berhasil.

---

# TASK 19 - Cleanup and Restore

## Objective

Mengembalikan konfigurasi jaringan ke kondisi awal.

## Steps

### Step 1 - Hapus file Netplan tambahan

Hanya jika file `99-mysettings.yaml` dibuat oleh lab:

```bash
sudo rm -f /etc/netplan/99-mysettings.yaml
```

### Step 2 - Pulihkan konfigurasi Netplan

Jika file asli tidak pernah diubah, cukup pastikan file tambahan sudah dihapus.

Jika file asli diubah, pulihkan hanya file yang sebelumnya dibackup dan memang diubah oleh lab.

Contoh:

```bash
sudo cp -a /root/netplan-backup/50-cloud-init.yaml /etc/netplan/
```

Gunakan nama file backup yang benar-benar tersedia.

### Step 3 - Pulihkan resolver configuration

Jika file diubah oleh lab:

```bash
sudo cp -a /root/resolved.conf.lab-backup /etc/systemd/resolved.conf
```

Restart:

```bash
sudo systemctl restart systemd-resolved.service
```

### Step 4 - Pulihkan hosts file

```bash
sudo cp -a /root/hosts.lab-backup /etc/hosts
```

### Step 5 - Terapkan konfigurasi awal secara aman

```bash
sudo netplan generate
sudo netplan try
```

Pastikan konfigurasi awal kembali normal sebelum mengonfirmasi.

### Step 6 - Final verification

```bash
ip -br addr
ip route
resolvectl status
getent hosts localhost
```

## Verification

- [ ] File konfigurasi tambahan dihapus.
- [ ] File asli dipulihkan jika diubah.
- [ ] DNS configuration kembali sesuai kondisi awal.
- [ ] Hosts file kembali sesuai kondisi awal.
- [ ] Koneksi administrator tetap tersedia.

---

## 5. Troubleshooting Guide

### Problem 1 - Interface Not Found

```bash
ip link
```

Gunakan nama interface aktual.

### Problem 2 - Netplan YAML Error

```bash
sudo netplan generate
```

Periksa indentation, tanda titik dua, dan struktur list.

### Problem 3 - Network Connectivity Lost

Jangan mengubah interface utama secara sembarangan.

Gunakan mekanisme rollback `netplan try`. Jika masih memiliki akses console, pulihkan backup konfigurasi.

### Problem 4 - DNS Not Resolving

```bash
resolvectl status
resolvectl dns
```

Periksa resolver dan service `systemd-resolved`.

### Problem 5 - Hostname Not Resolving

```bash
cat /etc/hosts
getent hosts dbserver
```

Pastikan entry hostname benar.

### Problem 6 - Netplan Permission Warning

```bash
sudo chmod 600 /etc/netplan/99-mysettings.yaml
```

---

## 6. Production Relevance

| Area | Implementation |
|---|---|
| Linux Administration | Network interface management |
| Cloud Engineering | Static IP dan DNS configuration |
| DevOps | Network setup untuk deployment |
| SRE | Network troubleshooting |
| Infrastructure | Routing dan gateway management |
| System Administration | Hostname resolution |

---

## 7. Screenshot Documentation Guide

Ambil screenshot setelah setiap task berhasil diverifikasi.

| No. | Screenshot | Content |
|---|---|---|
| 01 | Initial Inspection | OS, hostname, user |
| 02 | Network Interface | ip link dan ip addr |
| 03 | IP Address Inspection | IPv4 dan IPv6 |
| 04 | Netplan Initial | Konfigurasi awal |
| 05 | Netplan Backup | File backup |
| 06 | Interface Activation | Interface UP |
| 07 | Temporary IPv4 | IPv4 address |
| 08 | Temporary IPv6 | IPv6 address |
| 09 | Static IP Netplan | YAML configuration |
| 10 | Netplan Verification | Hasil netplan try |
| 11 | DNS Configuration | nameservers |
| 12 | Routing | ip route |
| 13 | Global DNS | resolvectl status |
| 14 | Hostname Resolution | getent hosts |
| 15 | Final Audit | Semua hasil pemeriksaan |

Folder:

```text
screenshots/
├── 01-initial-inspection.png
├── 02-network-interface.png
├── 03-ip-address-inspection.png
├── 04-netplan-initial.png
├── 05-netplan-backup.png
├── 06-interface-activation.png
├── 07-temporary-ipv4.png
├── 08-temporary-ipv6.png
├── 09-static-ip-netplan.png
├── 10-netplan-verification.png
├── 11-dns-configuration.png
├── 12-routing.png
├── 13-global-dns.png
├── 14-hostname-resolution.png
└── 15-final-audit.png
```

---

## 8. Knowledge Check

1. Apa perbedaan `ip link` dan `ip addr`?
2. Apa fungsi interface loopback?
3. Bagaimana cara mengaktifkan interface?
4. Mengapa konfigurasi menggunakan `ip addr add` bersifat sementara?
5. Apa fungsi Netplan?
6. Di mana konfigurasi Netplan disimpan?
7. Apa perbedaan DHCP dan static IP?
8. Mengapa YAML indentation penting?
9. Apa fungsi `netplan try`?
10. Apa fungsi `netplan apply`?
11. Apa fungsi DNS resolver?
12. Apa perbedaan DNS interface-specific dan global DNS?
13. Apa fungsi `nameservers`?
14. Apa fungsi specific route?
15. Apa fungsi default route?
16. Apa yang dimaksud gateway?
17. Apa fungsi `resolvectl status`?
18. Apa fungsi `/etc/hosts`?
19. Bagaimana cara menguji hostname resolution?
20. Mengapa backup konfigurasi jaringan penting?

---

## 9. Lab Completion Checklist

- [ ] Initial system inspection.
- [ ] Inspect network interfaces.
- [ ] Inspect IPv4 and IPv6.
- [ ] Inspect Netplan configuration.
- [ ] Backup configuration.
- [ ] Activate interface.
- [ ] Add temporary IPv4.
- [ ] Add temporary IPv6.
- [ ] Remove temporary addresses.
- [ ] Configure static IP.
- [ ] Validate Netplan.
- [ ] Configure DNS.
- [ ] Configure routes.
- [ ] Configure global DNS.
- [ ] Configure local hostname.
- [ ] Test local domain mapping.
- [ ] Perform negative testing.
- [ ] Perform final audit.
- [ ] Cleanup and restore.
- [ ] Capture screenshots.
- [ ] Complete knowledge check.

---

## 10. Lab Status

**Topic:** Configure IPv4 and IPv6 Networking and Hostname Resolution

**Status:** Not Started

**Current Task:** Task 1 - Initial System Inspection.

Kerjakan satu task pada satu waktu. Kirimkan output terminal untuk diperiksa sebelum melanjutkan.
