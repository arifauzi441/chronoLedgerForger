# Spesifikasi Kriptografi, `.ledgerproof` v1 & Hybrid CRDT — ChronoLedger / LedgerForge (v2.1)

Dokumen ini mendefinisikan spesifikasi matematis **eksak** yang wajib diimplementasikan identik **byte-per-byte** oleh Backend Go (`apps/ledger-api/internal/domain/crypto/`) dan Crate Rust WASM (`crates/ledger-wasm/`).

---

## 1. Kanonisasi JSON (RFC 8785 JCS)

Seluruh payload posting jurnal di-serialisasi menggunakan **JSON Canonicalization Scheme (RFC 8785)**:
- Properti objek diurutkan berdasarkan *UTF-16 code units* (ASCII key lowercase/snake_case).
- Tanpa spasi (*whitespace*) yang tidak signifikan.
- String di-escape standar UTF-8 minimal sesuai RFC 8785.
- Nominal uang (`amount_minor`, `fx_rate_num`, `fx_rate_den`, `seq_no`) wajib integer murni tanpa titik desimal atau notasi ilmiah.
- Postings di dalam array diurutkan deterministik berdasarkan `(account_code ASC, direction ASC, currency ASC, amount_minor ASC, memo ASC)` sebelum di-hash.

---

## 2. Rantai Hash Sekuensial (SHA-256 — FIPS 180-4)

- Blok genesis: `H_0 = 0x00 * 32` (`"0000...0000"`, 64 karakter hex lowercase).
- Untuk setiap entri ke-$i$ ($i \ge 1$):

$$H_i = \text{SHA-256}\Big(H_{i-1} \;\|\; \text{u64\_be}(\text{seq}_i) \;\|\; \text{bytes16}(\text{id}_i) \;\|\; \text{utf8}(\text{posted\_at\_rfc3339\_utc}_i) \;\|\; \text{RFC8785\_JCS}(\text{postings}_i)\Big)$$

Aturan pengkodean:
- `||` adalah konkatenasi byte mentah (tanpa delimiter teks ambigu).
- `u64_be` = 8-byte *big-endian unsigned integer*.
- `bytes16(id_i)` = 16 byte biner UUIDv7.
- `posted_at_rfc3339_utc_i` = UTC nanosecond/millisecond terkanonisasi, contoh `"2026-12-25T14:00:00.000Z"`.

---

## 3. Merkle Tree dengan Domain Separation (RFC 6962)

Untuk mencegah *second-preimage attack* (sebuah node internal disamarkan sebagai daun atau sebaliknya), pohon Merkle **wajib** memakai prefix 1-byte sesuai **RFC 6962**:

- **Hash Daun (Leaf):**
  $$L_i = \text{SHA-256}\big(\texttt{0x00} \;\|\; H_i\big)$$
- **Hash Node Internal:**
  $$N(l, r) = \text{SHA-256}\big(\texttt{0x01} \;\|\; l \;\|\; r\big)$$
- **Jumlah daun ganjil:** Node terakhir dipromosikan langsung ke level atas (*RFC 6962 unbalanced promotion*, bukan diduplikasi) untuk mencegah kerentanan duplikasi daun CVE-2012-2459.
- **Kompleksitas bukti inklusi:** $O(\log_2 n)$ pasangan `(pos: "L" | "R", sibling_hash)`.

---

## 4. Tanda Tangan Digital Ed25519 (RFC 8032)

Setiap **Merkle Checkpoint** yang ditutup menandatangani struktur header kanonis:
```text
msg = "chronoledger-checkpoint/v1" || 0x00 || bytes16(tenant_id)
      || u64_be(checkpoint_no) || u64_be(seq_from) || u64_be(seq_to)
      || prev_root(32B) || merkle_root(32B) || utf8(key_id)
sig = Ed25519.Sign(privkey[key_id], SHA-256(msg))   // 64 byte (128 hex char)
```

### Rotasi Kunci (`key_id`)
- Kunci privat disimpan di luar database (env / secret manager / KMS).
- Tabel `signing_keys` menyimpan daftar kunci publik dengan status `ACTIVE` atau `RETIRED`.
- Saat rotasi dilakukan, checkpoint lama tetap terverifikasi menggunakan `pubkey_hex` milik `key_id` asalnya.

