
# LFCS — Manage and Configure Virtual Machines

## 1. Informasi Materi

| Detail | Keterangan |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Topic | Manage and Configure Virtual Machines |
| Category | Linux System Administration |
| Level | Beginner – Intermediate |
| Main Technology | QEMU, KVM, virsh, virt-manager |
| Focus | VM Creation, VM Lifecycle, Resource Allocation |

---

## 2. TL;DR

Virtualization memungkinkan satu physical server menjalankan beberapa virtual computers yang disebut Virtual Machines (VMs).

Dalam Linux, teknologi yang dibahas adalah:

- **QEMU (Quick Emulator):** mengemulasikan virtual computer.
- **KVM (Kernel-based Virtual Machine):** teknologi di dalam Linux kernel yang menggunakan hardware virtualization untuk meningkatkan performa VM.
- **virsh:** command-line tool untuk membuat, mengelola, dan mengonfigurasi virtual machines.
- **virt-manager:** package yang menyediakan graphical management interface beserta sejumlah dependency dan utilities untuk virtualisasi.

Dengan `virsh`, administrator dapat:

1. Membuat VM definition menggunakan XML.
2. Mendaftarkan VM ke virtualization environment.
3. Menjalankan dan menghentikan VM.
4. Melihat status VM.
5. Mengatur autostart.
6. Mengubah jumlah vCPU.
7. Mengubah alokasi memory.
8. Menghapus VM definition.

---

# 3. Learning Objectives

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Memahami konsep virtualization.
- Menjelaskan perbedaan QEMU dan KVM.
- Memahami fungsi `virsh`.
- Menginstal package `virt-manager`.
- Membuat VM definition menggunakan XML.
- Mendaftarkan VM menggunakan `virsh define`.
- Melihat daftar VM.
- Mengelola VM lifecycle.
- Mengaktifkan dan menonaktifkan autostart.
- Melihat konfigurasi VM menggunakan `virsh dominfo`.
- Mengubah vCPU dan memory allocation.

---

# 4. Core Concepts

## 4.1 Understanding Virtualization

[Documentation]

Virtualization merupakan teknologi untuk membuat virtual computer di dalam physical computer.

Virtual machine memiliki resource virtual seperti:

- Virtual CPU (vCPU).
- Memory (RAM).
- Virtual storage.
- Virtual network interface.
- Operating system.

Dengan virtualization, satu physical server dapat menjalankan beberapa virtual machines secara bersamaan.

### Contoh Resource Allocation

Materi memberikan ilustrasi sebuah physical server dengan:

- 64 CPU cores.
- 1024 GB RAM.

Server tersebut dapat dibagi menjadi 32 virtual machines.

Setiap VM mendapatkan:

- 2 vCPUs.
- 32 GB RAM.

Perhitungan:

```text
Physical Server
├── 64 CPU Cores
└── 1024 GB RAM

             |
             v

        32 Virtual Machines

             |
       +-----+-----+
       |           |
       v           v

     VM 01       VM 02 ... VM 32

     2 vCPU      2 vCPU
     32 GB RAM   32 GB RAM
```

Tujuannya adalah memanfaatkan resource physical server untuk melayani beberapa pengguna atau workload.

### Relevance to Cloud Computing

[Documentation]

Virtualization merupakan salah satu fondasi layanan cloud compute.

Materi menyebutkan beberapa penyedia cloud:

- DigitalOcean.
- Amazon Web Services (AWS).
- Google Cloud.

Konsepnya adalah membagi resource physical infrastructure menjadi virtual computing resources yang dapat digunakan oleh banyak pelanggan.

---

## 4.2 Understanding QEMU and KVM

[Documentation]

Dalam Linux, teknologi virtualization yang dibahas adalah QEMU-KVM.

Keduanya memiliki fungsi yang saling melengkapi.

### A. QEMU

QEMU merupakan singkatan dari Quick Emulator.

Fungsinya adalah mengemulasikan virtual computer.

