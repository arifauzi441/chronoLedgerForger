# Master PRD — ChronoLedger / LedgerForge (v2.1)

| Metadata | Detail |
| :--- | :--- |
| **Produk** | **ChronoLedger / LedgerForge** |
| **Versi Dokumen** | `v2.1` *(Sinkronisasi PRD, Arsitektur & ADR)* |
| **Status** | Approved for Phase 1 Implementation |
| **Domain** | Pure FinTech, Distributed Reliability & Applied Cryptography *(Tanpa AI/LLM)* |
| **Penyusun** | Ahmad Ari Fauzi |
| **Lisensi Target** | MIT License (kode orisinal; dependensi open-source permisif) |
| **Target Hardware Dev** | Dell Latitude 7390 (`i7-8650U`, `16 GB` RAM, Intel UHD 620, drive `E:`) |

---

## 1. Latar Belakang & Rumusan Masalah

Sistem keuangan modern gagal di produksi akibat **5 akar masalah utama**:
1. **Lost Update / Race Condition** — pola saldo tunggal mutabel (`UPDATE balances SET amount = amount - x`) memicu *double spending* saat request tiba paralel.
2. **Non-Idempotent Duplicate Callback** — *retry webhook* dari payment gateway menyebabkan pencatatan/pemotongan ganda (*balance drift*).
3. **Partial Failure (Dual-Write)** — *commit* database berhasil tetapi pengiriman pesan ke layanan hilir gagal tanpa mekanisme kompensasi.
4. **Silent Database Tampering** — perubahan angka langsung pada database menimpa histori asli tanpa jejak kriptografis.
5. **Offline Split-State** — pencatatan kas UMKM/komunitas saat tanpa internet terputus atau memicu konflik data ketika sinkron kembali.

**Visi Produk:** Menyatukan keandalan *high-concurrency core ledger* standar industri dengan pembukuan **Local-First Offline PWA** yang menghasilkan bukti audit kriptografis terbuka **`.ledgerproof`** — 100% deterministik tanpa blockchain berat dan tanpa AI/LLM.

---

## 2. Target Pengguna (*User Personas*)

| Persona | Peran RBAC | Kebutuhan Utama (*Jobs-to-be-Done*) | Pain Points |
| :--- | :--- | :--- | :--- |
| **Akuntan / Bendahara UMKM** | `ACCOUNTANT` | Mencatat jurnal *double-entry* (online/offline), mengelola CoA, merekonsiliasi mutasi bank CSV | Takut salah hitung/hapus histori; internet sering tidak stabil |
| **Pemilik Usaha / Manajer Keuangan** | `ADMIN` | Memantau arus kas, Neraca, Laba Rugi, mengelola tim & kunci tanda tangan, menguji keandalan sistem | Sulit memastikan angka laporan tidak pernah dimanipulasi |
| **Auditor Independen / Eksternal** | `AUDITOR` | Memverifikasi keaslian pembukuan dari berkas `.ledgerproof` secara luring di browser/CLI | Tidak ingin hanya percaya tangkapan layar atau akses cloud penjual |
| **Backend / SRE Engineer & Recruiter** | `ADMIN` (Lab) | Menjalankan Chaos Lab (*double-spend*, *duplicate webhook*, *tamper*), inspeksi DLQ & metrik | Jarang ada proyek portofolio FinTech yang membuktikan invarian secara live |

---

## 3. Ruang Lingkup Produk

### In-Scope (Rilis v1.0)
- Core Ledger *append-only*, CoA hierarki, multi-mata uang ISO 4217 (`BIGINT` minor-unit + **Selinger FX Clearing**), *Reversal-Only*, `Idempotency-Key`, *ordered lock*, Outbox + DLQ + Saga Reversal.
- 5 Laporan Keuangan + Dashboard Ringkasan + Buku Besar tervirtualisasi 50.000 baris (`60 FPS`).
- Kriptografi *tamper-evident*: Hash-Chain SHA-256 + RFC 8785 JCS + Merkle Tree **RFC 6962** (`0x00`/`0x01`) + Ed25519 + bundel `.ledgerproof` + Verifier WASM Web Worker + CLI.
- Rekonsiliasi mutasi bank CSV/JSON otomatis (*exact + fuzzy matching*) + *Adjustment Entry* 1-klik.
- *Interactive Chaos & Concurrency Lab* terisolasi (`tenant_chaos_lab`, *env gate*, SSE *live stream*, demo *tamper 1-byte*).
- *Local-First Offline PWA* (Next.js 15 Static Export + Serwist + SQLite3 WASM `opfs-sahpool` + Hybrid CRDT G-Set/LWW/HLC + Zero-Knowledge AES-256-GCM Relay).
- Auth Argon2id + JWT EdDSA + Refresh Rotation, multi-tenant RLS, RBAC 3 peran, rotasi kunci Ed25519, & halaman `/settings` (Outbox/DLQ & Ops).

