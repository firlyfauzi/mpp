# AGENTS.md — Panduan Kerja AI Agent untuk Projek MPP DinsosP3AP2KB

Dokumen ini adalah kontrak kerja wajib bagi setiap AI coding agent yang membaca, merencanakan, atau menulis kode di repositori `c:\laragon\www\mpp`.

---

## 1. Sumber Kebenaran (Read First)

Sebelum mengedit atau membuat fitur apa pun, baca dokumen yang relevan:
1. `docs/PRD.md` — aturan bisnis 7 layanan & 2 role pengguna.
2. `docs/ARCHITECTURE.md` — struktur folder, service layer, keamanan, dan konvensi.
3. `docs/DATABASE.md` — skema tabel, foreign key, dan schema JSON `detail_layanan`.
4. `docs/UI-TAILADMIN.md` — palet warna wajib, susunan sidebar, dan interaksi Alpine.js.
5. `docs/TEMPLATE-PDF.md` — spesifikasi cetak A4 DomPDF.
6. `docs/TASK.md` — urutan task & progres yang sedang dikerjakan.

---

## 2. Batasan Arsitektur Wajib (Hard Constraints)

- **Stack Terkunci:** Laravel 12 (PHP >= 8.2), Laravel Blade, Alpine.js 3, Tailwind CSS v4 (TailAdmin), MySQL (Laragon) / SQLite `:memory:` untuk test.
- **DILARANG** memasang React, Vue, Inertia.js, Livewire, Bootstrap, atau jQuery.
- **PDF Engine:** Wajib menggunakan `barryvdh/laravel-dompdf` (kertas `A4` portrait) dengan **1 file PDF gabungan** untuk 6 layanan rekomendasi (Halaman 1 Surat Rekomendasi, Halaman 2 Surat Pernyataan). Jangan buat endpoint Word `.docx`.
- **Excel Export:** Wajib menggunakan `phpoffice/phpspreadsheet` (`.xlsx`) agar kompatibel penuh dengan Laravel 12 & PHP 8.3.
- **Pemisahan Pengaduan Masyarakat (WA):**
  - Layanan `pengaduan_masyarakat` **TIDAK** memiliki nomor surat, **TIDAK** mencetak surat rekomendasi, dan **TIDAK** memiliki surat pernyataan.
  - Wajib mendukung upload 1 atau beberapa file (`jpg,jpeg,png,pdf`, maks `5 MB`/file) + `tanggal_upload`.
  - Lampiran **WAJIB** disimpan di disk `local` (*private storage*, bukan `public`) dan diakses hanya via controller terautentikasi (`middleware('auth')`).
- **6 Layanan Rekomendasi:**
  - Wajib menggunakan checklist persyaratan fisik **tanpa fitur upload file**.
  - Wajib menggunakan Master Warga (auto-fill via NIK 16 digit) dan mendukung pemisahan **Pengadu** vs **Penerima Manfaat** dengan opsi centang *"Penerima manfaat sama dengan pengadu"*.
  - Nomor surat otomatis via `NomorSuratGenerator` (harus aman dari bentrok/race condition), namun tetap dapat diedit manual oleh petugas.
- **2 Role Pengguna (`admin` & `petugas`):**
  - `petugas` dilarang mengakses modul Master Pejabat, Master Persyaratan, Pengaturan Instansi, Manajemen Pengguna, serta dilarang menghapus data (`Pelayanan`, `Pengaduan`, `Warga`) -> wajib mengembalikan HTTP `403`.
- **Palet Warna Custom TailAdmin (JANGAN pakai default `#465fff`):**
  - Primary / Sidebar: `#304B8E` (Deep Navy)
  - Secondary / Hover / Chart 1: `#4688BD` (Steel Blue)
  - Accent / Highlight Active / Chart 2: `#83D7EA` (Sky Cyan)
  - Canvas Background: `#F0EFE0` (Warm Ivory) + Card Putih `#FFFFFF`
- **Bahasa:** Seluruh teks UI, label form, pesan error validasi, dan isi dokumen cetak wajib menggunakan **Bahasa Indonesia** yang sopan dan jelas.

---

## 3. Gerbang Khusus Sebelum Task 1 (Analisa Contoh Dokumen Word Resmi)

> **ATURAN KRITIS:** Pengguna akan memberikan contoh dokumen Word resmi kantor **sebelum Task 1 dimulai**.  
> Agen **WAJIB** menganalisa seluruh contoh dokumen resmi terlebih dahulu (kop surat, redaksi 6 surat rekomendasi & surat pernyataan, seluruh variabel/field, margin, dan blok tanda tangan), lalu memfinalkan `docs/DATABASE.md`, `docs/TEMPLATE-PDF.md`, dan `docs/UI-TAILADMIN.md` sebelum mengeksekusi Task 1.

