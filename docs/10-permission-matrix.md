### 📄 `docs/10-permission-matrix.md`
```markdown
# Permission Matrix & RLS Policies

## 1. Matriks Hak Akses (RBAC)
| Fitur / Aksi | Admin | Trainer | Gilba | Learner |
| :--- | :--- | :--- | :--- | :--- |
| **Upload Bulk CSV** | ✅ | ❌ | ❌ | ❌ |
| **Lihat Soal / Instrumen Asesmen** | ✅ | ✅ | ❌ | ❌ |
| **Pilih Opsi Praktik (A/B/C/D)** | ❌ | ❌ | ✅ | ❌ |
| **Upload File Evidence** | ❌ | ❌ | ❌ | ✅ |
| **Menilai Evidence (Satisfactory)** | ❌ | ✅ | ❌ | ❌ |
| **Lihat Progres Peserta Rujukan** | ✅ | ✅ | ✅ | ❌ (Hanya milik sendiri) |
| **Lihat Laporan Keuangan 55/45** | ✅ | ❌ | ✅ (Hanya komisi) | ❌ |
| **Terbitkan / Cabut Sertifikat** | ✅ | ❌ | ❌ | ❌ |

## 2. Aturan MoU (Pasal 19.3)
- **Gilba DILARANG KERAS** mengakses endpoint `/assessments` atau `/quizzes`. Jika mencoba, Backend harus mengembalikan `403 Forbidden`.

## 3. Implementasi Supabase Row Level Security (RLS)
Backend FastAPI menggunakan `service_role` (bypass RLS), namun **Frontend React** menggunakan `anon_key` (tunduk pada RLS).

```sql
-- 1. Gilba hanya bisa melihat enrolment yang dia rujuk
CREATE POLICY "Gilba view referred enrolments"
ON enrolments FOR SELECT
USING (auth.jwt() ->> 'role' = 'GILBA' AND referred_by_gilba_id = auth.uid());

-- 2. Learner hanya bisa melihat evidence miliknya sendiri
CREATE POLICY "Learner view own evidence"
ON evidence FOR SELECT
USING (auth.uid() = user_id);

-- 3. Trainer bisa melihat semua evidence yang statusnya PENDING
CREATE POLICY "Trainer view all evidence"
ON evidence FOR SELECT
USING (auth.jwt() ->> 'role' = 'TRAINER');
