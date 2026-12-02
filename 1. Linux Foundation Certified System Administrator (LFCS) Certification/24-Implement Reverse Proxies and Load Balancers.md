
# Theory: Implement Reverse Proxies and Load Balancers

> **Course:** Linux Foundation Certified System Administrator (LFCS)  
> **Category:** Linux Networking  
> **Level:** Beginner – Intermediate  
> **Topic:** Implement Reverse Proxies and Load Balancers  
> **Environment:** Linux / Ubuntu / KodeKloud Playground  
> **Tools:** Nginx, Linux, systemctl, curl, SSH  
> **Estimated Duration:** 60–90 minutes  
> **Status:** Not Started

---

## 1. Learning Overview

Pada materi ini, kita akan mempelajari konsep Reverse Proxy dan Load Balancer menggunakan Nginx.

Dalam infrastruktur web modern, client tidak selalu berkomunikasi secara langsung dengan backend web server. Biasanya terdapat komponen perantara yang menerima request dari client, kemudian meneruskannya ke backend server.

Komponen tersebut dapat berfungsi sebagai Reverse Proxy maupun Load Balancer.

Reverse Proxy meneruskan request client menuju backend server. Sementara itu, Load Balancer mendistribusikan request ke beberapa backend server agar beban kerja tidak hanya ditangani oleh satu server.

Kita juga akan mempelajari konfigurasi Nginx, proxy_pass, upstream, proxy_params, dan beberapa metode load balancing.

## 2. Learning Objectives

Setelah menyelesaikan materi ini, diharapkan mampu:

1. Memahami konsep Reverse Proxy.
2. Memahami konsep Load Balancing.
3. Menjelaskan perbedaan Forward Proxy dan Reverse Proxy.
4. Memahami fungsi Nginx sebagai Reverse Proxy.
5. Membuat konfigurasi Reverse Proxy menggunakan Nginx.
6. Memahami fungsi proxy_pass dan location.
7. Memahami fungsi proxy_params dan HTTP headers.
8. Mengaktifkan konfigurasi Nginx menggunakan symbolic link.
9. Melakukan validasi konfigurasi menggunakan nginx -t.
10. Memahami konsep upstream pada Nginx.
11. Mengonfigurasi Load Balancing menggunakan Round Robin.
12. Menggunakan metode least_conn.
13. Memahami server weight, down, dan backup.
14. Melakukan reload Nginx setelah perubahan konfigurasi.

## 3. Understanding Reverse Proxy

### 3.1 What is a Reverse Proxy?

Reverse Proxy adalah server perantara yang menerima request dari client dan meneruskannya ke backend web server.

Client tidak berkomunikasi secara langsung dengan backend server. Semua request terlebih dahulu diterima oleh Reverse Proxy.

Alur komunikasi:

1. User mengirim request melalui browser.
2. Request diterima oleh Reverse Proxy.
3. Reverse Proxy meneruskan request ke backend web server.
4. Backend server memproses request.
5. Backend mengirim response kembali ke Reverse Proxy.
6. Reverse Proxy meneruskan response kepada user.

### 3.2 Reverse Proxy Architecture

```text
             CLIENT / BROWSER
                    |
                    |
               HTTP Request
                    |
                    v
             +--------------+
             | REVERSE PROXY|
             |    NGINX     |
             +--------------+
                    |
                    |
              Proxy Request
                    |
                    v
             +--------------+
             | BACKEND      |
             | WEB SERVER   |
             +--------------+
                    |
                    |
              HTTP Response
                    |
                    v
             +--------------+
             | REVERSE PROXY|
             +--------------+
                    |
                    |
                    v
                CLIENT
```

### 3.3 Benefits of Reverse Proxy

Reverse Proxy memberikan beberapa keuntungan:

**1. Traffic Redirection**

Reverse Proxy dapat mengarahkan traffic ke backend server yang berbeda tanpa harus mengubah alamat tujuan yang digunakan oleh client.

**2. Web Traffic Filtering**

