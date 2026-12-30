# Screenshot Praktikum 11 - Autentikasi dan Manajemen Sesi PHP

Folder ini berisi dokumentasi screenshot project Praktikum 10/11 dan pengujian autentikasi.

## Bukti autentikasi yang sudah tersedia
- Form registrasi dan notifikasi registrasi berhasil
- Login dan dashboard
- Profil pengguna
- Logout
- Akses dashboard tanpa login ditolak
- Pengujian role user ke halaman admin (403)

## Catatan sebelum publikasi
Screenshot yang memperlihatkan nilai `password_hash` di tabel `users` belum disertakan. Ambil screenshot dari phpMyAdmin setelah akun terdaftar: buka database `latihan_oop` > tabel `users` > Browse, pastikan kolom `password_hash` terlihat dan nilainya berupa hash, bukan password asli. Simpan sebagai `08-password-hash-database.png` di folder ini.
