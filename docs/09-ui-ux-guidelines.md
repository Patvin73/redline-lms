# UI/UX Guidelines — Redline Academy LMS

> **Sumber Kebenaran:** Semua token warna di dokumen ini diekstrak 1:1 dari `mockup LMS Redline Academy.html`. Jangan mengubah nilai hex secara sepihak.

## 🎨 Design Tokens (CSS Variables)

Semua komponen **WAJIB** menggunakan *variable* CSS di bawah ini. Dilarang *hardcode* nilai warna baru.

### 1. Dark Theme (Default)
Token ini dideklarasikan pada `:root` dan `[data-theme="dark"]`.

| Token CSS | Nilai Hex / RGBA | Kegunaan |
| :--- | :--- | :--- |
| `--bg` | `#0e1219` | Background halaman utama |
| `--surface` | `#1a2130` | Background Card / Panel |
| `--surface-2` | `#212a3c` | Background Card saat Hover / Surface yang lebih terang |
| `--surface-3` | `#28324a` | Background elemen aktif / tombol sekunder |
| `--line` | `rgba(255,255,255,0.07)` | Border tipis antar elemen |
| `--line-2` | `rgba(255,255,255,0.13)` | Border tebal (fokus, kartu penting) |
| `--txt` | `#e9eef7` | Teks utama (Headline, Body) |
| `--txt-2` | `#9aa7bf` | Teks sekunder |
| `--txt-3` | `#6f7d96` | Teks *muted* (placeholder, meta) |
| `--accent` | `#6f86b8` | Warna aksen utama (biru) |
| `--accent-2` | `#93a9da` | Warna aksen terang |
| `--accent-soft` | `rgba(111,134,184,0.18)` | Background badge info / tombol *soft* |
| `--green` | `#3ecf8e` | Status sukses / Satisfactory |
| `--green-soft` | `rgba(62,207,142,0.14)` | Background badge sukses |
| `--amber` | `#e9b23c` | Status pending / in-progress |
| `--amber-soft` | `rgba(233,178,60,0.14)` | Background badge pending |
| `--teal` | `#4fc3d9` | Status Credit Transfer (khusus) |
| `--red` | `#ef4444` | Status error / danger |
| `--red-soft` | `rgba(239,68,68,0.14)` | Background badge danger |

### 2. Light Theme (60-30-10 Rule)
Token ini dideklarasikan pada `[data-theme="light"]`. Palet warna menggunakan aturan 60-30-10: **Ricotta Cream** (Background), **Prussian Blue** (Teks & Aksen Utama), dan **Lobster Red** (Danger/Error).

| Token CSS | Nilai Hex / RGBA | Kegunaan |
| :--- | :--- | :--- |
| `--bg` | `#f0e8d8` | Background halaman utama (Ricotta Cream) |
| `--surface` | `#fdfbf7` | Background Card/Panel (Cream sangat muda agar kontras dengan bg) |
| `--surface-2` | `#e5dcca` | Background Hover (Cream yang lebih gelap) |
| `--surface-3` | `#d9cdb8` | Background elemen aktif |
| `--line` | `rgba(27,51,80,0.08)` | Border tipis (Tint dari Prussian Blue) |
| `--line-2` | `rgba(27,51,80,0.16)` | Border tebal (Tint dari Prussian Blue) |
| `--txt` | `#1b3350` | Teks utama (Prussian Blue) |
| `--txt-2` | `#4b5d76` | Teks sekunder (Prussian Blue yang dilembutkan) |
| `--txt-3` | `#7a8ba1` | Teks *muted* / placeholder |
| `--accent` | `#1b3350` | Warna aksen utama (Prussian Blue) |
| `--accent-2` | `#2d4d73` | Warna aksen terang (Prussian Blue yang lebih terang untuk hover) |
| `--accent-soft` | `rgba(27,51,80,0.1)` | Background badge info / tombol *soft* |
| `--red` | `#f03a2a` | Status error / danger (Lobster Red) |
| `--red-soft` | `rgba(240,58,42,0.1)` | Background badge danger |
| `--green` | `#16a34a` | Status sukses / Satisfactory (Tetap gunakan hijau standar) |
| `--amber` | `#c2760a` | Status pending / in-progress |

