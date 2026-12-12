# Remedial PAW — Aplikasi Full-Stack Manajemen Menu & Stok Kafe

Express 5 + TypeORM + PostgreSQL (backend) dan SvelteKit 3 SPA (frontend).

```
remedial-paw-kafe/
├── remedial-api-kafe/   <- Backend REST API (port 4000)
└── remedial-web-kafe/   <- Frontend SvelteKit SPA (port 5173)
```

## Cara Menjalankan

1. Buat database: `CREATE DATABASE kafe_db;` (PostgreSQL 16)
2. Backend
   ```bash
   cd remedial-api-kafe
   cp .env.example .env     # sesuaikan DB_PASSWORD
   npm install
   npm run dev
   ```
3. Daftarkan akun admin pertama
   ```bash
   curl -X POST http://localhost:4000/api/auth/register -H "Content-Type: application/json" \
     -d '{"email":"admin@kafe.com","password":"rahasia123"}'
   ```
4. Frontend
   ```bash
   cd remedial-web-kafe
   cp .env.example .env
   npm install
   npm run dev      # http://localhost:5173
   npm run check && npm run build   # hasil di folder build/
   ```

## Endpoint

| Method | Endpoint | Akses |
|---|---|---|
| POST | /api/auth/register | Publik |
| POST | /api/auth/login | Publik |
| GET | /api/menu | Publik |
| POST / PUT / DELETE | /api/menu, /api/menu/:id | JWT |

Screenshot pengujian ada di `docs/screenshots/`.
