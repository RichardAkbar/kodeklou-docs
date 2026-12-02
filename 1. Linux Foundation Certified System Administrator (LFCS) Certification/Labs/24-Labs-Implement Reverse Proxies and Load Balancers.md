
# Lab: Implement Reverse Proxies and Load Balancers

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Networking  
> **Level:** Beginner – Intermediate  
> **Topic:** Implement Reverse Proxies and Load Balancers  
> **Environment:** Linux Terminal / Ubuntu / KodeKloud Playground  
> **Tools:** Nginx, Python3, curl, systemctl, Linux  
> **Estimated Duration:** 90–120 minutes  
> **Status:** Not Started

---

## 1. Lab Overview

Pada lab ini, kita akan mempraktikkan konfigurasi Reverse Proxy dan Load Balancer menggunakan Nginx.

Kita akan membangun simulasi aplikasi web dengan satu Nginx server dan dua backend web server.

Nginx akan menerima HTTP request dari client, kemudian meneruskannya menuju backend server.

Pada tahap berikutnya, konfigurasi Nginx akan dikembangkan menjadi Load Balancer untuk mendistribusikan request ke beberapa backend.

Aktivitas yang akan dilakukan:

1. Memeriksa environment Linux.
2. Memeriksa dan menginstal Nginx.
3. Menyiapkan dua backend web server.
4. Membuat konfigurasi Reverse Proxy.
5. Mengaktifkan konfigurasi Nginx.
6. Melakukan HTTP request melalui Reverse Proxy.
7. Memahami dan menguji HTTP headers.
8. Membuat konfigurasi Load Balancer.
9. Menguji Round Robin.
10. Mengonfigurasi Least Connections.
11. Memahami Weight, Down, dan Backup.
12. Melakukan troubleshooting dan cleanup.

## 2. Scenario

Kamu bekerja sebagai Linux System Administrator pada sebuah perusahaan yang memiliki aplikasi web.

Awalnya aplikasi hanya berjalan pada satu backend server. Seiring meningkatnya jumlah pengguna, perusahaan ingin menambahkan server kedua.

Tim membutuhkan Nginx sebagai Reverse Proxy dan Load Balancer.

Tugas kamu adalah:

- Membuat dua backend web server.
- Mengonfigurasi Nginx sebagai Reverse Proxy.
- Menguji request dan response.
- Mengubah konfigurasi menjadi Load Balancer.
- Menerapkan beberapa metode distribusi traffic.
- Memastikan konfigurasi Nginx valid dan berjalan.

## 3. Lab Architecture

### Initial Architecture — Reverse Proxy

```text
              CLIENT
                 |
                 |
          HTTP Request
          localhost:8080
                 |
                 v
          +--------------+
          |    NGINX     |
          | Reverse Proxy|
          +--------------+
                 |
                 |
          proxy_pass
                 |
                 v
          +--------------+
          |  BACKEND 1   |
          | Port 8081    |
          +--------------+
```

### Final Architecture — Load Balancer

```text
                 CLIENT
                    |
                    |
              localhost:8080
                    |
                    v
             +--------------+
             |    NGINX     |
             | Load Balancer|
             +--------------+
                    |
             Upstream Group
                    |
           +--------+--------+
           |                 |
           v                 v
     +-----------+     +-----------+
     | BACKEND 1 |     | BACKEND 2 |
     | Port 8081 |     | Port 8082 |
     +-----------+     +-----------+
```

## 4. Lab Configuration

| Component | Configuration |
|---|---|
| Nginx | 127.0.0.1:8080 |
| Backend 1 | 127.0.0.1:8081 |
| Backend 2 | 127.0.0.1:8082 |
| Protocol | HTTP |
| Backend Application | Python HTTP Server |
| Load Balancer | Nginx upstream |

### Port Allocation

| Port | Service |
|---|---|
| 8080 | Nginx Reverse Proxy / Load Balancer |
| 8081 | Backend Server 1 |
| 8082 | Backend Server 2 |

**Catatan:** Port tersebut dipilih untuk menghindari konflik dengan website yang mungkin sudah menggunakan port 80.

## 5. Learning Objectives

Setelah menyelesaikan lab, kamu diharapkan mampu:

- Memeriksa dan mengelola Nginx service.
- Membuat backend HTTP server.
- Memahami Reverse Proxy.
- Menggunakan directive `proxy_pass`.
- Memahami directive `location`.
- Menggunakan `proxy_params`.
- Memahami HTTP forwarded headers.
- Mengelola konfigurasi Nginx.
- Mengaktifkan konfigurasi menggunakan symbolic link jika diperlukan.
- Memvalidasi konfigurasi menggunakan `nginx -t`.
- Membuat upstream server group.
- Menguji Round Robin.
- Mengonfigurasi Least Connections.
- Memahami server weight, down, dan backup.
- Melakukan troubleshooting HTTP 502 dan koneksi backend.

## 6. Prerequisites

Pastikan environment menyediakan:

- Ubuntu atau Linux.
- Hak akses sudo.
- Nginx.
- Python3.
- curl.
- systemctl.

Lab ini menggunakan port 8080, 8081, dan 8082 pada loopback interface.

Kita tidak akan mengubah konfigurasi firewall utama, menghapus default website secara sembarangan, atau menghentikan service yang tidak berkaitan dengan lab.

---

## 7. Task 1 — Inspect Linux Environment

### Objective

Memeriksa environment Linux dan memastikan tools yang diperlukan tersedia.

### Steps

Periksa user:

```bash
whoami
```

Periksa hostname:

```bash
hostname
```

Periksa versi OS:

```bash
cat /etc/os-release
```

Periksa hak akses:

```bash
sudo -l
```

Periksa tools:

```bash
command -v nginx
command -v python3
command -v curl
command -v systemctl
```

Periksa versi Python:

```bash
python3 --version
```

Periksa versi curl:

```bash
curl --version
```

### Expected Output

Contoh:

```text
Ubuntu 24.04 LTS

Python 3.x
curl 8.x
```

Versi dan hasil output dapat berbeda tergantung environment.

### Verification

Pastikan:

- Linux berjalan normal.
- Python3 tersedia.
- curl tersedia.
- systemctl tersedia jika environment menggunakan systemd.
- Kamu mempunyai privilege yang diperlukan.

### Checkpoint

Kirimkan output Task 1 untuk diperiksa sebelum melanjutkan.

---

## 8. Task 2 — Inspect Nginx Installation and Service

### Objective

Memeriksa apakah Nginx sudah terinstal dan mengetahui status servicenya.

### Steps

Periksa versi Nginx:

```bash
nginx -v
```

Periksa status service:

```bash
sudo systemctl status nginx
```

Periksa apakah port 80 atau 8080 sedang digunakan:

```bash
sudo ss -lntp
```

Periksa konfigurasi utama:

```bash
ls -la /etc/nginx/
```

### If Nginx Is Not Installed

Jika Nginx belum tersedia dan environment mendukung instalasi package:

```bash
sudo apt update
sudo apt install nginx -y
```

Periksa kembali:

```bash
nginx -v
```

### Verification

Pastikan Nginx tersedia dan konfigurasi utamanya dapat ditemukan.

Jangan langsung mengubah konfigurasi default.

### Expected Output

Contoh:

```text
nginx version: nginx/1.x.x
```

Status service dapat berupa active, inactive, atau not found sebelum instalasi.

---

## 9. Task 3 — Prepare Backend Server Directories

### Objective

Membuat dua direktori aplikasi yang akan digunakan sebagai backend web server.

### Steps

Buat direktori Backend 1:

```bash
sudo mkdir -p /opt/nginx-lab/backend1
```

Buat direktori Backend 2:

```bash
sudo mkdir -p /opt/nginx-lab/backend2
```

Buat halaman HTML untuk Backend 1:

```bash
echo "<h1>Welcome to Backend Server 1</h1>" | sudo tee /opt/nginx-lab/backend1/index.html
```

Buat halaman HTML untuk Backend 2:

```bash
echo "<h1>Welcome to Backend Server 2</h1>" | sudo tee /opt/nginx-lab/backend2/index.html
```

### Verification

Periksa direktori:

```bash
ls -la /opt/nginx-lab/
```

Periksa file Backend 1:

```bash
cat /opt/nginx-lab/backend1/index.html
```

