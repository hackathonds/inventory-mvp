# inventory-mvp

A monorepo containing an inventory management MVP built with Vite + React + TypeScript (frontend) and NestJS + Prisma + PostgreSQL (backend).

## Prerequisites

- **Node.js** 18 or higher
- **npm** 8 or higher (workspaces support)
- **PostgreSQL** running locally (default: `localhost:5432`)

## Repository structure

```
inventory-mvp/
 frontend/   # Vite + React + TypeScript (port 5173)
 backend/    # NestJS + Prisma + PostgreSQL (port 3000)
 package.json  # root npm workspaces
```

## Install

From the **repo root**, install all workspace dependencies:

```bash
npm install
```

## Backend environment

Create / update `backend/.env` with your database credentials:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/inventory_mvp?schema=public"
JWT_SECRET="change-me"
```

> The file is already created with placeholder values after scaffolding.

## Prisma migration

Run the initial database migration (requires a running PostgreSQL instance):

```bash
cd backend
npx prisma migrate dev --name init
```

## Start development servers

From the **repo root**, start both servers concurrently:

```bash
npm run dev
```

Or start them individually:

```bash
npm run dev:backend   # NestJS on http://localhost:3000
npm run dev:frontend  # Vite on http://localhost:5173
```

## URLs

| Service  | URL                            |
|----------|--------------------------------|
| Backend  | http://localhost:3000/api      |
| Frontend | http://localhost:5173          |

> The Vite dev server proxies all `/api/*` requests to the backend at `http://localhost:3000`, so you can call the API from the frontend with relative paths like `/api/products`.

## Build

```bash
npm run build
```

Builds both `frontend/dist` (static files) and `backend/dist` (compiled JS).
