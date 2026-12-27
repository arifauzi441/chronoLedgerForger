# PROPOSAL PROYEK

## PENGEMBANGAN SISTEM CHRONOLEDGER / LEDGERFORGE: MESIN AKUNTANSI DOUBLE-ENTRY IMUTABEL, AUDIT KRIPTOGRAFIS TAMPER-EVIDENT, LOCAL-FIRST PWA, DAN CHAOS LAB STANDAR INDUSTRI

> **Domain:** Pure FinTech, Distributed Reliability & Applied Cryptography *(Tanpa AI/LLM)*
> **Penyusun:** Ahmad Ari Fauzi (2026)
> **Versi Dokumen:** `v2.1` *(disinkronkan dengan PRD, Arsitektur & 6 ADR — lihat [`REVISION_NOTES_v2.1.md`](REVISION_NOTES_v2.1.md))*
> **Arsip Cetak Lokal:** Versi `.docx` v2 disimpan secara lokal dan di-ignore melalui `.gitignore` untuk menjaga privasi data pribadi pada repositori publik.
> **Master PRD & Dokumentasi Proyek:** [`chronoLedgerForger/docs/prd/00-PRD-MASTER.md`](../docs/prd/00-PRD-MASTER.md) | [`docs/README.md`](../docs/README.md)
> **Prototipe UI Interaktif (HTML/CSS):** [`chronoLedgerForger/design/prototypes/`](../design/prototypes/01-dashboard.html)

---

## BAB 1 PENDAHULUAN

### 1.1 Latar Belakang

Integritas pencatatan transaksi merupakan fondasi mutlak dalam setiap sistem keuangan modern—mulai dari dompet digital (*e-wallet*), *marketplace* multi-pihak, platform pembayaran berlangganan, hingga pembukuan UMKM dan organisasi kemasyarakatan [1], [2]. Meskipun demikian, banyak aplikasi finansial masih mengandalkan pola saldo tunggal mutabel (`UPDATE balances SET amount = amount - x`). Pola tersebut memicu tiga kelas cacat fatal di produksi: (1) *race condition* yang berujung *double spending*, (2) *balance drift* akibat *duplicate webhook* atau kegagalan parsial (*partial failure*), serta (3) kerentanan *silent tampering* karena perubahan data langsung menimpa histori asli tanpa bukti kriptografis [3], [4].

Di sisi pengguna akhir (UMKM, koperasi, komunitas, dan kepanitiaan), catatan kas/spreadsheet sederhana tidak menegakkan keseimbangan *double-entry bookkeeping* dan mudah dimanipulasi [1], [5]. Sebaliknya, SaaS akuntansi komersial mewajibkan internet aktif, mengunci data di cloud pihak ketiga, dan tidak menyediakan bukti matematis integritas pembukuan yang dapat diverifikasi independen oleh auditor [6]. Sementara itu, blockchain publik berbiaya konsensus tinggi tidak efisien untuk buku besar internal maupun operasional harian [7], [8].

**ChronoLedger / LedgerForge** menyatukan dua kekuatan dalam satu arsitektur hibrida:
1. **High-Concurrency Core Ledger Server** (Go 1.24 + `sqlc` + PostgreSQL 16 + Valkey 8) dengan *append-only double-entry*, **Selinger FX Clearing (`3900-FX-<CCY>`)**, *Idempotency-Key*, *Transactional Outbox*, *Saga Compensation*, penguncian baris terurut anti-deadlock, serta **Interactive Chaos & Concurrency Lab**.
2. **Local-First Offline PWA** (Next.js 15 *static export* + Serwist + SQLite3 WASM `opfs-sahpool` + Rust WASM) yang berjalan 100% luring, mengikat setiap jurnal dalam **Hash-Chain SHA-256 + Merkle Tree RFC 6962 + Ed25519** dalam format terbuka **`.ledgerproof`**, dan melakukan sinkronisasi **Hybrid CRDT (G-Set + LWW-Map + HLC)** terenkripsi (*zero-knowledge relay*) saat kembali daring [6], [8]–[12].

Seluruh sistem menerapkan praktik rekayasa standar industri (*Clean/Hexagonal Architecture*, *Feature-Sliced Design*, OpenAPI 3.1, RFC 9457, OpenTelemetry/Prometheus/Grafana, DevSecOps, dan CI/CD GitHub Actions) dengan optimasi ketat untuk laptop **Dell Latitude 7390** (`Intel Core i7-8650U 4C/8T`, RAM `16 GB`, iGPU `Intel UHD Graphics 620` tanpa GPU dedicated, penyimpanan kerja di drive `E:`).

### 1.2 Permasalahan

1. Bagaimana merancang skema dan mesin buku besar *double-entry* multi-mata uang *append-only* yang bebas galat *floating-point*, kebal *double-spending*, dan bebas *deadlock* pada ratusan transaksi konkuren?
2. Bagaimana menangani duplikasi request/webhook serta kegagalan parsial dengan *Idempotency-Key*, *Transactional Outbox*, *exponential backoff* + DLQ, dan kompensasi Saga berbasis *reversing entry* agar *balance drift* selalu nol?
3. Bagaimana membangun bukti integritas *tamper-evident* tanpa blockchain berat sehingga manipulasi 1 byte pun terdeteksi secara deterministik melalui berkas `.ledgerproof` yang diverifikasi luring di browser auditor?
4. Bagaimana merancang mode *Local-First Offline PWA* (SQLite WASM/OPFS + Rust WASM CRDT HLC) agar pencatatan tetap jalan tanpa internet dan sinkron bebas konflik?
5. Bagaimana membangun mesin rekonsiliasi mutasi bank CSV/JSON otomatis, antarmuka frontend berstandar industri (virtualisasi 50.000 baris, WCAG 2.1 AA), serta Chaos Lab interaktif?
6. Bagaimana menjalankan pipeline DevOps, DevSecOps, dan CI/CD GitHub Actions penuh secara ringan di laptop Dell Latitude 7390?

### 1.3 Batasan Masalah

1. 100% deterministik (FinTech, *distributed reliability*, dan kriptografi terapan) — **tanpa AI/LLM**.
2. Seluruh nominal uang disimpan sebagai bilangan bulat satuan terkecil (**`BIGINT` minor-unit**) mengikuti ISO 4217.
3. Stack inti: **Go 1.24** (`chi/v5`, `pgx/v5`, `sqlc`, `goose`, `oapi-codegen`), **Rust (WASM)**, **PostgreSQL 16**, **Valkey 8** (BSD-3-Clause), **Next.js 15 (*static export*) + Serwist / React 19**.
4. Integrasi payment gateway/bank disimulasikan secara lokal melalui berkas CSV/JSON sintetis dan Chaos Lab (tanpa uang riil).
5. Seluruh repo, volume Docker, cache kompilasi, dan dataset disimpan di partisi **`E:`** (~55 GB kosong) dengan `.wslconfig` `memory=4GB`.
6. Pengujian mobile dilakukan via **PWA di browser HP fisik** tanpa Android Emulator berat.
7. Seluruh dependensi menggunakan lisensi open-source permisif (MIT / Apache-2.0 / BSD / PostgreSQL License).

