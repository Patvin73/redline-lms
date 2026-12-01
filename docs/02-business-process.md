# DOKUMEN BISNIS PROSES REDLINE ACADEMY LMS (VERSI 3.0)
**Learning Management System untuk Kemitraan Redline Academy & Gilba**
**Versi Dokumen:** 3.0 (Final Blueprint)
**Tanggal:** 29 November 2026
**Status:** *Approved for Development*

---

## Daftar Isi
*   **Bab 1 Pendahuluan** (1.1 Tentang LMS, 1.2 Tujuan, 1.3 Ketentuan Umum)
*   **Bab 2 Analisis Proses (As-Is vs To-Be)**
*   **Bab 3 Stakeholder dan Pengguna**
*   **Bab 4 Proses Bisnis To-Be (Alur & Diagram)**
*   **Bab 5 Keamanan Data & Kepatuhan UU PDP**
*   **Bab 6 Aturan Otomatisasi Sistem (Automation Rules)**
*   **Bab 7 Penutup**
*   **Bab 8 Lampiran (Glosarium)**

---

## Bab 1 Pendahuluan

### 1.1 Tentang Redline Academy LMS
Redline Academy LMS adalah platform *Training Management* dan *Learning Management System* yang dirancang untuk mendukung sertifikasi **Assistant Sound & Stage Technician (Kode: CUA30425ST)**. Platform ini mengintegrasikan peran **Redline Academy** (sebagai pemilik sistem & asesor) dan **Gilba & Co** (sebagai mitra penyedia praktik). Sistem mengotomatisasi siklus pelatihan dari registrasi hingga sertifikasi digital, memastikan kepatuhan terhadap MoU dan Metadata Kurikulum v6.

### 1.2 Tujuan
1. Memberikan acuan alur kerja bagi tim *Developer* (Frontend & Backend) dalam menulis kode.
2. Menyelaraskan pemahaman antara Redline, Gilba, dan *Stakeholder* terkait.
3. Memastikan setiap transisi status (pembayaran, upload evidence, penilaian) tercatat otomatis di database.

### 1.3 Ketentuan Umum
*   **Learner:** Peserta pelatihan yang terdaftar.
*   **Gilba:** Mitra penyedia materi & praktik (wajib memilih Opsi Praktik A/B/C/D).
*   **Trainer:** Asesor eksklusif Redline (menilai *Evidence*).
*   **Practical Outcome:** Target kompetensi wajib per sesi.
*   **Evidence:** Bukti kompetensi (file) yang diunggah Learner.

---

## Bab 2 Analisis Proses (As-Is vs To-Be)
*Bagian ini menjelaskan alasan transformasi digital (nilai tambah sistem).*

| Aspek | Proses As-Is (Manual) | Proses To-Be (Redline LMS) |
| :--- | :--- | :--- |
| **Registrasi** | Form kertas, verifikasi email manual. | Registrasi mandiri, *Consent* UU PDP otomatis, verifikasi email. |
| **Pemilihan Praktik** | Tidak terstruktur (via WhatsApp/Chat). | **Sistem memblokir** akses upload jika Gilba belum memilih Opsi (A/B/C/D). |
| **Pelacakan Waktu** | Rawan lupa, tidak ada *reminder*. | **Auto-lock (180/60 hari)** dan notifikasi bertahap (H-7, H-3, H-1). |
| **Unggah Bukti** | Kirim via Email / Cloud Storage. | Upload langsung ke LMS (terhubung ke *Practical Outcome* sesi). |
| **Penilaian** | Spreadsheet terpisah. | *Dashboard* Trainer dengan status *Satisfactory* / *Not Yet*. |
| **Sertifikat** | Desain statis, rawan pemalsuan. | PDF otomatis dengan *QR Code* (Verifikasi Publik). |

---

## Bab 3 Stakeholder dan Pengguna

### 3.1 Struktur Peran

```mermaid
flowchart TD
    A[ADMIN SISTEM] --> B[ADMIN OPERASIONAL]
    B <--> C[GILBA / MITRA]
    B --> D[TRAINER / ASESOR]
    C -.->|Pilih Opsi A/B/C/D| E[LEARNER]
    D -->|Nilai Evidence| E

    classDef default fill:#1a2130,stroke:#6f86b8,stroke-width:2px,color:#e9eef7;
    classDef mitra fill:#212a3c,stroke:#3ecf8e,stroke-width:2px,color:#e9eef7;
    class C mitra;
```

