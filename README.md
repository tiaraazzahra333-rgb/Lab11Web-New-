# PRAKTIKUM 11
# IMPLEMENTASI AUTENTIKASI DAN MANAJEMEN SESSION MENGGUNAKAN PHP

<p align="center">
  <b>Pengembangan Aplikasi Web Berbasis PHP OOP dan Modular</b>
</p>

<p align="center">
  <img src="screenshot/03-login-dashboard.webp" width="700" alt="Dashboard Aplikasi">
</p>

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

---

## DAFTAR ISI

1. Pendahuluan
2. Tujuan Praktikum
3. Alat dan Bahan
4. Deskripsi Project
5. Struktur Folder Project
6. Konfigurasi dan Koneksi Database
7. Implementasi Sistem Autentikasi
8. Implementasi Session dan Keamanan
9. Implementasi Hak Akses Pengguna
10. Dokumentasi Hasil Praktikum
11. Hasil Pengujian
12. Kendala dan Penyelesaian
13. Kesimpulan

---

## 1. PENDAHULUAN

Pada Praktikum 11 ini dilakukan pengembangan aplikasi web menggunakan bahasa pemrograman PHP dengan menerapkan konsep autentikasi dan manajemen session.

Project ini merupakan pengembangan dari Praktikum 10 yang sebelumnya telah membahas penggunaan PHP Object-Oriented Programming (OOP), pembuatan class, koneksi database, pengelolaan data menggunakan CRUD, serta penerapan sistem routing modular.

Pada praktikum sebelumnya, aplikasi sudah memiliki beberapa fitur untuk mengelola data. Namun, aplikasi masih perlu dikembangkan agar memiliki sistem keamanan yang dapat mengatur siapa saja yang diperbolehkan mengakses halaman tertentu.

Oleh karena itu, pada Praktikum 11 ditambahkan fitur registrasi, login, logout, dashboard, dan profil pengguna. Selain itu, diterapkan juga sistem pembatasan akses berdasarkan status login dan role pengguna.

Dalam proses pengembangan, password pengguna disimpan dalam bentuk hash menggunakan fungsi `password_hash()`. Kemudian, proses pemeriksaan password dilakukan menggunakan fungsi `password_verify()`.

Dengan adanya pengembangan ini, aplikasi memiliki sistem autentikasi yang memungkinkan pengguna masuk menggunakan akun masing-masing serta membatasi akses terhadap halaman tertentu sesuai dengan hak aksesnya.

## 2. TUJUAN PRAKTIKUM

Tujuan dari pelaksanaan Praktikum 11 adalah:

1. Memahami konsep autentikasi pada aplikasi web menggunakan PHP.
2. Memahami cara kerja session dalam aplikasi web.
3. Membuat fitur registrasi pengguna baru.
4. Membuat fitur login menggunakan email dan password.
5. Menerapkan password hashing untuk menjaga keamanan password pengguna.
6. Menggunakan session untuk menyimpan status login pengguna.
7. Membuat fitur logout untuk mengakhiri session.
8. Membatasi akses halaman bagi pengguna yang belum login.
9. Menerapkan pembatasan hak akses berdasarkan role pengguna.
10. Mengembangkan aplikasi PHP modular dari project Praktikum 10.

## 3. ALAT DAN BAHAN

Dalam pengerjaan praktikum ini digunakan beberapa perangkat lunak dan teknologi berikut.

| No. | Alat dan Bahan | Kegunaan |
|---|---|---|
| 1 | XAMPP | Menjalankan Apache dan MySQL |
| 2 | PHP | Bahasa pemrograman aplikasi |
| 3 | MySQL/MariaDB | Mengelola dan menyimpan data |
| 4 | phpMyAdmin | Mengelola database melalui browser |
| 5 | Visual Studio Code | Menulis dan mengedit kode program |
| 6 | HTML | Membuat struktur halaman web |
| 7 | CSS | Mengatur tampilan halaman web |
| 8 | Web Browser | Menjalankan dan menguji aplikasi |
| 9 | GitHub | Menyimpan project dan dokumentasi |

## 4. DESKRIPSI PROJECT