QEMU membantu menyediakan lingkungan virtual yang merepresentasikan perangkat keras komputer.

### B. KVM

KVM merupakan singkatan dari Kernel-based Virtual Machine.

KVM merupakan teknologi yang terintegrasi dengan Linux kernel dan memanfaatkan hardware virtualization untuk meningkatkan performa VM.

### C. Perbedaan QEMU dan KVM

| Technology | Function |
|---|---|
| QEMU | Mengemulasikan virtual computer |
| KVM | Memanfaatkan Linux kernel dan hardware virtualization untuk akselerasi VM |
| QEMU-KVM | Kombinasi teknologi virtualization dalam Linux |

Gambaran sederhana:

```text
           Linux System
                |
                v
             QEMU-KVM
                |
          +-----+-----+
          |           |
          v           v
        QEMU         KVM
          |           |
          |           |
          v           v
    Computer       Hardware
    Emulation      Acceleration
          |
          v
    Virtual Machine
```

[Transcript]

QEMU bertugas mengemulasikan komputer virtual, sedangkan KVM menggunakan kemampuan hardware virtualization yang didukung Linux kernel untuk meningkatkan performa.

---

## 4.3 Understanding virsh

[Documentation]

`virsh` merupakan command-line tool untuk mengelola virtual machines.

Jika pernah menggunakan VirtualBox, kamu mungkin familiar dengan graphical interface untuk:

- Membuat VM.
- Menjalankan VM.
- Menghentikan VM.
- Mengatur CPU.
- Mengatur memory.
- Mengelola konfigurasi VM.

`virsh` menyediakan kemampuan pengelolaan VM melalui terminal.

Contoh:

```bash
virsh help
```

Untuk melihat bantuan command tertentu:

```bash
virsh help setvcpus
```

### Domain dalam virsh

[Transcript]

Dalam `virsh`, istilah domain digunakan untuk merujuk pada virtual machine.

Artinya, command yang berkaitan dengan domain management digunakan untuk mengelola VM.

---

# 5. Installing Virtualization Utilities

## 5.1 Installing virt-manager

[Documentation]

Untuk memulai, materi menggunakan package `virt-manager`.

Pada Ubuntu:

```bash
sudo apt install virt-manager
```

Walaupun `virt-manager` dirancang untuk sistem dengan graphical user interface, package ini juga dapat diinstal pada sistem headless atau text-based.

Mengapa?

Karena proses instalasinya membawa sejumlah dependency dan utilities yang berguna untuk pengelolaan virtual machines.

[Transcript]

Kita tidak harus menggunakan aplikasi GUI `virt-manager`. Tujuan instalasi dalam demo adalah mendapatkan utilities yang dibutuhkan untuk pembelajaran virtualization.

**Important:**

Instalasi package ini tidak menjamin environment dapat menjalankan VM. Host tetap membutuhkan dukungan virtualization dan konfigurasi yang sesuai.

---

# 6. Creating a Virtual Machine Configuration

## 6.1 Create Directory

[Documentation]

Pertama, buat direktori untuk menyimpan VM definitions.

```bash
mkdir machines
```

Masuk ke direktori:

```bash
cd machines/
```

Buat file XML:

```bash
vim testmachine.xml
```

File XML tersebut akan menyimpan konfigurasi VM.

## 6.2 Understanding VM XML Configuration

Contoh konfigurasi dari materi:

```xml
<domain type="qemu">
  <name>TestMachine</name>
  <memory unit="GiB">1</memory>
  <vcpu>1</vcpu>
  <os>
    <type arch="x86_64">hvm</type>
  </os>
</domain>
```

Penjelasan:

| XML Element | Function |
|---|---|
| `<domain type="qemu">` | Menentukan tipe domain virtualization |
| `<name>` | Nama virtual machine |
| `<memory>` | Alokasi memory |
| `<vcpu>` | Jumlah virtual CPU |
| `<os>` | Konfigurasi OS virtualization |
| `arch="x86_64"` | Arsitektur 64-bit |
| `hvm` | Hardware Virtual Machine |

