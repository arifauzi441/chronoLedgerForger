# ADR-004: Hybrid CRDT (G-Set + LWW-Map) + HLC + Per-Device Hash-Chain

- **Status:** Accepted (v2.1)
- **Tanggal:** 2026-12-27

## Konteks
Proposal v2 merencanakan LWW-Map CRDT untuk seluruh sinkronisasi offline. Padahal, secara konseptual **LWW-Map mengizinkan *overwrite*** (*Last-Write-Wins*), yang bertentangan langsung dengan prinsip **ledger *append-only* imutabel**. Selain itu, dua perangkat yang sedang luring tidak mungkin menetapkan `seq_no` global kontigu secara bersamaan tanpa koordinasi.

## Keputusan
1. Pisahkan tipe CRDT berdasarkan kelas data:
   - **Entri Jurnal & Posting (`LEDGER_GSET`):** Gunakan **G-Set CRDT (*Grow-Only Set*)** dengan kunci `entry_id` (UUIDv7). Tidak ada operasi *update* maupun *delete*; konflik diselesaikan melalui *set union* murni.
   - **Metadata Mutabel (`META_LWW`):** Gunakan **LWW-Map CRDT** yang diurutkan oleh **Hybrid Logical Clock `(physical_ms, logical_counter, device_id)`** khusus untuk data non-finansial (label CoA, status `is_frozen`, catatan/status rekonsiliasi, preferensi tenant).
2. Saat luring, setiap perangkat memelihara **Per-Device Local Hash-Chain** (`origin_device_id`, `origin_device_seq`) yang ditandatangani kunci privat **Ed25519 perangkat**.
3. Setelah sinkronisasi ke server (atau penutupan periode), server memvalidasi rantai lokal perangkat, menetapkan `canonical_seq_no` global, dan menjangkarkan seluruh entri ke **Merkle Checkpoint** (`.ledgerproof`).

## Alternatif yang Ditolak
- **LWW-Map untuk jurnal:** Berisiko menimpa entri transaksi secara diam-diam saat *conflict merge*.
- **Distributed consensus (Raft/Paxos) di browser:** Tidak mungkin berjalan pada perangkat luring yang terputus jaringan.

## Konsekuensi & Mitigasi
- **Positif:** Nol risiko *lost transaction*, sesuai prinsip *append-only*, tetap konvergen bebas konflik antar perangkat, dan rantai bukti offline tetap *tamper-evident*.
- **Negatif:** Kolom `seq_no` lokal berbeda dari `canonical_seq_no` server. Dimediasi dengan menampilkan status sinkronisasi yang jujur (`LOCAL_ONLY` → `SYNCED` → `ANCHORED`).