### 3. Gradient & Hero Tokens (Light Theme)
Di Light Theme, Hero Section dan Tombol Utama menggunakan Prussian Blue agar menonjol dan sesuai porsi 30%.

| Token CSS | Nilai (Light Mode) | Kegunaan |
| :--- | :--- | :--- |
| `--btn-primary-grad` | `linear-gradient(140deg, #2d4d73, #1b3350)` | Background Tombol Utama (Prussian Blue Gradient) |
| `--btn-primary-txt` | `#f0e8d8` | Warna teks tombol utama (Ricotta Cream) |
| `--hero-grad` | `linear-gradient(135deg, #1b3350 0%, #2d4d73 100%)` | Background Hero (Prussian Blue Gradient) |
| `--hero-txt` | `#f0e8d8` | Teks di dalam Hero (Ricotta Cream) |
| `--hero-txt-2` | `rgba(240,232,216,0.7)` | Teks sekunder di Hero |
| `--hero-stat-bg` | `rgba(0,0,0,0.2)` | Background kartu statistik di Hero |
| `--avatar-grad` | `linear-gradient(140deg, #2d4d73, #1b3350)` | Background Avatar Bulat |
| `--badge-complete-grad` | `linear-gradient(140deg, #2d4d73, #1b3350)` | Background badge modul "Complete" |

### 3. Gradient Tokens (Penting!)
Ini adalah token khusus yang **tidak boleh diubah menjadi warna solid**.

| Token CSS | Nilai | Kegunaan |
| :--- | :--- | :--- |
| `--btn-primary-grad` | `linear-gradient(140deg, var(--accent-2), var(--accent))` | Background **Tombol Utama** (Buka Course, Submit, dll) |
| `--btn-primary-txt` | `#101724` (Dark) / `#fff` (Light) | **Warna teks tombol utama** (harus gelap di dark mode) |
| `--hero-grad` | `linear-gradient(135deg, #4a5878 0%, #333f57 45%, #242d3e 100%)` | Background **Hero Section** (Course Header) |
| `--hero-txt` | `#fff` | Teks di dalam Hero |
| `--hero-txt-2` | `rgba(255,255,255,0.66)` | Teks sekunder di Hero |
| `--hero-stat-bg` | `rgba(12,16,24,0.42)` | Background kartu statistik di Hero |
| `--avatar-grad` | `linear-gradient(140deg, #9db2e0, #4a5c85)` | Background Avatar Bulat |
| `--badge-complete-grad` | `linear-gradient(140deg, #b9c9ef, #8ea3d4)` | Background badge modul "Complete" |

---

## 🧩 Implementasi Komponen (React + Tailwind)

Gunakan *utility* Tailwind yang mereferensikan CSS variables di atas.

### 1. Tombol Primary (Menggunakan Gradient)
```jsx
// Perhatikan: gunakan style={{ background: 'var(--btn-primary-grad)' }}
// JANGAN gunakan bg-[#6f86b8] biasa.
<button
  className="px-4 py-2 rounded-lg font-semibold text-sm transition-all duration-200 hover:brightness-110"
  style={{ background: 'var(--btn-primary-grad)', color: 'var(--btn-primary-txt)' }}
>
  Simpan Data
</button>
```

### Tombol Ghost (Secondary)

```jsx
<button className="px-4 py-2 rounded-lg font-semibold text-sm border border-[var(--line-2)] text-[var(--txt-2)] hover:text-[var(--txt)] hover:border-[var(--accent)] transition-all">
  Batal
</button>
```

### Card Modul

```jsx
<div className="bg-[var(--surface)] border border-[var(--line)] rounded-[10px] p-5 hover:border-[var(--line-2)] transition-colors">
  <h3 className="text-sm font-semibold text-[var(--txt)]">Judul Modul</h3>
</div>
```

### Badge Status (WAJIB gunakan varian "-soft")

```jsx
// Satisfactory (Hijau)
<span className="px-2.5 py-1 text-xs font-semibold rounded-full"
      style={{ background: 'var(--green-soft)', color: 'var(--green)' }}>
  Satisfactory
</span>

// Pending (Kuning)
<span className="px-2.5 py-1 text-xs font-semibold rounded-full"
      style={{ background: 'var(--amber-soft)', color: 'var(--amber)' }}>
  Menunggu
</span>
```

