
# PRAKTIKUM 11 – AUTENTIKASI DAN MANAJEMEN SESI PHP

## Pengembangan Aplikasi Modular PHP dengan Sistem Registrasi, Login, dan Manajemen Hak Akses

**Mata Kuliah:** Pemrograman Web  
**Materi:** Autentikasi dan Manajemen Sesi PHP  
**Nama:** Tiara Az Zahra  
**NIM:** 312510070  
**Program Studi:** Teknik Informatika  
**Universitas:** Universitas Pelita Bangsa  

---

## 1. Pendahuluan

Pada Praktikum 11 ini dilakukan pengembangan lanjutan dari aplikasi modular PHP yang telah dibuat pada Praktikum 10. Pengembangan difokuskan pada penerapan sistem autentikasi dan manajemen sesi agar aplikasi memiliki mekanisme pengelolaan pengguna yang lebih terstruktur dan aman.

Sebelumnya, aplikasi telah memiliki beberapa fitur dasar seperti pengelolaan artikel, kategori, serta penerapan konsep pemrograman berorientasi objek. Pada praktikum ini, aplikasi dikembangkan dengan menambahkan fitur registrasi pengguna, login, logout, dashboard, halaman profil, serta pembatasan akses berdasarkan status login dan hak akses pengguna.

Melalui praktikum ini, saya mempelajari bagaimana PHP mengelola data pengguna, memverifikasi password, menyimpan informasi login menggunakan session, dan membatasi halaman tertentu agar tidak dapat diakses oleh pengguna yang belum melakukan autentikasi.

Dengan adanya pengembangan ini, aplikasi tidak hanya dapat menampilkan dan mengelola data, tetapi juga memiliki sistem autentikasi yang menjadi salah satu bagian penting dalam pengembangan aplikasi web.

## 2. Tujuan Praktikum

Tujuan dari praktikum ini adalah:

1. Memahami konsep autentikasi pengguna menggunakan PHP.
2. Menerapkan fitur registrasi akun baru.
3. Menerapkan proses login dengan verifikasi email dan password.
4. Memahami penggunaan session untuk menyimpan status login pengguna.
5. Menerapkan fitur logout untuk mengakhiri sesi pengguna.
6. Menggunakan password hashing untuk menjaga keamanan password.
7. Membuat halaman dashboard dan profil pengguna.
8. Menerapkan pembatasan akses halaman berdasarkan status login.
9. Memahami penerapan hak akses atau role pengguna.
10. Mengembangkan aplikasi modular PHP dari praktikum sebelumnya.

## 3. Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| PHP 8.0 | Bahasa pemrograman sisi server |
| MySQL/MariaDB | Pengelolaan database |
| XAMPP | Menjalankan Apache dan MySQL |
| phpMyAdmin | Mengelola database |
| HTML | Membuat struktur halaman web |
| CSS | Mengatur tampilan aplikasi |
| Visual Studio Code | Editor kode program |
| Git dan GitHub | Pengelolaan dan penyimpanan source code |

## 4. Fitur Aplikasi

### 4.1 Registrasi Pengguna

Fitur registrasi digunakan untuk membuat akun baru. Pengguna harus mengisi nama lengkap, email, password, dan konfirmasi password.

Sistem akan memeriksa data yang dimasukkan sebelum menyimpan akun ke database. Password diproses menggunakan mekanisme hashing sehingga tidak disimpan sebagai teks biasa.

### 4.2 Login Pengguna

Fitur login digunakan untuk masuk ke dalam aplikasi menggunakan email dan password yang telah didaftarkan.

Sistem akan mencari akun berdasarkan email, kemudian melakukan pemeriksaan password. Apabila data yang dimasukkan sesuai, pengguna akan diarahkan ke halaman dashboard.

### 4.3 Dashboard

Dashboard merupakan halaman utama yang dapat diakses setelah pengguna berhasil login.

Informasi yang ditampilkan meliputi:
- Nama pengguna.
- Email pengguna.
- Role atau hak akses pengguna.

### 4.4 Profil Pengguna

Halaman profil digunakan untuk menampilkan informasi akun yang sedang digunakan, meliputi nama, email, dan role pengguna.

### 4.5 Logout

Fitur logout digunakan untuk mengakhiri sesi pengguna. Setelah logout dilakukan, pengguna harus login kembali apabila ingin mengakses halaman yang dilindungi.

### 4.6 Pembatasan Akses Halaman

Aplikasi menerapkan pembatasan akses pada halaman tertentu. Pengguna yang belum login tidak diperbolehkan membuka halaman yang membutuhkan autentikasi.

Selain itu, terdapat pemeriksaan hak akses berdasarkan role pengguna. Halaman administrator tidak dapat diakses oleh pengguna biasa.

### 4.7 Pengelolaan Artikel dan Kategori

Fitur pengelolaan artikel dan kategori dari praktikum sebelumnya tetap dipertahankan sebagai bagian dari aplikasi modular PHP.

Dengan demikian, pengembangan Praktikum 11 merupakan kelanjutan dari aplikasi sebelumnya, bukan pembuatan aplikasi yang terpisah.

## 5. Struktur Direktori Project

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
│   ├── profil/
│   │   └── index.php
│   │
│   └── screenshot/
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

