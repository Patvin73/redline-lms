# Security Requirements, Rules & Threat Model — Redline Academy LMS

Dokumen ini mendefinisikan standar keamanan yang mengikat bagi seluruh tim pengembang (Frontend, Backend, DevOps) dan menjadi acuan audit keamanan sebelum sistem di-*launching*.

---

## 1. SECURITY RULES (Prinsip Dasar Keamanan)

1. **Zero Trust Architecture:** Jangan pernah memercayai *input* dari *client* (Frontend). Semua data yang masuk ke Backend harus divalidasi ulang menggunakan Pydantic (Python) atau Zod (TypeScript).
2. **Least Privilege:** Pengguna (termasuk Admin dan AI) hanya diberikan akses seminimal mungkin untuk menyelesaikan tugasnya.
    *   *Contoh:* Gilba hanya bisa `SELECT` tabel `enrolments` di mana `referred_by_gilba_id` sesuai dengan ID mereka.
3. **Defense in Depth:** Keamanan tidak boleh bergantung pada satu lapisan saja. Terapkan validasi di UI, API *Middleware*, dan Row Level Security (RLS) di Database.
4. **Secure Defaults:** Pengaturan bawaan haruslah aman. (Misal: Endpoint baru secara default tertutup, harus dibuka secara eksplisit berdasarkan Role).
5. **Secrets Management:** Dilarang keras menulis *password*, API *Key*, atau JWT *Secret* di dalam kode (`.py` atau `.tsx`). Gunakan `.env` (lokal) dan *Environment Variables* (Production).

---

## 2. LOGIN RULES (Autentikasi & Manajemen Sesi)

### 2.1. Kebijakan Password
*   **Minimal 8 karakter**, kombinasi huruf besar, huruf kecil, angka, dan simbol.
*   Password **wajib** di-*hash* menggunakan **bcrypt** (cost factor 12) atau **Argon2id** sebelum disimpan ke database.

### 2.2. Kebijakan Login & Sesi (JWT)
*   **Token Expiry:**
    *   *Access Token (JWT):* Berlaku maksimal **15 menit**.
    *   *Refresh Token:* Berlaku maksimal **7 hari** (disimpan di HttpOnly Cookie).
*   **Rate Limiting:** Implementasi menggunakan library **`slowapi`** di FastAPI. Maksimal **5 request/menit** untuk endpoint `/auth/login`.
*   **Account Lockout:** Jika gagal login 5 kali berturut-turut, akun dikunci sementara selama 15 menit.
*   **CORS:** Hanya izinkan domain frontend yang terdaftar (`https://lms.redline.id` dan `http://localhost:5173` untuk dev). Jangan gunakan `*`.

### 2.3. Aturan Khusus UU PDP (MoU Pasal 26)
*   Setiap proses registrasi **wajib** menyertakan parameter `consent: true` (checkbox persetujuan).
*   Backend **wajib** menyimpan *timestamp* `consent_at` di tabel `users`.
*   Jika user menarik persetujuan, Admin harus bisa menonaktifkan akun dan menghapus data (Soft Delete).

### 2.4. Logout & Invalidation
*   Saat pengguna *Logout*, *Refresh Token* harus dihapus dari cookie/database, dan *Access Token* tidak boleh bisa digunakan lagi.

---

## 3. DATA RULES (Klasifikasi, File Upload & Retensi)

### 3.1. Klasifikasi Data
| Level | Contoh Data | Aturan Penanganan |
| :--- | :--- | :--- |
| **Public** | Nama Kursus, Deskripsi Modul | Boleh diakses tanpa login (katalog). |
| **Internal** | Data Materi Teori, Daftar Kelas | Hanya untuk pengguna yang sudah *login*. |
| **Confidential (PII)** | Nama, Email, No. HP, Foto KTP | Wajib disamarkan di UI. Hanya pemilik akun & Admin. |
| **Sensitive** | Jawaban Asesmen, Instrumen Soal, Bukti | Hanya untuk Trainer/Admin. **Gilba DILARANG MELIHAT.** |

