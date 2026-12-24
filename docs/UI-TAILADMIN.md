# Spesifikasi UI TailAdmin, Palet Warna & Interaksi

Dokumen ini menjadi panduan visual dan antarmuka pengguna untuk membangun frontend **Laravel Blade + Alpine.js 3 + Tailwind CSS v4** berbasis struktur layout **TailAdmin**.

---

## 1. Palet Warna Custom (Token CSS `@theme`)

Aplikasi menggunakan palet warna khusus instansi yang menggantikan warna biru bawaan TailAdmin:

| Token | Hex | Nama | Peran & Aturan Kontras |
|---|---|---|---|
| `--color-brand-navy` | `#304B8E` | Deep Navy | **Warna Utama & Sidebar** — Background sidebar, tombol aksi utama (`Simpan`, `Cetak PDF`), heading utama. Kontras dengan teks `#FFFFFF` = **8.3:1 (WCAG AAA)**. |
| `--color-brand-blue` | `#4688BD` | Steel Blue | **Warna Sekunder** — Hover tombol/tautan, border aktif, tombol sekunder, seri 1 grafik ApexCharts. |
| `--color-brand-sky` | `#83D7EA` | Sky Cyan | **Aksen & Highlight** — Indikator/ikon menu aktif di sidebar gelap, focus ring input, badge info (wajib pakai teks `#304B8E`, jangan teks putih), seri 2 grafik ApexCharts. |
| `--color-brand-ivory` | `#F0EFE0` | Warm Ivory | **Canvas Background Halaman** — Latar belakang area konten utama agar terasa hangat dan nyaman di mata seharian di loket. |
| `--color-surface` | `#FFFFFF` | Pure White | **Card, Form Panel, Tabel & Topbar** — Menonjol bersih di atas canvas Warm Ivory dengan border tipis hangat (`#E2E0CE`). |
| `--color-ink` | `#1B2A4A` | Dark Navy Ink | Teks isi utama agar tetap selaras dengan nuansa Deep Navy. |
| `--color-ink-muted` | `#5B6B8A` | Muted Slate-Blue | Label sekunder, subtitle, timestamp, dan header tabel. |

**Status Semantic Badges (Kontras Tinggi):**
- `draft` / `baru`: Latar `#FEF3C7` (Amber lembut), teks `#92400E`
- `dicetak` / `diproses`: Latar `#E0F4F9` (tint `#83D7EA`), teks `#304B8E`
- `selesai`: Latar `#DCFCE7` (Emerald lembut), teks `#166534`
- `dibatalkan`: Latar `#F1F5F9` (Abu-abu lembut), teks `#475569`
- Aksi berbahaya / Hapus (Admin): `#DC2626`

**Mode Tampilan:**
- Default **Light Mode** dengan gaya **Sidebar Deep Navy (`#304B8E`)**, canvas **Warm Ivory (`#F0EFE0`)**, dan card/topbar **Putih (`#FFFFFF`)**.
- Sidebar responsif (dapat di-collapse di desktop dan menjadi drawer di layar kecil/tablet via Alpine.js).

---

## 2. Struktur Menu Sidebar (4 Grup + Dropdown 6 Rekomendasi)

```text
[Logo + "MPP DinsosP3AP2KB"]

UTAMA
 └─ Dashboard (/)

PELAYANAN
 ├─ Layanan Rekomendasi [Dropdown - Alpine x-show]
 │   ├─ Semua Rekomendasi (/pelayanan)
 │   ├─ + Input Rekomendasi Baru (/pelayanan/create)
 │   ├─ Bantuan BPJS APBD (/pelayanan?jenis=bpjs_apbd)
 │   ├─ Bantuan Pendidikan (/pelayanan?jenis=pendidikan)
 │   ├─ Bansos & Ekonomi (/pelayanan?jenis=bansos_ekonomi)
 │   ├─ Biaya Pendampingan (/pelayanan?jenis=biaya_pendampingan)
 │   ├─ Reaktivasi PBI APBN (/pelayanan?jenis=reaktivasi_pbi)
 │   └─ Bantuan Alat Bantu (/pelayanan?jenis=alat_bantu)
 └─ Pengaduan Masyarakat WA (/pengaduan)

DATA & LAPORAN
 ├─ Master Warga (/warga)
 └─ Laporan & Rekap (/laporan)

ADMINISTRASI  *(hanya tampil jika auth()->user()->isAdmin())*
 ├─ Pejabat Penandatangan (/pejabat)
 ├─ Checklist Persyaratan (/persyaratan)
 ├─ Manajemen Pengguna (/users)
 └─ Pengaturan Instansi (/pengaturan)
```

