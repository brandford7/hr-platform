# HR Platform 🏢

A modern, production-grade HR Management System built with React + Express + PostgreSQL.

## Live Demo
- **Frontend**: https://hr-platform-frontend-15fh.vercel.app/
- **API**: https://hr-platform-api.onrender.com

## Features
- 🔐 JWT auth with refresh token rotation + RBAC (permissions table)
- 👥 Employee management with soft delete
- 🏗️ Department & job position management
- 🌴 Leave management with balance tracking, conflict detection & bulk approve
- 📊 Dashboard with real-time stats and charts
- ⏱️ Attendance check-in/check-out with working hours calculation
- 🖨️ Print / PDF export of leave history
- 🔍 Audit trail on all major actions
- 🌙 Dark mode

## Tech Stack

### Backend
- Node.js + Express + TypeScript
- PostgreSQL + Prisma ORM
- Pino (structured logging)
- Zod (validation)
- JWT (bcryptjs)

### Frontend
- React 18 + Vite + TypeScript
- Tailwind CSS
- Shadcn-ui
- React Query (server state)
- Zustand (client state)
- React Router v6
- Recharts

## Getting Started

### Prerequisites
- Node.js >= 20
- PostgreSQL >= 14

### 1. Clone and install

```bash
git clone https://github.com/YOUR_USERNAME/hr-platform.git
cd hr-platform

# Install server deps
cd server && npm install

# Install client deps
cd ../client && npm install
```

### 2. Configure environment

```bash
cd server
cp .env.example .env
# Edit .env with your DATABASE_URL and JWT secrets
```

Generate JWT secrets:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### 3. Set up the database

```bash
cd server
npm run db:generate
npm run db:migrate    # run migrations
npm run db:seed       # seed roles, permissions, leave types, admin user
```

### 4. Run the app

```bash
# From repo root — runs both server and client
# Terminal 1:
cd server && npm run dev

# Terminal 2:
cd client && npm run dev
```

Server runs on `http://localhost:5000`  
Client runs on `http://localhost:5173`

### Default credentials (after seed)
| Role | Email | Password |
|---|---|---|
| Admin | admin@hrplatform.com | Admin@123456 |
| HR Manager | hr@hrplatform.com | Hr@123456 |





## Deployment

- **Backend** → [Render](https://render.com) — set all env vars from `.env.example`
- **Frontend** → [Vercel](https://vercel.com) — set `VITE_API_URL` to your Render URL
- **Database** → Render PostgreSQL (free tier) or Supabase