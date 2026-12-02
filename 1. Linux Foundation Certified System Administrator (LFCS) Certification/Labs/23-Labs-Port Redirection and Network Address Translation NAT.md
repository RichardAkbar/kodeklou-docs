
# Lab: Port Redirection and Network Address Translation (NAT)

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Networking  
> **Level:** Beginner – Intermediate  
> **Topic:** Port Redirection and Network Address Translation (NAT)  
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground  
> **Tools:** Linux, iproute2, iptables, sysctl, curl, Python3  
> **Estimated Duration:** 90–120 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan konfigurasi Port Redirection dan Network Address Translation (NAT) pada Linux.

Kita akan membangun simulasi jaringan yang terdiri dari tiga Linux Network Namespace:

- Client: perangkat yang mengirim request.
- Gateway: server Linux yang meneruskan traffic.
- Private Server: server internal yang menjalankan HTTP service.

Kita akan mengonfigurasi IP Address, routing, IP Forwarding, DNAT, dan Masquerading.

Selanjutnya, kita akan menguji apakah request dari Client dapat diteruskan melalui Gateway menuju Private Server.

Lab menggunakan Linux Network Namespace agar konfigurasi jaringan terisolasi dari network utama mesin.

## 2. Scenario

Sebuah perusahaan memiliki private application server yang tidak dapat diakses langsung dari jaringan client.

Perusahaan menggunakan Linux Gateway untuk meneruskan koneksi menuju server internal.

Sebagai engineer, kamu diminta untuk:

1. Memeriksa kemampuan Linux environment.
2. Membuat simulasi jaringan menggunakan Network Namespace.
3. Mengonfigurasi IP Address pada setiap perangkat.
4. Mengatur routing antar-network.
5. Mengaktifkan IP Forwarding.
6. Membuat DNAT untuk Port Redirection.
7. Mengonfigurasi Masquerading.
8. Menguji konektivitas dan HTTP service.
9. Memeriksa NAT rules.
10. Membersihkan konfigurasi lab.

## 3. Lab Architecture

```text
                    CLIENT
                 10.0.0.2/24
                      |
                      |
                 10.0.0.0/24
                      |
                      |
             +------------------+
             |     GATEWAY      |
             |                  |
             |  10.0.0.1/24     |
             |  192.168.0.1/24  |
             |                  |
             |   IP Forwarding  |
             |       DNAT       |
             |   Masquerading   |
             +------------------+
                      |
                      |
                192.168.0.0/24
                      |
                      |
               PRIVATE SERVER
                192.168.0.5/24
                   HTTP :80
```

### Network Configuration

| Device | Interface | IP Address |
|---|---|---|
| Client | client0 | 10.0.0.2/24 |
| Gateway | gw-client | 10.0.0.1/24 |
| Gateway | gw-server | 192.168.0.1/24 |
| Private Server | server0 | 192.168.0.5/24 |

### Port Redirection

| Source | Destination |
|---|---|
| Gateway port 8080 | Private Server port 80 |
| Protocol | TCP |

### NAT Configuration

- DNAT: mengubah destination menuju 192.168.0.5:80.
- Masquerading: mengubah source IP menjadi alamat interface Gateway pada private network.

## 4. Learning Objectives

Setelah menyelesaikan lab, kamu diharapkan mampu:

- Memeriksa network interface dan routing.
- Menggunakan Linux Network Namespace.
- Membuat virtual network interface menggunakan veth.
- Mengonfigurasi IPv4 Address.
- Membuat routing antar-network.
- Mengaktifkan IP Forwarding.
- Mengonfigurasi DNAT menggunakan iptables.
- Mengonfigurasi Masquerading.
- Memverifikasi NAT rules.
- Melakukan troubleshooting konektivitas.
- Membersihkan konfigurasi lab dengan aman.

## 5. Prerequisites

Pastikan environment memiliki:

- Linux Ubuntu atau distribusi Linux yang kompatibel.
- Hak akses sudo atau root.
- iproute2.
- iptables.
- sysctl.
- curl.
- Python3.

**Penting:**

Lab ini menggunakan Network Namespace bernama `nat-client`, `nat-gateway`, dan `nat-server`.

Semua konfigurasi jaringan dibuat di dalam namespace tersebut, bukan dengan mengubah interface jaringan utama.

Jika environment tidak mendukung Network Namespace, jangan memaksakan perintah. Kirim output error agar kita evaluasi terlebih dahulu.

Jangan menjalankan `iptables --flush`, `ufw reset`, atau mengubah firewall utama host.

---

## 6. Task 1 — Inspect Linux Environment