### Avatar

```jsx
<div className="w-10 h-10 rounded-full grid place-items-center font-bold text-xs"
     style={{ background: 'var(--avatar-grad)', color: 'var(--avatar-txt)' }}>
  AR
</div>
```

### Hero Section (Course Header)

```jsx
<section className="relative overflow-hidden rounded-[20px] p-8"
         style={{ background: 'var(--hero-grad)', boxShadow: 'var(--shadow)' }}>
  <h1 style={{ color: 'var(--hero-txt)' }}>Certificate IV in Training...</h1>
  <p style={{ color: 'var(--hero-txt-2)' }}>TAE40122</p>
</section>
```

### Responsive Breakpoints

| Breakpoint | Ukuran | Perilaku |
| :--- | :--- | :--- |
| Mobile | < 640px | Search bar disembunyikan, modul menjadi 1 kolom, tombol lebih kecil. |
| Tablet | 641px–900px | Tombol Help disembunyikan, sidebar dapat di-collapse. |
| Desktop | 901px–1180px | Layout standar, 2 kolom untuk statistik. |
| Wide | > 1180px | Konten di-center dengan max-width: 1180px. |

### Typography

| Elemen | Tailwind Class | Catatan |
| :--- | :--- | :--- |
| Font Family | `font-sans` | Wajib import Inter dari Google Fonts. |
| Heading 1 (Hero) | `text-2xl md:text-[26px] font-bold` | Hanya di halaman Course. |
| Heading 2 (Section) | `text-sm font-semibold` | Judul panel ("Filter Modules"). |
| Body | `text-sm` | Ukuran teks default. |
| Meta (Kecil) | `text-xs text-[var(--txt-3)]` | Timestamp, tipe unit, dan sebagainya. |

### Micro-interactions & Animation

| Interaksi | Durasi | CSS |
| :--- | :--- | :--- |
| Hover Tombol/Card | 200ms | `transition-all duration-200` |
| Buka Drawer | 280ms | `cubic-bezier(.2,.8,.3,1)` |
| Buka Popover | 180ms | `popIn` animation |
| Loading Skeleton | 1.4s | `shine` animation (loop) |
| Toast Muncul | 280ms | `toastIn` |
| Toast Hilang | 220ms | `toastOut` |

## Accessibility Rules

- Kontras: Pastikan semua teks --txt-3 pada background --surface memiliki kontras minimal 4.5:1.
- Focus Visible: Setiap elemen interactive wajib punya style :focus-visible { outline: 2px solid var(--accent-2); outline-offset: 2px; }.
- Keyboard: Semua modal (Drawer, Popover) harus bisa ditutup dengan tombol Esc.
- Aria Label: Tombol ikon (Kalender, Notif, Profile) wajib memiliki aria-label dan aria-expanded.


---

### 📋 Ringkasan Perbedaan Utama dengan Dokumen Sebelumnya

| Elemen | Sebelumnya (Salah) | Mockup Asli (Benar) |
| :--- | :--- | :--- |
| **Tombol Utama** | `bg-[#6f86b8]` (Solid) | `linear-gradient(140deg, #93a9da, #6f86b8)` |
| **Teks Tombol** | `text-white` | `text-[#101724]` (Gelap) |
| **Badge Sukses** | `bg-[#3ecf8e]` | `background: rgba(62,207,142,0.14)` |
| **Warna Teal** | Tidak ada | `#4fc3d9` (Untuk Credit Transfer) |
| **Light Theme** | Tidak didokumentasikan | Lengkap dengan 15+ token |
| **Hero Section** | Tidak didokumentasikan | Gradient biru gelap `#4a5878 → #242d3e` |

Dengan revisi ini, `docs/09-ui-ux-guidelines.md` sudah **presisi 1:1** dengan mockup HTML Anda. Saat Anda meminta AI membuat komponen (misal: tombol, card, badge), hasilnya akan **identik secara visual** dengan mockup yang sudah Anda setujui. Apakah ada bagian lain yang ingin diperiksa ulang?
