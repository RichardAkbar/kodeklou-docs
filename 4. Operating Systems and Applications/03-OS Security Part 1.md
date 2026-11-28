# Lesson 04 --- Operating Systems and Applications

## OS Security Part 1

> **Sumber:** KodeKloud --- Operating Systems and Applications, *OS
> Security Part 1* (dokumentasi dan transcript video).\
> **Fokus:** keamanan pada tingkat sistem operasi, user accounts dan
> privileges, file permissions, app permissions dan sandboxing,
> patching, updates, serta prinsip least privilege.

## 1. Tujuan Pembelajaran

Setelah mempelajari lesson ini, kita diharapkan mampu:

-   Memahami peran sistem operasi dalam melindungi perangkat dan data.
-   Membedakan Administrator, Standard User, dan Guest.
-   Memahami hubungan user accounts, file ownership, dan access
    permissions.
-   Mengenali permission pada sistem Unix-like dan Windows ACL.
-   Memahami app permissions dan sandboxing.
-   Menjelaskan prinsip Principle of Least Privilege.
-   Membedakan patch dan update.
-   Memahami bagaimana pembaruan membantu menjaga keamanan sistem.

## 2. Pengantar OS Security

Keamanan sistem operasi bukan hanya tentang password atau lock screen.
OS menyediakan mekanisme untuk memastikan hanya pengguna dan aplikasi
yang berhak yang dapat mengakses sistem serta data.

Sistem operasi bertindak seperti sistem keamanan rumah digital:
memeriksa identitas pengguna, mengatur akses ke file, membatasi
aplikasi, dan membantu melindungi perangkat dari kerentanan.

Perlindungan ini berlaku pada berbagai perangkat, seperti:

-   Smartphone.
-   Tablet.
-   Laptop.
-   Desktop.

### Cakupan materi

Lesson ini berfokus pada kontrol keamanan yang disediakan oleh sistem
operasi:

1.  User access dan file permissions.
2.  Updates dan security patches.
3.  Built-in defenses seperti firewall dan antivirus.
4.  System hardening.

**Catatan:** materi pada bagian ini membahas kontrol keamanan OS.
Pertahanan jaringan secara menyeluruh, fleet management, dan cloud
security merupakan topik terpisah.

## 3. User Accounts and Privileges

Ketika seseorang login ke perangkat, sistem operasi menggunakan akun
untuk mengenali identitas dan menentukan tingkat akses pengguna.

Tidak semua akun memiliki hak akses yang sama.

### 3.1 Jenis User Accounts

  -----------------------------------------------------------------------
  Jenis Akun              Hak Akses Umum          Penggunaan
  ----------------------- ----------------------- -----------------------
  **Administrator /       Menginstal software,    System administrator,
  Root**                  mengubah konfigurasi    setup perangkat, dan
                          sistem, dan mengelola   maintenance tertentu.
                          pengguna lain.          

  **Standard User**       Menjalankan aplikasi,   Penggunaan sehari-hari
                          mengubah pengaturan     untuk mengurangi
                          pribadi, dan membuat    risiko.
                          file dalam profil       
                          pengguna.               

  **Guest**               Akses sangat terbatas   Pengguna sementara atau
                          ke resource bersama.    public kiosk.
  -----------------------------------------------------------------------

### 3.2 Administrator

Administrator memiliki hak akses tinggi atau *elevated privileges*.

Administrator umumnya dapat: - Menginstal dan menghapus software. -
Mengubah konfigurasi sistem. - Mengelola akun pengguna. - Memberikan hak
akses tertentu kepada pengguna lain.

Pada banyak perangkat konsumen, akun pertama dapat dibuat dengan hak
administrator secara default, misalnya pada Windows dan macOS.

### 3.3 Standard User

Standard User dapat menggunakan aplikasi dan mengubah pengaturan
pribadi, tetapi tidak memiliki izin untuk mengubah konfigurasi sistem
secara menyeluruh.