### Objective

Memeriksa environment Linux dan memastikan tools yang diperlukan tersedia sebelum membuat simulasi jaringan.

### Steps

1. Buka terminal Linux.
2. Periksa user yang sedang digunakan.
3. Periksa hostname dan versi OS.
4. Periksa ketersediaan tools.
5. Periksa apakah user mempunyai hak sudo.

### Commands

```bash
whoami
hostname
cat /etc/os-release
sudo -l
```

Periksa tools:

```bash
command -v ip
command -v iptables
command -v sysctl
command -v curl
command -v python3
```

Periksa versi:

```bash
ip -V
iptables --version
python3 --version
```

### Expected Output

Contoh:

```text
root
ubuntu

NAME="Ubuntu"
VERSION="24.04 LTS"

 /usr/sbin/ip
/usr/sbin/iptables
/usr/sbin/sysctl
/usr/bin/curl
/usr/bin/python3
```

Output dapat berbeda tergantung environment.

### Verification

Pastikan:

- Linux dapat diakses.
- Perintah `ip` tersedia.
- `iptables` tersedia.
- Python3 tersedia.
- Kamu memiliki privilege yang diperlukan.

### Checkpoint

Jangan lanjut sebelum hasil pemeriksaan environment berhasil dievaluasi.

---

## 7. Task 2 — Inspect Network Configuration

### Objective

Memahami konfigurasi jaringan awal sebelum membuat Network Namespace.

### Commands

Periksa network interface:

```bash
ip a
```

Periksa routing table:

```bash
ip route
```

Periksa IP Forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Periksa Network Namespace yang tersedia:

```bash
ip netns list
```

### Expected Output

Contoh routing table:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link
```

Nilai IP Forwarding dapat berupa:

```text
net.ipv4.ip_forward = 0
```

atau:

```text
net.ipv4.ip_forward = 1
```

### Verification

Catat:

- Interface utama.
- IP Address utama.
- Default Gateway.
- Status IPv4 Forwarding.
- Network Namespace yang sudah tersedia.

Kita tidak akan mengubah konfigurasi host utama.

---

## 8. Task 3 — Create Network Namespaces

### Objective

Membuat tiga lingkungan jaringan terisolasi yang merepresentasikan Client, Gateway, dan Private Server.

### Steps

Buat namespace Client:

```bash
sudo ip netns add nat-client
```

Buat namespace Gateway:

```bash
sudo ip netns add nat-gateway
```

Buat namespace Private Server:

```bash
sudo ip netns add nat-server
```

### Verification

```bash
sudo ip netns list
```

### Expected Output

```text
nat-server
nat-gateway
nat-client
```

Urutan output dapat berbeda.

### Checkpoint

Pastikan ketiga namespace berhasil dibuat.

---

## 9. Task 4 — Create Virtual Network Interfaces

### Objective

Menghubungkan Client, Gateway, dan Private Server menggunakan virtual Ethernet pair (veth).

### Steps

Buat koneksi Client ke Gateway:

```bash
sudo ip link add client0 type veth peer name gw-client
```

Pindahkan interface ke namespace masing-masing:

```bash
sudo ip link set client0 netns nat-client
sudo ip link set gw-client netns nat-gateway
```

Buat koneksi Gateway ke Private Server:

```bash
sudo ip link add gw-server type veth peer name server0
```

Pindahkan interface:

```bash
sudo ip link set gw-server netns nat-gateway
sudo ip link set server0 netns nat-server
```

### Verification

Periksa interface Client:

```bash
sudo ip -n nat-client link
```

Periksa interface Gateway:

```bash
sudo ip -n nat-gateway link
```

Periksa interface Server:

```bash
sudo ip -n nat-server link
```

### Expected Output

Client memiliki:

```text
lo
client0
```

Gateway memiliki:

```text
lo
gw-client
gw-server
```

Server memiliki:

```text
lo
server0
```

---

## 10. Task 5 — Configure IP Addresses

### Objective

Memberikan IP Address sesuai network architecture.

### Steps

Aktifkan loopback interface:

```bash
sudo ip -n nat-client link set lo up
sudo ip -n nat-gateway link set lo up
sudo ip -n nat-server link set lo up
```

Konfigurasi Client:

```bash
sudo ip -n nat-client addr add 10.0.0.2/24 dev client0
sudo ip -n nat-client link set client0 up
```

Konfigurasi Gateway:

```bash
sudo ip -n nat-gateway addr add 10.0.0.1/24 dev gw-client
sudo ip -n nat-gateway addr add 192.168.0.1/24 dev gw-server

