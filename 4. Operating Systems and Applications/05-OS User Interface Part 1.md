# Lesson 04 — OS User Interface Part 1

## 1. Tujuan Pembelajaran

Setelah mempelajari materi ini, kita diharapkan mampu:
- Memahami bagaimana OS menerima dan meneruskan input pengguna ke aplikasi.
- Menjelaskan perbedaan Graphical User Interface (GUI) dan Command Line Interface (CLI).
- Memahami peran shell dalam menjalankan perintah melalui CLI.
- Menjelaskan application lifecycle: install, launch, run, quit, dan uninstall.
- Memahami bagaimana OS mengelola aplikasi dan sumber daya.

## 2. Peran Sistem Operasi dalam Interaksi Pengguna

Pengguna dapat berinteraksi dengan perangkat melalui touch/gesture, keyboard, mouse atau pointer, voice dictation, controller, stylus, dan accessibility features.

Sistem operasi menjadi penghubung antara input pengguna dan perilaku aplikasi. OS menerima berbagai bentuk input, menerjemahkannya menjadi tindakan yang dapat diproses aplikasi, lalu mengatur respons perangkat melalui tampilan visual, suara, atau getaran.

Selain itu, OS menegakkan permission, mengelola sumber daya, serta menjaga sistem tetap stabil dan responsif.

## 3. GUI vs CLI

GUI dan CLI merupakan dua model utama untuk berinteraksi dengan sistem operasi. Keduanya memberikan instruksi kepada OS dengan cara berbeda.

### 3.1 Graphical User Interface (GUI)

GUI adalah antarmuka grafis yang menggunakan elemen visual seperti icon, window, menu, dan touch gesture. Pengguna dapat mengeklik, mengetuk, menggeser, atau memindahkan objek pada layar.

Karakteristik GUI:
- Visual dan intuitif.
- Mudah dipelajari dan digunakan.
- Cocok untuk menemukan fitur dan pekerjaan interaktif sehari-hari.
- Mendukung interaksi berbasis sentuhan.

Contoh: membuka browser, memindahkan file ke Trash, atau mengubah pengaturan melalui menu.

### 3.2 Command Line Interface (CLI)

CLI adalah antarmuka berbasis teks. Pengguna mengetikkan instruksi secara langsung melalui terminal. CLI berguna untuk pekerjaan yang membutuhkan ketepatan, pengulangan, dan otomatisasi.

Contoh membuat lima file sekaligus:

```bash
# Membuat 5 file catatan dengan isi awal
for i in {1..5}; do
  echo "TODO: Add content for note_$i" > "note_$i.txt"
done
```

### 3.3 Shell dan Terminal

Di dalam terminal terdapat program bernama **shell**. Shell membaca perintah yang diketik pengguna dan meneruskannya kepada sistem operasi untuk dijalankan.

| Sistem operasi | Shell yang disebutkan dalam materi |
|---|---|
| Windows | PowerShell |
| Linux | Bash |
| macOS | Bash atau Z Shell (zsh) |

Contoh prompt CLI:

```text
user@hostname: $
```

CLI memiliki sejarah dari teletype (TTY) dan terminal lama. GUI dan CLI bukan sistem operasi yang berbeda; keduanya merupakan cara berbeda untuk menggunakan OS yang sama.

### 3.4 Perbandingan GUI, CLI, dan Shell

| Aspek | GUI | CLI | Shell |
|---|---|---|---|
| Bentuk interaksi | Visual | Perintah teks | Program penginterpretasi perintah |
| Cara penggunaan | Klik, tap, drag, gesture | Mengetik instruksi di terminal | Membaca dan meneruskan perintah |
| Kegunaan | Kemudahan dan discoverability | Presisi, operasi massal, otomatisasi | Menjalankan perintah dan scripting |
| Contoh | Membuka browser | Membuat banyak file dengan loop | Bash, zsh, PowerShell |

Gunakan GUI untuk kemudahan visual dan pekerjaan interaktif. Gunakan CLI untuk instruksi presisi, operasi berulang, scripting, dan otomatisasi. Keduanya dapat digunakan bersama.

## 4. Application Lifecycle

Sistem operasi mengelola siklus hidup aplikasi dari instalasi hingga penghapusan. OS mengatur file aplikasi, permission, penggunaan sumber daya, dan status aplikasi.

