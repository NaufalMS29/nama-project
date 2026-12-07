<!--
TEMPLATE README TUGAS BESAR PRAKTIKUM PBO A

Cara pakai:
1. Salin file ini ke folder utama project, lalu ganti namanya menjadi README.md.
2. Ganti semua teks dalam [kurung siku] dengan isi project kalian.
3. Teks di dalam tanda komentar seperti ini adalah petunjuk. Tidak tampil di GitHub, boleh dihapus.
4. Delapan bagian utama (Judul, Penjelasan Project, Instalasi, Alur Penggunaan, Endpoint,
   ERD, Class Diagram, Tim Pengembang) WAJIB ada dan urutannya jangan diubah.
-->

# [Nama Project]

<!-- Contoh: REST API Sistem Informasi Penjualan Warung Kepin -->

> **[Nama Project]** adalah REST API yang dibangun dengan framework Laravel [versi] dan PHP 8.4 untuk Tugas Besar Praktikum Pemrograman Berorientasi Objek kelas A. API ini berfungsi untuk [jelaskan fungsi utama dalam satu atau dua kalimat]. Semua respons berupa JSON, tanpa tampilan web.

---

## Penjelasan Project

**Aplikasi apa:** [Jelaskan sistem yang dibuat dan data apa saja yang dikelola.]

**Untuk siapa:** [Siapa pengguna API ini, misalnya admin, kasir, atau aplikasi mobile yang membutuhkan backend.]

**Fitur utama:**

- [Fitur 1]
- [Fitur 2]
- [Fitur 3]

**Aturan bisnis yang dijaga:**

<!-- Tulis aturan yang dicek oleh aplikasi. Aturan inilah yang nanti memicu custom exception. -->

1. [Contoh: stok produk tidak boleh minus saat transaksi dibuat.]
2. [Aturan 2]
3. [Aturan 3]

### Pemenuhan Syarat Teknis

<!-- Tunjukkan di mana setiap syarat ada di kode. Sebut nama class dan foldernya. -->

| No | Syarat                                       | Wujud di project                                                                |
| -- | -------------------------------------------- | ------------------------------------------------------------------------------- |
| 1  | Minimal 8 class, satu tanggung jawab         | [Daftar lapisan dan contoh class, misal Controller, Service, Repository, Model] |
| 2  | Inheritance dan composition                  | [Class induk dan anaknya; class yang tersusun dari objek class lain]            |
| 3  | Interface dengan minimal 2 implementasi      | [Nama interface dan dua class yang mengimplementasikannya]                      |
| 4  | Enum dengan behavior                         | [Nama enum dan method di dalamnya]                                              |
| 5  | Minimal 3 custom exception yang membawa data | [Nama exception dan data yang dibawanya]                                        |
| 6  | Repository pattern dan DI lewat constructor  | [Letak binding interface, misal `app/Providers/AppServiceProvider.php`]       |
| 7  | Minimal 8 unit test lulus                    | [Jumlah test dan foldernya, misal `tests/Unit`]                               |
| 8  | Class diagram (PlantUML) dan ERD             | `docs/diagram/`                                                               |

---

## Instalasi

### Prasyarat

Sebelum memulai, pastikan perangkat sudah memiliki:

- **PHP** >= 8.4
- **Composer**
- **MySQL** (melalui Laragon atau XAMPP, nyalakan dulu MySQL-nya)
- **Git**
- **Thunder Client** (ekstensi VS Code) atau **Postman** untuk mencoba endpoint

### 1. Clone Repository

```bash
git clone https://github.com/[username]/[nama-repository].git
cd [nama-repository]
```

### 2. Install Dependensi

```bash
composer install
```

### 3. Konfigurasi Environment (.env)

Untuk Windows (CMD):

```bash
copy .env.example .env
```

Untuk Mac, Linux, Git Bash, atau PowerShell:

```bash
cp .env.example .env
```

Lalu sesuaikan koneksi database di file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=[nama_database]
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Setup Database

Buat tabel sekaligus isi data dummy:

```bash
php artisan migrate --seed
```

Untuk mengosongkan database dan mengisi ulang dari awal:

```bash
php artisan migrate:fresh --seed
```

