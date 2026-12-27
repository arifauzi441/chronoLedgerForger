# Kontrak REST API — ChronoLedger / LedgerForge (OpenAPI 3.1 & RFC 9457)

Dokumen ini menjadi acuan penulisan `specs/openapi/openapi.yaml` (*contract-first*) yang di-generate ke Go (`oapi-codegen`) dan TypeScript (`openapi-typescript`).

- **Base Path:** `/api/v1`
- **Format Body:** `application/json; charset=utf-8` (kecuali unggah CSV/JSON `multipart/form-data` dan SSE `text/event-stream`)
- **Format Error:** **RFC 9457 Problem Details** (`application/problem+json`)
- **Representasi Nominal:** Integer **`amount_minor`** (`int64` JSON number ≤ $2^{53}-1$ atau **string desimal integer** untuk nilai > 9 kuadriliun — standar kontrak menggunakan string integer atau safe integer tervalidasi sesuai `currencies.minor_unit`).

---

## 1. Header Global & Standar Error (RFC 9457)

| Header | Arah | Keterangan |
| :--- | :--- | :--- |
| `Authorization: Bearer <jwt>` | Request | JWT EdDSA (Ed25519), masa aktif 15 menit; memuat `sub`, `tenant_id`, `role` |
| `Idempotency-Key: <uuid/str>` | Request (Wajib pada mutasi) | Panjang 8–128 karakter; unik per `(tenant_id, idempotency_key)` |
| `X-Request-ID: <uuid>` | Req / Res | Correlation ID untuk tracing & structured log (`slog`) |
| `X-Device-ID: <id>` | Request (Sync) | Identifier perangkat untuk G-Set/LWW-Map CRDT & HLC |
| `traceparent` | Req / Res | Propagasi konteks W3C OpenTelemetry |

Contoh respons error **RFC 9457**:
```json
{
  "type": "https://chronoledger.local/problems/unbalanced-entry",
  "title": "Unbalanced Journal Entry",
  "status": 422,
  "detail": "Total debit (1850000000) does not equal total credit (1840000000) for currency IDR.",
  "instance": "/api/v1/entries",
  "request_id": "01941f90-4a11-7b02-881c-7e2f4a1b9c3d",
  "errors": [{ "field": "postings", "code": "CURRENCY_IMBALANCE", "currency": "IDR" }]
}
```

### Semantik `Idempotency-Key`
- **Key baru:** Eksekusi transaksi → kembalikan **`201 Created`** beserta respons penuh.
- **Key sama + `request_hash` SHA-256 sama:** Kembalikan **`200 OK`** + header `Idempotency-Replayed: true` dengan payload respons asli (0 mutasi ulang).
- **Key sama + `request_hash` berbeda:** Kembalikan **`409 Conflict`** (`idempotency-key-payload-mismatch`).
- **Key sama masih sedang diproses paralel:** Kembalikan **`409 Conflict`** (`idempotency-in-progress`) dengan `Retry-After: 1`.

---

## 2. Daftar Endpoint & Matriks RBAC

Peran RBAC: **`ADMIN`** (akses penuh + Ops/Chaos/Key Rotation), **`ACCOUNTANT`** (operasional CoA, jurnal, laporan, rekonsiliasi, sync), **`AUDITOR`** (read-only laporan, buku besar, ekspor `.ledgerproof`, inspeksi audit).

### A. Autentikasi, Pengguna & Tenant
| Method & Path | Fungsi | Role | Status |
| :--- | :--- | :--- | :--- |
| `POST /auth/login` | Login email/password (Argon2id), terbitkan access JWT + refresh cookie `HttpOnly` | Public | `200`, `401`, `429` |
| `POST /auth/refresh` | Refresh Token Rotation (deteksi reuse membatalkan seluruh family token) | Cookie | `200`, `401` |
| `POST /auth/logout` | Cabut refresh token aktif | Auth | `204` |
| `GET /auth/me` | Profil pengguna, tenant aktif, dan peran RBAC | Semua | `200` |
| `GET/POST /users` | Daftar / buat akun pengguna dalam tenant | `ADMIN` | `200`, `201`, `409` |
| `PATCH /users/{id}/role` | Ubah peran / status aktif pengguna | `ADMIN` | `200`, `404` |

