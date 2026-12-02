
# Basic Container Operations

> **Course:** Docker Certified Associate Exam Course
> **Category:** Docker & Containerization
> **Level:** Beginner
> **Topic:** Basic Container Operations
> **Learning Source:** KodeKloud Documentation & Video Transcript
> **Estimated Study Time:** 60–90 minutes
> **Status:** Learning

---

## 1. Overview

Pada lesson ini, kita akan mempelajari dasar-dasar penggunaan Docker CLI untuk membuat, menjalankan, mengelola, dan memeriksa Docker Containers.

Docker CLI merupakan command-line utility yang digunakan untuk mengelola Docker Objects, seperti Images, Containers, Networks, dan Volumes.

Fokus utama lesson ini adalah Container Operations, meliputi:

- Docker command syntax.
- Grouped dan Legacy command syntax.
- Membuat container menggunakan `docker container create`.
- Melihat daftar container.
- Menjalankan container yang sudah dibuat.
- Membuat dan menjalankan container sekaligus.
- Memahami ephemeral containers.
- Menjalankan container dalam interactive mode.
- Memberikan nama container.
- Menjalankan container dalam detached mode.
- Menghubungkan kembali terminal ke container menggunakan attach.

## 2. Docker CLI Command Syntax

[Dokumentasi] Docker CLI menggunakan pola perintah berikut:

```bash
docker [object] [command] [options] [arguments]
```

Penjelasan:

| Bagian | Fungsi |
|---|---|
| `docker` | Docker command-line utility |
| `object` | Resource Docker yang ingin dikelola |
| `command` | Operasi yang ingin dilakukan |
| `options` | Pengaturan tambahan |
| `arguments` | Nilai atau target operasi |

Contoh:

```bash
docker image ls
docker container run -it ubuntu
docker image build .
docker container attach <container>
docker container kill <container>
```

### 2.1 Grouped Command Syntax

[Dokumentasi] Docker mendukung dua gaya penulisan command:

1. Grouped Syntax (new).
2. Legacy Syntax (old).

Grouped Syntax mengelompokkan command berdasarkan Docker Object yang dikelola.

Contoh:

```bash
docker container run -it ubuntu
docker image ls
docker container attach webapp
docker container kill webapp
```

### 2.2 Legacy Command Syntax

Legacy Syntax merupakan format command lama yang masih dapat digunakan.

Contoh:

```bash
docker run -it ubuntu
docker images
docker attach webapp
docker stop webapp
```

### 2.3 Perbandingan Syntax

| Operation | Grouped Syntax | Legacy Syntax |
|---|---|---|
| Run container | `docker container run` | `docker run` |
| List images | `docker image ls` | `docker images` |
| Attach container | `docker container attach` | `docker attach` |
| Stop container | `docker container stop` | `docker stop` |
| Kill container | `docker container kill` | `docker kill` |
| Build image | `docker image build` | `docker build` |

**Poin penting:** Dalam course ini, KodeKloud menggunakan Grouped Syntax sebagai format utama.

## 3. Creating a Container

[Dokumentasi] Untuk membuat container tanpa langsung menjalankannya, gunakan:

```bash
docker container create httpd
```

Command tersebut akan membuat instance container berdasarkan image `httpd`.

Jika image belum tersedia secara lokal, Docker akan mencoba mengambilnya dari Docker Hub.

Setelah proses pembuatan selesai, Docker menghasilkan Container ID yang unik.

### 3.1 Container ID

Setiap container memiliki ID unik sepanjang 64 karakter.

Contoh:

```text
36a391532e10d45f772f2c9430c2cc38dad4b441aa7a1c444d59f6fa3d78c6b6
```

Docker juga menampilkan bentuk pendek dari Container ID, biasanya 12 karakter pertama.

Contoh:

```text
36a391532e10
```

Bentuk pendek dapat digunakan dalam command selama tidak ambigu.

### 3.2 Docker Storage Location

[Dokumentasi] Pada Linux, Docker secara default menyimpan image dan metadata container di:

```bash
/var/lib/docker/
```

Periksa direktori tersebut:

```bash
ls /var/lib/docker/
```

Contoh direktori:

```text
builder
buildkit
containers
image
network
overlay2
plugins
runtimes
swarm
tmp
trust
volumes
```

Setiap container memiliki direktori berdasarkan Container ID di dalam:

```bash
/var/lib/docker/containers/
```

**Penting:** Jangan mengubah atau menghapus file internal Docker secara manual. Gunakan Docker CLI untuk mengelola resource.

## 4. Listing Containers

[Dokumentasi] Docker menyediakan command `docker container ls` untuk melihat daftar container.

### 4.1 Menampilkan Running Containers

```bash
docker container ls
```

Command ini hanya menampilkan container yang sedang berjalan.

### 4.2 Menampilkan Semua Containers

```bash
docker container ls -a
```

Option `-a` digunakan untuk menampilkan seluruh container, termasuk:

- Running.
- Stopped.
- Created.
- Exited.

### 4.3 Useful Listing Options

| Command | Fungsi |
|---|---|
| `docker container ls` | Menampilkan running containers |
| `docker container ls -a` | Menampilkan seluruh containers |
| `docker container ls -l` | Menampilkan container terakhir dibuat |
| `docker container ls -q` | Menampilkan ID running containers |
| `docker container ls -aq` | Menampilkan ID seluruh containers |

Contoh:

```bash
docker container ls -a
```

Sample output:

```text
CONTAINER ID   IMAGE   COMMAND              CREATED         STATUS    NAMES
36a391532e10   httpd   "httpd-foreground"   2 minutes ago   Created   charming_wiles
```

### 4.4 Understanding Container Information

| Column | Description |
|---|---|
| CONTAINER ID | ID unik container |
| IMAGE | Image yang digunakan |
| COMMAND | Perintah utama container |
| CREATED | Waktu container dibuat |
| STATUS | Kondisi container |
| NAMES | Nama container |

### 4.5 Random Container Name

[Dokumentasi] Jika kita tidak memberikan nama ketika membuat container, Docker akan memberikan nama random yang mudah dibaca.

Contoh:

```text
charming_wiles
quizzical_austin
intelligent_almeida
```

Nama tersebut dibuat secara otomatis oleh Docker.

## 5. Starting a Container

[Dokumentasi] Setelah container dibuat menggunakan `docker container create`, container belum berjalan.

Untuk menjalankannya, gunakan:

```bash
docker container start <container>
```

Contoh:

```bash
docker container start 36a391532e10
```

Kita juga dapat menggunakan nama container:

```bash
docker container start charming_wiles
```

Periksa container yang berjalan:

```bash
docker container ls
```

### 5.1 Create vs Start

| Command | Fungsi |
|---|---|
| `docker container create` | Membuat container tanpa menjalankannya |
| `docker container start` | Menjalankan container yang sudah dibuat |

Workflow:

```text
Docker Image
     |
     v
docker container create
     |
     v
Container Created
     |
     v
docker container start
     |
     v
Container Running
```

## 6. Create and Start in One Step

[Dokumentasi] Docker menyediakan `docker container run` untuk menggabungkan operasi create dan start.

Contoh:

```bash
docker container run httpd
```

Command tersebut akan:

1. Memeriksa image secara lokal.
2. Mengunduh image jika belum tersedia.
3. Membuat container.
4. Menjalankan container.

### 6.1 Perbedaan Create dan Run

| Command | Create | Start |
|---|---|---|
| `docker container create` | Ya | Tidak |
| `docker container start` | Tidak | Ya |
| `docker container run` | Ya | Ya |

**Poin penting:** `docker container run` merupakan cara praktis untuk membuat sekaligus menjalankan container.

## 7. Ephemeral Containers

[Dokumentasi] Beberapa image, seperti Ubuntu, tidak memiliki proses aplikasi yang terus berjalan secara default.

Contoh:

```bash
docker container run ubuntu
```

Kemudian:

```bash
docker container ls
```

Container mungkin tidak muncul karena proses utamanya sudah selesai.

Untuk melihat seluruh container:

```bash
docker container ls -a
```

Contoh output:

```text
CONTAINER ID   IMAGE    COMMAND       STATUS
d969ecdb44ea   ubuntu   "/bin/bash"   Exited (0)
```

### 7.1 Mengapa Container Ubuntu Langsung Berhenti?

[Transcript] Container bukan Virtual Machine yang harus menjalankan seluruh sistem operasi secara terus-menerus.

Container dirancang untuk menjalankan proses atau aplikasi tertentu.

Contohnya:

