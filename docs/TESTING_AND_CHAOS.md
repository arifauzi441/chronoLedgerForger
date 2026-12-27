# Strategi Pengujian, Benchmark & Chaos Lab — ChronoLedger / LedgerForge

Pengujian dirancang berlapis untuk menjamin kebenaran matematis, ketahanan konkurensi, keamanan multi-tenant, serta performa UI dan PWA pada **Dell Latitude 7390** (`i7-8650U 4C/8T`, `16 GB` RAM).

---

## 1. Piramida Pengujian

1. **Unit & Property Tests (`go test -race`, `cargo test`, `Vitest`):** Aritmetika minor-unit `BIGINT`, Selinger FX Clearing, aturan *fuzzy match* rekonsiliasi, HLC ordering, merge G-Set/LWW-Map CRDT, dan komponen UI.
2. **Golden Crypto Vector Tests (`specs/crypto-vectors/`):** Uji determinisme byte-per-byte RFC 8785 JCS, SHA-256 Hash-Chain, Merkle RFC 6962 (`0x00`/`0x01`), dan Ed25519 antara Go dan Rust WASM.
3. **Integration Tests (PG16 + Valkey 8 ephemereal):** Validasi Trigger imutabilitas, Deferrable Balance Trigger, RLS isolasi tenant, `Idempotency-Key`, Outbox `SKIP LOCKED`, dan Saga Reversal.
4. **Chaos & Load Tests (Go In-Process Injector + `k6`):** Double-spending paralel, transfer silang deadlock, duplicate webhook burst, downstream timeout 5xx.
5. **E2E & Visual/Perf Tests (`Playwright` + `Lighthouse CI`):** Alur offline PWA (matikan jaringan → input → reload → nyalakan jaringan → sync), verifikasi `.ledgerproof` 1-byte tamper, virtualisasi 50.000 baris, dan budget Core Web Vitals.

---

## 2. Matriks 12 Skenario Pengujian Utama

| No | Skenario Uji | Metode & Parameter | Kriteria Lulus (Pass Gate) |
| :-: | :--- | :--- | :--- |
| 1 | Invarian Double-Entry & Multi-Ccy (Selinger FX) | 1.000 jurnal valid + 200 tak seimbang (IDR/USD/EUR/JPY) | 100% valid tersimpan (`ΣD=ΣC` tiap mata uang); 100% invalid ditolak HTTP `422` |
| 2 | Double-Spend Attack | 500 goroutine paralel menarik Rp 100.000 dari saldo Rp 10.000.000 (`allow_negative=false`) | Tepat 100 sukses (`201`), 400 ditolak (`422`), saldo akhir = **`0`** |
| 3 | Cross-Transfer Deadlock | 200 pasang transfer silang A→B & B→A paralel | **`0`** error PostgreSQL deadlock (`40P01`) |
| 4 | Duplicate Webhook & Idempotency | 40% burst `Idempotency-Key` identik + 1 request key sama payload beda | Payload sama → **`200`** replay (0 debit ulang); payload beda → **`409 Conflict`** |
| 5 | Partial Failure & Saga Reversal | Matikan mock webhook target >5× retry | Masuk `outbox_dlq`; Saga otomatis buat *reversing entry* (**`drift = 0`**) |
| 6 | Immutability & 1-Byte Tamper | SQL `UPDATE`/`DELETE` langsung + ubah 1 byte file `.ledgerproof` | DB trigger blokir; Rust WASM & CLI deteksi **100%** + diff `seq_no` (**`< 200 ms`** / 10.000 entri) |
| 7 | Auto-Reconciliation CSV | 10.000 baris mutasi bank sintetis berderau (fee MDR, spasi, beda tanggal H+1) | Akurasi auto-match **`≥ 99%`** |
| 8 | Offline PWA & Hybrid CRDT Sync | Putus jaringan; input jurnal (G-Set) & edit label CoA (LWW) di 2 perangkat → online | Input lokal **`< 5 ms`**; merge konvergen identik tanpa kehilangan entri |
| 9 | Load Benchmark (`k6`) | Ramp `0 → 250 VU` selama 3 menit pada profil `full-obs` | **`≥ 300 tx/s`**, p99 **`< 100 ms`**, RAM total **`≤ 2,3 GB`** |
| 10 | UI Perf & Virtualisasi | Render 50.000 baris Buku Besar + Lighthouse CI | **`60 FPS`** scroll, LCP **`< 1,8 s`**, INP **`< 100 ms`**, CLS **`< 0,05`**, A11y **`≥ 95`** |
| 11 | Multi-Tenant RLS, Auth & DevSecOps | Uji IDOR silang tenant, refresh token reuse, `gitleaks`, `Trivy`, `govulncheck`, `cargo-audit` | 100% terblokir RLS/401, **`0`** secret bocor, **`0`** CVE CRITICAL/HIGH |
| 12 | CI/CD & Auto-Rollback | PR dengan test gagal + deploy dengan `/healthz` gagal | Merge terblokir; rollback otomatis berhasil |

---

## 3. Target Coverage & Quality Gates

- **Domain Go (`internal/domain/...`):** `≥ 90%` line coverage, **`0`** temuan `go test -race`.
- **Backend Keseluruhan (`apps/ledger-api`):** `≥ 85%` coverage.
- **Rust WASM (`crates/ledger-wasm`):** `≥ 90%` coverage pada modul JCS, Hash-Chain, Merkle, Ed25519, dan CRDT.
- **Frontend (`apps/web-pwa`):** `≥ 80%` unit test komponen kritis (Journal balance checker, formatter `bigint`, verifier UI) + 5 alur Playwright E2E hijau.
- **Bundle Size Frontend:** Initial JS gzip **`< 220 KB`** (Chart Recharts & halaman Chaos Lab di-*lazy load*).