---

## 4. Protokol Eksekusi Bertahap (Micro-Task, Living Docs & Git)

1. **Baca Dokumentasi Sebelum Tiap Task:** Sebelum memulai **setiap** micro-task di `docs/TASK.md`, agen **WAJIB** membaca ulang dokumen `.md` yang relevan agar implementasi tetap 100% sejalan dengan spesifikasi terbaru.
2. **Satu Micro-Task = Satu Checkpoint (Wajib Berhenti):** Kerjakan tepat **1 micro-task spesifik** per giliran, lalu **BERHENTI** dan berikan Laporan Checkpoint kepada pengguna. Jangan lanjut ke micro-task berikutnya sebelum pengguna memberi aba-aba lanjut.
3. **Isi Wajib Laporan Checkpoint:**
   - Ringkasan apa yang dibuat & daftar tautan file yang dibuat/diubah.
   - Hasil `php artisan test` dan `npm run build` (jika menyentuh aset).
   - **Panduan Cek Manual di Browser** (URL, akun uji, dan langkah klik yang harus diverifikasi pengguna).
   - Status pembaruan dokumentasi `.md` yang terkait.
4. **Living Documentation (Wajib Saat Revisi):** Setiap kali pengguna meminta revisi di tengah perjalanan (perubahan field, warna, layout, atau alur), agen **WAJIB memperbarui file dokumentasi `.md` terkait** (`PRD.md`, `DATABASE.md`, `UI-TAILADMIN.md`, `TEMPLATE-PDF.md`, `ARCHITECTURE.md`, atau `TASK.md`) bersamaan dengan revisi kode.
5. **Aturan Git Commit & Push (DILARANG OTOMATIS):**
   - **JANGAN PERNAH** menjalankan `git commit` atau `git push` secara otomatis.
   - Setelah pengguna menyetujui hasil sebuah micro-task, **selalu tanyakan terlebih dahulu** apakah pengguna ingin melakukan commit atau belum.
   - Jika pengguna ingin commit, **WAJIB** gunakan `ask_question` (gaya `/grill-me`) untuk memberikan beberapa pilihan judul/pesan commit agar pengguna memilih sendiri.
   - Untuk upload/push ke GitHub, **selalu tanyakan izin pengguna terlebih dahulu** sebelum menjalankan `git push`.

---

## 5. Konvensi Coding & Kualitas

- **Controller tipis, Service jelas:** Pisahkan logika non-trivial ke `app/Services/` (`NomorSuratGenerator`, `WargaUpsertService`, `PelayananPdfService`, `LaporanQueryService`, `RekapExcelExport`).
- **Validasi di Form Request:** Setiap endpoint `store`/`update` wajib menggunakan dedicated `FormRequest`. Normalisasi NIK/No. KK (hapus spasi/tanda baca) dilakukan di `prepareForValidation()`.
- **Transaksi Database:** Operasi yang menulis ke lebih dari satu tabel (misal upsert `warga` + insert `pelayanan`, atau insert `pengaduan_masyarakat` + `pengaduan_lampiran`, atau ganti `is_default` pada `pejabat`) wajib dibungkus `DB::transaction()`.
- **Soft Deletes:** `pelayanan` dan `pengaduan_masyarakat` menggunakan `SoftDeletes`. Pastikan `NomorSuratGenerator` memeriksa `withTrashed()` agar nomor surat tidak pernah terpakai ulang, sementara Dashboard & Laporan otomatis mengecualikan data terhapus.
- **Anti-Crash PDF:** Saat merender kop surat di DomPDF, selalu cek keberadaan file logo di disk sebelum mengubahnya ke base64 data URI — jangan pernah melempar exception jika logo belum diunggah.

---

## 6. Verifikasi Wajib Sebelum Menyatakan Task Selesai

Setiap perubahan fitur wajib disertai PHPUnit Feature/Unit test dan lulus verifikasi berikut:

```powershell
php artisan test
npm run build
```

Lingkungan pengembangan menggunakan **Windows PowerShell 5.1** di Laragon (`c:\laragon\www\mpp`). Gunakan pemisah `;` (bukan `&&`) saat menjalankan beberapa perintah PowerShell.

---

## 7. Sinkronisasi Dokumentasi

Setiap kali menyelesaikan satu micro-task di `docs/TASK.md`, centang item terkait di `docs/TASK.md` dan pastikan bila ada perubahan skema/rute/UI/template maka file `docs/PRD.md`, `docs/DATABASE.md`, `docs/ARCHITECTURE.md`, `docs/UI-TAILADMIN.md`, atau `docs/TEMPLATE-PDF.md` ikut diperbarui pada saat yang sama.
