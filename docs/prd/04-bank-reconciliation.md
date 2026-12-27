# PRD Modul 4 — Bank Reconciliation Engine

- **Kode Fitur:** `F13`, `F14`, `F15`
- **Prioritas:** Must-Have
- **Route UI:** `/reconciliation` | **Referensi Desain:** [`design/prototypes/04-reconciliation.html`](../../design/prototypes/04-reconciliation.html)

---

## 1. Tujuan & Masalah yang Diselesaikan
Memangkas pekerjaan manual mencocokkan ratusan hingga ribuan baris mutasi rekening bank / *settlement* payment gateway (CSV/JSON) terhadap buku besar internal, sekaligus menangani selisih biaya admin/MDR gateway melalui **Adjustment Entry *append-only*** tanpa mengubah transaksi bruto asli.

## 2. User Stories
- **US-4.1:** Sebagai `ACCOUNTANT`, saya ingin mengunggah berkas CSV atau JSON mutasi bank dan langsung melihat progres bar persentase cocok otomatis, selisih *fee*, dan belum tercatat.
- **US-4.2:** Sebagai `ACCOUNTANT`, saya ingin mengklik satu baris mutasi yang bermasalah pada panel kiri untuk melihat kandidat entri buku besar terbaik beserta **skor kecocokan (%)** di panel kanan.
- **US-4.3:** Sebagai `ACCOUNTANT`, saya ingin menerbitkan **Jurnal Penyesuaian Biaya Bank** dalam 1 klik untuk selisih biaya admin/MDR tanpa merusak integritas entri asli.

## 3. Kebutuhan Fungsional & Kriteria Terima

| ID | Kebutuhan Fungsional | Kriteria Terima (Terukur) |
| :--- | :--- | :--- |
| **F13** | Unggah & streaming parser mutasi bank CSV/JSON (`multipart/form-data` di server; lokal di browser pada `wasm-only`) | Mendukung 10.000 baris mutasi tanpa *out-of-memory*; menghitung `file_sha256` untuk mencegah unggah batch duplikat; mendukung *column mapping* sederhana |
| **F14** | Mesin pencocokan otomatis **Exact + Fuzzy Matching** | Tahap 1 (*Exact*): nominal persis + `ref_no` cocok + tanggal ±0 hari (`match_score = 100`). Tahap 2 (*Fuzzy*): toleransi tanggal ±3 hari, kemiripan teks referensi/deskripsi (Levenshtein/Jaro-Winkler atau token Jaccard), dan deteksi *fee diff* (toleransi biaya gateway/MDR). Akurasi **`≥ 99%`** pada dataset sintetis berderau |
| **F15** | *Split-Pane Workbench* + 1-Klik *Adjustment Entry* | Tab filter (`Semua Mutasi`, `Perlu Tinjauan`, `Cocok Otomatis`, `Disesuaikan`); panel kanan menampilkan kandidat berperingkat skor + kartu usulan jurnal penyesuaian; klik *Posting Penyesuaian* membuat `ADJUSTMENT` entry *append-only* tervalidasi `Idempotency-Key` |

## 4. Alur Pencocokan & Penyesuaian

```mermaid
flowchart LR
  A["Unggah CSV/JSON Mutasi Bank"] --> B["Streaming Parse + Hitung SHA-256 Batch"]
  B --> C["Pass 1: Exact Match (ref + amount + date)"]
  C --> D["Pass 2: Fuzzy Match (date ±3h, token ref, deteksi fee)"]
  D --> E{"Klasifikasi Item"}
  E -- Exact/High --> F["EXACT (badge hijau)"]
  E -- Selisih Fee --> G["FEE_DIFF (badge kuning) → Usulan Beban Admin Bank"]
  E -- Tidak Ada Kandidat --> H["UNMATCHED (badge merah) → Manual Match / Buat Jurnal"]
  G & H --> I["1-Klik Adjustment Entry (Append-Only, Idempotent)"]
```

## 5. Kasus Tepi (*Edge Cases*)
- **Unggah file CSV yang sama dua kali:** Dicegah lewat pemeriksaan `file_sha256` pada `recon_batches` (peringatan HTTP `409`).
- **Format angka / tanggal bank beragam:** Mendukung format Indonesia (`1.250.000,00`, `21/12/2026`) maupun ISO (`1250000.00`, `2026-12-21`) serta karakter BOM UTF-8.
- **Banyak-ke-satu (1 settlement = N invoice bruto − fee):** Ditandai sebagai `FEE_DIFF` dengan saran pemecahan/penyesuaian akun `5210 Beban Admin Bank`.
- **Mode `wasm-only`:** Streaming parser dan skor *fuzzy* berjalan di Web Worker lokal sehingga data rekening bank pengguna tidak pernah meninggalkan perangkat.