Project yang dikerjakan merupakan aplikasi web berbasis PHP yang menggunakan konsep OOP dan sistem modular.

Pengembangan dilakukan dengan menambahkan sistem autentikasi agar pengguna dapat memiliki akun dan masuk ke dalam aplikasi menggunakan email serta password.

Aplikasi memiliki beberapa fitur utama, yaitu:

- Registrasi akun pengguna.
- Login pengguna.
- Dashboard setelah login.
- Halaman profil pengguna.
- Logout.
- Pengelolaan data artikel.
- Pengelolaan data kategori.
- Pembatasan akses halaman.
- Pembatasan hak akses berdasarkan role.

Setiap fitur dikelompokkan ke dalam folder module agar struktur program lebih terorganisasi dan memudahkan proses pengembangan.

## 5. STRUKTUR FOLDER PROJECT

Struktur folder project disusun secara modular berdasarkan fungsi masing-masing file.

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
│   └── profil/
│       └── index.php
│
├── screenshot/
│   ├── 01-form-registrasi.webp
│   ├── 02-registrasi-berhasil.webp
│   ├── 03-login-dashboard.webp
│   ├── 04-profil-pengguna.webp
│   ├── 05-logout-berhasil.webp
│   ├── 06-akses-tanpa-login-ditolak.webp
│   ├── 07-uji-role-user-403.webp
│   ├── 404.png
│   ├── class-form.png
│   ├── crud-hapus.png
│   ├── crud-tambah.jpeg
│   ├── crud-ubah.png
│   ├── crud.png
│   ├── form.jpeg
│   ├── koneksi.png
│   ├── mobil.png
│   ├── routing.png
│   ├── struktur-2.png
│   ├── struktur.png
│   └── template.png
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
├── form_input.php
├── form_mahasiswa.php
├── mahasiswa.php
├── mobil.php
├── produk.php
├── simpan.php
├── test_koneksi.php
└── README.md
```

### Penjelasan Folder dan File

**1. Folder assets**

Folder ini digunakan untuk menyimpan file pendukung tampilan aplikasi, seperti file CSS yang mengatur desain dan tata letak halaman.

**2. Folder class**

Folder ini berisi class yang digunakan dalam pengembangan aplikasi.

- `Auth.php` digunakan untuk kebutuhan autentikasi pengguna.
- `Database.php` digunakan untuk mengatur koneksi dan interaksi dengan database.
- `Form.php` digunakan untuk membantu pengelolaan form.

**3. Folder module**

Folder module berisi kumpulan file berdasarkan fitur aplikasi.

- `admin` digunakan untuk halaman pengelolaan khusus admin.
- `artikel` digunakan untuk pengelolaan data artikel.
- `auth` digunakan untuk proses registrasi, login, dan logout.
- `dashboard` digunakan untuk menampilkan halaman utama setelah login.
- `kategori` digunakan untuk pengelolaan data kategori.
- `profil` digunakan untuk menampilkan informasi akun pengguna.

**4. Folder template**

Folder ini berisi komponen tampilan yang digunakan kembali pada beberapa halaman, yaitu header, sidebar, dan footer.

**5. File config.php**

Digunakan untuk menyimpan konfigurasi koneksi database.

**6. File index.php**

Berfungsi sebagai halaman utama dan bagian dari sistem routing aplikasi.

**7. File functions.php**

Berisi fungsi-fungsi pendukung yang digunakan oleh aplikasi.

**8. File database.sql dan database_p11.sql**

Digunakan sebagai file SQL yang berkaitan dengan struktur dan kebutuhan database project.

## 6. KONFIGURASI DAN KONEKSI DATABASE

Database yang digunakan dalam project ini bernama `latihan_oop`.

Database dijalankan menggunakan MySQL/MariaDB melalui XAMPP dan dikelola menggunakan phpMyAdmin.

### 6.1 Konfigurasi Database

Pengaturan koneksi database terdapat pada file `config.php`.

Konfigurasi yang digunakan:

```php
<?php
$config = [
    "host"     => "localhost",
    "username" => "root",
    "password" => "",
    "db_name"  => "latihan_oop"
];
```

Keterangan:

- `host` merupakan alamat server database.
- `username` merupakan nama pengguna database.
- `password` merupakan password database.
- `db_name` merupakan nama database yang digunakan.

### 6.2 Pengujian Koneksi Database

Sebelum menjalankan aplikasi, koneksi database perlu dipastikan berjalan dengan baik.

Pengujian dilakukan untuk mengetahui apakah aplikasi dapat terhubung dengan database yang telah dibuat.

![Pengujian Koneksi Database](screenshot/koneksi.png)

### 6.3 Penambahan Kolom pada Tabel Users

Untuk mendukung proses autentikasi, tabel `users` ditambahkan dua kolom, yaitu `password_hash` dan `role`.

Perintah SQL yang digunakan:

```sql
ALTER TABLE users
ADD COLUMN password_hash VARCHAR(255) NULL,
ADD COLUMN role VARCHAR(20) NOT NULL DEFAULT 'user';
```

Penjelasan:

- `password_hash` digunakan untuk menyimpan password yang telah di-hash.
- `role` digunakan untuk menentukan hak akses pengguna.
- Nilai default pada kolom role adalah `user`.

Dengan adanya penambahan kolom tersebut, tabel users dapat digunakan untuk mendukung proses registrasi, login, dan pembatasan hak akses.

## 7. IMPLEMENTASI SISTEM AUTENTIKASI

Sistem autentikasi merupakan bagian utama yang dikembangkan pada Praktikum 11.

Fitur ini digunakan untuk memastikan bahwa pengguna yang mengakses aplikasi sudah memiliki akun dan berhasil melewati proses login.

### 7.1 Registrasi Pengguna

Registrasi merupakan proses pembuatan akun baru pada aplikasi.

Pengguna diminta mengisi informasi berupa nama, email, password, dan konfirmasi password.

Setelah data dimasukkan, sistem akan memeriksa data tersebut sebelum menyimpannya ke database.

Password diproses menggunakan fungsi `password_hash()` agar tidak disimpan secara langsung dalam bentuk teks biasa.

**Dokumentasi Form Registrasi**

![Form Registrasi](screenshot/01-form-registrasi.webp)

### 7.2 Registrasi Berhasil

Setelah pengguna mengisi data dengan benar dan proses penyimpanan berhasil, sistem akan memberikan pemberitahuan bahwa registrasi telah berhasil.

Akun yang sudah dibuat selanjutnya dapat digunakan untuk masuk ke aplikasi melalui halaman login.

**Dokumentasi Registrasi Berhasil**

![Registrasi Berhasil](screenshot/02-registrasi-berhasil.webp)

### 7.3 Login Pengguna

Login merupakan proses masuk ke dalam aplikasi menggunakan akun yang sudah terdaftar.

Pengguna diminta memasukkan email dan password.

Sistem kemudian mencari data pengguna berdasarkan email yang dimasukkan. Setelah data ditemukan, password diperiksa menggunakan fungsi `password_verify()`.

Apabila password sesuai, pengguna dinyatakan berhasil login dan sistem membuat session untuk menyimpan status login.

**Dokumentasi Login dan Dashboard**

![Login dan Dashboard](screenshot/03-login-dashboard.webp)

### 7.4 Dashboard

Dashboard merupakan halaman utama yang ditampilkan setelah pengguna berhasil melakukan login.

Melalui halaman dashboard, pengguna dapat melihat tampilan utama aplikasi dan mengakses menu yang tersedia sesuai dengan hak aksesnya.

Dashboard juga menjadi bagian penting karena hanya dapat diakses setelah pengguna melewati proses autentikasi.

### 7.5 Profil Pengguna

Halaman profil digunakan untuk menampilkan informasi akun pengguna yang sedang login.

Informasi yang ditampilkan meliputi nama, email, dan role pengguna.

Data profil ditampilkan berdasarkan informasi pengguna yang tersimpan dalam session.

**Dokumentasi Profil Pengguna**

![Profil Pengguna](screenshot/04-profil-pengguna.webp)

### 7.6 Logout

Logout merupakan proses untuk mengakhiri sesi login pengguna.

Ketika pengguna melakukan logout, sistem menghapus session yang sedang aktif sehingga pengguna tidak lagi memiliki status login.

Setelah logout, pengguna harus melakukan login kembali apabila ingin mengakses halaman yang membutuhkan autentikasi.

**Dokumentasi Logout Berhasil**

![Logout Berhasil](screenshot/05-logout-berhasil.webp)

## 8. IMPLEMENTASI SESSION DAN KEAMANAN

Pada aplikasi ini, session digunakan untuk mempertahankan status login pengguna selama mengakses halaman aplikasi.

Selain session, diterapkan beberapa mekanisme keamanan untuk membantu melindungi data dan akses pengguna.

### 8.1 Password Hashing

Password pengguna tidak disimpan secara langsung dalam bentuk teks biasa.

Pada proses registrasi, password diproses menggunakan fungsi:

```php
password_hash()
```

Kemudian, pada proses login, sistem melakukan pemeriksaan menggunakan:

```php
password_verify()
```

Penggunaan kedua fungsi tersebut membantu menjaga keamanan password yang disimpan di database.

### 8.2 Session Management

Session digunakan untuk menyimpan informasi pengguna setelah berhasil login.

Dengan session, aplikasi dapat mengetahui apakah pengguna sudah melakukan autentikasi atau belum.

Session juga membantu mempertahankan status login ketika pengguna berpindah dari satu halaman ke halaman lainnya.

### 8.3 Session Regeneration

Setelah login berhasil, session ID diperbarui menggunakan fungsi:

```php
session_regenerate_id(true);
```

Langkah ini dilakukan sebagai salah satu upaya untuk meningkatkan keamanan session setelah proses autentikasi.

### 8.4 Pembatasan Akses Tanpa Login

Pengujian dilakukan dengan mencoba membuka halaman dashboard tanpa melakukan login terlebih dahulu.

Hasilnya, sistem menolak akses pengguna karena belum memiliki session login yang valid.

Hal ini menunjukkan bahwa halaman yang dilindungi tidak dapat diakses secara langsung oleh pengguna yang belum melakukan autentikasi.

**Dokumentasi Pengujian Akses Tanpa Login**

![Akses Tanpa Login Ditolak](screenshot/06-akses-tanpa-login-ditolak.webp)

### 8.5 Pengamanan Tampilan Data

Dalam aplikasi, fungsi `htmlspecialchars()` digunakan untuk membantu mengamankan data yang ditampilkan pada halaman HTML agar karakter khusus tidak langsung diproses sebagai kode HTML.

## 9. IMPLEMENTASI HAK AKSES PENGGUNA

Selain membatasi akses berdasarkan status login, aplikasi juga menerapkan pembatasan berdasarkan role pengguna.

Role digunakan untuk membedakan hak akses pengguna biasa dengan admin.

### 9.1 Role User

Pengguna dengan role `user` memiliki hak akses sebagai pengguna biasa.

Pengguna dapat mengakses halaman yang diperbolehkan untuk akun tersebut, tetapi tidak diperbolehkan membuka halaman khusus admin.

### 9.2 Role Admin

Halaman admin digunakan untuk kebutuhan pengelolaan khusus yang memerlukan hak akses admin.

Akses terhadap halaman tersebut diperiksa berdasarkan role pengguna yang sedang login.

### 9.3 Pengujian Hak Akses Role User

Pengujian dilakukan dengan menggunakan akun yang memiliki role `user`.

Pengguna kemudian mencoba membuka halaman khusus admin melalui alamat:

`http://localhost/lab10_php_oop/index.php/admin/kelola`

