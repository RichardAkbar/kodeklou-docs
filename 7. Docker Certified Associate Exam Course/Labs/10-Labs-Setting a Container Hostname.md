# Lab: Setting a Container Hostname

> **Course:** Docker Certified Associate Exam Course  
> **Lesson:** Setting a Container Hostname  
> **Level:** Beginner  
> **Environment:** KodeKloud Docker Playground / Linux  
> **Estimated Duration:** 30–45 minutes  
> **Focus:** Container Name vs Hostname

---

## 1. Tujuan Lab

Setelah menyelesaikan lab ini, kamu diharapkan mampu:

- Memahami perbedaan container name dan hostname.
- Memeriksa default hostname Docker container.
- Mengatur custom hostname menggunakan `--hostname`.
- Menggunakan alternatif singkat `-h`.
- Memverifikasi hostname dari dalam container.
- Memeriksa konfigurasi hostname melalui Docker inspect.

---

## 2. Skenario Lab

Kamu berperan sebagai Junior DevOps Engineer yang sedang menyiapkan dua container untuk aplikasi testing.

Tim development meminta agar setiap container memiliki identitas hostname yang mudah dikenali.

Kamu diminta:

1. Membuat container dengan custom container name saja.
2. Memeriksa default hostname yang diberikan Docker.
3. Membuat container dengan custom hostname.
4. Membandingkan hasil kedua container.
5. Memverifikasi konfigurasi hostname menggunakan Docker inspect.

### Target Akhir

Kamu dapat membuktikan bahwa:

- `--name` mengatur identitas container pada Docker Engine.
- `--hostname` mengatur hostname di dalam container.
- Default hostname menggunakan short container ID.
- `-h` merupakan alternatif dari `--hostname`.

---

## 3. Prasyarat

Pastikan Docker aktif:

```bash
docker version
```

Periksa container yang tersedia:

```bash
docker container ls -a
```

Pastikan nama berikut belum digunakan:

- `hostname-default-lab`
- `hostname-custom-lab`

> [!WARNING]
> Jika nama tersebut sudah digunakan, periksa container terlebih dahulu. Jangan menghapus container yang bukan bagian dari lab ini.

---

## 4. Arsitektur Lab

```mermaid
flowchart TD
    A["Docker Host"] --> B["hostname-default-lab"]
    A --> C["hostname-custom-lab"]
    B --> D["Container Name: hostname-default-lab"]
    B --> E["Hostname: Short Container ID"]
    C --> F["Container Name: hostname-custom-lab"]
    C --> G["Hostname: backend-server"]
    D --> H["Compare Results"]
    E --> H
    F --> H
    G --> H
```

---

## 5. Task 1 — Create Container with Container Name Only

### Objective

Membuat Ubuntu container dengan custom container name tanpa menentukan hostname.

### Steps

**Step 1 — Run Ubuntu container**

```bash
docker container run -it --name hostname-default-lab ubuntu
```

**Step 2 — Check hostname**

Di dalam container:

```bash
hostname
```

**Step 3 — Exit container**

```bash
exit
```

**Step 4 — Check container information**

Dari Docker host:

```bash
docker container ls -a
```

### Verification

Catat:

- Container name.
- Hostname yang ditampilkan.
- Container ID.

### Expected Result

Container name:

```text
hostname-default-lab
```

Hostname berupa short container ID, contohnya:

```text
3484d738
```

> [!NOTE]
> Nilai hostname dan container ID akan berbeda pada setiap container. Gunakan hasil aktual dari terminalmu.

<details>
<summary>Hint / Solution</summary>

```bash
docker container run -it --name hostname-default-lab ubuntu
```

Kemudian:

```bash
hostname
```

Opsi `--name` tidak otomatis mengubah hostname.

</details>

---

## 6. Task 2 — Create Container with Custom Hostname

### Objective

Membuat Ubuntu container dengan custom container name dan custom hostname.

### Steps

**Step 1 — Run container**

```bash
docker container run -it \
  --name hostname-custom-lab \
  --hostname backend-server \
  ubuntu
```