### 3.2 Tanggung Jawab Utama

1. Learner: Belajar teori, praktik, upload Evidence, bayar asesmen, unduh sertifikat.
2. Trainer (Redline): Menilai Evidence, memberi feedback. (Tidak bisa diakses Gilba).
3. Gilba (Mitra): Memilih Opsi Praktik (A/B/C/D), memantau progres peserta rujukan, melihat komisi 55%.
4. Admin Redline: Bulk Import (CSV), kelola Payment Gateway, terbitkan/cabut sertifikat.

## Bab 4 Proses Bisnis To-Be

### 4.1 Proses Registrasi & Persetujuan UU PDP
```mermaid
flowchart TD
    subgraph GUEST
        G1([Mulai]) --> G2[Isi Form Registrasi]
        G2 --> G3[Centang Persetujuan UU PDP]
    end
    subgraph SYSTEM
        S1[Validasi Email & Password] --> S2{Duplikasi?}
        S2 -- Ya --> S3[Tampilkan Error]
        S2 -- Tidak --> S4[Simpan Status: Pending]
        S4 --> S5[Kirim Token Verifikasi]
        S5 --> S6[Verifikasi Token & Active]
    end
    G3 --> S1
    G2 --> S1
```

- Business Rules: Wajib centang UU PDP (Pasal 26 MoU). Token expire 24 jam.

### 4.2 Proses Enrolment & Rujukan Mitra
```mermaid
flowchart TD
    L1([Learner Pilih Course]) --> S1[Cek Kuota & Prasyarat]
    S1 --> S2{Kuota Ada?}
    S2 -- Tidak --> S3[Tombol Disabled]
    S2 -- Ya --> S4[Buat Enrolment PENDING]
    S4 --> S5[Lock Kuota 30 Menit]
    S5 --> S6[Generate Invoice]
    S6 -.->|Deteksi Referral| G1[Catat referred_by_gilba_id]
```

- Business Rules: Kuota lepas otomatis jika timeout 30 menit. Enrolment belum aktif sampai bayar.

### 4.3 Proses Pembayaran & Split Revenue
```mermaid
sequenceDiagram
    participant L as Learner
    participant S as LMS
    participant PG as PT Mahir
    L->>S: Bayar Rp 8.000.000
    S->>PG: Request Transaksi
    PG-->>L: Halaman Bayar
    L->>PG: Sukses Bayar
    PG->>S: Webhook PAYMENT_SUCCESS
    S->>S: Verifikasi Signature
    S->>S: Hitung 55% (Gilba) / 45% (Redline)
    S-->>L: Email Kwitansi & Akses LMS Aktif
```

- Business Rules: Webhook wajib diverifikasi signature-nya. Pembagian dana dihitung otomatis oleh sistem saat status berubah PAID.

### 4.4 Proses Pembelajaran & Pemilihan Opsi (Krusial)

Ini adalah pembeda utama LMS kita. Learner tidak bisa praktik sebelum Gilba menentukan opsinya.

```mermaid
flowchart TD
    subgraph LEARNER
        L1[Buka Sesi Teori] --> L2{Cek Opsi Gilba}
        L2 -- Belum Dipilih --> L3[Tombol Upload Disabled]
        L2 -- Sudah --> L4[Lakukan Praktik & Upload Evidence]
    end
    subgraph GILBA
        G1[Pilih Sesi] --> G2[Pilih 1-2 Opsi: A/B/C/D]
        G2 --> G3[Simpan ke Sistem]
    end
    subgraph SYSTEM
        S1[Tampilkan Opsi ke Learner] --> S2[Terima Evidence]
        S2 --> S3[Ubah Status: Menunggu Review]
    end
    G3 --> S1
    L4 --> S2
```

- Business Rules: Sistem memblokir unggahan Evidence jika status provider_selections kosong. Gilba hanya boleh memilih 1-2 Opsi (Sesuai Metadata v6).

