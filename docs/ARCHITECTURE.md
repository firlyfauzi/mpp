# Arsitektur Sistem & Konvensi Teknis

Dokumen ini menjelaskan arsitektur teknis aplikasi **Sistem Informasi Pelayanan & Arsip DinsosP3AP2KB (MPP)** berbasis Laravel 12.

---

## 1. Gambaran Umum Arsitektur

Aplikasi menggunakan pola **Laravel Monolith (MVC + Service Layer)** dengan interaksi client-side ringan menggunakan **Alpine.js 3** tanpa SPA framework berat.

```mermaid
flowchart LR
    Browser["Browser Petugas / Admin (Blade + Alpine.js + Tailwind TailAdmin)"]
    Routes["routes/web.php (auth, active, role:admin)"]
    Controllers["Thin Controllers & FormRequests"]
    Services["Service Layer (NomorSurat, WargaUpsert, PelayananPdf, LaporanQuery, RekapExcel)"]
    Models["Eloquent Models (8 Tabel)"]
    DB[("MySQL / SQLite Test")]
    Storage[("Local Private Storage (Pengaduan) & Public Storage (Logo)")]

    Browser --> Routes --> Controllers --> Services --> Models --> DB
    Services --> Storage
```

---

## 2. Struktur Direktori Laravel

```text
app/
├── Enums/
│   ├── JenisLayanan.php         # 6 jenis layanan rekomendasi + aturan field khusus & view PDF
│   ├── StatusPelayanan.php      # draft, dicetak, selesai, dibatalkan
│   ├── StatusPengaduan.php      # baru, diproses, selesai
│   └── UserRole.php             # admin, petugas
├── Http/
│   ├── Controllers/
│   │   ├── AuthController.php
│   │   ├── DashboardController.php
│   │   ├── LaporanController.php
│   │   ├── PejabatController.php
│   │   ├── PelayananCetakController.php
│   │   ├── PelayananController.php
│   │   ├── PengaduanController.php
│   │   ├── PengaduanLampiranController.php
│   │   ├── PengaturanController.php
│   │   ├── PersyaratanController.php
│   │   ├── UserController.php
│   │   ├── WargaController.php
│   │   └── WargaLookupController.php
│   ├── Middleware/
│   │   ├── EnsureUserHasRole.php
│   │   └── EnsureUserIsActive.php
│   └── Requests/                # Validasi & normalisasi input (termasuk sanitasi NIK)
├── Models/                      # User, Warga, Pejabat, Persyaratan, Pengaturan, Pelayanan, PengaduanMasyarakat, PengaduanLampiran
├── Services/
│   ├── LaporanQueryService.php  # Agregasi lintas pelayanan + pengaduan_masyarakat
│   ├── NomorSuratGenerator.php  # Preview & alokasi nomor surat unik transaksional
│   ├── PelayananPdfService.php  # Render DomPDF A4 gabungan + catat metadata cetak
│   ├── RekapExcelExport.php     # Bangun workbook .xlsx via PhpSpreadsheet
│   └── WargaUpsertService.php   # Upsert Master Warga berbasis NIK 16 digit
└── Support/
    └── IndonesianFormat.php     # Bulan Romawi, tanggal Indonesia, sanitizeNik()

resources/
├── css/app.css                  # Tailwind v4 + token warna custom @theme (#304B8E, #4688BD, #83D7EA, #F0EFE0)
├── js/app.js                    # Alpine.js + ApexCharts helper
└── views/
    ├── layouts/                 # app.blade.php (TailAdmin shell), guest.blade.php
    ├── components/tailadmin/    # Komponen reusable (sidebar, topbar, stat-card, badge, modal, alert)
    ├── auth/
    ├── dashboard/
    ├── pelayanan/               # index, create, edit, show, partials/form-fields
    ├── pengaduan/               # index, create, edit, show
    ├── warga/                   # index, create, edit, show
    ├── pejabat/                 # index, form
    ├── persyaratan/             # index, form
    ├── pengaturan/              # edit
    ├── users/                   # index, create, edit
    ├── laporan/                 # index
    └── pdf/                     # pelayanan-gabungan, partials/kop-surat, rekomendasi/*.blade.php, surat-pernyataan, rekap-laporan
```

---

## 3. Peta Rute & Proteksi Middleware

| Grup Middleware | Prefix / Route | Deskripsi |
|---|---|---|
| `guest` | `GET /login`, `POST /login` | Halaman & proses login |
| `auth`, `active` | `POST /logout` | Logout |
| `auth`, `active` | `GET /` (`dashboard`) | Dashboard ringkasan & grafik |
| `auth`, `active` | `GET /api/warga/cari-nik` | Endpoint JSON internal untuk auto-fill NIK |
| `auth`, `active` | `/pelayanan` (`index`, `create`, `store`, `show`, `edit`, `update`, `status`, `cetak`) | Pengelolaan & cetak PDF 6 Layanan Rekomendasi |
| `auth`, `active` | `/pengaduan` (`index`, `create`, `store`, `show`, `edit`, `update`) + `/pengaduan/lampiran/{lampiran}` | Pengelolaan & unduh lampiran Pengaduan WA |
| `auth`, `active` | `/warga` (`index`, `create`, `store`, `show`, `edit`, `update`) | Master Warga |
| `auth`, `active` | `/laporan` (`index`, `export/excel`, `export/pdf`) | Laporan rekapitulasi & export |
| `auth`, `active`, `role:admin` | `DELETE /pelayanan/{pelayanan}`, `DELETE /pengaduan/{pengaduan}`, `DELETE /pengaduan/lampiran/{lampiran}`, `DELETE /warga/{warga}` | Hapus data (khusus Admin) |
| `auth`, `active`, `role:admin` | `/pejabat/*`, `/persyaratan/*`, `/pengaturan`, `/users/*` | Administrasi & Master Data |