### 1.4 Tujuan (Target KPI Terukur)

1. **`0` balance drift & `0` deadlock** pada uji beban konkuren 500 request paralel dan 40% *duplicate webhook burst*.
2. **`100%` deteksi manipulasi 1-byte** pada `.ledgerproof` dengan waktu verifikasi 10.000 entri **< 200 ms** di CPU i7-8650U via Rust WASM.
3. **`100%` operasi offline PWA** (latensi lokal **< 5 ms**) serta konvergensi sinkronisasi CRDT tanpa konflik.
4. **Akurasi auto-reconciliation ≥ 99%** pada dataset mutasi bank sintetis berderau.
5. **Core Web Vitals:** LCP `< 1,8 s`, INP `< 100 ms`, CLS `< 0,05`, virtualisasi `50.000` baris @ `60 FPS`, skor aksesibilitas WCAG 2.1 AA `≥ 95`.
6. **Efisiensi Hardware:** profil harian Docker `≤ 1,2 GB` RAM (`≤ 2,3 GB` profil observabilitas penuh) dengan 4 workflow GitHub Actions aktif.

### 1.5 Manfaat

- **Akademik:** Referensi terbuka penyatuan akuntansi *double-entry*, kontrol konkurensi ACID, kriptografi *tamper-evident*, dan *local-first* CRDT.
- **Praktis:** Pembukuan *offline-first* yang dapat diaudit independen bagi UMKM, koperasi, komunitas, dan organisasi.
- **Portofolio Industri:** Membuktikan penguasaan menyeluruh Backend, Frontend, Kriptografi Terapan, Chaos Testing, Observability, dan DevSecOps CI/CD.

---

## BAB 2 KAJIAN PUSTAKA

### 2.1 Deskripsi Lima Akar Kegagalan Finansial

1. **Lost Update / Race Condition** — dua transaksi membaca saldo sebelum *commit* pertama sehingga saldo bisa negatif (*double-spend*).
2. **Non-Idempotent Duplicate Callback** — payment gateway mengirim ulang webhook akibat *timeout* sementara.
3. **Partial Failure (Dual-Write)** — *commit* basis data sukses namun publikasi pesan ke layanan hilir gagal.
4. **Silent Database Tampering** — modifikasi angka langsung via SQL tanpa meninggalkan jejak kriptografis.
5. **Offline Split-State** — pencatatan luring di dua perangkat menghasilkan konflik data saat kembali online.

### 2.2 Landasan Teori & Persamaan Formal

#### 2.2.1 Double-Entry Bookkeeping & Aritmetika Minor-Unit
$$\forall e \in \text{JournalEntries},\; \forall c \in \text{ISO4217}:\quad \sum_{p \in \text{Debit}(e,c)} \text{amount\_minor}(p) \;=\; \sum_{p \in \text{Credit}(e,c)} \text{amount\_minor}(p)$$

Koreksi transaksi **dilarang** memakai `UPDATE`/`DELETE`; sistem wajib menerbitkan *reversing journal entry* baru dengan referensi `reverses_entry_id`. Untuk transaksi lintas mata uang (mis. USD ↔ IDR), sistem menerapkan **Selinger FX Clearing Accounts (`3900-FX-<CCY>`)** dengan kurs rasional `(fx_rate_num, fx_rate_den)` sehingga invarian keseimbangan tetap berlaku mutlak pada **setiap** mata uang.

#### 2.2.2 Kontrol Konkurensi, Idempotency Key, Outbox & Saga
- **Anti-Deadlock:** pengurutan kanonis `ORDER BY account_id ASC` sebelum `SELECT ... FOR UPDATE` [3], [13].
- **Idempotency-Key (IETF Draft):** pasangan `(tenant_id, idempotency_key)` + SHA-256 `request_hash` (`200` replay jika sama, `409` jika payload berbeda) [14].
- **Transactional Outbox:** tulis *event* ke `outbox_events` dalam 1 transaksi DB yang sama; worker polling memakai `FOR UPDATE SKIP LOCKED`, *exponential backoff + jitter*, dan DLQ [15].
- **Saga Compensation:** kegagalan permanen di layanan hilir memicu penerbitan *reversing entry* baru secara otomatis [16].

#### 2.2.3 Kriptografi Tamper-Evident (SHA-256 Chain + Merkle + RFC 8785 + Ed25519)
$$H_i = \text{SHA-256}\!\left(H_{i-1} \;\|\; \text{seq}_i \;\|\; \text{UUIDv7}(id_i) \;\|\; \text{posted\_at}_i \;\|\; \text{RFC8785\_JCS}(\text{postings}_i)\right)$$

Sekumpulan daun $H_i$ diringkas dalam **Merkle Tree** biner dengan **domain separation RFC 6962** (daun: `0x00 || H_i`, node internal: `0x01 || left || right`, promosi langsung untuk jumlah daun ganjil) dengan bukti inklusi $O(\log n)$ [7], [8], lalu **Merkle Root** ditandatangani menggunakan **Ed25519** (RFC 8032, 64 byte) [10].

#### 2.2.4 Local-First PWA, SQLite WASM (`opfs-sahpool`), & Hybrid CRDT (G-Set + LWW-Map + HLC)
Menjalankan SQLite3 WASM di atas **`opfs-sahpool` VFS** (tanpa ketergantungan header COOP/COEP `SharedArrayBuffer`, dengan fallback IndexedDB) di *Dedicated Web Worker* bersama modul Rust WASM. Sinkronisasi menerapkan **Hybrid CRDT**: entri jurnal imutabel memakai **G-Set CRDT** (*grow-only union*) + rantai hash lokal per perangkat bertanda tangan Ed25519 perangkat, sedangkan metadata mutabel memakai **LWW-Map CRDT** berurut **Hybrid Logical Clock (HLC)** dan seluruh delta dienkripsi *end-to-end* **AES-256-GCM** [6], [12], [17], [26].

#### 2.2.5 Rekayasa Frontend & DevOps Standar Industri
Feature-Sliced Design (FSD), OpenType `tabular-nums`, virtualisasi DOM, WCAG 2.1 Level AA [19], Twelve-Factor App, OpenTelemetry [21], OWASP ASVS 4.0 [20], serta *container* Distroless multi-stage.

### 2.3 Perbandingan Sistem & Penelitian Terkait

#### Tabel 2.1. Perbandingan Sistem Ledger & Akuntansi Eksisting

