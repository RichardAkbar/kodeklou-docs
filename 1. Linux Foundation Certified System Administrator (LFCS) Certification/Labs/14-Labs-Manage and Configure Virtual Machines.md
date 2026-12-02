
# LFCS Hands-on Lab
# Manage and Configure Virtual Machines

## 1. Lab Information

| Detail | Description |
|---|---|
| Course | Linux Foundation Certified System Administrator (LFCS) |
| Module | Manage and Configure Virtual Machines |
| Category | Linux System Administration |
| Level | Beginner – Intermediate |
| Environment | Ubuntu Linux / KodeKloud Playground |
| Main Tools | QEMU, KVM, virsh, virt-manager |
| Estimated Duration | 90–120 minutes |
| Lab Type | Hands-on, Configuration, VM Lifecycle Management |

---

## 2. Lab Scenario

Kamu bekerja sebagai Junior Linux System Administrator di sebuah perusahaan yang menggunakan Linux server sebagai virtualization host.

Tim infrastructure meminta kamu menyiapkan sebuah virtual machine bernama `TestMachine`.

VM tersebut memiliki spesifikasi awal:

| Resource | Initial Configuration |
|---|---|
| VM Name | TestMachine |
| Virtualization | QEMU |
| Architecture | x86_64 |
| Memory | 1 GiB |
| vCPU | 1 |
| VM Definition | XML |

Setelah VM berhasil didaftarkan, kamu diminta melakukan beberapa pekerjaan:

1. Memeriksa virtualization host.
2. Memastikan `virsh` tersedia.
3. Membuat VM XML configuration.
4. Mendaftarkan VM.
5. Memeriksa daftar VM.
6. Memahami VM lifecycle.
7. Mengatur autostart.
8. Memeriksa resource allocation.
9. Mengubah konfigurasi vCPU.
10. Mengubah konfigurasi memory.
11. Memverifikasi konfigurasi.
12. Melakukan cleanup VM lab.

---

## 3. Lab Objectives

Setelah menyelesaikan lab, kamu diharapkan mampu:

- Mengidentifikasi virtualization environment.
- Memeriksa dukungan KVM.
- Memahami QEMU dan KVM.
- Menggunakan command `virsh`.
- Membuat XML configuration.
- Mendaftarkan VM menggunakan `virsh define`.
- Melihat VM menggunakan `virsh list`.
- Mengelola VM lifecycle.
- Mengatur VM autostart.
- Memeriksa VM resource menggunakan `virsh dominfo`.
- Mengubah vCPU dan memory.
- Menghapus VM definition dengan aman.

---

## 4. Lab Architecture

```text
                Physical Host
                      |
                      v
                 Linux Kernel
                      |
                      v
                   KVM
                      |
                      v
                    QEMU
                      |
                      v
                Virtual Machine
                  TestMachine
                      |
              +-------+-------+
              |               |
              v               v
            vCPU            Memory
              1              1 GiB
```

Catatan: diagram menggambarkan konsep arsitektur yang dipelajari. Dukungan KVM dan QEMU harus diperiksa pada environment aktual.

---

## 5. Prerequisites

Pastikan:

- Memiliki akses terminal Linux.
- Memiliki akses sudo.
- Menggunakan environment yang mendukung systemd jika ingin mengelola service.
- Memiliki storage dan resource yang cukup.
- Host mendukung hardware virtualization atau nested virtualization.

Jangan mengasumsikan semua KodeKloud Playground menyediakan nested virtualization.

---

# TASK 1 — Inspect Virtualization Host

## Objective

Mengidentifikasi sistem operasi, kernel, CPU architecture, dan dukungan hardware virtualization.

## Step 1 — Periksa user

```bash
whoami
```

## Step 2 — Periksa hostname

```bash
hostname
```

## Step 3 — Periksa operating system

```bash
cat /etc/os-release
```

## Step 4 — Periksa kernel

