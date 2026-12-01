# Database Schema (Supabase SQL)

## 1. Tabel Users & Auth
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email TEXT UNIQUE NOT NULL,
    role TEXT CHECK (role IN ('ADMIN', 'TRAINER', 'GILBA', 'LEARNER')) NOT NULL,
    consent_at TIMESTAMPTZ, -- Untuk UU PDP
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

## 2. Tabel Kurikulum - Metadata v6
```sql
CREATE TABLE sessions (
    id UUID PRIMARY KEY,
    module_id UUID REFERENCES modules(id),
    session_number TEXT NOT NULL,
    title TEXT NOT NULL,
    practical_outcome TEXT NOT NULL, -- Wajib diisi
    min_practical_hrs DECIMAL(3,1) NOT NULL
);

CREATE TABLE activity_options (
    id UUID PRIMARY KEY,
    session_id UUID REFERENCES sessions(id),
    option_code CHAR(1) CHECK (option_code IN ('A', 'B', 'C', 'D')),
    activity_text TEXT NOT NULL
);
```

## 3. Tabel Transaksional
```sql
CREATE TABLE provider_selections (
    id UUID PRIMARY KEY,
    enrolment_id UUID REFERENCES enrolments(id),
    session_id UUID REFERENCES sessions(id),
    selected_option_id UUID REFERENCES activity_options(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE evidence (
    id UUID PRIMARY KEY,
    enrolment_id UUID REFERENCES enrolments(id),
    session_id UUID REFERENCES sessions(id),
    file_url TEXT NOT NULL,
    status TEXT CHECK (status IN ('PENDING', 'SATISFACTORY', 'NOT_YET')),
    attempt_count INTEGER DEFAULT 1,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