| Platform / Sistem | Fokus Utama | Kelebihan | Keterbatasan Utama | Posisi Sistem Usulan |
| :--- | :--- | :--- | :--- | :--- |
| **Midtrans / Stripe** | Payment Gateway Eksternal | Integrasi pembayaran & webhook matang | Bukan *internal double-entry ledger*; tanpa audit Merkle lokal | Berperan sebagai *internal core ledger* + rekonsiliasi |
| **TigerBeetle** | Cluster Financial DB | Throughput ekstrem & *strict serializability* | *Headless/CLI*; tanpa UI rekonsiliasi, PWA, & Chaos Lab | Ringan di 1 laptop + UI lengkap & mode offline PWA |
| **Formance Ledger** | Programmable Ledger | DSL Numscript & cloud-native | Stack berat; tanpa bukti portabel `.ledgerproof` WASM | Tambah verifikasi auditor luring + CRDT terenkripsi |
| **Firefly III / Accurate / Jurnal** | Akuntansi UMKM | CoA, pajak, & laporan siap pakai | Umumnya cloud-dependent & mutabel tanpa bukti kriptografis | 100% *offline-first* + bukti *tamper-evident* 1-byte |
| **ChronoLedger / LedgerForge** | Hybrid Core + Local-First PWA | Dual-mode, imutabel, `.ledgerproof`, Chaos Lab | Simulasi lokal (tanpa *core banking* riil) | Menyatukan keandalan backend & auditabilitas lokal |

#### Tabel 2.2. Perbandingan Literatur Ilmiah Terkait

| Peneliti / Standar | Topik Utama | Kontribusi / Hasil | Celah | Kontribusi Sistem Usulan |
| :--- | :--- | :--- | :--- | :--- |
| **Crosby & Wallach (2009) [7]** | Tamper-Evident Logging | *History tree* $O(\log n)$ | Tidak terikat ke invarian *double-entry* & PWA | Ikat Merkle Tree ke debit/kredit + Ed25519 |
| **Merkle (1987) [8] & RFC 8785 [9]** | Merkle & JCS JSON | Bukti inklusi & serialisasi kanonis | Belum berupa format paket audit siap pakai | Format terbuka `.ledgerproof` verifikasi di browser |
| **Garcia-Molina & Salem (1987) [16]** | Sagas | Kompensasi transaksi panjang tanpa 2PC | Teoritis tanpa implementasi ledger finansial | Kompensasi otomatis via *reversing entry* |
| **Shapiro (2011) [12] & Kulkarni (2014) [17]** | CRDT & HLC | Konvergensi bebas konflik & urutan kausal | Jarang diterapkan pada buku besar terenkripsi | Delta CRDT + HLC + AES-GCM di SQLite WASM |
| **Kleppmann dkk. (2019) [6]** | Local-First Software | 7 ideal aplikasi luring | Belum ada Chaos Lab & verifikasi auditor | Satukan *local-first* + Chaos Lab server |

---

## BAB 3 DESAIN SISTEM DAN METODOLOGI

### 3.1 Analisis Keputusan Perancangan (ADR) & Profil Hardware

#### Tabel 3.1. ADR Arsitektur, Backend, dan Basis Data

| Aspek Desain | Alternatif & Kelemahannya | Keputusan Final | Mitigasi Risiko |
| :--- | :--- | :--- | :--- |
| **Gaya Arsitektur** | Microservices penuh (boros RAM lokal); Monolith polos (coupling) | Go 1.24 Modular Monolith (`sqlc` + `goose` + `oapi-codegen`) | Isolasi *port/interface* memudahkan ekstraksi modul (`ADR-001`) |
| **Bahasa Inti** | Java/Spring (heap besar); Node (CPU hash lambat); Python (GIL) | Go 1.24 (Backend) + Rust (WASM Crypto/CRDT) | Kontrak OpenAPI 3.1 + Golden Crypto Vectors lintas bahasa |
| **Basis Data** | MongoDB (kurang cocok untuk invariant); MySQL lama | PostgreSQL 16 (ACID, RLS, Constraint Trigger) | `shared_buffers=256MB` untuk laptop 16 GB |
| **Cache / Queue** | Kafka / RabbitMQ (>1,5 GB RAM); Redis ≥7.4 (RSALv2/SSPL) | **Valkey 8** (BSD-3) + Outbox PG16 (`SKIP LOCKED`) | PG16 = *source-of-truth* tahan kehilangan Valkey (`ADR-002`) |

#### Tabel 3.2. ADR Kriptografi, Local-First PWA, dan Sinkronisasi CRDT

| Aspek Desain | Alternatif & Kelemahannya | Keputusan Final | Mitigasi Risiko |
| :--- | :--- | :--- | :--- |
| **Anti-Tamper** | Blockchain PoW/PoS / Hyperledger; Merkle naif tanpa prefix | SHA-256 Chain + **Merkle RFC 6962** (`0x00`/`0x01`) + Ed25519 + Trigger PG | Rotasi `key_id` + Golden Crypto Vectors (`ADR-006`) |
| **Representasi Uang** | `FLOAT`/`DOUBLE` (galat IEEE-754) | Integer minor-unit `BIGINT` + **Selinger FX Clearing** (`3900-FX-<CCY>`) | Kurs rasional + uji *boundary* 64-bit (`ADR-003`) |
| **Storage Offline** | LocalStorage (~5 MB); OPFS default (butuh COOP/COEP) | SQLite3 WASM **`opfs-sahpool` VFS** di Web Worker | Fallback IndexedDB bila OPFS tidak tersedia (`ADR-005`) |
| **Sync Conflict** | LWW-Map untuk jurnal (rawan *overwrite* data imutabel) | **Hybrid CRDT**: G-Set (jurnal) + LWW-Map/HLC (metadata) + AES-256-GCM | Per-device hash chain + Merkle anchoring (`ADR-004`) |

#### Tabel 3.3. ADR Frontend, Keamanan, dan DevOps/CI-CD

| Aspek Desain | Alternatif & Kelemahannya | Keputusan Final | Mitigasi Risiko |
| :--- | :--- | :--- | :--- |
| **Framework UI** | CRA (usang); SSR penuh (gagal offline murni) | Next.js 15 **`output: 'export'`** + **Serwist** + TS strict + FSD | `LedgerDataSource` adapter (`wasm-only` \| `hybrid-server`) |
| **Tabel & Chart** | HTML table polos (lag >1.000 baris) | Tailwind v4 + shadcn/ui + TanStack Virtual + Recharts | Lazy-load Chaos Lab & chart (bundle `< 220 KB`) |
| **Auth & Isolasi** | Session *stateful* tanpa isolasi tenant | Argon2id + JWT EdDSA + Refresh rotation + PG RLS | Tenant ditegakkan ganda di middleware & SQL |
| **CI/CD & Sec** | Build/test manual rawan regresi | GitHub Actions 4 Workflow + DevSecOps + SBOM | Komputasi berat berjalan di cloud runner |

#### Tabel 3.4. Analisis Hardware Dell Latitude 7390

| Komponen | Spesifikasi | Batasan | Strategi Optimasi |
| :--- | :--- | :--- | :--- |
| **CPU** | Intel Core i7-8650U (4C/8T) | *Thermal throttling* bila paralel ekstrem | Binary Go/Rust native; heavy CI di GitHub Actions |
| **RAM** | 16 GB DDR4 | OS + IDE + Browser ≈ 5,0 GB | 3 profil Compose (0,4 / 1,2 / 2,3 GB); `.wslconfig` cap 4 GB |
| **GPU** | Intel UHD Graphics 620 (iGPU) | Tanpa CUDA/VRAM dedicated | Nol ketergantungan GPU/AI |
| **Storage** | `C:` ~67,7 GB \| `E:` ~55 GB kosong | Cache Docker/Rust/pnpm bisa memenuhi `C:` | Repo, volume PG, `CARGO_TARGET_DIR`, & store pnpm di `E:` |
| **Mobile Test** | HP fisik via USB/Wi-Fi | Android Emulator boros 3–4 GB RAM | Uji PWA langsung di browser HP fisik |