---

## 4. Desain Keamanan & Ketahanan Sistem

1. **Private Storage untuk Lampiran Pengaduan WA:**
   - File disimpan via `Storage::disk('local')->putFile("pengaduan/{$tahun}/{$bulan}", $file)` di luar `public/`.
   - Hanya dapat dibuka lewat `PengaduanLampiranController::download()` di balik middleware `auth` & `active`.
   - Validasi ketat MIME & ekstensi (`jpg,jpeg,png,pdf`) serta ukuran maks `5120 KB` (5 MB) per file.
2. **Anti-Bentrok Nomor Surat (Concurrency Safety):**
   - `NomorSuratGenerator::allocate()` berjalan di dalam `DB::transaction()`.
   - Mengambil `max(nomor_urut)` dari `Pelayanan::withTrashed()->where('tahun', $tahun)` agar nomor dari data yang di-soft-delete tidak dipakai ulang.
   - Bila petugas tidak mengubah nomor secara manual (`is_manual_nomor = false`) dan preview nomor sudah terambil loket lain, sistem otomatis melompat ke nomor urut berikutnya yang tersedia.
   - Bila petugas mengubah nomor secara manual (`is_manual_nomor = true`), validasi `unique:pelayanan,nomor_surat` memastikan tidak terjadi duplikasi.
3. **Proteksi Admin Self-Lockout:**
   - Admin tidak dapat menonaktifkan akun dirinya sendiri atau menurunkan role-nya jika menjadi satu-satunya admin aktif.
4. **Ketahanan & Integritas Cetak PDF:**
   - Logo kop surat dikonversi menjadi base64 data URI hanya jika file benar-benar ada di disk `public`. Jika kosong/hilang, kop surat tetap dirender rapi tanpa gambar rusak atau error `500`.
   - `PelayananPdfService` memvalidasi bahwa seluruh persyaratan `is_wajib` aktif untuk layanan tersebut telah tercentang sebelum mengizinkan cetak PDF (`422` / redirect dengan pesan error jelas jika belum lengkap).
   - Data identitas pada PDF selalu dirender dari `snapshot_pemohon` & `snapshot_penerima` agar konsisten dengan bukti fisik asli.
5. **Penguncian Arsip Selesai & Jejak Petugas:**
   - Transaksi `pelayanan` berstatus `selesai` tidak dapat diubah melalui endpoint `edit`/`update` (mengembalikan `403` / redirect penolakan).
   - Perubahan data pada `pelayanan` dan `pengaduan_masyarakat` selalu mencatat `updated_by = auth()->id()`, serta `selesai_by` & `selesai_at` saat ditandai selesai.

---

## 5. Strategi Pengujian (Testing)

- Menggunakan PHPUnit dengan SQLite `:memory:` dan `RefreshDatabase` (cepat dijalankan di Laragon Windows).
- Cakupan wajib:
  - **Auth & Role Access:** guest redirect, user nonaktif ditolak, `petugas` mendapat `403` pada semua rute admin & hapus.
  - **Master Warga:** normalisasi NIK (spasi/tanda baca), lookup JSON ditemukan/tidak ditemukan.
  - **Nomor Surat:** format bulan Romawi, reset awal tahun, auto-advance saat bentrok, validasi gagal pada duplikat manual.
  - **6 Layanan Rekomendasi:** validasi field khusus per layanan, pemohon = penerima (1 warga) vs berbeda (2 warga), simpan snapshot identitas, kunci edit saat status `selesai`, status `dibatalkan` (alasan opsional) & re-open ke `draft`, catat `updated_by` / `selesai_by`.
  - **Cetak PDF:** blokir cetak jika persyaratan `is_wajib` belum lengkap (tetap boleh simpan Draft), respon `application/pdf` untuk semua 6 layanan (termasuk tanpa logo), render dari snapshot identitas, transisi status `draft -> dicetak`, cetak ulang `selesai` tidak menurunkan status.
  - **Pengaduan WA:** upload multi-file ke private storage, tolak `.php`/file > 5 MB, tolak guest download (`302`), tolak petugas hapus (`403`).
  - **Dashboard & Laporan:** agregasi lintas 2 tabel, pengecualian `softDeleted` dan status `dibatalkan` dari total aktif, export `.xlsx` & `.pdf` sukses meski periode kosong.
