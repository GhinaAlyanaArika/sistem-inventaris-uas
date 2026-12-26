# Smart Inventory & POS — UAS Pemrograman Web Tingkat Mahir

Aplikasi Sistem Informasi Inventori & Kasir (POS) yang dikembangkan dari proyek UTS menjadi arsitektur **terpisah (decoupled)** antara **Laravel 12 REST API (JWT)** dan **React 19 SPA (Vite + Tailwind CSS)** dengan desain monokrom minimalis.

## Struktur Proyek

```text
sistem-terintegrasi-uas/
├── backend/    # Laravel 12 REST API + JWT Auth + Spatie Role Permission
└── frontend/   # React 19 + Vite + Tailwind CSS + Axios + React Router
```

## Cara Menjalankan (Lokal)

### 1. Database MySQL / MariaDB
Aktifkan MySQL di XAMPP, buat database `db_sistem_terintegrasi`,
lalu import file `backend/db_sistem_terintegrasi.sql`.

### 2. Backend (`backend/`)
```powershell
cd backend
composer install
copy .env.example .env
php artisan key:generate
php artisan jwt:secret
php artisan storage:link
php artisan serve --port=8000
```
API berjalan di `http://localhost:8000`.

### 3. Frontend (`frontend/`, terminal baru)
```powershell
cd frontend
npm install
npm run dev
```
Aplikasi React berjalan di `http://localhost:5173`.

## Akun Demo

| Role | Email | Password |
| :--- | :--- | :--- |
| Super Admin | `superadmin@tes.com` | `password123` |
| Admin | `admin@tes.com` | `password123` |
| Kasir | `kasir@tes.com` | `password123` |

## Daftar Endpoint REST API (`/api`)

- **Autentikasi:** `POST /auth/login`, `POST /auth/refresh`, `GET /auth/me`, `POST /auth/logout`, `PUT /profile`, `PUT /profile/password`
- **Dashboard & Pengaturan:** `GET /dashboard`, `GET /settings`
- **Kategori (CRUD):** `GET /categories`, `GET /categories/{id}`, `POST /categories`, `PUT /categories/{id}`, `DELETE /categories/{id}`
- **Barang (CRUD + Foto + CSV):** `GET /items`, `GET /items/{id}`, `POST /items`, `PUT /items/{id}`, `DELETE /items/{id}`, `GET /items/export/csv`, `POST /items/import/csv`
- **Mutasi Stok:** `GET /mutations`, `POST /mutations`
- **Kasir POS & Laporan:** `POST /transactions`, `GET /transactions/{id}`, `GET /reports`, `GET /reports/export/csv`
- **Sistem (Super Admin):** `GET/POST/PUT/DELETE /users`, `GET /activity-logs`, `PUT /settings`, `GET /backup/download`
