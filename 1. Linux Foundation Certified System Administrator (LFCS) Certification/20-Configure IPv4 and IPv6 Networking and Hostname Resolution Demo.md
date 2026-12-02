
# Theory: Configure IPv4 and IPv6 Networking and Hostname Resolution

> **Course:** Linux Foundation Certified System Administrator (LFCS)
>
> **Category:** Linux Networking
>
> **Level:** Beginner - Intermediate
>
> **Topic:** Configure IPv4 and IPv6 Networking and Hostname Resolution
>
> **Environment:** Ubuntu Server / KodeKloud Playground
>
> **Tools:** ip, Netplan, systemd-networkd, systemd-resolved, resolvectl
>
> **Learning Duration:** 60–90 minutes
>
> **Status:** Not Started

---

## 1. Learning Overview

Pada materi ini, kita akan mempelajari cara memeriksa, mengonfigurasi, dan mengelola network settings pada Ubuntu Linux.

Linux menyediakan command `ip` untuk melihat dan mengubah konfigurasi network interfaces serta IP addresses.

Untuk konfigurasi jaringan yang bersifat permanen pada Ubuntu Server, kita menggunakan Netplan. Netplan membaca konfigurasi dari direktori `/etc/netplan/`, kemudian meneruskan pengaturan tersebut kepada networking service seperti `systemd-networkd`.

Materi ini juga membahas konfigurasi DNS resolvers, network routes, default gateway, dan local hostname resolution menggunakan file `/etc/hosts`.

Seluruh pembahasan ini merupakan dasar penting bagi Linux System Administrator, DevOps Engineer, Cloud Engineer, dan SRE.

## 2. Learning Objectives

Setelah menyelesaikan materi ini, diharapkan mampu:

1. Memahami network interfaces pada Linux.
2. Menggunakan command `ip link` dan `ip addr`.
3. Mengidentifikasi IPv4 dan IPv6 addresses.
4. Mengaktifkan dan menonaktifkan network interface.
5. Menambahkan dan menghapus IP address.
6. Memahami temporary network configuration.
7. Memahami fungsi Netplan.
8. Membaca konfigurasi Netplan YAML.
9. Mengonfigurasi static IPv4 dan IPv6.
10. Menggunakan DHCP configuration.
11. Menerapkan konfigurasi dengan `netplan try`.
12. Mengonfigurasi DNS resolvers.
13. Memahami network routes dan default gateway.
14. Menggunakan `resolvectl` untuk memeriksa DNS.
15. Mengonfigurasi local hostname resolution melalui `/etc/hosts`.

---

## 3. Understanding Network Interfaces

### 3.1 What is a Network Interface?

[Documentation] Network interface merupakan perangkat atau interface virtual yang digunakan Linux untuk berkomunikasi melalui jaringan.

Network interface dapat berupa:

- Ethernet network card.
- Wireless network card.
- Virtual network interface.
- Loopback interface.

Contoh nama network interface:

```text
lo
enp0s3
enp0s8
eth0
```

Nama interface dapat berbeda tergantung perangkat dan environment Linux.

### 3.2 Loopback Interface

[Transcript] Interface `lo` merupakan virtual interface yang digunakan sistem untuk berkomunikasi dengan dirinya sendiri.

Loopback biasanya menggunakan IPv4 address:

```text
127.0.0.1
```

Contohnya, ketika sebuah aplikasi mengakses database yang berjalan pada mesin Linux yang sama, aplikasi dapat menggunakan alamat loopback.

IPv6 loopback address:

```text
::1
```

### 3.3 Physical Network Interface

Contoh:

```text
enp0s3
```

Interface ini dapat merepresentasikan Ethernet adapter yang digunakan untuk terhubung ke jaringan.

---

## 4. Inspect Network Interfaces Using ip Command

### 4.1 ip link

[Documentation] Command `ip link` digunakan untuk menampilkan informasi network interfaces.

```bash
ip link
```

Informasi yang ditampilkan meliputi:

