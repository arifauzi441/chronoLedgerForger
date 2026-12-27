# PRD Modul 2 — Dashboard & Laporan Keuangan (`/reports`)

- **Kode Fitur:** `F06`, `F07`, `F08`
- **Prioritas:** Must-Have
- **Route UI:** `/` (Dashboard) & `/reports` (Laporan Keuangan & Buku Besar)
- **Referensi Desain:** [`design/prototypes/01-dashboard.html`](../../design/prototypes/01-dashboard.html) *(untuk `/`)*

---

## 1. Tujuan & Masalah yang Diselesaikan
Menyajikan visibilitas finansial real-time yang **dapat diaudit langsung** (terhubung ke status integritas Hash-Chain & Checkpoint), serta menyediakan laporan akuntansi formal yang mampu menampilkan **50.000+ baris Buku Besar secara mulus (`60 FPS`)** tanpa membekukan browser.

## 2. User Stories
- **US-2.1:** Sebagai `ADMIN`, saya ingin membuka Dashboard `/` dan langsung melihat Saldo Kas & Bank gabungan, Arus Kas Bersih periode berjalan, status Integritas Rantai Hash, Balance Drift (`Rp 0`), serta ringkasan Checkpoint & Antrean Outbox.
- **US-2.2:** Sebagai `ACCOUNTANT` / `AUDITOR`, saya ingin membuka `/reports` untuk melihat **Neraca Saldo**, **Neraca**, **Laba Rugi**, dan **Arus Kas** berdasarkan filter rentang tanggal/mata uang.
- **US-2.3:** Sebagai `AUDITOR`, saya ingin menelusuri **Buku Besar** berisi 50.000+ baris secara cepat dengan filter akun, referensi, atau `seq_no`, lalu mengekspornya ke CSV, JSON, atau PDF.

## 3. Kebutuhan Fungsional & Kriteria Terima

| ID | Kebutuhan Fungsional | Kriteria Terima (Terukur) |
| :--- | :--- | :--- |
| **F06** | Dashboard `/` (4 *metric strip*, grafik arus kas harian, panel checkpoint & sync, tabel entri terbaru) | Seluruh angka `tabular-nums`; status drift merah otomatis bila ≠ 0; klik "Ekspor .ledgerproof" mengunduh bundel aktif; klik baris entri membuka detail hash & tautan reversal |
| **F07** | Laporan Keuangan `/reports`: *Trial Balance*, *Balance Sheet*, *Income Statement*, *Cash Flow* | Menampilkan indikator cek cepat persamaan akuntansi $\sum A = \sum L + \sum E$ (hijau `Seimbang` atau merah dengan nominal selisih); konsisten lintas mata uang (filter `currency` atau konversi ke `base_currency` memakai `fx_rates`) |
| **F08** | Buku Besar (*General Ledger*) berkecepatan tinggi + Ekspor | Memakai **TanStack Virtual v3** + cursor pagination; render **50.000 baris @ `60 FPS`**; pencarian responsif `< 150 ms`; ekspor **CSV / JSON / PDF (print stylesheet bersih)** tetap menjaga presisi nominal minor-unit |

## 4. Rancangan Tata Letak Layar `/reports` (Neutral Paper & Ink)
Mengikuti token visual `design/prototypes/tokens.css`:
- **Header:** Judul `Laporan Keuangan`, pemilih periode (`date range`), pemilih mata uang, tombol `Ekspor CSV/JSON` & `Cetak PDF`.
- **Tab Bar:** `Neraca Saldo` · `Neraca` · `Laba Rugi` · `Arus Kas` · `Buku Besar (50k)`.
- **Strip Verifikasi Persamaan:** Menampilkan `Total Aset`, `Total Liabilitas + Ekuitas`, `Selisih: Rp 0`, dan `Checkpoint Referensi: #412`.
- **Area Tabel:** Hierarki akun indentasi rapi (Grup 1000–5000), baris total bergaris bawah ganda tipis, angka rata kanan `tabular-nums`, dan sticky header saat scroll virtual.

## 5. Kasus Tepi (*Edge Cases*)
- **Empty State (Tenant baru tanpa transaksi):** Menampilkan ilustrasi monokrom garis tipis dan tombol cepat *"Catat Entri Jurnal Pertama"* / *"Muat Data Demo Sintetis"*.
- **Multi-Currency tanpa kurs pada tanggal laporan:** Menandai baris dengan badge `Kurs tidak tersedia` dan tidak diam-diam mengonversi menjadi `0`.
- **Entri Reversal:** Entri `Reversed` dan `Reversal` tetap tampil pada Buku Besar dengan badge status jelas dan tautan silang (`#1425 ↔ #1426`).
- **Offline Mode (`wasm-only`):** Seluruh query agregasi dijalankan lokal terhadap `balance_snapshots` & `journal_postings` di SQLite WASM Worker tanpa memblokir main thread.
- **Performa Bundle:** Komponen grafik `Recharts` di-*lazy load* agar bundle awal `/` tetap `< 220 KB` gzip dan LCP `< 1,8 s`.
