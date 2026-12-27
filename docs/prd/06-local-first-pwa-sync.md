# PRD Modul 6 — Local-First Offline PWA & Hybrid CRDT Sync

- **Kode Fitur:** `F19`, `F20`, `F21`
- **Prioritas:** Must-Have
- **Route UI:** Lintas seluruh layar (indikator sync di *sidebar footer* + konfigurasi perangkat di `/settings`)
- **Spesifikasi Teknis:** [`../CRYPTO_SPEC.md`](../CRYPTO_SPEC.md) | **ADR:** `ADR-004`, `ADR-005`

---

## 1. Tujuan & Masalah yang Diselesaikan
Memastikan pengguna UMKM, koperasi, atau bendahara tetap dapat membuka aplikasi, mencatat jurnal *double-entry*, melihat saldo/laporan, merekonsiliasi CSV, dan memverifikasi `.ledgerproof` **100% tanpa internet** (latensi lokal `< 5 ms`) di laptop maupun HP fisik — serta melakukan sinkronisasi bebas konflik dan terenkripsi *end-to-end* saat kembali daring.

## 2. User Stories
- **US-6.1:** Sebagai pengguna, saya ingin menginstal ChronoLedger sebagai **PWA** di desktop atau HP fisik dan tetap membukanya dalam mode pesawat (*airplane mode*).
- **US-6.2:** Sebagai pengguna tanpa backend/Docker, saya ingin langsung mencoba aplikasi dalam mode **`wasm-only`** menggunakan database lokal di browser.
- **US-6.3:** Sebagai bendahara dengan 2 perangkat (laptop + HP), saya ingin mencatat transaksi secara luring di kedua perangkat secara bersamaan, lalu ketika kembali online seluruh data menyatu **tanpa transaksi yang hilang atau tertimpa**.
- **US-6.4:** Sebagai pengguna yang peduli privasi, saya ingin data sinkronisasi saya dienkripsi **AES-256-GCM** di perangkat sebelum dikirim ke server relay.

## 3. Kebutuhan Fungsional & Kriteria Terima

| ID | Kebutuhan Fungsional | Kriteria Terima (Terukur) |
| :--- | :--- | :--- |
| **F19** | Installable PWA (`Next.js 15 static export` + `Serwist`) & SQLite3 WASM **`opfs-sahpool` VFS** | Manifest PWA lengkap + ikon orisinal; semua rute & `.wasm` di-*precache*; bekerja **tanpa** header COOP/COEP `SharedArrayBuffer`; fallback otomatis ke **IndexedDB** bila OPFS tidak tersedia; latensi insert/read lokal **`< 5 ms`** |
| **F20** | Arsitektur Dual-Mode **`LedgerDataSource`** | Pergantian bersih antara `LocalSQLiteAdapter` (`wasm-only`) dan `RemoteHttpAdapter` + antrean offline (`hybrid-server`) tanpa mengubah komponen UI; status footer jujur menampilkan `LOCAL_ONLY`, `QUEUED (n)`, `SYNCED`, atau `ANCHORED` |
| **F21** | **Hybrid CRDT (`G-Set` + `LWW-Map`) + HLC** + Per-Device Hash-Chain + E2E **AES-256-GCM** | Entri jurnal/posting disinkronkan via **G-Set** (*grow-only union*, 0 overwrite) + rantai hash lokal per perangkat bertanda tangan Ed25519 perangkat; metadata mutabel disinkronkan via **LWW-Map** berurut HLC `(physical_ms, logical_counter, device_id)`; delta terenkripsi AES-256-GCM + nonce unik 96-bit sebelum dikirim ke `/api/v1/sync/deltas` |

## 4. Alur Offline-to-Online Sync

```mermaid
sequenceDiagram
  participant D1 as Perangkat A (Offline)
  participant D2 as Perangkat B (Offline)
  participant S as Zero-Knowledge Sync Relay (Go + PG16)
  D1->>D1: Input jurnal → SQLite opfs-sahpool (<5 ms) + Local Chain + Sig Ed25519
  D2->>D2: Input jurnal & edit nama CoA → SQLite + HLC
  Note over D1,D2: Kembali Daring
  D1->>S: Push AES-256-GCM(LEDGER_GSET + META_LWW)
  D2->>S: Push AES-256-GCM(LEDGER_GSET + META_LWW)
  D1->>S: Pull deltas since_seq
  D2->>S: Pull deltas since_seq
  D1->>D1: Decrypt → Verify Device Sig → Union G-Set + Merge LWW(HLC)
  D2->>D2: Decrypt → Verify Device Sig → Union G-Set + Merge LWW(HLC)
  Note over D1,D2: Status akhir D1 & D2 identik 100% + Siap Anchor Merkle Checkpoint
```

## 5. Kasus Tepi (*Edge Cases*)
- **Jam perangkat meleset (*clock skew*):** Komponen *logical counter* dan `device_id` pada HLC menjaga urutan kausal tetap deterministik meski jam sistem berbeda.
- **Passphrase enkripsi E2E berbeda antar perangkat:** Dekripsi AES-256-GCM gagal secara aman (*auth tag error*) dan UI menampilkan instruksi untuk memverifikasi kunci sinkronisasi tenant — data lokal tidak rusak.
- **Mode *Private/Incognito* browser membatasi OPFS:** Fallback otomatis ke IndexedDB dengan banner informasi halus *"Penyimpanan sementara aktif — ekspor cadangan `.ledgerproof`/SQLite secara berkala"*.
- **Pengujian HP Fisik:** Diuji langsung melalui browser Chrome/Safari di HP fisik (tanpa Android Emulator) via HTTPS lokal/tunnel Cloudflare Pages.
- **Multi-Tab pada Origin Sama:** Dikoordinasikan agar hanya 1 tab/worker aktif memegang handle `opfs-sahpool` (Web Locks API) untuk mencegah error *file locked*.
