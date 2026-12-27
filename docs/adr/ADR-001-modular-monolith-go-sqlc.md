# ADR-001: Go 1.24 Modular Monolith dengan `sqlc`, `goose`, dan `oapi-codegen`

- **Status:** Accepted (v2.1)
- **Tanggal:** 2026-12-27

## Konteks
Mesin buku besar inti (*Core Ledger*) menuntut kontrol transaksi ACID tingkat rendah (`SELECT ... FOR UPDATE`, `FOR UPDATE SKIP LOCKED`, `SET LOCAL app.tenant_id`, tipe `BIGINT` minor-unit tanpa konversi float), konsumsi RAM ringan di Dell Latitude 7390 (16 GB), serta sinkronisasi kontrak API yang ketat antara backend dan frontend.

## Keputusan
1. Gunakan arsitektur **Modular Monolith (*Clean/Hexagonal*)** dalam **Go 1.24**.
2. Gunakan **`chi/v5`** + **`pgx/v5`** + **`sqlc`** (kode Go *type-safe* di-generate langsung dari SQL murni — tanpa ORM berat).
3. Gunakan **`goose`** untuk migrasi skema SQL (UP/DOWN) yang deterministik.
4. Gunakan **`oapi-codegen`** (Go) dan **`openapi-typescript`** (Frontend) dari satu sumber `specs/openapi/openapi.yaml` (*contract-first*).

## Alternatif yang Ditolak
- **Microservices penuh:** Boros RAM di laptop lokal dan menambah kompleksitas *distributed transaction*.
- **ORM penuh (GORM/Prisma):** Menyembunyikan SQL aktual, berisiko mengganggu urutan locking, dan memperlambat query `SKIP LOCKED`/RLS.
- **Java/Spring Boot:** Konsumsi heap RAM besar untuk pengembangan harian di 16 GB.
- **Python FastAPI untuk core ledger:** GIL dan latensi hashing/concurrency di bawah Go native.

## Konsekuensi & Mitigasi
- **Positif:** Performa native, konsumsi RAM ~90–150 MB, zero *runtime reflection* untuk query SQL, dan kepastian kontrak API.
- **Negatif:** Penulisan SQL manual sedikit lebih verbose. Dimediasi oleh verifikasi kompilasi `sqlc vet` di CI.
