# Lab: Stopping and Removing a Container

> **Course:** Docker Certified Associate Exam Course  
> **Lesson:** Stopping and Removing a Container  
> **Level:** Beginner – Intermediate  
> **Environment:** KodeKloud Docker Playground / Linux  
> **Estimated Duration:** 60–90 minutes  
> **Focus:** Container Lifecycle Management

---

## 1. Tujuan Lab

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Menjalankan container HTTPD sebagai workload praktik.
- Melakukan pause dan resume container.
- Menghentikan container menggunakan graceful shutdown.
- Memahami penggunaan `docker kill` dan Linux signals.
- Menghapus container yang sudah berhenti.
- Melakukan batch stopping dan cleanup secara aman.
- Menggunakan `docker container prune`.
- Menggunakan opsi `--rm` untuk automatic cleanup.

---

## 2. Skenario Lab

Kamu berperan sebagai Junior DevOps Engineer yang bertugas mengelola Docker host.

Di dalam Docker host terdapat beberapa container untuk kebutuhan testing. Kamu diminta melakukan lifecycle management agar container dapat dihentikan, dilanjutkan, dan dibersihkan dengan benar.

Kamu akan menggunakan container HTTPD sebagai workload utama dan beberapa container tambahan untuk menguji proses cleanup.

### Target Akhir

- Container dapat di-pause dan di-resume.
- Container dapat dihentikan menggunakan graceful shutdown.
- Kamu memahami perbedaan stop dan kill.
- Container yang sudah tidak diperlukan berhasil dihapus.
- Stopped containers berhasil dibersihkan.
- Temporary container otomatis terhapus setelah selesai.

---

## 3. Prasyarat

Pastikan Docker sudah berjalan.

Periksa versi Docker:

```bash
docker version
```

Periksa informasi Docker Engine:

```bash
docker info
```

Periksa container yang tersedia:

```bash
docker container ls -a
```

> [!WARNING]
> Lab ini menggunakan nama container khusus seperti `web-lab`, `signal-lab`, dan `cleanup-lab`. Jangan menggunakan container milik aplikasi lain. Hindari menjalankan batch cleanup pada Docker host bersama tanpa memeriksa seluruh container terlebih dahulu.

---

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Docker Host"] --> B["web-lab: HTTPD"]
    A --> C["signal-lab"]
    A --> D["cleanup-lab"]
    B --> E["Pause / Unpause"]
    B --> F["Stop / Start"]
    C --> G["Custom Signal / Kill"]
    D --> H["Batch Cleanup"]
    H --> I["Container Prune"]
    A --> J["Temporary Container --rm"]
```

---

## 5. Task 1 — Create and Run HTTPD Container

### Objective

Membuat dan menjalankan container HTTPD bernama `web-lab`.

### Steps

1. Download image HTTPD jika belum tersedia.
2. Jalankan container dalam detached mode.
3. Periksa status container.

### Commands

Jalankan:

```bash
docker container run -d --name web-lab httpd
```

Periksa container:

```bash
docker container ls
```

Periksa seluruh container:

```bash
docker container ls -a
```

### Verification

Pastikan container `web-lab` muncul dengan status `Up`.

Contoh output:

```text
CONTAINER ID   IMAGE   COMMAND              STATUS         NAMES
xxxxxxxxxxxx   httpd   "httpd-foreground"    Up ...         web-lab
```

### Expected Result

- Image HTTPD berhasil digunakan.
- Container bernama `web-lab` berhasil dibuat.
- Container berjalan dalam detached mode.

<details>
<summary>Hint / Solution</summary>

Jika container dengan nama tersebut sudah ada, periksa terlebih dahulu:

```bash
docker container ls -a
```

Jika container tersebut merupakan sisa praktik sebelumnya dan memang aman dihapus:

```bash
docker container rm -f web-lab
```

Kemudian ulangi command pembuatan container.

</details>

---

## 6. Task 2 — Pause and Resume Container

### Objective

Memahami cara menghentikan sementara dan melanjutkan container.

### Steps

**Step 1 — Pause container**

```bash
docker container pause web-lab
```

**Step 2 — Verify status**

```bash
docker container ls
```

Periksa status secara spesifik:

```bash
docker container inspect --format '{{.State.Status}}' web-lab
```

Expected output:

```text
paused
```

**Step 3 — Resume container**

```bash
docker container unpause web-lab
```

**Step 4 — Verify kembali**

```bash
docker container inspect --format '{{.State.Status}}' web-lab
```

Expected output:

```text
running
```

### Verification Checklist

- [ ] Container berhasil di-pause.
- [ ] Status berubah menjadi `paused`.
- [ ] Container berhasil di-unpause.
- [ ] Status kembali menjadi `running`.

<details>
<summary>Hint / Solution</summary>

Gunakan pasangan command berikut:

```bash
docker container pause web-lab
docker container unpause web-lab
```

Pause tidak menghapus container dan tidak mengubahnya menjadi `exited`.

</details>

---

## 7. Task 3 — Graceful Shutdown with Docker Stop

### Objective

Menghentikan container menggunakan mekanisme graceful shutdown.

### Steps

**Step 1 — Stop container**

```bash
docker container stop web-lab
```

**Step 2 — Verify status**

```bash
docker container ls -a
```

Periksa status:

```bash
docker container inspect --format '{{.State.Status}}' web-lab
```

Expected output:

```text
exited
```

**Step 3 — Start kembali container**

```bash
docker container start web-lab
```

**Step 4 — Stop dengan custom timeout**

```bash
docker container stop --time 20 web-lab
```

### Verification

```bash
docker container inspect --format '{{.State.Status}}' web-lab
```

Expected output:

```text
exited
```

### Expected Result

Kamu berhasil:

- Menghentikan container.
- Memahami grace period.
- Menjalankan kembali container yang sudah berhenti.

> [!NOTE]
> Docker secara default memberikan waktu 10 detik untuk graceful shutdown sebelum mengirimkan SIGKILL. Pada praktik ini, HTTPD kemungkinan berhenti lebih cepat sehingga tidak selalu terlihat proses SIGKILL.

<details>
<summary>Hint / Solution</summary>

Perintah utama:

```bash
docker container stop web-lab
```

Untuk mengatur timeout:

```bash
docker container stop --time 20 web-lab
```

Untuk menjalankan kembali:

```bash
docker container start web-lab
```

</details>

---

## 8. Task 4 — Send Custom Signal and Force Kill

### Objective

Memahami penggunaan `docker kill` dan perbedaan signal yang dikirimkan ke main process container.

### Steps

**Step 1 — Jalankan container khusus**

```bash
docker container run -d \
  --name signal-lab \
  alpine \
  sh -c 'trap "" TERM; while true; do sleep 1; done'