```bash
uname -r
```

## Step 5 — Periksa CPU architecture

```bash
uname -m
```

## Step 6 — Periksa CPU information

```bash
lscpu
```

## Step 7 — Periksa virtualization flags

```bash
grep -E -o 'vmx|svm' /proc/cpuinfo | sort -u
```

Keterangan:

- `vmx` menunjukkan Intel VT-x.
- `svm` menunjukkan AMD-V.
- Tidak muncul output bukan bukti mutlak bahwa host tidak mendukung virtualization. Bisa jadi fitur tidak diekspos ke guest environment.

## Step 8 — Periksa KVM device

```bash
ls -l /dev/kvm
```

## Verification

Catat:

- Linux distribution.
- Kernel version.
- CPU architecture.
- CPU virtualization flags.
- Keberadaan `/dev/kvm`.

## Expected Output

Contoh:

```text
x86_64
vmx
crw-rw---- 1 root kvm ... /dev/kvm
```

Output dapat berbeda.

## Checkpoint

- [ ] OS berhasil diperiksa.
- [ ] Kernel berhasil diperiksa.
- [ ] CPU architecture berhasil diperiksa.
- [ ] Virtualization flags diperiksa.
- [ ] `/dev/kvm` diperiksa.

---

# TASK 2 — Inspect Virtualization Utilities

## Objective

Memastikan apakah QEMU, KVM, dan virsh sudah tersedia.

## Step 1 — Periksa virsh

```bash
which virsh
```

## Step 2 — Periksa QEMU

```bash
which qemu-system-x86_64
```

## Step 3 — Periksa KVM

```bash
which kvm
```

## Step 4 — Periksa package virt-manager

```bash
dpkg -l | grep virt-manager
```

## Step 5 — Periksa virsh version

Jika tersedia:

```bash
virsh --version
```

## Step 6 — Periksa virtualization connection

Jika `virsh` tersedia:

```bash
virsh uri
```

Kemudian:

```bash
virsh list --all
```

## Verification

Buat catatan:

| Utility | Available? |
|---|---|
| virsh | Yes / No |
| QEMU | Yes / No |
| KVM | Yes / No |
| virt-manager | Yes / No |
| /dev/kvm | Yes / No |

## Important

Jangan langsung menginstal package jika environment belum mendukung virtualization.

Jika `/dev/kvm` tidak tersedia, kita perlu mengidentifikasi keterbatasan host terlebih dahulu.

## Checkpoint

- [ ] Memeriksa virsh.
- [ ] Memeriksa QEMU.
- [ ] Memeriksa KVM.
- [ ] Memeriksa virt-manager.
- [ ] Memeriksa koneksi virsh.

---

# TASK 3 — Install Virtualization Utilities

## Objective

Menginstal package yang digunakan dalam materi.

## Prerequisite

Lanjutkan task ini hanya jika:

- Environment mendukung instalasi package.
- Kamu memiliki akses sudo.
- Instalasi package diperbolehkan pada playground.
- Kamu sudah memeriksa ketersediaan disk.

## Step 1 — Update package index

```bash
sudo apt update
```

## Step 2 — Install virt-manager

```bash
sudo apt install virt-manager
```

## Step 3 — Periksa virsh

```bash
which virsh
```

## Step 4 — Periksa QEMU

```bash
which qemu-system-x86_64
```

## Step 5 — Periksa versi virsh

```bash
virsh --version
```

## Verification

Pastikan package terinstal dan utility tersedia.

## Expected Output

Contoh:

```text
/usr/bin/virsh
```

Path aktual dapat berbeda.

## Important

Instalasi `virt-manager` tidak otomatis menjamin VM dapat dijalankan. Dukungan virtualization host tetap harus tersedia.

## Checkpoint

- [ ] Package berhasil diinstal atau sudah tersedia.
- [ ] virsh tersedia.
- [ ] QEMU tersedia.
- [ ] Environment siap untuk pemeriksaan berikutnya.

