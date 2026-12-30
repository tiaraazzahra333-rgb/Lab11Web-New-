
# PRAKTIKUM 11
# AUTENTIKASI DAN MANAJEMEN SESI PHP

### Pengembangan Aplikasi Modular PHP dengan Sistem Registrasi, Login, dan Manajemen Hak Akses

---

## IDENTITAS MAHASISWA

| Keterangan | Data |
|---|---|
| Nama | Tiara Az Zahra |
| NIM | 312510070 |
| Program Studi | Teknik Informatika |
| Universitas | Universitas Pelita Bangsa |
| Mata Kuliah | Pemrograman Web |
| Praktikum | 11 |
| Materi | Autentikasi dan Manajemen Sesi PHP |

---

## 1. PENDAHULUAN

Pada Praktikum 11 ini dilakukan pengembangan lanjutan dari aplikasi modular PHP yang telah dibuat pada Praktikum 10. Pengembangan difokuskan pada penerapan sistem autentikasi dan manajemen sesi agar aplikasi memiliki mekanisme pengelolaan pengguna yang lebih terstruktur dan aman.

Pada praktikum sebelumnya, aplikasi telah memiliki beberapa fitur dasar seperti pengelolaan artikel, kategori, penggunaan class, koneksi database, serta penerapan konsep pemrograman berorientasi objek. Pada praktikum kali ini, aplikasi dikembangkan dengan menambahkan fitur registrasi pengguna, login, logout, dashboard, halaman profil, serta pembatasan akses berdasarkan status login dan hak akses pengguna.

Melalui praktikum ini, saya mempelajari bagaimana PHP mengelola data pengguna, memverifikasi password, menyimpan informasi login menggunakan session, dan membatasi halaman tertentu agar tidak dapat diakses oleh pengguna yang belum melakukan autentikasi.

Pengembangan ini juga memberikan pemahaman bahwa sebuah aplikasi web tidak hanya membutuhkan fitur untuk mengolah data, tetapi juga membutuhkan sistem keamanan untuk mengatur siapa saja yang dapat menggunakan fitur tertentu.

## 2. TUJUAN PRAKTIKUM

Tujuan dari praktikum ini adalah:

1. Memahami konsep autentikasi pengguna menggunakan PHP.
2. Menerapkan fitur registrasi akun baru.
3. Menerapkan proses login dengan verifikasi email dan password.
4. Memahami penggunaan session untuk menyimpan status login pengguna.
5. Menerapkan fitur logout untuk mengakhiri sesi pengguna.
6. Memahami penggunaan password hashing untuk menjaga keamanan password.
7. Membuat halaman dashboard dan profil pengguna.
8. Menerapkan pembatasan akses halaman berdasarkan status login.
9. Memahami penerapan hak akses atau role pengguna.
10. Mengembangkan aplikasi modular PHP dari praktikum sebelumnya tanpa membuat aplikasi baru.

## 3. TEKNOLOGI YANG DIGUNAKAN

Berikut teknologi dan perangkat lunak yang digunakan dalam pengembangan aplikasi:

| Teknologi | Kegunaan |
|---|---|
| PHP 8.0 | Bahasa pemrograman sisi server |
| MySQL/MariaDB | Pengelolaan database |
| XAMPP | Menjalankan Apache dan MySQL |
| phpMyAdmin | Mengelola database |
| HTML | Membuat struktur halaman web |
| CSS | Mengatur tampilan aplikasi |
| Visual Studio Code | Editor kode program |
| Git | Mengelola versi source code |
| GitHub | Menyimpan dan mempublikasikan project |

## 4. FITUR APLIKASI

### 4.1 Registrasi Pengguna

Fitur registrasi digunakan untuk membuat akun baru. Pengguna harus mengisi informasi berupa nama lengkap, email, password, dan konfirmasi password.

Sistem akan memeriksa data yang dimasukkan sebelum menyimpan akun ke database. Password diproses menggunakan mekanisme hashing sehingga tidak disimpan dalam bentuk teks biasa.

### 4.2 Login Pengguna

Fitur login digunakan untuk masuk ke dalam aplikasi menggunakan email dan password yang telah didaftarkan sebelumnya.