- Web Server.
- Application Server.
- Database.
- Background Processing.
- Computation Tasks.

Container akan tetap berjalan selama proses utama di dalamnya masih berjalan.

Ketika proses utama selesai atau berhenti, container juga akan berhenti.

Pada Ubuntu Image, shell merupakan default process. Jika shell tidak memiliki terminal interaktif untuk digunakan, proses tersebut dapat langsung berakhir.

### 7.2 Container Lifecycle

```text
Create Container
      |
      v
Start Main Process
      |
      v
Process Running
      |
      v
Process Exits
      |
      v
Container Exited
```

**Poin penting:** Container hidup selama proses utamanya berjalan. Container tidak otomatis berjalan terus-menerus hanya karena image yang digunakan adalah Ubuntu.

## 8. Interactive Shells

[Dokumentasi] Untuk menjalankan container Ubuntu dalam interactive mode, gunakan option `-i` dan `-t`.

Contoh:

```bash
docker container run -it ubuntu
```

### 8.1 Fungsi Option -i

`-i` merupakan singkatan dari interactive.

Fungsinya adalah menjaga STDIN tetap terbuka sehingga user dapat memberikan input ke container.

### 8.2 Fungsi Option -t

`-t` digunakan untuk mengalokasikan pseudo-TTY.

Dengan demikian, shell di dalam container dapat berinteraksi dengan terminal.

### 8.3 Menggabungkan -i dan -t

```bash
docker container run -it ubuntu
```

Setelah berhasil dijalankan, kita akan masuk ke dalam shell container.

Contoh:

```text
root@6caba272c8f5:/#
```

Jalankan:

```bash
hostname
```

Contoh output:

```text
6caba272c8f5
```

Kita sekarang sedang menjalankan command di dalam container, bukan di host Linux.

### 8.4 Memeriksa Container dari Host

Buka terminal atau session lain pada host, kemudian jalankan:

```bash
docker container ls
```

Container seharusnya terlihat dalam kondisi running.

Contoh:

```text
CONTAINER ID   IMAGE    COMMAND      STATUS
6caba272c8f5   ubuntu   "/bin/bash"  Up About a minute
```

### 8.5 Posisi Options dalam Docker Command

[Transcript] Option Docker harus ditulis sebelum nama image.

Benar:

```bash
docker container run -it ubuntu
```

Salah:

```bash
docker container run ubuntu -it
```

Apa alasannya?

Semua argumen setelah nama image akan diteruskan sebagai command untuk dijalankan di dalam container.

Karena itu, option Docker seperti `-i` dan `-t` harus diletakkan sebelum nama image.

## 9. Exiting Containers

[Dokumentasi] Untuk keluar dari interactive shell, gunakan:

```bash
exit
```

Contoh:

```text
root@6caba272c8f5:/# exit
exit
```

Ketika menjalankan `exit`, shell yang menjadi proses utama container akan berhenti.

Akibatnya, container juga akan berhenti.

Periksa:

```bash
docker container ls -a
```

Container akan terlihat dengan status `Exited`.

**Penting:** Keluar menggunakan `exit` menghentikan container jika shell tersebut merupakan proses utama container.

## 10. Naming Containers

[Dokumentasi] Docker dapat memberikan nama otomatis kepada container.

Namun, kita dapat menentukan nama sendiri ketika membuat container.

Gunakan option:

```bash
--name
```

Contoh:

```bash
docker container run -itd --name webapp ubuntu
```

Penjelasan:

| Option | Fungsi |
|---|---|
| `-i` | Menjaga STDIN tetap terbuka |
| `-t` | Mengalokasikan pseudo-TTY |
| `-d` | Menjalankan container di background |
| `--name` | Memberikan nama container |

Periksa:

```bash
docker container ls -l
```

Contoh output:

```text
CONTAINER ID   IMAGE    COMMAND      STATUS          NAMES
59aa5eacd88c   ubuntu   "/bin/bash"  Up 19 seconds   webapp
```

### 10.1 Rename Existing Container

Kita juga dapat mengubah nama container yang sudah dibuat.

Syntax:

```bash
docker container rename <old-name> <new-name>
```

Contoh:

```bash
docker container rename webapp webapp2
```

Periksa:

```bash
docker container ls -a
```

**Poin penting:** Setiap nama container harus unik pada Docker host yang sama.

## 11. Detached Mode