Menggunakan akun standard untuk aktivitas sehari-hari membantu membatasi
dampak kesalahan pengguna atau aplikasi berbahaya.

### 3.4 Guest

Guest memiliki akses yang sangat terbatas, biasanya hanya ke beberapa
resource bersama. Pada beberapa sistem, akun Guest dapat dinonaktifkan
secara default untuk meningkatkan keamanan.

**Poin penting:** jika semua pengguna memiliki hak administrator,
perubahan yang tidak disengaja atau tindakan berbahaya dapat menimbulkan
dampak yang lebih besar.

## 4. User Accounts, File Ownership, and Access Controls

Sistem operasi menghubungkan kepemilikan file dan permission dengan akun
pengguna.

Akun mengidentifikasi siapa pengguna tersebut, sedangkan permission
menentukan tindakan apa yang boleh dilakukan terhadap file atau
direktori.

### 4.1 Unix-like Systems

Pada sistem Unix-like, permission dasar menggunakan tiga kategori:

-   **Owner:** pengguna pemilik file.
-   **Group:** anggota grup yang memiliki akses terhadap file.
-   **Others:** pengguna lain di luar owner dan group.

Permission dasar menggunakan tiga jenis hak akses:

  Permission   Simbol   Fungsi
  ------------ -------- --------------------------------------------
  Read         `r`      Membaca file atau melihat isi direktori.
  Write        `w`      Mengubah file atau isi direktori.
  Execute      `x`      Menjalankan file atau mengakses direktori.

Contoh tampilan permission:

``` bash
-rwxr-xr--
```

Secara umum, permission tersebut berarti: - Owner: read, write,
execute. - Group: read, execute. - Others: read.

### 4.2 Windows Access Control Lists (ACL)

Windows menggunakan **Access Control Lists (ACLs)** untuk menentukan
aturan akses secara lebih terperinci.

ACL memungkinkan sistem menetapkan izin bagi pengguna atau grup tertentu
terhadap objek seperti file dan direktori.

### Perbandingan

  -----------------------------------------------------------------------
  Sistem                              Model Kontrol Akses
  ----------------------------------- -----------------------------------
  Unix-like                           Owner, Group, Others dengan
                                      permission dasar `rwx`.

  Windows                             Access Control Lists (ACLs) dengan
                                      aturan akses yang lebih terperinci.
  -----------------------------------------------------------------------

Kontrol akses ini membantu mencegah pembacaan, perubahan, atau eksekusi
file oleh pihak yang tidak berwenang.

## 5. App Permissions and Sandboxing

Aplikasi tidak otomatis mendapatkan akses ke seluruh data dan perangkat
pada sistem.

Sistem operasi modern dapat meminta persetujuan pengguna sebelum
aplikasi mengakses resource tertentu.

Contohnya: - Aplikasi foto meminta izin mengakses galeri. - Aplikasi
meminta akses kamera. - Aplikasi meminta akses mikrofon.

### 5.1 App Permissions

App permissions menentukan resource atau fitur perangkat yang boleh
digunakan oleh aplikasi.

Pengguna dapat menyetujui atau menolak permintaan akses sesuai
kebutuhan.

### 5.2 Sandboxing

**Sandboxing** adalah mekanisme isolasi aplikasi untuk membatasi akses
aplikasi terhadap bagian lain dari sistem.

Tujuannya adalah mengurangi risiko privasi dan membatasi dampak apabila
aplikasi berperilaku tidak aman.

**Contoh:** aplikasi foto perlu meminta izin sebelum menggunakan kamera
atau mengakses foto pengguna.

## 6. Principle of Least Privilege

**Principle of Least Privilege** adalah prinsip keamanan yang menyatakan
bahwa pengguna atau aplikasi hanya boleh diberikan hak akses minimum
yang diperlukan untuk menyelesaikan tugasnya.

Contoh penerapan:

