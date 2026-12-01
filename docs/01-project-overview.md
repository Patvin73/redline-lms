# Redline Academy LMS — Project Overview

## 🎯 Apa Ini
LMS Microcredential untuk **Assistant Sound & Stage Technician (CUA30425ST)**. Menghubungkan Redline (Asesor) dengan Gilba (Mitra Praktik).

## 🏗️ Arsitektur Sistem
```mermaid
graph TD
    A[React + Vite + Tailwind] -->|REST API / JSON| B[FastAPI Python]
    B -->|SQLModel / Supabase Client| C[(Supabase PostgreSQL + RLS)]
    B -->|Webhook / API| D[PT Mahir Payment]
    B -->|SMTP / API| E[Resend / Mailhog]
```

## 🛠️ Tech Stack Wajib
1. Frontend: React 18, Vite, TypeScript, Tailwind CSS v4, React Query (TanStack), React Router v6.
2. Backend: Python 3.12, FastAPI, SQLModel, Pydantic v2, Uvicorn.
3. Database: Supabase (PostgreSQL 15) dengan Row Level Security (RLS).
4. Storage: Supabase Storage (untuk file Evidence).
5. Deployment: Vercel (Frontend), Railway/VPS (Backend).

## 📂 Struktur Folder Repositori (Monorepo)

```text
redline-lms/
├── apps/
│   ├── web/                  # Frontend
│   │   ├── src/
│   │   │   ├── components/   # UI Reusable (Button, Card, Modal)
│   │   │   ├── features/     # Fitur spesifik (auth, learning, assessment)
│   │   │   ├── lib/          # Supabase client, Axios instance, utils
│   │   │   ├── routes/       # Halaman (pages)
│   │   │   └── types/        # TypeScript interfaces
│   │   └── package.json
│   └── api/                  # Backend
│       ├── app/
│       │   ├── api/          # Endpoints (routers)
│       │   ├── core/         # Config, Security
│       │   ├── models/       # SQLModel Tables
│       │   ├── schemas/      # Pydantic Models
│       │   └── services/     # Business Logic (Payment, Email)
│       ├── tests/
│       └── pyproject.toml
└── docs/                     # 16 File ini
```

