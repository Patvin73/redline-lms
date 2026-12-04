

---

# Redline Academy LMS — Entity Relationship Diagram (ERD) Blueprint

**Versi:** 1.0
**Tanggal:** 4 Desember 2026
**Tujuan:** Dokumen ini adalah acuan utama (Single Source of Truth) untuk struktur database Supabase. Seluruh tim (Frontend, Backend, QA) wajib mengikuti relasi dan aturan yang tertuang di dalamnya.

---

## 1. Diagram ERD (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ ENROLMENTS : "memiliki"
    USERS ||--o{ EVIDENCE : "mengunggah"
    USERS ||--o{ CERTIFICATES : "menerima"
    USERS ||--o{ NOTIFICATIONS : "menerima"
    USERS ||--o{ AUDIT_LOGS : "menghasilkan"
    USERS ||--o{ PAYMENTS : "melakukan"
    USERS ||--o{ PROVIDER_SELECTIONS : "dipilih oleh Gilba"

    COURSES ||--o{ MODULES : "memiliki"
    COURSES ||--o{ ENROLMENTS : "diikuti"
    COURSES ||--o{ COURSE_UNITS : "mensyaratkan"
    COURSES ||--o{ CERTIFICATES : "diterbitkan untuk"

    UNITS ||--o{ COURSE_UNITS : "termasuk dalam"
    UNITS ||--o{ SESSIONS : "memetakan ke"

    MODULES ||--o{ SESSIONS : "berisi"

    SESSIONS ||--o{ ACTIVITY_OPTIONS : "menawarkan"
    SESSIONS ||--o{ EVIDENCE : "memerlukan bukti"
    SESSIONS ||--o{ PROVIDER_SELECTIONS : "dipilih opsinya"

    ACTIVITY_OPTIONS ||--o{ PROVIDER_SELECTIONS : "dipilih"

    ENROLMENTS ||--o{ EVIDENCE : "menghasilkan"
    ENROLMENTS ||--o{ ASSESSMENTS : "menjalani"
    ENROLMENTS ||--o{ PAYMENTS : "melibatkan"
    ENROLMENTS ||--o{ PROVIDER_SELECTIONS : "memiliki"

    EVIDENCE ||--o{ ASSESSMENTS : "dinilai dalam"

    ASSESSMENTS ||--o| CERTIFICATES : "menghasilkan"

    PAYMENTS ||--o{ REVENUE_SPLITS : "menghasilkan"

    USERS {
        uuid id PK
        text email UK
        text password_hash
        text full_name
        text role "ADMIN, TRAINER, GILBA, LEARNER"
        timestamptz consent_at "UU PDP"
        text referred_by_gilba_id FK
        text status
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    COURSES {
        uuid id PK
        text code "CUA20225"
        text title
        text benchmark_qualification
        int total_units "10"
        int core_units "3"
        int elective_units "7"
        text status
        timestamptz created_at
    }

    UNITS {
        uuid id PK
        text code "CUASOU211"
        text title
        text type "CORE, ELECTIVE"
        text release_version
        text tga_url
        timestamptz verified_at
    }

    COURSE_UNITS {
        uuid id PK
        uuid course_id FK
        uuid unit_id FK
        text requirement_type "CORE, ELECTIVE"
    }

    MODULES {
        uuid id PK
        uuid course_id FK
        int order_index
        text title
        text description
        timestamptz created_at
    }

    SESSIONS {
        uuid id PK
        uuid module_id FK
        text session_number "1.1"
        text title
        decimal duration_hrs
        decimal theory_hrs
        decimal min_practical_hrs
        text practical_outcome
        text delivery_mode
        timestamptz created_at
    }

    ACTIVITY_OPTIONS {
        uuid id PK
        uuid session_id FK
        char option_code "A, B, C, D"
        text theme
        text activity_text
        text resource_level
        boolean is_selected
    }

    ENROLMENTS {
        uuid id PK
        uuid user_id FK
        uuid course_id FK
        text pathway "TRAINING, RCC"
        text status "PENDING_PAYMENT, ACTIVE, COMPLETED, LAPSED"
        numeric training_fee_idr
        numeric assessment_fee_idr
        timestamptz enrolled_at
        timestamptz deadline_complete "180 hari"
        timestamptz assessment_deadline "60 hari"
        uuid referred_by_gilba_id FK
        timestamptz created_at
        timestamptz updated_at
    }

    PROVIDER_SELECTIONS {
        uuid id PK
        uuid enrolment_id FK
        uuid session_id FK
        uuid option_id FK
        uuid selected_by "user_id Gilba"
        timestamptz selected_at
    }

    EVIDENCE {
        uuid id PK
        uuid enrolment_id FK
        uuid session_id FK
        text file_url
        text file_type "PDF, JPG, MP4"
        text status "PENDING, SATISFACTORY, NOT_YET"
        int attempt_count
        uuid reviewed_by FK
        text reviewer_notes
        timestamptz submitted_at
        timestamptz reviewed_at
    }

    ASSESSMENTS {
        uuid id PK
        uuid evidence_id FK
        uuid trainer_id FK
        text decision "SATISFACTORY, NOT_YET"
        text feedback
        timestamptz assessed_at
    }

    CERTIFICATES {
        uuid id PK
        uuid enrolment_id FK
        text certificate_no UK
        text verification_hash UK
        text pdf_url
        text status "ISSUED, REVOKED"
        timestamptz issued_at
        timestamptz revoked_at
        text revoked_reason
    }

    PAYMENTS {
        uuid id PK
        uuid enrolment_id FK
        text invoice_number UK
        text type "TRAINING, ASSESSMENT"
        numeric amount_idr
        text status "PENDING, PAID, EXPIRED, FAILED"
        text gateway_ref
        jsonb gateway_raw
        timestamptz paid_at
    }

    REVENUE_SPLITS {
        uuid id PK
        uuid payment_id FK
        uuid gilba_id FK "user_id Gilba"
        numeric gilba_share "55%"
        numeric redline_share "45%"
        timestamptz calculated_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        text type "INFO, WARNING, DANGER"
        text title
        text message
        boolean is_read
        timestamptz created_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid user_id FK
        text action
        text entity
        text entity_id
        jsonb before_data
        jsonb after_data
        text ip_address
        timestamptz created_at
    }
```

---

## 2. Penjelasan Entitas (Data Dictionary)

### 2.1. Manajemen Pengguna & Keamanan
- **`users`**: Menyimpan seluruh pengguna LMS.
  - `role`: Membatasi hak akses (`ADMIN`, `TRAINER`, `GILBA`, `LEARNER`).
  - `consent_at`: Timestamp persetujuan UU PDP (Pasal 26 MoU). Wajib diisi sebelum user bisa *enrol*.
  - `referred_by_gilba_id`: Menautkan Learner ke Mitra Gilba yang merujuknya (untuk hitung komisi).
  - `deleted_at`: *Soft delete* untuk menghapus data tanpa menghilangkan histori.
- **`audit_logs`**: Mencatat semua aksi krusial (login, perubahan role, penilaian, penerbitan sertifikat) untuk keperluan audit dan keamanan.

### 2.2. Kurikulum & Kualifikasi (CUA20225)
- **`courses`**: Menyimpan kualifikasi utama (CUA20225) dengan aturan pengemasan: 10 unit total (3 Core + 7 Elective).
- **`units`**: Master data unit kompetensi dari training.gov.au (misal: `CUASOU211`).
- **`course_units`**: Tabel penghubung yang menetapkan unit mana yang masuk kategori Core dan Elective untuk kursus tertentu.
- **`modules`**: 12 Modul LMS (sesuai Metadata v6). Setiap modul terhubung ke satu kursus.
- **`sessions`**: 19 Sesi di dalam modul. Setiap sesi memiliki `practical_outcome` wajib dan `min_practical_hrs`.
- **`activity_options`**: 4 Opsi Praktik (A/B/C/D) per sesi. Gilba akan memilih 1-2 opsi melalui tabel `provider_selections`.

### 2.3. Pendaftaran & Pemilihan Opsi
- **`enrolments`**: Mencatat pendaftaran Learner. Berisi `deadline_complete` (180 hari) dan `assessment_deadline` (60 hari) untuk *time-lock* otomatis. Kolom `pathway` membedakan jalur Training vs RCC.
- **`provider_selections`**: Mencatat opsi mana yang dipilih Gilba untuk setiap sesi dan enrolment. Ini adalah kunci untuk memblokir upload Evidence jika belum dipilih.

### 2.4. Asesmen & Sertifikasi
- **`evidence`**: Bukti kompetensi yang diunggah Learner. Statusnya berubah dari `PENDING` menjadi `SATISFACTORY` atau `NOT_YET` setelah dinilai Trainer. `attempt_count` membatasi reassessment maksimal 2x.
- **`assessments`**: Keputusan akhir dari Trainer berdasarkan Evidence.
- **`certificates`**: Sertifikat digital dengan `verification_hash` unik untuk QR Code. Status bisa `REVOKED` (dicabut) sesuai MoU Pasal 13.9.

### 2.5. Keuangan & Pelaporan
- **`payments`**: Mencatat pembayaran biaya Training (Rp 8 Juta) dan Assessment (Rp 2,5 Juta) melalui PT Mahir.
- **`revenue_splits`**: Menyimpan hasil perhitungan otomatis 55% (Gilba) / 45% (Redline) setiap kali pembayaran lunas.
- **`notifications`**: Notifikasi in-app (time-lock warning, grade result, dll).

---

## 3. Aturan Bisnis Kunci (Business Rules)

1. **Aturan Time-Lock:** `enrolments.deadline_complete` dan `assessment_deadline` akan diperiksa oleh *Cron Job* setiap malam. Jika terlewati, status diubah menjadi `LAPSED` dan akses Learner dikunci.
2. **Blokir Evidence:** Sebelum Learner dapat mengunggah `evidence` untuk suatu `session_id`, sistem **wajib** memeriksa apakah sudah ada record di `provider_selections` untuk `enrolment_id` dan `session_id` tersebut. Jika belum, upload ditolak (`403 Forbidden`).
3. **RBAC (Role-Based Access Control):** Tabel `users.role` menentukan akses. Gilba **tidak akan pernah** memiliki akses ke tabel `assessments` atau `evidence` (kecuali statusnya saja), sesuai MoU Pasal 19.3.
4. **Revenue Split:** Setelah `payments.status` menjadi `PAID`, backend akan menghitung dan menyimpan 55% untuk Gilba dan 45% untuk Redline di tabel `revenue_splits`.
5. **Reassessment Limit:** Jika `evidence.attempt_count > 2` dan status masih `NOT_YET`, sistem memblokir upload ulang dan memicu eskalasi ke Admin (Sesuai MoU Pasal 15.5).

---

## 4. Catatan Implementasi

- **CUA20225 Packaging Rules:** Pastikan `course_units` hanya berisi 3 unit Core dan 7 unit Elective yang valid untuk kursus CUA20225. Backend harus memvalidasi hal ini saat Admin mengonfigurasi kursus.
- **Supabase RLS (Row Level Security):** Terapkan RLS pada tabel `enrolments` (Gilba hanya bisa melihat `referred_by_gilba_id` miliknya), `evidence` (Learner hanya miliknya), dan `assessments` (hanya Trainer/Admin).
- **Audit Trail:** Pastikan setiap perubahan pada `assessments` (keputusan Trainer) dan `certificates` (penerbitan/pencabutan) tercatat di `audit_logs`.
- **File Evidence:** File `evidence` wajib disimpan di *Private Bucket* Supabase Storage, dan diakses melalui *Signed URL* (berlaku maksimal 1 jam).

---
*Dokumen ini dibuat untuk memenuhi standar pengembangan perangkat lunak tingkat Enterprise (Redline Academy).*