# API Specification — Redline Academy LMS

**Base URL:** `/api/v1`
**Content-Type:** `application/json` (kecuali upload file: `multipart/form-data`)
**Authentication:** Bearer JWT Token (via Header `Authorization`)
**API Docs (Auto):** `/api/docs` (Swagger UI) & `/api/redoc`

---

## 1. Standar Response

### 1.1. Success Response
```json
{
  "success": true,
  "message": "Data berhasil diambil",
  "data": { ... } // Atau array [ ... ]
}
```

### 1.2. Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Format email tidak valid",
    "details": [
      { "field": "email", "message": "Must be a valid email address" }
    ]
  }
}
```

### 1.3. Status Codes
---
Code	Meaning
200	OK (Berhasil ambil/update data)
201	Created (Berhasil buat data baru)
204	No Content (Berhasil hapus)
400	Bad Request (Validasi gagal)
401	Unauthorized (Token tidak valid/expired)
403	Forbidden (Role tidak punya akses)
404	Not Found (Data tidak ditemukan)
409	Conflict (Duplikasi data)
500	Internal Server Error

## 2. Authentication & User (F1)

### 2.1. Register

- Endpoint: `POST /auth/register`
- Role: Public
- Body:
```json
{
  "email": "user@example.com",
  "password": "Password123!",
  "full_name": "Budi Santoso",
  "consent": true // WAJIB TRUE (UU PDP MoU Pasal 26)
}
```

- Business Logic: Jika consent = false, return 400. Simpan consent_at timestamp di database

### 2.2. Login

- Endpoint: `POST /auth/login`
- Role: Public
- Body:
```json
{
  "email": "user@example.com",
  "password": "Password123!"
}
```

- Response (200):
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "eyJhbGciOi...",
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "role": "LEARNER",
      "full_name": "Budi Santoso"
    }
  }
}
```

### 2.3. Get Current User

- Endpoint: `GET /auth/me`
- Role: All Authenticated
- Response (200):
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "role": "GILBA",
    "full_name": "Gilba Admin",
    "consent_at": "2026-11-29T10:00:00Z"
  }
}
```

## 3. 3. Curriculum & Course (F2)

### 3.1. Get Course Details

- Endpoint: `GET /courses/{course_id}`
- Role: All Authenticated
- Response (200):
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "code": "CUA30425ST",
    "title": "Assistant Sound & Stage Technician",
    "benchmark": "CUA30425",
    "total_modules": 12,
    "total_sessions": 19
  }
}
```

### 3.2. Get Sessions (by Module)

- Endpoint: `GET /modules/{module_id}/sessions`
- Role: All Authenticated
- Response (200):
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid-sesi-1",
      "session_number": "1.1",
      "title": "Production Workflow & Etiquette",
      "duration_hrs": 2.0,
      "theory_hrs": 0.5,
      "min_practical_hrs": 1.5,
      "practical_outcome": "Demonstrating backstage etiquette and correct spatial positioning on stage."
    }
  ]
}
```

### 3.3. Get Session Options (A/B/C/D)

Endpoint: `GET /sessions/{session_id}/options`
Role: All Authenticated
Response (200):
```json
{
  "success": true,
  "data": [
    { "id": "uuid-a", "option_code": "A", "theme": "Music / Event", "activity_text": "Tour a live venue or rehearsal space..." },
    { "id": "uuid-b", "option_code": "B", "theme": "Community", "activity_text": "Tour a community hall..." },
    { "id": "uuid-c", "option_code": "C", "theme": "Shipboard operations", "activity_text": "Orientation in a ship theatre..." },
    { "id": "uuid-d", "option_code": "D", "theme": "Low-resource simulation", "activity_text": "Classroom taped-floor stage plan..." }
  ]
}
```

## 4. Admin — Bulk Import (F2)

### 4.1. Import Sessions (CSV)

-Endpoint: `POST /admin/import/sessions`
- Role: ADMIN
- Content-Type: `multipart/form-data`
- Body: file (File CSV)
- Response (201):
```json
{
  "success": true,
  "message": "Berhasil import 19 sesi.",
  "data": { "inserted": 19, "failed": 0 }
}
```

- Error (400): Jika ada baris CSV yang gagal, kembalikan array details berisi baris ke berapa & errornya.

## 5. Enrolment (F3 & F6)

### 5.1. Create Enrolment

- Endpoint: `POST /enrolments`
- Role: LEARNER
- Body:
```json
{
  "course_id": "uuid",
  "intake_id": "uuid"
}
```

- Business Logic: Jika Learner dirujuk oleh Gilba (dari URL referral), sistem otomatis mengisi referred_by_gilba_id.

### 5.2. Get My Enrolments

- Endpoint: `GET /enrolments/me`
- Role: LEARNER
- Response (200):
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid-enrolment",
      "course_title": "Assistant Sound & Stage Technician",
      "status": "ACTIVE",
      "deadline_complete": "2027-05-28T00:00:00Z",
      "progress_percentage": 45
    }
  ]
}
```

## 6. Gilba — Provider Selection (F3)

### 6.1. List Referred Enrolments