### Membaca Konfigurasi

```xml
<name>TestMachine</name>
```

Nama VM adalah `TestMachine`.

```xml
<memory unit="GiB">1</memory>
```

VM mendapatkan alokasi memory sebesar 1 GiB.

```xml
<vcpu>1</vcpu>
```

VM mendapatkan satu virtual CPU.

```xml
<type arch="x86_64">hvm</type>
```

VM menggunakan arsitektur x86_64 dengan tipe hardware virtual machine.

### Important Note

[Documentation]

Konfigurasi di atas hanya merupakan contoh sederhana.

Dalam production, konfigurasi VM juga membutuhkan komponen lain, seperti:

- Virtual storage.
- Network interfaces.
- Operating system.
- Additional hardware configuration.

Jadi, XML tersebut belum merupakan konfigurasi VM production yang lengkap.

---

## 6.3 Defining a Virtual Machine

Setelah file XML dibuat, daftarkan VM menggunakan:

```bash
virsh define testmachine.xml
```

Contoh output:

```text
Domain 'TestMachine' defined from testmachine.xml
```

### Apa fungsi virsh define?

`virsh define` digunakan untuk mendaftarkan VM berdasarkan file konfigurasi XML.

Perintah ini membuat VM definition tersedia dalam virtualization environment.

**Important:**

Mendaftarkan VM tidak sama dengan menjalankan VM.

Setelah `define`, VM dapat berada dalam keadaan inactive atau shut off.

---

# 7. Managing Virtual Machines with virsh

## 7.1 Viewing virsh Help

Untuk melihat daftar bantuan:

```bash
virsh help
```

Untuk melihat bantuan command tertentu:

```bash
virsh help setvcpus
```

Gunakan bantuan ini ketika lupa sintaks command.

## 7.2 Listing Virtual Machines

Untuk melihat VM yang sedang aktif:

```bash
virsh list
```

Secara default, command tersebut hanya menampilkan active domains.

Untuk melihat seluruh VM, termasuk yang sedang mati:

```bash
virsh list --all
```

Contoh:

```text
 Id   Name         State
----------------------------
 -    TestMachine  shut off
```

Keterangan:

| Column | Function |
|---|---|
| Id | ID VM yang sedang aktif |
| Name | Nama VM |
| State | Kondisi VM |

Jika VM belum aktif, ID biasanya tidak ditampilkan.

### Perbedaan Command

| Command | Fungsi |
|---|---|
| `virsh list` | Melihat VM aktif |
| `virsh list --all` | Melihat seluruh VM, termasuk inactive |

---

# 8. Managing VM Lifecycle

VM lifecycle merupakan proses pengelolaan kondisi VM dari mulai dijalankan hingga dihentikan.

## 8.1 Starting a Virtual Machine

Untuk menjalankan VM:

```bash
virsh start TestMachine
```

Verifikasi:

```bash
virsh list
```

## 8.2 Rebooting a Virtual Machine

Untuk melakukan reboot secara graceful:

```bash
virsh reboot TestMachine
```

[Transcript]

Command ini mengirimkan reboot signal ke operating system di dalam VM.

Tujuannya agar:

- Proses aplikasi dapat ditutup secara normal.
- Aplikasi memiliki kesempatan menyimpan data.
- Operating system dapat melakukan reboot dengan benar.

## 8.3 Resetting a Virtual Machine

Jika VM tidak merespons, gunakan:

```bash
virsh reset TestMachine
```

Command ini melakukan forced reset.

Analogi sederhananya adalah menekan tombol reset pada komputer fisik.

**Perbedaan penting:**

| Command | Behavior |
|---|---|
| `virsh reboot` | Reboot secara graceful |
| `virsh reset` | Melakukan reset secara paksa |

---

## 8.4 Graceful Shutdown

Untuk mematikan VM secara normal:

```bash
virsh shutdown TestMachine
```

Command ini mengirimkan shutdown signal ke operating system di dalam VM.

