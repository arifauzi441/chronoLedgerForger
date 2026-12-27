# ADR-003: Akuntansi Multi-Mata Uang Deterministik dengan Selinger FX Clearing Accounts

- **Status:** Accepted (v2.1)
- **Tanggal:** 2026-12-27

## Konteks
Invarian inti *double-entry* menyatakan $\sum \text{Debit}(e, c) = \sum \text{Credit}(e, c)$ untuk setiap mata uang $c \in \text{ISO4217}$. Pada transaksi valuta asing (mis. konversi USD ke IDR), menjurnal `DEBIT IDR` langsung melawan `CREDIT USD` dalam satu jurnal akan **melanggar** keseimbangan per mata uang jika tidak ada akun kliring perantara.

## Keputusan
1. Terapkan pola **Selinger FX Clearing Accounts** dengan akun khusus per mata uang berkode `3900-FX-<CCY>` (`is_fx_clearing = TRUE`).
2. Setiap transaksi konversi lintas mata uang dicatat sebagai *multi-leg journal* yang seimbang pada masing-masing mata uang:
   - Mata uang sumber (mis. USD): `DEBIT 3900-FX-USD` = `CREDIT 1130 (Bank USD)`
   - Mata uang tujuan (mis. IDR): `DEBIT 1120 (Bank IDR)` = `CREDIT 3900-FX-IDR`
3. Nilai tukar disimpan sebagai bilangan rasional integer **`(fx_rate_num, fx_rate_den)`** (`BIGINT > 0`) untuk menghindari pembulatan *floating-point*.
4. Trigger PG16 `check_entry_balanced_per_currency()` menolak setiap jurnal yang tidak seimbang pada mata uang mana pun saat `COMMIT`.

## Alternatif yang Ditolak
- **Single-currency forced conversion:** Menghilangkan jumlah asli valuta asing dan menimbulkan selisih pembulatan permanen.
- **Imbalanced FX entry tanpa clearing:** Merusak invarian matematis per mata uang dan membingungkan verifikasi auditor offline.

## Konsekuensi & Mitigasi
- **Positif:** Invarian $\sum D = \sum C$ berlaku mutlak tanpa pengecualian untuk semua mata uang; *gain/loss* selisih kurs mudah dihitung dari pasangan akun `3900-FX-*`.
- **Negatif:** Satu transaksi FX memiliki minimal 4 baris posting (2×2 leg). Dimediasi oleh helper otomatis di UI Journal Composer dan Go domain service.
