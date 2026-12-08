# Moghene — Fashion E-Commerce Platform

A full-stack e-commerce platform for **Moghene**, a fashion brand. It's a monorepo with three apps: a customer storefront, a separate admin dashboard for inventory, and a REST API that serves both.

## Features

**Storefront** (`frontend/`)
- Editorial homepage, searchable and filterable shop, and a shoppable lookbook
- Size-aware shopping bag that persists between visits, with quantity controls
- Checkout through WhatsApp, which suits how the brand sells
- GSAP, Framer Motion and Lenis smooth-scroll animations

**Admin dashboard** (`admin/`)
- JWT-authenticated admin login
- Full CRUD for products and categories, plus editable lookbook and content pages
- Image uploads straight from the product editor

**API** (`backend/`)
- Express REST API, versioned under `/api/v1`
- PostgreSQL (Neon) in production, with a fallback to JSON files in `backend/data/` for local development
- Image pipeline: uploads are auto-rotated, resized to fit 1800×2200, converted to WebP with **sharp**, then stored on **Cloudinary**
- CORS allow-list and environment-based configuration

## Architecture

```
┌──────────────┐     ┌──────────────┐
│  Storefront  │     │    Admin     │   React + Vite
│  :5173       │     │    :5174     │
└──────┬───────┘     └──────┬───────┘
       └──────────┬─────────┘
                  ▼
        ┌──────────────────┐        ┌────────────┐
        │  Express API     │──────▶ │ PostgreSQL │ (Neon)
        │  :5000 /api/v1   │──────▶ │ Cloudinary │
        └──────────────────┘        └────────────┘
```

Deployed on **Railway**.

## Tech stack

React 18 · Vite · GSAP · Framer Motion · Lenis · Node.js · Express · PostgreSQL (`pg`) · JSON Web Tokens · Multer · sharp · Cloudinary

## API overview

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Health check |
| GET | `/api/v1/catalog` | Public product catalog |
| GET | `/api/v1/lookbook` | Lookbook content |
| GET | `/api/v1/school` | School content |
| POST | `/api/v1/admin/login` | Admin login (returns JWT) |
| GET/POST/PATCH/DELETE | `/api/v1/admin/items` | Manage products |
| GET/POST/PATCH/DELETE | `/api/v1/admin/categories` | Manage categories |
| PUT | `/api/v1/admin/lookbook`, `/api/v1/admin/school` | Update content |
| POST | `/api/v1/admin/uploads` | Upload a product image |

## Getting started

```bash
npm install          # installs all workspaces

npm run backend:dev  # API on http://localhost:5000
npm run frontend:dev # storefront on http://localhost:5173
npm run admin:dev    # admin on http://localhost:5174
```

Copy each `.env.example` (in `backend/`, `frontend/` and `admin/`) to `.env` and fill in your own values. Without database variables, the API runs on the local JSON data.

### Environment variables (backend)

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` (or `PGHOST`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`) | PostgreSQL / Neon connection |
| `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Admin authentication |
| `ALLOWED_ORIGINS` | CORS allow-list for the storefront and admin |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Image storage |
| `UPLOAD_MAX_WIDTH`, `UPLOAD_MAX_HEIGHT`, `UPLOAD_WEBP_QUALITY` | Image pipeline settings (optional) |

The frontends read `VITE_API_URL`, for example `http://localhost:5000/api/v1`.

## Production checks

```bash
npm run frontend:build
npm run admin:build
node --check backend/src/server.js
```