---

# TASK 4 — Create VM Working Directory

## Objective

Membuat direktori untuk menyimpan konfigurasi VM.

## Step 1 — Kembali ke home directory

```bash
cd ~
```

## Step 2 — Buat direktori lab

```bash
mkdir -p machines
```

## Step 3 — Masuk ke direktori

```bash
cd machines
```

## Step 4 — Periksa lokasi

```bash
pwd
```

## Step 5 — Periksa isi direktori

```bash
ls -la
```

## Expected Output

```text
/home/USER/machines
```

## Checkpoint

- [ ] Direktori machines berhasil dibuat.
- [ ] Berhasil masuk ke direktori.
- [ ] Lokasi direktori berhasil diperiksa.

---

# TASK 5 — Create VM XML Configuration

## Objective

Membuat konfigurasi virtual machine menggunakan XML.

## Step 1 — Buat file XML

```bash
vim testmachine.xml
```

Jika vim tidak tersedia, gunakan editor lain seperti nano.

## Step 2 — Masukkan konfigurasi berikut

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

## Step 3 — Simpan file

Jika menggunakan Vim:

1. Tekan `Esc`.
2. Ketik `:wq`.
3. Tekan `Enter`.

## Step 4 — Periksa isi file

```bash
cat testmachine.xml
```

## Step 5 — Periksa file

```bash
ls -l testmachine.xml
```

## Step 6 — Periksa XML syntax

Jika `xmllint` tersedia:

```bash
xmllint --noout testmachine.xml
```

Jika command belum tersedia, jangan menginstal package tambahan tanpa kebutuhan. Periksa isi XML secara manual.

## XML Configuration Explanation

| Element | Value | Description |
|---|---|---|
| domain type | qemu | Domain virtualization type |
| name | TestMachine | VM name |
| memory | 1 GiB | VM memory |
| vcpu | 1 | Virtual CPU count |
| arch | x86_64 | CPU architecture |
| hvm | Hardware Virtual Machine | VM operating mode |

## Verification

Pastikan file XML:

- Memiliki nama VM yang benar.
- Memiliki memory 1 GiB.
- Memiliki 1 vCPU.
- Menggunakan arsitektur x86_64.

## Checkpoint

- [ ] File XML berhasil dibuat.
- [ ] Konfigurasi XML sesuai.
- [ ] XML berhasil diperiksa.

---

# TASK 6 — Define Virtual Machine

## Objective

Mendaftarkan VM berdasarkan file XML.

## Prerequisite

Pastikan:

- `virsh` tersedia.
- Virtualization connection dapat diakses.
- XML sudah dibuat.
- VM dengan nama TestMachine belum terdaftar.

## Step 1 — Periksa daftar VM

```bash
virsh list --all
```

## Step 2 — Define VM

```bash
virsh define testmachine.xml
```

## Expected Output

```text
Domain 'TestMachine' defined from testmachine.xml
```

## Step 3 — Periksa daftar VM

```bash
virsh list --all
```

## Step 4 — Periksa informasi VM

```bash
virsh dominfo TestMachine
```

## Verification

Pastikan:

- VM berhasil didaftarkan.
- Nama VM adalah TestMachine.
- VM muncul pada `virsh list --all`.

## Important Concept

`virsh define` hanya mendaftarkan VM definition.

Command tersebut tidak otomatis menjalankan VM.

## Checkpoint

- [ ] VM berhasil didefinisikan.
- [ ] VM terlihat pada daftar.
- [ ] Informasi VM berhasil diperiksa.

---

# TASK 7 — Inspect VM Lifecycle

## Objective

Memahami status VM dan perbedaan command untuk mengelola VM lifecycle.

## Step 1 — Lihat semua VM

```bash
virsh list --all
```

## Step 2 — Lihat VM aktif

```bash
virsh list
```

