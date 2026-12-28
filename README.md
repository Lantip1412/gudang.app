# Gudang App — Aplikasi Web Manajemen Gudang (Laravel 12)

Aplikasi web manajemen inventaris dan gudang yang dibangun menggunakan kerangka kerja **Laravel 12**, **PHP 8.2+**, **Tailwind CSS v4**, **Vite 7**, serta dukungan penyimpanan media berbasis cloud menggunakan **Cloudinary**.

> **Status Proyek:** Tahap fondasi kerangka (*project scaffold* Laravel 12 + integrasi paket Cloudinary & Tailwind CSS v4 telah terpasang dan siap dikembangkan ke modul manajemen barang, stok masuk/keluar, dan laporan).

## Teknologi yang Digunakan

| Lapisan | Teknologi |
| :--- | :--- |
| **Backend Framework** | Laravel 12 (`laravel/framework ^12.0`), PHP `^8.2` |
| **Frontend & Styling** | Blade Templates, Tailwind CSS v4 (`@tailwindcss/vite ^4.0`), Vite 7 |
| **Manajemen Media** | Cloudinary Laravel (`cloudinary-labs/cloudinary-laravel ^3.0`) |
| **Database** | SQLite (default pengembangan) / MySQL / PostgreSQL |
| **Pengujian & Kualitas Kode** | PHPUnit 11, Laravel Pint, Laravel Pail |

## Struktur Repositori

```text
.
├── app/                   # Model (User), Controller, dan Service Provider
├── bootstrap/             # Inisialisasi aplikasi & registrasi provider
├── config/                # Konfigurasi aplikasi, database, auth, filesystem, dll.
├── database/              # Migrasi, factory, dan seeder
├── docs/                  # Dokumentasi arsitektur & panduan pengembangan
├── public/                # Entry point publik (index.php) dan aset statis
├── resources/             # Template Blade (views), CSS (Tailwind v4), dan JS
├── routes/                # Definisi rute web (routes/web.php) & console
├── tests/                 # Pengujian Feature & Unit (PHPUnit)
├── composer.json          # Dependensi PHP & skrip setup/dev/test
├── package.json           # Dependensi frontend & skrip Vite
└── vite.config.js         # Konfigurasi bundler Vite + Tailwind CSS
```

## Prasyarat

- **PHP 8.2+** beserta ekstensi standar Laravel (`pdo`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json`, `fileinfo`).
- **Composer 2.x**
- **Node.js 20+** dan **npm**
- Akun **Cloudinary** (opsional, diperlukan saat mengaktifkan unggah media produk).

## Instalasi & Menjalankan Secara Lokal

### Opsi 1 — Menggunakan Skrip Otomatis Composer (`composer setup`)

```bash
git clone https://github.com/Lantip1412/gudang.app.git
cd gudang.app
composer setup
```

### Opsi 2 — Instalasi Langkah demi Langkah

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
```

### Menjalankan Mode Pengembangan

Jalankan server PHP, antrean (*queue*), log (*pail*), dan Vite secara bersamaan:

```bash
composer dev
```

Atau jalankan secara terpisah:

```bash
php artisan serve
npm run dev
```

Akses aplikasi melalui `http://127.0.0.1:8000`.

## Menjalankan Pengujian

```bash
composer test
```

## Dokumentasi Lengkap

Lihat [`docs/ARSITEKTUR_DAN_PANDUAN_PENGEMBANGAN.md`](docs/ARSITEKTUR_DAN_PANDUAN_PENGEMBANGAN.md) untuk panduan konfigurasi `.env` (termasuk variabel Cloudinary & MySQL), struktur modul yang direncanakan, serta standar *coding* Laravel.