-   Gunakan Standard User untuk aktivitas sehari-hari.
-   Gunakan Administrator atau root hanya ketika diperlukan.
-   Berikan aplikasi akses hanya terhadap resource yang dibutuhkan.
-   Hindari memberikan hak akses berlebihan kepada pengguna atau proses.

Jika malware atau installer berbahaya dijalankan menggunakan akun
standard, kemampuannya untuk mengubah konfigurasi sistem secara
menyeluruh akan lebih terbatas.

Parental controls pada perangkat merupakan contoh antarmuka yang
menyediakan pembatasan permission dengan prinsip dasar yang serupa.

### Hubungan Least Privilege dengan Risiko

  -----------------------------------------------------------------------
  Kondisi                             Dampak
  ----------------------------------- -----------------------------------
  Semua pengguna memiliki hak         Kesalahan atau kompromi akun dapat
  administrator                       berdampak luas.

  Pengguna sehari-hari memakai akun   Perubahan sistem tanpa izin lebih
  standard                            sulit dilakukan.

  Aplikasi hanya memperoleh           Akses terhadap data dan resource
  permission yang diperlukan          lain menjadi lebih terbatas.
  -----------------------------------------------------------------------

**Poin penting:** least privilege membantu mengurangi *blast radius*,
yaitu luas dampak ketika akun atau aplikasi mengalami kompromi.

## 7. Patches and Updates

Software dapat memiliki bug. Sebagian bug dapat menjadi kerentanan
keamanan (*security vulnerabilities*) yang dapat dimanfaatkan oleh
penyerang.

Vendor merilis patch dan update untuk memperbaiki kelemahan tersebut.

### 7.1 Patch

**Patch** adalah perbaikan kode yang ditujukan untuk memperbaiki masalah
tertentu, misalnya kerentanan keamanan.

### 7.2 Update

**Update** merupakan paket pembaruan yang lebih luas dan dapat mencakup:

-   Security patches.
-   Perbaikan bug.
-   Peningkatan stabilitas.
-   Peningkatan fitur.

### Perbedaan Patch dan Update

  -----------------------------------------------------------------------
  Aspek                   Patch                   Update
  ----------------------- ----------------------- -----------------------
  Fokus                   Perbaikan tertentu.     Pembaruan yang lebih
                                                  luas.

  Isi                     Dapat memperbaiki       Dapat mencakup patch,
                          kerentanan spesifik.    fitur, dan perbaikan
                                                  stabilitas.

  Tujuan                  Menutup kelemahan atau  Menjaga software tetap
                          masalah tertentu.       diperbarui dan
                                                  berfungsi dengan baik.
  -----------------------------------------------------------------------

## 8. Mengapa Updates Penting untuk Keamanan?

Penerapan update secara tepat waktu membantu menjaga tiga properti
keamanan utama.

  -----------------------------------------------------------------------
  Security Property                   Bagaimana Update Membantu
  ----------------------------------- -----------------------------------
  **Integrity**                       Memperbaiki kelemahan yang dapat
                                      memungkinkan perubahan atau
                                      manipulasi sistem tanpa izin.

  **Confidentiality**                 Menutup jalur yang dapat digunakan
                                      penyerang untuk mengambil data
                                      sensitif.

  **Availability**                    Membantu mencegah crash, lockout,
                                      atau ransomware yang dapat membuat
                                      sistem tidak dapat digunakan.
  -----------------------------------------------------------------------

Menunda security patch rutin meningkatkan paparan risiko. Setiap patch
yang terlewat dapat membuat sistem tetap rentan terhadap kelemahan yang
telah diketahui.

### 8.1 Contoh: Browser Vulnerabilities

Browser merupakan salah satu jalur serangan yang umum karena browser
memproses konten yang tidak tepercaya dan menjalankan script.

Ketika kerentanan browser yang serius ditemukan, vendor dapat merilis
patch dalam waktu singkat.

Walaupun catatan pembaruan hanya menampilkan keterangan seperti *bug
fixes and security updates*, pembaruan tersebut dapat berisi perbaikan
penting untuk menutup celah yang berpotensi dimanfaatkan penyerang.

