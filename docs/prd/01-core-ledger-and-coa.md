# PRD Modul 1 — Core Double-Entry Ledger & Bagan Akun (CoA)

- **Kode Fitur:** `F01`, `F02`, `F03`, `F04`, `F05`
- **Prioritas:** Must-Have (F01–F04), Should-Have (F05)
- **Route UI:** `/journal` | **Referensi Desain:** [`design/prototypes/02-journal-composer.html`](../../design/prototypes/02-journal-composer.html)
- **ADR Terkait:** `ADR-001`, `ADR-002`, `ADR-003`

---

## 1. Tujuan & Masalah yang Diselesaikan
Menyediakan mesin pencatatan akuntansi berpasangan (*double-entry*) yang **imutabel**, bebas galat *floating-point*, kebal *double-spending* dan *deadlock*, mendukung transaksi multi-mata uang secara matematis, serta melarang pengubahan/penghapusan histori transaksi.

## 2. User Stories
- **US-1.1:** Sebagai `ACCOUNTANT`, saya ingin membuat dan melihat pohon *Chart of Accounts* (Aset, Liabilitas, Ekuitas, Pendapatan, Beban) lengkap dengan saldo terkini agar struktur keuangan rapi.
- **US-1.2:** Sebagai `ACCOUNTANT`, saya ingin mencatat entri jurnal dengan ≥ 2 baris posting dan mendapat validasi *real-time* selisih Debit − Kredit ($\Delta = 0$) sebelum menekan *Posting*.
- **US-1.3:** Sebagai `ACCOUNTANT`, saya ingin mencatat transaksi lintas mata uang (mis. USD → IDR) secara otomatis memakai akun kliring `3900-FX-<CCY>` dan kurs rasional tanpa galat pembulatan.
- **US-1.4:** Sebagai `ADMIN` / `ACCOUNTANT`, saya ingin mengoreksi jurnal yang salah melalui aksi **Terbitkan Jurnal Balik (*Reversal*)** sehingga histori asli tetap utuh dan terhubung.
- **US-1.5:** Sebagai klien API, saya ingin mengirim ulang `POST /entries` dengan `Idempotency-Key` yang sama tanpa risiko pendebitan ganda.
- **US-1.6:** Sebagai `ACCOUNTANT`, saya ingin mengimpor batch jurnal dari berkas CSV tervalidasi.

## 3. Kebutuhan Fungsional & Kriteria Terima (Acceptance Criteria)

| ID | Kebutuhan Fungsional | Kriteria Terima (Terukur) |
| :--- | :--- | :--- |
| **F01** | CRUD metadata CoA hierarki (`parent_id`), kode unik per tenant, tipe akun, mata uang, `allow_negative`, `is_frozen` | Kode duplikat ditolak `409`; akun `is_frozen=true` menolak posting baru (`422`); perubahan nama/flag tercatat HLC |
| **F02** | Posting jurnal `BIGINT` minor-unit & **Selinger FX Clearing** | Sistem menolak jurnal tak seimbang per mata uang (`422`); transaksi lintas mata uang otomatis membentuk *leg* seimbang melalui `3900-FX-<CCY>` dengan `(fx_rate_num, fx_rate_den)` |
| **F03** | Kebijakan *Append-Only* & *Reversal-Only* | UI tidak menampilkan tombol Edit/Delete untuk entri `Posted`; SQL trigger menolak `UPDATE`/`DELETE`; aksi `Reverse` menerbitkan entri baru dengan `reverses_entry_id` dan mencegah reversal ganda (`409`) |
| **F04** | Keandalan tulis: `Idempotency-Key`, ordered lock, Outbox & Saga | Key + hash sama → `200` replay; key sama + payload beda → `409`; locking diurutkan `ORDER BY account_id ASC` (`0` deadlock `40P01`); event ditulis ke `outbox_events` dalam TX yang sama |
| **F05** | Impor batch jurnal CSV | Parser menampilkan pratinjau baris valid/invalid sebelum posting; baris tidak seimbang tidak disimpan (*all-or-nothing* per entri jurnal) |

## 4. Alur Pengguna (*User Flow*)

```mermaid
flowchart LR
  A["Buka /journal"] --> B["Pilih akun dari CoA Tree atau Tambah Akun"]
  B --> C["Isi Meta: Idempotency-Key (auto), Ref, Tanggal, Mata Uang"]
  C --> D["Tambah Baris Posting (D / K) — Live Balance Checker bigint"]
  D --> E{"ΣD = ΣC per mata uang?"}
  E -- Tidak --> F["Tombol Posting terkunci + Tampilkan selisih"]
  E -- Ya --> G{"Mode Transaksi"}
  G -- Simpan Draf Lokal --> H["Simpan di SQLite lokal (belum di-hash ke rantai)"]
  G -- Posting Jurnal --> I["Atomic TX: Lock ASC → Hash SHA-256 → Insert Outbox"]
  I --> J["Tampil di Riwayat dengan badge Posted + prev_hash terupdate"]
```

## 5. Penanganan Kasus Tepi (*Edge Cases*)
- **Saldo tidak cukup (`allow_negative=false`):** Ditolak HTTP `422` (`insufficient_funds`) dengan detail kode akun dan sisa saldo.
- **Overflow integer 64-bit:** Validasi batas atas `int64` di domain Go dan `bigint` di Zod TypeScript sebelum kalkulasi penjumlahan.
- **Valkey mati saat burst:** Sistem otomatis melakukan *fallback* ke PK constraint `idempotency_records` di PostgreSQL 16 tanpa kehilangan jaminan idempotensi.
- **Multi-FX dengan sisa pembulatan:** Sisa 1 minor-unit dari konversi kurs rasional harus eksplisit dialokasikan ke akun beban/pendapatan selisih kurs (tidak boleh diabaikan diam-diam).
- **Double reversal:** Mencoba me-reverse entri yang sudah berstatus `REVERSED` atau entri bertipe `REVERSAL` ditolak HTTP `409`.
- **Keyboard Accessibility:** Shortcut `N` fokus ke baris jurnal baru, `Ctrl+Enter` posting (hanya bila seimbang), seluruh angka memakai `tabular-nums`.
