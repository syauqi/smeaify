# Smeaify

Smeaify is a school website with a small admin panel for student records, schedules, subject enrollment and grades. It was made in 2020 as a student project for a vocational high school (SMK), in plain PHP without a framework. It is not an official school website.

Bahasa Indonesia: lihat [ringkasan di bawah](#ringkasan-bahasa-indonesia).

![smeaify-preview](https://user-images.githubusercontent.com/46257169/173156058-c94863d6-c9fb-4d68-a9a1-0583f549440e.png)

## Status

This project was archived in December 2026 and is read-only. You can still read, download and fork the code.

**Do not put it online as it is.** Access checks are missing, the login and password handling is weak, and the database code is unsafe. Use it on your own computer to learn from, not for real records.

## What it does

The pages are in Indonesian.

**Public pages:** home, about, gallery and contact. These are static HTML.

**Students** can:

- register and log in
- see the list of teachers, schedules and rooms
- enroll in a subject ("kontrak mapel")
- see their own subjects and grades
- edit their own profile

**Admins** can:

- see, edit and delete students
- add, edit and delete teachers, schedules, rooms, subjects, enrollments and grades (A to E)

There is no login for teachers or lecturers. An admin enters the grades.

## Built with

- Plain PHP with `mysqli`
- MySQL or MariaDB
- Bootstrap 4 (4.0.0 on the public pages, 4.3.1 on the login pages and in the panel)
- jQuery (2.1.4 on the public pages, 3.3.1 in the panel) and DataTables 1.10.20
- Argon Dashboard 1.1.0 for the panel, and the Colorlib template "Arcade" for the public pages

## Run it locally

The code was written for PHP 7. The SQL file was exported with PHP 7.2 and MariaDB 10.1, so a XAMPP version with PHP 7 is the closest match. PHP 7 no longer gets security updates, so use it only on your own computer.

1. Open a terminal in your web server folder (`htdocs` in XAMPP) and clone the project:

   ```bash
   git clone https://github.com/syauqi/smeaify.git
   cd smeaify
   ```

2. Start Apache and MySQL. Create a database named `smeaify` and import `database/smeaify.sql`. You can do this in phpMyAdmin or in a terminal (not PowerShell):

   ```bash
   mysql -u root -e "CREATE DATABASE smeaify"
   mysql -u root smeaify < database/smeaify.sql
   ```

3. The default database login is user `root` with an empty password. If yours is different, change it in all three files:

   - `koneksi.php`
   - `admin/example/koneksi.php`
   - `admin/mahasiswa/koneksi.php`

4. Make a copy of `index.html` and name it `index.php`. Many links, and the redirect after a failed login, go to `index.php`, but that file was never in the project.

   ```bash
   cp index.html index.php
   ```

5. Open `http://localhost/smeaify/`. Keep the internet on, because some scripts load from a CDN.

### Accounts

- **Admin:** the sample admin account is in the SQL file, and its password must be changed. Open the `login` table in phpMyAdmin and set your own username and password. Then log in at `http://localhost/smeaify/admin-login.php`.
- **Student:** register at `http://localhost/smeaify/registration.php`. The student number (NIS) must be 9 digits or less. The page does not show a success message. Then log in at `http://localhost/smeaify/login.php` with your username, not your email, because the student pages look up your data by username.

To try the grades, enroll the student in a subject first. The grade form only lists students who have an enrollment.

## Known limits

- Some menu links go to `jurusan.html` and `404.php`, which do not exist.
- Three public pages (`service.html`, `blog.html` and `element.html`) are demo pages left over from the template.
- Some student pages show "Edit" and "Hapus" (delete) items that lead to missing pages.
- If a new enrollment or grade is not saved, check the SQL mode of your database. The forms send an empty ID, which strict mode refuses.
- After some forms are saved, you may see a "headers already sent" warning instead of a redirect.
- The contact form does not send anything.
- The panel pages load an error tracking script (TrackJS) that came with the theme, and the public pages load a Tidio chat box. Remove both if you reuse the code.
- There are no automated tests.

## Credits

- Made by [Syauqizaidan Khairan Khalaf](https://github.com/syauqi).
- Panel theme: [Argon Dashboard](https://www.creative-tim.com/product/argon-dashboard) by Creative Tim (MIT).
- Public pages: "Arcade - Architecture" template by [Colorlib](https://colorlib.com) (CC BY 3.0).
- If this project helped you, you can support the author on [Trakteer](https://trakteer.id/syaufy).

## License

The [MIT licence](LICENSE) covers the author's own code. The bundled themes, images and libraries keep their own licences.

## Ringkasan (Bahasa Indonesia)

Smeaify adalah website sekolah dengan panel admin sederhana untuk data siswa, guru, jadwal, ruangan, mata pelajaran, kontrak mapel dan nilai. Dibuat tahun 2020 sebagai project siswa SMK dengan PHP tanpa framework. Ini bukan website resmi sekolah. Tidak ada login untuk guru atau dosen, jadi nilai diisi oleh admin.

**Status (Desember 2026):** diarsipkan dan hanya bisa dibaca. Jangan dipasang di internet apa adanya, karena keamanannya belum cukup. Pakai hanya untuk belajar di komputer sendiri.

Cara menjalankan:

1. Pasang XAMPP dengan PHP 7, lalu clone project ini ke folder `htdocs`.
2. Buat database `smeaify`, lalu import `database/smeaify.sql` lewat phpMyAdmin.
3. Jika user atau password MySQL kamu berbeda, ubah di tiga file `koneksi.php` pada langkah 3 di atas.
4. Salin `index.html` menjadi `index.php`.
5. Buka `http://localhost/smeaify/`. Daftar siswa di `registration.php`, lalu login di `login.php` dengan username.
6. Akun admin contoh ada di file SQL. Ganti password-nya di tabel `login`, lalu masuk lewat `admin-login.php`.
