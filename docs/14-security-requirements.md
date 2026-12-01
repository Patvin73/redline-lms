# Security Requirements

## 1. Kepatuhan UU PDP (Pasal 26 MoU)
- Setiap registrasi **wajib** menyertakan parameter `consent: true`.
- Backend menyimpan `consent_at` (timestamp) di tabel `users`.
- Jika user menarik persetujuan, Admin harus bisa menghapus data (Soft Delete).

## 2. API Security
- **JWT Expire:** 15 Menit (Access Token), 7 Hari (Refresh Token).
- **Rate Limiting:** Implementasi `slowapi` di FastAPI. Max 5 request/menit untuk `/auth/login`.
- **CORS:** Hanya izinkan domain frontend (`https://lms.redline.id`).

## 3. File Upload Security (Supabase Storage)
- Hanya izinkan MIME Type: `application/pdf`, `image/jpeg`, `image/png`, `video/mp4`.
- Max Size: 20 MB per file.
- **Jangan pernah** menyimpan file di folder public. Gunakan *Signed URL* (berlaku 1 jam).

## 4. Webhook Security
- Endpoint `/payments/webhook` harus memverifikasi *Signature* dari PT Mahir. Jika signature tidak cocok, *reject* dengan status `401`.