Reverse Proxy dapat digunakan untuk memfilter web traffic sebelum request diteruskan ke backend.

**3. Caching**

Reverse Proxy dapat menyimpan cache halaman atau konten tertentu sehingga response dapat diberikan lebih cepat.

**4. Backend Server Switching**

Jika perusahaan melakukan upgrade server, traffic dapat dialihkan ke server baru dengan mengubah konfigurasi Reverse Proxy.

Hal ini dapat mengurangi kebutuhan untuk mengubah DNS record dan menunggu DNS propagation.

### 3.4 Reverse Proxy and DNS Propagation

Misalnya perusahaan mengganti backend server lama dengan server baru.

Tanpa Reverse Proxy:

- Domain harus diarahkan ke IP address server baru.
- Perubahan DNS membutuhkan waktu untuk tersebar.
- User dapat menerima hasil resolusi DNS yang berbeda selama proses propagation.

Dengan Reverse Proxy:

- Client tetap mengakses alamat Reverse Proxy yang sama.
- Administrator mengubah backend tujuan pada konfigurasi Nginx.
- Traffic dapat diarahkan ke server baru tanpa mengubah alamat yang digunakan client.

## 4. Understanding Load Balancing

### 4.1 What is Load Balancing?

Load Balancing adalah teknik untuk mendistribusikan incoming requests ke beberapa backend server.

Tujuannya adalah mencegah satu server menangani seluruh request sehingga server tersebut mengalami overload.

Load Balancer bekerja dengan memilih backend server berdasarkan metode distribusi yang digunakan.

Contoh:

```text
                  CLIENTS
                     |
                     |
                     v
              +--------------+
              | LOAD BALANCER|
              |    NGINX     |
              +--------------+
                     |
          +----------+----------+
          |          |          |
          v          v          v
       SERVER 1   SERVER 2   SERVER 3
          |          |          |
          v          v          v
       Request    Request    Request
```

### 4.2 Benefits of Load Balancing

- Membagi incoming traffic ke beberapa server.
- Mengurangi risiko overload pada satu backend.
- Meningkatkan pemanfaatan resource server.
- Mendukung pertumbuhan traffic aplikasi.
- Menyediakan opsi backend backup dalam konfigurasi tertentu.

### 4.3 Reverse Proxy vs Load Balancer

| Aspect | Reverse Proxy | Load Balancer |
|---|---|---|
| Main Function | Meneruskan request ke backend | Mendistribusikan request ke beberapa backend |
| Backend | Dapat satu atau beberapa server | Beberapa server |
| Purpose | Menjadi perantara client dan server | Membagi beban kerja |
| Example | Nginx proxy_pass | Nginx upstream |

Load Balancer memiliki fungsi yang mirip dengan Reverse Proxy, tetapi fokus utamanya adalah mendistribusikan traffic ke beberapa backend server.

## 5. Introduction to Nginx

### 5.1 What is Nginx?

Nginx adalah web server yang juga dapat dikonfigurasi sebagai Reverse Proxy dan Load Balancer.

Dalam materi ini, Nginx digunakan untuk:

- Menerima HTTP request dari client.
- Meneruskan request ke backend server.
- Mendistribusikan traffic ke beberapa backend.
- Mengatur metode pemilihan backend server.

Selain Nginx, terdapat alternatif lain seperti:

- HAProxy
- Apache HTTP Server

### 5.2 Install Nginx

Install Nginx pada Ubuntu:

```bash
sudo apt install nginx
```

Periksa status service:

```bash
sudo systemctl status nginx
```

Periksa versi Nginx:

```bash
nginx -v
```

## 6. Configure Reverse Proxy Using Nginx

### 6.1 Create Reverse Proxy Configuration

Nginx pada Ubuntu menggunakan direktori:

```text
/etc/nginx/sites-available
```

Direktori ini digunakan untuk menyimpan konfigurasi website yang tersedia.

Buat konfigurasi baru:

```bash
sudo vim /etc/nginx/sites-available/proxy.conf
```

### 6.2 Basic Reverse Proxy Configuration