### Out-of-Scope (Sengaja Ditunda — Non-MVP)
- Integrasi uang riil / koneksi *core banking*, API BI-FAST/SNAP/Midtrans produksi (digantikan simulator CSV/JSON sintetis).
- Fitur e-Faktur DJP, perhitungan PPh progresif otomatis, atau modul penggajian (*payroll*) kompleks.
- AI/LLM *copilot*, OCR struk, atau prediksi arus kas ML.
- Blockchain publik / konsensus terdistribusi PoW/PoS.
- Aplikasi native Android/iOS (digantikan instalasi **PWA di browser HP fisik**).

---

## 4. Katalog Lengkap Fitur (F01–F24) & Prioritas MoSCoW

| ID | Modul | Fitur | Prioritas | PRD Rinci |
| :---: | :--- | :--- | :---: | :--- |
| **F01** | Core Ledger | Hierarki Bagan Akun (CoA) multi-level & flag `allow_negative`, `is_frozen` | **Must** | [`01`](01-core-ledger-and-coa.md) |
| **F02** | Core Ledger | Posting *double-entry* `BIGINT` minor-unit & **Selinger FX Clearing** (`3900-FX-<CCY>`) | **Must** | [`01`](01-core-ledger-and-coa.md) |
| **F03** | Core Ledger | Kebijakan imutabel **Reversal-Only** (`reverses_entry_id`) & trigger DB anti-mutasi | **Must** | [`01`](01-core-ledger-and-coa.md) |
| **F04** | Core Ledger | `Idempotency-Key` (Valkey 8 + PG16 `request_hash`), ordered lock, Outbox/DLQ & Saga | **Must** | [`01`](01-core-ledger-and-coa.md) |
| **F05** | Core Ledger | Impor batch jurnal dari CSV dengan validasi atomik per entri | Should | [`01`](01-core-ledger-and-coa.md) |
| **F06** | Reporting | Dashboard Ringkasan Saldo, grafik arus kas, status checkpoint & outbox | **Must** | [`02`](02-financial-reporting.md) |
| **F07** | Reporting | Neraca, Laba Rugi, Arus Kas, & Trial Balance ($\sum A = \sum L + \sum E$) | **Must** | [`02`](02-financial-reporting.md) |
| **F08** | Reporting | Buku Besar tervirtualisasi **50.000+ baris @ 60 FPS** + ekspor CSV/JSON/PDF | **Must** | [`02`](02-financial-reporting.md) |
| **F09** | Crypto Audit | Hash-Chain SHA-256 + RFC 8785 JCS + Merkle **RFC 6962** (`0x00`/`0x01`) + Ed25519 | **Must** | [`03`](03-crypto-audit-verifier.md) |
| **F10** | Crypto Audit | Ekspor & unggah bundel terbuka **`.ledgerproof` v1** + rotasi kunci `key_id` | **Must** | [`03`](03-crypto-audit-verifier.md) |
| **F11** | Crypto Audit | Verifier luring Rust WASM Web Worker + *Git-style diff* 1-byte + Merkle path $O(\log n)$ | **Must** | [`03`](03-crypto-audit-verifier.md) |
| **F12** | Crypto Audit | Ekspor sertifikat/laporan insiden audit PDF & binary CLI `ledgerproof-verify` | Should | [`03`](03-crypto-audit-verifier.md) |
| **F13** | Reconciliation | Unggah & streaming parser mutasi bank CSV/JSON sintetis | **Must** | [`04`](04-bank-reconciliation.md) |
| **F14** | Reconciliation | Mesin pencocokan otomatis *Exact + Fuzzy Matching* + deteksi selisih *fee* gateway | **Must** | [`04`](04-bank-reconciliation.md) |
| **F15** | Reconciliation | *Split-Pane Workbench* & pembuatan *Adjustment Entry* *append-only* 1-klik | **Must** | [`04`](04-bank-reconciliation.md) |
| **F16** | Chaos Lab | Konfigurator simulasi (10–500 worker, duplicate %, timeout %) di `tenant_chaos_lab` | **Must** | [`05`](05-chaos-concurrency-lab.md) |
| **F17** | Chaos Lab | *SSE Live Tail Log*, grafik throughput/p99 real-time & Zero-Drift Gauge | **Must** | [`05`](05-chaos-concurrency-lab.md) |
| **F18** | Chaos Lab | Simulasi *Tamper 1-Byte DB* (terisolasi) & ekspor laporan uji JSON | Should | [`05`](05-chaos-concurrency-lab.md) |
| **F19** | Offline PWA | Installable PWA (Next.js 15 Static Export + Serwist) & `opfs-sahpool` (`< 5 ms`) | **Must** | [`06`](06-local-first-pwa-sync.md) |
| **F20** | Offline PWA | Mode ganda via **`LedgerDataSource`** (`wasm-only` vs `hybrid-server`) | **Must** | [`06`](06-local-first-pwa-sync.md) |
| **F21** | Offline PWA | **Hybrid CRDT (G-Set + LWW-Map) + HLC** + per-device chain + E2E AES-256-GCM relay | **Must** | [`06`](06-local-first-pwa-sync.md) |
| **F22** | Auth & Ops | Autentikasi Argon2id + JWT EdDSA + Refresh Rotation + isolasi RLS multi-tenant | **Must** | [`07`](07-auth-rbac-and-ops.md) |
| **F23** | Auth & Ops | Halaman `/settings`: manajemen user/RBAC (`ADMIN`/`ACCOUNTANT`/`AUDITOR`) & rotasi kunci | **Must** | [`07`](07-auth-rbac-and-ops.md) |
| **F24** | Auth & Ops | UI inspeksi & *replay* Outbox/DLQ, status sinkronisasi, & panel `/healthz` + metrik | Should | [`07`](07-auth-rbac-and-ops.md) |

