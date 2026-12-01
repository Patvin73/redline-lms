### 📄 `13-email-system.md`
```markdown
# Email System

- **Library:** `fastapi-mail`
- **Template Engine:** `Jinja2` (HTML)
- **Provider:** Resend (Production), Mailhog (Local Dev).

## Template Wajib:
1. `verify_email.html` -> Kirim link aktivasi (Token expire 24 jam).
2. `payment_receipt.html` -> Lampirkan Invoice PDF. Berisi rincian biaya.
3. `grade_result.html` -> Berisi status *Satisfactory* atau *Not Yet* beserta feedback dari Trainer.
4. `certificate_issued.html` -> Lampirkan Sertifikat PDF + QR Code.

## Variabel Wajib (Jinja2):
- `{{ user_name }}`
- `{{ course_title }}`
- `{{ action_url }}`
- `{{ deadline_date }}` (Khusus email peringatan)
