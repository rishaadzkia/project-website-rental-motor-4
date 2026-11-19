# ED.RENT — Website Rental Motor

ED.RENT adalah aplikasi web untuk melihat katalog motor, membuat dan mengelola pemesanan rental, serta mengelola armada dan pesanan melalui halaman admin. Aplikasi dibuat dengan Laravel dan menyediakan pembayaran online melalui Midtrans.

## Latar Belakang

Proses penyewaan motor melibatkan beberapa informasi yang perlu dikelola secara berurutan: data armada, ketersediaan pada tanggal tertentu, jadwal pengambilan dan pengembalian, pembayaran, serta status pesanan. Jika informasi tersebut dicatat atau dikonfirmasi secara terpisah, pelanggan dapat kesulitan mengetahui pilihan yang tersedia, sementara admin perlu mencocokkan jadwal dan memperbarui status pesanan secara manual. Kondisi ini juga meningkatkan risiko miskomunikasi atau benturan jadwal.

ED.RENT dikembangkan sebagai sarana untuk menyatukan alur tersebut dalam satu aplikasi, sehingga pelanggan dan admin dapat mengakses informasi pesanan yang sama sesuai perannya.

## Solusi

ED.RENT menyediakan alur rental berbasis web yang menghubungkan pelanggan dengan pengelolaan operasional admin. Pelanggan dapat melihat katalog, menentukan jadwal sewa dan metode pengambilan, lalu membayar melalui Midtrans. Aplikasi memeriksa benturan jadwal pemesanan dan menyediakan riwayat, status, serta invoice. Di sisi admin, dashboard menyediakan pengelolaan data motor dan pesanan, termasuk informasi operasional dan dokumen cetak.

Solusi ini dilengkapi registrasi dengan verifikasi Cloudflare Turnstile dan pilihan login menggunakan akun lokal atau Google. Dengan demikian, informasi katalog, pemesanan, pembayaran, dan tindak lanjut pesanan tersedia dalam satu alur aplikasi.

## Fitur

### Pelanggan

- Melihat katalog motor dan detail motor yang tersedia.
- Membuat akun menggunakan data identitas dan verifikasi Cloudflare Turnstile.
- Masuk dengan akun lokal atau Google.
- Memilih jadwal sewa, waktu pengambilan dan pengembalian, serta opsi ambil di lokasi atau pengantaran.
- Membayar pesanan melalui Midtrans dan melihat status pembayarannya.
- Melihat riwayat, detail, dan invoice pemesanan; membatalkan pesanan yang masih menunggu pembayaran.
- Memperbarui profil.

### Admin

- Melihat ringkasan operasional pada dashboard.
- Mengelola data motor dan status ketersediaannya.
- Memeriksa dan memperbarui pesanan pelanggan.
- Mengelola proses pengambilan/pengembalian dan catatan operasional.
- Mencetak invoice dan surat jalan.

## Teknologi

- PHP 8.2 atau lebih baru
- Laravel 12
- SQLite sebagai database bawaan konfigurasi contoh (database lain dapat dipilih melalui konfigurasi Laravel)
- Node.js dan npm
- Vite, Tailwind CSS, dan JavaScript
- Laravel Socialite untuk login Google
- Midtrans untuk pembayaran
- Cloudflare Turnstile untuk verifikasi pendaftaran

## Persiapan lokal

Pastikan PHP, Composer, Node.js, dan npm sudah terpasang. Dari direktori proyek, jalankan:

```bash
composer install
npm ci
cp .env.example .env
```

Buat file database SQLite jika belum ada, lalu siapkan aplikasi:

```bash
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
```

Perintah `migrate --seed` menjalankan migrasi dan mengisi data contoh, termasuk akun demo. Kredensial contoh didefinisikan di [UserSeeder](database/seeders/UserSeeder.php); gunakan hanya untuk pengembangan lokal dan jangan gunakan kredensial bawaan di lingkungan produksi.