sudo ip -n nat-gateway link set gw-client up
sudo ip -n nat-gateway link set gw-server up
```

Konfigurasi Private Server:

```bash
sudo ip -n nat-server addr add 192.168.0.5/24 dev server0
sudo ip -n nat-server link set server0 up
```

### Verification

Periksa Client:

```bash
sudo ip -n nat-client addr
```

Periksa Gateway:

```bash
sudo ip -n nat-gateway addr
```

Periksa Private Server:

```bash
sudo ip -n nat-server addr
```

### Expected Output

Client:

```text
10.0.0.2/24
```

Gateway:

```text
10.0.0.1/24
192.168.0.1/24
```

Private Server:

```text
192.168.0.5/24
```

---

## 11. Task 6 — Configure Network Routing

### Objective

Mengatur routing agar Client dan Private Server dapat menggunakan Gateway untuk berkomunikasi antar-network.

### Steps

Tambahkan default route pada Client:

```bash
sudo ip -n nat-client route add default via 10.0.0.1
```

Tambahkan default route pada Private Server:

```bash
sudo ip -n nat-server route add default via 192.168.0.1
```

### Verification

Periksa routing Client:

```bash
sudo ip -n nat-client route
```

Periksa routing Gateway:

```bash
sudo ip -n nat-gateway route
```

Periksa routing Server:

```bash
sudo ip -n nat-server route
```

### Expected Output

Client:

```text
default via 10.0.0.1 dev client0
10.0.0.0/24 dev client0
```

Private Server:

```text
default via 192.168.0.1 dev server0
192.168.0.0/24 dev server0
```

### Negative Test

Coba ping Private Server dari Client:

```bash
sudo ip netns exec nat-client ping -c 3 192.168.0.5
```

Sebelum IP Forwarding diaktifkan, komunikasi antar-network seharusnya belum berhasil.

### Verification

Catat hasil ping dan perhatikan perbedaan antara routing yang sudah dibuat dengan forwarding yang belum diaktifkan.

---

## 12. Task 7 — Enable IP Forwarding

### Objective

Mengaktifkan IPv4 forwarding pada Gateway.

### Steps

Periksa nilai awal:

```bash
sudo ip netns exec nat-gateway sysctl net.ipv4.ip_forward
```

Aktifkan forwarding hanya di namespace Gateway:

```bash
sudo ip netns exec nat-gateway sysctl -w net.ipv4.ip_forward=1
```

### Verification

```bash
sudo ip netns exec nat-gateway sysctl net.ipv4.ip_forward
```

### Expected Output

```text
net.ipv4.ip_forward = 1
```

### Test Connectivity

Dari Client:

```bash
sudo ip netns exec nat-client ping -c 3 192.168.0.5
```

### Expected Result

Client sekarang dapat mencapai Private Server melalui Gateway.

### Important Note

Konfigurasi ini berlaku untuk namespace Gateway dalam lab. Kita tidak mengubah IP Forwarding pada host utama.

---

## 13. Task 8 — Deploy HTTP Service on Private Server

### Objective

Menjalankan HTTP service pada Private Server agar dapat digunakan untuk menguji Port Redirection.

### Steps

Periksa Python3:

```bash
sudo ip netns exec nat-server python3 --version
```

Jalankan HTTP Server:

```bash
sudo ip netns exec nat-server sh -c \
'python3 -m http.server 80 --bind 192.168.0.5 >/tmp/nat-http.log 2>&1 &'
```

Periksa listening port:

```bash
sudo ip netns exec nat-server ss -lntp
```

### Expected Output

Contoh:

```text
LISTEN 0 5 192.168.0.5:80
```

### Test HTTP Directly

```bash
sudo ip netns exec nat-client curl http://192.168.0.5
```

### Verification

Client harus menerima HTTP response dari Private Server.

Catatan: Pada tahap ini Client mengakses Private Server secara langsung melalui routing, bukan melalui Port Redirection.

---

## 14. Task 9 — Configure DNAT Port Redirection

### Objective

Meneruskan koneksi TCP yang masuk ke Gateway port 8080 menuju Private Server port 80.

### Scenario

```text
Client
10.0.0.2
   |
   v
Gateway
10.0.0.1:8080
   |
   | DNAT
   v