- Interface name.
- Interface state.
- MAC address.
- MTU.
- Interface flags.

### 4.2 ip addr

Untuk melihat IP addresses yang dikonfigurasi pada interface:

```bash
ip addr
```

Versi singkat:

```bash
ip a
```

Command ini menampilkan informasi IPv4 dan IPv6.

### 4.3 ip -c addr

Untuk menampilkan output dengan warna:

```bash
ip -c addr
```

[Transcript] Opsi `-c` membantu membedakan informasi penting dalam output.

Perhatikan posisi opsi `-c` pada command.

### 4.4 Understanding Interface States

Contoh output:

```text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP>
```

Interface tersebut berada dalam kondisi aktif.

Contoh lainnya:

```text
3: enp0s8: <BROADCAST,MULTICAST>
```

Interface tersebut tidak menunjukkan flag UP.

Perbedaan utama:

| State | Meaning |
|---|---|
| UP | Interface diaktifkan |
| DOWN | Interface tidak aktif |
| LOWER_UP | Link layer menunjukkan koneksi tersedia |

**Important:** Interface yang berstatus DOWN belum tentu memiliki IP address.

---

## 5. Activating and Deactivating Network Interfaces

### 5.1 Activate Interface

[Documentation] Untuk mengaktifkan interface yang belum aktif:

```bash
sudo ip link set dev enp0s8 up
```

Penjelasan:

| Component | Function |
|---|---|
| `sudo` | Menjalankan command dengan privilege administrator |
| `ip` | Network configuration utility |
| `link` | Mengelola network link |
| `set` | Mengubah konfigurasi |
| `dev` | Menentukan network device |
| `enp0s8` | Nama interface |
| `up` | Mengaktifkan interface |

### 5.2 Deactivate Interface

Untuk menonaktifkan interface:

```bash
sudo ip link set dev enp0s8 down
```

Perintah ini akan menonaktifkan interface yang ditentukan.

### 5.3 Verify Interface State

```bash
ip link show
```

Atau:

```bash
ip addr show
```

**Important:** Jangan menonaktifkan interface utama server yang sedang digunakan untuk mengakses playground karena dapat memutus koneksi.

---

## 6. Manually Adding IP Addresses

### 6.1 Add IPv4 Address

[Documentation] Linux memungkinkan administrator menambahkan IPv4 address secara manual ke sebuah network interface.

Contoh:

```bash
sudo ip addr add 10.0.0.40/24 dev enp0s8
```

Penjelasan:

| Component | Function |
|---|---|
| `ip addr` | Mengelola IP addresses |
| `add` | Menambahkan IP address |
| `10.0.0.40/24` | IPv4 address dan CIDR prefix |
| `dev enp0s8` | Interface tujuan |

### 6.2 Add IPv6 Address

Contoh:

```bash
sudo ip addr add fe80::921b:eff:fe3d:abcd/64 dev enp0s8
```

Perintah tersebut menambahkan IPv6 address ke interface `enp0s8`.

### 6.3 Multiple IP Addresses

[Transcript] Sebuah network interface dapat memiliki lebih dari satu IP address.

Contohnya:

```text
enp0s8
├── 10.0.0.40/24
└── fe80::921b:eff:fe3d:abcd/64
```

Dengan demikian, satu interface dapat memiliki IPv4 dan IPv6 sekaligus.

### 6.4 Verify IP Configuration

```bash
ip addr show dev enp0s8
```

Perintah ini digunakan untuk memeriksa IP address yang terpasang pada interface tersebut.

---

## 7. Removing IP Addresses

### 7.1 Delete IPv6 Address

Contoh:

```bash
sudo ip addr delete fe80::5054:ff:fe1f:8050/64 dev enp0s8
```

Command tersebut menghapus IPv6 address yang ditentukan dari interface.

### 7.2 Deactivate Interface

```bash
sudo ip link set dev enp0s8 down
```

### 7.3 Temporary Configuration