### Integrasi layanan eksternal

Tambahkan kredensial ke `.env` sesuai layanan yang ingin diaktifkan. Jangan commit file `.env` atau membagikan secret key.

```dotenv
APP_NAME="ED.RENT"
APP_URL=http://localhost

TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI="${APP_URL}/auth/google/callback"

MIDTRANS_MERCHANT_ID=
MIDTRANS_CLIENT_KEY=
MIDTRANS_SERVER_KEY=
MIDTRANS_IS_PRODUCTION=false
```

- Buat site key dan secret key Turnstile untuk domain aplikasi.
- Daftarkan callback Google OAuth sesuai `GOOGLE_REDIRECT_URI`.
- Mulai dengan kredensial sandbox Midtrans. URL notifikasi transaksi yang dipakai aplikasi adalah `POST /midtrans/notification`; pastikan URL tersebut dapat dijangkau oleh Midtrans.
- Untuk database selain SQLite, sesuaikan variabel `DB_*` di `.env`, lalu jalankan migrasi.

Setelah mengubah konfigurasi, bersihkan cache konfigurasi bila perlu:

```bash
php artisan config:clear
```

## Menjalankan aplikasi

Untuk menjalankan server Laravel dan Vite, buka dua terminal dari direktori proyek.

Terminal pertama:

```bash
php artisan serve
```

Terminal kedua:

```bash
npm run dev
```

Atau gunakan skrip pengembangan Composer yang menjalankan server, queue worker, log viewer, dan Vite:

```bash
composer run dev
```

Buka URL yang ditampilkan oleh `php artisan serve` (secara default `http://127.0.0.1:8000`). Untuk membuat aset frontend siap produksi:

```bash
npm run build
```

## Perintah pengembangan

```bash
php artisan test
php artisan route:list
php artisan migrate
php artisan migrate:fresh --seed
```

`migrate:fresh` menghapus seluruh tabel sebelum membuat ulang database. Gunakan hanya pada database lokal atau lingkungan yang datanya boleh dihapus.

## Gambaran struktur

| Lokasi | Isi |
| --- | --- |
| `app/Http/Controllers/Auth/` | Registrasi, login, dan autentikasi Google |
| `app/Http/Controllers/User/` | Katalog motor dan alur pemesanan pelanggan |
| `app/Http/Controllers/Admin/` | Dashboard serta pengelolaan motor dan pesanan |
| `app/Models/` | Model pengguna, motor, dan pemesanan |
| `database/migrations/` | Skema dan perubahan database |
| `database/seeders/` | Data contoh untuk pengembangan |
| `resources/views/` | Halaman Blade untuk pelanggan, admin, dan autentikasi |
| `routes/web.php` | Rute halaman publik, pelanggan, dan admin |

## Peran kontributor

Rangkuman berikut dibuat berdasarkan area yang tampak pada riwayat commit repository; ini bukan penetapan jabatan formal. Silakan sesuaikan jika pembagian tugas tim berbeda.

| Kontributor | Fokus kontribusi |
| --- | --- |
| **rishaadzkia** | Alur pemesanan dan pembayaran Midtrans, status pesanan, autentikasi (termasuk Google), serta integrasi halaman pelanggan dan admin. |
| **Sulthan Afif** | Pengelolaan katalog dan data motor, alur pesanan pelanggan dan invoice, seeding data, serta pembaruan antarmuka. |

## Catatan produksi

- Atur `APP_ENV=production`, `APP_DEBUG=false`, URL HTTPS, dan secret layanan yang sesuai.
- Gunakan kredensial Midtrans produksi hanya setelah konfigurasi dan URL notifikasi produksi diverifikasi.
- Ganti atau hapus akun serta data demo dari seeder sebelum digunakan di lingkungan produksi.
- Jangan menaruh secret key, file `.env`, atau data identitas nyata dalam repository.
