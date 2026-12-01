# Testing & QA (Fokus pada Aturan Bisnis MoU)

## 1. Skenario UAT Wajib (Untuk Owner)
1. **UAT-01 (Gilba Block):** Gilba belum memilih opsi. Learner klik "Upload", sistem menolak (Tombol disabled).
2. **UAT-02 (Time-Lock):** Simulasikan tanggal di database menjadi H+181. Sistem mengunci akses Learner dengan status `LAPSED`.
3. **UAT-03 (Reassessment):** Trainer memberikan "Not Yet" 3 kali. Sistem memblokir upload ke-4 dan memunculkan notifikasi "Eskalasi ke Admin".
4. **UAT-04 (RBAC):** Login sebagai Gilba, coba akses URL `/trainer/assessments`. Sistem harus *redirect* ke 403 Forbidden.
5. **UAT-05 (Revenue):** Webhook sukses dari PT Mahir. Cek di Database, pastikan tercatat 55% untuk Gilba dan 45% untuk Redline.

## 2. Unit Test (Backend / Pytest)
- Test fungsi `calculate_revenue_split()` memastikan output 55/45 benar.
- Test endpoint `/auth/register` menolak request jika `consent = false`.

## 3. E2E Test (Frontend / Playwright)
- Simulasikan alur: Register -> Login -> Pilih Opsi (Gilba) -> Upload Evidence (Learner) -> Nilai (Trainer) -> Download Sertifikat.