Hasil pengujian menunjukkan bahwa sistem menolak akses dan menampilkan pesan:

**403 - Anda tidak memiliki hak akses.**

Hal ini menunjukkan bahwa pembatasan akses berdasarkan role telah diterapkan.

**Dokumentasi Pengujian Role User**

![Pengujian Role User 403](screenshot/07-uji-role-user-403.webp)

## 10. DOKUMENTASI HASIL PRAKTIKUM

Bagian ini berisi dokumentasi berupa screenshot dari proses pengerjaan Praktikum 10 dan pengembangan Praktikum 11.

Seluruh gambar disimpan dalam folder `screenshot` dan ditampilkan menggunakan nama file yang sesuai dengan file aslinya.

### 10.1 Dokumentasi Struktur Folder

Dokumentasi ini menunjukkan susunan folder dan file project yang digunakan dalam pengembangan aplikasi PHP.

![Struktur Folder](screenshot/struktur.png)

![Struktur Folder 2](screenshot/struktur-2.png)

### 10.2 Dokumentasi Koneksi Database

Pengujian dilakukan untuk memastikan aplikasi dapat terhubung dengan database.

![Koneksi Database](screenshot/koneksi.png)

### 10.3 Dokumentasi Class dan Form

Dokumentasi berikut menunjukkan pengerjaan class dan form pada project PHP.