Jika guest OS berjalan dengan baik, proses dan aplikasi memiliki kesempatan untuk melakukan shutdown secara normal.

[Documentation]

Dalam demo, VM hanya menggunakan konfigurasi sederhana tanpa operating system. Karena itu, command shutdown mungkin tidak bekerja sebagaimana mestinya.

Dalam kondisi nyata, guest OS diperlukan agar graceful shutdown dapat berjalan sesuai harapan.

---

## 8.5 Force Shutdown with destroy

Jika VM tidak merespons, administrator dapat melakukan forced power off:

```bash
virsh destroy TestMachine
```

**Perhatian:**

Nama `destroy` dapat membingungkan.

Command ini tidak menghapus VM definition.

Command tersebut hanya menghentikan VM secara paksa, seperti memutus aliran listrik pada komputer.

### Perbedaan Shutdown dan Destroy

| Command | Fungsi |
|---|---|
| `virsh shutdown` | Graceful shutdown |
| `virsh destroy` | Forced power off |

VM yang dihentikan dengan `destroy` masih memiliki definition dan dapat dijalankan kembali.

---

# 9. Removing Virtual Machines

## 9.1 Undefining a VM

Untuk menghapus VM definition:

```bash
virsh undefine TestMachine
```

Command ini menghapus domain definition dari virtualization environment.

Namun, file virtual disk atau storage yang terkait tidak otomatis dihapus.

## 9.2 Removing VM and Associated Storage

Jika ingin menghapus definition sekaligus associated storage:

```bash
virsh undefine --remove-all-storage TestMachine
```

**Warning:**

Command ini dapat menghapus storage yang berkaitan dengan VM.

Jangan gunakan pada VM production tanpa memastikan storage yang akan dihapus memang sudah tidak diperlukan.

## 9.3 Verify Removal

Untuk memastikan VM sudah tidak terdaftar:

```bash
virsh list --all
```

## 9.4 Recreating VM

Jika file XML masih tersedia, VM dapat didaftarkan kembali:

```bash
virsh define testmachine.xml
```

### Perbedaan Command

| Command | Dampak |
|---|---|
| `virsh destroy` | Menghentikan VM secara paksa |
| `virsh undefine` | Menghapus VM definition |
| `virsh undefine --remove-all-storage` | Menghapus definition dan associated storage |

Ini merupakan salah satu konsep terpenting dalam materi.

---

# 10. Configuring VM Autostart

## 10.1 Enable Autostart

Ketika physical host melakukan boot, VM biasanya perlu diatur agar otomatis berjalan.

Untuk mengaktifkan autostart:

```bash
virsh autostart TestMachine
```

Dengan konfigurasi ini, VM akan dijadwalkan untuk otomatis berjalan ketika host melakukan boot.

## 10.2 Disable Autostart

Untuk menonaktifkan autostart:

```bash
virsh autostart --disable TestMachine
```

### Kapan Autostart Digunakan?

Contoh:

Sebuah physical server menjalankan beberapa VM:

- VM 01 — Application Server.
- VM 02 — Database Server.
- VM 03 — Monitoring Server.

Administrator dapat mengatur VM tertentu agar otomatis berjalan ketika host dinyalakan.

**Catatan:** Autostart VM bergantung pada konfigurasi dan status virtualization environment pada host.

---

# 11. Inspecting VM Resources

## 11.1 Using virsh dominfo

Untuk melihat informasi VM:

```bash
virsh dominfo TestMachine
```

Contoh informasi:

```text
Id:             3
Name:           TestMachine
UUID:           a10f764d-f147-4878-97d0-d89e7918f34
OS Type:        hvm
State:          running
CPU(s):         2
CPU time:       1.1s
Max memory:     2097152 KiB
Used memory:    2097152 KiB
Persistent:     yes
Autostart:      enable
```

Informasi yang dapat diperiksa:

| Field | Keterangan |
|---|---|
| Id | VM ID |
| Name | Nama VM |
| UUID | Unique identifier |
| OS Type | Jenis virtual machine |
| State | Status VM |
| CPU(s) | Jumlah CPU |
| CPU time | CPU time yang digunakan |
| Max memory | Maximum memory |
| Used memory | Memory yang digunakan |
| Persistent | Status persistent definition |
| Autostart | Status autostart |

---

# 12. Modifying VM Resources

Virtual machine dapat dikonfigurasi ulang sesuai kebutuhan workload.

Materi membahas dua resource utama:

1. vCPU.
2. Memory.

## 12.1 Understanding setvcpus

Untuk mengubah jumlah virtual CPU:

```bash
virsh setvcpus
```

Sebelum menggunakannya, periksa bantuan:

```bash
virsh help setvcpus
```

Sintaks yang ditampilkan:

```text
setvcpus <domain> <count> [--maximum] [--config] [--live]
```

Beberapa option penting:

| Option | Fungsi |
|---|---|
| `--maximum` | Mengatur batas maksimum vCPU untuk boot berikutnya |
| `--config` | Mengubah konfigurasi untuk boot berikutnya |
| `--live` | Mengubah konfigurasi pada VM yang sedang berjalan |
| `--current` | Mengubah konfigurasi yang berlaku saat ini |
| `--guest` | Mengubah CPU state pada guest |
| `--hotpluggable` | Menjadikan penambahan vCPU hot-pluggable |

### A. Mengubah vCPU Secara Persistent

Misalnya ingin mengubah jumlah vCPU dari 1 menjadi 2:

```bash
virsh setvcpus TestMachine 2 --config
```

Perintah tersebut mengubah konfigurasi untuk boot berikutnya.

### B. Mengatasi Maximum vCPU

Jika muncul error bahwa jumlah vCPU yang diminta melebihi maximum yang tersedia, misalnya:

```text
requested vCPUs exceed maximum
```

Atur maximum terlebih dahulu:

```bash
virsh setvcpus TestMachine 2 --config --maximum
```

Kemudian atur jumlah vCPU:

```bash
virsh setvcpus TestMachine 2 --config
```

### C. Restart VM

[Documentation]

Perubahan konfigurasi menggunakan `--config` tidak otomatis mengubah resource pada VM yang sedang berjalan.

Dalam workflow demo, VM dihentikan terlebih dahulu:

```bash
virsh destroy TestMachine
```

Kemudian dijalankan kembali:

```bash
virsh start TestMachine
```

Verifikasi:

```bash
virsh dominfo TestMachine
```

Periksa nilai CPU(s).

---

## 12.2 Modifying Memory Allocation

Materi menggunakan `virsh setmem` untuk mengubah alokasi memory.

Contoh mengatur memory menjadi 2048 MB:

```bash
virsh setmem TestMachine 2048M --config
```

Perintah ini mengatur konfigurasi memory untuk boot berikutnya.

Kemudian VM perlu dihentikan dan dijalankan kembali sesuai workflow dalam demo.

```bash
virsh shutdown TestMachine
```

Jika tidak dapat dihentikan secara graceful dan memang diperlukan:

```bash
virsh destroy TestMachine
```

Jalankan kembali:

```bash
virsh start TestMachine
```

Verifikasi:

```bash
virsh dominfo TestMachine
```

Periksa:

- Max memory.
- Used memory.

Contoh:

```text
CPU(s):         2
Max memory:     2097152 KiB
Used memory:    2097152 KiB
```

---

# 13. Operational Workflow

Berikut alur pengelolaan VM berdasarkan materi.

## Step 1 — Prepare Environment

```bash
sudo apt install virt-manager
```

## Step 2 — Create VM Definition

```bash
mkdir machines
cd machines
vim testmachine.xml
```

Masukkan konfigurasi XML VM.

## Step 3 — Define VM

```bash
virsh define testmachine.xml
```

## Step 4 — Inspect VM

```bash
virsh list --all
virsh dominfo TestMachine
```

## Step 5 — Start VM

```bash
virsh start TestMachine
```