[Dokumentasi] Secara default, container yang dijalankan tanpa detached mode berjalan dalam attached mode.

Artinya, terminal terhubung dengan proses container.

Untuk menjalankan container di background, gunakan option:

```bash
-d
```

Contoh:

```bash
docker container run -d httpd
```

Docker akan menjalankan container di background dan mengembalikan Container ID.

Contoh output:

```text
11cbd7fe7e65a9da453e159ed0fe163592dcc8a7845abc91b8305c78f50ac70
```

Periksa:

```bash
docker container ls
```

### 11.1 Attached vs Detached Mode

| Mode | Option | Perilaku |
|---|---|---|
| Attached | Default | Terminal terhubung dengan proses container |
| Detached | `-d` | Container berjalan di background |

Detached mode berguna ketika kita ingin menjalankan aplikasi tanpa mempertahankan terminal tetap terhubung ke prosesnya.

Contoh penggunaan:

- Web Server.
- Application Server.
- Background Services.

### 11.2 Reattach to a Running Container

[Dokumentasi] Jika ingin kembali terhubung ke container yang berjalan dalam detached mode, gunakan:

```bash
docker container attach <container>
```

Contoh:

```bash
docker container attach 11cbd7fe7e65
```

Kita juga dapat menggunakan nama container jika sudah ditentukan.

### 11.3 Short Container ID

Docker mengizinkan penggunaan sebagian awal Container ID selama prefix tersebut cukup unik dan tidak ambigu.

Contoh:

```bash
docker container attach 11cb
```

Jika prefix tersebut hanya cocok dengan satu container, Docker dapat mengidentifikasi container yang dimaksud.

## 12. Docker Container Operations Workflow

Berikut gambaran hubungan command yang dipelajari pada lesson ini.

```text
             Docker Image
                  |
                  v
        docker container create
                  |
                  v
           Created Container
                  |
                  v
        docker container start
                  |
                  v
          Running Container
                  |
          +-------+-------+
          |               |
          v               v
       Attached         Detached
          |               |
          |               v
          |          docker container
          |              attach
          |               |
          +-------+-------+
                  |
                  v
            Main Process
                Exit
                  |
                  v
          Exited Container
```

Command penting:

```bash
docker container create httpd
docker container ls -a
docker container start <container>
docker container run httpd
docker container run -it ubuntu
docker container run -d httpd
docker container attach <container>
docker container rename <old-name> <new-name>
```

## 13. Important Commands Cheat Sheet

| Command | Fungsi |
|---|---|
| `docker container create httpd` | Membuat container tanpa menjalankan |
| `docker container ls` | Melihat running containers |
| `docker container ls -a` | Melihat semua containers |
| `docker container ls -l` | Melihat container terakhir dibuat |
| `docker container ls -q` | Melihat ID running containers |
| `docker container ls -aq` | Melihat ID semua containers |
| `docker container start <name>` | Menjalankan container yang sudah dibuat |
| `docker container run httpd` | Membuat dan menjalankan container |
| `docker container run -it ubuntu` | Menjalankan interactive container |
| `docker container run -d httpd` | Menjalankan container di background |
| `docker container attach <name>` | Menghubungkan terminal ke container |
| `docker container rename old new` | Mengubah nama container |
| `docker container kill <name>` | Mengirim sinyal penghentian paksa |

## 14. Troubleshooting

### 14.1 Container Tidak Muncul di docker container ls

**Possible Cause:**

Container sudah berhenti atau belum berjalan.

**Solution:**

```bash
docker container ls -a
```

Perintah ini menampilkan seluruh container, termasuk yang sudah berhenti.

### 14.2 Ubuntu Container Langsung Exited

**Possible Cause:**

Proses utama shell tidak memiliki terminal interaktif dan langsung berakhir.

**Solution:**

```bash
docker container run -it ubuntu
```

### 14.3 Container Name Already in Use

**Possible Cause:**

Nama container yang digunakan sudah dimiliki container lain.

**Solution:**

Periksa:

```bash
docker container ls -a
```

Gunakan nama lain atau rename container yang sudah ada.

### 14.4 Tidak Dapat Attach ke Container

**Possible Cause:**

Container tidak sedang berjalan atau Container ID yang diberikan tidak sesuai.

**Solution:**

```bash
docker container ls -a
```

Pastikan container dalam kondisi running sebelum menggunakan:

```bash
docker container attach <container>
```

## 15. Production Application

Pemahaman Basic Container Operations sangat penting dalam pekerjaan DevOps Engineer.

Contoh penerapan:

### 15.1 Menjalankan Web Server

```bash
docker container run -d --name web-server httpd
```

Web Server berjalan di background sehingga engineer dapat menggunakan terminal untuk pekerjaan lainnya.

### 15.2 Menjalankan Interactive Troubleshooting

```bash
docker container run -it ubuntu
```

Engineer dapat masuk ke shell container untuk memeriksa lingkungan aplikasi.

### 15.3 Mengelola Container yang Sudah Dibuat

```bash
docker container ls -a
docker container start web-server
```

Engineer dapat memeriksa dan menjalankan kembali container yang sudah tersedia.

### 15.4 Memberikan Nama yang Konsisten

```bash
docker container run -d --name production-web httpd
```

Penamaan yang konsisten mempermudah identifikasi resource ketika mengelola banyak container.

## 16. Knowledge Check

Jawablah pertanyaan berikut tanpa melihat kembali materi.

**1.** Apa perbedaan `docker container create` dengan `docker container run`?

**2.** Apa perbedaan `docker container ls` dengan `docker container ls -a`?

**3.** Mengapa container dari Ubuntu Image dapat langsung berhenti ketika dijalankan tanpa option tambahan?

**4.** Apa fungsi option `-i` dan `-t` ketika menjalankan container?

**5.** Mengapa option seperti `-i`, `-t`, dan `-d` harus diletakkan sebelum nama image?

## 17. Technical Interview Questions

Berikut pertanyaan yang dapat digunakan untuk persiapan interview DevOps Engineer.

**1.** What is the difference between `docker container create`, `docker container start`, and `docker container run`?

**2.** Why does a container stop when its main process exits?

**3.** What is the difference between attached mode and detached mode in Docker?

## 18. Mini Practice

Lakukan pemeriksaan sederhana untuk memperkuat pemahaman command.

### Task 1 — List Containers

```bash
docker container ls
docker container ls -a
```

### Task 2 — Create a Container

```bash
docker container create httpd
```

Periksa:

```bash
docker container ls -a
```

### Task 3 — Start the Container

Gunakan Container ID atau nama yang diperoleh:

```bash
docker container start <container>
```

### Task 4 — Run Interactive Ubuntu

```bash
docker container run -it ubuntu
```

Di dalam container:

```bash
hostname
cat /etc/os-release
```

Keluar:

```bash
exit
```

### Task 5 — Run Detached Container

```bash
docker container run -d --name webapp httpd
```

Periksa:

```bash
docker container ls
```

### Task 6 — Attach to Container

```bash
docker container attach webapp
```

Catatan: Attach akan menghubungkan terminal ke proses utama container. Perhatikan perilaku terminal sebelum keluar agar tidak menghentikan proses utama secara tidak sengaja.

## 19. Hal yang Harus Diingat

1. Docker CLI menggunakan pola `docker [object] [command] [options] [arguments]`.
2. Grouped Syntax merupakan gaya command yang digunakan dalam course ini.
3. `docker container create` hanya membuat container.
4. `docker container start` menjalankan container yang sudah dibuat.
5. `docker container run` membuat sekaligus menjalankan container.
6. `docker container ls` hanya menampilkan container yang berjalan.
7. `docker container ls -a` menampilkan semua container.
8. Container berjalan selama proses utamanya masih hidup.
9. `-i` menjaga STDIN tetap terbuka.
10. `-t` mengalokasikan pseudo-TTY.
11. `-d` menjalankan container di background.
12. `--name` memberikan nama khusus kepada container.
13. `docker container attach` menghubungkan terminal ke proses container yang sedang berjalan.
14. Option Docker harus ditulis sebelum nama image.

## 20. References

- Docker Official Documentation: https://docs.docker.com/
- Docker CLI Reference: https://docs.docker.com/engine/reference/commandline/cli/
- Docker Container Commands: https://docs.docker.com/engine/reference/commandline/container/
- KodeKloud Lesson: Basic Container Operations

https://learn.kodekloud.com/user/courses/docker-certified-associate-exam-course/module/871494af-49f8-42e9-95ca-4dd7dd9ae6ed

---

**End of Lesson — Basic Container Operations**