Periksa file Backend 2:

```bash
cat /opt/nginx-lab/backend2/index.html
```

### Expected Output

Backend 1:

```html
<h1>Welcome to Backend Server 1</h1>
```

Backend 2:

```html
<h1>Welcome to Backend Server 2</h1>
```

---

## 10. Task 4 — Start Backend Web Servers

### Objective

Menjalankan dua HTTP server menggunakan Python3.

### Steps

Jalankan Backend 1 pada port 8081:

```bash
sudo python3 -m http.server 8081 \
--bind 127.0.0.1 \
--directory /opt/nginx-lab/backend1 \
>/tmp/nginx-lab-backend1.log 2>&1 &
```

Jalankan Backend 2 pada port 8082:

```bash
sudo python3 -m http.server 8082 \
--bind 127.0.0.1 \
--directory /opt/nginx-lab/backend2 \
>/tmp/nginx-lab-backend2.log 2>&1 &
```

Periksa listening ports:

```bash
sudo ss -lntp
```

### Verification

Test Backend 1:

```bash
curl http://127.0.0.1:8081
```

Test Backend 2:

```bash
curl http://127.0.0.1:8082
```

### Expected Output

Backend 1:

```html
<h1>Welcome to Backend Server 1</h1>
```

Backend 2:

```html
<h1>Welcome to Backend Server 2</h1>
```

### Checkpoint

Pastikan kedua backend dapat diakses secara langsung sebelum mengonfigurasi Nginx.

---

## 11. Task 5 — Configure Nginx Reverse Proxy

### Objective

Mengonfigurasi Nginx agar menerima request pada port 8080 dan meneruskannya ke Backend 1.

### Steps

Buat konfigurasi khusus lab:

```bash
sudo vim /etc/nginx/conf.d/nginx-lab.conf
```

Tambahkan konfigurasi:

```nginx
server {
    listen 127.0.0.1:8080;

    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:8081;
    }
}
```

Simpan file.

### Configuration Explanation

| Directive | Function |
|---|---|
| server | Mendefinisikan server block |
| listen | Menentukan alamat dan port listener |
| server_name | Menentukan nama server |
| location / | Mencocokkan request path |
| proxy_pass | Meneruskan request ke backend |

### Verification

Periksa konfigurasi:

```bash
sudo nginx -t
```

### Expected Output

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Jika valid, reload Nginx:

```bash
sudo systemctl reload nginx
```

### Test Reverse Proxy

```bash
curl http://127.0.0.1:8080
```

### Expected Output

```html
<h1>Welcome to Backend Server 1</h1>
```

### Checkpoint

Pastikan request menuju port 8080 menghasilkan response dari Backend 1.

---

## 12. Task 6 — Understand and Configure proxy_params

### Objective

Memahami bagaimana Nginx meneruskan informasi client kepada backend server.

### Steps

Periksa file proxy_params:

```bash
cat /etc/nginx/proxy_params
```

Jika file tersedia, perhatikan konfigurasi header yang ada.

Tambahkan konfigurasi berikut pada location block lab:

```nginx
server {
    listen 127.0.0.1:8080;

    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:8081;

        include /etc/nginx/proxy_params;
    }
}
```

### Important Headers

| Header | Purpose |
|---|---|
| Host | Meneruskan informasi hostname |
| X-Real-IP | Meneruskan IP client |
| X-Forwarded-For | Meneruskan rantai alamat IP |
| X-Forwarded-Proto | Meneruskan protocol client |

### Verification

Test konfigurasi:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

Test request:

```bash
curl -I http://127.0.0.1:8080
```

### Expected Output

Contoh:

```text
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html
```

### Important Note

Header forwarded harus diproses dengan benar oleh backend. Jangan mempercayai header dari sumber yang tidak dipercaya begitu saja.

---

## 13. Task 7 — Inspect Nginx Configuration Management

### Objective

Memahami struktur konfigurasi Nginx dan hubungan sites-available serta sites-enabled.

### Steps

Periksa direktori:

```bash
ls -la /etc/nginx/sites-available/
```

Periksa direktori:

```bash
ls -la /etc/nginx/sites-enabled/
```

Periksa konfigurasi lab:

```bash
ls -la /etc/nginx/conf.d/
```

Periksa symbolic link:

```bash
find /etc/nginx/sites-enabled/ -maxdepth 1 -type l -ls
```

### Understanding

| Directory | Function |
|---|---|
| sites-available | Menyimpan konfigurasi website |
| sites-enabled | Menyimpan link konfigurasi yang diaktifkan |
| conf.d | Menyimpan konfigurasi tambahan yang di-include oleh Nginx |

Pada lab ini, kita menggunakan `conf.d` agar tidak perlu mengubah default website yang mungkin sudah digunakan.

### Optional Practice

Jika ingin memahami metode symbolic link, buat file konfigurasi terpisah pada `sites-available`, kemudian aktifkan melalui `sites-enabled`.

Jangan menghapus default configuration jika belum memastikan dampaknya.

---

## 14. Task 8 — Convert Reverse Proxy into Load Balancer

### Objective

Mengubah konfigurasi Nginx agar request dapat diteruskan ke dua backend server.

### Steps

Edit konfigurasi:

```bash
sudo vim /etc/nginx/conf.d/nginx-lab.conf
```

Ganti isinya menjadi:

```nginx
upstream mywebservers {
    server 127.0.0.1:8081;
    server 127.0.0.1:8082;
}

server {
    listen 127.0.0.1:8080;

    server_name localhost;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

### Configuration Explanation

| Directive | Function |
|---|---|
| upstream | Membuat backend server group |
| mywebservers | Nama backend group |
| server | Mendefinisikan backend |
| proxy_pass | Meneruskan request ke upstream |

### Verification

```bash
sudo nginx -t
```

Jika valid:

```bash
sudo systemctl reload nginx
```

### Test Load Balancer

Kirim beberapa request:

```bash
for i in $(seq 1 6); do
    curl -s http://127.0.0.1:8080
    echo
done
```

### Expected Output

Request akan didistribusikan ke kedua backend.

Contoh:

```text
Welcome to Backend Server 1
Welcome to Backend Server 2
Welcome to Backend Server 1
Welcome to Backend Server 2
```

Urutan dapat berbeda tergantung konfigurasi dan kondisi koneksi.

---

## 15. Task 9 — Understand Round Robin

### Objective

Memahami metode default load balancing Nginx.

### Steps

Pastikan upstream menggunakan konfigurasi berikut:

```nginx
upstream mywebservers {
    server 127.0.0.1:8081;
    server 127.0.0.1:8082;
}
```

Tidak ada directive load balancing tambahan.

Kirim request berulang:

```bash
for i in $(seq 1 10); do
    curl -s http://127.0.0.1:8080
    echo
done
```

### Expected Result

Nginx menggunakan Round Robin sebagai metode default.

Request didistribusikan secara bergantian ke backend server yang tersedia.

### Verification

Perhatikan response dari kedua backend.

Catatan: Jika menggunakan HTTP keep-alive atau kondisi koneksi tertentu, jumlah request dan pola yang terlihat tidak selalu menjadi bukti sempurna pembagian koneksi secara merata.

---

## 16. Task 10 — Configure Least Connections

### Objective

Mengubah metode load balancing menjadi Least Connections.

### Steps

Edit konfigurasi:

```bash
sudo vim /etc/nginx/conf.d/nginx-lab.conf
```

Ubah upstream menjadi:

```nginx
upstream mywebservers {
    least_conn;

    server 127.0.0.1:8081;
    server 127.0.0.1:8082;
}