Sistem akan mencari akun berdasarkan email, kemudian melakukan pemeriksaan password. Apabila data yang dimasukkan sesuai, pengguna akan diarahkan ke halaman dashboard.

### 4.3 Dashboard

Dashboard merupakan halaman utama yang dapat diakses setelah pengguna berhasil login.

Informasi yang ditampilkan meliputi:
- Nama pengguna.
- Email pengguna.
- Role atau hak akses pengguna.

### 4.4 Profil Pengguna

Halaman profil digunakan untuk menampilkan informasi akun yang sedang digunakan, seperti nama, email, dan role pengguna.

### 4.5 Logout

Fitur logout digunakan untuk mengakhiri sesi pengguna. Setelah logout dilakukan, pengguna tidak lagi memiliki status login dan harus melakukan login kembali untuk mengakses halaman yang dilindungi.

### 4.6 Pembatasan Akses Halaman

Aplikasi menerapkan pembatasan akses pada halaman tertentu. Pengguna yang belum login tidak diperbolehkan membuka halaman yang membutuhkan autentikasi.

Selain itu, terdapat pemeriksaan hak akses berdasarkan role pengguna. Halaman administrator tidak dapat diakses oleh pengguna biasa.

### 4.7 Pengelolaan Artikel dan Kategori

Fitur pengelolaan artikel dan kategori dari praktikum sebelumnya tetap dipertahankan sebagai bagian dari aplikasi modular PHP.

Dengan demikian, pengembangan Praktikum 11 merupakan kelanjutan dari aplikasi sebelumnya, bukan pembuatan aplikasi yang terpisah.

## 5. STRUKTUR DIREKTORI PROJECT

Berikut struktur direktori aplikasi yang digunakan:

```text
lab10_php_oop/
│
├── assets/
│   └── style.css
│
├── class/
│   ├── Auth.php
│   ├── Database.php
│   └── Form.php
│
├── module/
│   ├── admin/
│   │   └── kelola.php
│   │
│   ├── artikel/
│   │   ├── form.php
│   │   ├── hapus.php
│   │   ├── index.php
│   │   ├── tambah.php
│   │   └── ubah.php
│   │
│   ├── auth/
│   │   ├── index.php
│   │   ├── login.php
│   │   ├── logout.php
│   │   └── register.php
│   │
│   ├── dashboard/
│   │   └── index.php
│   │
│   ├── kategori/
│   │   ├── form.php
│   │   ├── hapus.php
│   │   ├── index.php
│   │   ├── tambah.php
│   │   └── ubah.php
│   │
│   └── profil/
│       └── index.php
│
├── screenshot/
│   ├── struktur.png
│   ├── struktur-2.png
│   ├── koneksi.png
│   ├── class-form.png
│   ├── routing.png
│   ├── template.png
│   ├── form.jpeg
│   ├── crud.png
│   ├── crud-tambah.jpeg
│   ├── crud-ubah.png
│   ├── crud-hapus.png
│   └── mobil.png
│
├── template/
│   ├── footer.php
│   ├── header.php
│   └── sidebar.php
│
├── .gitignore
├── .htaccess
├── config.php
├── database.sql
├── database_p11.sql
├── functions.php
├── index.php
└── README.md
```

### Keterangan Struktur Folder

- `assets/`: menyimpan file CSS untuk mengatur tampilan aplikasi.
- `class/`: menyimpan class untuk penerapan pemrograman berorientasi objek.
- `Auth.php`: menangani proses autentikasi pengguna.
- `Database.php`: mengatur koneksi dan operasi database.
- `Form.php`: menangani kebutuhan form.
- `module/`: menyimpan modul-modul halaman aplikasi.
- `module/auth/`: berisi halaman registrasi, login, dan logout.
- `module/dashboard/`: berisi halaman dashboard pengguna.
- `module/profil/`: berisi halaman profil pengguna.
- `module/admin/`: berisi halaman khusus administrator.
- `template/`: menyimpan bagian tampilan yang digunakan bersama oleh halaman aplikasi.
- `config.php`: menyimpan konfigurasi koneksi database.
- `index.php`: menjadi pintu utama aplikasi dan menangani routing.
- `database.sql` dan `database_p11.sql`: file SQL untuk kebutuhan database praktikum.
- `screenshot/`: menyimpan dokumentasi hasil pengerjaan dan pengujian aplikasi.