### B. Chart of Accounts (CoA) & Kurs FX
| Method & Path | Fungsi | Role | Status |
| :--- | :--- | :--- | :--- |
| `GET /accounts` | Daftar pohon CoA hierarki + saldo terkini per mata uang | Semua | `200` |
| `POST /accounts` | Buat akun baru (termasuk akun kliring `3900-FX-<CCY>`) | `ADMIN`, `ACCOUNTANT` | `201`, `409`, `422` |
| `PATCH /accounts/{id}` | Ubah metadata non-saldo (`name`, `is_frozen`, `allow_negative`) — tercatat HLC | `ADMIN`, `ACCOUNTANT` | `200`, `404` |
| `GET /currencies` & `GET/POST /fx-rates` | Daftar ISO 4217 & kurs rasional `(rate_num, rate_den)` | Baca: Semua / Tulis: `ADMIN`, `ACCOUNTANT` | `200`, `201`, `422` |

### C. Core Ledger (Append-Only — Tanpa PUT/PATCH/DELETE)
| Method & Path | Fungsi | Header Wajib | Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| `POST /entries` | Posting jurnal *double-entry* (single/multi-ccy via Selinger FX) | `Auth`, `Idempotency-Key` | `ADMIN`, `ACCOUNTANT` | `201`, `200` (replay), `409`, `422` |
| `POST /entries/import-csv` | Impor batch jurnal dari CSV dengan validasi atomik per-entry | `Auth`, `Idempotency-Key` | `ADMIN`, `ACCOUNTANT` | `201`, `422` |
| `GET /entries` | Daftar jurnal terpaginasi *cursor-based* (`seq_no`), filter tanggal/akun/tipe | `Auth` | Semua | `200` |
| `GET /entries/{id}` | Detail lengkap jurnal, postings, hash, & tautan reversal | `Auth` | Semua | `200`, `404` |
| `POST /entries/{id}/reverse` | Terbitkan *reversing journal entry* baru (`reverses_entry_id`) | `Auth`, `Idempotency-Key` | `ADMIN`, `ACCOUNTANT` | `201`, `200` (replay), `404`, `409` |

### D. Laporan Keuangan (`/reports`)
| Method & Path | Fungsi | Query Params | Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| `GET /reports/dashboard` | Ringkasan KPI, arus kas harian, status checkpoint, & status outbox | `from`, `to` | Semua | `200` |
| `GET /reports/trial-balance` | Neraca Saldo + cek $\sum D = \sum C$ per mata uang | `as_of`, `currency` | Semua | `200` |
| `GET /reports/balance-sheet` | Neraca (Aset, Liabilitas, Ekuitas) + cek $\sum A = \sum L + \sum E$ | `as_of` | Semua | `200` |
| `GET /reports/income-statement` | Laba Rugi (Pendapatan − Beban) | `from`, `to` | Semua | `200` |
| `GET /reports/cash-flow` | Arus Kas Operasional/Investasi/Pendanaan | `from`, `to` | Semua | `200` |
| `GET /reports/general-ledger` | Buku Besar per akun (cursor pagination untuk 50.000+ baris) | `account_id`, `from`, `to`, `cursor`, `limit` | Semua | `200` |
| `GET /reports/{type}/export` | Ekspor laporan ke `csv` / `json` | `format=csv\|json` | Semua | `200` |