## Step 6 — Configure Autostart

```bash
virsh autostart TestMachine
```

## Step 7 — Modify Resources

```bash
virsh setvcpus TestMachine 2 --config --maximum
virsh setvcpus TestMachine 2 --config
virsh setmem TestMachine 2048M --config
```

## Step 8 — Restart VM

```bash
virsh destroy TestMachine
virsh start TestMachine
```

## Step 9 — Verify Configuration

```bash
virsh dominfo TestMachine
```

---

# 14. Practical DevOps / Cloud Relevance

Materi ini berhubungan langsung dengan pekerjaan:

- Linux System Administrator.
- Infrastructure Engineer.
- Cloud Engineer.
- Virtualization Administrator.
- DevOps Engineer.

Contoh penerapan:

| Situation | Administrator Action |
|---|---|
| Membuat server virtual | Membuat VM definition |
| Menjalankan VM | `virsh start` |
| Memeriksa VM | `virsh list --all` |
| Menghentikan VM | `virsh shutdown` |
| VM tidak responsif | `virsh reset` atau `virsh destroy` sesuai kondisi |
| Mengaktifkan VM saat host boot | `virsh autostart` |
| Menambah CPU | `virsh setvcpus` |
| Menambah RAM | `virsh setmem` |
| Menghapus VM definition | `virsh undefine` |

### Hubungan dengan Cloud Infrastructure

Virtualization merupakan salah satu konsep penting dalam cloud infrastructure.

Contoh hubungan teknologi:

```text
Physical Infrastructure
        |
        v
Virtualization Layer
     QEMU-KVM
        |
        v
Virtual Machines
        |
        v
Operating Systems
        |
        v
Applications
```

Dalam cloud environment, konsep resource allocation pada VM membantu memahami bagaimana CPU dan memory diberikan kepada virtual servers.

---

# 15. Important Commands Cheat Sheet

| Command | Function |
|---|---|
| `sudo apt install virt-manager` | Menginstal virtualization utilities |
| `virsh help` | Melihat bantuan virsh |
| `virsh help setvcpus` | Melihat bantuan setvcpus |
| `virsh define file.xml` | Mendaftarkan VM definition |
| `virsh list` | Melihat VM aktif |
| `virsh list --all` | Melihat seluruh VM |
| `virsh start VM` | Menjalankan VM |
| `virsh reboot VM` | Graceful reboot |
| `virsh reset VM` | Forced reset |
| `virsh shutdown VM` | Graceful shutdown |
| `virsh destroy VM` | Forced power off |
| `virsh undefine VM` | Menghapus VM definition |
| `virsh undefine --remove-all-storage VM` | Menghapus definition dan associated storage |
| `virsh autostart VM` | Mengaktifkan autostart |
| `virsh autostart --disable VM` | Menonaktifkan autostart |
| `virsh dominfo VM` | Melihat informasi VM |
| `virsh setvcpus VM 2 --config` | Mengubah konfigurasi vCPU |
| `virsh setmem VM 2048M --config` | Mengubah konfigurasi memory |

---

# 16. Important Notes

1. QEMU digunakan untuk emulasi virtual computer.
2. KVM memanfaatkan Linux kernel dan hardware virtualization untuk akselerasi.
3. `virsh` merupakan command-line tool untuk mengelola VM.
4. `virsh define` mendaftarkan VM berdasarkan XML, bukan menjalankannya.
5. `virsh list` hanya menampilkan VM aktif secara default.
6. `virsh list --all` menampilkan VM aktif dan inactive.
7. `virsh shutdown` digunakan untuk graceful shutdown.
8. `virsh destroy` hanya menghentikan VM secara paksa, bukan menghapus definition.
9. `virsh undefine` menghapus VM definition.
10. `virsh undefine --remove-all-storage` dapat menghapus associated storage.
11. `virsh autostart` mengatur VM agar otomatis berjalan ketika host boot.
12. `virsh dominfo` digunakan untuk melihat resource dan informasi VM.
13. Perubahan konfigurasi menggunakan `--config` berlaku untuk boot berikutnya.
14. Perubahan vCPU dan memory harus diverifikasi kembali menggunakan `virsh dominfo`.