## 6. KONFIGURASI DATABASE

Aplikasi menggunakan database MySQL/MariaDB yang dijalankan melalui XAMPP.

Konfigurasi koneksi database terdapat pada file `config.php`.

Contoh konfigurasi:

```php
<?php

$config = [
    "host"     => "localhost",
    "username" => "root",
    "password" => "",
    "db_name"  => "latihan_oop"
];

?>
```

**Nama database:** `latihan_oop`

### Langkah Konfigurasi Database

1. Jalankan XAMPP.
2. Aktifkan Apache dan MySQL.
3. Buka browser dan akses `http://localhost/phpmyadmin`.
4. Pilih database `latihan_oop`.
5. Pastikan tabel yang dibutuhkan aplikasi sudah tersedia.
6. Jika diperlukan, lakukan import file SQL yang sesuai dengan struktur database project.
7. Pastikan nama database pada `config.php` sama dengan database yang digunakan di phpMyAdmin.

## 7. CARA MENJALANKAN APLIKASI

Berikut langkah-langkah untuk menjalankan aplikasi di komputer lokal:

1. Pastikan XAMPP sudah terinstal.
2. Salin folder project `lab10_php_oop` ke dalam direktori `htdocs`.
3. Jalankan Apache dan MySQL melalui XAMPP Control Panel.
4. Pastikan database sudah tersedia dan sesuai dengan konfigurasi `config.php`.
5. Buka browser.
6. Masukkan alamat berikut:

```text
http://localhost/lab10_php_oop/
```

7. Halaman utama aplikasi akan ditampilkan.
8. Pilih menu Registrasi untuk membuat akun baru.
9. Setelah registrasi berhasil, lakukan login menggunakan akun tersebut.
10. Setelah login berhasil, pengguna akan diarahkan menuju halaman dashboard.

## 8. ALUR KERJA SISTEM AUTENTIKASI

### 8.1 Proses Registrasi

1. Pengguna membuka halaman registrasi.
2. Pengguna mengisi nama, email, password, dan konfirmasi password.
3. Sistem memeriksa kelengkapan data.
4. Password diproses menggunakan fungsi hashing.
5. Data pengguna disimpan ke database.
6. Setelah registrasi berhasil, pengguna diarahkan untuk melakukan login.

### 8.2 Proses Login

1. Pengguna membuka halaman login.
2. Pengguna memasukkan email dan password.
3. Sistem mencari data akun berdasarkan email.
4. Sistem memverifikasi password.
5. Jika sesuai, sistem membuat session pengguna.
6. Pengguna diarahkan menuju dashboard.

### 8.3 Proses Logout

1. Pengguna menekan tombol Logout.
2. Sistem mengakhiri session pengguna.
3. Informasi login dihapus dari session.
4. Pengguna diarahkan kembali ke halaman publik atau login.

## 9. PENERAPAN KEAMANAN APLIKASI

### 9.1 Password Hashing

Password pengguna tidak disimpan dalam bentuk teks biasa. Password diproses menggunakan mekanisme hashing.

Contoh fungsi PHP:

```php
password_hash($password, PASSWORD_DEFAULT);
```

Untuk memeriksa password saat login digunakan:

```php
password_verify($password, $password_hash);
```

### 9.2 Session Management

Session digunakan untuk mempertahankan status login pengguna selama mengakses halaman aplikasi.

Dengan session, aplikasi dapat mengetahui apakah pengguna sudah login atau belum.

### 9.3 Proteksi Halaman

Halaman yang bersifat terbatas harus memeriksa status autentikasi sebelum menampilkan kontennya.

Pengguna yang belum login tidak diperbolehkan mengakses halaman yang membutuhkan autentikasi.

### 9.4 Role Based Access Control

Role digunakan untuk membedakan hak akses pengguna. Contohnya, pengguna dengan role `user` tidak otomatis mendapatkan hak akses yang dimiliki administrator.

