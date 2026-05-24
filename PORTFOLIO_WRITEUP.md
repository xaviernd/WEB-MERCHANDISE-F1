# Database Documentation

## Main Entities

### users

Menyimpan data pengguna dan role.

Suggested fields:

- id
- name
- email
- password
- role
- timestamps

### produks

Menyimpan data produk.

Suggested fields:

- id
- name
- description
- price
- image
- category/team/driver relation jika tersedia
- timestamps

### cart_items

Menyimpan item yang sedang berada di cart user.

Suggested fields:

- id
- user_id
- produk_id
- quantity
- timestamps

### orders

Menyimpan data pesanan utama.

Suggested fields:

- id
- user_id
- total_price
- status
- shipping_address
- timestamps

### order_items

Menyimpan detail produk dalam order.

Suggested fields:

- id
- order_id
- produk_id
- quantity
- price
- subtotal
- timestamps

### transactions

Menyimpan data transaksi pembayaran.

Suggested fields:

- id
- order_id
- transaction_id
- payment_type
- gross_amount
- transaction_status
- timestamps

### drivers

Menyimpan data driver Formula 1.

### table_teams

Menyimpan data team Formula 1.

## Relationship Overview

```text
users 1--* orders
users 1--* cart_items
orders 1--* order_items
orders 1--1 transactions
produks 1--* cart_items
produks 1--* order_items
```

## Migration Command

```bash
php artisan migrate:fresh --seed
```