### 4.5 Proses Asesmen (Trainer)
```mermaid
flowchart TD
    L1[Bayar Asesmen Rp 2.5 Juta] --> S1[Masuk Antrean Trainer]
    S1 --> T1[Trainer Review Evidence]
    T1 --> T2{Sesuai Practical Outcome?}
    T2 -- Ya --> T3[Set: SATISFACTORY]
    T2 -- Tidak --> T4[Set: NOT YET + Feedback]
    T3 --> S2[Sistem Cek Kelulusan]
    T4 --> L2[Learner Reassessment Maks 2x]
```

- Business Rules: Trainer menilai berdasarkan Practical Outcome wajib. Maksimal reassessment adalah 2 kali (Pasal 15.5 MoU).

### 4.6 Proses Sertifikasi
```mermaid
flowchart LR
    A[Semua Sesi Satisfactory] --> B[Status Enrolment: COMPLETED]
    B --> C[Generate PDF + QR Code Hash]
    C --> D[Kirim Email ke Learner]
    D --> E[Verifikasi Publik via QR]
    E -.->|Admin Cabut| F[Status: REVOKED]
```

- Business Rules: Sertifikat digenerate otomatis. Admin dapat mencabut sertifikat jika ada kecurangan (Pasal 13.9 MoU).

## Bab 5 Keamanan Data & Kepatuhan UU PDP

1. Consent (Persetujuan): Saat registrasi, checkbox UU PDP wajib dicentang. Sistem menyimpan consent_at di database.

2. Row Level Security (RLS):
- Data evidence hanya bisa dilihat oleh Learner yang bersangkutan, Trainer yang ditugaskan, dan Admin.
- Gilba HANYA bisa melihat status progres, TIDAK BISA melihat isi file soal atau penilaian.

3. Retensi Data: Data Evidence yang sudah diverifikasi disimpan selama 12 bulan untuk keperluan audit, lalu diarsipkan.

## Bab 6 Aturan Otomatisasi Sistem (Automation Rules)

Sistem akan menjalankan Cron Job / Background Task berikut secara otomatis:

Aturan	Trigger	Aksi Sistem
Timeout Pembayaran	30 menit setelah enrolment	Batalkan enrolment, lepas kuota.
Batas Belajar (180 Hari)	Setiap tengah malam	Ubah status ke LAPSED, kunci akses LMS, kirim email ke Learner & Gilba.
Batas Daftar Asesmen (60 Hari)	Setiap tengah malam	Kunci pendaftaran asesmen.
Blokir Upload Evidence	Learner membuka Sesi	Tombol Disabled hingga Gilba memilih Opsi.
Reassessment Limit	Trainer beri nilai Not Yet ke-3	Kunci form, eskalasi ke Admin.

## Bab 7 Penutup

Dokumen Business Process ini (Versi 3.0) telah disusun secara komprehensif dengan mengintegrasikan Draf Final MoU, Metadata Kurikulum v6, dan Gantt Chart 13 Minggu.

Dokumen ini berfungsi sebagai Blueprint Utama (Single Source of Truth) bagi seluruh tim pengembang (Frontend, Backend, QA) dan pemangku kepentingan. Segala bentuk pengembangan kode (Sprint 1 hingga Sprint 10) wajib mengacu pada alur proses dan aturan bisnis yang tertuang di dalam dokumen ini. Setiap perubahan scope di masa depan harus melalui persetujuan Change Request dan pembaruan dokumen ini.

## Bab 8 Lampiran (Glosarium)

- RCC (Recognition of Current Competence): Jalur asesmen langsung tanpa pelatihan bagi yang sudah berpengalaman (Pasal 14 MoU).
- Evidence: Bukti fisik/digital (foto, video, dokumen) yang diunggah Learner untuk menunjukkan kompetensi.
- Practical Outcome: Hasil wajib yang harus dicapai Learner per sesi (terlepas dari opsi aktivitas yang dipilih).
- Provider Selection: Tindakan Gilba memilih Opsi Praktik (A/B/C/D) untuk peserta mereka di dalam sistem.
- RLS (Row Level Security): Fitur Supabase untuk membatasi akses data per baris (misal: Gilba hanya bisa melihat data rujukannya sendiri).
