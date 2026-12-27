# ChronoLedger / LedgerForge

> **Mesin Akuntansi Double-Entry Imutabel, Audit Kriptografis Tamper-Evident (`.ledgerproof`), Local-First Offline PWA, dan Interactive Chaos Lab Standar Industri**
>
> *Domain:* Pure FinTech, Distributed Reliability & Applied Cryptography (**100% deterministik, tanpa AI/LLM**)
> *Lisensi:* MIT License — Kode orisinal & dependensi open-source permisif.

---

## Ringkasan Arsitektur (Dual-Mode Hybrid v2.1)

ChronoLedger / LedgerForge menyatukan dua kekuatan dalam satu monorepo:

1. **High-Concurrency Core Ledger Server (`apps/ledger-api/`):** Go 1.24 Modular Monolith (*Clean/Hexagonal*), `chi/v5`, `pgx/v5`, `sqlc`, `goose`, `oapi-codegen`, PostgreSQL 16 (ACID, RLS, *Append-Only Trigger*, *Deferrable Balance Check*), dan Valkey 8 (BSD-3-Clause) untuk proteksi `Idempotency-Key`, *Transactional Outbox*, *Saga Compensation*, *ordered lock* anti-deadlock, serta **Interactive Chaos & Concurrency Lab**.
2. **Local-First Offline PWA (`apps/web-pwa/` + `crates/ledger-wasm/`):** Next.js 15 (*static export*) + React 19 + Serwist PWA + SQLite3 WASM (`opfs-sahpool` VFS tanpa ketergantungan header COOP/COEP `SharedArrayBuffer`) + mesin Rust WASM untuk **Hash-Chain SHA-256**, **Merkle Tree RFC 6962** (`0x00`/`0x01`), **RFC 8785 JCS**, tanda tangan **Ed25519**, serta **Hybrid CRDT (G-Set + LWW-Map) + HLC** terenkripsi **AES-256-GCM**.

Seluruh transaksi menggunakan bilangan bulat satuan terkecil (**`BIGINT` minor-unit**) sesuai ISO 4217 dan menerapkan **Selinger FX Clearing Accounts (`3900-FX-<CCY>`)** untuk menjaga invarian $\sum \text{Debit}(e,c) = \sum \text{Credit}(e,c)$ pada setiap mata uang.

---

## Peta Direktori

```text
chronoLedgerForger/
├── README.md                  # Ringkasan proyek, quickstart & navigasi (file ini)
├── AGENTS.md                  # Aturan wajib AI Coding Agent saat mengembangkan proyek
├── .gitignore                 # Standar ignore Go, Rust, Node/Next.js, cache & env
├── LICENSE                    # MIT License (Copyright 2026 Ahmad Ari Fauzi)
├── docs/                      # Dokumentasi Rekayasa & Spesifikasi (Single Source of Truth)
│   ├── README.md              # Indeks navigasi seluruh dokumen
│   ├── STATE.md               # Ringkasan status proyek 1 halaman
│   ├── TECH_STACK.md          # Stack final v2.1 & kepatuhan lisensi
│   ├── ARCHITECTURE.md        # Arsitektur Global Hybrid, Backend & Frontend FSD
│   ├── DATABASE_SCHEMA.md     # ERD, kamus data PG16 & cermin SQLite WASM lokal
│   ├── API_CONTRACT.md        # Kontrak REST OpenAPI 3.1, RFC 9457, RBAC & Idempotency
│   ├── CRYPTO_SPEC.md         # Format .ledgerproof v1, RFC 6962 Merkle, Hybrid CRDT & HLC
│   ├── TESTING_AND_CHAOS.md   # 12 skenario uji, Golden Crypto Vectors & k6 budget
│   ├── DEVOPS_AND_HARDWARE.md # Profil RAM Dell Latitude 7390, Docker & 4 CI/CD workflow
│   ├── ROADMAP.md             # Roadmap implementasi 12 minggu (Fase 0–6)
│   ├── prd/                   # Product Requirements Documents (Master + 7 modul)
│   │   ├── 00-PRD-MASTER.md
│   │   ├── 01-core-ledger-and-coa.md
│   │   ├── 02-financial-reporting.md
│   │   ├── 03-crypto-audit-verifier.md
│   │   ├── 04-bank-reconciliation.md
│   │   ├── 05-chaos-concurrency-lab.md
│   │   ├── 06-local-first-pwa-sync.md
│   │   └── 07-auth-rbac-and-ops.md
│   └── adr/                   # Architecture Decision Records (ADR-001 s.d. ADR-006)
├── design/                    # Aset Desain UI & Diagram Arsitektur
│   ├── prototypes/            # Prototipe HTML/CSS high-fidelity (Anti-AI-Slop)
│   ├── screenshots/           # Tangkapan layar UI referensi (5 layar utama)
│   └── diagrams/              # Diagram arsitektur, ERD, FSM, flowchart & sequence (fig3_*.png)
├── proposal/                  # Dokumen proposal proyek & catatan revisi
│   ├── PROPOSAL_v2.1.md       # Proposal lengkap versi Markdown (disinkronkan v2.1)
│   └── REVISION_NOTES_v2.1.md # Ringkasan peningkatan v2 → v2.1 (DOCX lokal di-ignore)
├── apps/
│   ├── ledger-api/            # Scaffold Backend Go 1.24 Modular Monolith
│   └── web-pwa/               # Scaffold Frontend Next.js 15 Static Export PWA
├── crates/
│   └── ledger-wasm/           # Scaffold Rust WASM (Crypto, JCS, Merkle, Hybrid CRDT)
├── specs/
│   ├── openapi/               # Kontrak OpenAPI 3.1 (contract-first)
│   └── crypto-vectors/        # Golden test vectors lintas Go & Rust WASM
├── db/migrations/             # Migrasi SQL PostgreSQL 16 (goose UP/DOWN)
├── deploy/                    # Dockerfile Distroless, Compose 3 profil & Observability
└── tests/chaos/               # Skrip k6, duplicate webhook suite & generator CSV sintetis
```

