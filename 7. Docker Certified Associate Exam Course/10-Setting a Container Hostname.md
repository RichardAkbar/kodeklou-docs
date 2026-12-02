# Lesson — Setting a Container Hostname

> **Course:** Docker Certified Associate Exam Course  
> **Topic:** Setting a Container Hostname  
> **Level:** Beginner  
> **Focus:** Container Name vs Hostname

---

## 1. Overview

[Documentation]

Ketika menjalankan Docker container, kita dapat memberikan nama menggunakan opsi `--name`.

Namun, nama tersebut tidak otomatis mengubah hostname di dalam container.

Container name dan hostname merupakan dua hal berbeda:

- **Container Name:** Identitas container yang digunakan oleh Docker Engine.
- **Container Hostname:** Nama host yang dikenali oleh operating system di dalam container.

[Transcript]

Beberapa aplikasi menggunakan hostname untuk:

- Membuat application logs.
- Mengidentifikasi instance aplikasi.
- Inter-service communication.
- Membentuk URL aplikasi.

Karena itu, hostname yang mudah dikenali dapat membantu proses debugging dan monitoring.

---

## 2. Container Name vs Hostname

[Documentation]

Perhatikan perbedaan berikut:

| Option | Scope | Affects |
|---|---|---|
| `--name` | Docker Engine | Identitas container pada Docker CLI |
| `--hostname` | Container OS | Hostname yang dikembalikan oleh command `hostname` |

### 2.1 Container Name

Container name digunakan untuk mengidentifikasi container melalui Docker CLI.

Contoh:

```bash
docker container run -it --name webapp ubuntu
```

Penjelasan:

- `docker container run`: Membuat dan menjalankan container.
- `-it`: Mengaktifkan interactive terminal.
- `--name webapp`: Memberikan nama `webapp` kepada container.
- `ubuntu`: Image yang digunakan.

Periksa dari Docker host:

```bash
docker container ls
```

Nama container akan terlihat pada kolom `NAMES`.

### 2.2 Hostname

Hostname merupakan identitas host yang digunakan oleh operating system di dalam container.

Periksa hostname dari dalam container:

```bash
hostname
```

Container name dan hostname tidak harus memiliki nilai yang sama.

---

## 3. Default Hostname Behavior

[Documentation]

Secara default, Docker menggunakan versi pendek dari unique container ID sebagai hostname container.

Contoh:

```bash
docker container run -it --name webapp ubuntu
```

Kemudian, di dalam container jalankan:

```bash
hostname
```

Contoh output:

```text
3484d738
```

Nilai `3484d738` merupakan bagian pendek dari container ID, bukan nama `webapp`.

[Transcript]

Instruktur memperlihatkan bahwa meskipun container dibuat menggunakan:

```bash
--name webapp
```

Hostname default tetap menggunakan short container ID.

Hal ini menunjukkan bahwa `--name` tidak mengubah hostname di dalam container.

---

## 4. Overriding the Hostname

[Documentation]

Jika ingin menggunakan hostname yang lebih mudah dikenali, Docker menyediakan opsi:

```bash
--hostname
```

Alternatif singkatnya:

```bash
-h
```

### 4.1 Set Custom Hostname

Contoh:

```bash
docker container run -it \
  --name webapp \
  --hostname webapp \
  ubuntu
```

Penjelasan:

| Option | Value | Fungsi |
|---|---|---|
| `--name` | `webapp` | Nama container pada Docker Engine |
| `--hostname` | `webapp` | Hostname di dalam container |
| `ubuntu` | Image | Image yang digunakan |

### 4.2 Verify Hostname

Di dalam container:

```bash
hostname
```

Expected output:

```text
webapp
```

Sekarang hostname telah menggunakan nama yang ditentukan.

### 4.3 Using Short Option

Opsi `-h` dapat digunakan sebagai alternatif:

```bash
docker container run -it \
  --name webapp \
  -h webapp \
  ubuntu
```

Hasilnya sama dengan penggunaan `--hostname`.

---

## 5. Container Name and Hostname Comparison

Berikut perbandingan kedua konfigurasi:

### Scenario A — Only Container Name

```bash
docker container run -it --name webapp ubuntu
```

Di dalam container:

```bash
hostname
```

Contoh hasil:

```text
3484d738
```

| Property | Value |
|---|---|
| Container Name | `webapp` |
| Hostname | Short container ID |

### Scenario B — Container Name and Custom Hostname

```bash
docker container run -it \
  --name webapp \
  --hostname webapp \
  ubuntu
```

Di dalam container:

```bash
hostname
```

Hasil:

```text
webapp
```

| Property | Value |
|---|---|
| Container Name | `webapp` |
| Hostname | `webapp` |

---

## 6. Why Does Hostname Matter?

[Documentation + Transcript]

Beberapa aplikasi bergantung pada hostname untuk mengidentifikasi instance aplikasi.

Contohnya:

### 6.1 Application Logging

Aplikasi dapat memasukkan hostname ke dalam log untuk mengetahui instance mana yang menghasilkan suatu aktivitas.

Contoh ilustrasi:

```text
webapp: Application started
webapp: Database connection established
webapp: Request received
```

### 6.2 Application URLs

Beberapa aplikasi menggunakan hostname dalam pembentukan URL atau konfigurasi layanan.

Hostname yang konsisten dapat membantu mengelola identitas instance aplikasi.

### 6.3 Monitoring and Debugging

Hostname yang mudah dikenali dapat membantu engineer memahami sumber log dan aktivitas aplikasi.

> [!NOTE]
> Materi ini membahas pengaturan hostname container. Materi belum membahas konfigurasi DNS, service discovery, atau mekanisme resolusi nama antar-container secara mendalam.

---

## 7. Command Cheat Sheet

| Kebutuhan | Command |
|---|---|
| Run dengan container name | `docker container run -it --name webapp ubuntu` |
| Check hostname | `hostname` |
| Set custom hostname | `docker container run -it --hostname webapp ubuntu` |
| Set container name dan hostname | `docker container run -it --name webapp --hostname webapp ubuntu` |
| Short hostname option | `docker container run -it --name webapp -h webapp ubuntu` |
| List containers | `docker container ls -a` |

---

## 8. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Menganggap `--name` mengubah hostname | Kedua opsi memiliki fungsi berbeda | Gunakan `--hostname` |
| Hostname masih berupa container ID | Tidak menentukan custom hostname | Tambahkan `--hostname` atau `-h` |
| Menggunakan nama container yang sudah digunakan | Container name harus unik pada Docker host | Gunakan nama lain atau periksa container lama |

---

## 9. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

1. Apa perbedaan antara `--name` dan `--hostname`?
2. Apa yang menjadi default hostname Docker container?
3. Jika kita menjalankan `docker container run -it --name webapp ubuntu`, apakah hostname otomatis menjadi `webapp`?
4. Apa fungsi opsi `--hostname`?
5. Apa alternatif singkat dari `--hostname`?

---

## 10. Interview Questions

1. What is the difference between a Docker container name and its hostname?
2. How do you set a custom hostname when creating a Docker container?
3. Why might an application require a predictable hostname inside a container?

---

## 11. Mini Practice

Tuliskan command untuk melakukan skenario berikut:

1. Membuat Ubuntu container dengan nama `backend-app`.
2. Memeriksa hostname default container.
3. Membuat Ubuntu container dengan nama `frontend-app` dan hostname `frontend-server`.
4. Memeriksa hostname dari dalam container.
5. Jelaskan mengapa container name tidak otomatis menjadi hostname.

---

## 12. Summary

Pada lesson ini, kita mempelajari bahwa container name dan hostname memiliki fungsi berbeda.

Poin penting:

- `--name` memberikan identitas container pada Docker Engine.
- `--hostname` mengatur hostname di dalam container.
- Default hostname Docker menggunakan short container ID.
- `--hostname` memiliki alternatif singkat `-h`.
- Hostname yang mudah dikenali dapat membantu logging, monitoring, dan debugging.

**Key takeaway:** Jika ingin mengubah hostname di dalam Docker container, gunakan `--hostname` atau `-h`, bukan hanya `--name`.

---

## 13. References

### Course Material
- KodeKloud — Setting a Container Hostname

### Official Documentation
- [Docker Run Reference](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker Container CLI](https://docs.docker.com/reference/cli/docker/container/)