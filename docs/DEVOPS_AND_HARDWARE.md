# DevOps, CI/CD & Optimasi Hardware — ChronoLedger / LedgerForge (v2.1)

---

## 1. Profil Hardware & Strategi Optimasi (Dell Latitude 7390)

| Komponen | Spesifikasi Terverifikasi | Batasan | Strategi Wajib |
| :--- | :--- | :--- | :--- |
| **CPU** | Intel Core i7-8650U (4C/8T) | *Thermal throttling* bila kompilasi paralel ekstrem | Binary Go/Rust native; CI berat & `k6` regresi dijalankan di GitHub Actions |
| **RAM** | 16 GB DDR4 | OS + IDE + Browser ≈ 5 GB | Batasi `.wslconfig` `memory=4GB`; gunakan 3 profil Compose (0,4 / 1,2 / 2,3 GB) |
| **GPU** | Intel UHD Graphics 620 (iGPU) | Tanpa CUDA/VRAM dedicated | 0 ketergantungan GPU/AI |
| **Storage** | `C:` ~67,7 GB kosong \| `E:` ~55 GB kosong | Cache Docker/Rust/pnpm rawan memenuhi `C:` | Arahkan **seluruh** repo, volume Docker, & cache toolchain ke drive **`E:`** |
| **Mobile Test** | HP fisik via Wi-Fi / USB | Android Emulator boros 3–4 GB RAM | Uji instalasi PWA langsung di browser HP fisik (tanpa emulator) |

### Konfigurasi `.wslconfig` (`%UserProfile%\.wslconfig`)
```ini
[wsl2]
memory=4GB
processors=4
swap=2GB
```

### Environment Variables Cache di Drive `E:` (PowerShell User Scope)
```powershell
setx GOPATH "E:\dev-cache\go"
setx GOCACHE "E:\dev-cache\go-build"
setx CARGO_HOME "E:\dev-cache\cargo"
setx CARGO_TARGET_DIR "E:\dev-cache\cargo-target"
setx PNPM_HOME "E:\dev-cache\pnpm"
pnpm config set store-dir "E:\dev-cache\pnpm-store"
```

---

## 2. Tiga Profil Docker Compose

| Profil | Layanan Aktif | Estimasi RAM | Perintah |
| :--- | :--- | :--- | :--- |
| **`wasm-only`** | Next.js 15 Dev/Static + SQLite WASM + Rust WASM (tanpa Docker) | **~0,35–0,4 GB** | `pnpm --filter web-pwa dev` |
| **`dev-light`** *(harian)* | Go API (`~120 MB`) + PG16 (`shared_buffers=256MB`, `~400 MB`) + Valkey 8 (`~70 MB`) + Caddy 2 (`~40 MB`) + Web | **~1,0–1,2 GB** | `docker compose -f deploy/compose/compose.base.yml up -d` |
| **`full-obs`** *(benchmark)* | Semua layanan `dev-light` + OTel Collector + Prometheus + Grafana + k6 CLI | **~2,1–2,3 GB** | `docker compose -f deploy/compose/compose.base.yml -f deploy/compose/profile.obs.yml up -d` |

---

## 3. Empat Workflow GitHub Actions (`.github/workflows/`)

| Workflow | Trigger | Langkah Utama | Quality Gate |
| :--- | :--- | :--- | :--- |
| **`ci.yml`** | Push & PR | `golangci-lint`, `sqlc vet`, `go test -race` (PG16 + Valkey 8), Golden Crypto Vectors (Go & Rust), `cargo test`, `wasm-pack build`, `tsc`, `Vitest`, `Playwright`, `Lighthouse CI` | Coverage ≥ 85%, 0 race, 0 drift vektor kripto, LCP `< 1,8 s` |
| **`security-devsecops.yml`** | PR & Mingguan | `gitleaks`, `govulncheck`, `cargo-audit`, `pnpm audit`, `Trivy` container scan, `Syft` SBOM | 0 secret bocor, 0 CVE CRITICAL/HIGH |
| **`chaos-regression.yml`** | PR `main` & Nightly | Ephemeral Compose + `k6` 250 VU + 40% duplicate webhook + tamper 1-byte assertion | Drift = 0, Deadlock = 0, p99 `< 100 ms` |
| **`cd-release.yml`** | Tag `v*.*.*` | Multi-stage **Distroless** (`< 25 MB`) → GHCR + Cosign signing → Deploy API & Static PWA (Cloudflare Pages / Caddy) + `goose up` | `/healthz` 200; auto-rollback bila gagal |

---

## 4. Rencana Deployment Portofolio (Gratis / Low-Cost)

- **Static PWA (`apps/web-pwa/out/`):** Cloudflare Pages atau GitHub Pages (dengan mode `wasm-only` langsung bisa dicoba *reviewer* tanpa backend!).
- **Backend Demo (`apps/ledger-api/`):** Container Distroless di VPS kecil / Fly.io / Render (opsional) dengan flag `ENABLE_CHAOS_LAB=true` hanya pada tenant sandbox ber-*rate limit* ketat.
- **CLI Verifier (`ledgerproof-verify`):** Dirilis sebagai binary lintas-platform (Windows/Linux/macOS) di halaman GitHub Releases.
