# TanggapEquip

Aplikasi inventaris peralatan untuk internal. Dibuat dengan Laravel 12, Blade, MySQL, AdminLTE 4 (Bootstrap 5) dan Spatie Laravel Permission.

Fitur utama:

- Banyak lokasi (gudang, truk, lemari, dll) dengan jenis lokasi yang bisa diatur admin
- Master barang dengan SKU, satu barang bisa ditempatkan di beberapa lokasi dengan stok masing-masing
- Peminjaman alat: pengajuan, persetujuan, serah terima, pengembalian
- Permintaan stok: pengajuan, persetujuan, pengeluaran barang, semua perubahan stok tercatat di mutasi
- Pengecekan rutin: scan barcode lokasi (misal truk), isi checklist jumlah dan kondisi tiap alat
- Scan barcode Code 128 / QR lewat scanner USB, kamera HP/laptop atau upload gambar
- Cetak label barcode, export Excel per lokasi
- Role dan izin diatur dari halaman Role & akses

Dokumentasi lengkap ada di folder `docs/`:

- [Panduan pengguna](docs/PANDUAN_PENGGUNA.md)
- [Panduan kode](docs/PANDUAN_KODE.md)
- [Use case](docs/USE_CASES.md)
- [UML](docs/UML.md)

Versi PDF ada di `output/pdf/`.

## Persyaratan

- PHP 8.2+
- Composer
- Node.js dan npm
- MySQL 8 / MariaDB

## Instalasi

1. Buat database kosong, misalnya `inventory_max`.
2. Copy `.env.example` ke `.env`, lalu isi konfigurasi `DB_*`.
3. Isi `INITIAL_ADMIN_EMAIL` dan `INITIAL_ADMIN_PASSWORD` untuk akun admin pertama.
4. Jalankan:

```bash
composer install
npm install
php artisan key:generate
php artisan migrate --seed
npm run build
php artisan serve
```

Buka http://127.0.0.1:8000. Setelah akun admin terbuat, kosongkan lagi `INITIAL_ADMIN_PASSWORD` di `.env`.

Untuk development pakai `npm run dev` di terminal lain. Test: `php artisan test`.

## Data demo

```bash
php artisan db:seed --class=DemoSeeder
```

Hanya jalan di `APP_ENV=local` atau `testing` dan tidak menghapus data yang sudah ada. Barcode contoh untuk pengecekan: `DEMO-TRUCK-PATROL-01`.

Semua akun demo pakai password `Demo12345!`:

| Role | Email |
| --- | --- |
| Administrator | `demo.admin@tanggapequip.test` |
| Petugas Gudang A | `demo.pinjam@tanggapequip.test` |
| Petugas Gudang B | `demo.stok@tanggapequip.test` |
| Petugas Pemeriksaan | `demo.cek@tanggapequip.test` |
| Pemohon | `demo.pemohon@tanggapequip.test` |

Jangan jalankan seeder demo di server production.

## Catatan

- Kamera untuk scan hanya bisa dipakai lewat HTTPS atau `localhost`. Kalau akses dari HP, server harus pakai HTTPS. Scanner USB dan upload gambar tetap bisa dipakai tanpa kamera.
- Barang atau lokasi yang sudah punya riwayat transaksi tidak dihapus permanen, tapi diarsipkan supaya data lama tetap bisa dibuka.
- Pengeluaran stok dan serah terima alat dicek ulang di dalam transaksi database, jadi stok tidak bisa minus walaupun ada dua permintaan bersamaan.
- Rate limit: login 5x per menit per email/IP, aksi tulis 30x per menit, halaman scan 120x per menit.

## Struktur

- `app/Services/InventoryWorkflow.php` - logika status, ketersediaan dan mutasi stok
- `app/Services/InspectionWorkflow.php` - logika pengecekan
- `app/Http/Controllers/` - controller
- `database/migrations/` - skema database
- `database/seeders/` - role, izin, akun admin awal dan data demo
- `resources/views/` - tampilan Blade