**Step 2 — Check hostname**

```bash
hostname
```

Expected output:

```text
backend-server
```

**Step 3 — Exit container**

```bash
exit
```

**Step 4 — Check container list**

```bash
docker container ls -a
```

### Verification

Pastikan:

- Container name adalah `hostname-custom-lab`.
- Hostname adalah `backend-server`.

<details>
<summary>Hint / Solution</summary>

Gunakan:

```bash
docker container run -it \
  --name hostname-custom-lab \
  --hostname backend-server \
  ubuntu
```

Opsi `--hostname` menentukan hostname di dalam container.

</details>

---

## 7. Task 3 — Compare Container Name and Hostname

### Objective

Membandingkan container name dan hostname dari kedua container.

### Steps

**Step 1 — Check default container hostname**

```bash
docker container inspect \
  --format '{{.Config.Hostname}}' \
  hostname-default-lab
```

**Step 2 — Check custom container hostname**

```bash
docker container inspect \
  --format '{{.Config.Hostname}}' \
  hostname-custom-lab
```

**Step 3 — Check container names**

```bash
docker container inspect \
  --format '{{.Name}}' \
  hostname-default-lab
```

```bash
docker container inspect \
  --format '{{.Name}}' \
  hostname-custom-lab
```

### Verification

Bandingkan hasilnya:

| Property | Default Container | Custom Container |
|---|---|---|
| Container Name | `hostname-default-lab` | `hostname-custom-lab` |
| Hostname | Short container ID | `backend-server` |

### Expected Result

Kedua container memiliki nama dan hostname yang dapat berbeda.

<details>
<summary>Hint / Solution</summary>

Hostname:

```bash
docker container inspect --format '{{.Config.Hostname}}' hostname-default-lab
docker container inspect --format '{{.Config.Hostname}}' hostname-custom-lab
```

Container name:

```bash
docker container inspect --format '{{.Name}}' hostname-default-lab
docker container inspect --format '{{.Name}}' hostname-custom-lab
```

</details>

---

## 8. Task 4 — Use Short Option -h

### Objective

Menggunakan `-h` sebagai alternatif dari `--hostname`.

### Steps

**Step 1 — Create a new container**

```bash
docker container run -it \
  --name hostname-short-lab \
  -h frontend-server \
  ubuntu
```

**Step 2 — Verify hostname**

```bash
hostname
```

Expected output:

```text
frontend-server
```

**Step 3 — Exit**

```bash
exit
```

**Step 4 — Inspect hostname**

```bash
docker container inspect \
  --format '{{.Config.Hostname}}' \
  hostname-short-lab
```

### Verification

Pastikan hasil hostname adalah:

```text
frontend-server
```

<details>
<summary>Hint / Solution</summary>

`-h` merupakan short option untuk `--hostname`.

Keduanya memiliki fungsi yang sama.

</details>

---

## 9. Task 5 — Negative Test

### Objective

Membuktikan bahwa container name saja tidak otomatis menjadi hostname.

### Steps

**Step 1 — Periksa hostname default**

```bash
docker container inspect \
  --format '{{.Config.Hostname}}' \
  hostname-default-lab
```

**Step 2 — Periksa container name**

```bash
docker container inspect \
  --format '{{.Name}}' \
  hostname-default-lab
```

**Step 3 — Analisis hasil**

Jawab pertanyaan berikut:

- Apakah container name sama dengan hostname?
- Mengapa hostname default berupa short container ID?
- Opsi apa yang perlu ditambahkan agar hostname menjadi nama yang diinginkan?

### Expected Result

Kamu dapat membuktikan bahwa `--name` dan `--hostname` merupakan dua konfigurasi yang berbeda.

<details>
<summary>Hint / Solution</summary>

Untuk menentukan hostname secara eksplisit:

```bash
docker container run -it \
  --name my-app \
  --hostname my-server \
  ubuntu
```

</details>

---

## 10. Additional Challenge

Buat dua container dengan konfigurasi berikut:

### Challenge A — Database Container

