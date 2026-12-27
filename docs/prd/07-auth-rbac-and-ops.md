# PRD Modul 7 — Multi-Tenant Auth, RBAC, Key Management & Ops (`/settings`)

- **Kode Fitur:** `F22`, `F23`, `F24`
- **Prioritas:** Must-Have (F22–F23), Should-Have (F24)
- **Route UI:** `/settings` *(spesifikasi lengkap untuk layar ke-7)*

---

## 1. Tujuan & Masalah yang Diselesaikan
Menyediakan kontrol akses produksi (*defense-in-depth*), isolasi data antar-organisasi (*multi-tenant*), manajemen siklus hidup kunci kriptografi Ed25519, serta visibilitas operasional atas antrean *Outbox / Dead-Letter Queue (DLQ)* dan kesehatan layanan dalam satu layar pengaturan yang ringkas dan tenang.

## 2. User Stories
- **US-7.1:** Sebagai pengguna, saya ingin login dengan aman dan sesi saya terlindungi oleh JWT berumur pendek + rotasi refresh token otomatis.
- **US-7.2:** Sebagai `ADMIN`, saya ingin mengelola anggota tim dan perannya (`ADMIN`, `ACCOUNTANT`, `AUDITOR`) di tenant saya tanpa pernah dapat mengakses data tenant lain.
- **US-7.3:** Sebagai `ADMIN`, saya ingin melakukan **rotasi kunci penandatangan Ed25519** secara berkala dengan tetap mempertahankan verifikasi valid untuk semua checkpoint lama.
- **US-7.4:** Sebagai `ADMIN`, saya ingin melihat daftar event gagal di **Outbox DLQ** dan memilih untuk memutar ulang (*replay*) atau memicu **Saga Reversal** manual.

## 3. Kebutuhan Fungsional & Kriteria Terima

| ID | Kebutuhan Fungsional | Kriteria Terima (Terukur) |
| :--- | :--- | :--- |
| **F22** | Auth Argon2id + JWT EdDSA + Refresh Token Rotation + Isolasi RLS | Password di-hash Argon2id; JWT aktif 15 menit; refresh cookie `HttpOnly`/`SameSite=Strict`; deteksi *token reuse* mencabut seluruh sesi terkait; uji IDOR lintas tenant 100% terblokir middleware + **PostgreSQL RLS** (`SET LOCAL app.tenant_id`) |
| **F23** | Halaman `/settings`: Tab `Profil & Sesi`, `Tim & RBAC`, `Kunci Ed25519` | `ADMIN` dapat menambah user & mengubah peran (`ADMIN`/`ACCOUNTANT`/`AUDITOR`); `AUDITOR` otomatis ditolak (`403`) pada endpoint mutasi; rotasi kunci membuat `key_id` baru berstatus `ACTIVE` dan mengubah kunci lama menjadi `RETIRED` (tetap tampil `pubkey_hex`) |
| **F24** | Tab `Outbox & DLQ`, `Sinkronisasi & Perangkat`, `Status Sistem` | Menampilkan antrean event `PENDING`/`DLQ` lengkap dengan jumlah retry & `last_error`; tombol *Replay* & *Trigger Saga Reversal* idempoten; kartu status `/readyz` (PostgreSQL 16, Valkey 8, versi WASM, mode aktif `wasm-only`/`hybrid-server`) |

## 4. Matriks Otorisasi Ringkas

| Kemampuan | `ADMIN` | `ACCOUNTANT` | `AUDITOR` |
| :--- | :---: | :---: | :---: |
| Lihat Dashboard, Laporan & Buku Besar | ✅ | ✅ | ✅ |
| Ekspor & Verifikasi `.ledgerproof` | ✅ | ✅ | ✅ |
| Kelola CoA, Posting & Reverse Jurnal | ✅ | ✅ | ❌ |
| Unggah CSV & Posting Adjustment Rekonsiliasi | ✅ | ✅ | ❌ |
| Sinkronisasi Hybrid CRDT Push | ✅ | ✅ | ❌ (pull saja) |
| Kelola User/RBAC, Rotasi Kunci & DLQ Replay | ✅ | ❌ | ❌ |
| Jalankan Chaos Lab (sandbox `tenant_chaos_lab`) | ✅ | ❌ | ❌ |

## 5. Kasus Tepi (*Edge Cases*)
- **Menghapus/menurunkan peran `ADMIN` terakhir di tenant:** Ditolak HTTP `409 Conflict` agar tenant tidak pernah terkunci tanpa administrator.
- **Mode `wasm-only`:** Tab `Tim & RBAC` dan `Outbox & DLQ` dinonaktifkan dengan penjelasan ringan (*"Tersedia pada mode `hybrid-server`"*); tab `Kunci Ed25519` lokal dan `Cadangan & Mode Data` tetap aktif sepenuhnya.
- **Brute-force login:** Rate limit per-IP + per-email via Valkey 8 (mengembalikan HTTP `429 Too Many Requests` + `Retry-After`).
- **Standar Keamanan:** Zero secret/private key pernah dikirim ke browser atau dicatat di `slog` log produksi.
