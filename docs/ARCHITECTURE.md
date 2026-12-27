# Arsitektur Sistem — ChronoLedger / LedgerForge (v2.1)

Dokumen ini menjelaskan desain arsitektur menyeluruh untuk **ChronoLedger / LedgerForge**: batas sistem, arsitektur backend *Modular Monolith*, arsitektur frontend *Feature-Sliced Design* dengan adaptor *dual-mode*, alur transaksi & verifikasi, serta batas keamanan dan *observability*.

> **Diagram Referensi:** [`../design/diagrams/fig3_1_global_architecture.png`](../design/diagrams/fig3_1_global_architecture.png) | [`fig3_2_backend_crypto_merkle.png`](../design/diagrams/fig3_2_backend_crypto_merkle.png) | [`fig3_4_fsm_transaction_saga.png`](../design/diagrams/fig3_4_fsm_transaction_saga.png) | [`fig3_5_flowchart_posting_verify.png`](../design/diagrams/fig3_5_flowchart_posting_verify.png) | [`fig3_6_sequence_e2e.png`](../design/diagrams/fig3_6_sequence_e2e.png) | [`fig3_7_frontend_architecture.png`](../design/diagrams/fig3_7_frontend_architecture.png)

---

## 1. Arsitektur Global Hybrid (Dual-Mode)

```mermaid
flowchart TB
  subgraph Client["1. Client & Local-First PWA (apps/web-pwa + crates/ledger-wasm)"]
    UI["Next.js 15 Static Export + React 19 (FSD)"]
    Adapter["LedgerDataSource Interface\n(LocalSQLiteAdapter | RemoteHttpAdapter)"]
    SW["Dedicated Web Worker\nSQLite3 WASM (opfs-sahpool) / IDB Fallback"]
    RW["Rust WASM Core\nSHA-256, RFC 8785 JCS, RFC 6962 Merkle,\nEd25519, Hybrid CRDT (G-Set+LWW+HLC), AES-256-GCM"]
    UI --> Adapter
    Adapter <--> SW
    SW <--> RW
  end

  subgraph Edge["2. Edge / Gateway"]
    Caddy["Caddy 2\nTLS 1.3 • Security Headers • Rate Limit • SSE Proxy"]
  end

  subgraph Core["3. Go 1.24 Modular Monolith (apps/ledger-api)"]
    AUTH["Auth & Tenant RBAC\nArgon2id • JWT EdDSA • RLS Context"]
    LE["Ledger Write Engine\nOrdered Lock • Selinger FX • Idempotency"]
    CS["Crypto & Audit Service\nHash-Chain • Merkle RFC 6962 • Ed25519 • .ledgerproof"]
    RP["Reporting Engine\nNeraca • Laba Rugi • Arus Kas • Trial Balance"]
    RC["Reconciliation Engine\nCSV/JSON Stream • Exact+Fuzzy Match • Adjustment"]
    OB["Outbox & Saga Worker\nSKIP LOCKED • Backoff+Jitter • DLQ • Reversal"]
    CL["Chaos & Concurrency Lab\nEnv-Gated • tenant_chaos_lab • SSE Telemetry"]
    SY["Zero-Knowledge Sync Relay\nEncrypted CRDT Delta Store & Pull"]
  end

  subgraph Data["4. Persistence & Fast-Path Lock"]
    PG[("PostgreSQL 16\nACID • Append-Only Trigger • Deferrable Check • RLS")]
    VK[("Valkey 8 (BSD-3)\nIdempotency SETNX • Rate Limit • Ephemeral Cache")]
  end

  Adapter -.->|"HTTPS REST / OpenAPI 3.1 / SSE\n(Mode: hybrid-server)"| Caddy
  RW -.->|"Encrypted Delta Sync\n(Ciphertext AES-256-GCM)"| Caddy
  Caddy --> AUTH
  AUTH --> LE & CS & RP & RC & OB & CL & SY
  Core --> PG
  Core --> VK
```

### Dua Mode Operasi Pengguna

| Mode | Infrastruktur Aktif | Sumber Data Utama (`LedgerDataSource`) | Penggunaan Ideal |
| :--- | :--- | :--- | :--- |
| **`wasm-only`** | Browser saja (~0,4 GB RAM) | `LocalSQLiteAdapter` (SQLite3 WASM `opfs-sahpool` + Rust WASM) | Pembukuan UMKM luring, demo cepat, audit offline `.ledgerproof`, perangkat tanpa Docker |
| **`hybrid-server`** | Go API + PG16 + Valkey 8 + Caddy (~1,2 GB RAM) | `RemoteHttpAdapter` + cache lokal SQLite WASM & antrean delta CRDT terenkripsi | Multi-perangkat, konkurensi tinggi, Chaos Lab, RBAC multi-user, rekonsiliasi massal |

