# Installation Guide

## Requirements

- PHP 8.2 atau lebih baru
- Composer
- Node.js dan NPM
- MySQL/MariaDB atau SQLite
- Git

## Setup

```bash
git clone https://github.com/username/nama-repository.git
cd nama-repository
composer install
npm install
cp .env.example .env
php artisan key:generate
```

## Database Setup dengan MySQL

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=f1_store
DB_USERNAME=root
DB_PASSWORD=
```

Buat database:

```sql
CREATE DATABASE f1_store;
```

Jalankan migration:

```bash
php artisan migrate --seed
```

## Database Setup dengan SQLite

```bash
touch database/database.sqlite
```

```env
DB_CONNECTION=sqlite
DB_DATABASE=database/database.sqlite
```

```bash
php artisan migrate --seed
```

## Run Local Server

Terminal 1:

```bash
npm run dev
```

Terminal 2:

```bash
php artisan serve
```

Akses:

```text
http://127.0.0.1:8000
```

## Common Issues

### APP_KEY belum dibuat

```bash
php artisan key:generate
```

### Vendor belum ada

```bash
composer install
```

### Vite asset error

```bash
npm install
npm run dev
```

### Database belum termigrasi

```bash
php artisan migrate:fresh --seed
```
