# ADR-006: RFC 6962 Merkle Domain Separation & Shared Golden Crypto Test Vectors

- **Status:** Accepted (v2.1)
- **Tanggal:** 2026-12-27

## Konteks
Implementasi Merkle Tree naif (`H(l || r)` tanpa pemisah tipe node) rentan terhadap *second-preimage attack* (daun dapat disamarkan sebagai node internal) dan duplikasi daun pada jumlah node ganjil (CVE-2012-2459). Selain itu, karena backend ditulis dalam **Go** dan verifier browser ditulis dalam **Rust WASM**, perbedaan kecil serialisasi JSON atau urutan byte akan membuat verifikasi gagal.

## Keputusan
1. Terapkan **domain separation sesuai RFC 6962**:
   - Hash daun: `SHA-256(0x00 || entry_hash)`
   - Hash node internal: `SHA-256(0x01 || left || right)`
   - Promosi langsung (*unbalanced promotion*) saat jumlah daun di suatu level ganjil (tanpa menduplikasi daun terakhir).
2. Buat direktori **`specs/crypto-vectors/`** berisi file JSON *Golden Crypto Test Vectors* (RFC 8785 JCS, Hash-Chain, Merkle RFC 6962, Ed25519 checkpoint) yang wajib diuji identik byte-per-byte di CI oleh `go test` dan `cargo test`.

## Alternatif yang Ditolak
- **Merkle Tree naif tanpa prefix:** Memiliki kelemahan kriptografis yang sudah terdokumentasi luas.
- **Test kripto terpisah di Go dan Rust:** Rawan *silent drift* antar implementasi lintas bahasa.

## Konsekuensi & Mitigasi
- **Positif:** Standar keamanan audit setara *Certificate Transparency* (RFC 6962) dan jaminan determinisme penuh Go ↔ Rust WASM ↔ CLI.
- **Negatif:** Perubahan skema hash di masa depan memerlukan versi format baru (`chronoledger-proof/v2`).