---

## 2. Arsitektur Internal Backend (`apps/ledger-api/` — Clean / Hexagonal)

Struktur folder backend mengikuti batas dependensi satu arah (*domain tidak bergantung pada framework, SQL, atau HTTP*):

```text
apps/ledger-api/
├── cmd/
│   ├── server/main.go             # Entry point HTTP API + Outbox Worker
│   └── worker/main.go             # (Opsional) Worker terpisah bila scale-out
├── internal/
│   ├── domain/                    # Pure Go — invarian bisnis & entity (0 dependency eksternal)
│   │   ├── money/                 # Minor-unit int64, ISO 4217, FX rational math (Selinger)
│   │   ├── ledger/                # Account, JournalEntry, Posting, Reversal, Invariant checks
│   │   ├── crypto/                # Canonical JCS, SHA-256 chain, RFC 6962 Merkle, Ed25519
│   │   ├── recon/                 # Exact & fuzzy scoring rules, fee tolerance
│   │   ├── auth/                  # Tenant, User, Role (ADMIN/ACCOUNTANT/AUDITOR), Key meta
│   │   └── ports/                 # Interface repository, clock, key signer, lock, event sink
│   ├── app/                       # Use cases & orchestration transaksi (DB TX boundary)
│   │   ├── posting/               # PostJournal, ReverseJournal, Idempotency check
│   │   ├── reporting/             # TrialBalance, BalanceSheet, IncomeStatement, CashFlow
│   │   ├── audit/                 # BuildCheckpoint, ExportLedgerProof, RotateSigningKey
│   │   ├── reconciliation/        # IngestBatch, AutoMatch, ApproveAdjustment
│   │   ├── outbox/                # DispatchLoop, ExponentialBackoff, DLQ, TriggerSagaReversal
│   │   ├── sync/                  # PushEncryptedDeltas, PullEncryptedDeltas, AnchorDeviceChain
│   │   └── chaos/                 # DoubleSpendRunner, DeadlockRunner, TamperDemo, SSE Hub
│   └── adapters/
│       ├── http/                  # chi/v5 router, oapi-codegen handlers, RFC 9457 Problem Details
│       │   └── middleware/        # RequestID, JWT EdDSA, TenantRLS, RateLimit, OTel, Logger
│       ├── postgres/              # pgxpool + sqlc generated queries + transaction runner
│       ├── valkey/                # go-redis/v9 lock SETNX idempotency fast-path & rate limiter
│       └── webhook/               # Mock downstream HTTP sender (dengan fault injection untuk lab)
└── go.mod / sqlc.yaml / oapi-codegen.yaml
```

### Prinsip Isolasi Konkurensi Write Path
1. **Lapisan Cepat (Valkey 8):** `SETNX` pada `idem:{tenant}:{key}` dengan TTL pendek untuk menyerap *burst* duplikat paralel dalam `< 2 ms` tanpa membebani lock PG16. Jika Valkey mati, alur otomatis jatuh ke pemeriksaan PK di PostgreSQL (*graceful degradation*).
2. **Lapisan Kebenaran (PostgreSQL 16 — 1 ACID Transaction):**
   - `SET LOCAL app.tenant_id = '<uuid>'` (enforcing RLS).
   - Validasi & catat `idempotency_records` + `request_hash` SHA-256.
   - Urutkan seluruh `account_id` yang terlibat secara leksikografis/numerik: **`ORDER BY account_id ASC`**, lalu jalankan `SELECT ... FROM balance_snapshots WHERE ... FOR UPDATE` (mencegah deadlock `40P01` pada transfer silang).
   - Terapkan validasi `allow_negative=false` & `is_frozen=false`.
   - Terapkan keseimbangan per mata uang (jika lintas mata uang, wajib sisipkan *leg* kliring `3900-FX-<CCY>`).
   - Hitung `seq_no` monotonik tenant & `entry_hash` SHA-256 (mengikat `prev_hash`, `seq_no`, `UUIDv7`, `posted_at`, `RFC8785_JCS(postings)`).
   - `INSERT` `journal_entries`, `journal_postings`, update `balance_snapshots`, dan `INSERT` `outbox_events` **dalam satu transaksi atomik**.
   - `COMMIT` memicu PostgreSQL *Deferrable Constraint Trigger* sebagai jaring pengaman terakhir.

---

## 3. Arsitektur Internal Frontend (`apps/web-pwa/` — Feature-Sliced Design)

