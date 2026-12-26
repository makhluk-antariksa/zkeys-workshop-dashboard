# Zkeys Workshop — Dashboard Manajemen Customer & Transaksi

Aplikasi web berbasis **Laravel 12** untuk mengelola data pelanggan (*customers*) dan transaksi layanan *custom mechanical keyboard* pada **Zkeys Workshop Keyboard Builder**. Project ini dilengkapi halaman *Dashboard* ringkasan operasional, CRUD pelanggan beserta riwayat belanjanya, serta pencatatan transaksi layanan lengkap dengan status pengerjaan (`Pending` / `Selesai`).

## 🎥 Video Demo
Tonton walkthrough aplikasi dan penjelasan fitur di YouTube:
- **[Demo Aplikasi Zkeys Workshop (YouTube)](https://www.youtube.com/watch?v=Z0HEJb3Gk6c)**

## ✨ Fitur Utama
- **Dashboard Ringkasan**
  - Menampilkan jumlah transaksi berstatus *Pending*
  - Daftar **Recent Transactions** (5 transaksi terbaru) dengan tombol *View All*
  - Daftar **Recent Customers** dengan tombol *View All*
- **Manajemen Customer (CRUD)**
  - Tambah, lihat, edit, dan hapus data pelanggan
  - Halaman **Detail Customer** menampilkan ringkasan total transaksi, total pengeluaran (dari transaksi *Selesai*), jumlah transaksi *Pending*, serta riwayat transaksi pelanggan
- **Manajemen Transaksi (CRUD)**
  - Pencatatan transaksi layanan yang terelasi ke data pelanggan (misalnya *keyboard build*, *modding*, *lubing switches*)
  - Pengelolaan harga, tanggal transaksi, dan status (`Pending` / `Selesai`)
  - Validasi input form dan notifikasi *flash message* setiap aksi berhasil/gagal

## 🛠️ Tech Stack
- **Backend:** PHP `^8.2`, Laravel `^12.0`
- **Frontend:** Blade Template, Bootstrap 5.3 (CDN), Font Awesome 6 (CDN)
- **Database:** SQLite (default Laravel) atau MySQL/MariaDB

## 📁 Struktur Utama Project
```text
├── app/Http/Controllers/
│   ├── DashboardController.php
│   ├── CustomerController.php
│   └── TransactionController.php
├── app/Models/
│   ├── Customer.php
│   └── Transaction.php
├── database/
│   ├── migrations/        # Skema tabel customers & transactions
│   └── zkeys.sql          # Contoh dump SQL (opsional untuk MySQL)
├── resources/views/
│   ├── dashboard.blade.php
│   ├── customers/
│   ├── transactions/
│   └── layouts/app.blade.php
└── routes/web.php
```

---

## 🚀 Cara Menjalankan Project Laravel (Panduan Lengkap Step-by-Step)

Kalau sudah lama tidak menjalankan project Laravel, cukup ikuti langkah-langkah berikut dari awal sampai terbuka di browser.

### 1. Prasyarat
Pastikan di komputer sudah terinstall:
- **PHP >= 8.2** (bisa lewat Laragon, XAMPP, atau PHP standalone)
- **Composer** ([getcomposer.org](https://getcomposer.org/))
- **Git**

Cek cepat di terminal/CMD:
```bash
php -v
composer -V
```

### 2. Clone Repository
```bash
git clone https://github.com/makhluk-antariksa/zkeys-workshop-dashboard.git
cd zkeys-workshop-dashboard
```

### 3. Install Dependency PHP
```bash
composer install
```

### 4. Siapkan File `.env` dan App Key
- **Windows (CMD/PowerShell):**
  ```bash
  copy .env.example .env
  ```
- **macOS / Linux:**
  ```bash
  cp .env.example .env
  ```
Lalu generate application key:
```bash
php artisan key:generate
```

### 5. Siapkan Database
Kamu bisa pilih salah satu opsi di bawah ini:

**Opsi A — SQLite (Paling Cepat, Tanpa Perlu Nyalakan MySQL)**
Di file `.env`, biarkan `DB_CONNECTION=sqlite` (sudah default). Lalu buat file kosong `database/database.sqlite`:
```bash
# Windows PowerShell
New-Item database/database.sqlite -ItemType File -Force

# macOS / Linux
touch database/database.sqlite
```
Jalankan migrasi tabel:
```bash
php artisan migrate
```

**Opsi B — MySQL (Laragon / XAMPP)**
1. Nyalakan MySQL di Laragon/XAMPP.
2. Buat database baru bernama `zkeys` melalui phpMyAdmin atau MySQL CLI.
3. Ubah konfigurasi database di file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=zkeys
   DB_USERNAME=root
   DB_PASSWORD=
   ```
4. Jalankan salah satu:
   - Migrasi tabel kosong: `php artisan migrate`, **atau**
   - Import file contoh `database/zkeys.sql` melalui phpMyAdmin.

### 6. Jalankan Server Lokal
```bash
php artisan serve
```
*(Catatan: karena tampilan menggunakan Bootstrap 5 & Font Awesome via CDN, kamu tidak wajib menjalankan `npm install` atau `npm run build`.)*

### 7. Buka di Browser
Akses alamat berikut:
```text
http://127.0.0.1:8000
```
Aplikasi otomatis mengarahkan ke halaman `/dashboard`.

---

## 💡 Troubleshooting Singkat
- **Error `No application encryption key has been specified`:** Jalankan `php artisan key:generate`.
- **Error koneksi database:** Pastikan file `.env` sudah sesuai (untuk SQLite pastikan `database/database.sqlite` ada; untuk MySQL pastikan service MySQL menyala dan nama DB sesuai).
- **Perubahan `.env` tidak terbaca:** Hentikan server (`Ctrl+C`), jalankan `php artisan config:clear`, lalu jalankan `php artisan serve` lagi.

## 👤 Author
**Zaki Salman** — GitHub: [@makhluk-antariksa](https://github.com/makhluk-antariksa)
