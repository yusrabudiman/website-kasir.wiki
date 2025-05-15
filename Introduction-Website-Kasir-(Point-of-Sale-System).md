Website Kasir merupakan sistem Point of Sale berbasis PHP yang dilengkapi dengan manajemen inventaris, autentikasi pengguna, dan pelacakan penjualan.

---

## 1. Fitur Utama

- **Manajemen Produk & Stok**: Tambah, edit, hapus produk, dan kelola stok barang.
- **Transaksi Penjualan (POS)**: Proses transaksi penjualan dengan pencatatan otomatis.
- **Manajemen Pengguna**: Hak akses dan autentikasi untuk admin, kasir, dan user lain.
- **Laporan Penjualan**: Laporan harian, bulanan, dan ekspor data (termasuk ke Excel).
- **Audit Trail**: Pencatatan aktivitas penting untuk keamanan dan pelacakan.
- **Pengaturan Sistem**: Konfigurasi aplikasi sesuai kebutuhan toko.

---

## 2. Persyaratan Sistem

- PHP 7.4 atau lebih tinggi
- MySQL 5.7 atau lebih tinggi
- Composer
- Node.js & npm

---

## 3. Cara Pemasangan

### a. Clone Repository

```bash
htdocs
git clone https://github.com/yusrabudiman/website-kasir.git
cd website-kasir

```

### b. Instalasi Dependency PHP

```bash
composer install
```

### c. Instalasi Dependency JavaScript

```bash
npm install
```

### d. Setup Database

1. Buat database baru, misal: `pos_db`
2. Import skema database:
   ```bash
   mysql -u root -p pos_db < database/schema.sql
   ```

### e. Konfigurasi Lingkungan

1. Salin file `.env.example` menjadi `.env`
2. Edit `.env` dan sesuaikan kredensial database

### f. Menjalankan Aplikasi

- Untuk development:
  ```bash
  php -S localhost:8000
  ```
- Untuk produksi: Konfigurasikan virtual host Apache/Nginx ke root project

---

## 4. Pengembangan & Build Frontend

- Untuk development assets:
  ```bash
  npm run dev
  ```
- Untuk produksi:
  ```bash
  npm run build
  ```

---

## 5. Troubleshooting

- Jika ada error "Class not found":
  ```bash
  composer dump-autoload
  ```
- Jika ada masalah permission:
  ```bash
  chmod -R 755 vendor
  ```
- Jika ada error pada node_modules:
  ```bash
  rm -rf node_modules
  npm install
  ```

---
Setelah pemasangan, Anda akan mendapatkan aplikasi kasir berbasis web yang siap digunakan untuk:
- Mengelola produk dan stok
- Melakukan transaksi penjualan
- Melihat dan mengekspor laporan penjualan
- Mengelola pengguna dan hak akses
- Melacak aktivitas penting dalam sistem