| Property | Value |
|---|---|
| Image | Ubuntu |
| Container Name | `database-lab` |
| Hostname | `database-server` |

### Challenge B — Application Container

| Property | Value |
|---|---|
| Image | Ubuntu |
| Container Name | `application-lab` |
| Hostname | `application-server` |

Verifikasi menggunakan:

```bash
docker container inspect --format '{{.Name}} | {{.Config.Hostname}}' database-lab
```

```bash
docker container inspect --format '{{.Name}} | {{.Config.Hostname}}' application-lab
```

Jelaskan mengapa konfigurasi container name dan hostname dibuat secara terpisah.

---

## 11. Cleanup Lab

Periksa seluruh container:

```bash
docker container ls -a
```

Hapus container yang dibuat khusus untuk lab ini:

```bash
docker container rm \
  hostname-default-lab \
  hostname-custom-lab \
  hostname-short-lab \
  database-lab \
  application-lab
```

Jika beberapa container belum dibuat, hapus hanya nama yang memang tersedia.

Verifikasi:

```bash
docker container ls -a
```

> [!NOTE]
> Semua container dalam lab ini dijalankan secara interactive dan berhenti setelah `exit`, sehingga dapat dihapus menggunakan `docker container rm` tanpa perlu stop terlebih dahulu.

---

## 12. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Container name already in use | Nama sudah digunakan | Periksa `docker container ls -a` |
| Hostname masih berupa ID | Tidak menentukan custom hostname | Tambahkan `--hostname` |
| Tidak bisa menjalankan container | Docker Engine tidak aktif | Periksa `docker info` |
| Inspect tidak menemukan container | Salah nama atau ID | Periksa `docker container ls -a` |
| Tidak bisa menghapus container | Container masih berjalan | Stop terlebih dahulu |

---

## 13. Production Relevance

Hostname yang konsisten dapat membantu aplikasi mengidentifikasi instance tempat aplikasi berjalan.

Contoh penggunaannya:

- Application logging.
- Monitoring.
- Identifikasi service instance.
- Debugging aplikasi.

Namun, perlu diingat bahwa pengaturan hostname tidak otomatis mengonfigurasi DNS atau service discovery antar-container.

---

## 14. Screenshot Documentation

Ambil screenshot berikut untuk dokumentasi GitHub:

| No. | Screenshot | Bagian yang Harus Terlihat |
|---|---|---|
| 1 | Default Hostname | Command hostname dan hasil short container ID |
| 2 | Custom Hostname | Command hostname dan hasil `backend-server` |
| 3 | Container Listing | Kolom NAMES dari kedua container |
| 4 | Inspect Hostname | Hasil `.Config.Hostname` |
| 5 | Short Option | Penggunaan `-h` dan hasil `frontend-server` |
| 6 | Comparison | Hasil perbandingan container name dan hostname |

> [!TIP]
> Pastikan screenshot memperlihatkan command dan output terminal secara bersamaan.

---

## 15. Completion Checklist

- [ ] Membuat container dengan custom name.
- [ ] Memeriksa default hostname.
- [ ] Membuat container dengan custom hostname.
- [ ] Memverifikasi hostname menggunakan `hostname`.
- [ ] Memahami perbedaan container name dan hostname.
- [ ] Menggunakan opsi `-h`.
- [ ] Memeriksa hostname dengan `docker inspect`.
- [ ] Menyelesaikan negative test.
- [ ] Menyelesaikan additional challenge.
- [ ] Melakukan cleanup.
- [ ] Mengambil screenshot dokumentasi.

---

## 16. Reflection

Jawab pertanyaan berikut setelah menyelesaikan lab:

1. Apa perbedaan container name dan hostname?
2. Mengapa Docker menggunakan short container ID sebagai default hostname?
3. Apa fungsi `--hostname`?
4. Apa perbedaan `--hostname` dan `-h`?
5. Mengapa hostname yang konsisten dapat membantu monitoring dan debugging?

---

## 17. References

- KodeKloud — Setting a Container Hostname
- [Docker Run Reference](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker Container CLI](https://docs.docker.com/reference/cli/docker/container/)