```text
apps/web-pwa/src/
├── app/                           # Next.js 15 App Router (static export routes)
│   ├── layout.tsx                 # App shell, Neutral Paper & Ink theme, PWA metadata
│   ├── page.tsx                   # / — Ringkasan Buku Besar (Dashboard)
│   ├── journal/page.tsx           # /journal — Composer Jurnal & CoA Tree
│   ├── reports/page.tsx           # /reports — Neraca, Laba Rugi, Arus Kas, Buku Besar (50k Virtual)
│   ├── reconciliation/page.tsx    # /reconciliation — Split-Pane Mutasi Bank CSV & Adjustment
│   ├── audit/page.tsx             # /audit — Dropzone .ledgerproof, Git-Diff & Merkle Path
│   ├── chaos-lab/page.tsx         # /chaos-lab — Simulator Konkurensi & SSE Live Log (lazy-loaded)
│   └── settings/page.tsx          # /settings — Auth/RBAC, Key Rotation, DLQ Replay, Ops & Sync
├── widgets/                       # Blok UI komposit (Sidebar, Topbar, MetricStrip, LedgerTable)
├── features/                      # Aksi pengguna (post-journal, reverse-entry, verify-proof, match-csv)
├── entities/                      # Model domain UI (account, entry, checkpoint, recon-item, tenant)
└── shared/
    ├── api/                       # openapi-typescript types & RemoteHttpAdapter
    ├── datasource/                # Interface LedgerDataSource + Factory (wasm-only | hybrid-server)
    ├── workers/                   # Dedicated Web Worker host (sqlite.worker.ts & crypto.worker.ts)
    ├── crypto/                    # TypeScript wrapper atas crate ledger-wasm (pkg/)
    ├── ui/                        # Komponen shadcn/ui terkurasi sesuai tokens.css
    └── lib/                       # Format minor-unit bigint, currency ISO 4217, HLC helper
```

### Kontrak `LedgerDataSource` (Dual-Mode Adapter)
Semua komponen React/TanStack Query **hanya** memanggil interface `LedgerDataSource`, tidak pernah memanggil `fetch()` atau SQLite secara langsung:
- `accounts`: `listAccounts()`, `createAccount()`, `updateAccountMetadata()` (via LWW-Map)
- `ledger`: `listEntriesPaged()`, `getEntryDetail()`, `postEntry(cmd, idempotencyKey)`, `reverseEntry(entryId, idempotencyKey)`
- `reports`: `getTrialBalance()`, `getBalanceSheet()`, `getIncomeStatement()`, `getCashFlow()`
- `audit`: `exportProofBundle()`, `verifyProofLocal(bundleBytes)` *(selalu dieksekusi di Rust WASM Web Worker)*
- `recon`: `importBankBatch()`, `runAutoMatch()`, `createAdjustmentEntry()`
- `sync`: `getSyncStatus()`, `syncNow()` *(no-op pada `wasm-only`)*

---

## 4. Batas Keamanan & Observability

- **Autentikasi:** Password di-hash **Argon2id**; access token **JWT EdDSA (Ed25519)** berumur pendek (15 menit) + **Refresh Token Rotation** (`HttpOnly`, `SameSite=Strict`, terdeteksi reuse).
- **Otorisasi Multi-Tenant (Defense-in-Depth):** Isolasi `tenant_id` ditegakkan ganda: di middleware HTTP Go (dari klaim JWT, tidak pernah dari body klien) dan di PostgreSQL melalui **Row Level Security (`USING (tenant_id = current_setting('app.tenant_id', true)::uuid)`)**.
- **Header Keamanan & Validasi:** Caddy menyuntikkan CSP ketat, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, HSTS (prod). Input divalidasi dengan OpenAPI schema + Zod. Format error mengikuti **RFC 9457 (`application/problem+json`)** tanpa membocorkan stack trace.
- **Zero-Knowledge Sync Relay:** Server hanya menyimpan `cipher_delta BYTEA` terenkripsi **AES-256-GCM** dari perangkat; kunci enkripsi diturunkan di sisi klien (`HKDF`) sehingga operator server tidak dapat membaca isi pembukuan privat.
- **Observability (OTel):** Setiap request membawa `traceparent` W3C & `X-Request-ID`. Metrik inti Prometheus: `ledger_tx_total{status}`, `ledger_tx_duration_seconds`, `ledger_balance_drift_minor` *(alert bila ≠ 0)*, `ledger_deadlocks_total`, `outbox_pending_count`, `outbox_dlq_count`, `audit_verify_duration_ms`.