```text
Install → Launch → Run → Quit → Uninstall
```

### 4.1 Installing Applications

Cara instalasi berbeda sesuai platform:

| Platform | Cara instalasi |
|---|---|
| Android/iOS | App store |
| Windows/macOS/Linux | Installer, system store, atau package manager |
| macOS/Linux | Contoh package manager: Homebrew |

Contoh instalasi `htop` menggunakan Homebrew:

```bash
brew install htop
```

Saat aplikasi diinstal, OS menempatkan file, mengatur permission, mendaftarkan aplikasi, dan menyimpan metadata agar aplikasi dapat diperbarui atau dihapus nantinya.

### 4.2 Launching Applications

Aplikasi dapat dijalankan dengan mengetuk icon, memilih aplikasi dari menu, atau menjalankannya melalui terminal. Ketika pengguna membuka file, OS dapat menggunakan **file association** untuk menentukan aplikasi yang tepat untuk menangani file tersebut.

Contoh menjalankan `htop`:

```bash
htop
```

### 4.3 Running Applications

Ketika aplikasi berjalan, OS mengelola:
- Memory management.
- CPU scheduling.
- Resource limits.

Aplikasi foreground biasanya memperoleh prioritas scheduling lebih tinggi. Aplikasi background dapat dijeda, dibatasi, atau dikurangi penggunaan sumber dayanya. Beberapa layanan background tetap dapat berjalan, misalnya download, sinkronisasi, dan pemutaran musik.

### 4.4 Memantau Aplikasi dengan htop

Materi menggunakan `htop` sebagai contoh terminal-based system monitor. `htop` menampilkan informasi seperti:
- Penggunaan CPU dan memori.
- Load average.
- Jumlah task dan thread.
- PID, user, status proses, dan command.

Jalankan dengan:

```bash
htop
```

Informasi tersebut membantu pengguna melihat proses yang sedang berjalan dan penggunaan sumber daya sistem.

### 4.5 Quit, Minimize, dan Switching Applications

Menutup aplikasi sepenuhnya berbeda dengan sekadar berpindah aplikasi atau menyembunyikan jendela.

| Tindakan | Perilaku umum |
|---|---|
| Quit atau menutup aplikasi sepenuhnya | Mengakhiri aplikasi sehingga OS dapat mengambil kembali sumber dayanya |
| Swiping aplikasi dari app switcher | Umumnya menghentikan aplikasi sesuai mekanisme platform |
| Minimize | Biasanya hanya menyembunyikan jendela |
| Switching aplikasi | Tidak selalu menghentikan aplikasi sebelumnya |

Pada perangkat mobile, aplikasi sering dijeda dan dapat dilanjutkan kembali. OS mengatur transisi lifecycle serta membersihkan sumber daya ketika diperlukan.

**Penting:** menutup jendela atau berpindah aplikasi tidak selalu berarti proses aplikasi telah berhenti. Perilakunya bergantung pada sistem operasi dan mekanisme pengelolaan aplikasi.

### 4.6 Uninstalling Applications

- **Mobile:** tekan dan tahan icon aplikasi, kemudian pilih opsi remove.
- **Desktop:** gunakan uninstaller, pindahkan aplikasi ke Trash/Recycle Bin, atau hapus melalui package manager.

Walaupun langkah yang terlihat oleh pengguna berbeda, OS tetap bertanggung jawab menjalankan proses penghapusan aplikasi.

## 5. Ringkasan Materi

| Konsep | Inti pembahasan |
|---|---|
| OS sebagai penghubung | Menerima input pengguna dan meneruskannya ke aplikasi |
| GUI | Antarmuka visual yang intuitif |
| CLI | Antarmuka teks yang presisi dan mendukung otomatisasi |
| Shell | Membaca dan menginterpretasikan perintah pengguna |
| Application lifecycle | Install, launch, run, quit, dan uninstall |
| Resource management | OS mengelola CPU, memori, dan batas sumber daya aplikasi |
| File association | OS memilih aplikasi yang sesuai untuk membuka file |

## 6. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan penerapan praktis konsep materi pada pekerjaan DevOps, Cloud, dan SRE.