[Documentation] Konfigurasi yang dilakukan menggunakan command `ip` bersifat sementara.

Perubahan dapat hilang setelah server reboot.

Karena itu, command `ip` biasanya digunakan untuk:

- Memeriksa konfigurasi jaringan.
- Menguji konfigurasi IP sementara.
- Troubleshooting network.
- Mengaktifkan atau menonaktifkan interface.

Untuk membuat konfigurasi permanen pada Ubuntu Server, kita menggunakan Netplan.

---

## 8. Understanding Netplan

### 8.1 What is Netplan?

[Documentation] Netplan merupakan utility konfigurasi jaringan yang digunakan pada Ubuntu.

Netplan membaca file konfigurasi dari:

```text
/etc/netplan/
```

Kemudian Netplan meneruskan instruksi konfigurasi kepada networking service yang digunakan sistem.

Pada Ubuntu Server dalam demo, Netplan meneruskan konfigurasi kepada:

```text
systemd-networkd
```

### 8.2 Netplan Configuration Workflow

```text
Administrator
      |
      v
Netplan YAML Files
/etc/netplan/
      |
      v
Netplan
      |
      v
systemd-networkd
      |
      v
Network Interfaces
```

### 8.3 Inspect Current Netplan Configuration

Untuk melihat konfigurasi Netplan:

```bash
sudo netplan get
```

Contoh output:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

Penjelasan:

| Configuration | Meaning |
|---|---|
| `network` | Root configuration |
| `version: 2` | Netplan configuration version |
| `ethernets` | Ethernet interface configuration |
| `enp0s3` | Nama interface |
| `dhcp4: true` | Mengaktifkan DHCP untuk IPv4 |

### 8.4 Netplan Configuration Directory

Untuk melihat file konfigurasi:

```bash
ls /etc/netplan
```

Contoh nama file:

```text
50-cloud-init.yaml
```

Untuk membaca isinya:

```bash
sudo cat /etc/netplan/50-cloud-init.yaml
```

File tersebut berisi konfigurasi network yang digunakan Netplan.

---

## 9. Understanding DHCP Configuration

### 9.1 What is DHCP?

DHCP merupakan singkatan dari Dynamic Host Configuration Protocol.

DHCP digunakan untuk memberikan network configuration secara otomatis kepada perangkat.

Contohnya, ketika laptop terhubung ke Wi-Fi rumah, router dapat memberikan IP address secara otomatis melalui DHCP.

### 9.2 DHCP IPv4

Contoh Netplan configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

Artinya interface `enp0s3` meminta konfigurasi IPv4 melalui DHCP.

### 9.3 Disable DHCP

Untuk menggunakan static IP, DHCP dapat dinonaktifkan:

```yaml
dhcp4: false
dhcp6: false
```

Penjelasan:

- `dhcp4: false`: menonaktifkan DHCP IPv4.
- `dhcp6: false`: menonaktifkan DHCP IPv6.

---

## 10. Permanent Static IP Configuration with Netplan

### 10.1 Why Use Static IP?

Static IP digunakan ketika administrator ingin menentukan IP address secara manual.

Contohnya, server aplikasi atau database mungkin membutuhkan alamat IP yang tetap agar lebih mudah diakses oleh layanan lain.

### 10.2 Create New Netplan File

[Documentation] Untuk mengonfigurasi interface Ethernet yang berbeda, administrator dapat membuat file konfigurasi baru.

Contoh:

```bash
sudo vim /etc/netplan/99-mysettings.yaml
```

[Transcript] Netplan memproses file YAML berdasarkan urutan alfabetis.

Prefix angka seperti `99` digunakan agar file konfigurasi tersebut diproses setelah file dengan nama yang lebih kecil secara alfabetis.

### 10.3 Static IPv4 and IPv6 Configuration

Contoh konfigurasi:

```yaml
network:
  ethernets:
    enp0s8:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.0.0.9/24
        - fe80::921b:eff:fe3d:abcd/64
  version: 2
```

