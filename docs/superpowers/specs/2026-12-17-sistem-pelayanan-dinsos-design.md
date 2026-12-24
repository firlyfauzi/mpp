# Desain Sistem Informasi Pelayanan & Arsip DinsosP3AP2KB (MPP)

**Tanggal:** 2026-12-17  
**Status:** Disepakati melalui sesi diskusi (`/grill-me`) — belum dieksekusi

---

## 1. Tujuan & Latar Belakang

Membangun aplikasi web internal untuk loket pelayanan **DinsosP3AP2KB** guna menggantikan proses input manual di Microsoft Word menjadi alur formulir web terstruktur dengan cetak bukti fisik instan (PDF A4) dan pengarsipan otomatis untuk kebutuhan rekapitulasi dinas.

---

## 2. Stack Teknologi & Batasan Global

- **Backend:** Laravel 12 (PHP >= 8.2; lingkungan lokal terdeteksi PHP 8.3.29, Composer 2.9.2)
- **Database:** MySQL (Laragon lokal); SQLite `:memory:` untuk automated testing (`php artisan test`)
- **Frontend:** Laravel Blade + Alpine.js 3 + Tailwind CSS v4 (berbasis layout & komponen TailAdmin) + ApexCharts untuk grafik dashboard
- **PDF Engine:** `barryvdh/laravel-dompdf` (kertas A4)
- **Excel Export:** `phpoffice/phpspreadsheet` (format `.xlsx` untuk laporan rekap)
- **Bahasa UI & Dokumen:** Bahasa Indonesia penuh (label form, pesan validasi, status, kop/redaksi surat)
- **Zona Waktu & Format:** `Asia/Makassar` / mengikuti config aplikasi (`APP_TIMEZONE`), format tanggal dokumen Indonesia (`17 Desember 2026`), NIK & No. KK tepat 16 digit numerik

---

## 3. Ruang Lingkup 7 Layanan Inti

Aplikasi mengelola **7 layanan inti** yang terbagi menjadi **2 alur kerja berbeda** sesuai praktik lapangan di loket pelayanan:

### A. 6 Layanan Rekomendasi (Tatap Muka -> Cetak PDF A4 Gabungan 2 Halaman)

| Kode Enum | Nama Resmi Layanan | Field Khusus (`detail_layanan`) |
|---|---|---|
| `bpjs_apbd` | Rekomendasi Permohonan Bantuan Biaya Berobat / Aktivasi Jaminan Kesehatan APBD (Bantuan BPJS) | `nama_faskes` (wajib), `diagnosa` (wajib), `jenis_perawatan` (`rawat_jalan` \| `rawat_inap`, wajib), `no_bpjs` (opsional), `kelas_rawat` (opsional) |
| `pendidikan` | Rekomendasi Permohonan Bantuan Pendidikan | `nama_sekolah` (wajib), `jenjang` (`SD` \| `SMP` \| `SMA/SMK` \| `Perguruan Tinggi`, wajib), `nisn_nim` (opsional), `kelas_semester` (opsional), `keperluan_bantuan` (wajib) |
| `bansos_ekonomi` | Rekomendasi Bantuan Sosial dan Ekonomi | `jenis_bantuan` (wajib), `alasan_permohonan` (wajib), `penghasilan_per_bulan` (opsional), `jumlah_tanggungan` (opsional, integer) |
| `biaya_pendampingan` | Rekomendasi Permohonan Biaya Pendampingan (Mendampingi Orang di RS) | `nama_rumah_sakit` (wajib), `diagnosa_pasien` (wajib), `tanggal_mulai_rawat` (wajib, date), `lama_rawat_hari` (opsional, integer), `tujuan_rujukan` (opsional) |
| `reaktivasi_pbi` | Rekomendasi Permohonan Reaktivasi PBI APBN | `no_kartu_kis` (wajib), `nama_faskes_tujuan` (wajib), `alasan_reaktivasi` (wajib), `diagnosa_singkat` (opsional) |
| `alat_bantu` | Rekomendasi Permohonan Bantuan Alat Bantu | `jenis_alat_bantu` (wajib), `kondisi_medis` (wajib), `keterangan_tambahan` (opsional) |