Masukkan konfigurasi berikut:

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://1.1.1.1;
    }
}
```

### Configuration Explanation

**server block**

```nginx
server {
    listen 80;
}
```

Digunakan untuk mendefinisikan server block dan menentukan port yang digunakan untuk menerima koneksi.

**location block**

```nginx
location / {
}
```

Menentukan request URL yang akan diproses oleh konfigurasi tersebut.

Pada contoh ini, location `/` digunakan untuk mencocokkan request pada root path dan path di bawahnya.

**proxy_pass**

```nginx
proxy_pass http://1.1.1.1;
```

Digunakan untuk meneruskan request ke backend server yang ditentukan.

Alamat backend dapat berupa:

- IP address.
- Hostname.
- Domain name.

### 6.3 Proxy Specific URL Path

Reverse Proxy tidak harus meneruskan seluruh request.

Misalnya, hanya request yang menuju `/images` yang ingin diteruskan.

```nginx
server {
    listen 80;

    location /images {
        proxy_pass http://1.1.1.1;
    }
}
```

Dengan konfigurasi tersebut, request yang cocok dengan location `/images` akan diteruskan ke backend.

### 6.4 Proxy to Custom Backend Port

Jika backend server tidak menggunakan port default HTTP, tentukan port secara eksplisit.

Contoh backend berjalan pada port 8081:

```nginx
server {
    listen 80;

    location /images {
        proxy_pass http://1.1.1.1:8081;
    }
}
```

## 7. Understanding proxy_params and HTTP Headers

### 7.1 Why proxy_params Is Needed

Ketika backend menerima request dari Reverse Proxy, backend biasanya melihat Reverse Proxy sebagai sumber koneksi.

Akibatnya, backend tidak otomatis mengetahui alamat IP asli client.

Untuk meneruskan informasi request asli, Nginx dapat menggunakan file `proxy_params`.

Tambahkan konfigurasi berikut:

```nginx
server {
    listen 80;

    location /images {
        proxy_pass http://1.1.1.1;

        include proxy_params;
    }
}
```

### 7.2 Inspect proxy_params

Periksa file:

```bash
cat /etc/nginx/proxy_params
```

Contoh isi file:

```nginx
proxy_set_header Host $http_host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

### 7.3 Important HTTP Headers

| Header | Function |
|---|---|
| Host | Meneruskan informasi host dari request client |
| X-Real-IP | Meneruskan IP address client yang terhubung ke proxy |
| X-Forwarded-For | Meneruskan informasi IP client melalui rantai proxy |
| X-Forwarded-Proto | Meneruskan protocol yang digunakan client |

Header tersebut membantu backend mendapatkan informasi tambahan tentang request yang diterimanya.

Catatan: Backend harus dikonfigurasi agar mempercayai forwarded headers hanya dari proxy yang dipercaya. Header tersebut tidak boleh dianggap selalu valid jika request dapat datang langsung dari client yang tidak dipercaya.

## 8. Enable Nginx Reverse Proxy Configuration

### 8.1 Understanding sites-available and sites-enabled

Nginx pada Ubuntu menggunakan dua direktori penting:

| Directory | Function |
|---|---|
| sites-available | Menyimpan konfigurasi website yang tersedia |
| sites-enabled | Menyimpan konfigurasi website yang diaktifkan |

Konfigurasi dari `sites-available` biasanya diaktifkan dengan membuat symbolic link ke `sites-enabled`.

### 8.2 Enable Reverse Proxy