### 6. Jalankan Server

```bash
php artisan serve
```

API dapat diakses di `http://localhost:8000/api/...`.

### 7. Jalankan Unit Test

```bash
php artisan test
```

### 8. Import Collection API

Import file `docs/collection/[nama-file-collection].json` ke Thunder Client atau Postman, lalu jalankan request secara berurutan.

---

## Alur Penggunaan

<!--
Tulis urutan memakai API dari awal sampai akhir, sebutkan endpoint di setiap langkah.
Contoh dari project warung:
1. Login lewat POST /api/login untuk mendapatkan Bearer Token.
2. Kelola data produk lewat /api/produk.
3. Catat transaksi lewat POST /api/transaksi (stok berkurang otomatis).
4. Lihat laporan lewat GET /api/laporan.
-->

1. [Langkah 1, misal melihat data master lewat `GET /api/[resource]`.]
2. [Langkah 2, misal menambah data lewat `POST /api/[resource]`.]
3. [Langkah 3, misal membuat transaksi lewat `POST /api/[resource]`.]
4. [Langkah 4, misal melihat hasil lewat `GET /api/[resource]/{id}`.]

---

## Endpoint

Semua request memakai header `Accept: application/json`.

<!-- Jika memakai login, tambahkan: Endpoint yang dilindungi memakai header Authorization: Bearer <token>. -->

<!--
Aturan pengisian tabel:
- URL ditulis lengkap dengan host dan port, contoh http://localhost:8000/api/produk.
- Kolom Hasil berisi JSON ASLI hasil copy-paste dari Thunder Client atau Postman. Jangan dikarang atau disingkat dengan "...".
- Jika hasilnya berupa daftar yang panjang, cukup tampilkan SATU item.
- Untuk POST, PUT, dan PATCH, tulis body request di kolom Deskripsi.
- Tulis kode status HTTP di awal kolom Hasil, misal 200, 201, 404, 422.
-->

| Method | URL                                           | Deskripsi                                                           | Hasil                                                      |
| ------ | --------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------- |
| GET    | `http://localhost:8000/api/[resource]`      | Menampilkan semua [resource]                                        | **200**`[salin JSON respons asli, satu item saja]` |
| GET    | `http://localhost:8000/api/[resource]/[id]` | Menampilkan satu [resource] berdasarkan ID                          | **200**`[salin JSON respons asli]`                 |
| POST   | `http://localhost:8000/api/[resource]`      | Menambahkan [resource] baruBody: `[salin body JSON yang dikirim]` | **201**`[salin JSON respons asli]`                 |
| PUT    | `http://localhost:8000/api/[resource]/[id]` | Mengubah data [resource]Body: `[salin body JSON yang dikirim]`    | **200**`[salin JSON respons asli]`                 |
| DELETE | `http://localhost:8000/api/[resource]/[id]` | Menghapus [resource] berdasarkan ID                                 | **200**`[salin JSON respons asli]`                 |

### Contoh Respons Error

<!-- Tampilkan minimal satu contoh untuk setiap custom exception. -->

| Kondisi                                | Method dan URL                                                   | Hasil                                         |
| -------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------- |
| [Contoh: data tidak ditemukan]         | GET `http://localhost:8000/api/[resource]/[id-yang-tidak-ada]` | **404**`[salin JSON respons asli]`    |
| [Contoh: validasi gagal]               | POST `http://localhost:8000/api/[resource]`                    | **422**`[salin JSON respons asli]`    |
| [Kondisi lain sesuai custom exception] | [Method dan URL]                                                 | **[kode]**`[salin JSON respons asli]` |

---

## ERD

<!-- Nama file gambar harus sama persis dengan file di folder docs/diagram, termasuk huruf besar-kecilnya. -->

![ERD](docs/diagram/ERD_TokoKevin.png)

---

## Class Diagram

![Class Diagram](docs/diagram/Class_Diagram.jpeg)

---

## Tim Pengembang

| Nama             | NPM   | Kontribusi               |
| ---------------- | ----- | ------------------------ |
| [Nama Anggota 1] | [NPM] | [Bagian yang dikerjakan] |
| [Nama Anggota 2] | [NPM] | [Bagian yang dikerjakan] |