---

## Panduan Bacaan Wajib Sebelum Menjalankan AI

Agar hasil pengerjaan AI konsisten, sesuai batasan laptop, dan tidak melebar (*scope creep*), ikuti urutan baca berikut sebelum mulai meminta AI menulis kode.

### A. WAJIB Dibaca Sebelum Sesi AI Pertama (Urutan 1–5)

| Urutan | Dokumen | Alasan Wajib Dibaca |
| :---: | :--- | :--- |
| **1** | [`AGENTS.md`](AGENTS.md) | Aturan keras & 9 invarian yang wajib dipatuhi AI (`BIGINT` minor-unit, *append-only*, Selinger FX, RFC 6962, Anti-AI-Slop UI, drive `E:`). |
| **2** | [`docs/STATE.md`](docs/STATE.md) | Status fase saat ini, daftar *toolchain* lokal yang sudah/belum terpasang, dan langkah konkret berikutnya. |
| **3** | [`docs/prd/00-PRD-MASTER.md`](docs/prd/00-PRD-MASTER.md) | Batas **In-Scope** vs **Out-of-Scope**, katalog fitur `F01–F24` (MoSCoW), dan target KPI agar mudah mendeteksi *scope creep*. |
| **4** | [`docs/ROADMAP.md`](docs/ROADMAP.md) | Urutan pengerjaan bertahap **Fase 1–6** beserta *definition of done* — gunakan untuk memecah prompt AI per langkah kecil. |
| **5** | [`docs/DEVOPS_AND_HARDWARE.md`](docs/DEVOPS_AND_HARDWARE.md) | Setup `.wslconfig` (`memory=4GB`) & pengalihan cache Go/Rust/pnpm ke drive **`E:`** sebelum AI mulai menginstal dependensi atau build. |

### B. Baca Sesuai Modul yang Sedang Dikerjakan (*On-Demand*)