---

# 17. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi.

### Question 1
Apa perbedaan QEMU dan KVM?

### Question 2
Apa fungsi `virsh`?

### Question 3
Apa fungsi file XML dalam pembuatan VM?

### Question 4
Apa perbedaan `virsh define` dan `virsh start`?

### Question 5
Apa perbedaan `virsh list` dan `virsh list --all`?

### Question 6
Apa perbedaan `virsh shutdown` dan `virsh destroy`?

### Question 7
Apakah `virsh destroy` menghapus VM definition?

### Question 8
Apa perbedaan `virsh undefine` dan `virsh undefine --remove-all-storage`?

### Question 9
Apa fungsi `virsh autostart`?

### Question 10
Apa fungsi `virsh dominfo`?

### Question 11
Apa fungsi option `--config` pada `virsh setvcpus`?

### Question 12
Mengapa konfigurasi vCPU dan memory perlu diverifikasi setelah VM dijalankan kembali?

---

# 18. Self-Study Checklist

## Virtualization Fundamentals

- [ ] Memahami virtualization.
- [ ] Memahami physical server dan virtual machine.
- [ ] Memahami QEMU.
- [ ] Memahami KVM.
- [ ] Memahami fungsi virsh.

## VM Configuration

- [ ] Memahami instalasi virt-manager.
- [ ] Memahami struktur XML.
- [ ] Dapat membuat file XML.
- [ ] Memahami `virsh define`.

## VM Lifecycle

- [ ] Dapat melihat daftar VM.
- [ ] Dapat menjalankan VM.
- [ ] Memahami graceful reboot.
- [ ] Memahami forced reset.
- [ ] Memahami graceful shutdown.
- [ ] Memahami forced power off.
- [ ] Memahami undefine.

## Resource Management

- [ ] Memahami autostart.
- [ ] Dapat melihat informasi VM.
- [ ] Memahami konfigurasi vCPU.
- [ ] Memahami konfigurasi memory.
- [ ] Dapat memverifikasi perubahan resource.

---

# 19. Planned Hands-on Lab

Setelah teori selesai dipelajari, kita akan membuat lab dengan skenario:

**Linux Virtual Machine Lifecycle and Resource Management**

Rencana praktik:

1. Inspect virtualization environment.
2. Install virtualization utilities jika environment mendukung.
3. Create VM directory.
4. Create VM XML configuration.
5. Define virtual machine.
6. Inspect VM using virsh.
7. Start and inspect VM.
8. Practice reboot and reset concepts.
9. Practice graceful shutdown and forced power off.
10. Configure VM autostart.
11. Inspect VM resource allocation.
12. Modify vCPU allocation.
13. Modify memory allocation.
14. Verify configuration changes.
15. Practice safe VM cleanup.

**Lab safety:**

- Kita akan menggunakan VM khusus latihan.
- Tidak akan menghapus VM milik sistem atau pihak lain.
- Tidak akan menggunakan `--remove-all-storage` tanpa memastikan storage memang milik VM lab.
- Jika KodeKloud Playground tidak menyediakan nested virtualization, kita akan melakukan inspeksi dan latihan konfigurasi sesuai kemampuan environment tanpa memaksakan VM berjalan.

---

# 20. Completion Status

**Current Status:** Theory — Ready to Study

**Next Step:** Hands-on Lab

README GitHub belum dibuat. Dokumentasi portfolio akan disusun setelah praktik selesai dan hasil aktual tersedia.

---

# 21. Source Notes

- [Documentation] KodeKloud — Manage and Configure Virtual Machines.
- [Transcript] KodeKloud lesson video transcript.
- [Tambahan] Penjelasan konsep virtualization, VM lifecycle, dan relevansi operasional untuk Linux System Administration, Cloud, dan DevOps.