**Gaya Menu Aktif pada Sidebar Deep Navy (`#304B8E`):**
- Item aktif menggunakan latar biru transparan (`bg-[#4688BD]/35`), strip indikator kiri berwarna Sky Cyan (`border-l-4 border-[#83D7EA]`), ikon `#83D7EA`, dan teks putih tebal.

---

## 3. Daftar Halaman, Komponen, & Interaksi Alpine.js

### 3.1. Dashboard (`/`)
- **4 KPI Card TailAdmin:**
  1. Total Pelayanan Rekomendasi (Bulan Ini)
  2. Total Pengaduan WA (Bulan Ini)
  3. Total Warga Terdaftar (Master Warga)
  4. Rekomendasi Menunggu Cetak (`draft`)
- **2 Grafik ApexCharts (2 kolom di desktop):**
  1. Grafik Batang/Area Bulanan (Jan–Des tahun berjalan): Seri Rekomendasi (`#304B8E`) vs Pengaduan WA (`#83D7EA`).
  2. Grafik Distribusi 7 Layanan (Horizontal Bar / Donut) memakai gradasi palet `#304B8E`, `#4688BD`, `#83D7EA`.
- **Tabel Aktivitas Terbaru:** 10 entri terakhir (tautan cepat lihat detail & tombol Cetak PDF untuk rekomendasi).

### 3.2. Daftar & Form 6 Layanan Rekomendasi (`/pelayanan`, `/pelayanan/create`, `/pelayanan/{id}`)
- **Halaman Daftar (`/pelayanan`):**
  - Filter bar: Cari (No. Surat / NIK / Nama Pengadu & Penerima), dropdown Jenis Layanan, dropdown Status (`Aktif [Default: Draft/Dicetak/Selesai]`, `Draft`, `Dicetak`, `Selesai`, `Dibatalkan`, `Semua`), rentang tanggal. Secara default data `Dibatalkan` disembunyikan agar daftar kerja harian tetap bersih.
  - Kolom tabel: No. Surat, Tanggal, Jenis Layanan, Pengadu (NIK & Nama), Penerima Manfaat, Status Badge (termasuk penanda kuning jika syarat wajib belum lengkap pada `Draft`), Aksi (`Detail`, `Cetak PDF` [nonaktif jika syarat wajib belum lengkap], `Edit` [disembunyikan/dikunci jika status `Selesai`], `Hapus` [khusus Admin]).
- **Halaman Form Input (`/pelayanan/create` & `edit`) — Interaksi Alpine.js:**
  1. **Bagian 1 — Jenis Layanan & Administrasi Surat:**
     - Pilih Jenis Layanan (1 dari 6, kode `II`–`VII`) -> Alpine otomatis memperbarui preview Nomor Surat (`400.9/{kode_layanan}/{urut}/DINSOSP3AP2KB`), menampilkan/menyembunyikan field surat bersama (`tujuan_surat`, `lokasi_pelayanan` [preset `Mal Pelayanan Publik` / `Plaza Pelayanan Publik Gambut`], `nomor_sktm` — disembunyikan untuk `reaktivasi_pbi`), menampilkan blok field khusus layanan (termasuk blok **SK Hasil Verifikasi** khusus `biaya_pendampingan`), serta memuat daftar checklist persyaratan fisik layanan tersebut.
     - Tanggal Pelayanan (default hari ini), Nomor Surat (terisi otomatis dari server, memiliki penanda `is_manual_nomor` jika diubah petugas), dropdown Pejabat Penandatangan (default terpilih otomatis).
  2. **Bagian 2 — Identitas Pengadu (Auto-Fill NIK):**
     - Input NIK (16 digit) memicu `fetch('/api/warga/cari-nik?nik=...')` secara debounced.
     - Jika ditemukan -> seluruh field (No. KK, Nama, Tempat/Tgl Lahir, Alamat, RT/RW, Desa/Kelurahan, Kecamatan, Status DTSEN & Desil, plus opsional JK/Pekerjaan/No. HP) terisi otomatis disertai pill info Sky Cyan *"Data warga ditemukan di arsip"*.
     - Jika belum ada -> tampil pill netral *"Warga baru — akan otomatis disimpan ke Master Warga"*.
  3. **Bagian 3 — Penerima Manfaat:**
     - Checkbox **"Penerima manfaat sama dengan pengadu"** (default aktif/tercentang).
     - Jika dimatikan -> muncul blok Identitas Penerima Manfaat (dengan auto-fill NIK tersendiri) + input **Hubungan Pengadu dengan Penerima Manfaat**.
  4. **Bagian 4 — Detail Khusus Layanan & Checklist Persyaratan Fisik:**
     - Input khusus sesuai layanan terpilih (lihat `docs/DATABASE.md` Bagian 3) + Uraian/Catatan tambahan.
     - Daftar checkbox persyaratan fisik dari Master Persyaratan (tanpa input upload file) dengan label jelas `(Wajib)` vs `(Opsional)`.
     - Jika ada item `(Wajib)` belum dicentang, Alpine menampilkan peringatan kuning *"Persyaratan wajib belum lengkap — hanya bisa Simpan Draft, belum bisa Cetak PDF"* dan menonaktifkan tombol **"Simpan & Cetak PDF"**.
  5. **Tombol Aksi Bawah:**
     - **"Simpan & Cetak PDF"** (Primary `#304B8E`, aktif hanya bila seluruh syarat wajib tercentang) — menyimpan lalu langsung membuka PDF A4 gabungan.
     - **"Simpan Draft"** (Secondary `#4688BD` outline) — selalu aktif agar data tetap bisa disimpan saat berkas menyusul.