**Class Mobil**

![Class Mobil](screenshot/mobil.png)

**Form Input**

![Form Input](screenshot/form.jpeg)

**Class Form**

![Class Form](screenshot/class-form.png)

### 10.4 Dokumentasi Routing dan Template

Routing digunakan untuk mengatur proses pemanggilan halaman berdasarkan alamat yang diminta pengguna.

Sementara itu, template digunakan untuk menyusun komponen tampilan yang dapat digunakan kembali.

**Routing**

![Routing](screenshot/routing.png)

**Template**

![Template](screenshot/template.png)

### 10.5 Dokumentasi CRUD

CRUD merupakan singkatan dari Create, Read, Update, dan Delete.

Fitur CRUD digunakan untuk melakukan pengelolaan data pada aplikasi.

**Tampilan Data**

![CRUD](screenshot/crud.png)

**Tambah Data**

![CRUD Tambah](screenshot/crud-tambah.jpeg)

**Ubah Data**

![CRUD Ubah](screenshot/crud-ubah.png)

**Hapus Data**

![CRUD Hapus](screenshot/crud-hapus.png)

### 10.6 Dokumentasi Halaman 404

Halaman 404 digunakan untuk menampilkan informasi ketika halaman yang diminta tidak ditemukan.

![Halaman 404](screenshot/404.png)

