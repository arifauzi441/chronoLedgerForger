# Catatan Revisi Proposal Proyek: v2 (DOCX) → v2.1 (Markdown & PRD)

- **Tanggal:** 2026-12-27
- **Dokumen Sumber (v2 — arsip lokal `.docx`, di-ignore via `.gitignore` demi privasi):** tidak ikut dipublikasikan ke repositori GitHub.
- **Dokumen Diperbarui (v2.1):** [`PROPOSAL_v2.1.md`](PROPOSAL_v2.1.md) & seluruh spesifikasi di [`../docs/`](../docs/README.md)

---

## Ringkasan 7 Peningkatan Arsitektural (v2 → v2.1)

| # | Area | Proposal v2 (`.docx`) | Proposal v2.1 (`.md` + PRD + ADR) | ADR |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **In-Memory Store** | Redis 7.2 | **Valkey 8 (BSD-3-Clause)** — 100% kompatibel RESP3 (`go-redis/v9`), bebas risiko lisensi RSALv2/SSPL, hemat RAM; PG16 tetap *source of truth* | [`ADR-002`](../docs/adr/ADR-002-valkey-over-redis-and-pg-outbox.md) |
| 2 | **Backend Go Tooling** | Go 1.23 (`chi`, `pgx/v5`, `slog`) | **Go 1.24** + **`sqlc`** (type-safe SQL tanpa ORM berat) + **`goose`** (migrasi UP/DOWN) + **`oapi-codegen`** (*contract-first*) | [`ADR-001`](../docs/adr/ADR-001-modular-monolith-go-sqlc.md) |
| 3 | **Akuntansi Multi-Mata Uang** | Multi-currency + kurs rasional | **Selinger FX Clearing Accounts (`3900-FX-<CCY>`)** menjamin $\sum D(e,c) = \sum C(e,c)$ mutlak untuk **setiap** mata uang ISO 4217 | [`ADR-003`](../docs/adr/ADR-003-selinger-fx-clearing-double-entry.md) |
| 4 | **Model Sinkronisasi Offline** | Delta LWW-Map CRDT untuk semua data | **Hybrid CRDT**: **G-Set** (*grow-only union*) + rantai hash lokal per perangkat untuk jurnal *append-only*, **LWW-Map + HLC** khusus metadata mutabel | [`ADR-004`](../docs/adr/ADR-004-hybrid-crdt-gset-lww-hlc-and-merkle.md) |
| 5 | **Keamanan Merkle & Konsistensi Lintas Bahasa** | Merkle Tree biner umum | **RFC 6962 Domain Separation** (`0x00` daun, `0x01` internal, promosi node ganjil) + **Shared Golden Crypto Vectors** (`specs/crypto-vectors/`) diuji Go & Rust | [`ADR-006`](../docs/adr/ADR-006-rfc6962-merkle-domain-separation.md) |
| 6 | **Offline PWA & Adapter Dual-Mode** | SQLite WASM/OPFS standar (rawan COOP/COEP) | **`opfs-sahpool` VFS** (tanpa `SharedArrayBuffer`/COOP/COEP) + **Next.js 15 `output: 'export'`** + **Serwist** + **`LedgerDataSource`** dual-mode | [`ADR-005`](../docs/adr/ADR-005-opfs-sahpool-and-static-pwa-serwist.md) |
| 7 | **Cakupan Layar & Dokumen** | 5 prototipe layar utama | Lengkap **7 modul & 7 layar UI** (menambah spesifikasi rinci `/reports` dan `/settings`), **16 tabel DB**, **F01–F24**, & paket PRD modular | [`00-PRD-MASTER`](../docs/prd/00-PRD-MASTER.md) |

---

## Perubahan Penataan Direktori di `chronoLedgerForger/`
- `frontend-design/` → `design/prototypes/`
- `ui-screenshots/` → `design/screenshots/`
- Diagram `fig3_*.png` disalin ke `design/diagrams/`
- `.docx` dipindahkan ke `proposal/`
- Ditambahkan scaffold siap bangun: `apps/`, `crates/`, `specs/`, `db/migrations/`, `deploy/`, `tests/chaos/`, serta `docs/` (`prd/` & `adr/`).
- Pembersihan privasi publik: seluruh identitas pribadi selain nama penyusun serta metadata pihak lain dihapus dari dokumen terpublikasi, dan `proposal/*.docx` di-ignore melalui `.gitignore`.
