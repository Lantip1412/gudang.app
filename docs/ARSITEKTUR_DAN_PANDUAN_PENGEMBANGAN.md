# Arsitektur & Panduan Pengembangan — Gudang App

Dokumen ini merangkum konfigurasi lingkungan, paket terpasang, serta panduan pengembangan lanjutan untuk proyek **Gudang App** berbasis Laravel 12.

## 1. Konfigurasi Lingkungan (`.env`)

Salin `.env.example` menjadi `.env` (file `.env` sudah dikecualikan di `.gitignore` dan **tidak boleh** di-commit ke repositori).

### Konfigurasi Database

Secara bawaan aplikasi menggunakan SQLite (`DB_CONNECTION=sqlite`). Untuk beralih ke MySQL, perbarui bagian berikut di `.env` lokal Anda:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gudang_app
DB_USERNAME=root
DB_PASSWORD=
```

### Konfigurasi Cloudinary (Penyimpanan Gambar Produk)

Repositori ini telah menyertakan paket `cloudinary-labs/cloudinary-laravel: ^3.0`. Tambahkan variabel berikut pada file `.env` lokal saat menggunakan unggah gambar ke Cloudinary:

```dotenv
CLOUDINARY_URL=cloudinary://<API_KEY>:<API_SECRET>@<CLOUD_NAME>
CLOUDINARY_UPLOAD_PRESET=
```

> **Keamanan:** Jangan pernah menuliskan nilai asli `API_KEY` atau `API_SECRET` di dalam kode sumber atau dokumentasi.

## 2. Daftar Skrip Penting

| Perintah | Deskripsi |
| :--- | :--- |
| `composer setup` | Instal dependensi PHP & JS, buat `.env`, generate `APP_KEY`, jalankan migrasi, dan build aset. |
| `composer dev` | Menjalankan `php artisan serve`, `queue:listen`, `pail`, dan `npm run dev` secara paralel via `concurrently`. |
| `composer test` | Membersihkan cache konfigurasi dan menjalankan seluruh suite PHPUnit. |
| `./vendor/bin/pint` | Memformat kode PHP secara otomatis mengikuti standar Laravel Pint. |

## 3. Status Saat Ini & Peta Jalan Pengembangan

### Kondisi Saat Ini
- Kerangka Laravel 12 aktif dengan rute dasar `GET /` → `resources/views/welcome.blade.php`.
- Migrasi bawaan tersedia untuk tabel `users`, `cache`, dan `jobs`.
- Paket Cloudinary Laravel dan Tailwind CSS v4 sudah terkonfigurasi.

### Usulan Modul Lanjutan
1. **Autentikasi & Hak Akses:** Admin Gudang dan Operator Stok.
2. **Master Data Barang & Kategori:** CRUD barang, kode SKU, satuan, stok minimum, dan foto produk (via Cloudinary).
3. **Transaksi Stok:** Pencatatan barang masuk (*inbound*), barang keluar (*outbound*), dan riwayat mutasi stok.
4. **Laporan & Ekspor:** Rekap stok terkini, peringatan stok menipis, serta ekspor PDF/Excel.