## 10. PENGUJIAN APLIKASI

Pengujian dilakukan untuk memastikan fitur-fitur utama dapat berjalan sesuai dengan tujuan praktikum.

| No. | Skenario Pengujian | Hasil Pengujian |
|---|---|---|
| 1 | Membuka halaman registrasi | Form registrasi berhasil ditampilkan |
| 2 | Mengisi data registrasi | Registrasi berhasil dilakukan |
| 3 | Login menggunakan akun terdaftar | Login berhasil |
| 4 | Membuka dashboard setelah login | Informasi pengguna ditampilkan |
| 5 | Membuka halaman profil | Data profil ditampilkan |
| 6 | Melakukan logout | Session pengguna berakhir |
| 7 | Mengakses halaman terbatas tanpa login | Akses ditolak dan pengguna diminta login |
| 8 | Mengakses halaman admin menggunakan role user | Sistem menolak akses dengan status 403 |

Berdasarkan pengujian yang telah dilakukan, fitur registrasi dan login dapat dijalankan. Dashboard dan halaman profil juga dapat menampilkan informasi akun yang sedang digunakan.

Pengujian hak akses menunjukkan bahwa pengguna biasa tidak dapat mengakses halaman administrator. Hal ini menunjukkan bahwa pemeriksaan hak akses pada aplikasi telah berjalan sesuai dengan pengaturan yang diterapkan.

## 11. KENDALA DAN SOLUSI

Selama proses pengerjaan praktikum, terdapat beberapa kendala yang ditemukan.

### 11.1 Kendala Koneksi Database

**Masalah:**

Pada saat aplikasi dijalankan, sempat muncul pesan kesalahan yang menunjukkan bahwa aplikasi tidak dapat terhubung dengan database.

**Penyebab:**

Nama database pada konfigurasi aplikasi tidak sesuai dengan database yang digunakan.

**Solusi:**

Memeriksa kembali file `config.php`, memastikan nama database sesuai dengan yang terdapat di phpMyAdmin, serta memastikan layanan MySQL sudah aktif melalui XAMPP.

### 11.2 Kendala Import Database

**Masalah:**

Pada proses import database, muncul kesalahan karena tabel `users` belum tersedia pada database yang dipilih.

**Penyebab:**

File SQL memiliki perintah untuk mengubah tabel `users`, sedangkan tabel tersebut belum tersedia pada database tujuan.

**Solusi:**

Memastikan database yang dipilih sudah benar, kemudian memeriksa struktur tabel sebelum menjalankan perintah SQL. Setelah tabel tersedia, proses penambahan kolom autentikasi dapat dilakukan.

### 11.3 Kendala Akses Halaman

**Masalah:**

Halaman tertentu tidak dapat dibuka secara langsung karena adanya pembatasan hak akses.

**Penyebab:**

Aplikasi menerapkan pemeriksaan autentikasi dan role pengguna.

**Solusi:**

Melakukan login menggunakan akun yang sesuai dan memastikan hak akses pengguna cocok dengan halaman yang ingin dibuka.

## 12. DOKUMENTASI SCREENSHOT PRAKTIKUM 11

Dokumentasi berikut merupakan bukti proses pengerjaan dan pengujian fitur autentikasi pada aplikasi.

### 12.1 Halaman Registrasi Pengguna

Halaman registrasi digunakan untuk membuat akun baru dengan mengisi nama, email, password, dan konfirmasi password.

![Halaman Registrasi](screenshot/registrasi.png)

### 12.2 Registrasi Berhasil

Setelah data diisi dengan benar, sistem menyimpan akun pengguna dan menampilkan pemberitahuan bahwa registrasi berhasil.

![Registrasi Berhasil](screenshot/registrasi-berhasil.png)

### 12.3 Halaman Login

Pengguna memasukkan email dan password yang telah didaftarkan untuk masuk ke aplikasi.

![Halaman Login](screenshot/login.png)

### 12.4 Dashboard Pengguna

Setelah berhasil login, pengguna diarahkan menuju dashboard yang menampilkan informasi akun.

![Dashboard Pengguna](screenshot/dashboard.png)

### 12.5 Halaman Profil