**Alur Kerja 6 Layanan Rekomendasi:**
1. Pengadu datang ke loket membawa persyaratan fisik.
2. Petugas memilih jenis layanan -> field tambahan & daftar **checklist persyaratan fisik** (tanpa upload file) menyesuaikan otomatis.
3. Petugas memasukkan NIK Pemohon -> sistem mencari otomatis ke **Master Warga** (`GET /api/warga/cari-nik`). Jika ditemukan, seluruh data identitas terisi otomatis; jika belum ada, petugas mengisi manual dan data otomatis tersimpan ke Master Warga saat form disubmit.
4. Jika penerima manfaat berbeda dengan pemohon (misal keluarga menguruskan untuk pasien/siswa), petugas menghapus centang **"Penerima manfaat sama dengan pemohon"** lalu mengisi identitas Penerima Manfaat (juga mendukung auto-fill NIK) beserta `hubungan_pemohon`.
5. **Nomor Surat** terisi otomatis sesuai format di Pengaturan (misal `460/001/DINSOSP3AP2KB/XII/2026`), tetap bisa diedit manual untuk nomor sisipan. **Pejabat Penandatangan** otomatis memilih pejabat default yang aktif dan dapat diganti per transaksi.
6. Petugas memilih **Simpan Draft** atau **Simpan & Cetak PDF**.
7. **Cetak PDF A4 (`barryvdh/laravel-dompdf`)** selalu menghasilkan **1 file PDF gabungan (2 halaman A4 portrait)**:
   - **Halaman 1:** Surat Rekomendasi resmi (Kop Surat Dinas dari Pengaturan, Nomor Surat, Data Pemohon & Penerima Manfaat, Isi/Detail sesuai layanan, Tanggal & Tanda Tangan Pejabat).
   - **Halaman 2:** Surat Pernyataan untuk ditandatangani oleh Pemohon/Pengadu (Identitas Pemohon, pernyataan kebenaran data & pertanggungjawaban, tempat/tanggal, kotak Materai Rp 10.000 & tanda tangan).
8. Setiap kali PDF dicetak, sistem otomatis mencatat `dicetak_at = now()`, menambah `jumlah_cetak`, dan mengubah status dari `draft` menjadi `dicetak`. Status dapat ditandai `selesai` setelah proses penyerahan selesai.

### B. 1 Layanan Pengaduan Masyarakat (via WhatsApp Pelayanan -> Arsip Upload File)

- **Kode:** `pengaduan_masyarakat`
- **Tanpa surat rekomendasi, tanpa surat pernyataan, tanpa nomor surat resmi.**
- **Data yang dicatat:**
  - `tanggal_upload` (wajib, default tanggal hari ini, bisa diubah)
  - `nama_pelapor` (wajib)
  - `no_whatsapp` (opsional)
  - `keterangan` (opsional)
  - `status` (`baru` \| `diproses` \| `selesai`, default `baru`)
  - **Upload Lampiran** (1 atau beberapa file bukti WA: `jpg`, `jpeg`, `png`, `pdf`, maksimal `5 MB` per file)
- **Keamanan File:** Disimpan pada private storage (`storage/app/private/pengaduan/...`) dan hanya dapat dilihat/diunduh melalui route terautentikasi (`middleware('auth')`) agar data pribadi warga (foto KTP/chat WA) tidak terbuka ke publik.

---

## 4. Peran Pengguna & Hak Akses (2 Role)

| Fitur / Modul | `admin` | `petugas` (Petugas Loket) |
|---|---|---|
| Dashboard & Statistik | Ya | Ya |
| 6 Layanan Rekomendasi (Buat, Edit, Cetak PDF, Ubah Status) | Ya | Ya |
| Hapus Data Pelayanan Rekomendasi | Ya (soft delete) | Tidak (`403`) |
| Pengaduan Masyarakat WA (Buat, Edit, Upload/Unduh Lampiran, Ubah Status) | Ya | Ya |
| Hapus Pengaduan Masyarakat / Lampiran | Ya | Tidak (`403`) |
| Master Warga (Lihat, Tambah, Edit, Cari NIK) | Ya | Ya |
| Hapus Master Warga | Ya | Tidak (`403`) |
| Laporan Rekapitulasi & Export Excel (`.xlsx`) / PDF | Ya | Ya |
| Master Pejabat Penandatangan | Ya | Tidak (`403`) |
| Master Checklist Persyaratan per Layanan | Ya | Tidak (`403`) |
| Pengaturan Instansi (Kop Surat, Logo, Format Nomor Surat) | Ya | Tidak (`403`) |
| Manajemen Akun Pengguna | Ya | Tidak (`403`) |

---

## 5. Skema Database

1. **`users`**
   - `id`, `name`, `email` (unique), `password`, `role` (`admin` \| `petugas`, default `petugas`), `is_active` (bool, default `true`), `remember_token`, `timestamps`
2. **`warga`**
   - `id`, `nik` (`char(16)`, unique), `no_kk` (`char(16)`, nullable), `nama` (`string(150)`), `tempat_lahir` (`string(100)`), `tanggal_lahir` (`date`), `jenis_kelamin` (`L` \| `P`), `alamat` (`text`), `rt` (`string(5)`, nullable), `rw` (`string(5)`, nullable), `kelurahan` (`string(100)`), `kecamatan` (`string(100)`), `pekerjaan` (`string(100)`, nullable), `no_hp` (`string(30)`, nullable), `status_dtks` (`boolean`, default `false`), `timestamps`