Private Server
192.168.0.5:80
```

### Steps

Buat DNAT rule:

```bash
sudo ip netns exec nat-gateway iptables -t nat -A PREROUTING \
-i gw-client \
-p tcp \
--dport 8080 \
-j DNAT \
--to-destination 192.168.0.5:80
```

### Explanation

| Option | Function |
|---|---|
| -t nat | Menggunakan NAT table |
| -A PREROUTING | Menambahkan rule ke PREROUTING |
| -i gw-client | Incoming interface |
| -p tcp | Protocol TCP |
| --dport 8080 | Incoming destination port |
| -j DNAT | Menggunakan DNAT |
| --to-destination | Destination IP dan port baru |

### Verification

Periksa NAT rules:

```bash
sudo ip netns exec nat-gateway iptables -t nat -L -n -v
```

Periksa format rules:

```bash
sudo ip netns exec nat-gateway iptables -t nat -S
```

### Test Port Redirection

Dari Client:

```bash
sudo ip netns exec nat-client curl http://10.0.0.1:8080
```

### Expected Result

Client mengakses Gateway port 8080 dan menerima response dari HTTP Server di Private Server port 80.

---

## 15. Task 10 — Configure Masquerading

### Objective

Mengubah source IP packet yang diteruskan menuju Private Server menggunakan Masquerading.

### Steps

Tambahkan Masquerading rule:

```bash
sudo ip netns exec nat-gateway iptables -t nat -A POSTROUTING \
-s 10.0.0.0/24 \
-o gw-server \
-j MASQUERADE
```

### Explanation

| Option | Function |
|---|---|
| -t nat | NAT table |
| -A POSTROUTING | Menambahkan rule ke POSTROUTING |
| -s 10.0.0.0/24 | Source network |
| -o gw-server | Outgoing interface |
| -j MASQUERADE | Mengaktifkan Masquerading |

### Verification

```bash
sudo ip netns exec nat-gateway iptables -t nat -L POSTROUTING -n -v
```

### Test HTTP Again

```bash
sudo ip netns exec nat-client curl http://10.0.0.1:8080
```

### Expected Result

HTTP response tetap diterima oleh Client.

### Understand the Difference

Tanpa Masquerading, Private Server dapat melihat source IP Client, yaitu 10.0.0.2.

Dengan Masquerading, source IP yang terlihat oleh Private Server menjadi alamat Gateway pada private network, yaitu 192.168.0.1.

---

## 16. Task 11 — Inspect NAT Rules

### Objective

Memeriksa seluruh NAT configuration yang sudah dibuat.

### Commands

List NAT rules:

```bash
sudo ip netns exec nat-gateway iptables -t nat -L -n -v
```

List NAT rules dalam format command:

```bash
sudo ip netns exec nat-gateway iptables -t nat -S
```

Periksa FORWARD chain:

```bash
sudo ip netns exec nat-gateway iptables -L FORWARD -n -v
```

### Expected Result

NAT table harus memiliki:

- PREROUTING rule untuk DNAT.
- POSTROUTING rule untuk Masquerading.

### Checkpoint

Pastikan rule DNAT dan Masquerading sesuai dengan network architecture.

---

## 17. Task 12 — Negative Test and Troubleshooting

### Objective

Memahami bagaimana kesalahan konfigurasi dapat memengaruhi koneksi.

### Test 1 — Wrong Destination Port

Coba akses port yang tidak dikonfigurasi:

```bash
sudo ip netns exec nat-client curl --connect-timeout 3 http://10.0.0.1:8090
```

Expected result:

```text
Connection failed or timed out
```

### Test 2 — Inspect IP Forwarding

Periksa forwarding:

```bash
sudo ip netns exec nat-gateway sysctl net.ipv4.ip_forward
```

Pastikan hasilnya:

```text
net.ipv4.ip_forward = 1
```

### Test 3 — Inspect NAT Rules

```bash
sudo ip netns exec nat-gateway iptables -t nat -L -n -v
```

Pastikan DNAT dan Masquerading rules tersedia.

### Troubleshooting Checklist

- [ ] Interface sudah aktif.
- [ ] IP Address sesuai.
- [ ] Routing table sesuai.
- [ ] IP Forwarding aktif.
- [ ] HTTP service berjalan.
- [ ] DNAT rule tersedia.
- [ ] Masquerading rule tersedia.
- [ ] Request menuju port yang benar.

---

## 18. Task 13 — Inspect nftables Rules

### Objective

Memahami bagaimana konfigurasi firewall dapat dilihat melalui nftables.

### Command

Periksa apakah nft tersedia:

```bash
command -v nft
```

Jika tersedia, jalankan:

```bash
sudo ip netns exec nat-gateway nft list ruleset
```

### Expected Result

Jika environment menggunakan iptables dengan nftables compatibility backend, beberapa rules dapat terlihat dalam nftables ruleset.

Jika tidak ada output atau backend tidak mendukung tampilan tersebut, catat hasilnya. Jangan mengubah backend firewall hanya untuk menyamakan output.

---

## 19. Task 14 — Cleanup Lab Environment

### Objective

Menghapus konfigurasi simulasi dan mengembalikan environment lab ke kondisi awal.

### Important

Cleanup hanya dilakukan pada namespace yang dibuat khusus untuk lab ini.

Jangan menghapus namespace lain yang sudah ada sebelumnya.

### Steps

Hentikan namespace lab:

```bash
sudo ip netns del nat-client
sudo ip netns del nat-gateway
sudo ip netns del nat-server
```

Perintah penghapusan namespace juga menghapus virtual interfaces yang berada di dalamnya.

### Verification

```bash
sudo ip netns list
```

Pastikan namespace berikut sudah tidak ada:

```text
nat-client
nat-gateway
nat-server
```

### Final Check

```bash
ip a
ip route
```

Pastikan network interface dan routing host utama tidak berubah akibat lab.

---

## 20. Troubleshooting Reference

| Problem | Possible Cause | Solution |
|---|---|---|
| Namespace tidak dapat dibuat | Permission atau capability tidak tersedia | Periksa sudo dan environment |
| Interface tidak muncul | veth belum dibuat atau belum dipindahkan | Periksa `ip link` dan `ip netns` |
| Ping antar-network gagal | IP Forwarding belum aktif | Periksa sysctl |
| HTTP service tidak berjalan | Python HTTP Server gagal dijalankan | Periksa process dan log |
| DNAT tidak bekerja | Rule atau interface salah | Periksa PREROUTING |
| Masquerading tidak bekerja | Source network atau output interface salah | Periksa POSTROUTING |
| Curl timeout | Routing, forwarding, atau firewall bermasalah | Periksa seluruh jalur packet |
| nft tidak tersedia | Package atau tool tidak terpasang | Catat keterbatasan environment |

## 21. Production Relevance

Konsep dalam lab ini dapat diterapkan pada berbagai lingkungan kerja.

### DevOps Engineer

- Memahami traffic forwarding.
- Troubleshooting application connectivity.
- Memahami hubungan port dan application service.

### Cloud Engineer

- Memahami public dan private network.
- Memahami konsep NAT Gateway.
- Memahami routing antar-subnet.

### Site Reliability Engineer (SRE)

- Menganalisis jalur request dan response.
- Troubleshooting network connectivity.
- Memahami konfigurasi Linux Gateway.

## 22. Screenshot Documentation Guide

Ambil screenshot setelah task berhasil diverifikasi.

| No. | Filename | What to Capture |
|---|---|---|
| 1 | 01-environment-inspection.png | OS dan tools |
| 2 | 02-network-inspection.png | Interface dan routing awal |
| 3 | 03-network-namespaces.png | Tiga namespace |
| 4 | 04-virtual-network-interfaces.png | Interface Client, Gateway, Server |
| 5 | 05-ip-address-configuration.png | IP Address setiap namespace |
| 6 | 06-routing-configuration.png | Routing table |
| 7 | 07-ip-forwarding.png | IP Forwarding aktif |
| 8 | 08-private-http-server.png | HTTP service berjalan |
| 9 | 09-dnat-configuration.png | DNAT rule |
| 10 | 10-masquerading-configuration.png | Masquerading rule |
| 11 | 11-http-port-redirection-test.png | Curl berhasil melalui port 8080 |
| 12 | 12-nat-rules-verification.png | NAT table dan counters |
| 13 | 13-lab-cleanup.png | Namespace sudah dihapus |

## 23. Lab Completion Checklist

- [ ] Task 1: Inspect Linux Environment
- [ ] Task 2: Inspect Network Configuration
- [ ] Task 3: Create Network Namespaces
- [ ] Task 4: Create Virtual Network Interfaces
- [ ] Task 5: Configure IP Addresses
- [ ] Task 6: Configure Network Routing
- [ ] Task 7: Enable IP Forwarding
- [ ] Task 8: Deploy HTTP Service
- [ ] Task 9: Configure DNAT Port Redirection
- [ ] Task 10: Configure Masquerading
- [ ] Task 11: Inspect NAT Rules
- [ ] Task 12: Negative Test and Troubleshooting
- [ ] Task 13: Inspect nftables Rules
- [ ] Task 14: Cleanup Lab Environment
- [ ] Screenshot Documentation Completed

---

**Lab Status:** Not Started

**Next Step:** Begin Task 1 — Inspect Linux Environment.

**Important:** Kerjakan satu task terlebih dahulu. Kirim output terminal aktual untuk diperiksa sebelum melanjutkan ke task berikutnya.