---

### 3.2 Desain Arsitektur Global Hybrid

![Arsitektur Global Hybrid ChronoLedger / LedgerForge](../design/diagrams/fig3_1_global_architecture.png)
*Gambar 3.1. Arsitektur Global Hybrid ChronoLedger / LedgerForge (Dual-Mode: Server High-Concurrency & Local-First PWA).*

```mermaid
flowchart TB
  subgraph Client["1. Client & Local-First PWA"]
    UI["Next.js 15 + React 19 UI"]
    SW["Web Worker: SQLite3 WASM / OPFS"]
    RW["Rust WASM: SHA-256, Merkle, Ed25519, CRDT"]
    UI <--> SW
    SW <--> RW
  end
  subgraph GW["2. Edge / Gateway"]
    Caddy["Caddy/Nginx • TLS 1.3 • JWT • Rate Limit • Idempotency-Key"]
  end
  subgraph Core["3. Go 1.24 Modular Monolith"]
    LE["Ledger Write Engine"]
    CS["Crypto & Audit Service"]
    RC["Reconciliation Engine"]
    OB["Outbox & Saga Worker"]
    CL["Chaos & Concurrency Lab"]
    SY["Encrypted CRDT Sync Relay"]
  end
  subgraph Data["4. Persistence & Messaging"]
    PG[("PostgreSQL 16 (Append-Only + RLS + Trigger)")]
    RD[("Valkey 8 BSD-3 (Idempotency Lock + Rate Limit)")]
  end
  UI -->|HTTPS REST / SSE| Caddy
  RW -.->|Encrypted Delta Sync| Caddy
  Caddy --> Core
  Core --> PG
  Core --> RD
```

#### Tabel 3.5. Pemetaan Layanan Inti & Profil Memori Docker Compose

| Layanan / Modul | Teknologi | Port / Protokol | Profil Compose | Est. RAM |
| :--- | :--- | :--- | :--- | :--- |
| Web PWA + Worker | Next.js 15, SQLite WASM, Rust WASM | 3000 / HTTPS + OPFS | `wasm-only` | ~350–400 MB |
| API Gateway | Caddy 2 / Nginx | 8080, 8443 / HTTPS, SSE | `dev-light`, `full-obs` | ~40 MB |
| Core Ledger API | Go 1.24 (`chi`, `pgx/v5`, `sqlc`, `slog`) | 8081 / REST OpenAPI 3.1 | `dev-light`, `full-obs` | ~90–150 MB |
| Primary DB | PostgreSQL 16 Alpine | 5432 / TCP | `dev-light`, `full-obs` | ~350–500 MB |
| Cache & Lock | Valkey 8 Alpine (BSD-3) | 6379 / RESP3 | `dev-light`, `full-obs` | ~60–90 MB |
| Observability | OTel + Prometheus + Grafana | 4317, 9090, 3001 | `full-obs` | ~900–1.100 MB |
| Load Generator | k6 CLI / Go Injector | CLI / In-process | `full-obs` | ~150–250 MB |

---

### 3.3 Arsitektur Internal Backend, Kontrak API & Format `.ledgerproof`

![Arsitektur Internal Backend & Bukti .ledgerproof](../design/diagrams/fig3_2_backend_crypto_merkle.png)
*Gambar 3.2. Arsitektur Internal Backend (Clean/Hexagonal Architecture) dan Pipeline Kriptografi `.ledgerproof`.*

#### Tabel 3.6. Kontrak Endpoint REST API Utama (OpenAPI 3.1 & RFC 9457)

| Metode & Path | Fungsi Utama | Header Wajib | Role RBAC | Status |
| :--- | :--- | :--- | :--- | :--- |
| `POST /api/v1/auth/login` | Autentikasi Argon2id & JWT | `Content-Type` | Public | 200, 401, 429 |
| `GET/POST /api/v1/accounts` | Kelola Chart of Accounts (CoA) | `Authorization` | ADMIN, ACCT | 200, 201, 422 |
| `POST /api/v1/entries` | Posting jurnal *double-entry* | `Auth`, `Idempotency-Key` | ADMIN, ACCT | 201, 200, 409, 422 |
| `POST /api/v1/entries/{id}/reverse` | Buat *reversing journal entry* | `Auth`, `Idempotency-Key` | ADMIN, ACCT | 201, 404, 409 |
| `GET /api/v1/reports/{type}` | Neraca, Laba Rugi, Arus Kas, Buku Besar | `Authorization` | Semua Role | 200, 400 |
| `GET /api/v1/audit/proof` | Ekspor bundel `.ledgerproof` v1 | `Authorization` | ADMIN, AUDITOR, ACCOUNTANT | 200, 404 |
| `POST /api/v1/reconciliation/batches` | Upload CSV/JSON settlement & match | `Auth`, Multipart | ADMIN, ACCT | 201, 422 |
| `POST /api/v1/chaos/runs` *(+ `/stream` SSE, `/tamper-demo`)* | Burst konkuren / duplicate / tamper demo | `Auth`, Env Gate | ADMIN (Lab) | 202, 403 |
| `POST/GET /api/v1/sync/deltas` | Push/Pull delta Hybrid CRDT terenkripsi | `Auth`, `X-Device-ID` | ADMIN, ACCT *(pull: AUDITOR)* | 200, 201, 409 |
| `GET/POST /api/v1/ops/outbox/dlq` *(+ `/{id}/replay`)* | Inspeksi & replay DLQ / picu Saga | `Authorization` | ADMIN | 200, 409 |
| `GET /healthz \| /readyz \| /metrics` | Liveness, readiness (PG16 + Valkey 8), Prometheus | Internal/Secret | System | 200, 503 |

```json
{
  "format": "chronoledger-proof/v1",
  "hash_alg": "SHA-256",
  "merkle_scheme": "RFC6962-0x00-0x01",
  "canon_scheme": "RFC8785-JCS",
  "tenant_id": "01941f2a-7b30-7c10-9a21-018293a4b5c6",
  "checkpoint": {
    "checkpoint_no": 412,
    "seq_from": 1,
    "seq_to": 1428,
    "prev_root": "0000...0000",
    "created_at": "2026-12-25T14:00:00.000Z"
  },
  "merkle_root": "a94a8fe5ccb19ba61c4c0873d391e987982fbbd3f4e3c2a1b09876543210abcd",
  "signature": {
    "alg": "Ed25519",
    "key_id": "k-2026-01",
    "pubkey_hex": "3d40...9a",
    "sig_hex": "e556...04"
  },
  "entries": [
    {
      "seq_no": 1,
      "id": "01941f2b-7b30-7c10-9a21-018293a4b5c7",
      "posted_at": "2026-12-01T08:00:00.000Z",
      "prev_hash": "0000...0000",
      "entry_hash": "8a3f...c1",
      "postings": [
        { "account_code": "1120", "direction": "DEBIT",  "currency": "IDR", "amount_minor": 15000000 },
        { "account_code": "4100", "direction": "CREDIT", "currency": "IDR", "amount_minor": 15000000 }
      ]
    }
  ],
  "merkle_proofs": [{ "seq_no": 1, "path": [{ "pos": "R", "hash": "d92b...4e" }] }]
}
```