## Step 3 — Periksa status VM

```bash
virsh dominfo TestMachine
```

## Analysis

Identifikasi kondisi VM:

- Running.
- Shut off.
- Defined.
- Active atau inactive.

## Step 4 — Lihat bantuan virsh

```bash
virsh help
```

## Step 5 — Lihat bantuan start

```bash
virsh help start
```

## Step 6 — Lihat bantuan shutdown

```bash
virsh help shutdown
```

## Checkpoint

- [ ] Memahami perbedaan list dan list --all.
- [ ] Memahami status VM.
- [ ] Memahami fungsi virsh help.

---

# TASK 8 — Start Virtual Machine

## Objective

Menjalankan VM yang telah didaftarkan.

## Prerequisite

Lanjutkan hanya jika host mendukung virtualization dan VM dapat dijalankan.

**Catatan:** XML sederhana dari materi belum mendefinisikan disk dan operating system. Karena itu, keberhasilan menjalankan domain tidak berarti kita sudah memiliki guest OS yang dapat digunakan.

## Step 1 — Start VM

```bash
virsh start TestMachine
```

## Step 2 — Periksa VM aktif

```bash
virsh list
```

## Step 3 — Periksa detail VM

```bash
virsh dominfo TestMachine
```

## Expected Output

```text
Name:     TestMachine
State:    running
CPU(s):   1
```

Output aktual dapat berbeda.

## Checkpoint

- [ ] VM berhasil dijalankan atau keterbatasan environment berhasil diidentifikasi.
- [ ] Status VM diperiksa.
- [ ] Informasi VM diperiksa.

---

# TASK 9 — Practice VM Lifecycle Commands

## Objective

Memahami perbedaan graceful shutdown, reboot, reset, dan forced power off.

## Important Safety

Task ini hanya dilakukan pada TestMachine milik lab.

Jangan menjalankan command ini pada VM milik sistem atau pengguna lain.

## Step 1 — Periksa status

```bash
virsh dominfo TestMachine
```

## Step 2 — Pelajari graceful reboot

```bash
virsh help reboot
```

Command praktik jika VM running:

```bash
virsh reboot TestMachine
```

## Step 3 — Periksa status

```bash
virsh list --all
```

## Step 4 — Pelajari reset

```bash
virsh help reset
```

Command praktik jika VM running:

```bash
virsh reset TestMachine
```

## Step 5 — Periksa kembali status

```bash
virsh list --all
```

## Step 6 — Graceful shutdown

```bash
virsh shutdown TestMachine
```

## Step 7 — Verifikasi

```bash
virsh list --all
```

## Step 8 — Jika VM masih berjalan dan tidak dapat dihentikan

Untuk VM lab yang memang tidak memiliki guest OS dan tidak merespons shutdown, gunakan:

```bash
virsh destroy TestMachine
```

## Important Concept

| Command | Function |
|---|---|
| reboot | Graceful reboot |
| reset | Forced reset |
| shutdown | Graceful shutdown |
| destroy | Forced power off |

`destroy` tidak menghapus VM definition.

## Checkpoint

- [ ] Memahami reboot.
- [ ] Memahami reset.
- [ ] Memahami shutdown.
- [ ] Memahami destroy.
- [ ] Memahami perbedaan graceful dan forced operation.

---

# TASK 10 — Configure VM Autostart

## Objective

Mengatur VM agar otomatis berjalan ketika host melakukan boot.

## Step 1 — Pastikan VM terdaftar

```bash
virsh list --all
```

## Step 2 — Aktifkan autostart

```bash
virsh autostart TestMachine
```

## Step 3 — Periksa konfigurasi

```bash
virsh dominfo TestMachine
```

Periksa bagian:

```text
Autostart: enable
```

## Step 4 — Nonaktifkan autostart

```bash
virsh autostart --disable TestMachine
```

## Step 5 — Verifikasi kembali

```bash
virsh dominfo TestMachine
```