### 10.7 Dokumentasi Registrasi

Berikut merupakan dokumentasi proses registrasi pengguna pada Praktikum 11.

![Form Registrasi](screenshot/01-form-registrasi.webp)

![Registrasi Berhasil](screenshot/02-registrasi-berhasil.webp)

### 10.8 Dokumentasi Login dan Dashboard

Dokumentasi berikut menunjukkan proses login dan tampilan dashboard setelah pengguna berhasil masuk ke aplikasi.

![Login Dashboard](screenshot/03-login-dashboard.webp)

### 10.9 Dokumentasi Profil Pengguna

Berikut merupakan tampilan halaman profil pengguna setelah berhasil login.

![Profil Pengguna](screenshot/04-profil-pengguna.webp)

### 10.10 Dokumentasi Logout

Dokumentasi berikut menunjukkan hasil proses logout pengguna.

![Logout Berhasil](screenshot/05-logout-berhasil.webp)

### 10.11 Dokumentasi Pembatasan Akses

Pengujian dilakukan untuk memastikan halaman yang dilindungi tidak dapat diakses tanpa login.

![Akses Tanpa Login Ditolak](screenshot/06-akses-tanpa-login-ditolak.webp)

### 10.12 Dokumentasi Pembatasan Role

Pengujian dilakukan untuk memastikan pengguna biasa tidak dapat membuka halaman khusus admin.

![Uji Role User 403](screenshot/07-uji-role-user-403.webp)

## 11. HASIL PENGUJIAN

Setelah proses pengembangan selesai, dilakukan pengujian terhadap beberapa fitur yang telah dibuat.

Pengujian dilakukan dengan mencoba setiap fitur secara langsung melalui browser.