> *Catatan:* Nilai `15000000` di atas setara **`Rp 150.000,00`** (`currencies.minor_unit = 2`, ISO 4217). Detail lengkap ada di [`docs/CRYPTO_SPEC.md`](../docs/CRYPTO_SPEC.md).

---

### 3.4 Desain Basis Data & Entity Relationship Diagram (ERD)

![Entity Relationship Diagram 16 Tabel Inti](../design/diagrams/fig3_3_erd_database.png)
*Gambar 3.3. Visualisasi ERD v2 (12 entitas awal). Skema final v2.1 terdiri dari **16 tabel inti** (ditambah `signing_keys`, `outbox_dlq`, `recon_batches`, `crdt_sync_ops`) — lihat diagram Mermaid di bawah & [`docs/DATABASE_SCHEMA.md`](../docs/DATABASE_SCHEMA.md).*

```mermaid
erDiagram
  TENANTS ||--o{ USERS_ROLES : has
  TENANTS ||--o{ SIGNING_KEYS : owns
  TENANTS ||--o{ ACCOUNTS : owns
  TENANTS ||--o{ JOURNAL_ENTRIES : records
  CURRENCIES ||--o{ FX_RATES : quotes
  CURRENCIES ||--o{ ACCOUNTS : denominates
  ACCOUNTS ||--o{ ACCOUNTS : parent_of
  JOURNAL_ENTRIES ||--|{ JOURNAL_POSTINGS : contains
  ACCOUNTS ||--o{ JOURNAL_POSTINGS : referenced_by
  ACCOUNTS ||--o{ BALANCE_SNAPSHOTS : aggregates
  JOURNAL_ENTRIES }o--|| MERKLE_CHECKPOINTS : anchored_in
  JOURNAL_ENTRIES ||--o| IDEMPOTENCY_RECORDS : guarded_by
  JOURNAL_ENTRIES ||--o{ OUTBOX_EVENTS : emits
  OUTBOX_EVENTS ||--o| OUTBOX_DLQ : dead_letters
  RECON_BATCHES ||--|{ RECON_ITEMS : contains
  JOURNAL_ENTRIES ||--o{ RECON_ITEMS : matched_with
  TENANTS ||--o{ CRDT_SYNC_OPS : relays
```

#### Tabel 3.7. Kamus Data Ringkas (16 Tabel Inti), Indeks, dan Pertahanan Integritas SQL

| Kelompok Tabel | Primary Key & Indeks Kritis | Constraint / Trigger / Keamanan |
| :--- | :--- | :--- |
| `tenants`, `users_roles`, `signing_keys` | UUIDv7 PK (`key_id` PK); UK `(slug)`, UK `(tenant_id, email)` | Argon2id; role CHECK; kunci publik Ed25519 (`ACTIVE`/`RETIRED`); RLS |
| `currencies`, `fx_rates` | `CHAR(3)` ISO 4217; IDX `(base, quote, effective_at DESC)` | `rate_num`, `rate_den` `BIGINT > 0` |
| `accounts` (CoA) | UUIDv7 PK; UK `(tenant_id, code)`; IDX `(parent_id)` | Self-ref hierarki; `allow_negative`, `is_frozen`; RLS |
| `journal_entries` | UUIDv7 PK; UK `(tenant_id, seq_no)`; UK `(idempotency_key)` | Trigger `BEFORE UPDATE/DELETE` → `RAISE EXCEPTION` |
| `journal_postings` | UUIDv7 PK; IDX `(entry_id)`, `(account_id, tenant_id)` | `CHECK (amount_minor > 0)`; Deferrable `SUM(D)=SUM(C)` |
| `balance_snapshots` | PK `(account_id, currency)` | Optimistic `version BIGINT`; update 1-TX |
| `merkle_checkpoints` | UUIDv7 PK; IDX `(tenant_id, seq_to DESC)` | Rantai `prev_root` → `merkle_root` + `ed25519_sig` |
| `idempotency_records` | PK `(tenant_id, idem_key)`; IDX `(expires_at)` | `request_hash CHAR(64)`; cleanup TTL |
| `outbox_events` (+dlq) | Partial IDX `(status='PENDING', next_retry_at)` | `SELECT ... FOR UPDATE SKIP LOCKED` |
| `recon_batches/items`, `crdt_sync_ops` | UUIDv7 PK; IDX `(source_ref)`, `(hlc_ts, device_id)` | `cipher_delta BYTEA` terenkripsi E2E |

```sql
CREATE OR REPLACE FUNCTION forbid_ledger_mutation() RETURNS TRIGGER AS $$
BEGIN
  RAISE EXCEPTION 'Immutable ledger violation on %: use reversing entry', TG_TABLE_NAME;
END; $$ LANGUAGE plpgsql;

CREATE TRIGGER trg_entries_immutable
  BEFORE UPDATE OR DELETE ON journal_entries
  FOR EACH ROW EXECUTE FUNCTION forbid_ledger_mutation();

CREATE TRIGGER trg_postings_immutable
  BEFORE UPDATE OR DELETE ON journal_postings
  FOR EACH ROW EXECUTE FUNCTION forbid_ledger_mutation();

ALTER TABLE journal_postings ENABLE ROW LEVEL SECURITY;
CREATE POLICY p_postings_tenant ON journal_postings
  USING (tenant_id = current_setting('app.tenant_id', true)::uuid);
```

---

### 3.5 Model FSM, Flowchart Algoritma, dan Sequence Diagram

![FSM Transaksi, Saga & Rekonsiliasi](../design/diagrams/fig3_4_fsm_transaction_saga.png)
*Gambar 3.4. Finite State Machine (FSM) Siklus Transaksi, Idempotensi, Outbox/DLQ, Rekonsiliasi, dan Saga Compensation.*

![Flowchart Write Path & Audit Verify Path](../design/diagrams/fig3_5_flowchart_posting_verify.png)
*Gambar 3.5. Flowchart Algoritma Write Path Berkonkurensi Tinggi dan Audit Verify Path Offline (`.ledgerproof`).*

![Sequence Diagram End-to-End](../design/diagrams/fig3_6_sequence_e2e.png)
*Gambar 3.6. Sequence Diagram End-to-End: Pembayaran Idempoten + Chaos/Saga (A) dan Offline CRDT Sync (B).*