## Expected Result

Autostart berubah menjadi disabled.

## Checkpoint

- [ ] Autostart berhasil diaktifkan.
- [ ] Status autostart berhasil diperiksa.
- [ ] Autostart berhasil dinonaktifkan.

---

# TASK 11 — Inspect VM Resource Allocation

## Objective

Melihat jumlah vCPU dan memory yang dialokasikan pada VM.

## Step 1 — Periksa informasi VM

```bash
virsh dominfo TestMachine
```

## Step 2 — Periksa vCPU

```bash
virsh vcpucount TestMachine
```

Jika command tersebut tersedia pada versi virsh yang digunakan.

## Step 3 — Lihat bantuan setvcpus

```bash
virsh help setvcpus
```

## Step 4 — Catat konfigurasi awal

| Resource | Initial Value |
|---|---|
| vCPU | 1 |
| Memory | 1 GiB |

## Verification

Pastikan kamu mengetahui:

- Jumlah vCPU.
- Maximum memory.
- Used memory.
- Status VM.

## Checkpoint

- [ ] Berhasil menjalankan dominfo.
- [ ] Memahami informasi resource.
- [ ] Mencatat konfigurasi awal.

---

# TASK 12 — Modify vCPU Allocation

## Objective

Mengubah konfigurasi vCPU dari 1 menjadi 2.

## Prerequisite

Pastikan VM lab terdaftar dan host memiliki resource yang cukup.

Jika VM sedang berjalan, perubahan `--config` akan berlaku untuk konfigurasi boot berikutnya.

## Step 1 — Periksa konfigurasi awal

```bash
virsh dominfo TestMachine
```

## Step 2 — Periksa bantuan

```bash
virsh help setvcpus
```

## Step 3 — Atur maximum vCPU

```bash
virsh setvcpus TestMachine 2 --config --maximum
```

## Step 4 — Atur vCPU menjadi 2

```bash
virsh setvcpus TestMachine 2 --config
```

## Step 5 — Periksa konfigurasi

```bash
virsh dominfo TestMachine
```

## Step 6 — Restart VM jika diperlukan

Jika VM running, hentikan VM lab sesuai prosedur:

```bash
virsh shutdown TestMachine
```

Periksa:

```bash
virsh list --all
```

Jika VM tidak merespons graceful shutdown dan memang perlu dihentikan:

```bash
virsh destroy TestMachine
```

Kemudian jalankan kembali:

```bash
virsh start TestMachine
```

## Step 7 — Verifikasi konfigurasi

```bash
virsh dominfo TestMachine
```

## Expected Output

```text
CPU(s): 2
```

Nilai aktual harus diverifikasi dari output host.

## Important

Jika host tidak menyediakan dua vCPU atau command gagal, jangan memaksakan perubahan. Catat error dan periksa maximum vCPU yang diizinkan.

## Checkpoint

- [ ] Maximum vCPU diperiksa.
- [ ] Konfigurasi vCPU diubah.
- [ ] VM dijalankan kembali jika diperlukan.
- [ ] Hasil perubahan diverifikasi.

---

# TASK 13 — Modify Memory Allocation

## Objective

Mengubah memory VM dari 1 GiB menjadi 2048 MB sesuai contoh materi.

## Step 1 — Periksa konfigurasi awal

```bash
virsh dominfo TestMachine
```

## Step 2 — Ubah memory allocation

```bash
virsh setmem TestMachine 2048M --config
```

## Step 3 — Periksa konfigurasi

```bash
virsh dominfo TestMachine
```

## Step 4 — Restart VM lab jika diperlukan

```bash
virsh shutdown TestMachine
```

Periksa:

```bash
virsh list --all
```

Jika VM tidak dapat shutdown secara graceful:

```bash
virsh destroy TestMachine
```

Start kembali:

```bash
virsh start TestMachine
```

## Step 5 — Verifikasi

