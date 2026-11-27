# repository-prodi-si

---

## Team GGS/4KA01

| No  | Nama                            | NPM      | Role                     |
| --- | ------------------------------- | ---------| ------------------------ |
| 1   | Ariel Davis Suntoro             | 10123176 | Project Manager          |
| 2   | Abiyyu Rasyiq Muhadzzib         | 10123021 | Programmer               |
| 3   | Liana Liman                     | 10123609 | System Designer          |
| 4   | Aninda Puspita Wandari          | 10123159 | System Analyst           |
| 5   | Laurensita Augustine            | 10123606 | Tester                   |
| 6   | Alysia Shafa Naura              | 10123130 | Technical Writer         |
| 7   | Muhammad Rakan Abiyyu Nasrulloh | 10123880 | Programmer               |


---

## Technical Components

Monorepo dengan arsitektur **Feature-Driven** yang memisahkan `backend/` (Express + TypeScript + PostgreSQL) dan `frontend/` (Next.js App Router + TypeScript + Tailwind CSS).

### Frontend
```text
public/
└── images/
    ├── logo-gunadarma.png              # Logo resmi Universitas Gunadarma
    └── hero-editorial-riso.jpg         # Ilustrasi editorial frameless Hero Beranda

src/
├── proxy.ts                            # Next.js 16 Request Proxy (penjaga awal rute /admin/*)
├── app/                                # Next.js 16 App Router
│   ├── (public)/                       # Route publik (Beranda, PI, Skripsi, Detail Karya, E-Katalog)
│   ├── admin/                          # Route Panel Admin (layout guard, Dashboard, Karya, Label, Poster)
│   ├── api/
│   │   ├── admin/[...path]/route.ts    # Catch-all BFF proxy terautentikasi (JSON & .xlsx stream)
│   │   └── session/                    # BFF sesi admin (login, logout, me, change-password)
│   ├── login/                          # Halaman Login Admin 1:1 Figma
│   ├── globals.css                     # Design System Tokens Figma (Tailwind v4 @theme) & keyframes
│   └── layout.tsx                      # Root layout (Space Grotesk + Inter)
├── features/                           # Modul berbasis fitur (views, components, services)
│   ├── landing/                        # HeroVisualArtwork, GlassFolder, Top 5 Topik, Quick Search
│   ├── catalog/                        # Katalog PI & Skripsi, OverviewAccordion, StackedKpiCard, Detail Karya
│   ├── dashboard/                      # TemaExplorer & statistik publik
│   ├── title-check/                    # Pemeriksaan Kemiripan Judul
│   ├── e-catalog/                      # Grid poster E-Katalog & Modal Lightbox
│   ├── auth/                           # LoginView, LoginForm, auth service (via /api/session/*)
│   ├── admin-karya/                    # AdminDashboardView, AdminKaryaView, KaryaFormModal, KaryaDeleteModal
│   ├── admin-label/                    # AdminLabelView, LabelModals (Tambah, Sukses, Edit, Hapus)
│   └── admin-poster/                   # AdminPosterView, PosterViewModal, PosterFormModal (Hybrid), PosterDeleteModal
└── shared/                             # Kode bersama lintas fitur
    ├── components/
    │   ├── chart/                      # BarChart & TrendChart (Recharts)
    │   ├── layout/                     # Navbar (+ mobile right drawer), Footer, AdminSidebar, AdminTopbar
    │   └── ui/                         # Button, Badge, Skeleton, EmptyState, Pagination, Modal
    ├── config/                         # Konfigurasi link navigasi publik & admin
    ├── lib/                            # api-client, admin-api, admin-session, session-config, cn
    └── types/                          # Kontrak TypeScript (Pagination, Karya, Dashboard, Poster, Auth)
```
---

### Backend
```text
backend/
├── scripts/
│   └── convert-poster-pdf.py             # Utilitas ekstraksi & kompresi batch PDF poster ke WebP
├── src/
│   ├── config/
│   │   ├── db.ts                         # PostgreSQL pool (max 5, SSL cloud otomatis) + createDirectPool()
│   │   └── env.ts                        # Loader environment variables + guard JWT_SECRET production
│   ├── db/
│   │   ├── migrations/
│   │   │   ├── 001_schema.sql            # Skema DDL produksi (11 tabel, trigger, indeks GIN/B-Tree, RLS)
│   │   │   └── 002_hybrid_poster_skripsi.sql # Dukungan Hybrid LINKED vs STANDALONE terisolasi di poster_skripsi
│   │   ├── migrate.ts                    # Runner migrasi skema database (*.sql berurutan) via DIRECT_URL
│   │   ├── seed-master.ts                # Seeder idempotent master data SOP & admin placeholder
│   │   ├── seed-admin.ts                 # CLI upsert akun admin aktif dengan hash bcrypt
│   │   ├── seed-demo-posters.ts          # Seeder 16 poster demo E-Katalog
│   │   ├── migrate-posters-to-supabase.ts # Migrasi poster lokal ke Supabase Storage bucket
│   │   └── import-dataset.ts             # ETL batch idempotent untuk dataset Excel PI & Skripsi
│   ├── features/
│   │   ├── admin-dashboard/              # Statistik Dashboard Admin 3 seri & ekspor laporan .xlsx
│   │   ├── admin-karya/                  # CRUD & bulk-delete karya PI/Skripsi (transaksional)
│   │   ├── admin-label/                  # CRUD 5 kategori master label klasifikasi
│   │   ├── admin-poster/                 # CRUD & unggah poster skripsi (optimasi sharp -> WebP)
│   │   ├── auth/                         # Login, logout, /me, dan ubah kata sandi admin
│   │   ├── catalog/                      # Pencarian, filter 6 dimensi (cached), pagination, detail karya
│   │   ├── dashboard/                    # Statistik publik (cached), detail tema, peluang topik
│   │   ├── e-catalog/                    # Daftar ber-pagination & detail e-katalog poster skripsi
│   │   └── title-check/                  # Mesin lokal Hybrid TF-IDF + Trigram cek kemiripan judul
│   ├── middlewares/
│   │   ├── auth.middleware.ts            # Verifikasi JWT dari Authorization Bearer atau HttpOnly cookie
│   │   ├── error.middleware.ts           # Global error handler (Zod, AppError, PostgreSQL) & 404 handler
│   │   ├── rate-limit.middleware.ts      # Rate limiter API publik, cek judul, dan login admin
│   │   └── upload.middleware.ts          # Multer upload + kompresi otomatis poster ke WebP
│   ├── utils/
│   │   ├── app-error.ts                  # Class error HTTP terstandar
│   │   ├── image-optimizer.ts            # Kompresi & resize gambar poster menggunakan sharp
│   │   ├── memory-cache.ts               # TtlCache dengan singleflight deduplication
│   │   ├── poster-storage.ts             # Helper simpan & hapus file poster (Supabase Storage + fallback lokal)
│   │   └── query-validation.ts           # Helper validator Zod & normalisasi pencarian SQL
│   └── server.ts                         # Entry point Express, security middleware, routes, graceful shutdown
├── uploads/
│   └── posters/                          # Direktori penyimpanan file poster lokal (.webp)
├── .env.example                          # Template environment variables
├── package.json                          # Metadata proyek, scripts, dan dependencies
└── tsconfig.json                         # Konfigurasi compiler TypeScript
```
---

### Testing

---
