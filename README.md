# Lab10Web - Praktikum 11: Autentikasi dan Manajemen Sesi PHP

- Nama  : Tiara Az Zahra
- NIM   : 312510070
- Kelas : I253D

Repository ini **melanjutkan [Lab10Web](https://github.com/tiaraazzahra333-rgb/Lab10Web)** (Praktikum 10, penjelasannya juga ada di [README_P10.md](README_P10.md)). Project-nya sama, saya tambahkan registrasi, login, logout, session, profil, dan pembatasan akses untuk admin. CRUD artikel dan kategori yang lama tetap dipakai.

## Kebutuhan dan cara menjalankan
Saya pakai XAMPP (Apache, MariaDB, PHP 8), browser, dan VS Code.

1. Taruh folder `lab10_php_oop` di `htdocs`, lalu nyalakan Apache dan MySQL.
2. Buka phpMyAdmin:
   - sudah punya database dari Praktikum 10: import `database_p11.sql` (akun uji lama di tabel users ikut terhapus karena belum punya password),
   - belum punya database: import `database.sql` saja.
3. Konfigurasi ada di `config.php` (default `root` tanpa password, database `latihan_oop`).
4. Buka `http://localhost/lab10_php_oop/`.

Kalau nama folder diganti, ubah `RewriteBase` di `.htaccess`. Link dan redirect di PHP sudah menyesuaikan otomatis.

## Perubahan tabel users
| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INT, auto increment | primary key |
| nama | VARCHAR(100) | |
| email | VARCHAR(120) | unik |
| password_hash | VARCHAR(255) | hasil `password_hash()` |
| role | VARCHAR(20) | default `user` |

## Struktur yang berubah
```
class/Auth.php           baru, cek login dan role
class/Database.php       + findUserByEmail, registerUser
class/Form.php           + token di form
index.php                session, route baru, proteksi
module/auth/             register, login, logout
module/dashboard/        halaman setelah login
module/profil/           nama, email, role
module/admin/kelola.php  kelola user, khusus admin
template/sidebar.php     menu sesuai status login
database_p11.sql         upgrade database
```

## Daftar route
| Route | Akses |
|---|---|
| artikel/index, kategori/index | semua orang |
| auth/register, auth/login | semua orang |
| auth/logout | tombol logout (POST) |
| dashboard/index, profil/index | harus login |
| artikel/tambah, ubah, hapus | harus login |
| kategori/tambah, ubah, hapus | harus login |
| admin/kelola | hanya admin |

Route di luar daftar menampilkan 404.

## Akun uji
| Email | Role |
|---|---|
| user@example.com | user |
| admin@example.com | admin |

Password dibuat sendiri waktu registrasi (minimal 8 karakter), tidak saya tulis di sini. Admin tidak bisa dipilih di form. Setelah daftar, ubah lewat phpMyAdmin lalu login ulang:
```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
```

## Cara kerjanya
1. Waktu registrasi, password diubah jadi hash dengan `password_hash()`.
2. Waktu login, akun dicari lewat email lalu dicek dengan `password_verify()`.
3. Kalau cocok, session ID diganti (`session_regenerate_id(true)`) dan data id, nama, email, role disimpan ke session.
4. `index.php` mengecek hak akses sebelum modul dijalankan. Menu yang disembunyikan saja tidak cukup, karena URL tetap bisa diketik manual.
5. Logout mengosongkan session, menghapus cookie, lalu `session_destroy()`.

Tambahan dari saya: semua form POST membawa token CSRF, dan logout memakai POST.

## Hasil pengujian
| No | Skenario | Hasil yang diharapkan |
|---|---|---|
| 1 | Buka auth/register | form tampil |
| 2 | Data kosong atau email tidak valid | ditolak |
| 3 | Password kurang dari 8 karakter | ditolak |
| 4 | Email sudah dipakai | "Email sudah terdaftar." |
| 5 | Registrasi valid | tersimpan, password berupa hash |
| 6 | Password salah | pesan umum, tidak masuk |
| 7 | Login benar | masuk dashboard |
| 8 | Dashboard tanpa login | dialihkan ke login |
| 9 | Refresh dashboard | tetap login |
| 10 | Logout lalu buka dashboard | ditolak |
| 11 | Route tidak terdaftar | 404 |
| 12 | User biasa buka admin/kelola | 403 |

## Screenshot Praktikum 11

Simpan bukti pengujian asli ke folder `screenshot/` dengan nama file berikut. Screenshot harus diambil dari aplikasi yang dijalankan di komputer sendiri, bukan gambar contoh.

| Nama file | Bukti yang ditampilkan |
|---|---|
| `p11-struktur.png` | Struktur folder project di VS Code (class, module/auth, module/dashboard, template, dan file utama) |
| `p11-registrasi.png` | Form registrasi pengguna |
| `p11-hash.png` | Tabel `users` di phpMyAdmin yang memperlihatkan kolom `password_hash` berisi hash, bukan password asli |
| `p11-login.png` | Form login |
| `p11-dashboard.png` | Dashboard setelah login yang menampilkan nama, email, dan role |
| `p11-logout.png` | Halaman login setelah logout berhasil |
| `p11-tanpa-login.png` | Bukti akses dashboard tanpa login dialihkan ke halaman login |
| `p11-role.png` | Bukti akun dengan role `user` ditolak saat membuka halaman admin (403) |

Catatan: folder screenshot juga berisi bukti Praktikum 10. Delapan screenshot Praktikum 11 di atas perlu ditambahkan setelah pengujian langsung.

## Kendala dan solusi
1. **Kolom password tidak bisa langsung NOT NULL.** Tabel users lama sudah ada dan akun lamanya tidak punya password. Solusinya kolom dibuat nullable dulu, akun uji lama dihapus, baru diubah jadi NOT NULL.
2. **Form tambah user lama jadi bentrok.** `form_input.php` dari Praktikum 10 tidak mengisi password dan bisa dibuka siapa saja. Sekarang dialihkan ke halaman admin.
3. **Headers already sent.** Redirect dari dalam modul bisa gagal kalau template sudah tercetak, jadi output ditampung dulu dengan `ob_start()`.

## Jawaban pertanyaan pemahaman
1. Autentikasi memastikan siapa penggunanya, otorisasi menentukan apa yang boleh dia lakukan.
2. Kalau database bocor, password asli langsung ketahuan.
3. `password_hash()` membuat hash, `password_verify()` mencocokkan password dengan hash.
4. `session_start()` memulai atau melanjutkan session. Harus sebelum output karena mengirim cookie lewat header.
5. Supaya session ID lama tidak bisa dipakai orang lain (session fixation).
6. Data seperlunya seperti id, nama, email, role. Bukan password atau hash.
7. Karena pengguna bisa langsung mengetik URL.
8. Menyembunyikan menu cuma soal tampilan, membatasi route benar-benar menolak aksesnya.
9. Supaya orang tidak bisa mendaftar sebagai admin.
10. Email dan password dikirim, server mencari akun, `password_verify()`, session dibuat, redirect ke dashboard, router cek login, dashboard tampil.