```bash
virsh dominfo TestMachine
```

Perhatikan:

- Max memory.
- Used memory.

## Expected Output

Contoh:

```text
Max memory: 2097152 KiB
```

Angka dapat berbeda tergantung konfigurasi dan versi libvirt.

## Important

Jangan mengalokasikan memory melebihi kemampuan host.

Jika perubahan gagal, periksa batas maximum memory dan resource host.

## Checkpoint

- [ ] Memory berhasil diubah atau error berhasil dianalisis.
- [ ] VM dijalankan kembali jika diperlukan.
- [ ] Konfigurasi memory berhasil diperiksa.

---

# TASK 14 — Negative Testing

## Objective

Memahami bagaimana virsh menangani VM yang tidak ditemukan.

## Step 1 — Periksa VM yang tidak ada

```bash
virsh dominfo NonexistentVM
```

## Expected Result

Command akan menghasilkan error karena domain tidak ditemukan.

## Step 2 — Periksa daftar VM

```bash
virsh list --all
```

## Step 3 — Analisis error

Jawab:

1. Mengapa NonexistentVM tidak ditemukan?
2. Bagaimana cara memastikan nama VM yang benar?
3. Mengapa administrator perlu memeriksa daftar VM sebelum melakukan perubahan?

## Checkpoint

- [ ] Negative test berhasil dilakukan.
- [ ] Error dipahami.
- [ ] Cara mengidentifikasi VM yang benar dipahami.

---

# TASK 15 — VM Cleanup

## Objective

Menghapus VM definition yang dibuat selama lab dengan aman.

## Important Safety

Pastikan hanya TestMachine milik lab yang akan dihapus.

Jangan menghapus VM lain.

## Step 1 — Periksa daftar VM

```bash
virsh list --all
```

## Step 2 — Pastikan TestMachine tidak running

Jika running:

```bash
virsh shutdown TestMachine
```

Periksa kembali:

```bash
virsh list --all
```

Jika VM tidak dapat shutdown dan memang diperlukan:

```bash
virsh destroy TestMachine
```

## Step 3 — Hapus VM definition

```bash
virsh undefine TestMachine
```

## Step 4 — Verifikasi

```bash
virsh list --all
```

Pastikan TestMachine tidak lagi muncul.

## Step 5 — Periksa XML file

```bash
ls -l ~/machines/testmachine.xml
```

File XML masih dapat digunakan untuk mendaftarkan VM kembali.

## Important Concept

`virsh undefine` menghapus VM definition, bukan otomatis menghapus file XML yang kamu buat.

Jangan menggunakan `--remove-all-storage` pada lab ini.

## Checkpoint

- [ ] VM sudah dihentikan.
- [ ] VM definition berhasil dihapus.
- [ ] TestMachine tidak muncul lagi.
- [ ] File XML tetap tersedia.

---

# 6. Troubleshooting Cheat Sheet

| Problem | Investigation |
|---|---|
| virsh command not found | Periksa instalasi libvirt utilities |
| /dev/kvm tidak ditemukan | Periksa dukungan host dan nested virtualization |
| Permission denied | Periksa user, sudo, dan akses virtualization |
| Cannot connect to hypervisor | Periksa libvirt connection dan service |
| Domain already exists | Periksa `virsh list --all` |
| Domain not found | Periksa nama VM |
| Requested vCPU exceeds maximum | Periksa dan atur maximum vCPU |
| VM tidak dapat start | Periksa konfigurasi XML dan host capabilities |
| Memory update gagal | Periksa maximum memory dan resource host |

---

# 7. Production Relevance

Virtual machine management merupakan salah satu pekerjaan penting dalam infrastructure administration.

