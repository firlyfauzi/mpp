# Daftar Micro-Task Bertahap (TASK.md)

Dokumen ini memecah pembangunan aplikasi **Sistem Informasi Pelayanan & Arsip DinsosP3AP2KB (MPP)** menjadi **24 micro-task yang sangat spesifik**.

> **Aturan Eksekusi Wajib (lihat `AGENTS.md`):**
> - **1 Micro-Task = 1 Checkpoint:** Agen mengerjakan tepat **1 micro-task**, lalu **BERHENTI** dan memberikan laporan + panduan cek manual di browser.
> - **Baca Dokumen Dulu:** Sebelum mulai tiap micro-task, agen wajib membaca dokumen acuan yang tertera.
> - **Living Documentation:** Setiap revisi di tengah jalan wajib ikut memperbarui dokumen `.md` terkait.
> - **Git Aman:** Tidak ada commit/push otomatis; setelah micro-task disetujui, agen bertanya dulu dan memberi pilihan pesan commit.

---

## Tahap 0 — Dokumentasi & Finalisasi Template (Sebelum Coding)

- [x] **T0.1 — Dokumentasi Awal Projek (8 File `.md`)**
  - *Status:* Selesai (`README.md`, `AGENTS.md`, `PRD.md`, `ARCHITECTURE.md`, `DATABASE.md`, `UI-TAILADMIN.md`, `TEMPLATE-PDF.md`, `TASK.md`).
- [x] **T0.2 — Diskusi & Review Dokumentasi Bersama Pengguna**
  - *Status:* Selesai — menyepakati snapshot identitas JSON pada arsip surat, 4 status (`draft`, `dicetak`, `selesai` terkunci dari edit, `dibatalkan` dengan alasan opsional & re-open), aturan syarat wajib (`is_wajib` boleh Draft, blokir Cetak), serta jejak petugas (`updated_by`, `selesai_at`, `selesai_by`).
- [x] **T0.3 — Analisa Contoh Dokumen Word Resmi Kantor**
  - *Status:* Selesai — 7 file Word resmi DINSOSP3AP2KB Kabupaten Banjar telah dianalisa; `docs/DATABASE.md`, `docs/TEMPLATE-PDF.md`, `docs/PRD.md`, dan `docs/UI-TAILADMIN.md` difinalkan (nomor `400.9/{II..VII}/{urut}/DINSOSP3AP2KB` per layanan/tahun, `tujuan_surat`, `lokasi_pelayanan`, `nomor_sktm`, `status_dtsen` + `desil_dtsen`, 3 halaman wajib utk Biaya Pendampingan dengan SK Hasil Verifikasi, mode TTE BSrE/TTD Basah, `ON DELETE RESTRICT`, & `snapshot_pejabat`).

---

## Tahap 1 — Fondasi Projek, Tema TailAdmin & Autentikasi

- [x] **T1.1 — Inisialisasi Laravel 12, Dependency & Konfigurasi Database**
  - *Acuan:* `AGENTS.md`, `docs/ARCHITECTURE.md`
  - *Target:* Install Laravel 12 di `c:\laragon\www\mpp` (tanpa menghapus `docs/`), pasang `barryvdh/laravel-dompdf`, `phpoffice/phpspreadsheet`, Tailwind CSS v4, Alpine.js 3, ApexCharts; set `.env` MySQL Laragon (`APP_TIMEZONE=Asia/Makassar`, `APP_LOCALE=id`) & `phpunit.xml` SQLite `:memory:`; amankan `docs/contoh-surat/` di `.gitignore` & `git init`.
  - *Cara Cek:* `php artisan test` hijau, `npm run build` sukses, halaman awal Laravel bisa dibuka di browser.

- [ ] **T1.2 — Token Palet Warna Custom & Shell Layout TailAdmin**
  - *Acuan:* `docs/UI-TAILADMIN.md`
  - *Target:* Konfigurasi `@theme` Tailwind v4 (`#304B8E`, `#4688BD`, `#83D7EA`, `#F0EFE0`), buat `layouts/app.blade.php` dengan Sidebar Deep Navy (4 grup menu + dropdown 6 layanan + collapse Alpine.js), Topbar putih, canvas Warm Ivory, dan komponen UI dasar (`badge`, `alert`, `stat-card`).
  - *Cara Cek:* Buka halaman demo shell di browser -> verifikasi warna, responsivitas mobile/desktop, dan buka-tutup dropdown 6 layanan di sidebar.