```mermaid
stateDiagram-v2
  [*] --> S0_RECEIVED
  S0_RECEIVED --> S1_IDEMPOTENCY
  S1_IDEMPOTENCY --> S1b_REPLAY_200 : Key sama & Hash sama
  S1_IDEMPOTENCY --> S1c_CONFLICT_409 : Key sama & Payload beda
  S1_IDEMPOTENCY --> S2_VALIDATING : Key baru
  S2_VALIDATING --> S2b_REJECTED_422 : Unbalanced / Insufficient
  S2_VALIDATING --> S3_LOCK_AND_HASH : Valid
  S3_LOCK_AND_HASH --> S4_COMMITTED : COMMIT (Append-Only)
  S4_COMMITTED --> S5_OUTBOX : Same TX
  S5_OUTBOX --> S6_DELIVERED : HTTP 2xx
  S5_OUTBOX --> S5b_RETRY : Timeout/5xx
  S5b_RETRY --> S6_DELIVERED : Retry OK
  S5b_RETRY --> S5c_DLQ : >5x gagal
  S5c_DLQ --> S8_SAGA_COMPENSATE : Trigger Saga
  S8_SAGA_COMPENSATE --> S4_COMMITTED : New Reversing Entry
  S6_DELIVERED --> S7_RECONCILED : Match CSV Bank
```

#### Tabel 3.8. Matriks Anomali Finansial & Mekanisme Pertahanan Otomatis

| Anomali / Serangan | Pemicu | Mekanisme Pertahanan | Jaminan Akhir |
| :--- | :--- | :--- | :--- |
| Double Spending | 2–500 request tarik saldo paralel | `SELECT ... FOR UPDATE` + `allow_negative=false` | 0 saldo negatif |
| Deadlock | Transfer silang A→B & B→A paralel | Canonical `ORDER BY account_id ASC` | 0 deadlock (`40P01`) |
| Duplicate Webhook | Burst `Idempotency-Key` identik | Valkey 8 `SETNX` + PG PK + `request_hash` | 200 Replay / 409 Conflict |
| Dual-Write Partial Fail | DB commit sukses, webhook mati | Transactional Outbox + Backoff + DLQ | *At-least-once delivery* |
| Downstream Timeout | Mitra gagal permanen >5x | Saga → *Reversing Entry* baru | Drift = 0 tanpa hapus histori |
| Silent 1-Byte Tamper | Edit langsung via SQL superuser | Trigger + SHA-256 + Merkle RFC 6962 + Ed25519 | 100% terdeteksi + diff `seq_no` |
| Offline Split-State | 2 perangkat input luring paralel | SQLite `opfs-sahpool` + Hybrid CRDT (G-Set+LWW+HLC) + AES-256-GCM | Konvergen identik saat online |

---

### 3.6 Spesifikasi Fitur Lengkap & Desain Frontend (Neutral Paper & Ink — Anti-Slop)

![Arsitektur Frontend & Design System Netral](../design/diagrams/fig3_7_frontend_architecture.png)
*Gambar 3.7. Arsitektur Frontend (Next.js 15 + FSD + Web Worker WASM) dan Token Design System Netral.*

Seluruh lima layar utama dirancang sebagai prototipe **high-fidelity HTML/CSS/SVG runnable** (bukan wireframe) dengan prinsip **Anti-AI-Slop**: tanpa biru elektrik, tanpa gradasi ungu/neon, tanpa *glassmorphism*, tanpa font raksasa, dan tanpa emoji.

![Desain UI Layar 1 — Dashboard Buku Besar](../design/screenshots/ui_01_dashboard.png)
*Gambar 3.8. Desain UI Layar 1 — Dashboard Buku Besar, Arus Kas, & Status Integritas Hash-Chain.*

![Desain UI Layar 2 — Double-Entry Journal Composer](../design/screenshots/ui_02_journal_composer.png)
*Gambar 3.9. Desain UI Layar 2 — Double-Entry Journal Composer, Bagan Akun (CoA), & Kebijakan Reversal-Only.*

![Desain UI Layar 3 — Cryptographic Audit Verifier](../design/screenshots/ui_03_audit_verifier.png)
*Gambar 3.10. Desain UI Layar 3 — Cryptographic Audit Verifier (`.ledgerproof`), Git-Style Diff, & Jalur Merkle.*

![Desain UI Layar 4 — Bank Reconciliation Workbench](../design/screenshots/ui_04_reconciliation.png)
*Gambar 3.11. Desain UI Layar 4 — Bank Reconciliation Workbench (Split-Pane CSV & Jurnal Penyesuaian).*

![Desain UI Layar 5 — Interactive Chaos & Concurrency Lab](../design/screenshots/ui_05_chaos_lab.png)
*Gambar 3.12. Desain UI Layar 5 — Interactive Chaos & Concurrency Lab dengan SSE Live Log Stream.*

#### Tabel 3.9. Katalog Lengkap Fitur Sistem (7 Modul)

| No | Modul | Fitur Utama |
| :-: | :--- | :--- |
| 1 | Core Multi-Currency Ledger | CoA hierarki; *double-entry* multi-ccy ISO 4217; kurs rasional; **Reverse Only** (tanpa Edit/Delete) |
| 2 | Financial Reporting Engine | Neraca, Laba Rugi, Arus Kas, Trial Balance, Buku Besar; ekspor CSV/JSON/PDF; cek cepat $\sum A = \sum L + \sum E$ |
| 3 | Cryptographic Audit Verifier | Dropzone `.ledgerproof`; verifikasi lokal luring via Rust WASM; Merkle path & diff 1-byte merah; sertifikat PDF |
| 4 | Bank Reconciliation Engine | Streaming CSV/JSON; exact + fuzzy matching; split-pane selisih & 1-klik *Adjustment Entry* |
| 5 | Chaos & Concurrency Lab | Slider 10–500 worker, duplicate %, timeout; SSE live telemetry; Zero-Drift Gauge; demo *Tamper 1-Byte* |
| 6 | Local-First Offline PWA | Installable di desktop/HP; SQLite3 WASM/OPFS (`< 5 ms`); indikator status sync; CRDT E2E AES-GCM |
| 7 | Multi-Tenant RBAC & Ops | Role `ADMIN/ACCOUNTANT/AUDITOR`; rotasi kunci Ed25519; DLQ replay UI; halaman metrik & health |

#### Tabel 3.10. Spesifikasi Design System Frontend (Neutral Paper & Ink — Anti-Slop)

| Dimensi | Standar Teknis |
| :--- | :--- |
| Tipografi & Angka | `Segoe UI` / `Inter` + `Consolas` / `JetBrains Mono`; skala normal (`13px` isi, `16px` judul, `19–20px` KPI); `tabular-nums` wajib |
| Palet Neutral Paper & Ink | Canvas `#F7F7F5`, Sidebar `#FBFBFA`, Surface `#FFFFFF`, Border `#E4E4E0`, CTA & Ink `#18181B`. Semantik tenang: `#166534` / `#854D0E` / `#991B1B` |
| Disiplin Anti-Slop | Tanpa biru elektrik, tanpa gradasi ungu/neon, tanpa *glassmorphism*, tanpa font raksasa, tanpa emoji (ikon SVG 1,5 px orisinal) |
| State & Validasi | TanStack Query v5 + Zustand + React Hook Form + Zod live balance checker ($\Delta = 0$) |
| Virtualisasi Tabel | TanStack Virtual — `50.000+` baris @ `60 FPS` |
| Web Vitals & PWA | LCP `< 1,8 s`, INP `< 100 ms`, CLS `< 0,05`, bundle `< 220 KB` gzip, Service Worker precache |
| Aksesibilitas | W3C WCAG 2.1 Level AA (kontras ≥ 4,5:1, shortcut keyboard `N/R/F`, ARIA live regions) |
| Pengujian UI | Vitest + RTL, Playwright E2E (offline/tamper/recon), Lighthouse CI budget |