- `assets/`: menyimpan file CSS untuk tampilan aplikasi.
- `class/`: menyimpan class untuk penerapan pemrograman berorientasi objek.
- `Auth.php`: menangani proses autentikasi pengguna.
- `Database.php`: mengatur koneksi dan operasi database.
- `Form.php`: menangani kebutuhan form.
- `module/`: menyimpan modul-modul halaman aplikasi.
- `module/auth/`: berisi halaman registrasi, login, dan logout.
- `module/dashboard/`: berisi halaman dashboard.
- `module/profil/`: berisi halaman profil pengguna.
- `module/admin/`: berisi halaman pengelolaan administrator.
- `template/`: menyimpan bagian tampilan yang digunakan bersama.
- `config.php`: menyimpan konfigurasi database.
- `index.php`: menjadi pintu utama aplikasi dan menangani routing.
- `database.sql` dan `database_p11.sql`: file SQL untuk kebutuhan database.

## 6. Konfigurasi Database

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
6. Jika diperlukan, lakukan import file SQL yang sesuai.
7. Pastikan nama database pada `config.php` sama dengan database di phpMyAdmin.

## 7. Cara Menjalankan Aplikasi

1. Pastikan XAMPP sudah terinstal.
2. Salin folder project `lab10_php_oop` ke direktori `htdocs`.
3. Jalankan Apache dan MySQL melalui XAMPP Control Panel.
4. Pastikan database sudah tersedia.
5. Periksa konfigurasi database pada file `config.php`.
6. Buka browser.
7. Masukkan alamat berikut:

```text
http://localhost/lab10_php_oop/
```

8. Halaman utama aplikasi akan ditampilkan.
9. Pilih menu Registrasi untuk membuat akun baru.
10. Setelah registrasi berhasil, lakukan login menggunakan akun tersebut.
11. Setelah login berhasil, pengguna akan diarahkan ke halaman dashboard.

## 8. Alur Kerja Sistem Autentikasi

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

## 9. Keamanan Aplikasi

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

## 10. Pengujian Aplikasi

Pengujian dilakukan untuk memastikan fitur-fitur utama dapat berjalan sesuai dengan tujuan praktikum.

| No. | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| 1 | Membuka halaman registrasi | Form registrasi tampil |
| 2 | Mengisi data registrasi dengan benar | Akun berhasil dibuat |
| 3 | Melakukan login dengan akun terdaftar | Pengguna berhasil masuk |
| 4 | Membuka dashboard setelah login | Informasi pengguna ditampilkan |
| 5 | Membuka halaman profil | Data profil pengguna ditampilkan |
| 6 | Melakukan logout | Session pengguna berakhir |
| 7 | Mengakses halaman terbatas tanpa login | Sistem menolak akses |
| 8 | Mengakses halaman admin menggunakan role user | Sistem menolak akses |

Berdasarkan pengujian yang telah dilakukan, fitur registrasi dan login dapat dijalankan. Dashboard dan halaman profil juga dapat menampilkan informasi akun yang sedang digunakan. Pengujian hak akses menunjukkan bahwa pengguna biasa tidak dapat mengakses halaman administrator.

## 11. Kendala dan Solusi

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

## 12. Dokumentasi Screenshot

Dokumentasi berupa tangkapan layar digunakan sebagai bukti bahwa fitur aplikasi telah dibuat dan diuji.

Dokumentasi dapat dilihat pada folder:

```text
screenshot/
```

Screenshot yang disertakan mencakup:

1. Struktur direktori project.
2. Halaman registrasi pengguna.
3. Proses registrasi berhasil.
4. Halaman login.
5. Dashboard setelah login.
6. Halaman profil pengguna.
7. Proses logout.
8. Pengujian akses tanpa login.
9. Pengujian hak akses berdasarkan role.
10. Bukti password hash pada database.

Dokumentasi tersebut menjadi pelengkap penjelasan dan hasil pengujian aplikasi.

## 13. Kesimpulan

Berdasarkan pengerjaan Praktikum 11, dapat disimpulkan bahwa sistem autentikasi dan manajemen sesi merupakan bagian penting dalam pengembangan aplikasi web. Melalui praktikum ini, saya dapat memahami proses pembuatan akun, verifikasi login, penggunaan session, proses logout, serta pembatasan akses berdasarkan hak pengguna.

Pengembangan yang dilakukan juga memberikan pemahaman bahwa keamanan aplikasi tidak hanya berkaitan dengan tampilan halaman, tetapi juga dengan bagaimana data pengguna disimpan dan bagaimana sistem mengatur akses terhadap setiap halaman.

Selain itu, praktikum ini menjadi pengalaman dalam mengembangkan aplikasi secara bertahap dengan tetap mempertahankan struktur modular dan konsep pemrograman berorientasi objek yang telah diterapkan pada praktikum sebelumnya.

Dengan demikian, aplikasi yang dikembangkan sudah memiliki fitur dasar autentikasi pengguna dan dapat menjadi dasar untuk pengembangan aplikasi web yang lebih kompleks pada praktikum berikutnya.

## 14. Informasi Repository

**Nama Project:** Aplikasi Modular PHP – Praktikum 11

**Topik:** Autentikasi dan Manajemen Sesi PHP

**Bahasa Pemrograman:** PHP

**Database:** MySQL/MariaDB

**Pengembang:** Tiara Az Zahra

**NIM:** 312510070

**Repository GitHub:** *Masukkan URL repository GitHub setelah project di-upload.*

---

*Dokumentasi ini disusun sebagai bagian dari laporan dan dokumentasi pengembangan Praktikum 11 mata kuliah Pemrograman Web.*