- [ ] **T1.3 — Migrasi Role Pengguna, Middleware Akses & Halaman Login**
  - *Acuan:* `docs/PRD.md` (Bagian 3), `docs/DATABASE.md` (2.1), `docs/ARCHITECTURE.md` (Bagian 3)
  - *Target:* Migrasi `role` (`admin`/`petugas`) & `is_active` pada `users`, `UserRole` enum, middleware `role` & `active`, `AdminUserSeeder` (`admin@dinsos.local` & `petugas@dinsos.local`), `AuthController`, halaman `auth/login.blade.php` bertema Navy/Ivory, serta `AuthAndRoleAccessTest`.
  - *Cara Cek:* Login sebagai Admin (menu Administrasi tampil) vs Petugas (menu Administrasi tersembunyi & akses langsung URL admin kena `403`), uji logout & user nonaktif.

---

## Tahap 2 — Master Data Administrasi (Khusus Admin)

- [ ] **T2.1 — Enum `JenisLayanan` & Helper `IndonesianFormat`**
  - *Acuan:* `docs/DATABASE.md` (Bagian 3), `docs/PRD.md` (4.1)
  - *Target:* Buat `JenisLayanan` (6 layanan + label, field khusus, aturan validasi, nama view PDF) dan `IndonesianFormat` (bulan Romawi, tanggal Indonesia, `sanitizeNik`) beserta unit test.
  - *Cara Cek:* Jalankan unit test helper & enum.

- [ ] **T2.2 — Modul Pengaturan Instansi (Kop Surat, Logo & Format Nomor Surat)**
  - *Acuan:* `docs/DATABASE.md` (2.5), `docs/UI-TAILADMIN.md` (3.6)
  - *Target:* Migrasi & model `pengaturan`, seeder nilai awal, `PengaturanController`, halaman form `/pengaturan` dengan upload & preview logo instansi serta live preview format nomor surat via Alpine.js + feature test (termasuk blokir `403` untuk Petugas).
  - *Cara Cek:* Login Admin -> buka `/pengaturan` -> ubah nama dinas/kota, upload logo, cek live preview nomor surat, simpan & refresh.

- [ ] **T2.3 — Modul Master Pejabat Penandatangan**
  - *Acuan:* `docs/DATABASE.md` (2.3), `docs/UI-TAILADMIN.md` (3.6)
  - *Target:* Migrasi & model `pejabat`, seeder pejabat awal, CRUD `/pejabat` dengan logika transaksional hanya 1 pejabat `is_default = true` + feature test.
  - *Cara Cek:* Login Admin -> tambah 2 pejabat, ubah pejabat default -> pastikan hanya 1 yang berstatus Default.

- [ ] **T2.4 — Modul Master Checklist Persyaratan Fisik (per 6 Layanan)**
  - *Acuan:* `docs/DATABASE.md` (2.4), `docs/UI-TAILADMIN.md` (3.6)
  - *Target:* Migrasi & model `persyaratan`, seeder checklist standar untuk 6 layanan, CRUD `/persyaratan` dengan filter per layanan & pengurutan + feature test.
  - *Cara Cek:* Login Admin -> buka `/persyaratan` -> filter per layanan, tambah/edit/nonaktifkan item persyaratan fisik.

---

## Tahap 3 — Master Warga & Auto-Fill NIK

- [ ] **T3.1 — Skema Master Warga, Normalisasi NIK & `WargaUpsertService`**
  - *Acuan:* `docs/DATABASE.md` (2.2), `docs/ARCHITECTURE.md`
  - *Target:* Migrasi `warga` (NIK 16 digit unique), model & factory `Warga`, `WargaUpsertService`, Form Request dengan normalisasi NIK/No. KK (hapus spasi/tanda baca).
  - *Cara Cek:* Jalankan test normalisasi NIK & upsert warga.

- [ ] **T3.2 — Halaman CRUD Master Warga & Endpoint JSON Auto-Fill NIK**
  - *Acuan:* `docs/UI-TAILADMIN.md` (3.4), `docs/PRD.md`
  - *Target:* `WargaController` (index dengan pencarian NIK/KK/Nama/Kelurahan, create, edit, show, destroy khusus Admin), `WargaLookupController` (`GET /api/warga/cari-nik`), tampilan TailAdmin + `WargaManagementTest`.
  - *Cara Cek:* Tambah warga dengan NIK berspasi -> tersimpan bersih 16 digit; uji pencarian tabel & uji Petugas tidak melihat/bisa menekan Hapus (`403`).