| No. | Fitur yang Diuji | Skenario Pengujian | Hasil |
|---|---|---|---|
| 1 | Registrasi | Membuka halaman registrasi | Berhasil |
| 2 | Registrasi | Membuat akun baru | Berhasil |
| 3 | Login | Login menggunakan akun terdaftar | Berhasil |
| 4 | Login | Memasukkan password yang salah | Ditolak |
| 5 | Dashboard | Membuka dashboard setelah login | Berhasil |
| 6 | Profil | Membuka halaman profil pengguna | Berhasil |
| 7 | Logout | Mengakhiri session pengguna | Berhasil |
| 8 | Session | Membuka dashboard tanpa login | Ditolak |
| 9 | Role | Mengakses halaman admin menggunakan role user | Ditolak |
| 10 | Routing | Mengakses halaman yang tidak ditemukan | Menampilkan 404 |

Berdasarkan pengujian tersebut, fitur utama yang dikembangkan telah berjalan sesuai dengan hasil yang diharapkan.

## 12. KENDALA DAN PENYELESAIAN

Selama proses pengerjaan praktikum, terdapat beberapa hal yang perlu diperhatikan dalam pengembangan aplikasi.

### 12.1 Penyesuaian Struktur Database

Tabel `users` perlu memiliki kolom tambahan untuk menyimpan password hash dan role pengguna.

**Penyelesaian:**

Menambahkan kolom `password_hash` dan `role` pada tabel `users` melalui perintah SQL.

### 12.2 Koneksi Database

Koneksi database harus disesuaikan dengan konfigurasi MySQL/MariaDB yang digunakan pada XAMPP.

**Penyelesaian:**

Memeriksa konfigurasi pada file `config.php`, memastikan nama database sesuai, serta memastikan layanan MySQL berjalan.

### 12.3 Pengelolaan Session

Session perlu dikelola dengan benar agar status login pengguna dapat dikenali oleh aplikasi.

**Penyelesaian:**

Menggunakan session untuk menyimpan informasi pengguna setelah login dan menghapus session ketika pengguna melakukan logout.

### 12.4 Pembatasan Hak Akses

Pengguna biasa tidak diperbolehkan membuka halaman yang hanya ditujukan untuk admin.

**Penyelesaian:**

Menerapkan pemeriksaan role pada halaman yang memerlukan hak akses tertentu.

## 13. KESIMPULAN

Berdasarkan pengerjaan Praktikum 11, dapat disimpulkan bahwa pengembangan aplikasi PHP modular berhasil dilakukan dengan menambahkan sistem autentikasi dan manajemen session.

Fitur yang dikembangkan meliputi registrasi pengguna, login, dashboard, profil, logout, serta pembatasan akses berdasarkan status login dan role pengguna.

Selain itu, penerapan password hashing membantu menjaga keamanan password pengguna yang disimpan di dalam database.

Melalui praktikum ini, saya dapat memahami bagaimana proses autentikasi bekerja, bagaimana session digunakan untuk mempertahankan status login, serta bagaimana pembatasan hak akses diterapkan dalam sebuah aplikasi web.

Pengembangan ini juga memberikan pemahaman mengenai pentingnya menyusun kode program secara modular agar aplikasi lebih mudah dikelola dan dikembangkan.

## 14. PENUTUP

Demikian dokumentasi Praktikum 11 mengenai implementasi autentikasi dan manajemen session menggunakan PHP.

Dokumentasi ini berisi penjelasan project, struktur folder, konfigurasi database, implementasi fitur, pengujian, serta screenshot hasil pengerjaan.

Diharapkan hasil praktikum ini dapat menjadi dasar pemahaman dalam mengembangkan aplikasi web yang memiliki sistem autentikasi, pengelolaan session, dan pembatasan hak akses pengguna.

---

## INFORMASI REPOSITORY

| Keterangan | Informasi |
|---|---|
| Nama Project | Praktikum 11 - Autentikasi dan Manajemen Session PHP |
| Nama Mahasiswa | Tiara Az Zahra |
| NIM | 312510070 |
| Program Studi | Teknik Informatika |
| Universitas | Universitas Pelita Bangsa |
| Repository | [Masukkan Link Repository GitHub] |

---

<p align="center">
  <b>TIARA AZ ZAHRA</b><br>
  312510070<br>
  Teknik Informatika<br>
  Universitas Pelita Bangsa
</p>
