# Sistem Informasi Pelayanan & Arsip DinsosP3AP2KB (MPP)

Aplikasi web internal untuk loket pelayanan **Dinas Sosial P3AP2KB** guna mempercepat penginputan data warga, pencetakan bukti fisik surat rekomendasi beserta surat pernyataan secara otomatis (PDF A4), pengarsipan bukti pengaduan WhatsApp, serta pelaporan rekapitulasi bulanan.

> **Status Projek:** Tahap 0 selesai & **T1.1** (Inisialisasi Laravel 12, dependency, konfigurasi MySQL Laragon/SQLite test, & Git lokal) selesai. Menunggu verifikasi pengguna untuk lanjut ke **T1.2**.

---

## Ringkasan 7 Layanan Inti

Aplikasi mengelola **7 layanan inti** dalam dua alur kerja sesuai praktik loket:

### A. 6 Layanan Rekomendasi (Tatap Muka -> Cetak PDF A4 Gabungan 2 Halaman)
1. **Rekomendasi Permohonan Bantuan Biaya Berobat / Aktivasi Jaminan Kesehatan APBD (Bantuan BPJS)** (`bpjs_apbd`)
2. **Rekomendasi Permohonan Bantuan Pendidikan** (`pendidikan`)
3. **Rekomendasi Bantuan Sosial dan Ekonomi** (`bansos_ekonomi`)
4. **Rekomendasi Permohonan Biaya Pendampingan (Mendampingi Orang di RS)** (`biaya_pendampingan`)
5. **Rekomendasi Permohonan Reaktivasi PBI APBN** (`reaktivasi_pbi`)
6. **Rekomendasi Permohonan Bantuan Alat Bantu** (`alat_bantu`)

Setiap layanan rekomendasi mencakup auto-fill Master Warga via NIK, pemisahan Pengadu & Penerima Manfaat (jika berbeda), checklist persyaratan fisik (tanpa upload), penomoran surat otomatis (bisa diedit manual), dan cetak **1 file PDF A4** (Halaman 1 Surat Rekomendasi + Halaman 2 Surat Pernyataan).

### B. 1 Layanan Pengaduan Masyarakat via WhatsApp (Arsip Upload File)
7. **Pengaduan Masyarakat** (`pengaduan_masyarakat`) — tanpa cetak surat, tanpa surat pernyataan, dan tanpa nomor surat dinas. Petugas cukup mencatat tanggal upload, data pelapor/No. WA, keterangan, dan mengunggah file bukti (JPG/PNG/PDF) ke penyimpanan terautentikasi.

---

## Tech Stack

| Lapisan | Teknologi |
|---|---|
| Backend | Laravel 12 (PHP >= 8.2, terdeteksi PHP 8.3.29) |
| Database | MySQL (Laragon lokal) / SQLite `:memory:` (PHPUnit) |
| Frontend | Laravel Blade + Alpine.js 3 + Tailwind CSS v4 (layout TailAdmin) |
| Palet Tema | Deep Navy `#304B8E`, Steel Blue `#4688BD`, Sky Cyan `#83D7EA`, Warm Ivory `#F0EFE0` |
| Grafik | ApexCharts |
| Cetak PDF | `barryvdh/laravel-dompdf` (A4 portrait & landscape) |
| Export Excel | `phpoffice/phpspreadsheet` (`.xlsx`) |

---

## Peta Dokumentasi Projek

| File | Isi & Tujuan |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Aturan kerja wajib untuk AI coding agent saat mengeksekusi projek ini |
| [`docs/PRD.md`](docs/PRD.md) | Product Requirements Document, 7 layanan, hak akses 2 role, & alur bisnis |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Arsitektur sistem, struktur folder Laravel, keamanan, & konvensi teknis |
| [`docs/DATABASE.md`](docs/DATABASE.md) | Diagram ERD (Mermaid), detail 8 tabel, relasi, & skema JSON per layanan |
| [`docs/UI-TAILADMIN.md`](docs/UI-TAILADMIN.md) | Desain palet warna custom, menu sidebar, daftar halaman, & interaksi Alpine.js |
| [`docs/TEMPLATE-PDF.md`](docs/TEMPLATE-PDF.md) | Blueprint PDF A4 gabungan (6 Rekomendasi + Pernyataan) & catatan analisa contoh dokumen |
| [`docs/TASK.md`](docs/TASK.md) | Daftar 24 micro-task spesifik bertahap (Tahap 0–8) & cara cek tiap checkpoint |

---

## Rencana Cara Instalasi & Menjalankan (Laragon)

*(Akan aktif setelah Fase 1 selesai dieksekusi)*

```bash
# 1. Masuk ke direktori projek
cd c:\laragon\www\mpp

# 2. Install dependency PHP & JavaScript
composer install
npm install

# 3. Konfigurasi environment & database MySQL Laragon
cp .env.example .env
php artisan key:generate
# Sesuaikan DB_DATABASE=mpp di file .env

# 4. Migrasi, seeder data awal, & storage link (untuk logo kop surat)
php artisan migrate --seed
php artisan storage:link

# 5. Build aset Tailwind & jalankan server / akses via Laragon
npm run build
php artisan test
```
