
### 📄 `docs/06-feature-specification.md`
```markdown
# Feature Specification (Untuk Prompt AI)

## Spesifikasi Teknis: Upload Evidence
- **Endpoint:** `POST /api/v1/evidence/upload`
- **Payload:** `multipart/form-data` (`session_id`, `file`).
- **Validasi Backend:**
  1. Cek apakah `provider_selections` untuk `session_id` tersebut sudah ada.
  2. Jika belum ada, return `400 Bad Request: "Menunggu pemilihan opsi dari Gilba"`.
  3. Validasi tipe file (PDF, JPG, PNG) dan ukuran max 10MB.

## Spesifikasi Teknis: Grade Assessment
- **Endpoint:** `POST /api/v1/assessments/{evidence_id}/grade`
- **Payload:** `{"decision": "SATISFACTORY", "feedback": "Kerja bagus"}`
- **Aturan:** Jika `decision = NOT_YET`, hitung attempt. Jika attempt > 2, return `403 Forbidden: "Batas reassessment habis"`.

## Spesifikasi Teknis: F6 - Payment (PT Mahir)
- **Endpoint:** `POST /api/v1/payments/create`
- **Payload:** `{"enrolment_id": "uuid", "type": "TRAINING" | "ASSESSMENT"}`
- **Response:** `{"redirect_url": "https://pt-mahir.com/pay/...", "invoice_number": "INV-..."}`
- **Webhook Logic:** Saat menerima `PAYMENT_SUCCESS`, sistem wajib menjalankan fungsi `calculate_revenue_split(enrolment_id)` yang menghitung 55% untuk Gilba dan 45% untuk Redline.

## Spesifikasi Teknis: F7 - Certificate
- **Endpoint:** `GET /api/v1/certificates/{cert_no}/download`
- **PDF Generator:** Gunakan library `WeasyPrint` (Python) atau `PDFKit`.
- **QR Code:** Gunakan library `qrcode`. QR harus mengarah ke URL `https://lms.redline.id/verify/{cert_no}`.
- **Revocation:** Admin menekan tombol "Cabut Sertifikat" -> Status berubah menjadi `REVOKED` -> Halaman verifikasi publik otomatis menampilkan tulisan merah "SERTIFIKAT DICABUT".