server {
    listen 127.0.0.1:8080;

    server_name localhost;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

### Explanation

Directive:

```nginx
least_conn;
```

Memerintahkan Nginx memilih backend dengan jumlah active connections paling sedikit.

### Verification

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

Test:

```bash
for i in $(seq 1 10); do
    curl -s http://127.0.0.1:8080
    echo
done
```

### Important Note

Karena backend lab menggunakan response sederhana dan sangat cepat, perbedaan Least Connections mungkin tidak terlihat jelas melalui request berurutan.

Metode ini lebih mudah diamati ketika terdapat beberapa koneksi aktif dengan durasi yang berbeda.

---

## 17. Task 11 — Configure Server Weight

### Objective

Memahami bagaimana weight memengaruhi pemilihan backend.

### Steps

Edit konfigurasi upstream:

```nginx
upstream mywebservers {
    server 127.0.0.1:8081 weight=3;
    server 127.0.0.1:8082;
}
```

Konfigurasi lengkap:

```nginx
upstream mywebservers {
    server 127.0.0.1:8081 weight=3;
    server 127.0.0.1:8082;
}

server {
    listen 127.0.0.1:8080;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

### Explanation

| Backend | Weight |
|---|---|
| Backend 1 | 3 |
| Backend 2 | 1 |

Backend 1 memiliki bobot lebih tinggi.

### Verification

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Kirim beberapa request:

```bash
for i in $(seq 1 12); do
    curl -s http://127.0.0.1:8080
    echo
done
```

### Expected Result

Pada Round Robin berbobot, Backend 1 secara umum akan menerima proporsi request lebih besar daripada Backend 2.

Catatan: Jika `least_conn` digunakan bersamaan dengan weight, perilaku pemilihannya berbeda dari pola Round Robin berbobot.

---

## 18. Task 12 — Configure Backend Down

### Objective

Memahami cara menandai backend server sebagai tidak tersedia untuk pemilihan traffic normal.

### Steps

Edit konfigurasi:

```nginx
upstream mywebservers {
    server 127.0.0.1:8081 down;
    server 127.0.0.1:8082;
}

server {
    listen 127.0.0.1:8080;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

### Explanation

Parameter:

```nginx
down;
```

Menandai backend server sebagai tidak tersedia dalam upstream group.

### Verification

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Test:

```bash
curl http://127.0.0.1:8080
```

### Expected Output

```text
Welcome to Backend Server 2
```

Request normal hanya diarahkan ke Backend 2.

### Production Relevance

Konfigurasi ini dapat digunakan ketika backend sedang menjalani maintenance.

---

## 19. Task 13 — Configure Backup Backend

### Objective

Memahami penggunaan backup server dalam upstream group.

### Steps

Edit konfigurasi:

```nginx
upstream mywebservers {
    server 127.0.0.1:8081;
    server 127.0.0.1:8082;
    server 127.0.0.1:8083 backup;
}

server {
    listen 127.0.0.1:8080;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

### Important

Konfigurasi di atas merupakan contoh konsep backup, tetapi Backend 3 belum dibuat.

Jika ingin menguji konfigurasi backup, siapkan backend ketiga pada port 8083 terlebih dahulu dan pastikan tidak ada service lain yang menggunakan port tersebut.

Buat direktori:

```bash
sudo mkdir -p /opt/nginx-lab/backend3
```

Buat halaman:

```bash
echo "<h1>Welcome to Backup Backend</h1>" | sudo tee /opt/nginx-lab/backend3/index.html
```

Jalankan backend:

```bash
sudo python3 -m http.server 8083 \
--bind 127.0.0.1 \
--directory /opt/nginx-lab/backend3 \
>/tmp/nginx-lab-backend3.log 2>&1 &
```

### Verification

```bash
curl http://127.0.0.1:8083
```

Jika backend ketiga berhasil diakses, validasi konfigurasi Nginx:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

### Expected Result

Backend 3 menjadi backup server.

Dalam kondisi normal, backend backup tidak menerima traffic selama primary backend tersedia.

Catatan: Parameter backup bukan health check aktif. Pengujian failover harus dilakukan dengan memahami bagaimana Nginx menangani kegagalan koneksi ke primary upstream.

---

## 20. Task 14 — Configure Custom Backend Port

### Objective

Memahami bagaimana Nginx meneruskan request ke backend dengan port khusus.

### Steps

Perhatikan konfigurasi:

```nginx
upstream mywebservers {
    server 127.0.0.1:8081;
    server 127.0.0.1:8082;
    server 127.0.0.1:8083 backup;
}
```

Port backend ditentukan langsung pada directive server.

Contoh:

```nginx
server 127.0.0.1:8081;
```

Artinya Nginx meneruskan request menuju port 8081.

### Verification

Periksa backend ports:

```bash
sudo ss -lntp
```

Periksa konfigurasi Nginx:

```bash
sudo nginx -t
```

Test endpoint:

```bash
curl http://127.0.0.1:8080
```

---

## 21. Task 15 — Negative Test and Troubleshooting

### Objective

Memahami beberapa masalah yang mungkin terjadi pada Reverse Proxy dan Load Balancer.

### Test 1 — Backend Unavailable

Hentikan sementara proses Backend 1.

Identifikasi PID:

```bash
sudo ss -lntp | grep ':8081'
```

Hentikan hanya proses Python yang menjalankan backend lab pada port 8081.

Jika PID sudah diketahui:

```bash
sudo kill <PID>
```

Ganti `<PID>` dengan PID aktual yang kamu identifikasi.

Test request:

```bash
curl -i http://127.0.0.1:8080
```

### Expected Result

Jika Nginx mencoba mengirim request ke backend yang tidak tersedia, kamu mungkin melihat HTTP 502 atau error upstream lainnya.

Hasil bergantung pada konfigurasi dan backend yang masih tersedia.

### Test 2 — Inspect Nginx Error Log

```bash
sudo tail -n 30 /var/log/nginx/error.log
```

### Test 3 — Inspect Access Log

```bash
sudo tail -n 20 /var/log/nginx/access.log
```

### Test 4 — Restore Backend 1

Jalankan kembali:

```bash
sudo python3 -m http.server 8081 \
--bind 127.0.0.1 \
--directory /opt/nginx-lab/backend1 \
>/tmp/nginx-lab-backend1.log 2>&1 &
```

Test:

```bash
curl http://127.0.0.1:8081
```

### Troubleshooting Checklist

- [ ] Nginx service aktif.
- [ ] Konfigurasi Nginx valid.
- [ ] Port 8080 listening.
- [ ] Backend 1 listening pada port 8081.
- [ ] Backend 2 listening pada port 8082.
- [ ] Upstream group benar.
- [ ] proxy_pass benar.
- [ ] Backend dapat diakses.
- [ ] Error log tidak menunjukkan masalah yang belum ditangani.

---

## 22. Task 16 — Final Nginx Configuration Audit

### Objective

Melakukan pemeriksaan akhir terhadap konfigurasi Nginx dan backend.

### Commands

Periksa konfigurasi:

```bash
sudo nginx -t
```

Periksa service:

```bash
sudo systemctl status nginx
```

Periksa listening ports:

```bash
sudo ss -lntp
```

Periksa seluruh konfigurasi yang dimuat:

```bash
sudo nginx -T
```

Periksa backend:

```bash
curl -I http://127.0.0.1:8081
curl -I http://127.0.0.1:8082
```

Periksa Load Balancer:

```bash
curl -I http://127.0.0.1:8080
```

### Expected Result

- Nginx configuration test successful.
- Nginx service berjalan.
- Port 8080 listening.
- Backend dapat diakses.
- Load Balancer mengembalikan HTTP response.

---

## 23. Task 17 — Cleanup Lab Environment

### Objective

Membersihkan konfigurasi dan proses yang dibuat khusus untuk lab.

### Steps

Hentikan backend berdasarkan PID yang sudah diidentifikasi:

```bash
sudo ss -lntp | grep -E ':8081|:8082|:8083'
```

Gunakan PID aktual untuk menghentikan hanya proses Python milik lab.

Jangan menghentikan seluruh proses Python pada sistem.

Hapus konfigurasi lab:

```bash
sudo rm -f /etc/nginx/conf.d/nginx-lab.conf
```

Periksa konfigurasi Nginx:

```bash
sudo nginx -t
```

Jika valid, reload Nginx:

```bash
sudo systemctl reload nginx
```

Hapus direktori lab jika sudah tidak diperlukan:

```bash
sudo rm -rf /opt/nginx-lab
```

Hapus log lab:

```bash
sudo rm -f /tmp/nginx-lab-backend1.log
sudo rm -f /tmp/nginx-lab-backend2.log
sudo rm -f /tmp/nginx-lab-backend3.log
```

### Verification

```bash
sudo ss -lntp
```

Pastikan port yang digunakan lab sudah tidak listening.

Pastikan konfigurasi Nginx utama tetap valid:

```bash
sudo nginx -t
```

Jangan menghentikan Nginx service jika masih digunakan oleh konfigurasi lain.

---

## 24. Troubleshooting Reference

| Problem | Possible Cause | Solution |
|---|---|---|
| Nginx tidak terinstal | Package belum tersedia | Install Nginx |
| Nginx gagal reload | Syntax error | Jalankan nginx -t |
| HTTP 502 Bad Gateway | Backend tidak tersedia | Periksa backend service |
| Connection refused | Port tidak listening | Periksa ss -lntp |
| Backend tidak menerima request | proxy_pass salah | Periksa upstream |
| Konfigurasi tidak diterapkan | File belum di-include atau reload belum dilakukan | Periksa nginx -T |
| Client IP tidak terlihat | Forwarded headers tidak tersedia | Periksa proxy_params |
| Backup tidak digunakan | Primary masih tersedia | Periksa status upstream |
| Weight tidak terlihat pengaruhnya | Metode distribusi atau pengujian kurang sesuai | Periksa konfigurasi upstream |

## 25. Production Relevance

### DevOps Engineer

- Mengonfigurasi Reverse Proxy.
- Mengelola web server.
- Mengatur routing request menuju backend.
- Mendukung deployment aplikasi.

### Cloud Engineer

- Memahami arsitektur frontend dan backend.
- Memahami traffic distribution.
- Menghubungkan konsep Nginx dengan cloud load balancing.

### Site Reliability Engineer (SRE)

- Troubleshooting HTTP 502.
- Menganalisis backend availability.
- Memahami traffic distribution.
- Mengelola kapasitas backend server.

## 26. Screenshot Documentation Guide

Ambil screenshot setelah setiap task berhasil diverifikasi.

| No. | Filename | What to Capture |
|---|---|---|
| 1 | 01-environment-inspection.png | OS dan tools |
| 2 | 02-nginx-installation.png | Versi dan status Nginx |
| 3 | 03-backend-directories.png | Struktur backend |
| 4 | 04-backend-services.png | Backend 1 dan Backend 2 listening |
| 5 | 05-reverse-proxy-config.png | Isi konfigurasi proxy |
| 6 | 06-nginx-config-test.png | Hasil nginx -t |
| 7 | 07-reverse-proxy-test.png | Curl port 8080 |
| 8 | 08-proxy-headers.png | Konfigurasi proxy_params |
| 9 | 09-upstream-config.png | Konfigurasi Load Balancer |
| 10 | 10-round-robin-test.png | Response dari kedua backend |
| 11 | 11-least-connections.png | Konfigurasi least_conn |
| 12 | 12-weight-config.png | Konfigurasi weight |
| 13 | 13-backup-config.png | Konfigurasi backup |
| 14 | 14-troubleshooting.png | Error log dan hasil recovery |
| 15 | 15-final-audit.png | Nginx final verification |
| 16 | 16-lab-cleanup.png | Bukti cleanup |

## 27. Lab Completion Checklist

- [ ] Task 1: Inspect Linux Environment
- [ ] Task 2: Inspect Nginx Installation and Service
- [ ] Task 3: Prepare Backend Server Directories
- [ ] Task 4: Start Backend Web Servers
- [ ] Task 5: Configure Nginx Reverse Proxy
- [ ] Task 6: Understand and Configure proxy_params
- [ ] Task 7: Inspect Nginx Configuration Management
- [ ] Task 8: Convert Reverse Proxy into Load Balancer
- [ ] Task 9: Understand Round Robin
- [ ] Task 10: Configure Least Connections
- [ ] Task 11: Configure Server Weight
- [ ] Task 12: Configure Backend Down
- [ ] Task 13: Configure Backup Backend
- [ ] Task 14: Configure Custom Backend Port
- [ ] Task 15: Negative Test and Troubleshooting
- [ ] Task 16: Final Nginx Configuration Audit
- [ ] Task 17: Cleanup Lab Environment
- [ ] Screenshot Documentation Completed

---

**Lab Status:** Not Started

**Next Step:** Begin Task 1 — Inspect Linux Environment.

**Important:** Kerjakan satu task terlebih dahulu. Kirim output terminal aktual untuk diperiksa sebelum melanjutkan ke task berikutnya.