---

### 3.7 DevOps, CI/CD GitHub Actions, Observability & Lisensi

![Pipeline DevOps CI/CD & Profil RAM Laptop](../design/diagrams/fig3_8_devops_cicd_hardware.png)
*Gambar 3.13. Pipeline DevOps/CI-CD GitHub Actions dan Profil Alokasi RAM Dell Latitude 7390 (16 GB).*

#### Tabel 3.11. Empat Workflow GitHub Actions & Quality Gates

| Workflow | Trigger | Langkah Utama | Quality Gate |
| :--- | :--- | :--- | :--- |
| `ci.yml` | Push & PR | `golangci-lint` + `go test -race` (PG16/Redis7) + `cargo test` + `wasm-pack` + `tsc/Vitest/Playwright` | Coverage ≥ 85%, 0 race, LCP `< 1,8 s` |
| `security-devsecops.yml` | PR & Mingguan | `gitleaks`, `govulncheck`, `cargo-audit`, `pnpm audit`, `Trivy`, `Syft SBOM` | 0 secret bocor, 0 CVE CRITICAL/HIGH |
| `chaos-regression.yml` | PR `main` & Nightly | Ephemeral stack + k6 250 VU + 40% duplicate + 1-byte tamper assertion | Drift = 0, Deadlock = 0, p99 `< 100 ms` |
| `cd-release.yml` | Tag `v*.*.*` | Multi-stage Distroless (`<25 MB`) → GHCR + Cosign → Deploy PWA & API + migrate | `/healthz` 200; auto-rollback bila gagal |

```yaml
# Contoh ringkas .github/workflows/ci.yml (Go Core Job)
jobs:
  go-core:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env: { POSTGRES_PASSWORD: test, POSTGRES_DB: ledger_test }
        ports: ["5432:5432"]
      valkey:
        image: valkey/valkey:8-alpine
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: "1.24", cache-dependency-path: apps/ledger-api/go.sum }
      - run: cd apps/ledger-api && go test -race -coverprofile=cov.out ./...
```

```yaml
# Contoh ringkas profil hemat RAM (.wslconfig: memory=4GB) — Jalankan di E:\workshop\rencana projek\chronoLedgerForger
# Profil 1 (WASM-Only ~0.4 GB): pnpm --filter web-pwa dev
# Profil 2 (Dev-Light ~1.2 GB): docker compose -f deploy/compose/compose.base.yml up -d
# Profil 3 (Full-Obs  ~2.3 GB): docker compose -f deploy/compose/compose.base.yml -f deploy/compose/profile.obs.yml up -d
```

#### Tabel 3.12. Kepatuhan Lisensi Open-Source & Anti-Copyright GitHub

| Komponen / Library | Lisensi | Status | Catatan |
| :--- | :--- | :--- | :--- |
| Go 1.24, `chi`, `pgx/v5`, `sqlc`, `goose` | BSD-3 / MIT | Aman | Notice lisensi via `go.sum` |
| Rust, `sha2`, `ed25519-dalek`, `aes-gcm`, `wasm-bindgen` | MIT / Apache-2.0 / BSD-3 | Aman | Lisensi permisif |
| PostgreSQL 16, SQLite3 WASM (`opfs-sahpool`) | PG / Public Domain | Aman | Bebas redistribusi |
| Valkey 8 | BSD-3-Clause | Aman | Pengganti Redis ≥7.4 (bebas RSALv2/SSPL) |
| Next.js 15, React 19, Serwist, Tailwind, shadcn/ui | MIT | Aman | Ikon Lucide (ISC), font OFL |
| `.ledgerproof`, logo, nama, dataset sintetis | Orisinal | Aman | Generate CSV via script; cek trademark |

---

### 3.8 Skenario Pengujian & Roadmap 12 Minggu

#### Tabel 3.13. Pengujian Fungsional, Konkurensi & Chaos (1–6)

| No | Skenario | Metode Uji | Kriteria Lulus |
| :-: | :--- | :--- | :--- |
| 1 | Invarian Double-Entry & Multi-Ccy | 1.000 jurnal valid + 200 tak seimbang (IDR/USD/EUR) | 100% valid tersimpan; 100% invalid ditolak 422 |
| 2 | Double-Spend Attack | 500 goroutine paralel tarik saldo (cukup 100x) | Tepat 100 sukses, 400 ditolak, saldo akhir = 0 |
| 3 | Cross-Transfer Deadlock | 200 pasang transfer silang A→B & B→A paralel | 0 error deadlock (`40P01`) |
| 4 | Duplicate Webhook & Idempotency | 40% burst key sama + 1 payload beda | Sama → 200 replay; Beda → 409 |
| 5 | Partial Failure & Saga Reversal | Matikan webhook target >5x retry | Masuk DLQ; Saga buat *reversing entry* (drift=0) |
| 6 | Immutability & 1-Byte Tamper | SQL UPDATE/DELETE + ubah 1 byte `.ledgerproof` | DB trigger blokir; WASM deteksi 100% (`<200 ms`) |

#### Tabel 3.14. Pengujian Rekonsiliasi, PWA, Beban, Keamanan & CI/CD (7–12)

| No | Skenario | Metode Uji | Kriteria Lulus |
| :-: | :--- | :--- | :--- |
| 7 | Auto-Reconciliation CSV | 10.000 baris mutasi sintetis berderau | Akurasi auto-match `≥ 99%` |
| 8 | Offline PWA & CRDT Sync | Matikan jaringan; input di 2 perangkat → online | Input `< 5 ms`; merge konvergen identik |
| 9 | Load Benchmark (`k6`) | 0→250 VU selama 3 menit (profil `full-obs`) | `≥ 300 tx/s`, p99 `< 100 ms`, RAM `≤ 2,3 GB` |
| 10 | UI Perf & Virtualisasi | Render 50.000 baris + Lighthouse CI | 60 FPS, LCP `< 1,8 s`, A11y `≥ 95` |
| 11 | Multi-Tenant & DevSecOps | Uji IDOR silang tenant, `Trivy`, `gitleaks` | 100% terblokir RLS, 0 secret, 0 CVE CRIT/HIGH |
| 12 | CI/CD & Auto-Rollback | PR gagal test + `/healthz` gagal saat deploy | Merge diblokir; rollback otomatis berhasil |

#### Tabel 3.15. Roadmap Implementasi 12 Minggu

