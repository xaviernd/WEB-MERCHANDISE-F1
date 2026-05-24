# Features Documentation

## 1. Landing Page

Halaman utama yang memperkenalkan toko, tema Formula 1, dan akses cepat menuju katalog produk.

## 2. Product Catalog

Menampilkan daftar merchandise F1 seperti cap, polo, hoodie, jacket, diecast, poster, dan aksesoris.

Kemungkinan komponen:

- Product card
- Team card
- Driver card
- Search/filter sederhana
- Dropdown berdasarkan driver atau team

## 3. Product Detail

Menampilkan informasi detail produk, termasuk gambar, nama produk, harga, dan tombol untuk menambahkan ke cart.

## 4. Cart

Menyimpan item yang dipilih pengguna sebelum checkout.

Fungsi utama:

- Tambah produk ke cart
- Melihat daftar item
- Mengubah kuantitas
- Menghapus item
- Menghitung subtotal

## 5. Checkout

Mengubah cart menjadi order dan meminta data alamat pengiriman.

Fungsi utama:

- Review item
- Input shipping address
- Generate order
- Redirect ke pembayaran

## 6. Payment Integration

Pembayaran dilakukan menggunakan Midtrans. Sistem memproses token pembayaran dan menyimpan status transaksi.

Komponen terkait:

- `ProcessPaymentController`
- `payments/pay.blade.php`
- `transactions` table
- Midtrans environment variables

## 7. Order Management

User dapat melihat pesanan yang sudah dibuat, sedangkan admin dapat memonitor order dari dashboard.

## 8. Admin Dashboard

Admin memiliki akses untuk mengelola data utama aplikasi.

Fitur admin:

- Dashboard overview
- Kelola produk
- Kelola user
- Kelola order
- Melihat detail transaksi

## 9. Authentication and Authorization

Sistem menggunakan autentikasi user dan role admin.

Fitur terkait:

- Login
- Register
- Forgot password
- Reset password
- Middleware `AdminOnly`