Penjelasan:

| Configuration | Function |
|---|---|
| `enp0s8` | Interface yang dikonfigurasi |
| `dhcp4: false` | Menonaktifkan DHCP IPv4 |
| `dhcp6: false` | Menonaktifkan DHCP IPv6 |
| `addresses` | Daftar IP addresses |
| `10.0.0.9/24` | Static IPv4 |
| `fe80::921b:eff:fe3d:abcd/64` | IPv6 address |

### 10.4 Understanding YAML Indentation

[Transcript] YAML sangat memperhatikan indentation.

Contoh:

```yaml
network:
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 10.0.0.9/24
```

Hubungan parent dan child ditentukan oleh indentation.

Tanda `-` menunjukkan sebuah element dalam list.

Contoh:

```yaml
addresses:
  - 10.0.0.9/24
  - fe80::921b:eff:fe3d:abcd/64
```

Kedua IP address tersebut merupakan element dalam daftar `addresses`.

Kesalahan indentation dapat menyebabkan Netplan gagal membaca konfigurasi.

---

## 11. Applying Netplan Configuration

### 11.1 netplan apply

Untuk menerapkan konfigurasi:

```bash
sudo netplan apply
```

Command tersebut langsung menerapkan perubahan konfigurasi.

Namun, jika konfigurasi salah, konektivitas jaringan dapat terganggu.

### 11.2 netplan try

[Documentation] Metode yang lebih aman untuk menguji konfigurasi adalah:

```bash
sudo netplan try
```

Command ini menerapkan konfigurasi sementara dan menampilkan countdown.

Administrator harus mengonfirmasi perubahan sebelum waktu habis.

Jika tidak dikonfirmasi, Netplan akan mencoba mengembalikan konfigurasi sebelumnya.

### 11.3 Configure Timeout

Untuk menentukan timeout yang lebih singkat:

```bash
sudo netplan try --timeout 30
```

### 11.4 Cancel Configuration

Tekan:

```text
Ctrl + C
```

Untuk membatalkan proses konfigurasi.

### 11.5 Confirm Configuration

Jika konfigurasi benar dan konektivitas berjalan normal, tekan ENTER sesuai instruksi Netplan sebelum countdown berakhir.

### 11.6 Netplan File Permissions

Jika muncul warning:

```text
Permissions for /etc/netplan/99-mysettings.yaml are too open.
Netplan configuration should NOT be accessible by others.
```

Atur permission file:

```bash
sudo chmod 600 /etc/netplan/99-mysettings.yaml
```

Permission `600` membatasi akses file kepada owner.

---

## 12. Configure DNS Resolvers with Netplan

### 12.1 What is DNS?

DNS merupakan singkatan dari Domain Name System.

DNS digunakan untuk menerjemahkan hostname atau domain name menjadi IP address.

Contoh:

```text
kodekloud.com
```

Ketika perangkat ingin mengakses domain tersebut, perangkat membutuhkan DNS resolver untuk mencari IP address yang terkait.

### 12.2 Configure DNS Servers

Netplan memungkinkan administrator menentukan DNS resolvers pada interface tertentu.

Contoh:

```yaml
network:
  ethernets:
    enp0s8:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.0.0.9/24
      nameservers:
        addresses:
          - 8.8.4.4
          - 8.8.8.8
  version: 2
```

Penjelasan:

| Configuration | Meaning |
|---|---|
| `nameservers` | Konfigurasi DNS |
| `addresses` | Daftar DNS server |
| `8.8.4.4` | DNS resolver |
| `8.8.8.8` | DNS resolver |

Dalam contoh materi, alamat tersebut merupakan DNS server milik Google.

### 12.3 Verify DNS Configuration

Gunakan:

```bash
resolvectl status
```

Untuk output yang lebih ringkas:

```bash
resolvectl dns
```

---

## 13. Configure Global DNS Resolvers

### 13.1 Interface-Specific DNS vs Global DNS