| Fase | Fokus Utama | Deliverables |
| :--- | :--- | :--- |
| **Fase 1 (Mgg 1–2)** | Fondasi Monorepo, Kontrak, SQL & CI Dasar | Repo `E:\workshop\rencana projek\chronoLedgerForger`, Docker 3 profil (Valkey 8), migrasi `goose` PG16 (16 tabel+RLS+Trigger), OpenAPI 3.1, Golden Crypto Vectors, `ci.yml` |
| **Fase 2 (Mgg 3–4)** | Core Ledger Engine & Reliability | Domain Go 1.24 + `sqlc` + Selinger FX Clearing, ordered lock, Idempotency (Valkey+PG16), Outbox/DLQ, Saga reversal, `-race` test |
| **Fase 3 (Mgg 5–6)** | Kriptografi Rust WASM & `.ledgerproof` | JCS RFC 8785, SHA-256 chain, Merkle RFC 6962 (`0x00`/`0x01`), Ed25519 + rotasi `key_id`, `wasm-pack`, CLI verifier |
| **Fase 4 (Mgg 7–8)** | Frontend Next.js 15, Laporan & Rekonsiliasi | Design system, `LedgerDataSource`, Dashboard, Journal Composer, Reports `/reports`, Audit Dropzone, Split-Pane CSV Recon |
| **Fase 5 (Mgg 9–10)** | Local-First PWA, Hybrid CRDT, Chaos Lab & Ops | Next.js static export + Serwist, SQLite `opfs-sahpool` Worker, Hybrid CRDT (G-Set+LWW+HLC) + AES-256-GCM relay, Chaos Lab SSE, `/settings`, uji HP fisik |
| **Fase 6 (Mgg 11–12)** | DevSecOps, Observability & Rilis | Grafana, k6 benchmark, Trivy/SBOM, CD GHCR+Cloudflare Pages, dokumentasi & demo |

```text
E:\workshop\rencana projek\chronoLedgerForger\
├── apps/
│   ├── web-pwa/          # Next.js 15 static export, Serwist, FSD, opfs-sahpool, Playwright
│   └── ledger-api/       # Go 1.24 Modular Monolith (cmd/, internal/domain|app|adapters)
├── crates/
│   └── ledger-wasm/      # Rust: RFC 8785 JCS, SHA-256 Chain, Merkle RFC 6962, Ed25519, Hybrid CRDT
├── specs/
│   ├── openapi/          # Kontrak OpenAPI 3.1 + RFC 9457 (oapi-codegen & openapi-typescript)
│   └── crypto-vectors/   # Shared Golden Crypto Test Vectors (Go & Rust WASM)
├── docs/
│   ├── prd/              # Master PRD (F01–F24) + 7 PRD per modul
│   ├── adr/              # 6 Architecture Decision Records (ADR-001 s.d. ADR-006)
│   └── *.md              # STATE, TECH_STACK, ARCHITECTURE, DB, API, CRYPTO, TESTING, DEVOPS, ROADMAP
├── design/
│   ├── prototypes/       # Prototipe HTML/CSS high-fidelity + tokens.css
│   ├── screenshots/      # Tangkapan layar UI referensi (ui_01 s.d. ui_05)
│   └── diagrams/         # Salinan diagram arsitektur, ERD, FSM, flowchart & sequence (fig3_*.png)
├── proposal/             # PROPOSAL_v2.1.md & REVISION_NOTES_v2.1.md (DOCX lokal di-ignore)
├── deploy/               # docker/, compose/ (3 profil), observability/
├── db/migrations/        # SQL migrasi PG16 (goose UP/DOWN) + Trigger Immutability + RLS
├── tests/chaos/          # Skrip k6, duplicate webhook suite & generator CSV sintetis
├── AGENTS.md             # Aturan AI Coding Agent
├── .gitignore            # Ignore Go, Rust, Node/Next.js, cache & env
├── LICENSE               # MIT License
└── README.md             # Dokumentasi arsitektur, quickstart 3 profil & atribusi
```

---

## DAFTAR PUSTAKA

- `[1]` A. Sangster, "The Genesis of Double Entry Bookkeeping," *The Accounting Review*, vol. 91, no. 1, pp. 299–315, 2016.
- `[2]` M. Kleppmann, *Designing Data-Intensive Applications*. O'Reilly Media, 2017.
- `[3]` J. Gray and A. Reuter, *Transaction Processing: Concepts and Techniques*. Morgan Kaufmann, 1993.
- `[4]` P. Helland, "Immutability Changes Everything," in *Proc. CIDR*, 2015.
- `[5]` M. Fowler, *Patterns of Enterprise Application Architecture*. Addison-Wesley, 2002.
- `[6]` M. Kleppmann et al., "Local-First Software: You Own Your Data, in spite of the Cloud," in *Proc. ACM SIGPLAN Onward!*, 2019, pp. 154–178.
- `[7]` S. A. Crosby and D. S. Wallach, "Efficient Data Structures for Tamper-Evident Logging," in *Proc. USENIX Security*, 2009, pp. 317–334.
- `[8]` R. C. Merkle, "A Digital Signature Based on a Conventional Encryption Function," *CRYPTO '87*, LNCS 293, pp. 369–378, 1988.
- `[9]` A. Rundgren, B. Jordan, and S. Erdtman, "JSON Canonicalization Scheme (JCS)," IETF RFC 8785, 2020.
- `[10]` S. Josefsson and I. Liusvaara, "Edwards-Curve Digital Signature Algorithm (EdDSA)," IETF RFC 8032, 2017.
- `[11]` NIST, "Secure Hash Standard (SHS)," FIPS PUB 180-4, 2015.
- `[12]` M. Shapiro et al., "Conflict-Free Replicated Data Types," in *Proc. SSS*, 2011, pp. 386–400.
- `[13]` PostgreSQL Global Development Group, "PostgreSQL 16 Documentation: Concurrency Control & RLS," 2024.
- `[14]` S. Dalal and J. Rao, "The Idempotency-Key HTTP Header Field," IETF Internet-Draft, 2024.
- `[15]` C. Richardson, *Microservices Patterns*. Manning Publications, 2018.
- `[16]` H. Garcia-Molina and K. Salem, "Sagas," in *Proc. ACM SIGMOD*, 1987, pp. 249–259.
- `[17]` S. S. Kulkarni et al., "Logical Physical Clocks and Consistent Snapshots," SUNY Buffalo Tech. Rep. 2014-04, 2014.
- `[18]` ISO, "ISO 4217: Codes for the Representation of Currencies," 2015.
- `[19]` W3C, "Web Content Accessibility Guidelines (WCAG) 2.1," 2018.
- `[20]` OWASP Foundation, "Application Security Verification Standard (ASVS) v4.0.3," 2021.
- `[21]` CNCF, "OpenTelemetry Specification," v1.x, 2024. https://opentelemetry.io/docs/specs/otel/
- `[22]` M. Nottingham, E. Wilde, and S. Dalal, "Problem Details for HTTP APIs," IETF RFC 9457, 2023.
- `[23]` K. Davis, B. Peabody, and P. Leach, "Universally Unique IDentifiers (UUIDs) — UUIDv7," IETF RFC 9562, 2024.
- `[24]` A. Basiri et al., "Chaos Engineering," *IEEE Software*, vol. 33, no. 3, pp. 35–41, 2016.
- `[25]` A. Cockburn, "Hexagonal Architecture (Ports and Adapters)," 2005. https://alistair.cockburn.us/hexagonal-architecture/
- `[26]` SQLite Consortium, "SQLite3 WebAssembly & OPFS Persistence," 2024. https://sqlite.org/wasm/
