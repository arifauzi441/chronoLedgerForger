# Status Proyek — ChronoLedger / LedgerForge

**Terakhir Diperbarui:** 2026-12-27
**Versi Spesifikasi:** `v2.1` (disinkronkan dengan proposal Markdown & 6 ADR)
**Fase Aktif:** **Fase 0 Selesai** → Siap memulai **Fase 1 (Fondasi Monorepo, SQL & CI Dasar)**

---

## Ringkasan Komponen

| Komponen | Lokasi | Status | Catatan |
| :--- | :--- | :--- | :--- |
| Penataan Repositori | `./` | ✅ Selesai | Struktur *industry-standard*, `.gitignore`, `LICENSE` (MIT), `AGENTS.md`, `README.md` |
| Paket PRD Modular | `docs/prd/` | ✅ Selesai | Master PRD (`F01–F24`) + 7 PRD per modul lengkap dengan *acceptance criteria* & *edge cases* |
| Arsitektur & Kontrak | `docs/*.md` | ✅ Selesai | Tech stack, arsitektur, skema DB (16 tabel), API OpenAPI/RFC 9457, Crypto Spec v1, Testing, DevOps, Roadmap |
| Keputusan Teknis | `docs/adr/` | ✅ Selesai | 6 ADR (`ADR-001` s.d. `ADR-006`) mendokumentasikan peningkatan v2 → v2.1 |
| Aset Desain & Diagram | `design/` | ✅ Terorganisasi | 5 prototipe HTML + `tokens.css`, 5 screenshot UI, 9 diagram `fig3_*.png` |
| Backend Core Engine | `apps/ledger-api/` | ⏳ Scaffold | Siap dimulai pada Fase 1–2 (Go 1.24 + `sqlc` + `goose` + `oapi-codegen`) |
| Rust WASM Engine | `crates/ledger-wasm/` | ⏳ Scaffold | Siap dimulai pada Fase 3 (SHA-256, RFC 8785 JCS, RFC 6962 Merkle, Ed25519, Hybrid CRDT) |
| Frontend Local-First PWA | `apps/web-pwa/` | ⏳ Scaffold | Siap dimulai pada Fase 4–5 (Next.js 15 Static Export + Serwist + `opfs-sahpool`) |
| Specs & Golden Vectors | `specs/` | ⏳ Scaffold | `specs/openapi/` & `specs/crypto-vectors/` |
| Migrasi Database | `db/migrations/` | ⏳ Scaffold | SQL migrasi `goose` PG16 (UP/DOWN + Trigger + RLS) |
| Infra & Chaos Tests | `deploy/`, `tests/chaos/` | ⏳ Scaffold | Docker 3 profil, observabilitas, skrip `k6`, & generator CSV sintetis |

---

## Status Toolchain Lokal (Dell Latitude 7390 — Terverifikasi 2026-12-27)

| Tool | Status Lokal | Kebutuhan & Tindak Lanjut |
| :--- | :--- | :--- |
| **Node.js** | ✅ `v22.17.1` | Siap digunakan untuk `apps/web-pwa/` |
| **pnpm** | ✅ `10.13.1` | Siap digunakan (atur store ke drive `E:` agar `C:` lega) |
| **Go (`go`)** | ⚠️ Belum terpasang / belum di `PATH` | Pasang **Go 1.24**; arahkan `GOPATH` & `GOCACHE` ke `E:\dev-cache\go` |
| **Rust (`rustc` / `cargo`)** | ⚠️ Belum terpasang / belum di `PATH` | Pasang Rust stable + target `wasm32-unknown-unknown` + `wasm-pack`; arahkan `CARGO_TARGET_DIR` ke `E:` |
| **Docker / WSL2** | ⚠️ Belum terpasang / belum di `PATH` | Pasang Docker Desktop (WSL2 backend, `.wslconfig` `memory=4GB`) atau gunakan alternatif PG16/Valkey lokal saat Fase 1 |

---

## Langkah Berikutnya (Masuk ke Fase 1 — Minggu 1–2)

1. Pasang toolchain Go 1.24, Rust + `wasm-pack`, dan Docker (WSL2) dengan cache di drive **`E:`** (lihat `docs/DEVOPS_AND_HARDWARE.md`).
2. Tulis kontrak **`specs/openapi/openapi.yaml`** (OpenAPI 3.1 + RFC 9457) dan **Golden Crypto Vectors** awal di `specs/crypto-vectors/`.
3. Buat migrasi SQL PostgreSQL 16 pertama di `db/migrations/` (`goose`) lengkap dengan *immutable triggers*, *deferrable balance check*, dan RLS.
4. Siapkan `deploy/compose/compose.base.yml` (profil `dev-light` ≤ 1,2 GB RAM: Go API + PG16 + Valkey 8 + Caddy) dan `.github/workflows/ci.yml`.
5. Inisialisasi `git init` khusus di dalam folder `chronoLedgerForger/` apabila ingin mempublikasikannya sebagai repositori GitHub terpisah (bersih dari arsip workspace induk).