---

## Tahap 4 — Layanan Rekomendasi (6 Layanan Inti)

- [ ] **T4.1 — Skema Tabel `pelayanan` & `NomorSuratGenerator` Anti-Bentrok**
  - *Acuan:* `docs/DATABASE.md` (3.6), `docs/ARCHITECTURE.md` (Bagian 4)
  - *Target:* `StatusPelayanan` enum (`draft`, `dicetak`, `selesai`, `dibatalkan`), migrasi `pelayanan` (`SoftDeletes`, `kode_layanan_romawi`, `sifat_surat`, `lampiran_surat`, `tujuan_surat`, `lokasi_pelayanan`, `nomor_sktm`, `snapshot_pemohon`, `snapshot_penerima`, `snapshot_pejabat`, `updated_by`, `selesai_at`, `selesai_by`, `dibatalkan_at`, `alasan_batal`, `ON DELETE RESTRICT`), model & factory, `NomorSuratGenerator` (`400.9/{kode_layanan}/{urut}/DINSOSP3AP2KB`, urutan terpisah per `(jenis_layanan, tahun)`, cek `withTrashed()`, auto-advance saat bentrok bersamaan) + `NomorSuratGeneratorTest`.
  - *Cara Cek:* Jalankan unit test `NomorSuratGeneratorTest` (verifikasi urutan terpisah per layanan `II`–`VII`, bentrok otomatis, & reset tahun baru).

- [ ] **T4.2 — Backend Simpan, Snapshot, Kunci Edit & Validasi Dinamis 6 Layanan**
  - *Acuan:* `docs/PRD.md` (4.1), `docs/DATABASE.md` (Bagian 3)
  - *Target:* `StorePelayananRequest` & `UpdatePelayananRequest` (validasi dinamis `detail.*` sesuai 6 layanan, opsional Penerima bila `sama_dengan_pemohon = true`, unik manual nomor surat), `PelayananController` dalam `DB::transaction()` (simpan `snapshot_pemohon`/`snapshot_penerima`, catat `updated_by`, blokir edit saat status `selesai`, aksi `selesai` catat `selesai_at`/`selesai_by`, aksi `dibatalkan` dengan `alasan_batal` opsional & re-open ke `draft`) + `PelayananWorkflowTest`.
  - *Cara Cek:* Jalankan `PelayananWorkflowTest` (verifikasi 1 warga vs 2 warga, snapshot tersimpan, tolak edit saat `selesai`, batal & re-open, auto-advance vs duplikat manual).

- [ ] **T4.3 — Halaman Form Input & Edit Dinamis 6 Layanan (Alpine.js)**
  - *Acuan:* `docs/UI-TAILADMIN.md` (3.2)
  - *Target:* Halaman `pelayanan/create.blade.php` & `edit.blade.php` dengan Alpine.js: ganti jenis layanan -> field khusus & checklist persyaratan fisik (`Wajib`/`Opsional`) berubah otomatis; peringatan kuning & kunci tombol **Simpan & Cetak PDF** jika syarat wajib belum lengkap (tetap boleh **Simpan Draft**); ketik NIK 16 digit -> auto-fill dari Master Warga; checkbox *"Penerima manfaat sama dengan pengadu"*; preview & edit manual Nomor Surat.
  - *Cara Cek:* Buka `/pelayanan/create` -> uji ganti ke semua 6 layanan, uji syarat wajib belum lengkap (Draft bisa, Cetak terkunci), ketik NIK terdaftar (auto-fill jalan), matikan centang Penerima sama dengan Pengadu, lalu simpan.