---

## 5. Format Terbuka `.ledgerproof` (v1)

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
  "merkle_proofs": [
    { "seq_no": 1, "path": [{ "pos": "R", "hash": "d92b...4e" }] }
  ]
}
```

> **Catatan `minor_unit`:** Nilai `15000000` pada contoh di atas setara **`Rp 150.000,00`** (`currencies.minor_unit = 2` sesuai standar ISO 4217).

### Langkah Verifikasi Deterministik (WASM & CLI)
1. Validasi schema versi `chronoledger-proof/v1` dan invarian $\sum D = \sum C$ per mata uang pada setiap entri.
2. Hitung ulang `entry_hash` ($H_i$) dari payload kanonis RFC 8785 dan bandingkan dengan `entry_hash` & `prev_hash` berurutan. Jika ada perbedaan, catat `first_broken_seq` dan *field-level diff*.
3. Bangun ulang Merkle Root menggunakan daun `0x00 || H_i` dan node internal `0x01 || l || r`, lalu verifikasi inklusi `merkle_proofs`.
4. Verifikasi tanda tangan **Ed25519** atas digest header checkpoint menggunakan `pubkey_hex`.
5. Hasilkan laporan JSON terstruktur (`status`: `VALID` | `TAMPERED` | `INVALID_SIGNATURE` | `UNBALANCED`, `elapsed_ms`, `diffs[]`, `merkle_trace`).

---

## 6. Hybrid CRDT, HLC & Zero-Knowledge Sync (v2.1)

Untuk menyelaraskan sifat **append-only** ledger dengan kapabilitas **offline multi-perangkat**:

1. **Entri Jurnal & Posting (`LEDGER_GSET` — G-Set CRDT):**
   - Setiap entri hanya dapat ditambah (*grow-only union* berdasarkan `entry_id` UUIDv7). Tidak pernah ada *overwrite* atau *delete*.
   - Saat luring, perangkat memelihara **Per-Device Local Hash-Chain** (`origin_device_id`, `origin_device_seq`) yang ditandatangani kunci privat **Ed25519 perangkat**.
   - Ketika kembali daring dan di-push ke server, server memverifikasi rantai lokal & tanda tangan perangkat, menyisipkan entri baru secara idempoten (duplikat `entry_id` diabaikan), lalu menetapkan `canonical_seq_no` dan menjangkarkannya ke **Merkle Checkpoint** berikutnya.
2. **Metadata Mutabel (`META_LWW` — LWW-Map CRDT + HLC):**
   - Hanya digunakan untuk data non-finansial: nama/label CoA, status `is_frozen`, catatan/status `recon_items`, dan pengaturan tampilan tenant.
   - Urutan kausal memakai **Hybrid Logical Clock (HLC)** tuple deterministik: `(physical_ms, logical_counter, device_id)`. Pemenang konflik adalah tuple leksikografis terbesar.
3. **Enkripsi E2E Zero-Knowledge (`AES-256-GCM`):**
   - Delta CRDT diserialisasi lalu dienkripsi dengan kunci simetris 256-bit yang diturunkan klien via `HKDF-SHA256` dari *passphrase/master key* tenant (disertai nonce 96-bit acak unik per operasi).
   - Server sync relay hanya menyimpan `cipher_delta` + `nonce` + metadata routing (`hlc_physical_ms`, `hlc_logical`, `device_id`) tanpa pernah dapat mendekripsi isi pembukuan.

---

## 7. Shared Golden Crypto Test Vectors (`specs/crypto-vectors/`)

Folder `specs/crypto-vectors/` menyimpan file JSON baku (mis. `v1_jcs_vectors.json`, `v1_chain_vectors.json`, `v1_merkle_rfc6962_vectors.json`, `v1_checkpoint_ed25519_vectors.json`) yang **wajib** lulus pada:
- `go test ./internal/domain/crypto/...`
- `cargo test -p ledger-wasm`
- Tes integrasi end-to-end (ekspor dari Go → verifikasi di Rust WASM & CLI).
