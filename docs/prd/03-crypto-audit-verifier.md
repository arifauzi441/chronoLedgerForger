# PRD Modul 3 — Cryptographic Audit Verifier (`.ledgerproof`)

- **Kode Fitur:** `F09`, `F10`, `F11`, `F12`
- **Prioritas:** Must-Have (F09–F11), Should-Have (F12)
- **Route UI:** `/audit` | **Referensi Desain:** [`design/prototypes/03-audit-verifier.html`](../../design/prototypes/03-audit-verifier.html)
- **Spesifikasi Teknis:** [`../CRYPTO_SPEC.md`](../CRYPTO_SPEC.md) | **ADR:** `ADR-006`

---

## 1. Tujuan & Masalah yang Diselesaikan
Memberikan bukti matematis **tamper-evident** atas integritas pembukuan tanpa konsensus blockchain berat. Auditor eksternal dapat memverifikasi keutuhan ribuan entri transaksi secara **100% luring** langsung di browser (Rust WASM) atau terminal (CLI), dan langsung melihat **field serta byte mana yang berubah** bila terjadi manipulasi.

## 2. User Stories
- **US-3.1:** Sebagai `ADMIN` / `ACCOUNTANT`, saya ingin menutup periode transaksi menjadi **Merkle Checkpoint** yang ditandatangani Ed25519 dan mengekspornya sebagai file `.ledgerproof`.
- **US-3.2:** Sebagai `AUDITOR`, saya ingin mengunggah (*drag-and-drop*) file `.ledgerproof` ke halaman `/audit` **tanpa internet/server** dan mendapatkan hasil verifikasi dalam `< 200 ms` untuk 10.000 entri.
- **US-3.3:** Sebagai `AUDITOR`, ketika file/database dimanipulasi 1 byte saja, saya ingin melihat **Git-style diff** tepat di `seq_no` pertama yang rusak beserta visualisasi jalur **Merkle Tree** yang patah.
- **US-3.4:** Sebagai DevOps/Auditor teknis, saya ingin menjalankan verifikasi otomatis di terminal CI menggunakan binary CLI `ledgerproof-verify`.

## 3. Kebutuhan Fungsional & Kriteria Terima

| ID | Kebutuhan Fungsional | Kriteria Terima (Terukur) |
| :--- | :--- | :--- |
| **F09** | Pipeline kripto: RFC 8785 JCS + SHA-256 Hash-Chain + Merkle **RFC 6962** (`0x00`/`0x01`, promoted odd leaf) + Ed25519 | Lulus **100%** *Shared Golden Crypto Vectors* (`specs/crypto-vectors/`) identik byte-per-byte di Go dan Rust |
| **F10** | Ekspor `.ledgerproof` v1 & manajemen `key_id` | Bundel berisi `checkpoint`, `merkle_root`, `signature` (Ed25519 + `pubkey_hex` + `key_id`), `entries[]`, `merkle_proofs[]`; rotasi kunci tidak merusak verifikasi bundel lama |
| **F11** | Verifier WebAssembly Web Worker + Diff Inspector + Merkle Visualizer | Berjalan 100% offline; verifikasi 10.000 entri **`< 200 ms`** di i7-8650U; deteksi manipulasi 1-byte **`100%`**; tampilkan `first_broken_seq`, cascade status (`#104 MISMATCH → #105..#1428 KASKADE`), *field-level diff* hijau/merah, dan diagram jalur Merkle $O(\log n)$ |
| **F12** | Laporan Insiden/Sertifikat Audit PDF & CLI `ledgerproof-verify` | Tombol *Ekspor Laporan Insiden (PDF)* menghasilkan ringkasan terformat siap cetak; CLI mengembalikan exit code `0` (`VALID`) atau non-zero (`TAMPERED`/`INVALID_SIGNATURE`) dengan output JSON opsional |

## 4. Alur Verifikasi Luring

```mermaid
flowchart TD
  A["Drop file .ledgerproof di /audit"] --> B["Kirim ArrayBuffer ke crypto.worker.ts (Rust WASM)"]
  B --> C["1. Validasi schema v1 & invarian ΣD = ΣC"]
  C --> D["2. Re-hash setiap entri (RFC 8785 + SHA-256 chain)"]
  D --> E["3. Reconstruct Merkle Root (RFC 6962: 0x00 / 0x01)"]
  E --> F["4. Verify Ed25519 Signature atas checkpoint header"]
  F --> G{"Semua langkah valid?"}
  G -- Ya --> H["Badge Hijau: VALID + Sertifikat Verifikasi PDF"]
  G -- Tidak --> I["Badge Merah: 1-Byte Tamper / Signature Mismatch + Git-Style Diff & Merkle Path"]
```

## 5. Kasus Tepi (*Edge Cases*)
- **Perubahan nominal serempak Debit & Kredit (tetap seimbang secara akuntansi):** Invarian `ΣD=ΣC` tetap hijau, **tetapi** hash chain dan tanda tangan Ed25519 tetap gagal (`TAMPERED`) — UI harus membedakan kedua status ini secara jelas (persis seperti prototipe `03-audit-verifier.html`).
- **File `.ledgerproof` rusak/bukan JSON valid atau versi tidak didukung:** Tolak ramah dengan pesan error spesifik tanpa crash Web Worker.
- **File sangat besar (> 50 MB / 100.000 entri):** Gunakan *streaming/chunked progress indicator* dari Web Worker agar main thread tetap responsif 60 FPS.
- **Kunci publik belum dikenal (kunci eksternal):** Izinkan auditor menempelkan `pubkey_hex` tepercaya secara manual untuk *pinning* dan mencocokkannya dengan tanda tangan di dalam bundel.