- [ ] **T4.4 — Halaman Daftar Arsip, Filter & Detail Layanan Rekomendasi**
  - *Acuan:* `docs/UI-TAILADMIN.md` (3.2)
  - *Target:* Halaman `pelayanan/index.blade.php` (terhubung ke 6 sub-menu sidebar `?jenis=...`, default menyembunyikan status `Dibatalkan`, filter status/tanggal/pencarian No. Surat/NIK/Nama) dan `pelayanan/show.blade.php` (tampilkan snapshot identitas, checklist, jejak petugas `updated_by`/`selesai_by`, tombol **Tandai Selesai** -> mengunci edit, modal **Batalkan** dengan alasan opsional, tombol **Aktifkan ke Draft**, tombol Cetak PDF, Hapus khusus Admin) + tampilkan riwayat layanan di halaman Detail Warga.
  - *Cara Cek:* Klik masing-masing 6 sub-menu di sidebar Deep Navy, uji batalkan (hilang dari default daftar, muncul di filter Dibatalkan), uji Tandai Selesai -> pastikan tombol Edit terkunci.

---

## Tahap 5 — Cetak PDF A4 Gabungan (Surat Rekomendasi + Surat Pernyataan)

- [ ] **T5.1 — Service Cetak PDF, Validasi Syarat Wajib, Kop Surat & Surat Pernyataan**
  - *Acuan:* `docs/TEMPLATE-PDF.md` (Bagian 1, 2.1, 3, 4)
  - *Target:* `PelayananPdfService` (DomPDF A4 portrait, validasi persyaratan `is_wajib` lengkap sebelum cetak, render dari `snapshot_pemohon`/`snapshot_penerima`, konversi logo base64 anti-crash, update `jumlah_cetak`, `dicetak_at`, dan `draft -> dicetak`, tolak cetak status `dibatalkan`), `PelayananCetakController`, `pdf/partials/kop-surat.blade.php`, `pdf/pelayanan-gabungan.blade.php`, dan `pdf/surat-pernyataan.blade.php`.
  - *Cara Cek:* Uji cetak saat syarat wajib kurang (harus ditolak rapi) -> lengkapi syarat -> cetak -> cek Kop Surat, Halaman 2 Surat Pernyataan, dan status otomatis `Draft -> Dicetak`.

- [ ] **T5.2 — Template Halaman 1 untuk Layanan 1–3 (`bpjs_apbd`, `pendidikan`, `bansos_ekonomi`)**
  - *Acuan:* `docs/TEMPLATE-PDF.md` (Bagian 2.3 — sudah selaras dengan contoh dokumen Word resmi)
  - *Target:* 3 partial Blade PDF + pengujian render PDF masing-masing layanan.
  - *Cara Cek:* Buat & cetak masing-masing 1 contoh untuk BPJS APBD, Pendidikan, dan Bansos Ekonomi -> cek kerapian tata letak A4 & kesesuaian redaksi dengan dokumen kantor.

- [ ] **T5.3 — Template Layanan 4–6 (`biaya_pendampingan` 3 Hal + SK Verifikasi, `reaktivasi_pbi`, `alat_bantu`)**
  - *Acuan:* `docs/TEMPLATE-PDF.md` (Bagian 3.3 & 4 — selaras dokumen Word resmi)
  - *Target:* 3 partial Blade PDF + `pdf/rekomendasi/sk-hasil-verifikasi.blade.php` (halaman 2 wajib khusus `biaya_pendampingan` sehingga menghasilkan 3 halaman A4 gabungan) + melengkapi `PelayananCetakPdfTest` untuk seluruh 6 layanan.
  - *Cara Cek:* Cetak masing-masing 1 contoh untuk Biaya Pendampingan (cek 3 halaman rapi: Rekomendasi + SK Verifikasi + Pernyataan), Reaktivasi PBI JK (2 halaman format Surat Keterangan), dan Alat Bantu (2 halaman).

---

## Tahap 6 — Modul Pengaduan Masyarakat via WhatsApp

- [ ] **T6.1 — Skema & Backend Pengaduan WA + Private Storage Lampiran**
  - *Acuan:* `docs/PRD.md` (4.2), `docs/DATABASE.md` (2.7), `docs/ARCHITECTURE.md` (Bagian 4)
  - *Target:* `StatusPengaduan` enum (`baru`, `diproses`, `selesai`), migrasi & model `pengaduan_masyarakat` (`SoftDeletes`, `updated_by`) dan `pengaduan_lampiran`, validasi multi-file (`jpg,jpeg,png,pdf`, maks 5 MB), simpan ke disk `local`, `PengaduanController`, `PengaduanLampiranController` terautentikasi + `PengaduanMasyarakatTest`.
  - *Cara Cek:* Jalankan `PengaduanMasyarakatTest` (verifikasi file `.php` & >5MB ditolak, tamu tanpa login tidak bisa buka file, petugas tidak bisa hapus).

