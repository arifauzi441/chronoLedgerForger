# ADR-005: SQLite3 WASM `opfs-sahpool` VFS + Next.js 15 Static Export + Serwist + `LedgerDataSource`

- **Status:** Accepted (v2.1)
- **Tanggal:** 2026-12-27

## Konteks
1. VFS OPFS standar SQLite3 WASM memerlukan `SharedArrayBuffer`, yang memaksa server mengirim header ketat `COOP: same-origin` dan `COEP: require-corp`. Header ini sering gagal di beberapa hosting statis atau memblokir sub-resource eksternal.
2. Next.js default berfokus pada SSR/Node server, sehingga tidak otomatis berjalan penuh secara luring sebagai PWA.
3. UI harus berjalan mulus baik dalam mode **`wasm-only`** (tanpa server) maupun **`hybrid-server`** (Go API + PG16).

## Keputusan
1. Gunakan **`opfs-sahpool` VFS** dari SQLite3 WASM di dalam Dedicated Web Worker (persisten & ACID `< 5 ms` **tanpa** membutuhkan `SharedArrayBuffer` / header COOP/COEP). Sediakan fallback otomatis ke **IndexedDB** untuk browser yang tidak mendukung OPFS.
2. Konfigurasikan Next.js 15 dengan **`output: 'export'`** dipadukan **Serwist** (Service Worker precache *app shell*, rute statis, dan `.wasm`) agar 100% aplikasi dapat dibuka dan digunakan luring.
3. Bungkus seluruh akses data UI di balik antarmuka **`LedgerDataSource`** dengan dua implementasi: `LocalSQLiteAdapter` dan `RemoteHttpAdapter`.

## Alternatif yang Ditolak
- **`opfs` default dengan `SharedArrayBuffer`:** Rapuh terhadap konfigurasi header hosting dan membatasi portabilitas deployment.
- **Next.js SSR tanpa static export:** Gagal berjalan murni luring pada mode `wasm-only`.
- **Menulis dua codebase frontend terpisah:** Duplikasi logika UI dan sulit dirawat.

## Konsekuensi & Mitigasi
- **Positif:** Deployment statis sangat mudah (Cloudflare Pages / GitHub Pages), mode demo `wasm-only` langsung aktif tanpa backend, dan latensi lokal `< 5 ms`.
- **Negatif:** `opfs-sahpool` hanya memperbolehkan satu koneksi aktif per tab/origin pada pool handle; ditangani dengan menempatkan seluruh operasi DB pada satu *Dedicated Web Worker* terkoordinasi.
