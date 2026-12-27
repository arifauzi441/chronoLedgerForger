# AI Agent Rules — ChronoLedger / LedgerForge

> File ini wajib dibaca AI Coding Agent di setiap awal sesi sebelum menulis kode, migrasi SQL, atau mengubah dokumentasi di dalam `chronoLedgerForger/`.

## 1. Urutan Baca Wajib (Routing Awal Sesi)

1. `docs/STATE.md` — status fase terakhir, blocker, dan toolchain lokal.
2. `docs/ARCHITECTURE.md` — batas modul backend, frontend FSD, dan pola dual-mode `LedgerDataSource`.
3. `docs/prd/00-PRD-MASTER.md` + PRD modul terkait (`docs/prd/01-*.md` s.d. `07-*.md`).
4. Dokumen kontrak sesuai lingkup tugas:
   - Perubahan database/SQL → `docs/DATABASE_SCHEMA.md`
   - Perubahan endpoint/OpenAPI → `docs/API_CONTRACT.md`
   - Perubahan hash/Merkle/Ed25519/CRDT → `docs/CRYPTO_SPEC.md`
   - Perubahan UI/komponen → `design/prototypes/tokens.css` & `design/prototypes/*.html`
   - Perubahan Docker/CI/CD → `docs/DEVOPS_AND_HARDWARE.md`

## 2. Invarian Domain & Keamanan Wajib (Tidak Boleh Dilanggar)

1. **Tanpa AI/LLM di Runtime:** Aplikasi ini 100% deterministik (*FinTech Core Ledger, Applied Cryptography, Distributed Reliability*).
2. **Integer Minor-Unit (`BIGINT`):** Dilarang keras memakai `float32`, `float64`, `number` desimal JS, atau `FLOAT/DOUBLE` SQL untuk menyimpan atau menghitung nominal uang. Gunakan `int64` / `BIGINT` (atau `bigint`/string desimal aman di TypeScript) sesuai ISO 4217.
3. **Append-Only & Reversal-Only:** Dilarang membuat operasi `UPDATE` atau `DELETE` pada tabel `journal_entries` dan `journal_postings` (baik di kode aplikasi maupun API). Koreksi wajib menerbitkan *reversing journal entry* baru dengan referensi `reverses_entry_id`.
4. **Keseimbangan Multi-Mata Uang (Selinger FX Clearing):** Untuk setiap jurnal $e$ dan setiap mata uang $c \in \text{ISO4217}$, $\sum \text{Debit}(e,c) = \sum \text{Credit}(e,c)$. Transaksi lintas mata uang wajib melewati akun kliring `3900-FX-<CCY>` dengan kurs rasional `(fx_rate_num, fx_rate_den)`.
5. **Anti-Deadlock & Race Condition:** Setiap transaksi yang mengunci saldo akun wajib mengurutkan penguncian secara kanonis **`ORDER BY account_id ASC`** sebelum `SELECT ... FOR UPDATE`.
6. **Idempotency & Outbox:** Setiap `POST` mutasi jurnal wajib memvalidasi header `Idempotency-Key` dengan `request_hash` SHA-256 (`200` replay jika identik, `409` conflict jika payload beda). Event hilir wajib ditulis ke `outbox_events` dalam transaksi DB yang sama (*PostgreSQL = source of truth*).
7. **Kriptografi Kanonis:**
   - Gunakan **RFC 8785 JCS** untuk serialisasi JSON kanonis.
   - Gunakan **RFC 6962 domain separation** (`0x00 || leaf_hash` untuk daun, `0x01 || left || right` untuk node internal).
   - Setiap perubahan algoritma hash/Merkle/Ed25519 **wajib** lulus *Golden Crypto Test Vectors* (`specs/crypto-vectors/`) di Go dan Rust WASM secara identik byte-per-byte.
8. **Hybrid CRDT Offline:** Jangan gunakan LWW-Map untuk entri jurnal. Entri/posting memakai **G-Set CRDT** + rantai hash lokal per perangkat; hanya metadata mutabel (CoA label, *freeze*, catatan rekonsiliasi) yang memakai **LWW-Map + HLC**.
9. **Isolasi Multi-Tenant & Chaos Lab:** Selalu terapkan `SET LOCAL app.tenant_id` untuk PG RLS. Endpoint `/api/v1/chaos/*` wajib dikunci *env gate* (`ENABLE_CHAOS_LAB=true`) dan hanya beroperasi pada tenant terisolasi `tenant_chaos_lab`.

## 3. Standar UI/UX (Neutral Paper & Ink — Anti-AI-Slop)

- Ikuti token di `design/prototypes/tokens.css`: Canvas `#f7f7f5`, Sidebar `#fbfbfa`, Surface `#ffffff`, Border `#e4e4e0`, CTA & Ink `#18181b`, Semantik tenang (`#166534` / `#854d0e` / `#991b1b`).
- Wajib gunakan `font-variant-numeric: tabular-nums` pada seluruh angka nominal, kode, dan hash.
- **Dilarang:** biru elektrik, gradasi ungu/neon, *glassmorphism*, font KPI raksasa, maupun emoji di dalam UI (gunakan ikon SVG 1,5 px / Lucide ISC).

## 4. Batasan Hardware & Legal

- Optimalkan untuk **Dell Latitude 7390** (i7-8650U 4C/8T, RAM 16 GB, Intel UHD 620, tanpa GPU). Simpan repositori, volume Docker, `GOPATH`, `GOCACHE`, `CARGO_TARGET_DIR`, dan pnpm store di drive **`E:`**.
- Gunakan **Valkey 8 (BSD-3)** — bukan Redis versi lisensi RSALv2/SSPL.
- Jangan meng-commit `.env`, kunci privat Ed25519 asli, dataset pihak ketiga, atau file cache biner lokal.
- Setiap perubahan keputusan arsitektur besar wajib dibuatkan ADR baru di `docs/adr/` dan dicatat di `docs/STATE.md`.