- [ ] **T6.2 — Halaman UI TailAdmin Pengaduan Masyarakat WA**
  - *Acuan:* `docs/UI-TAILADMIN.md` (3.3)
  - *Target:* Halaman `pengaduan/{index,create,edit,show}.blade.php` dengan input `tanggal_upload`, multi-file upload + preview nama/ukuran file Alpine.js, preview gambar & tautan unduh PDF di halaman detail, filter tanggal & status.
  - *Cara Cek:* Buka `/pengaduan/create` -> unggah foto + PDF sekaligus -> buka halaman detail -> cek preview & tombol unduh berfungsi saat login dan tertolak saat logout.

---

## Tahap 7 — Manajemen Pengguna (Admin Only)

- [ ] **T7.1 — Halaman CRUD Akun Pengguna & Proteksi Anti Self-Lockout**
  - *Acuan:* `docs/UI-TAILADMIN.md` (3.6), `docs/ARCHITECTURE.md` (Bagian 4)
  - *Target:* `UserController`, Form Requests, halaman `users/{index,create,edit}.blade.php`, toggle aktif/nonaktif dengan proteksi Admin tidak bisa menonaktifkan dirinya sendiri + `UserManagementTest`.
  - *Cara Cek:* Login Admin -> buat akun petugas baru, uji login akun tersebut, nonaktifkan dari Admin -> pastikan akun petugas langsung tidak bisa login.

---

## Tahap 8 — Dashboard Statistik & Laporan Rekapitulasi

- [ ] **T8.1 — `LaporanQueryService` & Halaman Dashboard TailAdmin (ApexCharts)**
  - *Acuan:* `docs/UI-TAILADMIN.md` (3.1), `docs/PRD.md`
  - *Target:* `LaporanQueryService` menggabungkan 6 Rekomendasi + Pengaduan WA (mengecualikan `softDeleted` dan status `dibatalkan` dari total aktif), `DashboardController`, halaman `dashboard/index.blade.php` (4 KPI card, grafik tren bulanan & distribusi 7 layanan dengan palet `#304B8E`, `#4688BD`, `#83D7EA`, tabel aktivitas terbaru).
  - *Cara Cek:* Buka `/` -> cek angka KPI, interaksi hover grafik ApexCharts, dan daftar aktivitas terbaru.

- [ ] **T8.2 — Halaman Laporan Rekapitulasi + Filter Gabungan 7 Layanan**
  - *Acuan:* `docs/UI-TAILADMIN.md` (3.5)
  - *Target:* `LaporanController::index()`, halaman `laporan/index.blade.php` dengan filter tanggal, pilihan 7 layanan / Semua, status, kartu ringkasan per layanan, dan tabel pratinjau.
  - *Cara Cek:* Uji berbagai kombinasi filter tanggal & jenis layanan (termasuk rentang tanggal yang datanya kosong).

- [ ] **T8.3 — Export Rekap ke Excel (`.xlsx`) via PhpSpreadsheet & PDF Landscape**
  - *Acuan:* `docs/TEMPLATE-PDF.md` (Bagian 5), `docs/ARCHITECTURE.md`
  - *Target:* `RekapExcelExport` (3 sheet: Ringkasan, Layanan Rekomendasi, Pengaduan WA), `pdf/rekap-laporan.blade.php` (A4 landscape), endpoint `laporan.export.excel` & `laporan.export.pdf`, serta `DashboardAndLaporanTest`.
  - *Cara Cek:* Klik Export Excel -> buka file `.xlsx` di Excel/LibreOffice (cek 3 sheet & lebar kolom); klik Export PDF -> cek kerapian tabel landscape & Kop Surat.

- [ ] **T8.4 — Verifikasi Akhir Menyeluruh & Audit Sinkronisasi Dokumentasi**
  - *Acuan:* Seluruh 8 file `.md` + `AGENTS.md`
  - *Target:* Jalankan seluruh suite `php artisan test`, `npm run build`, cek ulang semua 5 item *Review Focus*, pastikan seluruh checklist `docs/TASK.md` dan dokumentasi `.md` 100% sinkron dengan hasil akhir aplikasi.
  - *Cara Cek:* Uji skenario end-to-end lengkap sebagai Petugas Loket & sebagai Admin di browser Laragon.