### 8.2 Kapan Update Diterapkan?

-   Terapkan critical security updates dengan segera.
-   Aktifkan automatic updates jika memungkinkan.
-   Dalam lingkungan enterprise, update dapat ditunda untuk pengujian
    kompatibilitas.
-   Hindari menunda security patch tanpa alasan yang jelas.

**Poin penting:** menunda patch berisiko karena penyerang dapat
memanfaatkan kerentanan yang sudah diketahui dan belum diperbaiki.

## 9. Practical Security Best Practices

Berdasarkan materi, praktik dasar untuk meningkatkan keamanan OS
meliputi:

1.  Gunakan akun non-admin atau Standard User untuk pekerjaan
    sehari-hari.
2.  Gunakan hak administrator hanya ketika diperlukan.
3.  Setujui app permissions hanya jika memang dibutuhkan.
4.  Aktifkan automatic updates jika memungkinkan.
5.  Terapkan security patches secara tepat waktu.
6.  Terapkan Principle of Least Privilege untuk pengguna dan aplikasi.
7.  Batasi hak akses agar dampak kompromi tidak meluas.

## 10. Relevansi untuk DevOps, Cloud, dan SRE

Bagian ini merupakan pengaitan konsep lesson dengan praktik kerja, bukan
kutipan langsung dari KodeKloud.

  -----------------------------------------------------------------------
  Konsep                              Kaitan dengan Pekerjaan
  ----------------------------------- -----------------------------------
  User Accounts                       Mengelola akun pengguna pada Linux
                                      server dan sistem infrastruktur.

  Administrator / Root                Mengontrol penggunaan hak akses
                                      tinggi pada server.

  Standard User                       Menjalankan aktivitas rutin dengan
                                      hak akses terbatas.

  File Permissions                    Melindungi file konfigurasi,
                                      script, log, dan data aplikasi.

  Windows ACL                         Memahami kontrol akses pada
                                      lingkungan Windows Server.

  App Permissions                     Memahami pembatasan akses aplikasi
                                      terhadap resource sistem.

  Sandboxing                          Memahami isolasi aplikasi dan
                                      pembatasan dampak aplikasi.

  Least Privilege                     Mengurangi hak akses berlebihan
                                      pada akun dan service.

  Patching                            Menjaga OS dan software server dari
                                      kerentanan yang telah diketahui.

  Updates                             Menjaga keamanan, stabilitas, dan
                                      fungsi sistem.
  -----------------------------------------------------------------------

### Contoh Penerapan dalam Pekerjaan

**DevOps Engineer** - Mengelola akun dan permission pada Linux server. -
Menghindari penggunaan root untuk seluruh aktivitas rutin. - Memastikan
dependency dan software server mendapatkan pembaruan keamanan.

**Cloud Engineer** - Menggunakan prinsip least privilege dalam
pengelolaan akses sistem. - Menjaga OS pada virtual machine tetap
mendapatkan security updates. - Membatasi akses pengguna dan aplikasi
sesuai kebutuhan.

**Site Reliability Engineer (SRE)** - Mengelola patching agar kerentanan
tidak dibiarkan terbuka. - Mempertimbangkan stabilitas dan
kompatibilitas ketika merencanakan update. - Mengurangi risiko gangguan
layanan akibat sistem yang tidak diperbarui.

## 11. Poin yang Wajib Diingat

1.  OS Security melindungi perangkat, akun, aplikasi, dan data.
2.  Administrator memiliki hak akses tinggi untuk mengelola sistem.
3.  Standard User digunakan untuk aktivitas sehari-hari dengan risiko
    lebih rendah.
4.  Guest memiliki akses sangat terbatas.
5.  Unix-like systems menggunakan konsep Owner, Group, dan Others dengan
    permission `rwx`.