```

Periksa status:

```bash
docker container ls
```

**Step 2 — Kirim SIGTERM**

```bash
docker container kill --signal=SIGTERM signal-lab
```

Periksa status:

```bash
docker container inspect --format '{{.State.Status}}' signal-lab
```

Jika container masih berjalan, lanjutkan ke Step 3.

**Step 3 — Kirim SIGKILL**

```bash
docker container kill --signal=SIGKILL signal-lab
```

Periksa kembali:

```bash
docker container ls -a
```

### Verification

Periksa status:

```bash
docker container inspect --format '{{.State.Status}}' signal-lab
```

Expected output setelah process berhenti:

```text
exited
```

### Expected Result

- Kamu berhasil mengirimkan signal ke main process container.
- Kamu memahami bahwa `docker kill` dapat mengirimkan signal tertentu.
- SIGKILL menghentikan process secara paksa.

> [!NOTE]
> Container Alpine ini dibuat untuk praktik signal. Perilaku penghentian dapat bergantung pada shell, process, dan implementasi image. Jika container berhenti setelah SIGTERM, tidak perlu mengirimkan SIGKILL lagi.

<details>
<summary>Hint / Solution</summary>

Default command:

```bash
docker container kill signal-lab
```

Secara default, command tersebut menggunakan SIGKILL.

Mengirim signal tertentu:

```bash
docker container kill --signal=SIGTERM signal-lab
```

</details>

---

## 9. Task 5 — Remove Stopped Containers

### Objective

Menghapus container yang sudah berhenti.

### Steps

**Step 1 — Periksa seluruh container**

```bash
docker container ls -a
```

**Step 2 — Pastikan container target sudah berhenti**

```bash
docker container stop web-lab
```

Jika container sudah berhenti, Docker akan memberi tahu bahwa container tersebut tidak sedang berjalan.

**Step 3 — Remove container**

```bash
docker container rm web-lab
```

Hapus container kedua:

```bash
docker container rm signal-lab
```

**Step 4 — Verify**

```bash
docker container ls -a
```

Pastikan kedua container sudah tidak muncul.

### Negative Test

Coba hapus container yang masih berjalan.

Buat container baru:

```bash
docker container run -d --name remove-test httpd
```

Kemudian jalankan:

```bash
docker container rm remove-test
```

Expected behavior:

Docker menolak penghapusan karena container masih berjalan.

Perbaiki dengan:

```bash
docker container stop remove-test
docker container rm remove-test
```

### Verification Checklist

- [ ] Container stopped berhasil dihapus.
- [ ] Container running tidak dapat dihapus menggunakan `docker rm` biasa.
- [ ] Container berhasil dihapus setelah dihentikan.

<details>
<summary>Hint / Solution</summary>

Urutan yang benar:

```bash
docker container stop remove-test
docker container rm remove-test
```

</details>

---

## 10. Task 6 — Batch Stop and Remove Containers

### Objective

Mengelola beberapa container sekaligus menggunakan command substitution.

### Steps

**Step 1 — Buat dua container testing**

```bash
docker container run -d --name cleanup-lab-1 httpd
docker container run -d --name cleanup-lab-2 nginx
```

**Step 2 — Periksa container yang berjalan**

```bash
docker container ls
```

**Step 3 — Lihat container ID saja**

```bash
docker container ls -q
```

**Step 4 — Stop container target**

Untuk menghindari menghentikan workload lain, gunakan ID dari dua container lab:

```bash
docker container stop cleanup-lab-1 cleanup-lab-2
```

**Step 5 — Periksa semua container**

```bash
docker container ls -a
```

**Step 6 — Remove container target**

```bash
docker container rm cleanup-lab-1 cleanup-lab-2
```

### Verification

```bash
docker container ls -a
```

Pastikan kedua container lab sudah tidak muncul.

### Understanding Command Substitution

Materi juga memperkenalkan:

```bash
docker container stop $(docker container ls -q)
```

Command tersebut menghentikan semua container yang sedang berjalan pada Docker host.

Untuk melihat semua container ID:

```bash
docker container ls -aq
```

> [!WARNING]
> Jangan menjalankan `docker container stop $(docker container ls -q)` atau `docker container rm $(docker container ls -aq)` pada Docker host yang digunakan bersama tanpa memastikan seluruh container memang boleh dihentikan atau dihapus. Command tersebut mencakup container di luar lab ini.

<details>
<summary>Hint / Solution</summary>

Untuk batch operation yang aman dan terbatas pada container lab:

```bash
docker container stop cleanup-lab-1 cleanup-lab-2
docker container rm cleanup-lab-1 cleanup-lab-2
```

</details>

---

## 11. Task 7 — Prune Stopped Containers

### Objective

Menghapus semua stopped containers menggunakan Docker prune.

### Steps

**Step 1 — Buat container yang akan berhenti**

```bash
docker container run --name prune-lab-1 alpine echo "Prune test 1"
docker container run --name prune-lab-2 alpine echo "Prune test 2"
```

Kedua container akan berhenti setelah command selesai.

**Step 2 — Periksa seluruh container**

```bash
docker container ls -a
```

**Step 3 — Jalankan prune**

```bash
docker container prune
```

Ketika diminta konfirmasi, masukkan:

```text
y
```

**Step 4 — Verify**

```bash
docker container ls -a
```

### Expected Result

- Container yang sudah berhenti berhasil dihapus.
- Container yang sedang berjalan tidak ikut dihapus.
- Docker melaporkan reclaimed space.

> [!WARNING]
> `docker container prune` menghapus seluruh stopped containers pada Docker host, bukan hanya container yang dibuat dalam lab ini. Pastikan tidak ada stopped container lain yang masih dibutuhkan.

<details>
<summary>Hint / Solution</summary>

Command utama:

```bash
docker container prune
```

Periksa hasilnya:

```bash
docker container ls -a
```

</details>

---

## 12. Task 8 — Automatic Cleanup with --rm

### Objective

Menjalankan temporary container yang otomatis dihapus setelah proses selesai.

### Steps

**Step 1 — Jalankan Ubuntu**

```bash
docker container run --rm ubuntu expr 4 + 5
```

Expected output:

```text
9
```

**Step 2 — Jalankan command tambahan**

```bash
docker container run --rm ubuntu uname -a
```

**Step 3 — Periksa container**

```bash
docker container ls -a
```

Container yang dibuat dengan `--rm` tidak akan tersimpan setelah proses selesai.

### Verification Checklist

- [ ] Command berhasil dijalankan.
- [ ] Output perhitungan adalah `9`.
- [ ] Temporary container otomatis dihapus.
- [ ] Image Ubuntu tetap tersedia jika sudah berhasil di-pull.

<details>
<summary>Hint / Solution</summary>

Gunakan opsi:

```bash
docker container run --rm ubuntu expr 4 + 5
```

`--rm` menghapus container setelah main process selesai, bukan image.

</details>

---

## 13. Additional Challenge

### Challenge 1 — Lifecycle Management

Buat container bernama `challenge-web` menggunakan HTTPD.

Lakukan urutan berikut:

1. Jalankan container.
2. Pause container.
3. Periksa status.
4. Resume container.
5. Stop container.
6. Start kembali container.
7. Stop container.
8. Remove container.

### Challenge 2 — Signal Management

Buat container Alpine dengan process yang berjalan terus-menerus.

Kirimkan SIGTERM dan periksa statusnya.

Kemudian jelaskan:

- Apa yang terjadi setelah SIGTERM?
- Apa perbedaan SIGTERM dan SIGKILL?
- Kapan force kill sebaiknya digunakan?

### Challenge 3 — Cleanup Strategy

Buat dua stopped containers dan satu running container.

Gunakan:

```bash
docker container prune
```

Verifikasi bahwa:

- Stopped containers terhapus.
- Running container tetap berjalan.

---

## 14. Cleanup Lab

Pastikan seluruh container yang dibuat khusus untuk lab sudah tidak berjalan.

Periksa:

```bash
docker container ls -a
```

Jika masih ada container lab yang tersisa, hapus satu per satu setelah memastikan namanya benar:

```bash
docker container rm -f web-lab signal-lab remove-test
```

Periksa kembali:

```bash
docker container ls -a
```

> [!WARNING]
> Jangan menggunakan `docker system prune -a --volumes` sebagai cleanup rutin untuk lab ini. Command tersebut dapat menghapus resource lain yang tidak termasuk dalam latihan.

---

## 15. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Container name already in use | Nama container sudah digunakan | Periksa `docker container ls -a` |
| Cannot remove running container | Container masih berjalan | Jalankan `docker container stop` |
| Container tidak muncul di `docker ps` | Container sudah berhenti | Gunakan `docker container ls -a` |
| Pause gagal | Container tidak sedang running | Periksa status container |
| Unpause gagal | Container tidak dalam status paused | Periksa status container |
| Image pull gagal | Koneksi atau registry bermasalah | Periksa koneksi dan image name |
| Prune menghapus container lain | Ada stopped containers di host | Periksa seluruh container sebelum prune |

---

## 16. Production Relevance

Dalam lingkungan production, lifecycle management penting untuk:

- Melakukan graceful shutdown saat deployment.
- Menghindari penghentian aplikasi secara paksa tanpa alasan.
- Membersihkan container yang tidak lagi digunakan.
- Mengurangi penumpukan container pada Docker host.
- Menggunakan temporary containers dalam CI/CD pipeline.

Prinsip penting:

1. Periksa status sebelum melakukan tindakan.
2. Utamakan graceful shutdown.
3. Gunakan force kill hanya jika diperlukan.
4. Pastikan container memang tidak dibutuhkan sebelum dihapus.
5. Hindari batch cleanup tanpa pemeriksaan.

---

## 17. Reflection

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa perbedaan pause dan stop?
2. Mengapa Docker menggunakan SIGTERM sebelum SIGKILL?
3. Apa yang terjadi jika kita menghapus container yang masih berjalan?
4. Kapan sebaiknya menggunakan `docker container prune`?
5. Mengapa `--rm` berguna dalam CI/CD pipeline?

---

## 18. Screenshot Documentation

Ambil screenshot berikut untuk dokumentasi GitHub:

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Docker Environment | Output `docker version` |
| 2 | Running HTTPD | `docker container ls` dengan `web-lab` |
| 3 | Pause Container | Command pause dan status `paused` |
| 4 | Resume Container | Command unpause dan status `running` |
| 5 | Stop Container | Command stop dan status `exited` |
| 6 | Signal Management | Command `docker kill --signal` dan hasilnya |
| 7 | Remove Container | Command rm dan hasil `docker container ls -a` |
| 8 | Batch Cleanup | Container sebelum dan sesudah cleanup |
| 9 | Container Prune | Konfirmasi prune dan reclaimed space |
| 10 | Automatic Cleanup | Command `--rm` dan output `9` |

> [!TIP]
> Pastikan screenshot menampilkan command dan output terminal secara bersamaan. Jangan hanya mengambil screenshot command tanpa hasil verifikasi.

---

## 19. Completion Checklist

- [ ] Memahami Linux Signals.
- [ ] Berhasil membuat HTTPD container.
- [ ] Berhasil melakukan pause dan unpause.
- [ ] Berhasil melakukan graceful shutdown.
- [ ] Memahami custom signals dan force kill.
- [ ] Berhasil menghapus stopped container.
- [ ] Memahami batch stop dan remove.
- [ ] Berhasil menggunakan container prune.
- [ ] Berhasil menggunakan automatic cleanup `--rm`.
- [ ] Menyelesaikan additional challenge.
- [ ] Melakukan cleanup lab.
- [ ] Mengambil screenshot dokumentasi.

---

## 20. References

- KodeKloud — Stopping and Removing a Container
- [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)
- [Docker Pause](https://docs.docker.com/reference/cli/docker/container/pause/)
- [Linux Signals](https://man7.org/linux/man-pages/man7/signal.7.html)