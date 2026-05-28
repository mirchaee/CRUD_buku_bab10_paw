# 👨‍🎓 Roniarta Sibarani

### NIM : 245150200111036

**Program Studi Teknologi Informasi**
**Fakultas Ilmu Komputer — Universitas Brawijaya**

---

# 📚 Praktikum Bab 10 — Web Framework

## Aplikasi Manajemen Koleksi Buku (CRUD + Authentication)

[![Laravel](https://img.shields.io/badge/Laravel-v12.x-FF2D20?logo=laravel\&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-v8.4-777BB4?logo=php\&logoColor=white)](https://www.php.net)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4.x-06B6D4?logo=tailwindcss\&logoColor=white)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-v7.x-646CFF?logo=vite\&logoColor=white)](https://vite.dev)

---

## ✨ Tentang Proyek

Aplikasi berbasis Laravel yang digunakan untuk mengelola koleksi buku dengan fitur autentikasi pengguna serta operasi CRUD (*Create, Read, Update, Delete*).

Pengguna umum dapat melihat daftar dan detail buku tanpa harus login, sedangkan fitur manipulasi data hanya dapat dilakukan oleh pengguna yang telah terautentikasi.

---

## 🚀 Fitur Utama

### 🔐 Authentication System

Menggunakan Laravel Breeze untuk fitur:

* Registrasi akun
* Login pengguna
* Logout
* Manajemen profil

### 📖 Guest Access

Pengunjung tanpa login tetap dapat:

* Melihat daftar buku
* Melihat detail buku

### 🛡️ Protected CRUD Access

Fitur berikut hanya dapat diakses oleh user yang sudah login:

* Menambahkan buku
* Mengedit buku
* Menghapus buku

### 🎨 Responsive UI

Tampilan modern dan responsif menggunakan:

* Tailwind CSS
* Blade Template Engine
* Vite

---

## 🛠️ Teknologi yang Digunakan

| Teknologi      | Fungsi                     |
| -------------- | -------------------------- |
| Laravel 12     | Backend Framework          |
| PHP 8.4        | Bahasa Pemrograman         |
| Blade          | Template Engine            |
| Tailwind CSS   | Styling UI                 |
| Vite           | Asset Bundler              |
| SQLite         | Database                   |
| Laravel Breeze | Authentication Scaffolding |

---

## 🧩 Arsitektur MVC

### 📌 Model

Model `Book` merepresentasikan tabel `books` menggunakan Eloquent ORM.

### 📌 View

Blade digunakan untuk menampilkan antarmuka pengguna secara dinamis.

### 📌 Controller

`BookController` menangani:

* Request HTTP
* Validasi data
* Logika CRUD

### 📌 Security

Laravel menyediakan:

* Password hashing
* CSRF protection (`@csrf`)
* Middleware authentication

---

# ⚙️ Instalasi Lokal

## 1️⃣ Prasyarat

Pastikan perangkat telah memiliki:

* PHP 8.2+
* Composer
* Node.js & NPM
* Laravel Herd / XAMPP

---

## 2️⃣ Clone Repository

```bash
git clone https://github.com/mirchaee/CRUD_buku_bab10_paw.git
cd CRUD_buku_bab10_paw
```

---

## 3️⃣ Install Dependency

### Backend Dependency

```bash
composer install
```

### Frontend Dependency

```bash
npm install
```

---

## 4️⃣ Konfigurasi Environment

Salin file environment:

```bash
cp .env.example .env
```

Generate application key:

```bash
php artisan key:generate
```

---

## 5️⃣ Setup Database

Project menggunakan SQLite secara default.

Jalankan migrasi database:

```bash
php artisan migrate
```

Jika muncul prompt pembuatan database, ketik:

```bash
yes
```

---

## 6️⃣ Build Asset Frontend

```bash
npm run build
```

---

## 7️⃣ Menjalankan Aplikasi

### Jika menggunakan Laravel Herd

Buka:

```bash
http://laravel-framework.test/books
```

### Jika menggunakan PHP Artisan Server

Jalankan:

```bash
php artisan serve
```

Lalu buka:

```bash
http://127.0.0.1:8000/books
```

---


# 📂 Struktur Fitur

```text
CRUD Buku
│
├── Authentication
│   ├── Login
│   ├── Register
│   └── Profile
│
├── Books
│   ├── Create
│   ├── Read
│   ├── Update
│   └── Delete
│
└── Middleware Protection
```

---

# 👨‍💻 Repository

GitHub Repository:

```text
https://github.com/mirchaee/CRUD_buku_bab10_paw
```

---

# 📝 Catatan

Project ini dibuat sebagai bagian dari Praktikum Web Framework Bab 10 dengan implementasi:

* CRUD Laravel
* Authentication
* Middleware Authorization
* MVC Architecture
* Responsive UI Design

---