| Production Task | virsh Command |
|---|---|
| Membuat VM definition | `virsh define` |
| Melihat VM | `virsh list --all` |
| Menjalankan VM | `virsh start` |
| Reboot VM | `virsh reboot` |
| Graceful shutdown | `virsh shutdown` |
| Force power off | `virsh destroy` |
| Mengaktifkan autostart | `virsh autostart` |
| Memeriksa resource | `virsh dominfo` |
| Mengubah vCPU | `virsh setvcpus` |
| Mengubah memory | `virsh setmem` |
| Menghapus definition | `virsh undefine` |

## Operational Workflow

```text
Inspect Host
     |
     v
Check Virtualization
     |
     v
Prepare VM XML
     |
     v
Define VM
     |
     v
Start VM
     |
     v
Inspect VM
     |
     v
Configure Resources
     |
     v
Verify Configuration
     |
     v
Cleanup
```

---

# 8. Screenshot Documentation Guide

Simpan screenshot di folder:

```text
screenshots/
```

| No | Filename | Screenshot Content |
|---|---|---|
| 01 | `01-virtualization-host.png` | CPU, architecture, virtualization flags |
| 02 | `02-virtualization-utilities.png` | virsh dan QEMU availability |
| 03 | `03-vm-directory.png` | Direktori machines |
| 04 | `04-vm-xml-configuration.png` | Isi testmachine.xml |
| 05 | `05-define-virtual-machine.png` | Output virsh define |
| 06 | `06-virsh-list-all.png` | Daftar VM |
| 07 | `07-vm-running.png` | VM running |
| 08 | `08-vm-autostart.png` | Informasi autostart |
| 09 | `09-vm-vcpu-update.png` | Perubahan vCPU |
| 10 | `10-vm-memory-update.png` | Perubahan memory |
| 11 | `11-vm-cleanup.png` | Hasil undefine dan verifikasi |

Gunakan screenshot dari hasil praktik aktual.

Jika environment tidak mendukung VM execution, dokumentasikan hasil pemeriksaan host dan error yang ditemukan. Jangan membuat screenshot seolah-olah VM berhasil dijalankan.

---

# 9. Reflection Questions

Jawab setelah menyelesaikan lab.

1. Apa perbedaan QEMU dan KVM?
2. Mengapa virtualization membutuhkan dukungan host?
3. Apa fungsi file XML?
4. Apa perbedaan define dan start?
5. Apa perbedaan list dan list --all?
6. Apa perbedaan shutdown dan destroy?
7. Mengapa destroy tidak sama dengan undefine?
8. Apa fungsi autostart?
9. Bagaimana cara melihat resource VM?
10. Bagaimana cara mengubah vCPU?
11. Bagaimana cara mengubah memory?
12. Mengapa konfigurasi harus diverifikasi setelah perubahan?

---

# 10. Lab Completion Checklist

## Virtualization Environment

- [ ] Task 1 — Inspect Virtualization Host
- [ ] Task 2 — Inspect Virtualization Utilities
- [ ] Task 3 — Install Virtualization Utilities

## VM Configuration

- [ ] Task 4 — Create VM Working Directory
- [ ] Task 5 — Create VM XML Configuration
- [ ] Task 6 — Define Virtual Machine

## VM Lifecycle

- [ ] Task 7 — Inspect VM Lifecycle
- [ ] Task 8 — Start Virtual Machine
- [ ] Task 9 — Practice VM Lifecycle Commands
- [ ] Task 10 — Configure VM Autostart

## Resource Management

- [ ] Task 11 — Inspect VM Resource Allocation
- [ ] Task 12 — Modify vCPU Allocation
- [ ] Task 13 — Modify Memory Allocation

## Finalization

- [ ] Task 14 — Negative Testing
- [ ] Task 15 — VM Cleanup
- [ ] Screenshot documentation completed
- [ ] Reflection questions answered

---

# 11. Lab Status

Status: Not Started

Next Action: Task 1 — Inspect Virtualization Host.

README GitHub belum dibuat. Dokumentasi portfolio akan disusun setelah praktik selesai dan hasil aktual tersedia.