3. **`pejabat`**
   - `id`, `nama` (`string(150)`), `nip` (`string(30)`), `jabatan` (`string(150)`), `pangkat_golongan` (`string(100)`, nullable), `is_default` (`boolean`, default `false`), `is_active` (`boolean`, default `true`), `timestamps`
4. **`persyaratan`**
   - `id`, `jenis_layanan` (`string(50)`, indexed), `nama_dokumen` (`string(200)`), `is_wajib` (`boolean`, default `true`), `urutan` (`unsignedSmallInteger`, default `1`), `is_active` (`boolean`, default `true`), `timestamps`
5. **`pengaturan`**
   - `id`, `key` (`string(100)`, unique), `value` (`text`, nullable), `timestamps`
   - Kunci standar: `nama_pemda`, `nama_dinas`, `alamat_dinas`, `telepon_dinas`, `email_dinas`, `website_dinas`, `kota_surat`, `logo_path`, `format_nomor_surat`, `kode_klasifikasi_default`
6. **`pelayanan`**
   - `id`, `nomor_surat` (`string(100)`, unique), `nomor_urut` (`unsignedInteger`), `tahun` (`unsignedSmallInteger`), `jenis_layanan` (`string(50)`, indexed), `tanggal_pelayanan` (`date`, indexed), `pemohon_id` (FK `warga`), `penerima_manfaat_id` (FK `warga`), `sama_dengan_pemohon` (`boolean`, default `true`), `hubungan_pemohon` (`string(50)`, nullable), `pejabat_id` (FK `pejabat`), `petugas_id` (FK `users`), `uraian` (`text`, nullable), `detail_layanan` (`json`), `checklist_persyaratan` (`json`), `status` (`draft` \| `dicetak` \| `selesai`, default `draft`), `dicetak_at` (`timestamp`, nullable), `jumlah_cetak` (`unsignedInteger`, default `0`), `catatan` (`text`, nullable), `timestamps`, `softDeletes`
7. **`pengaduan_masyarakat`**
   - `id`, `tanggal_upload` (`date`, indexed), `nama_pelapor` (`string(150)`), `no_whatsapp` (`string(30)`, nullable), `keterangan` (`text`, nullable), `status` (`baru` \| `diproses` \| `selesai`, default `baru`), `petugas_id` (FK `users`), `timestamps`, `softDeletes`
8. **`pengaduan_lampiran`**
   - `id`, `pengaduan_id` (FK `pengaduan_masyarakat` `cascadeOnDelete`), `nama_asli` (`string(255)`), `path_file` (`string(255)`), `mime_type` (`string(100)`), `ukuran_bytes` (`unsignedBigInteger`), `timestamps`

---

## 6. Dashboard & Laporan Rekapitulasi

- **Dashboard (TailAdmin):**
  - Kartu ringkasan: Total Pelayanan Bulan Ini, Total Pengaduan WA Bulan Ini, Total Warga Terdaftar, Menunggu Cetak (`draft`).
  - Grafik batang/garis bulanan (ApexCharts): Tren jumlah pelayanan sepanjang tahun berjalan.
  - Grafik distribusi per 7 layanan (6 Rekomendasi + Pengaduan Masyarakat).
  - Tabel 10 aktivitas terbaru (rekomendasi terbaru + pengaduan terbaru).
- **Laporan Rekapitulasi (`/laporan`):**
  - Filter berdasarkan rentang tanggal (`tanggal_mulai`, `tanggal_selesai`), jenis layanan (Semua / salah satu dari 7 layanan), dan status.
  - Ringkasan agregat per jenis layanan + tabel rincian transaksi.
  - **Export Excel (`.xlsx`)** via `PhpSpreadsheet`: berisi sheet ringkasan per layanan + sheet rincian (terpisah atau gabungan dengan kolom jelas).
  - **Export PDF (A4 Landscape)** via `DomPDF`: Kop instansi + tabel rekap periode + blok mengetahui pejabat.

---

## 7. Catatan Implementasi & Penyesuaian Template Surat

Karena file template Word asli kantor belum dimasukkan ke repositori ini, sistem akan menyediakan template Blade PDF standar tata naskah dinas Indonesia yang rapi untuk keenam jenis Surat Rekomendasi dan Surat Pernyataan. Nantinya ketika file Word asli tersedia, penyesuaian redaksi paragraf cukup dilakukan pada file Blade di `resources/views/pdf/rekomendasi/*.blade.php` dan `resources/views/pdf/surat-pernyataan.blade.php` tanpa mengubah struktur database maupun alur logika aplikasi.