DNS yang ditentukan pada konfigurasi Netplan dapat diterapkan pada interface tertentu.

Namun, terkadang administrator ingin menggunakan DNS resolver secara global.

### 13.2 Edit systemd-resolved Configuration

File konfigurasi:

```text
/etc/systemd/resolved.conf
```

Edit menggunakan:

```bash
sudo vim /etc/systemd/resolved.conf
```

Tambahkan atau aktifkan konfigurasi DNS:

```ini
DNS=1.1.1.1 9.9.9.9
```

### 13.3 Restart Resolver Service

Setelah perubahan disimpan:

```bash
sudo systemctl restart systemd-resolved.service
```

### 13.4 Verify Global DNS

Periksa status:

```bash
resolvectl status
```

Periksa DNS servers:

```bash
resolvectl dns
```

[Transcript] Konfigurasi tersebut digunakan untuk mengatur resolver secara global, bukan hanya pada satu network interface.

---

## 14. Understanding Network Routes

### 14.1 What is Network Routing?

Network routing merupakan proses menentukan jalur yang digunakan untuk mengirimkan paket ke jaringan tujuan.

Linux menggunakan routing table untuk menentukan ke mana traffic harus dikirim.

### 14.2 Configure Routes in Netplan

Contoh:

```yaml
network:
  ethernets:
    enp0s8:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.0.0.9/24
      routes:
        - to: 192.168.0.0/24
          via: 10.0.0.100
        - to: default
          via: 10.0.0.1
  version: 2
```

### 14.3 Specific Network Route

Konfigurasi:

```yaml
- to: 192.168.0.0/24
  via: 10.0.0.100
```

Artinya traffic yang menuju network `192.168.0.0/24` akan diarahkan melalui gateway `10.0.0.100`.

### 14.4 Default Route

Konfigurasi:

```yaml
- to: default
  via: 10.0.0.1
```

Default route digunakan ketika tidak ada route yang lebih spesifik untuk destination yang dituju.

### 14.5 Understanding Gateway

Gateway merupakan perangkat atau server yang meneruskan traffic dari satu network menuju network lainnya.

Contohnya, router rumah biasanya bertindak sebagai gateway untuk menghubungkan perangkat lokal dengan internet.

### 14.6 Verify Routing Table

Gunakan:

```bash
ip route
```

Contoh output:

```text
default via 10.0.0.1 dev enp0s8
10.0.0.0/24 dev enp0s8
192.168.0.0/24 via 10.0.0.100 dev enp0s8
```

Penjelasan:

| Route | Meaning |
|---|---|
| `default` | Jalur default |
| `via 10.0.0.1` | Gateway |
| `10.0.0.0/24` | Connected network |
| `192.168.0.0/24` | Network tujuan melalui gateway tertentu |

---

## 15. Local Hostname Resolution with /etc/hosts

### 15.1 What is Hostname Resolution?

Hostname resolution merupakan proses menerjemahkan nama host menjadi IP address.

Contohnya:

```text
dbserver
```

Daripada mengingat IP address database server, administrator dapat menggunakan hostname.

### 15.2 Understanding /etc/hosts

[Documentation] File `/etc/hosts` digunakan untuk menghubungkan hostname dengan IP address secara lokal.

Lokasi:

```text
/etc/hosts
```

Contoh:

```text
127.0.123.123 dbserver
```

Artinya hostname `dbserver` akan diarahkan ke IP address `127.0.123.123`.

### 15.3 Edit Hosts File

Buka file:

```bash
sudo vim /etc/hosts
```

Tambahkan:

```text
127.0.123.123 dbserver
```

Simpan perubahan.

### 15.4 Test Hostname Resolution

Gunakan:

```bash
ping dbserver
```

Contoh output:

```text
PING dbserver (127.0.123.123) 56(84) bytes of data.
64 bytes from dbserver (127.0.123.123): icmp_seq=1 ttl=64 time=0.055 ms
```