Buat symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/proxy.conf \
/etc/nginx/sites-enabled/proxy.conf
```

### 8.3 Disable Default Website

Dokumentasi memberikan contoh menonaktifkan default website:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

Perintah tersebut menghapus symbolic link default dari sites-enabled, bukan file konfigurasi aslinya di sites-available.

Pastikan target yang dihapus memang symbolic link dan konfigurasi default tidak sedang dibutuhkan oleh layanan lain.

### 8.4 Test Nginx Configuration

Sebelum menerapkan perubahan, lakukan pemeriksaan:

```bash
sudo nginx -t
```

Expected output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Jika konfigurasi memiliki kesalahan, Nginx akan memberikan informasi mengenai file dan bagian yang perlu diperbaiki.

### 8.5 Reload Nginx

Setelah konfigurasi valid:

```bash
sudo systemctl reload nginx.service
```

Reload digunakan untuk menerapkan perubahan konfigurasi tanpa melakukan penghentian service secara penuh.

## 9. Configure Nginx as a Load Balancer

### 9.1 Understanding Upstream

Untuk mengubah konfigurasi Reverse Proxy menjadi Load Balancer, Nginx menggunakan directive `upstream`.

Upstream mendefinisikan kumpulan backend server yang dapat menerima request dari Nginx.

Contoh:

```nginx
upstream mywebservers {
    server 1.2.3.4;
    server 5.6.7.8;
}
```

Pada konfigurasi tersebut, `mywebservers` merupakan nama backend server group.

Nama tersebut dapat ditentukan oleh administrator.

### 9.2 Load Balancer Configuration

Contoh konfigurasi lengkap:

```nginx
upstream mywebservers {
    server 1.2.3.4;
    server 5.6.7.8;
}

