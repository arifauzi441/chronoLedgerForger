# Indeks Dokumentasi — ChronoLedger / LedgerForge (v2.1)

Folder `docs/` adalah **Single Source of Truth** teknis dan produk untuk pengembangan ChronoLedger / LedgerForge. Gunakan peta ini untuk menavigasi dokumen sesuai kebutuhan.

## 1. Status & Gambaran Umum

| Dokumen | Isi Utama |
| :--- | :--- |
| [`STATE.md`](STATE.md) | Ringkasan status 1 halaman: fase saat ini, progres, toolchain lokal, dan langkah berikutnya |
| [`TECH_STACK.md`](TECH_STACK.md) | Daftar lengkap *tech stack* final v2.1, peran tiap komponen, serta kepatuhan lisensi open-source |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Arsitektur Global Hybrid, internal Go Modular Monolith, Frontend FSD, & `LedgerDataSource` |
| [`ROADMAP.md`](ROADMAP.md) | Roadmap implementasi 12 minggu (Fase 0–6) lengkap dengan *deliverables* & *definition of done* |

## 2. Spesifikasi Teknis & Kontrak

| Dokumen | Isi Utama |
| :--- | :--- |
| [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) | ERD 16 entitas, kamus data PG16, Trigger imutabilitas, Deferrable Check, RLS, & cermin SQLite WASM |
| [`API_CONTRACT.md`](API_CONTRACT.md) | Kontrak REST API OpenAPI 3.1, format error RFC 9457, `Idempotency-Key`, RBAC, & SSE stream |
| [`CRYPTO_SPEC.md`](CRYPTO_SPEC.md) | `.ledgerproof` v1, RFC 8785 JCS, Hash-Chain, Merkle RFC 6962, Ed25519, Hybrid CRDT + HLC, Golden Vectors |
| [`TESTING_AND_CHAOS.md`](TESTING_AND_CHAOS.md) | 12 skenario uji fungsional/konkurensi/chaos, uji beban k6, Playwright E2E, & Lighthouse CI budget |
| [`DEVOPS_AND_HARDWARE.md`](DEVOPS_AND_HARDWARE.md) | Optimasi laptop Dell Latitude 7390 (drive `E:`), 3 profil Docker Compose, & 4 GitHub Actions workflow |

## 3. Product Requirements Documents (`prd/`)

| Dokumen | Lingkup Modul | Prototipe UI |
| :--- | :--- | :--- |
| [`prd/00-PRD-MASTER.md`](prd/00-PRD-MASTER.md) | Visi, masalah, persona, katalog **F01–F24** (MoSCoW), NFR, KPI, risiko & mitigasi | Seluruh 7 layar |
| [`prd/01-core-ledger-and-coa.md`](prd/01-core-ledger-and-coa.md) | Modul 1: CoA, *Double-Entry*, Selinger FX Clearing, Reversal-Only, Idempotency | [`02-journal-composer.html`](../design/prototypes/02-journal-composer.html) |
| [`prd/02-financial-reporting.md`](prd/02-financial-reporting.md) | Modul 2: Dashboard & Laporan Keuangan `/reports` (virtualisasi 50.000 baris) | [`01-dashboard.html`](../design/prototypes/01-dashboard.html) |
| [`prd/03-crypto-audit-verifier.md`](prd/03-crypto-audit-verifier.md) | Modul 3: `.ledgerproof`, Merkle RFC 6962, Ed25519, Verifier WASM & Diff 1-byte | [`03-audit-verifier.html`](../design/prototypes/03-audit-verifier.html) |
| [`prd/04-bank-reconciliation.md`](prd/04-bank-reconciliation.md) | Modul 4: Impor CSV/JSON, Exact+Fuzzy Matching, Split-Pane & *Adjustment Entry* | [`04-reconciliation.html`](../design/prototypes/04-reconciliation.html) |
| [`prd/05-chaos-concurrency-lab.md`](prd/05-chaos-concurrency-lab.md) | Modul 5: Sandbox `tenant_chaos_lab`, Worker 10–500, SSE Live Log, Tamper Demo | [`05-chaos-lab.html`](../design/prototypes/05-chaos-lab.html) |
| [`prd/06-local-first-pwa-sync.md`](prd/06-local-first-pwa-sync.md) | Modul 6: Offline PWA Serwist, SQLite `opfs-sahpool`, Hybrid CRDT, AES-256-GCM Relay | Seluruh layar (status sync) |
| [`prd/07-auth-rbac-and-ops.md`](prd/07-auth-rbac-and-ops.md) | Modul 7: Auth Argon2id/JWT EdDSA, RBAC, `/settings`, Key Rotation, DLQ Replay, Ops | `/settings` (spesifikasi di PRD) |

## 4. Architecture Decision Records (`adr/`)

| ADR | Keputusan |
| :--- | :--- |
| [`ADR-001`](adr/ADR-001-modular-monolith-go-sqlc.md) | Go 1.24 Modular Monolith + `sqlc` + `goose` + `oapi-codegen` |
| [`ADR-002`](adr/ADR-002-valkey-over-redis-and-pg-outbox.md) | Valkey 8 (BSD-3-Clause) menggantikan Redis 7.2 + PostgreSQL Outbox sebagai *source of truth* |
| [`ADR-003`](adr/ADR-003-selinger-fx-clearing-double-entry.md) | Akuntansi Multi-Mata Uang Deterministik dengan Selinger FX Clearing (`3900-FX-<CCY>`) |
| [`ADR-004`](adr/ADR-004-hybrid-crdt-gset-lww-hlc-and-merkle.md) | Hybrid CRDT (G-Set + LWW-Map) + HLC + Per-Device Hash-Chain + Post-Sync Merkle |
| [`ADR-005`](adr/ADR-005-opfs-sahpool-and-static-pwa-serwist.md) | SQLite3 WASM `opfs-sahpool` VFS + Next.js 15 Static Export + Serwist + `LedgerDataSource` |
| [`ADR-006`](adr/ADR-006-rfc6962-merkle-domain-separation.md) | RFC 6962 Merkle Domain Separation (`0x00`/`0x01`) + Shared Golden Crypto Test Vectors |

## 5. Aset Terkait di Luar `docs/`

- **Prototipe UI High-Fidelity:** [`../design/prototypes/`](../design/prototypes/01-dashboard.html) (5 HTML + `tokens.css`)
- **Screenshot UI:** [`../design/screenshots/`](../design/screenshots/ui_01_dashboard.png) (`ui_01` s.d. `ui_05`)
- **Diagram Arsitektur:** [`../design/diagrams/`](../design/diagrams/fig3_1_global_architecture.png) (`fig3_1` s.d. `fig3_8`)
- **Proposal & Catatan Revisi:** [`../proposal/PROPOSAL_v2.1.md`](../proposal/PROPOSAL_v2.1.md) | [`../proposal/REVISION_NOTES_v2.1.md`](../proposal/REVISION_NOTES_v2.1.md) *(arsip `.docx` v2 disimpan lokal & di-ignore via `.gitignore` demi privasi)*