Halaman profil menampilkan informasi akun pengguna yang sedang aktif.

![Profil Pengguna](screenshot/profil.png)

### 12.6 Pengujian Logout

Pengujian logout dilakukan untuk memastikan session pengguna berakhir setelah tombol logout ditekan.

![Logout](screenshot/logout.png)

### 12.7 Pengujian Akses Tanpa Login

Pengujian ini dilakukan dengan mencoba membuka halaman yang dilindungi tanpa melakukan login terlebih dahulu.

![Akses Tanpa Login](screenshot/akses-tanpa-login.png)

### 12.8 Pengujian Hak Akses Berdasarkan Role

Pengujian dilakukan menggunakan akun dengan role user untuk memastikan pengguna biasa tidak dapat mengakses halaman khusus administrator.

![Pengujian Role User](screenshot/role-user-403.png)

### 12.9 Password Hash pada Database

Berikut dokumentasi penyimpanan password dalam bentuk hash pada tabel pengguna di database.

![Password Hash Database](screenshot/password-hash-database.png)

## 13. DOKUMENTASI PENGEMBANGAN PRAKTIKUM SEBELUMNYA

Selain fitur autentikasi, aplikasi ini tetap mempertahankan pengembangan dari Praktikum 10.

### 13.1 Struktur Direktori Project

![Struktur Direktori](screenshot/struktur.png)

### 13.2 Struktur Direktori Tambahan

![Struktur Direktori Tambahan](screenshot/struktur-2.png)

### 13.3 Pengujian Koneksi Database

![Koneksi Database](screenshot/koneksi.png)

### 13.4 Penerapan Class Form

![Class Form](screenshot/class-form.png)

### 13.5 Tampilan Form

![Form](screenshot/form.jpeg)

### 13.6 Tampilan Routing

![Routing](screenshot/routing.png)

### 13.7 Tampilan Template

![Template](screenshot/template.png)

### 13.8 Pengelolaan Data

**Tampilan daftar data:**

![Daftar Data](screenshot/crud.png)

**Proses tambah data:**

![Tambah Data](screenshot/crud-tambah.jpeg)

**Proses ubah data:**

![Ubah Data](screenshot/crud-ubah.png)

**Proses hapus data:**

![Hapus Data](screenshot/crud-hapus.png)

### 13.9 Pengujian Form Mobil

![Form Mobil](screenshot/mobil.png)

## 14. KESIMPULAN

Berdasarkan pengerjaan Praktikum 11, dapat disimpulkan bahwa sistem autentikasi dan manajemen sesi merupakan bagian penting dalam pengembangan aplikasi web.

Melalui praktikum ini, saya dapat memahami proses pembuatan akun, verifikasi login, penggunaan session, proses logout, serta pembatasan akses berdasarkan hak pengguna.

Pengembangan yang dilakukan juga memberikan pemahaman bahwa keamanan aplikasi tidak hanya berkaitan dengan tampilan halaman, tetapi juga dengan bagaimana data pengguna disimpan dan bagaimana sistem mengatur akses terhadap setiap halaman.

Selain itu, praktikum ini menjadi pengalaman dalam mengembangkan aplikasi secara bertahap dengan tetap mempertahankan struktur modular dan konsep pemrograman berorientasi objek yang telah diterapkan pada praktikum sebelumnya.

Dengan demikian, aplikasi yang dikembangkan sudah memiliki fitur dasar autentikasi pengguna dan dapat menjadi dasar untuk pengembangan aplikasi web yang lebih kompleks pada praktikum berikutnya.

## 15. INFORMASI REPOSITORY

| Keterangan | Informasi |
|---|---|
| Nama Project | Aplikasi Modular PHP |
| Praktikum | Praktikum 11 |
| Topik | Autentikasi dan Manajemen Sesi PHP |
| Bahasa Pemrograman | PHP |
| Database | MySQL/MariaDB |
| Pengembang | Tiara Az Zahra |
| NIM | 312510070 |
| Repository GitHub | Isi dengan URL repository project |

---

**Dokumentasi Praktikum 11 – Pemrograman Web**  
**Universitas Pelita Bangsa**
