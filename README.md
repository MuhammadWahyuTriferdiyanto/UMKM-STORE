<div align="center">

# 🏪 UMKMStore

### Platform Toko Online UMKM Lokal Indonesia

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Midtrans](https://img.shields.io/badge/Midtrans-Payment-00AED6?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

> Platform belanja UMKM lokal berbasis web dengan fitur lengkap — Admin Panel, pembayaran Midtrans, keranjang belanja, dan manajemen pesanan real-time.

[Demo](#) · [Dokumentasi](#instalasi) · [Laporan Bug](#)

</div>

---

## 📸 Screenshots

| Halaman | Preview |
|---------|---------|
| 🏠 Beranda | Hero section + produk unggulan + kategori |
| 🛍 Katalog | Filter, search, sorting produk |
| 🛒 Keranjang | Manajemen item + update qty real-time |
| 💳 Checkout | Form alamat + pilih kurir + Midtrans |
| 🛡 Admin | Dashboard statistik + kelola produk & order |

---

## ✨ Fitur Lengkap

### 👤 Untuk Pembeli (User)
| Fitur | Keterangan |
|-------|-----------|
| 🔐 Register & Login | Autentikasi dengan remember me |
| 🏠 Beranda | Produk unggulan, terbaru & kategori |
| 🔍 Cari Produk | Search + filter kategori + sorting |
| 📦 Detail Produk | Galeri foto, rating, ulasan pembeli |
| 🛒 Keranjang | Tambah, ubah qty, hapus — update real-time |
| 📋 Checkout | Form alamat + pilih kurir (JNE, JNT, SiCepat) |
| 💳 Pembayaran | Midtrans: transfer bank, e-wallet, QRIS, kartu kredit |
| 📬 Riwayat Order | Tracking status pesanan real-time |

### 🛡 Untuk Admin
| Fitur | Keterangan |
|-------|-----------|
| 📊 Dashboard | Statistik revenue, order, produk, user |
| 📦 Kelola Produk | CRUD + upload foto + diskon + stok |
| 🛒 Kelola Pesanan | Update status + input nomor resi |
| 👥 Kelola User | Lihat data + aktif/nonaktifkan akun |
| 🏆 Produk Terlaris | Laporan produk paling banyak terjual |

---

## 🗄️ Database Schema

```
users           → data pengguna & admin (role: admin/user)
categories      → kategori produk
products        → produk (harga, diskon, stok, foto)
orders          → pesanan + info pengiriman + data Midtrans
order_items     → item dalam pesanan (snapshot harga saat order)
carts           → keranjang belanja per user
reviews         → ulasan & rating produk
```

---

## 🚀 Instalasi

### Requirement
- PHP >= 8.2
- Composer
- MySQL / MariaDB
- Node.js (opsional)
- Akun [Midtrans Sandbox](https://dashboard.sandbox.midtrans.com)

### Langkah-langkah

```bash
# 1. Buat project Laravel 12
composer create-project laravel/laravel umkm-store
cd umkm-store

# 2. Install package Midtrans
composer require midtrans/midtrans-php

# 3. Copy semua file dari repo ini ke project Laravel

# 4. Copy file environment
cp .env.example .env
php artisan key:generate
```

### Konfigurasi `.env`

```env
APP_NAME=UMKMStore
APP_URL=http://localhost:8000
SESSION_DRIVER=file

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=umkm_store
DB_USERNAME=root
DB_PASSWORD=

# Ambil dari dashboard.sandbox.midtrans.com → Settings → Access Keys
MIDTRANS_SERVER_KEY=SB-Mid-server-xxxxxxxxxxxx
MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxxxxxxxxxx
MIDTRANS_IS_PRODUCTION=false
```

### Daftarkan Middleware di `bootstrap/app.php`

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias([
        'admin' => \App\Http\Middleware\AdminMiddleware::class,
    ]);
})
```

### Migrasi & Jalankan

```bash
php artisan migrate:fresh --seed
php artisan storage:link
php artisan serve
```

Buka browser: **http://localhost:8000** 🎉

---

## 🔑 Akun Demo

| Role  | Email           | Password |
|-------|-----------------|----------|
| 👑 Admin | admin@umkm.com | password |
| 👤 User  | user@umkm.com  | password |

---

## 💳 Testing Pembayaran Midtrans

Gunakan kartu kredit dummy untuk Sandbox:

```
Nomor Kartu : 4811 1111 1111 1114
CVV         : 123
Expired     : 01/25
OTP         : 112233
```

Atau gunakan metode Virtual Account / QRIS di tampilan Snap Midtrans.

---

## 📁 Struktur Project

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/          → LoginController, RegisterController
│   │   ├── Admin/         → Dashboard, Product, Order, User
│   │   └── User/          → Home, Product, Cart, Order
│   └── Middleware/
│       └── AdminMiddleware.php
└── Models/
    → User, Category, Product, Order, OrderItem, Cart, Review

resources/views/
├── layouts/               → app.blade.php, admin.blade.php
├── auth/                  → login, register
├── user/                  → home, products, cart, orders
├── admin/                 → dashboard, products, orders, users
└── components/            → product-card

database/
├── migrations/            → 5 tabel lengkap
└── seeders/               → data demo siap pakai

routes/
└── web.php                → auth + user + admin routes
```

---

## 🛣️ Routes

### User
| Method | URL | Aksi |
|--------|-----|------|
| GET | `/` | Beranda |
| GET | `/products` | Katalog produk |
| GET | `/products/{slug}` | Detail produk |
| GET | `/cart` | Keranjang |
| POST | `/cart/add` | Tambah ke keranjang |
| GET | `/checkout` | Halaman checkout |
| GET | `/orders` | Riwayat pesanan |

### Admin
| Method | URL | Aksi |
|--------|-----|------|
| GET | `/admin/dashboard` | Dashboard |
| GET | `/admin/products` | Kelola produk |
| GET | `/admin/orders` | Kelola pesanan |
| GET | `/admin/users` | Kelola user |

---

## 🧰 Tech Stack

| Teknologi | Versi | Kegunaan |
|-----------|-------|---------|
| Laravel | 12 | Backend framework |
| PHP | 8.2+ | Server-side language |
| Tailwind CSS | 3 (CDN) | UI styling |
| MySQL | 8.0 | Database |
| Midtrans | Latest | Payment gateway |
| JavaScript | Vanilla | Interaktivitas UI |

---

## 📜 Lisensi

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan.

---

<div align="center">

Dibuat dengan ❤️ untuk mendukung **UMKM Indonesia** 🇮🇩

⭐ Kasih bintang kalau project ini membantu!

</div>