| Saat Mengerjakan | Dokumen Referensi |
| :--- | :--- |
| Arsitektur & pemilihan *library* | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · [`docs/TECH_STACK.md`](docs/TECH_STACK.md) |
| Skema SQL, Trigger, RLS & SQLite lokal | [`docs/DATABASE_SCHEMA.md`](docs/DATABASE_SCHEMA.md) |
| Endpoint REST, RFC 9457, RBAC & `Idempotency-Key` | [`docs/API_CONTRACT.md`](docs/API_CONTRACT.md) |
| Hash-Chain, Merkle RFC 6962, `.ledgerproof` & CRDT | [`docs/CRYPTO_SPEC.md`](docs/CRYPTO_SPEC.md) |
| Detail fitur & *acceptance criteria* modul tertentu | [`docs/prd/01-core-ledger-and-coa.md`](docs/prd/01-core-ledger-and-coa.md) s.d. [`07-auth-rbac-and-ops.md`](docs/prd/07-auth-rbac-and-ops.md) (indeks lengkap di [`docs/README.md`](docs/README.md)) |
| Antarmuka & *design system* UI | [`design/prototypes/01-dashboard.html`](design/prototypes/01-dashboard.html) · [`design/prototypes/tokens.css`](design/prototypes/tokens.css) |
| Skenario uji, benchmark `k6` & Chaos Lab | [`docs/TESTING_AND_CHAOS.md`](docs/TESTING_AND_CHAOS.md) |
| Alasan keputusan teknis besar (ADR) | [`docs/adr/ADR-001-modular-monolith-go-sqlc.md`](docs/adr/ADR-001-modular-monolith-go-sqlc.md) s.d. [`ADR-006`](docs/adr/ADR-006-rfc6962-merkle-domain-separation.md) |
| Konteks latar belakang & catatan perubahan | [`proposal/PROPOSAL_v2.1.md`](proposal/PROPOSAL_v2.1.md) · [`proposal/REVISION_NOTES_v2.1.md`](proposal/REVISION_NOTES_v2.1.md) |

### C. Contoh Prompt Awal ke AI

```text
Baca AGENTS.md, docs/STATE.md, docs/ROADMAP.md, dan docs/prd/00-PRD-MASTER.md terlebih dahulu.
Saat ini kita akan mengerjakan Fase 1 (sesuai docs/ROADMAP.md):
1. [Sebutkan 1–2 deliverable spesifik, mis. specs/openapi/openapi.yaml atau migrasi goose PG16].
Patuhi seluruh invarian di AGENTS.md dan batasan laptop di docs/DEVOPS_AND_HARDWARE.md.
```

---

## Quickstart 3 Profil Hardware (Target Fase 1+)

Dioptimalkan untuk **Dell Latitude 7390** (`Intel Core i7-8650U 4C/8T`, RAM `16 GB`, iGPU `Intel UHD Graphics 620`, penyimpanan kerja di drive **`E:`**, `.wslconfig` `memory=4GB`).

```powershell
# Profil 1: WASM-Only (~0,4 GB RAM) — tanpa Docker
pnpm --filter web-pwa dev

# Profil 2: Dev-Light (~1,2 GB RAM) — Go API + PostgreSQL 16 + Valkey 8 + Caddy
docker compose -f deploy/compose/compose.base.yml up -d

# Profil 3: Full-Obs (~2,3 GB RAM) — tambah OTel + Prometheus + Grafana + Chaos Runner
docker compose -f deploy/compose/compose.base.yml -f deploy/compose/profile.obs.yml up -d
```

> **Catatan Status Saat Ini:** Proyek berada di **Fase 0** (spesifikasi PRD, arsitektur v2.1, ADR, dan penataan repositori telah selesai). Toolchain lokal terdeteksi: Node.js `v22.17.1` & pnpm `10.13.1`. Instalasi Go 1.24, Rust + `wasm-pack`, dan Docker/WSL2 dilakukan saat memasuki Fase 1 (lihat [`docs/STATE.md`](docs/STATE.md) dan [`docs/DEVOPS_AND_HARDWARE.md`](docs/DEVOPS_AND_HARDWARE.md)).

---

## Kredit, Lisensi & Kepatuhan Legal

- **Lisensi Repositori:** [MIT License](LICENSE)
- **Aset Orisinal:** Nama proyek (ilustrasi portofolio — lakukan cek trademark sebelum rilis publik komersial), format `.ledgerproof`, kode prototipe HTML/CSS, diagram arsitektur, dan seluruh dataset sintetis CSV/JSON.
- **Dependensi Utama (Permisif):** Go (BSD-3), Rust / `sha2` / `ed25519-dalek` / `aes-gcm` (MIT/Apache-2.0), PostgreSQL 16 (PostgreSQL License), Valkey 8 (BSD-3), SQLite3 WASM (Public Domain), Next.js 15 / React 19 / Tailwind v4 / shadcn/ui (MIT). Detail lengkap ada di [`docs/TECH_STACK.md`](docs/TECH_STACK.md).