### E. Kriptografi, Checkpoint & `.ledgerproof`
| Method & Path | Fungsi | Role | Status |
| :--- | :--- | :--- | :--- |
| `GET /audit/checkpoints` | Riwayat seluruh Merkle Checkpoint & `key_id` | Semua | `200` |
| `POST /audit/checkpoints` | Tutup & tandatangani checkpoint Merkle baru (Ed25519) | `ADMIN`, `ACCOUNTANT` | `201`, `409` |
| `GET /audit/proof` | Ekspor bundel `.ledgerproof` v1 (`seq_from`, `seq_to`, opsional `entry_id` inklusi) | `ADMIN`, `AUDITOR`, `ACCOUNTANT` | `200`, `404` |
| `GET /audit/keys` | Daftar kunci publik Ed25519 (`ACTIVE` & `RETIRED`) | Semua | `200` |
| `POST /audit/keys/rotate` | Rotasi kunci penandatangan Ed25519 baru | `ADMIN` | `201` |

### F. Rekonsiliasi Mutasi Bank
| Method & Path | Fungsi | Role | Status |
| :--- | :--- | :--- | :--- |
| `POST /reconciliation/batches` | Unggah CSV/JSON mutasi (`multipart/form-data`) + streaming parser | `ADMIN`, `ACCOUNTANT` | `201`, `422` |
| `GET /reconciliation/batches` | Daftar batch rekonsiliasi & ringkasan rasio cocok | Semua | `200` |
| `GET /reconciliation/batches/{id}/items` | Daftar item mutasi (filter `status`: `ALL`/`REVIEW`/`EXACT`/`ADJUSTED`) | Semua | `200` |
| `POST /reconciliation/batches/{id}/match` | Jalankan ulang pencocokan *exact + fuzzy* | `ADMIN`, `ACCOUNTANT` | `200` |
| `POST /reconciliation/items/{id}/adjust` | Terbitkan *Adjustment Entry* *append-only* 1-klik (wajib `Idempotency-Key`) | `ADMIN`, `ACCOUNTANT` | `201`, `409`, `422` |

### G. Chaos & Concurrency Lab *(Wajib `ENABLE_CHAOS_LAB=true` & Tenant `tenant_chaos_lab`)*
| Method & Path | Fungsi | Role | Status |
| :--- | :--- | :--- | :--- |
| `POST /chaos/runs` | Mulai simulasi (`workers` 10–500, `duplicate_pct`, `timeout_pct`, `scenario`) | `ADMIN` | `202`, `403`, `422` |
| `GET /chaos/runs/{id}` | Ringkasan hasil uji (drift, deadlock, p50/p99, tx/s, status invarian) | `ADMIN` | `200`, `404` |
| `GET /chaos/runs/{id}/stream` | **SSE (`text/event-stream`)** log eksekusi & metrik throughput real-time | `ADMIN` | `200`, `404` |
| `POST /chaos/tamper-demo` | Ubah 1 byte pada salinan bundel sandbox `.ledgerproof` untuk demo deteksi UI | `ADMIN` | `200`, `403` |

### H. Zero-Knowledge Sync Relay (Hybrid CRDT) & Operasional
| Method & Path | Fungsi | Role | Status |
| :--- | :--- | :--- | :--- |
| `POST /sync/deltas` | Push array delta terenkripsi **AES-256-GCM** (`LEDGER_GSET` / `META_LWW`) | `ADMIN`, `ACCOUNTANT` | `201`, `409` |
| `GET /sync/deltas?since_seq=<n>` | Pull delta terenkripsi setelah `server_seq` | `ADMIN`, `ACCOUNTANT`, `AUDITOR` | `200` |
| `GET /ops/outbox/dlq` | Daftar event gagal di *Dead-Letter Queue* | `ADMIN` | `200` |
| `POST /ops/outbox/dlq/{id}/replay` | Putar ulang event DLQ atau picu Saga Reversal | `ADMIN` | `200`, `409` |
| `GET /healthz` \| `/readyz` \| `/metrics` | Liveness, readiness (PG16 + Valkey 8), & metrik Prometheus (secret-gated di prod) | System | `200`, `503` |
