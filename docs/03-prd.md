# Product Requirements Document (PRD)

## 🎯 Success Metrics
| Metric | Target |
|---|---|
| Completion rate | ≥ 75% |
| Time to first lesson after payment | < 5 menit |
| Certificate automation | 100% (Auto-generate) |
| Uptime | ≥ 99,5% |

## 📦 Feature Priority (V1)

### F1: Auth & UU PDP
- Registrasi dengan *checkbox* persetujuan UU PDP (Pasal 26 MoU).
- Login via Email/Password (Supabase Auth).
- Verifikasi email wajib sebelum enrolment.

### F2: Bulk Import (CSV) - Admin
- Admin upload `sessions.csv` dan `activity_options.csv`.
- Sistem memvalidasi relasi antar tabel secara otomatis (Course -> Cluster -> Module -> Session -> Option).
- *Error handling* jika format CSV salah.

### F3: Provider Selection - Gilba
- Gilba **wajib** memilih 1 atau 2 Opsi (A/B/C/D) per sesi untuk peserta rujukan.
- Jika belum dipilih, Learner **tidak bisa** mengunggah Evidence (Tombol disabled).

### F4: Learning & Evidence Management
- Learner mengakses 12 Modul, 19 Sesi (Teori).
- Upload Evidence (PDF/JPG/MP4) untuk memenuhi `Practical Outcome`.
- Progress bar dihitung otomatis.

### F5: Assessment & Time-Lock (MoU)
- Trainer menilai Evidence: `Satisfactory` atau `Not Yet`.
- Reassessment maksimal 2 kali (Pasal 15.5).
- **Auto-Lock (Cron Job):** Mengunci akses jika melewati 180 hari (belajar) atau 60 hari (daftar asesmen).

### F6: Payment Integration (PT Mahir)
- Pembayaran Biaya Pelatihan (Rp 8.000.000) di awal.
- Pembayaran Biaya Asesmen (Rp 2.500.000) sebelum asesmen.
- Integrasi Webhook PT Mahir untuk konfirmasi otomatis.
- Kalkulasi *Revenue Split* 55% (Gilba) / 45% (Redline) secara otomatis.

### F7: Certificate Generation & Verification
- Generate PDF + QR Code otomatis setelah Learner lulus semua sesi.
- Halaman verifikasi publik (`/verify/{cert_no}`).
- Fitur *Revocation* (Pencabutan) oleh Admin jika ada kecurangan (Pasal 13.9 MoU).

### F8: Notification System
- Notifikasi In-App dan Email.
- Trigger: Pembayaran sukses, Evidence baru, Hasil nilai keluar, Peringatan Time-Lock (H-7, H-3, H-1).

---
*Catatan: Fitur Management Dashboard (KPI) dan Reporting (Export CSV/Excel) masuk dalam kategori "Should Have" (V1.1) dan akan dikerjakan jika V1 sudah stabil.*
