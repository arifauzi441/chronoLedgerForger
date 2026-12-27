# PRD Modul 5 — Interactive Chaos & Concurrency Lab

- **Kode Fitur:** `F16`, `F17`, `F18`
- **Prioritas:** Must-Have (F16–F17), Should-Have (F18)
- **Route UI:** `/chaos-lab` | **Referensi Desain:** [`design/prototypes/05-chaos-lab.html`](../../design/prototypes/05-chaos-lab.html)

---

## 1. Tujuan & Masalah yang Diselesaikan
Membuktikan secara **langsung dan terukur** di hadapan *reviewer*, auditor, atau *recruiter* bahwa invarian finansial ChronoLedger (`0` balance drift, `0` deadlock, idempotensi penuh, Saga kompensasi, dan deteksi tamper 1-byte) benar-benar bertahan di bawah serangan konkurensi dan kegagalan parsial — bukan sekadar klaim di README.

## 2. User Stories
- **US-5.1:** Sebagai `ADMIN`, saya ingin mengatur jumlah worker goroutine (10–500), persentase *duplicate webhook burst* (0–80%), dan injeksi *timeout downstream* (0–50%), lalu menjalankan simulasi dalam sandbox terisolasi.
- **US-5.2:** Sebagai `ADMIN`, saya ingin memantau **Zero-Drift Gauge**, jumlah deadlock (`40P01`), double-spend yang diblokir, throughput (`tx/s`), latensi `p50/p99`, dan **SSE Live Tail Log** secara *real-time*.
- **US-5.3:** Sebagai `ADMIN`, saya ingin menekan tombol **Simulasi Tamper 1-Byte DB** pada salinan bundel sandbox untuk langsung menguji layar Verifikasi `.ledgerproof`.

## 3. Kebutuhan Fungsional & Kriteria Terima

| ID | Kebutuhan Fungsional | Kriteria Terima (Terukur) |
| :--- | :--- | :--- |
| **F16** | Konfigurator simulasi + pengaman sandbox ganda | Slider `workers` (10–500), `duplicate_pct`, `timeout_pct`, skenario (`Double-Spend`, `Cross-Transfer Deadlock`, `Duplicate + Saga`, `Gabungan`); hanya berjalan bila `ENABLE_CHAOS_LAB=true` & role `ADMIN`; wajib terkunci pada tenant `tenant_chaos_lab` (`is_sandbox=true`) |
| **F17** | Telemetri real-time via **SSE (`GET /chaos/runs/{id}/stream`)** | Menampilkan 4 metrik (*Balance Drift*, *SQL Deadlock 40P01*, *Double-Spend Diblokir*, *Latensi p50/p99*), grafik throughput/p99 monokrom (lazy-loaded Recharts), dan streaming log peristiwa (`201 CREATED`, `200 REPLAY`, `422 REJECTED`, `409 CONFLICT`, `DLQ_TIMEOUT`, `SAGA_REVERSE`, `AUDIT_VERIFY`, `RUN_COMPLETE`) |
| **F18** | Demo *Tamper 1-Byte* & ekspor laporan JSON | Memodifikasi 1 byte pada **salinan bundel sandbox** (tanpa menyentuh data produksi/tenant asli), menyediakan tautan cepat buka di `/audit`, dan mengekspor ringkasan hasil uji ke JSON |

## 4. Batasan Keamanan & Stabilitas Laptop
- **Env Gate Keras:** Di lingkungan produksi publik, jika `ENABLE_CHAOS_LAB != true`, seluruh endpoint `/api/v1/chaos/*` mengembalikan HTTP `403 Forbidden`.
- **Proteksi Sumber Daya Dell Latitude 7390:** Durasinya dibatasi (default maks. 15 detik/run) dengan *concurrency semaphore* dan pembersihan otomatis data sandbox `tenant_chaos_lab` sebelum run baru dimulai agar RAM tetap `≤ 1,2–2,3 GB`.
- **Mode `wasm-only`:** Bila backend tidak terhubung, layar `/chaos-lab` menampilkan status jelas *"Memerlukan Backend Go + PG16 (profil `dev-light`)"* beserta perintah Quickstart yang bisa disalin — tidak memalsukan hasil pengujian server.
- **Lazy Loading:** Halaman `/chaos-lab` dan grafik `Recharts` dipisah ke chunk terpisah agar tidak membebani bundle awal aplikasi.

## 5. Kasus Tepi (*Edge Cases*)
- **Pengguna menutup tab saat run berjalan:** Goroutine simulator tetap terikat `context.WithTimeout` sehingga otomatis berhenti bersih dan tidak bocor (*no goroutine leak*).
- **Klik ganda tombol *Jalankan Simulasi*:** Hanya 1 run aktif diperbolehkan pada `tenant_chaos_lab` dalam satu waktu (permintaan kedua mendapat HTTP `409 Conflict`).
- **Putus koneksi SSE sementara:** Browser otomatis mencoba *reconnect* menggunakan `EventSource` dengan `Last-Event-ID`.