server {
    listen 80;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

Penjelasan:

| Directive | Function |
|---|---|
| upstream | Mendefinisikan backend server group |
| server | Menentukan backend server |
| listen | Menentukan port yang digunakan Nginx |
| location | Menentukan request yang diproses |
| proxy_pass | Meneruskan request ke upstream group |

## 10. Load Balancing Methods

### 10.1 Round Robin

Round Robin merupakan metode default Nginx ketika tidak ada metode distribusi lain yang ditentukan.

Request didistribusikan secara bergantian ke backend server yang tersedia.

Contoh:

```nginx
upstream mywebservers {
    server 1.2.3.4;
    server 5.6.7.8;
}
```

Gambaran distribusi:

```text
Request 1 ---> Server 1
Request 2 ---> Server 2
Request 3 ---> Server 1
Request 4 ---> Server 2
Request 5 ---> Server 1
```

Round Robin cocok untuk skenario ketika backend server memiliki kemampuan pemrosesan yang relatif serupa.

### 10.2 Least Connections

Least Connections menggunakan jumlah koneksi aktif untuk memilih backend server.

Nginx akan memilih server yang memiliki jumlah koneksi aktif paling sedikit.

Contoh:

```nginx
upstream mywebservers {
    least_conn;

    server 1.2.3.4;
    server 5.6.7.8;
}

server {
    listen 80;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

Perbandingan:

| Method | Selection |
|---|---|
| Round Robin | Bergantian sesuai urutan server |
| Least Connections | Memilih server dengan koneksi aktif paling sedikit |

Least Connections dapat berguna ketika durasi request atau jumlah koneksi aktif berbeda-beda.

## 11. Understanding Server Weight

Jika backend server memiliki kemampuan pemrosesan yang berbeda, administrator dapat memberikan weight.

Server yang lebih kuat dapat diberikan weight lebih tinggi.

Contoh:

```nginx
upstream mywebservers {
    least_conn;

    server 1.2.3.4 weight=3;
    server 5.6.7.8;
}

server {
    listen 80;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

Penjelasan:

| Server | Weight |
|---|---|
| 1.2.3.4 | 3 |
| 5.6.7.8 | 1 (default) |

Weight menentukan bobot pemilihan backend berdasarkan metode load balancing yang digunakan.

Dalam skenario Round Robin berbobot, server dengan weight 3 secara umum menerima proporsi request lebih besar dibandingkan server dengan weight 1.

Pada konfigurasi `least_conn`, weight ikut memengaruhi pemilihan server; distribusinya tidak boleh disamakan begitu saja dengan pola tiga banding satu pada Round Robin.

## 12. Temporarily Disable Backend Using down

Terkadang administrator perlu melakukan maintenance pada salah satu backend server.

Nginx menyediakan parameter `down` untuk menandai server sebagai tidak tersedia dalam upstream group.

Contoh:

```nginx
upstream mywebservers {
    least_conn;

    server 1.2.3.4 weight=3 down;
    server 5.6.7.8;
}

server {
    listen 80;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

Fungsi:

- Server yang ditandai `down` tidak dipilih untuk menerima traffic normal.
- Administrator dapat melakukan maintenance.
- Setelah server siap kembali, parameter `down` dapat dihapus.

## 13. Configure Backup Server

Nginx juga mendukung backend backup.

Backup server tidak menerima traffic normal selama masih terdapat primary server yang tersedia.

Contoh:

```nginx
upstream mywebservers {
    least_conn;

    server 1.2.3.4;
    server 5.6.7.8;
    server 10.20.30.40 backup;
}

server {
    listen 80;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

Penjelasan:

| Server | Role |
|---|---|
| 1.2.3.4 | Primary |
| 5.6.7.8 | Primary |
| 10.20.30.40 | Backup |

Backup server digunakan ketika tidak ada primary server yang tersedia untuk menerima traffic sesuai mekanisme upstream.

## 14. Configure Backend with Custom Port

Backend server tidak selalu menggunakan port 80.

Jika backend menggunakan port 8081, tentukan port tersebut pada directive server.

Contoh:

```nginx
upstream mywebservers {
    least_conn;

    server 1.2.3.4:8081;
    server 5.6.7.8;
    server 10.20.30.40 backup;
}

server {
    listen 80;

    location / {
        proxy_pass http://mywebservers;
    }
}
```

Dengan konfigurasi tersebut:

- Server 1 menerima koneksi pada port 8081.
- Server 2 menggunakan port default HTTP.
- Server 3 menjadi backup server.

## 15. Enable and Reload Load Balancer Configuration

### 15.1 Remove Previous Reverse Proxy Link

Dokumentasi memberikan contoh menghapus symbolic link konfigurasi Reverse Proxy:

```bash
sudo rm /etc/nginx/sites-enabled/proxy.conf
```

Pastikan konfigurasi yang akan dihapus memang symbolic link yang sesuai dan tidak sedang digunakan oleh konfigurasi lain.

### 15.2 Create Load Balancer Configuration

Buat file baru:

```bash
sudo vim /etc/nginx/sites-available/lb.conf
```

Isi dengan konfigurasi upstream dan server block yang sudah dibuat.

### 15.3 Enable Load Balancer

Buat symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/lb.conf \
/etc/nginx/sites-enabled/lb.conf
```

### 15.4 Test Configuration

```bash
sudo nginx -t
```

### 15.5 Reload Nginx

```bash
sudo systemctl reload nginx.service
```

Setelah langkah tersebut berhasil, Nginx akan menggunakan konfigurasi Load Balancer.

## 16. Important Commands Reference

| Purpose | Command |
|---|---|
| Install Nginx | `sudo apt install nginx` |
| Check Nginx Status | `sudo systemctl status nginx` |
| Check Nginx Version | `nginx -v` |
| Create Reverse Proxy Config | `sudo vim /etc/nginx/sites-available/proxy.conf` |
| Inspect proxy_params | `cat /etc/nginx/proxy_params` |
| Enable Reverse Proxy | `sudo ln -s /etc/nginx/sites-available/proxy.conf /etc/nginx/sites-enabled/proxy.conf` |
| Test Nginx Config | `sudo nginx -t` |
| Reload Nginx | `sudo systemctl reload nginx.service` |
| Create Load Balancer Config | `sudo vim /etc/nginx/sites-available/lb.conf` |
| Enable Load Balancer | `sudo ln -s /etc/nginx/sites-available/lb.conf /etc/nginx/sites-enabled/lb.conf` |

## 17. Troubleshooting

| Problem | Possible Cause |
|---|---|
| Nginx tidak dapat dijalankan | Konfigurasi atau service bermasalah |
| nginx -t gagal | Syntax error pada konfigurasi |
| Reverse Proxy tidak dapat mengakses backend | Backend tidak tersedia atau koneksi gagal |
| Request menghasilkan 502 Bad Gateway | Nginx tidak menerima response yang valid dari upstream |
| Konfigurasi tidak diterapkan | Symbolic link belum dibuat atau Nginx belum reload |
| Backend tertentu tidak menerima traffic | Server ditandai down atau tidak tersedia |
| Client IP tidak terlihat di backend | Forwarded headers belum dikonfigurasi atau tidak diproses backend |

Useful troubleshooting commands:

```bash
sudo nginx -t
```

```bash
sudo systemctl status nginx
```

```bash
sudo journalctl -u nginx -n 50
```

```bash
sudo tail -f /var/log/nginx/error.log
```

```bash
sudo tail -f /var/log/nginx/access.log
```

## 18. Production Relevance

Konsep Reverse Proxy dan Load Balancing sangat penting dalam infrastruktur aplikasi modern.

### DevOps Engineer

- Mengonfigurasi Reverse Proxy untuk aplikasi.
- Mengatur traffic menuju backend service.
- Membantu deployment aplikasi melalui Nginx.
- Mengelola konfigurasi web server.

### Cloud Engineer

- Memahami arsitektur frontend dan backend.
- Memahami distribusi traffic.
- Menghubungkan konsep Nginx Load Balancer dengan cloud load balancing services.

### Site Reliability Engineer (SRE)

- Mengurangi risiko overload pada backend server.
- Melakukan troubleshooting HTTP 502 dan konektivitas backend.
- Memahami distribusi request dan kapasitas server.
- Mendukung availability aplikasi melalui arsitektur multi-server.

### Real-World Use Cases

- Reverse Proxy untuk aplikasi web.
- Load Balancing untuk beberapa application server.
- Backend server maintenance.
- Penggunaan backup backend.
- Distribusi traffic aplikasi dengan Round Robin atau Least Connections.

## 19. Knowledge Check

Sebelum melanjutkan ke Lab, pastikan kamu mampu menjawab pertanyaan berikut:

1. Apa yang dimaksud dengan Reverse Proxy?
2. Apa perbedaan Reverse Proxy dan Load Balancer?
3. Mengapa Reverse Proxy dapat membantu proses perpindahan backend server?
4. Apa fungsi Nginx dalam materi ini?
5. Apa fungsi directive `proxy_pass`?
6. Apa fungsi directive `location`?
7. Mengapa `proxy_params` digunakan?
8. Apa perbedaan `sites-available` dan `sites-enabled`?
9. Apa fungsi perintah `nginx -t`?
10. Apa fungsi directive `upstream`?
11. Apa perbedaan Round Robin dan Least Connections?
12. Apa fungsi parameter `weight`?
13. Apa fungsi parameter `down`?
14. Apa fungsi parameter `backup`?
15. Bagaimana cara menerapkan perubahan konfigurasi Nginx?

## 20. Theory Completion Checklist

- [ ] Memahami konsep Reverse Proxy.
- [ ] Memahami konsep Load Balancing.
- [ ] Memahami manfaat Reverse Proxy.
- [ ] Memahami fungsi Nginx.
- [ ] Memahami konfigurasi server block.
- [ ] Memahami directive location.
- [ ] Memahami directive proxy_pass.
- [ ] Memahami proxy_params dan HTTP headers.
- [ ] Memahami sites-available dan sites-enabled.
- [ ] Memahami symbolic link.
- [ ] Memahami validasi konfigurasi Nginx.
- [ ] Memahami upstream.
- [ ] Memahami Round Robin.
- [ ] Memahami Least Connections.
- [ ] Memahami server weight.
- [ ] Memahami server down.
- [ ] Memahami backup server.
- [ ] Memahami reload Nginx.
- [ ] Menyelesaikan Knowledge Check.

---

**Theory Status:** Not Started

**Next Step:** Setelah menyelesaikan teori, lanjutkan ke Hands-on Lab: Implement Reverse Proxies and Load Balancers.