---

## 5. Kebutuhan Non-Fungsional (NFR) & Target KPI

| Kategori | Target Terukur (KPI) |
| :--- | :--- |
| **Integritas & Konkurensi** | **`0` balance drift**, **`0` SQL deadlock (`40P01`)** pada 500 request paralel & 40% duplicate webhook burst |
| **Throughput & Latensi Server** | **`≥ 300 tx/s`**, p99 **`< 100 ms`** pada uji `k6` 250 VU (profil `full-obs`) |
| **Kriptografi & Audit** | **`100%`** deteksi manipulasi 1-byte; verifikasi 10.000 entri **`< 200 ms`** di i7-8650U via Rust WASM |
| **Offline PWA & Sync** | **`100%`** operasi inti jalan luring; latensi lokal **`< 5 ms`**; merge Hybrid CRDT konvergen tanpa kehilangan entri |
| **Rekonsiliasi** | Akurasi *auto-match* **`≥ 99%`** pada 10.000 baris CSV sintetis berderau |
| **Core Web Vitals & UI** | LCP **`< 1,8 s`**, INP **`< 100 ms`**, CLS **`< 0,05`**, initial JS **`< 220 KB`** gzip, virtualisasi 50.000 baris **`60 FPS`** |
| **Aksesibilitas & Design** | **WCAG 2.1 Level AA** (`≥ 95`), kontras ≥ 4,5:1, shortcut keyboard (`N`/`R`/`F`), tema *Neutral Paper & Ink* (Anti-AI-Slop) |
| **Efisiensi Hardware Dev** | Profil `wasm-only` **`≤ 0,4 GB`**, `dev-light` **`≤ 1,2 GB`**, `full-obs` **`≤ 2,3 GB`** RAM di Dell Latitude 7390 |
| **Keamanan & Legal** | OWASP ASVS 4.0 dasar, **`0`** secret bocor, **`0`** CVE CRITICAL/HIGH, 100% lisensi permisif |

---

## 6. Pemetaan 7 Layar Antarmuka (UI Routes)

| Route | Nama Layar | Referensi Desain |
| :--- | :--- | :--- |
| `/` | Ringkasan Buku Besar (Dashboard) | [`design/prototypes/01-dashboard.html`](../../design/prototypes/01-dashboard.html) |
| `/journal` | Jurnal Double-Entry & Bagan Akun (CoA) | [`design/prototypes/02-journal-composer.html`](../../design/prototypes/02-journal-composer.html) |
| `/audit` | Verifikasi Kriptografis (`.ledgerproof`) | [`design/prototypes/03-audit-verifier.html`](../../design/prototypes/03-audit-verifier.html) |
| `/reconciliation` | Rekonsiliasi Mutasi Bank (Split-Pane) | [`design/prototypes/04-reconciliation.html`](../../design/prototypes/04-reconciliation.html) |
| `/chaos-lab` | Chaos & Concurrency Lab (SSE) | [`design/prototypes/05-chaos-lab.html`](../../design/prototypes/05-chaos-lab.html) |
| `/reports` | Neraca, Laba Rugi, Arus Kas & Buku Besar (50k) | Spesifikasi di [`02-financial-reporting.md`](02-financial-reporting.md) |
| `/settings` | Multi-Tenant Auth, RBAC, Kunci, DLQ & Ops | Spesifikasi di [`07-auth-rbac-and-ops.md`](07-auth-rbac-and-ops.md) |

---

## 7. Risiko Utama & Mitigasi

| Risiko | Dampak | Mitigasi |
| :--- | :--- | :--- |
| Drift implementasi kripto antara Go & Rust WASM | Verifikasi `.ledgerproof` gagal | *Shared Golden Crypto Vectors* (`specs/crypto-vectors/`) diuji otomatis di CI |
| Header COOP/COEP memblokir OPFS di hosting statis | Mode offline gagal | Gunakan `opfs-sahpool` VFS (`ADR-005`) + fallback IndexedDB |
| Konflik merge entri jurnal offline | Hilangnya transaksi | Gunakan **G-Set CRDT** untuk jurnal (bukan LWW-Map) + per-device hash chain (`ADR-004`) |
| Disk `C:` / RAM 16 GB penuh saat dev | Build macet | Cache Go/Rust/pnpm & volume Docker diarahkan ke `E:`; `.wslconfig` `memory=4GB` |
| Penyalahgunaan endpoint Chaos Lab di produksi | Gangguan data tenant | *Env gate* `ENABLE_CHAOS_LAB` + isolasi keras ke tenant `tenant_chaos_lab` |
