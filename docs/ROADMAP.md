# Roadmap Implementasi 12 Minggu — ChronoLedger / LedgerForge (v2.1)

| Fase | Minggu | Fokus Utama | Deliverables Utama | Definition of Done (DoD) |
| :--- | :---: | :--- | :--- | :--- |
| **Fase 0** *(Selesai)* | Pra-Mgg 1 | Penataan Repo, PRD v2.1, Arsitektur & ADR | Struktur folder rapi, `AGENTS.md`, `docs/*`, `docs/prd/00..07`, `docs/adr/001..006`, proposal v2.1 | Seluruh dokumen konsisten & 0 broken link |
| **Fase 1** | Mgg 1–2 | Fondasi Monorepo, Kontrak, SQL & CI Dasar | Pasang Go 1.24 / Rust / Docker di `E:`, `specs/openapi/openapi.yaml`, `specs/crypto-vectors/`, migrasi `goose` PG16 (16 tabel + Trigger + RLS), `compose.base.yml` (Valkey 8), `ci.yml` | Stack `dev-light` menyala ≤ 1,2 GB RAM; `goose up/down` bersih; `ci.yml` hijau |
| **Fase 2** | Mgg 3–4 | Core Ledger Engine & Distributed Reliability | Domain Go (`money`, `ledger` + Selinger FX), `sqlc`, `ordered lock`, `Idempotency-Key` (Valkey + PG16), Outbox `SKIP LOCKED`/DLQ, Saga reversal, Auth Argon2id/JWT EdDSA | `go test -race` lulus; uji 500 goroutine double-spend = 0 drift, 0 deadlock |
| **Fase 3** | Mgg 5–6 | Kriptografi Rust WASM & `.ledgerproof` | RFC 8785 JCS, SHA-256 Chain, Merkle **RFC 6962** (`0x00`/`0x01`), Ed25519 + rotasi `key_id`, `wasm-pack`, CLI `ledgerproof-verify` | Golden Crypto Vectors identik 100% di Go & Rust; 10.000 entri verify `< 200 ms` |
| **Fase 4** | Mgg 7–8 | Frontend Next.js 15, Laporan & Rekonsiliasi | Design system *Neutral Paper & Ink*, `LedgerDataSource`, Dashboard `/`, Journal `/journal`, Reports `/reports` (virtual 50k), Verifier `/audit`, Split-Pane Recon `/reconciliation` | Akurasi auto-match ≥ 99%; LCP `< 1,8 s`; A11y ≥ 95; 60 FPS tabel |
| **Fase 5** | Mgg 9–10 | Local-First PWA, Hybrid CRDT, Chaos Lab & Ops | Next.js static export + Serwist, SQLite `opfs-sahpool` Worker, Hybrid CRDT (G-Set+LWW+HLC) + AES-256-GCM relay, Chaos Lab SSE `/chaos-lab`, `/settings` (RBAC, Key Rotation, DLQ), uji HP fisik | Mode `wasm-only` 100% offline (`< 5 ms`); sync 2 perangkat konvergen; Chaos Lab lulus |
| **Fase 6** | Mgg 11–12 | Observability, DevSecOps, Benchmark & Rilis | Profil `full-obs` (OTel/Prometheus/Grafana), `k6` 250 VU, `Trivy`/`Syft SBOM`/`gitleaks`, CD Distroless + auto-rollback, demo video/GIF & dokumentasi final | 12/12 skenario uji lulus; 0 CVE CRIT/HIGH; siap publikasi portofolio GitHub |

---

## Urutan Dependensi Kritis
```text
specs/openapi + specs/crypto-vectors + db/migrations
   ├──► apps/ledger-api (Core Ledger → Outbox/Saga → Recon/Reports → Chaos/Sync)
   └──► crates/ledger-wasm (JCS → Chain → Merkle RFC 6962 → Ed25519 → Hybrid CRDT)
           └──► apps/web-pwa (LedgerDataSource → 7 Layar UI → Serwist OPFS PWA → Playwright)
```
