# ADR-002: Valkey 8 (BSD-3-Clause) Menggantikan Redis 7.2 + PostgreSQL Outbox sebagai Source of Truth

- **Status:** Accepted (v2.1)
- **Tanggal:** 2026-12-27

## Konteks
Proposal v2 merencanakan Redis 7.2 (BSD-3). Namun sejak Redis 7.4, Redis Ltd mengubah lisensi ke RSALv2/SSPL (non-OSI open source), sehingga berisiko saat publikasi repositori portofolio MIT dan berpotensi menyulitkan pembaruan patch keamanan di masa depan.

## Keputusan
1. Ganti Redis 7.2 dengan **Valkey 8 (Alpine)** berlisensi **BSD-3-Clause** (fork resmi Linux Foundation, kompatibel penuh protokol RESP3 dengan klien **`go-redis/v9`**).
2. Tetapkan **PostgreSQL 16** sebagai satu-satunya *ACID source of truth* untuk `idempotency_records` dan `outbox_events` (`SKIP LOCKED`). Valkey hanya berfungsi sebagai *fast-path lock*, *rate limiter*, dan cache ephemeral.

## Alternatif yang Ditolak
- **Tetap di Redis 7.2 lama:** Berpotensi tidak mendapat patch CVE jangka panjang.
- **Redis ≥ 7.4:** Lisensi RSALv2/SSPL bertentangan dengan target kepatuhan open-source permisif.
- **Kafka / RabbitMQ:** Membutuhkan > 1,5 GB RAM di laptop lokal.

## Konsekuensi & Mitigasi
- **Positif:** 100% bebas risiko lisensi, hemat RAM (~60–90 MB), dan sistem tetap 100% benar meski Valkey restart (*graceful degradation* ke PG16).
- **Negatif:** Tidak menggunakan fitur ekosistem proprietary Redis Stack (memang tidak dibutuhkan oleh proyek ini).