| Konsep materi | Relevansi praktis |
|---|---|
| CLI dan shell | Menjalankan perintah Linux, membuat Bash script, dan mengotomatisasi administrasi |
| GUI vs CLI | Memilih cara interaksi yang tepat; CLI umum digunakan pada server dan lingkungan cloud |
| Application lifecycle | Memahami instalasi, menjalankan, menghentikan, dan menghapus aplikasi atau tool |
| Package manager | Memasang tool operasional seperti `htop` pada sistem yang didukung |
| Resource management | Memahami pembagian CPU dan memori kepada proses |
| `htop` | Memeriksa proses dan penggunaan CPU/memori saat troubleshooting |
| File association | Memahami bagaimana OS menentukan aplikasi untuk membuka jenis file tertentu |

Dalam pekerjaan DevOps dan SRE, kemampuan menggunakan CLI dan shell penting karena banyak aktivitas server, scripting, deployment, dan troubleshooting dilakukan melalui terminal.

## 7. Poin yang Wajib Diingat

1. OS menjadi penghubung antara input pengguna dan aplikasi.
2. Input dapat berasal dari keyboard, mouse, touch, voice, controller, stylus, dan accessibility features.
3. GUI menggunakan elemen visual, sedangkan CLI menggunakan perintah teks.
4. GUI dan CLI merupakan dua cara berinteraksi dengan OS yang sama.
5. Shell membaca dan menginterpretasikan perintah melalui terminal.
6. Bash, zsh, dan PowerShell merupakan contoh shell.
7. OS mengelola application lifecycle: install, launch, run, quit, dan uninstall.
8. OS mengelola CPU, memori, dan resource limits ketika aplikasi berjalan.
9. Minimize atau berpindah aplikasi tidak selalu menghentikan proses aplikasi.
10. `htop` dapat digunakan untuk melihat proses dan penggunaan sumber daya sistem.

## 8. Knowledge Check

1. Apa peran OS dalam interaksi antara pengguna dan aplikasi?
2. Apa perbedaan utama GUI dan CLI?
3. Apa fungsi shell di dalam terminal?
4. Sebutkan tiga contoh shell yang disebutkan dalam materi.
5. Mengapa CLI cocok untuk pekerjaan berulang dan otomatisasi?
6. Apa yang dimaksud dengan file association?
7. Sebutkan lima tahapan application lifecycle.
8. Apa saja sumber daya yang dikelola OS ketika aplikasi berjalan?
9. Apa perbedaan quit dengan minimize atau switching aplikasi?
10. Informasi apa saja yang dapat diamati menggunakan `htop`?

## 9. Kunci Jawaban

1. OS menerima input pengguna, meneruskannya ke aplikasi, mengatur respons perangkat, menegakkan permission, dan mengelola sumber daya.
2. GUI menggunakan elemen visual seperti icon dan window; CLI menggunakan instruksi berbasis teks.
3. Shell membaca perintah pengguna dan meneruskannya kepada OS untuk dijalankan.
4. PowerShell, Bash, dan Z Shell (zsh).
5. Karena perintah dapat dijalankan secara presisi, diulang, dan digabungkan dalam script untuk otomatisasi.
6. Mekanisme OS untuk memilih aplikasi yang sesuai ketika pengguna membuka suatu file.
7. Install, launch, run, quit, dan uninstall.
8. Memori, penjadwalan CPU, dan batas sumber daya.
9. Quit mengakhiri aplikasi, sedangkan minimize atau switching biasanya hanya menyembunyikan atau meninggalkan aplikasi; OS dapat tetap menjalankannya, menjedanya, atau mengakhirinya sesuai kebutuhan.
10. Penggunaan CPU dan memori, load average, jumlah task/thread, serta detail proses seperti PID, user, status, dan command.

## 10. Referensi

Referensi yang dicantumkan dalam dokumentasi KodeKloud:
- [Graphical User Interface Concepts](https://en.wikipedia.org/wiki/Graphical_user_interface) — konsep antarmuka grafis.
- [Command Line Interface](https://en.wikipedia.org/wiki/Command-line_interface) — konsep antarmuka baris perintah.
- [Homebrew](https://brew.sh) — package manager yang digunakan sebagai contoh instalasi.
- [htop](https://htop.dev) — terminal-based system monitor.

Materi utama: KodeKloud — *Operating Systems and Applications*, Lesson: **OS User Interface Part 1**.

---

**Selesai — Lesson 04: OS User Interface Part 1.**