Sistem berhasil menerjemahkan hostname `dbserver` menjadi IP address.

### 15.5 Map a Domain Name Locally

[Transcript] File `/etc/hosts` juga dapat digunakan untuk menguji pemetaan domain tertentu.

Contoh:

```text
1.2.3.4 example.com
```

Dengan konfigurasi tersebut, sistem akan mengarahkan hostname `example.com` ke IP address `1.2.3.4` melalui local hosts mapping.

Teknik ini dapat digunakan untuk menguji website sebelum benar-benar di-host secara online.

**Important:** Jangan menambahkan mapping yang dapat mengganggu domain atau layanan yang digunakan sistem.

---

## 16. Netplan Documentation and Examples

### 16.1 Manual Page

Untuk membaca dokumentasi Netplan:

```bash
man netplan
```

Gunakan pencarian dalam manual:

```text
/address
```

Atau:

```text
/default routes
```

Tekan `n` untuk menemukan hasil pencarian berikutnya.

### 16.2 Netplan Example Directory

Netplan menyediakan contoh konfigurasi:

```text
/usr/share/doc/netplan/examples
```

Untuk melihat file:

```bash
ls /usr/share/doc/netplan/examples
```

### 16.3 DHCP Example

Contoh file:

```text
dhcp.yaml
```

Isi:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: true
```

### 16.4 Static Configuration Example

Contoh file:

```text
static.yaml
```

Isi:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      addresses:
        - 10.10.10.2/24
      nameservers:
        search: [mydomain, otherdomain]
        addresses: [10.10.10.1, 1.1.1.1]
      routes:
        - to: default
          via: 10.10.10.1
```

Contoh konfigurasi tersebut dapat digunakan sebagai referensi ketika membuat file Netplan baru.

---

## 17. Important Commands Reference

| Command | Function |
|---|---|
| `ip link` | Melihat network interfaces |
| `ip addr` | Melihat IP addresses |
| `ip a` | Versi singkat ip addr |
| `ip -c addr` | Menampilkan output berwarna |
| `ip link set dev enp0s8 up` | Mengaktifkan interface |
| `ip link set dev enp0s8 down` | Menonaktifkan interface |
| `ip addr add IP/PREFIX dev INTERFACE` | Menambahkan IP address |
| `ip addr delete IP/PREFIX dev INTERFACE` | Menghapus IP address |
| `sudo netplan get` | Melihat konfigurasi Netplan |
| `sudo netplan try` | Menguji konfigurasi Netplan |
| `sudo netplan apply` | Menerapkan konfigurasi Netplan |
| `resolvectl status` | Melihat status DNS resolver |
| `resolvectl dns` | Melihat DNS server |
| `ip route` | Melihat routing table |
| `sudo systemctl restart systemd-resolved` | Restart resolver service |
| `sudo chmod 600 FILE` | Mengatur permission file |
| `man netplan` | Membuka manual Netplan |

---

## 18. Troubleshooting

### Problem 1 - Network Interface Is DOWN

Periksa:

```bash
ip link show
```

Jika interface memang perlu diaktifkan:

```bash
sudo ip link set dev enp0s8 up
```

Pastikan interface yang digunakan bukan interface utama untuk koneksi remote.

### Problem 2 - IP Address Is Not Assigned

Periksa:

```bash
ip addr show
```

Jika menggunakan DHCP, periksa konfigurasi Netplan:

```bash
sudo netplan get
```

### Problem 3 - Netplan Configuration Error

Periksa YAML configuration dan indentation.

Gunakan:

```bash
sudo netplan try
```

Jika konfigurasi tidak dapat digunakan, batalkan atau biarkan timeout agar perubahan dicoba untuk dikembalikan.

### Problem 4 - Netplan Permission Warning

Periksa permission:

```bash
ls -l /etc/netplan/
```

Atur permission file yang sesuai:

```bash
sudo chmod 600 /etc/netplan/99-mysettings.yaml
```

### Problem 5 - DNS Resolution Failure