- Endpoint: `GET /gilba/enrolments`
- Role: GILBA
- Business Logic: Hanya tampilkan data yang `referred_by_gilba_id = current_user.id.`
- Response (200):
```json
{
  "success": true,
  "data": [
    { "enrolment_id": "uuid", "learner_name": "Budi", "progress": 45, "needs_selection": true }
  ]
}
```

### 6.2. Select Practical Option

- Endpoint: `POST /gilba/enrolments/{enrolment_id}/sessions/{session_id}/select-option`
- Role: GILBA
- Body:
```json
{
  "option_ids": ["uuid-a", "uuid-d"] // Min 1, Max 2
}
```

- Response (200):
```json
{
  "success": true,
  "message": "Opsi berhasil disimpan. Learner sekarang dapat mengunggah evidence."
}
```

- Business Logic:

1. Validasi enrolment_id milik Gilba yang login.
2. Validasi jumlah option_ids (1-2 sesuai Metadata v6).
3. Jika > 2, return 400.

## 7. Evidence (Learner) & Assessment (Trainer)

### 7.1. Upload Evidence

- Endpoint: `POST /evidence/upload`
- Role: LEARNER
- Content-Type: `multipart/form-data`
- Body: `session_id, file (PDF/JPG/MP4)`
- Response (201):
```json
{
  "success": true,
  "data": { "evidence_id": "uuid", "status": "PENDING" }
}
```

- Business Logic (CRITICAL): Jika provider_selections untuk session_id ini belum ada, return 403 Forbidden: "Menunggu pemilihan opsi dari Gilba".

### 7.2. Get Assessment Queue (Trainer)

- Endpoint: `GET /assessments/queue`
- Role: TRAINER
- Response (200):
```json
{
  "success": true,
  "data": [
    {
      "evidence_id": "uuid",
      "learner_name": "Budi Santoso",
      "session_number": "1.1",
      "practical_outcome": "Demonstrating backstage etiquette...",
      "file_url": "https://signed-url...",
      "submitted_at": "2026-11-29T10:00:00Z"
    }
  ]
}
```

### 7.3. Grade Evidence

Endpoint: `POST /assessments/{evidence_id}/grade`
Role: TRAINER
Body:
```json
{
  "decision": "SATISFACTORY", // atau "NOT_YET"
  "feedback": "Sangat baik dalam menerapkan K3."
}
```

Response (200): {"success": true, "message": "Penilaian berhasil disimpan"}

- Business Logic:

1. Jika decision = NOT_YET, increment attempt_count di tabel evidence.
2. Jika attempt_count > 2, return 403 Forbidden: "Batas reassessment habis. Eskalasi ke Admin."

## 8. Payment (F6)

### 8.1. Create Payment

- Endpoint: `POST /payments/create`
- Role: LEARNER
- Body:
```json
{
  "enrolment_id": "uuid",
  "type": "TRAINING" // atau "ASSESSMENT"
}
```

- Response (200):
```json
{
  "success": true,
  "data": {
    "invoice_number": "INV-2026-001",
    "amount": 8000000,
    "payment_url": "https://pt-mahir.com/pay/xxx"
  }
}
```

### 8.2. Webhook (PUBLIC)

- Endpoint: POST /payments/webhook
- Role: Public (dari server PT Mahir)
- Business Logic (CRITICAL):

1. Verifikasi signature dari PT Mahir. Jika invalid, return 401.
2. Cari payment berdasarkan invoice_number.
3. Update status jadi PAID. Update enrolment jadi ACTIVE.
4. Hitung Revenue Split (55% Gilba, 45% Redline).
5. Kirim email kwitansi.
6. Return 200 OK ke PT Mahir.

## 9. Certificate (F7)

### 9.1. Get My Certificates

- Endpoint: `GET /certificates/me`
- Role: LEARNER

### 9.2. Download Certificate PDF

- Endpoint: `GET /certificates/{id}/download`
- Role: LEARNER (milik sendiri) atau ADMIN
- Response: `File application/pdf`

### 9.3. Public Verification

- Endpoint: `GET /verify/{certificate_number}`
- Role: Public (Tanpa login)
- Response (200 - Valid):
```json
{
  "success": true,
  "data": {
    "status": "VALID",
    "learner_name": "Budi S.",
    "course_title": "Assistant Sound & Stage Technician",
    "issued_at": "2026-06-01T00:00:00Z"
  }
}
```

- Response (200 - Revoked):
```json
{
  "success": true,
  "data": { "status": "REVOKED", "reason": "Kecurangan bukti kompetensi" }
}
```

### 9.4. Revoke Certificate

- Endpoint: `POST /admin/certificates/{id}/revoke`
- Role: ADMIN
- Body: `{"reason": "Kecurangan bukti kompetensi"}`

## 10. Notifications (F8)

### 10.1. Get Notifications

- Endpoint: `GET /notifications/me`
- Role: All Authenticated
- Response (200):
```json
{
  "success": true,
  "data": [
    { "id": "uuid", "title": "Pembayaran Berhasil", "message": "Akses kelas telah dibuka.", "is_read": false, "created_at": "..." }
  ]
}
```

### 10.2. Mark as Read

- Endpoint: `PATCH /notifications/{id}/read`

