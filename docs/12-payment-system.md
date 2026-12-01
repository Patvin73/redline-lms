### 📄 `docs/12-payment-system.md`
```markdown
# Payment System (PT Mahir)

## 1. Alur Data
1. Learner klik "Bayar".
2. Backend FastAPI generate `invoice_number` (Status: `PENDING`).
3. Backend *request* ke API PT Mahir untuk mendapatkan `payment_url`.
4. Learner di-*redirect* ke `payment_url`.
5. PT Mahir kirim `POST /api/v1/payments/webhook` ke Backend.
6. Backend memverifikasi `signature` (HMAC-SHA256).
7. Backend update DB: `status = PAID`, lalu hitung 55% (Gilba) / 45% (Redline).

## 2. Skema Database
```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY,
    enrolment_id UUID REFERENCES enrolments(id),
    invoice_number VARCHAR(50) UNIQUE NOT NULL,
    amount_idr NUMERIC(12,2) NOT NULL, -- 8000000 atau 2500000
    type VARCHAR(20) CHECK (type IN ('TRAINING', 'ASSESSMENT')),
    status VARCHAR(20) DEFAULT 'PENDING', -- PENDING, PAID, EXPIRED
    gateway_ref VARCHAR(255), -- ID dari PT Mahir
    paid_at TIMESTAMPTZ
);

## 3. Logika Split Revenue (Python)

def calculate_revenue_split(payment_amount: float, referred_by_gilba_id: str):
    if not referred_by_gilba_id:
        return {"redline": payment_amount, "gilba": 0}

    gilba_share = payment_amount * 0.55
    redline_share = payment_amount * 0.45
    return {"redline": redline_share, "gilba": gilba_share}

