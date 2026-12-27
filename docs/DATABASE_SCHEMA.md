# Skema Basis Data — PostgreSQL 16 & Cermin SQLite WASM (v2.1)

Seluruh nominal uang wajib disimpan sebagai **`BIGINT` minor-unit** (`int64`) mengikuti ISO 4217 (contoh: `IDR 150.000` → `150000` atau `15000000` bila eksponen presisi internal `2` ditetapkan konsisten pada tabel `currencies.minor_unit`). Seluruh primary key memakai **UUIDv7** (RFC 9562) agar terurut waktu dan ramah indeks B-Tree.

> **Diagram Referensi:** [`../design/diagrams/fig3_3_erd_database.png`](../design/diagrams/fig3_3_erd_database.png)

---

## 1. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
  TENANTS ||--o{ USERS_ROLES : has
  TENANTS ||--o{ SIGNING_KEYS : owns
  TENANTS ||--o{ ACCOUNTS : owns
  TENANTS ||--o{ JOURNAL_ENTRIES : records
  CURRENCIES ||--o{ FX_RATES : quotes
  CURRENCIES ||--o{ ACCOUNTS : denominates
  ACCOUNTS ||--o{ ACCOUNTS : parent_of
  JOURNAL_ENTRIES ||--|{ JOURNAL_POSTINGS : contains
  ACCOUNTS ||--o{ JOURNAL_POSTINGS : referenced_by
  ACCOUNTS ||--o{ BALANCE_SNAPSHOTS : aggregates
  JOURNAL_ENTRIES }o--|| MERKLE_CHECKPOINTS : anchored_in
  JOURNAL_ENTRIES ||--o| IDEMPOTENCY_RECORDS : guarded_by
  JOURNAL_ENTRIES ||--o{ OUTBOX_EVENTS : emits
  OUTBOX_EVENTS ||--o| OUTBOX_DLQ : dead_letters
  RECON_BATCHES ||--|{ RECON_ITEMS : contains
  JOURNAL_ENTRIES ||--o{ RECON_ITEMS : matched_with
  TENANTS ||--o{ CRDT_SYNC_OPS : relays
```

---

## 2. Kamus Data PostgreSQL 16 (16 Tabel Inti)

| # | Nama Tabel | Kolom Kunci & Tipe Utama | Indeks & Constraint Kritis |
| :-: | :--- | :--- | :--- |
| 1 | `tenants` | `id UUID PK`, `slug TEXT UK`, `name TEXT`, `base_currency CHAR(3)`, `is_sandbox BOOL`, `created_at TIMESTAMPTZ` | `UK(slug)`; `tenant_chaos_lab` ditandai `is_sandbox = TRUE` |
| 2 | `users_roles` | `id UUID PK`, `tenant_id UUID FK`, `email TEXT`, `password_hash TEXT` (Argon2id), `role TEXT`, `is_active BOOL`, `hlc_ts TEXT` | `UK(tenant_id, email)`; `CHECK (role IN ('ADMIN','ACCOUNTANT','AUDITOR'))`; RLS |
| 3 | `signing_keys` | `key_id TEXT PK`, `tenant_id UUID FK`, `alg TEXT` (`Ed25519`), `pubkey_hex CHAR(64)`, `status TEXT` (`ACTIVE`/`RETIRED`), `valid_from/to TIMESTAMPTZ` | Rotasi kunci tidak membatalkan verifikasi checkpoint lama |
| 4 | `currencies` | `code CHAR(3) PK`, `minor_unit SMALLINT`, `name TEXT` | ISO 4217 (`IDR`, `USD`, `EUR`, `SGD`, `JPY`, dll.) |
| 5 | `fx_rates` | `id UUID PK`, `base_ccy CHAR(3) FK`, `quote_ccy CHAR(3) FK`, `rate_num BIGINT`, `rate_den BIGINT`, `effective_at TIMESTAMPTZ` | `CHECK (rate_num > 0 AND rate_den > 0)`; `IDX(base_ccy, quote_ccy, effective_at DESC)` |
| 6 | `accounts` | `id UUID PK`, `tenant_id UUID FK`, `parent_id UUID FK NULL`, `code TEXT`, `name TEXT`, `type TEXT` (`ASSET`/`LIABILITY`/`EQUITY`/`REVENUE`/`EXPENSE`), `normal_side TEXT` (`DEBIT`/`CREDIT`), `currency CHAR(3) FK`, `is_fx_clearing BOOL`, `allow_negative BOOL`, `is_frozen BOOL`, `hlc_ts TEXT`, `hlc_device_id TEXT` | `UK(tenant_id, code)`; `IDX(parent_id)`; akun kliring memakai pola kode `3900-FX-<CCY>`; RLS |
| 7 | `journal_entries` | `id UUID PK` (UUIDv7), `tenant_id UUID FK`, `seq_no BIGINT`, `ref_no TEXT`, `description TEXT`, `entry_type TEXT` (`STANDARD`/`REVERSAL`/`FX_CLEARING`/`ADJUSTMENT`), `reverses_entry_id UUID FK NULL`, `idempotency_key TEXT`, `prev_hash CHAR(64)`, `entry_hash CHAR(64)`, `checkpoint_id UUID FK NULL`, `origin_device_id TEXT`, `origin_device_seq BIGINT`, `origin_device_sig HEX`, `posted_at TIMESTAMPTZ`, `posted_by UUID` | `UK(tenant_id, seq_no)`; `UK(tenant_id, idempotency_key)`; `UK(tenant_id, origin_device_id, origin_device_seq)`; Trigger Imutabilitas; RLS |
| 8 | `journal_postings` | `id UUID PK`, `tenant_id UUID FK`, `entry_id UUID FK`, `account_id UUID FK`, `direction TEXT` (`DEBIT`/`CREDIT`), `currency CHAR(3) FK`, `amount_minor BIGINT`, `fx_rate_num BIGINT NULL`, `fx_rate_den BIGINT NULL`, `memo TEXT` | `CHECK (amount_minor > 0)`; `IDX(entry_id)`; `IDX(tenant_id, account_id, entry_id)`; Deferrable Balance Trigger; Trigger Imutabilitas; RLS |
| 9 | `balance_snapshots` | `tenant_id UUID`, `account_id UUID`, `currency CHAR(3)`, `balance_minor BIGINT`, `version BIGINT`, `updated_at TIMESTAMPTZ` | `PK(account_id, currency)`; update atomik dalam TX posting dengan `ORDER BY account_id ASC` + `FOR UPDATE`; RLS |
| 10 | `merkle_checkpoints` | `id UUID PK`, `tenant_id UUID FK`, `checkpoint_no BIGINT`, `seq_from BIGINT`, `seq_to BIGINT`, `prev_root CHAR(64)`, `merkle_root CHAR(64)`, `key_id TEXT FK`, `ed25519_sig CHAR(128)`, `created_at TIMESTAMPTZ` | `UK(tenant_id, checkpoint_no)`; `IDX(tenant_id, seq_to DESC)`; RLS |
| 11 | `idempotency_records` | `tenant_id UUID`, `idem_key TEXT`, `request_hash CHAR(64)`, `status_code INT`, `response_body JSONB`, `entry_id UUID NULL`, `expires_at TIMESTAMPTZ` | `PK(tenant_id, idem_key)`; `IDX(expires_at)`; TTL cleanup terjadwal (default 7 hari) |
| 12 | `outbox_events` | `id UUID PK`, `tenant_id UUID`, `event_type TEXT`, `entry_id UUID`, `payload JSONB`, `status TEXT` (`PENDING`/`PROCESSING`/`DELIVERED`/`DLQ`), `attempts INT`, `next_retry_at TIMESTAMPTZ`, `last_error TEXT` | Partial `IDX(next_retry_at) WHERE status='PENDING'`; worker memakai `FOR UPDATE SKIP LOCKED` |
| 13 | `outbox_dlq` | `id UUID PK`, `outbox_event_id UUID FK`, `tenant_id UUID`, `failed_at TIMESTAMPTZ`, `last_error TEXT`, `saga_compensated BOOL`, `reversal_entry_id UUID FK NULL` | Arsip kegagalan permanen (>5× retry); audit replay & kompensasi Saga; RLS |
| 14 | `recon_batches` | `id UUID PK`, `tenant_id UUID FK`, `account_id UUID FK`, `filename TEXT`, `file_sha256 CHAR(64)`, `total_rows INT`, `matched_rows INT`, `status TEXT`, `created_at TIMESTAMPTZ` | `UK(tenant_id, file_sha256)` cegah impor duplikat; RLS |
| 15 | `recon_items` | `id UUID PK`, `batch_id UUID FK`, `tenant_id UUID FK`, `row_no INT`, `txn_date DATE`, `bank_ref TEXT`, `description TEXT`, `amount_minor BIGINT`, `match_status TEXT` (`EXACT`/`FUZZY`/`FEE_DIFF`/`UNMATCHED`/`ADJUSTED`), `match_score SMALLINT`, `matched_entry_id UUID NULL`, `adjustment_entry_id UUID NULL`, `hlc_ts TEXT` | `IDX(batch_id, match_status)`; `IDX(bank_ref)`; RLS |
| 16 | `crdt_sync_ops` | `id UUID PK`, `tenant_id UUID`, `op_type TEXT` (`LEDGER_GSET`/`META_LWW`), `device_id TEXT`, `hlc_physical_ms BIGINT`, `hlc_logical INT`, `cipher_delta BYTEA`, `nonce BYTEA`, `server_seq BIGSERIAL`, `created_at TIMESTAMPTZ` | `IDX(tenant_id, server_seq)`; `IDX(tenant_id, hlc_physical_ms, hlc_logical, device_id)`; RLS |

> **Catatan `minor_unit` IDR:** Pada contoh UI & API dokumen ini, `amount_minor` **IDR** direpresentasikan dalam satuan **sen (eksponen 2, `100` = `Rp 1,00`)** atau **satuan rupiah (`1` = `Rp 1`)** secara konsisten per baris tabel `currencies`. Pilihan default sistem adalah **`currencies.minor_unit = 2` untuk IDR/USD/EUR/SGD dan `0` untuk JPY** (sesuai ISO 4217 resmi) sehingga `Rp 100.000,00` tersimpan sebagai `10000000`. Seluruh fungsi format UI membaca `minor_unit` dari metadata `currencies`.

---

## 3. Pertahanan Integritas SQL (Wajib di `db/migrations/`)

```sql
-- 1. Trigger Imutabilitas: larang UPDATE/DELETE pada tabel buku besar
CREATE OR REPLACE FUNCTION forbid_ledger_mutation() RETURNS TRIGGER AS $$
BEGIN
  RAISE EXCEPTION 'Immutable ledger violation on %: use reversing entry', TG_TABLE_NAME
    USING ERRCODE = 'integrity_constraint_violation';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_entries_immutable
  BEFORE UPDATE OR DELETE ON journal_entries
  FOR EACH ROW EXECUTE FUNCTION forbid_ledger_mutation();

CREATE TRIGGER trg_postings_immutable
  BEFORE UPDATE OR DELETE ON journal_postings
  FOR EACH ROW EXECUTE FUNCTION forbid_ledger_mutation();

-- 2. Deferrable Constraint Trigger: jamin Σ Debit = Σ Kredit PER MATA UANG saat COMMIT
CREATE OR REPLACE FUNCTION check_entry_balanced_per_currency() RETURNS TRIGGER AS $$
DECLARE
  v_imbalance RECORD;
BEGIN
  SELECT currency,
         SUM(CASE WHEN direction = 'DEBIT'  THEN amount_minor ELSE 0 END) AS total_d,
         SUM(CASE WHEN direction = 'CREDIT' THEN amount_minor ELSE 0 END) AS total_c
    INTO v_imbalance
    FROM journal_postings
   WHERE entry_id = NEW.entry_id
   GROUP BY currency
  HAVING SUM(CASE WHEN direction = 'DEBIT'  THEN amount_minor ELSE 0 END)
      <> SUM(CASE WHEN direction = 'CREDIT' THEN amount_minor ELSE 0 END)
   LIMIT 1;

  IF FOUND THEN
    RAISE EXCEPTION 'Unbalanced journal entry % for currency %: debit=% credit=%',
      NEW.entry_id, v_imbalance.currency, v_imbalance.total_d, v_imbalance.total_c
      USING ERRCODE = 'check_violation';
  END IF;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE CONSTRAINT TRIGGER trg_postings_balanced
  AFTER INSERT ON journal_postings
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION check_entry_balanced_per_currency();

-- 3. Row Level Security (RLS) Multi-Tenant
ALTER TABLE accounts          ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_entries   ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_postings  ENABLE ROW LEVEL SECURITY;
ALTER TABLE balance_snapshots ENABLE ROW LEVEL SECURITY;
ALTER TABLE merkle_checkpoints ENABLE ROW LEVEL SECURITY;
ALTER TABLE recon_batches     ENABLE ROW LEVEL SECURITY;
ALTER TABLE recon_items       ENABLE ROW LEVEL SECURITY;
ALTER TABLE crdt_sync_ops     ENABLE ROW LEVEL SECURITY;

CREATE POLICY p_tenant_isolation_entries ON journal_entries
  USING (tenant_id = current_setting('app.tenant_id', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.tenant_id', true)::uuid);
```

---

## 4. Cermin Skema SQLite3 WASM (`opfs-sahpool` — Mode Lokal/Offline)

Skema SQLite lokal mencerminkan tabel domain inti tanpa bergantung pada RLS server, dengan penyesuaian tipe SQLite (`TEXT` untuk UUID/ISO-8601/hex, `INTEGER` 64-bit signed untuk `amount_minor` dan `seq_no`):
- `local_meta`: menyimpan `device_id`, `device_pubkey_hex`, `last_hlc_ts`, `last_server_seq`, `mode` (`wasm-only` | `hybrid-server`), `sync_key_kdf_salt`.
- `accounts`, `currencies`, `fx_rates`: identik kolom domain + `hlc_ts`, `hlc_device_id`, `dirty_flag`.
- `journal_entries` & `journal_postings`: memiliki `local_seq_no` (rantai hash lokal perangkat), `canonical_seq_no NULL` (diisi setelah sinkronisasi & anchoring server), `sync_state` (`LOCAL_ONLY` | `QUEUED` | `SYNCED` | `ANCHORED`), serta trigger SQLite `BEFORE UPDATE` (kecuali transisi kolom metadata sync non-finansial) dan `BEFORE DELETE` (`RAISE(ABORT, 'Immutable ledger')`).
- `pending_sync_ops`: antrean keluar delta terenkripsi **AES-256-GCM** yang siap di-push saat koneksi kembali daring.
- `merkle_checkpoints`, `recon_batches`, `recon_items`: struktur setara PostgreSQL agar dashboard, rekonsiliasi, dan verifikasi `.ledgerproof` bekerja 100% luring.

> **Keamanan Kolom `journal_entries` pada Transisi Sync di SQLite:** Untuk menjaga imutabilitas finansial lokal, kolom finansial (`id`, `ref_no`, `entry_hash`, `prev_hash`, `posted_at`, `origin_device_sig`) diproteksi oleh trigger `BEFORE UPDATE WHEN OLD.entry_hash != NEW.entry_hash OR OLD.posted_at != NEW.posted_at`. Hanya metadata sinkronisasi (`canonical_seq_no`, `checkpoint_id`, `sync_state`) yang boleh diperbarui oleh worker sinkronisasi.
