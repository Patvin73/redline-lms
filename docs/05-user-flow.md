# User Flow (Mermaid)

## 1. Flow Pemilihan Opsi (Gilba & Learner)
```mermaid
sequenceDiagram
    participant G as Gilba
    participant L as Learner
    participant S as System
    G->>S: Pilih Opsi (Sesi 2.1, Opsi A)
    S->>S: Simpan provider_selections
    L->>S: Buka Sesi 2.1
    S-->>L: Tampilkan Opsi A
    L->>S: Upload Evidence
```

## 2. Flow Asesmen & Reassessment
```mermaid
flowchart TD
    A[Learner Upload Evidence] --> B[Trainer Review]
    B --> C{Sesuai Outcome?}
    C -- Ya --> D[Status: SATISFACTORY]
    C -- Tidak --> E[Status: NOT_YET]
    E --> F[Learner Reassessment]
    F --> B
```