Periksa resolver:

```bash
resolvectl status
```

Periksa DNS server:

```bash
resolvectl dns
```

### Problem 6 - Routing Problem

Periksa:

```bash
ip route
```

Pastikan destination route dan gateway sesuai dengan network design.

### Problem 7 - Hostname Cannot Be Resolved

Periksa:

```bash
cat /etc/hosts
```

Pastikan hostname dan IP address ditulis dengan benar.

---

## 19. Production Relevance

Materi ini sangat relevan dalam pekerjaan Linux System Administration, DevOps, Cloud Engineering, dan SRE.

| Area | Application |
|---|---|
| Linux Administration | Mengelola IP address dan network interface |
| Cloud Engineering | Mengonfigurasi static IP dan DNS |
| DevOps | Menyiapkan networking untuk aplikasi |
| SRE | Melakukan network troubleshooting |
| Infrastructure | Mengelola gateway dan routing |
| System Administration | Mengelola hostname resolution |

Contoh penerapan di lingkungan production:

- Server aplikasi menggunakan static IP.
- DNS resolver digunakan untuk menemukan service.
- Default gateway digunakan untuk mengakses network lain.
- Local hosts mapping digunakan untuk pengujian internal.
- Netplan digunakan untuk menyimpan konfigurasi jaringan secara permanen.

---

## 20. Knowledge Check

Jawab pertanyaan berikut untuk menguji pemahaman materi.

1. Apa fungsi network interface pada Linux?
2. Apa fungsi loopback interface?
3. Apa perbedaan `ip link` dan `ip addr`?
4. Bagaimana cara mengaktifkan network interface?
5. Bagaimana cara menonaktifkan network interface?
6. Bagaimana cara menambahkan IPv4 address secara manual?
7. Bagaimana cara menambahkan IPv6 address?
8. Mengapa konfigurasi menggunakan command `ip` bersifat sementara?
9. Apa fungsi Netplan?
10. Di mana Netplan menyimpan file konfigurasi?
11. Apa fungsi `dhcp4: true`?
12. Apa perbedaan DHCP dan static IP?
13. Mengapa YAML indentation penting?
14. Apa fungsi `netplan try`?
15. Apa perbedaan `netplan try` dan `netplan apply`?
16. Apa fungsi `nameservers`?
17. Apa fungsi DNS resolver?
18. Apa fungsi network route?
19. Apa yang dimaksud default gateway?
20. Apa fungsi `resolvectl status`?
21. Apa fungsi `/etc/hosts`?
22. Bagaimana cara menghubungkan hostname dengan IP address secara lokal?

---

## 21. Learning Completion Checklist

- [ ] Memahami network interfaces.
- [ ] Memahami loopback interface.
- [ ] Memahami command ip link.
- [ ] Memahami command ip addr.
- [ ] Memahami IPv4 dan IPv6 pada interface.
- [ ] Memahami aktivasi interface.
- [ ] Memahami penambahan IP address.
- [ ] Memahami penghapusan IP address.
- [ ] Memahami temporary configuration.
- [ ] Memahami Netplan.
- [ ] Memahami DHCP configuration.
- [ ] Memahami static IP configuration.
- [ ] Memahami YAML indentation.
- [ ] Memahami netplan try.
- [ ] Memahami DNS resolvers.
- [ ] Memahami global DNS.
- [ ] Memahami network routes.
- [ ] Memahami default gateway.
- [ ] Memahami resolvectl.
- [ ] Memahami /etc/hosts.
- [ ] Menyelesaikan knowledge check.

---

## 22. Learning Status

**Topic:** Configure IPv4 and IPv6 Networking and Hostname Resolution

**Status:** Theory - Not Started

**Next Step:** Study the theory and complete the knowledge check.

Setelah selesai mempelajari materi ini, kita akan melanjutkan ke hands-on lab untuk mempraktikkan network interface configuration, static IP, Netplan, DNS, routing, dan hostname resolution.
