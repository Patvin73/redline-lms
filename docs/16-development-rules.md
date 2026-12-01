# Development Rules (Vibe Coding Standards)

## 1. Aturan Umum
- **Jangan Hardcode:** Jangan pernah menulis kode kode TGA (CUA30425) atau nama Modul langsung di React. Selalu *fetch* dari Database.
- **Wording Rule:** Wajib gunakan frasa **"Aligned to [Kode Unit]"** di UI, bukan "Covers".

## 2. Frontend Rules (React + Vite)
- **State Management:** Gunakan `@tanstack/react-query` untuk *fetching* data. Jangan gunakan `useEffect` manual untuk API.
- **Folder Structure:**
  - `src/components/ui/` -> Tombol, Card, Input (Dumb components).
  - `src/features/auth/` -> Kumpulan komponen & hooks untuk Auth.
  - `src/routes/` -> Halaman (Pages) yang terhubung dengan React Router.
- **Styling:** Gunakan Tailwind CSS murni. Jangan buat file `.css` baru kecuali `index.css` untuk *import font*.

## 3. Backend Rules (FastAPI)
- **Async First:** Semua endpoint dan *query* database wajib menggunakan `async def`.
- **Pemisahan Logika (Clean Architecture):**
  - `routers/` -> Hanya menerima request & return response.
  - `services/` -> Tempat logika bisnis (misal: hitung 55/45, validasi time-lock).
  - `models/` -> Tabel SQLModel.
  - `schemas/` -> Pydantic (validasi request/response).
- **Pydantic:** Wajib mendefinisikan `ResponseModel` untuk setiap endpoint agar dokumentasi Swagger rapi.

## 4. Git Flow
- **Branch:** `main` (Production), `dev` (Development), `feat/nama-fitur`.
- **Commit Message:** Gunakan format Conventional Commits.
  - `feat(auth): add login endpoint`
  - `fix(payment): correct webhook signature validation`
  - `docs(prd): update F6 and F7`

## 5. AI Prompting Rules (Untuk Vibe Coding)
Saat meminta AI (DeepSeek/Cursor) menulis kode, selalu gunakan format:
> *"Berdasarkan `docs/07-database-schema.md`, buatkan model SQLModel untuk `Enrolment`. Berdasarkan `docs/02-business-process.md` Bab 4.2, buatkan endpoint untuk membuat enrolment. Pastikan menggunakan `AsyncSession`."*
