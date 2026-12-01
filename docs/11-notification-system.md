### 📄 `docs/11-notification-system.md`
```markdown
# Notification System

## 1. Trigger & Aksi (Event-Driven)
| Event Code | Trigger | Penerima | Channel |
| :--- | :--- | :--- | :--- |
| `TIME_LOCK_WARNING` | Cron Job H-7, H-3, H-1 | Learner & Gilba | Email + In-App |
| `EVIDENCE_SUBMITTED` | Learner klik Upload | Trainer | In-App |
| `GRADE_RELEASED` | Trainer submit nilai | Learner | Email + In-App |
| `PAYMENT_SUCCESS` | Webhook PT Mahir | Learner, Admin | Email |
| `CERTIFICATE_ISSUED` | Auto-generate selesai | Learner & Gilba | Email + In-App |

## 2. Database Schema (Supabase)
```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id),
    type VARCHAR(50) NOT NULL, -- 'INFO', 'SUCCESS', 'WARNING'
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

## Aturan Notifikasi Time-Lock

- H-7: "Sisa 7 hari untuk menyelesaikan pembelajaran. Hubungi Gilba jika terkendala."
- H-1: "BESOK adalah batas akhir. Akses akan dikunci otomatis."
- H+1 (LAPSED): "Akses dikunci. Silakan daftar ulang (tanpa refund)."


