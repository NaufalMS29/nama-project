# REST API Sistem Informasi Penjualan - Warung Kepin

> **REST API Sistem Informasi Penjualan Warung Kepin** adalah layanan backend yang dibangun menggunakan framework Laravel. API ini berfungsi untuk mengelola operasional transaksi harian warung, meliputi autentikasi pengguna (Admin/Kasir), manajemen data kategori dan produk (inventaris), pencatatan transaksi penjualan, serta rekapitulasi laporan penjualan secara terstruktur dalam format JSON.

---

## Prasyarat

>Sebelum memulai instalasi, pastikan sistem Anda telah memenuhi kebutuhan berikut:

- **PHP** >= 8.4 (Sesuai versi Laravel yang digunakan)
- **Composer** (Manajer dependensi PHP)
- **MySQL** (Database)
- **Git**

---

## Panduan Instalasi

>Ikuti langkah-langkah berikut untuk menjalankan proyek ini di mesin lokal (Localhost).

### 1. Clone Repository

```bash
git clone https://github.com/NaufalMS29/nama-project.git
cd nama-project
```

### 2. Install Dependensi PHP (Composer)

>Install semua library backend laravel:

```bash
composer install
```

### 3. Konfigurasi Environment (.env)

>Untuk Windows:

```bash
copy .env.example .env
```

>Untuk Mac/Linux:

```bash
cp .env.example .env
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Setup Database

```bash
php artisan migrate

# dan seeder

php artisan db:seed

# atau langsung keduanya

php artisan migrate --seed
```

### 6. Jalankan Server

```bash
php artisan serve
```

---

# Alur Penggunaan

### 1. Akses endpoint `POST /api/login` menggunakan kredensial yang valid untuk mendapatkan **Bearer Token** autentikasi.

### 2. Masukkan _Bearer Token_ tersebut ke dalam _Header_ (`Authorization: Bearer <token>`) pada setiap _request_ ke endpoint yang dilindungi.

### 3. Akses endpoint `/api/kategori` dan `/api/produk` untuk mengelola data barang dan mengecek ketersediaan stok.

### 4. Akses endpoint `POST /api/transaksi` untuk mencatat pembelian pelanggan (stok produk akan berkurang secara otomatis).

### 5. Akses endpoint `GET /api/transaksi` atau `GET /api/laporan` untuk melihat riwayat transaksi dan rekapitulasi penjualan.

---

## Endpoint
| Method | URL | Deskripsi | Hasil |
| --- | --- | --- | --- |
| POST | `http://localhost:8000/api/login` | Autentikasi pengguna untuk mendapatkan token | `{ "status": "success", "token": "1|laravel_sanctum..." }` |
| GET | `http://localhost:8000/api/produk` | Menampilkan semua daftar produk warung | `{ "status": "success", "data": [{ "id": 1, "nama": "Beras 5kg", "harga": 65000, "stok": 20 }] }` |
| POST | `http://localhost:8000/api/produk` | Menambahkan data produk baru | `{ "status": "success", "message": "Produk berhasil ditambahkan", "data": { "id": 2, ... } }` |
| PUT | `http://localhost:8000/api/produk/{id}` | Memperbarui data atau stok produk tertentu | `{ "status": "success", "message": "Produk berhasil diperbarui" }` |
| DELETE | `http://localhost:8000/api/produk/{id}` | Menghapus data produk berdasarkan ID | `{ "status": "success", "message": "Produk berhasil dihapus" }` |
| GET | `http://localhost:8000/api/transaksi` | Menampilkan riwayat seluruh transaksi penjualan | `{ "status": "success", "data": [{ "id": 1, "kode_transaksi": "TRX-001", "total": 130000 }] }` |
| POST | `http://localhost:8000/api/transaksi` | Membuat transaksi penjualan baru | `{ "status": "success", "message": "Transaksi berhasil disimpan", "data": { "id": 2, ... } }` |

---

## ERD
![ERD](docs/diagram/ERD_TokoKevin.png)


## Class Diagram
![Class Diagram](docs/diagram/Class_Diagram.jpeg)


## Tim Pengembang
| Nama | NPM | Kontribusi |
| --- | --- | --- |
| Naufal | 210001001 | Backend Developer & Perancangan Database |
| Kevin| 210001002 | Pembuatan Endpoint API & Autentikasi |
| Zaidan | 210001003 | Testing API (Postman) & Dokumentasi |