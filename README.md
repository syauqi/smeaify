# Smeaify

Smeaify adalah website sekolah dengan panel admin sederhana untuk mengelola data siswa, jadwal, kontrak mata pelajaran (mapel), dan nilai. Website ini dibuat pada tahun 2020 sebagai project siswa untuk sebuah SMK, dengan PHP native tanpa framework. Ini bukan website resmi sekolah.

![smeaify-preview](https://user-images.githubusercontent.com/46257169/173156058-c94863d6-c9fb-4d68-a9a1-0583f549440e.png)

## Status

Repo ini diarsipkan pada Desember 2026 dan hanya bisa dibaca (read-only). Kamu tetap bisa membaca, mendownload, dan mem-fork kodenya.

**Jangan dipasang di internet apa adanya.** Pengecekan aksesnya tidak ada, penanganan login dan password-nya lemah, dan kode database-nya tidak aman. Pakai di komputer sendiri untuk belajar, bukan untuk menyimpan data asli.

## Fitur Tersedia

Tampilan website ini berbahasa Indonesia.

**Halaman publik:** beranda, tentang, galeri, dan kontak. Semuanya HTML statis.

**Siswa** bisa:

- daftar dan login
- melihat daftar guru, jadwal, dan ruangan
- mengambil mata pelajaran ("kontrak mapel")
- melihat mapel dan nilai miliknya sendiri
- mengedit profilnya sendiri

**Admin** bisa:

- melihat, mengedit, dan menghapus data siswa
- menambah, mengedit, dan menghapus data guru, jadwal, ruangan, mapel, kontrak mapel, dan nilai (A sampai E)

Tidak ada login untuk guru atau dosen. Nilai diisi oleh admin.

## Dibuat Dengan

- PHP native dengan `mysqli`
- MySQL atau MariaDB
- Bootstrap 4 (4.0.0 di halaman publik, 4.3.1 di halaman login dan di panel)
- jQuery (2.1.4 di halaman publik, 3.3.1 di panel) dan DataTables 1.10.20
- Argon Dashboard 1.1.0 untuk panel, dan template Colorlib "Arcade" untuk halaman publik

## Cara Menjalankan di Komputer Sendiri

Kodenya ditulis untuk PHP 7. File SQL-nya diekspor dengan PHP 7.2 dan MariaDB 10.1, jadi versi XAMPP yang paling cocok adalah yang memakai PHP 7. PHP 7 sudah tidak mendapat update keamanan, jadi pakai hanya di komputer sendiri.

1. Buka terminal di folder web server kamu (`htdocs` di XAMPP), lalu clone project ini:

   ```bash
   git clone https://github.com/syauqi/smeaify.git
   cd smeaify
   ```

2. Jalankan Apache dan MySQL. Buat database dengan nama `smeaify`, lalu import `database/smeaify.sql`. Kamu bisa melakukannya di phpMyAdmin atau di terminal (jangan pakai PowerShell):

   ```bash
   mysql -u root -e "CREATE DATABASE smeaify"
   mysql -u root smeaify < database/smeaify.sql
   ```

3. Login database bawaannya adalah user `root` dengan password kosong. Kalau punyamu berbeda, ubah di ketiga file ini:

   - `koneksi.php`
   - `admin/example/koneksi.php`
   - `admin/mahasiswa/koneksi.php`

4. Salin `index.html` dan beri nama `index.php`. Banyak link mengarah ke `index.php`, begitu juga redirect setelah login gagal, padahal file itu tidak pernah ada di project ini.

   ```bash
   cp index.html index.php
   ```

5. Buka `http://localhost/smeaify/`. Pastikan internet tetap menyala, karena sebagian script dimuat dari CDN.

### Akun

- **Admin:** akun admin contoh ada di file SQL, dan password-nya harus diganti. Buka tabel `login` di phpMyAdmin, lalu isi username dan password kamu sendiri. Setelah itu, login di `http://localhost/smeaify/admin-login.php`.
- **Siswa:** daftar di `http://localhost/smeaify/registration.php`. NIS maksimal 9 digit. Halaman ini tidak menampilkan pesan berhasil. Setelah itu, login di `http://localhost/smeaify/login.php` dengan username, bukan email, karena halaman siswa mencari data kamu berdasarkan username.

Kalau ingin mencoba fitur nilai, buat dulu kontrak mapel untuk siswa tersebut. Form nilai hanya menampilkan siswa yang sudah punya kontrak mapel.

## Keterbatasan

- Beberapa link di menu mengarah ke `jurusan.html` dan `404.php`, padahal kedua file itu tidak ada.
- Tiga halaman publik (`service.html`, `blog.html`, dan `element.html`) adalah halaman demo bawaan template.
- Beberapa halaman siswa menampilkan menu "Edit" dan "Hapus" yang mengarah ke halaman yang tidak ada.
- Kalau kontrak mapel atau nilai baru tidak tersimpan, cek SQL mode di database kamu. Form-nya mengirim ID kosong, dan itu ditolak oleh strict mode.
- Setelah menyimpan data di beberapa form, kamu mungkin malah melihat peringatan "headers already sent", bukan redirect.
- Form kontak tidak mengirim apa pun.
- Halaman panel memuat script pelacak error (TrackJS) bawaan tema, dan halaman publik memuat kotak chat Tidio. Hapus keduanya kalau kamu memakai ulang kodenya.
- Tidak ada automated test.

## Kredit

- Dibuat oleh [Syauqizaidan Khairan Khalaf](https://github.com/syauqi).
- Tema panel: [Argon Dashboard](https://www.creative-tim.com/product/argon-dashboard) oleh Creative Tim (MIT).
- Halaman publik: template "Arcade - Architecture" oleh [Colorlib](https://colorlib.com) (CC BY 3.0).
- Kalau project ini membantu kamu, kamu bisa mendukung saya di [Trakteer](https://trakteer.id/syaufy).

## Lisensi

[Lisensi MIT](LICENSE) berlaku untuk kode yang saya tulis sendiri. Tema, gambar, dan library yang disertakan tetap mengikuti lisensinya masing-masing.