- **Halaman Detail (`/pelayanan/{id}`):**
  - Menampilkan data dari snapshot identitas, detail layanan, checklist tersimpan, serta jejak petugas (Dibuat oleh, Terakhir diubah oleh, Diselesaikan oleh & waktu selesai).
  - Tombol aksi sesuai status: `Tandai Selesai` (setelah konfirmasi WA grup -> mengunci edit), `Batalkan` (modal konfirmasi dengan input alasan batal opsional), `Aktifkan ke Draft` (khusus status `Dibatalkan`), dan `Cetak PDF`.

### 3.3. Pengaduan Masyarakat via WhatsApp (`/pengaduan`)
- **Halaman Daftar:** Filter rentang `tanggal_upload`, status (`Baru`, `Diproses`, `Selesai`), cari nama pelapor/No. WA. Kolom: Tanggal Upload, Nama Pelapor, No. WhatsApp, Jumlah Lampiran, Status, Petugas, Aksi (`Detail/Lihat File`, `Edit`, `Hapus` [Admin]).
- **Form Input/Edit:** Ringkas & cepat — `tanggal_upload` (default hari ini), `nama_pelapor`, `no_whatsapp`, `keterangan`, `status`, dan input **Upload File Bukti** (`multiple`, terima `image/jpeg,image/png,application/pdf`, maks 5 MB/file) dengan preview daftar nama & ukuran file via Alpine.js.
- **Halaman Detail:** Menampilkan info pengaduan + galeri thumbnail (untuk gambar) / tombol buka & unduh (untuk PDF) lewat route terautentikasi.

### 3.4. Master Warga (`/warga`)
- Pencarian cepat berdasarkan NIK, No. KK, Nama, atau Kelurahan.
- Halaman detail warga menampilkan profil lengkap + **Riwayat Pelayanan Rekomendasi** (sebagai pengadu maupun penerima manfaat) agar petugas mudah melihat bantuan apa saja yang pernah diterima warga tersebut.

### 3.5. Laporan & Rekap (`/laporan`)
- Filter: Rentang Tanggal (`tanggal_mulai` – `tanggal_selesai`), Jenis Layanan (`Semua 7 Layanan`, `Pengaduan Masyarakat WA`, atau salah satu dari 6 Rekomendasi), dan Status.
- Kartu ringkasan jumlah per 7 layanan + tabel pratinjau data.
- 2 tombol export utama: **Export Excel (`.xlsx`)** dan **Export PDF (A4 Landscape)**.

### 3.6. Modul Administrasi (Khusus Admin)
- **Pejabat Penandatangan (`/pejabat`):** CRUD (termasuk `atas_nama`, `pangkat_golongan`, `instansi`) + badge & toggle "Jadikan Default".
- **Checklist Persyaratan (`/persyaratan`):** Dikelompokkan per 6 jenis layanan, urutan, status wajib/opsional, aktif/nonaktif.
- **Manajemen Pengguna (`/users`):** CRUD akun `admin`/`petugas`, toggle Aktif/Nonaktif (dengan proteksi agar Admin tidak menonaktifkan dirinya sendiri).
- **Pengaturan Instansi (`/pengaturan`):** Form Kop Surat Pemkab Banjar (Nama Pemda, Nama Dinas, Alamat, Website, Email, Kota Surat, Lokasi Pelayanan Default), upload Logo Instansi dengan preview, Format Nomor Surat (`400.9/{kode_layanan}/{urut}/DINSOSP3AP2KB`) dengan live preview Alpine.js, serta pengaturan **Mode Tanda Tangan (`TTE BSrE` vs `TTD Basah`)** dan toggle placeholder `${ttd_pengirim}`.
