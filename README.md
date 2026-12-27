# Projek Simulasi Web Bioskop

Simulasi web bioskop berbasis PHP + MySQL: pengunjung melihat daftar film dan jadwal tayang, admin mengelola film, jadwal, dan pengguna.

## Fitur

- Beranda, daftar film, detail film, dan jadwal tayang
- Registrasi dan login pengguna
- Panel admin: CRUD film, atur jadwal, kelola pengguna, ekspor data
- Poster film dan aset tampilan di folder `image/`

## Teknologi

- PHP native, MySQL/MariaDB, CSS per halaman

## Menjalankan lokal

1. Jalankan XAMPP/Laragon (Apache + MySQL).
2. Buat database proyek dan impor skema SQL-nya.
3. Salin folder `Projek_Bioskop.com/` ke `htdocs`, sesuaikan koneksi di `Projek_Bioskop.com/service/database.php`.
4. Buka `http://localhost/Projek_Bioskop.com/`.

## Struktur

```text
Projek_Bioskop.com/
├── index.php, Jadwal.php, signin.php, signup.php, logout.php
├── Admin.com/     # CRUD film, jadwal, user, ekspor
├── service/       # koneksi database
├── css/           # gaya per halaman
├── image/         # poster & aset
└── layout/        # potongan tampilan bersama
```
