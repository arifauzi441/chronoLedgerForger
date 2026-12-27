# Tech Stack Final & Kepatuhan Lisensi — ChronoLedger / LedgerForge (v2.1)

Seluruh teknologi dipilih berdasarkan 4 kriteria utama:
1. **Deterministik & Berperforma Tinggi:** Bebas galat *floating-point*, cepat pada CPU tanpa GPU (`Intel Core i7-8650U`).
2. **Hemat RAM & Disk:** Nyaman dijalankan di Dell Latitude 7390 (`16 GB` RAM, drive kerja `E:`).
3. **Contract-First & Type-Safe:** Kontrak OpenAPI 3.1, SQL compile-time, dan vektor uji kriptografi lintas bahasa.
4. **Aman Secara Legal (GitHub Public Ready):** 100% lisensi open-source permisif (MIT / Apache-2.0 / BSD / PostgreSQL / Public Domain / ISC).

---

## 1. Backend Core Ledger (`apps/ledger-api/`)

| Lapisan | Teknologi & Versi | Peran Utama | Lisensi |
| :--- | :--- | :--- | :--- |
| Bahasa & Runtime | **Go 1.24** | Concurrency goroutine ringan, binary native `<25 MB`, `-race` detector | BSD-3-Clause |
| HTTP Router | **`chi/v5`** | Router idiomatik kompatibel `net/http`, middleware composable | MIT |
| Database Driver | **`pgx/v5`** (`pgxpool`) | Driver PostgreSQL 16 native berkinerja tinggi, dukungan tipe `int8`/UUID/copy | MIT |
| Query Layer | **`sqlc`** | Generate kode Go *type-safe* dari SQL murni (kendali penuh `FOR UPDATE`, `SKIP LOCKED`, RLS) | MIT |
| Migrasi SQL | **`goose`** | Migrasi skema SQL berurutan (UP/DOWN) deterministik & embeddable | MIT |
| Kontrak API | **`oapi-codegen`** | *Contract-first* server stub & tipe DTO dari `specs/openapi/openapi.yaml` | Apache-2.0 |
| Logging & Telemetry | **`log/slog`** + **OpenTelemetry Go SDK** | Structured JSON logging + tracing/metrics OTLP | BSD-3 / Apache-2.0 |
| Auth & Kripto | **`golang.org/x/crypto`** (`argon2`), `crypto/ed25519` | Hashing Argon2id & JWT EdDSA tanpa dependency berat | BSD-3-Clause |
| Cache / Lock Client | **`go-redis/v9`** (RESP3 → **Valkey 8**) | Distributed idempotency fast-path lock & rate limiting | BSD-2-Clause |
| Testing | `testing` + `testify` + `testcontainers-go` | Unit, integration, dan *race condition* test terhadap PG16 & Valkey 8 | MIT |

## 2. Kriptografi & Hybrid CRDT Engine (`crates/ledger-wasm/`)

| Komponen | Crate / Tool | Peran Utama | Lisensi |
| :--- | :--- | :--- | :--- |
| Bahasa & Compiler | **Rust (stable)** + **`wasm32-unknown-unknown`** | Keamanan memori, kecepatan kripto tinggi, ukuran WASM kecil | MIT / Apache-2.0 |
| Binding JS/TS | **`wasm-bindgen`** + **`wasm-pack`** | Antarmuka Web Worker ↔ WASM + generator `.d.ts` | MIT / Apache-2.0 |
| Hashing | **`sha2`** | SHA-256 untuk Hash-Chain & Merkle Tree RFC 6962 (`0x00`/`0x01`) | MIT / Apache-2.0 |
| Digital Signature | **`ed25519-dalek`** | Tanda tangan & verifikasi RFC 8032 (64 byte) | BSD-3-Clause |
| Enkripsi E2E | **`aes-gcm`** + **`hkdf`** + **`rand_core`** | Enkripsi *zero-knowledge* AES-256-GCM untuk delta CRDT | MIT / Apache-2.0 |
| Serialisasi Kanonis | **`serde`** + **`serde_json`** + canonicalizer RFC 8785 | Serialisasi JSON deterministik lintas Go ↔ Rust | MIT / Apache-2.0 |
| CLI Auditor | Binary Rust native (`ledgerproof-verify`) | Verifikasi `.ledgerproof` independen di terminal CI/auditor | MIT / Apache-2.0 |

## 3. Penyimpanan Data & Cache