6.  Windows menggunakan Access Control Lists (ACLs) untuk aturan akses
    yang lebih terperinci.
7.  App permissions membatasi akses aplikasi terhadap resource
    perangkat.
8.  Sandboxing mengisolasi aplikasi untuk mengurangi risiko.
9.  Principle of Least Privilege memberikan hanya akses minimum yang
    diperlukan.
10. Patch memperbaiki masalah atau kerentanan tertentu.
11. Update dapat mencakup patch, peningkatan fitur, dan perbaikan
    stabilitas.
12. Update membantu menjaga Integrity, Confidentiality, dan
    Availability.
13. Menunda security patches meningkatkan paparan terhadap kerentanan
    yang telah diketahui.

## 12. Knowledge Check

Coba jawab pertanyaan berikut sebelum melihat kunci jawaban.

1.  Apa tujuan utama OS Security?
2.  Apa perbedaan Administrator, Standard User, dan Guest?
3.  Mengapa aktivitas sehari-hari sebaiknya dilakukan menggunakan
    Standard User?
4.  Apa perbedaan user account dan file permissions?
5.  Apa tiga kategori permission pada sistem Unix-like?
6.  Apa fungsi Access Control Lists (ACLs) pada Windows?
7.  Apa yang dimaksud dengan app permissions?
8.  Apa tujuan sandboxing pada aplikasi?
9.  Apa yang dimaksud dengan Principle of Least Privilege?
10. Apa perbedaan Patch dan Update?
11. Bagaimana update membantu menjaga Integrity, Confidentiality, dan
    Availability?
12. Mengapa menunda critical security patches dapat meningkatkan risiko
    keamanan?
13. Mengapa browser sering menjadi salah satu target serangan?

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Kunci jawaban`</strong>`{=html}
```{=html}
</summary>
```
1.  Melindungi perangkat dan data melalui kontrol akses, pembatasan
    aplikasi, serta pembaruan keamanan.
2.  Administrator memiliki hak akses tinggi, Standard User memiliki
    akses untuk aktivitas umum, sedangkan Guest memiliki akses sangat
    terbatas.
3.  Karena akun standard membatasi perubahan sistem yang tidak
    diperlukan dan mengurangi dampak kesalahan atau kompromi.
4.  User account mengidentifikasi pengguna, sedangkan file permissions
    menentukan tindakan yang boleh dilakukan pengguna terhadap file atau
    direktori.
5.  Owner, Group, dan Others, dengan hak dasar read, write, dan execute.
6.  ACL mengatur aturan akses secara lebih terperinci bagi pengguna atau
    grup terhadap objek.
7.  App permissions menentukan resource atau fitur perangkat yang boleh
    diakses aplikasi.
8.  Mengisolasi aplikasi dan membatasi aksesnya untuk mengurangi risiko
    privasi serta dampak perilaku aplikasi yang tidak aman.
9.  Prinsip memberikan hanya hak akses minimum yang diperlukan untuk
    menyelesaikan tugas.
10. Patch adalah perbaikan yang ditujukan pada masalah tertentu,
    sedangkan update merupakan pembaruan lebih luas yang dapat mencakup
    patch, fitur, dan perbaikan stabilitas.
11. Update memperbaiki kelemahan yang dapat menyebabkan manipulasi,
    pencurian data, atau gangguan ketersediaan sistem.
12. Karena penyerang dapat memanfaatkan kerentanan yang sudah diketahui
    tetapi belum diperbaiki.
13. Karena browser memproses konten tidak tepercaya dan menjalankan
    script, sehingga dapat menjadi jalur serangan.

```{=html}
</details>
```
## 13. Referensi

-   KodeKloud --- *Operating Systems and Applications: OS Security Part
    1*.
-   [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
-   [OWASP Top Ten](https://owasp.org/www-project-top-ten/)
-   [Microsoft Security Update
    Guide](https://msrc.microsoft.com/update-guide)

------------------------------------------------------------------------

**Selesai --- OS Security Part 1.**