### 3.2. File Upload Security (Supabase Storage)
- **MIME Type Whitelist:** Hanya izinkan `application/pdf`, `image/jpeg`, `image/png`, `video/mp4`. Validasi MIME *type* (magic bytes) di backend, bukan hanya ekstensi.
- **Max Size:** Maksimal **20 MB** per file.
- **Penyimpanan:** **Jangan pernah** menyimpan file di folder `public`. Gunakan *Private Bucket*.
- **Akses File:** Wajib menggunakan **Signed URL** (berlaku maksimal 1 jam) yang di-*generate* oleh Backend setelah memvalidasi hak akses user.

### 3.3. Enkripsi Data
*   **Data in Transit:** Wajib HTTPS (TLS 1.2+), paksa *redirect* HTTP ke HTTPS.
*   **Data at Rest:** Ter-*encrypt* bawaan Supabase.
*   **Data Masking:** Log sistem (Error Log, Audit Log) tidak boleh menampilkan *password*, *token*, atau PII.

### 3.4. Data Retention (Penyimpanan Data)
Sesuai MoU Pasal 15.4 dan 26:
*   **Data Belajar (Progress):** Disimpan permanen selama akun aktif.
*   **Bukti Kompetensi (Evidence):** Disimpan **12 bulan** setelah kelulusan, lalu diarsipkan untuk audit.
*   **Audit Logs:** Disimpan minimal **1 tahun**.

---

## 4. THREAT MAP (Pemetaan Ancaman & Mitigasi)

| ID | Threat (Ancaman) | Vektor Serangan | Dampak | Mitigasi |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | **SQL Injection** | Input form disisipi query SQL (`' OR 1=1 --`). | Data bocor/terhapus. | Gunakan ORM (SQLModel/SQLAlchemy) & Pydantic. Dilarang *raw query*. |
| **T2** | **Broken Access Control** | Peserta/Gilba akses URL `/api/trainer/assessments` manual. | Gilba melihat soal ujian (Melanggar MoU). | *Middleware Role Check* di FastAPI + RLS di Supabase. |
| **T3** | **Webhook Spoofing** | Penyerang kirim *fake request* ke `/payments/webhook` seolah dari PT Mahir. | Peserta dapat akses gratis (Rugi Finansial). | Verifikasi **Signature Key** HMAC-SHA256 dari PT Mahir. Jika invalid, *reject* `401`. |
| **T4** | **Sensitive Data Exposure** | File Evidence ter-*upload* ke *bucket* publik. | Kebocoran PII. | *Private Bucket* + *Signed URL* (1 jam). |
| **T5** | **XSS (Cross-Site Scripting)** | Input *script* jahat di *feedback* atau nama profil. | Sesi pengguna dicuri. | React meng-*escape* default. Jangan pakai `dangerouslySetInnerHTML` tanpa sanitasi (DOMPurify). |
| **T6** | **Brute Force Login** | Bot coba ribuan kombinasi *password*. | Akun diambil alih. | Rate limiting `slowapi` (5x/menit) + *Account Lockout*. |
| **T7** | **Time-Lock Bypass** | Peserta manipulasi *frontend* React untuk ubah tanggal. | Melanggar aturan 180/60 hari MoU. | **Validasi waktu HANYA di Backend** berdasarkan `CURRENT_TIMESTAMP` database. |
| **T8** | **IDOR (Insecure Direct Object Reference)** | Peserta A ganti URL `/evidence/uuid-peserta-B`. | Pelanggaran privasi. | Validasi `WHERE id = :id AND user_id = :current_user_id`. |

### 4.1. Penanganan Insiden (Incident Response)
1.  **Isolasi:** Matikan sementara endpoint yang diserang.
2.  **Investigasi:** Cek *Audit Logs* (IP, user, waktu).
3.  **Notifikasi:** Jika data bocor, laporkan ke CEO & Compliance dalam 1x24 jam (UU PDP).
4.  **Perbaikan:** *Patch* kode, tambahkan *test case*, lalu *deploy* ulang.
