# API Documentation

> Sesuaikan endpoint dengan isi final `routes/web.php` dan `routes/api/api.php`.

## Payment API

### Process Payment

```http
POST /api/process-payment
```

Endpoint untuk membuat atau memproses pembayaran menggunakan Midtrans.

#### Request Body Example

```json
{
  "order_id": 1,
  "gross_amount": 250000,
  "customer_name": "John Doe",
  "customer_email": "john@example.com"
}
```

#### Success Response Example

```json
{
  "status": "success",
  "snap_token": "midtrans_snap_token"
}
```

#### Error Response Example

```json
{
  "status": "error",
  "message": "Payment process failed"
}
```

## Web Routes Checklist

Dokumentasikan route utama di sini setelah dicek dari `routes/web.php`.

| Method | Route | Description | Auth |
|---|---|---|---|
| GET | `/` | Landing page | No |
| GET | `/katalog` | Product catalog | No |
| GET | `/product/{id}` | Product detail | No |
| GET | `/cart` | Cart page | Yes |
| POST | `/cart` | Add to cart | Yes |
| GET | `/checkout` | Checkout page | Yes |
| POST | `/checkout` | Create order | Yes |
| GET | `/orders` | User order history | Yes |
| GET | `/admin` | Admin dashboard | Admin |