| Komponen | Teknologi & Versi | Peran Utama | Lisensi |
| :--- | :--- | :--- | :--- |
| Primary DB | **PostgreSQL 16 (Alpine)** | ACID, `BIGINT`, RLS multi-tenant, Trigger imutabilitas, Deferrable Check, Outbox | PostgreSQL License |
| In-Memory Store | **Valkey 8 (Alpine)** *(pengganti Redis 7.2)* | Protokol RESP3 kompatibel penuh `go-redis/v9`, lock cepat & rate limit, hemat RAM (~60–90 MB) | BSD-3-Clause |
| Local Offline DB | **SQLite3 WASM (`opfs-sahpool` VFS)** | Transaksi ACID lokal di browser (`< 5 ms`) tanpa ketergantungan header COOP/COEP `SharedArrayBuffer` | Public Domain |
| Fallback Offline | **IndexedDB** | Fallback otomatis bila browser lama/mode incognito tidak mendukung OPFS | Web Standard |

> **Catatan Perubahan v2.1 (`ADR-002`):** Valkey 8 menggantikan Redis 7.2 agar 100% bebas dari perubahan lisensi Redis Ltd (RSALv2/SSPL) sembari tetap mendapat patch keamanan aktif.

## 4. Frontend Local-First PWA (`apps/web-pwa/`)

| Lapisan | Teknologi & Versi | Peran Utama | Lisensi |
| :--- | :--- | :--- | :--- |
| Framework | **Next.js 15 (`output: 'export'`)** + **React 19** | *Static export* PWA sehingga 100% rute dapat berjalan luring dari Service Worker | MIT |
| Bahasa | **TypeScript (strict mode)** | Tipe data ketat + `openapi-typescript` dari kontrak OpenAPI 3.1 | Apache-2.0 |
| Arsitektur UI | **Feature-Sliced Design (FSD)** + **`LedgerDataSource`** | Pemisahan lapisan bersih + adaptor `LocalSQLiteAdapter` vs `RemoteHttpAdapter` | Pola Arsitektur |
| PWA & Caching | **Serwist** (`@serwist/next` / Workbox-compatible) | Precache *app shell*, aset statis, & berkas `.wasm` untuk offline installable | MIT |
| Styling & Komponen | **Tailwind CSS v4** + **shadcn/ui** + **Lucide Icons** | Implementasi token *Neutral Paper & Ink* (`design/prototypes/tokens.css`) | MIT / ISC |
| State & Data Fetching | **TanStack Query v5** + **Zustand** | Cache query server/lokal + state UI ringan | MIT |
| Virtualisasi & Form | **TanStack Virtual v3** + **React Hook Form** + **Zod** | Render 50.000+ baris @ 60 FPS + live checker $\Delta = 0$ (integer `bigint`) | MIT |
| Grafik | **Recharts** *(lazy-loaded)* | Grafik arus kas & throughput Chaos Lab bergaya monokrom tenang | MIT |
| Uji UI & Budget | **Vitest**, **React Testing Library**, **Playwright**, **Lighthouse CI** | Unit, komponen, E2E offline/tamper/recon, dan budget Core Web Vitals | MIT / Apache-2.0 |

## 5. Infrastruktur, Observability & DevSecOps

| Kategori | Teknologi | Peran Utama | Lisensi |
| :--- | :--- | :--- | :--- |
| Reverse Proxy / Edge | **Caddy 2** | TLS 1.3 lokal/prod, kompresi, header keamanan, SSE streaming | Apache-2.0 |
| Container | **Docker Compose (3 profil)** + **Distroless** | Image Go `< 25 MB` tanpa shell; profil `wasm-only`, `dev-light`, `full-obs` | Apache-2.0 |
| Observability | **OpenTelemetry Collector**, **Prometheus**, **Grafana** | Metrik throughput/latensi/DLQ/drift & dashboard (khusus profil `full-obs`) | Apache-2.0 / AGPL-3.0 (standalone ops) |
| Load & Chaos | **k6** + **In-process Go Injector** | Uji beban 0→250 VU, burst duplikat webhook, & simulasi deadlock | AGPL-3.0 (CLI eksternal) / Orisinal |
| CI/CD & Sec | **GitHub Actions** (4 workflow), **`gitleaks`**, **`govulncheck`**, **`cargo-audit`**, **`Trivy`**, **`Syft`** | SAST, secret scan, vulnerability scan, SBOM, auto-rollback | MIT / Apache-2.0 / BSD |

## 6. Checklist Legal Sebelum Push ke GitHub Publik

- Tidak ada dataset pihak ketiga di repo (CSV mutasi bank dihasilkan secara sintetis lewat skrip di `tests/chaos/`).
- Tidak ada ketergantungan **Redis ≥ 7.4** berlisensi RSALv2/SSPL (diganti **Valkey 8 BSD-3**).
- Grafana & k6 hanya digunakan sebagai binary/image eksternal saat pengujian/observabilitas — tidak di-*bundle* ke dalam kode aplikasi MIT.
- Semua aset visual (ikon SVG 1,5 px, diagram arsitektur, prototipe HTML/CSS, format `.ledgerproof`) bersifat orisinal.
- Sebelum rilis komersial/publik besar, verifikasi kembali ketersediaan merek dagang (*trademark*) nama produk.
