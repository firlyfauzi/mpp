# Spesifikasi Template Dokumen PDF (Final — Selaras 7 File Word Resmi DINSOSP3AP2KB Kab. Banjar)

Dokumen ini menjadi spesifikasi cetak resmi berbasis **`barryvdh/laravel-dompdf`** yang telah **difinalkan dari analisa 7 dokumen Word asli DINSOSP3AP2KB Kabupaten Banjar (T0.3)**.

---

## 1. Spesifikasi Kertas, Margin & Susunan Halaman

- **Library:** `barryvdh/laravel-dompdf`
- **Ukuran Kertas:** `A4` (`210mm x 297mm`), orientasi `portrait`
- **Margin Standar Dokumen:** Atas `1.2cm`, Kanan `2cm`, Bawah `1.2cm`, Kiri `2.5cm` (menjaga seluruh isi + blok tanda tangan + catatan BSrE pas 1 halaman rapi tanpa meluber).
- **Font:** `Times New Roman` / `serif`, ukuran isi `11pt`–`12pt` (kop & footer menyesuaikan).
- **Susunan File PDF Gabungan (1 Klik Cetak = 1 File PDF):**
  - **5 Layanan (`bpjs_apbd` [II], `pendidikan` [III], `bansos_ekonomi` [IV], `reaktivasi_pbi` [VI], `alat_bantu` [VII]):** **2 Halaman A4**
    - Halaman 1: Surat Rekomendasi / Surat Keterangan resmi
    - Halaman 2: Surat Pernyataan Pengadu/Wali (bermaterai)
  - **Layanan `biaya_pendampingan` [V]:** **3 Halaman A4 (Wajib)**
    - Halaman 1: Surat Rekomendasi Permohonan Dana Pendampingan Berobat
    - Halaman 2: **Surat Keterangan Hasil Verifikasi** (bernomor surat sama + 5 poin kondisi DTSEN)
    - Halaman 3: Surat Pernyataan Pengadu/Wali (bermaterai)
- **Pengaduan Masyarakat (`pengaduan_masyarakat` [I]):** Tidak memiliki template PDF (arsip upload file WA).

---

## 2. Kop Surat Resmi (`resources/views/pdf/partials/kop-surat.blade.php`)

- Tabel 2 kolom (stabil di DomPDF):
  - **Kiri:** Logo Kabupaten Banjar dari `pengaturan.logo_path` (dikonversi ke base64 data URI hanya bila file eksis di disk `public` — anti-crash jika kosong).
  - **Kanan (rata tengah):**
    - `PEMERINTAH KABUPATEN BANJAR` (`13pt`, bold)
    - `DINAS SOSIAL, PEMBERDAYAAN PEREMPUAN, PERLINDUNGAN ANAK,` (`12pt`, bold)
    - `PENGENDALIAN PENDUDUK DAN KELUARGA BERENCANA` (`12pt`, bold)
    - `Jl. Pendidikan Telp. (0511) 4721221 Martapura 70614 Kalimantan Selatan` (`9.5pt`)
    - `Website : www.dinsosp3ap2kb.banjarkab.go.id   Email : {{ $pengaturan['email_dinas'] }}` (`9pt`)
- Garis bawah ganda (`border-bottom: 3px solid #000` + `1px solid #000`).

---

## 3. Redaksi & Struktur Halaman 1 (6 Layanan Resmi)

### 3.1. Format Kepala Surat 5 Layanan Rekomendasi (II, III, IV, V, VII)
Tabel 2 kolom sejajar:
- **Kiri:**
  - `Nomor    : {{ $pelayanan->nomor_surat }}` *(format: `400.9/{kode_layanan}/{urut}/DINSOSP3AP2KB`)*
  - `Sifat    : {{ $pelayanan->sifat_surat }}` *(default: `Biasa`)*
  - `Lampiran : {{ $pelayanan->lampiran_surat }}` *(default: `1 (Satu) Berkas`)*
  - `Hal      : {{ $halSurat }}` *(mencantumkan `An. {{ $penerima['nama'] }}`)*
- **Kanan:** `{{ $pengaturan['kota_surat'] }}, {{ $tanggalIndonesia }}` *(contoh: `Martapura, 22 Desember 2026`)*
- **Blok Tujuan (di bawah Hal):**
  ```text
  Yth. {{ $pelayanan->tujuan_surat }}
       di
         Tempat
  ```

### 3.2. Tabel Identitas Penerima Manfaat (5 Layanan II, III, IV, V, VII)
Dibaca dari `snapshot_penerima`:
- `Nama`
- `Tempat/Tgl Lahir` (`{{ $penerima['tempat_lahir'] }}, {{ format dd-mm-YYYY }}`)
- `No. KK`
- `NIK`
- `Alamat` (`{{ alamat }} RT.{{ rt }} RW.{{ rw }} {{ desa_kelurahan }} Kecamatan {{ kecamatan }}`)

### 3.3. Redaksi Spesifik per Layanan

| Layanan | File Partial Blade | Redaksi Inti (Diselaraskan dari Word Asli) |
|---|---|---|
| **II — BPJS APBD** (`bpjs_apbd`) | `pdf/rekomendasi/bpjs-apbd.blade.php` | Pembuka: *"Sehubungan dengan adanya pengaduan Masyarakat mengenai Permohonan Biaya Bantuan untuk berobat yang disampaikan ke DINSOSP3AP2KB di `{{ lokasi_pelayanan }}` pada Hari `{{ hari }}`, Tanggal `{{ tanggal }}` dan berdasarkan Surat Keterangan Tidak Mampu Nomor : `{{ nomor_sktm }}`, maka dengan ini kami sampaikan bahwa :"* -> Tabel Penerima -> *"Yang bersangkutan benar-benar dari warga tidak mampu (`{{ label_dtsen }}`) dan sedang mengalami sakit `{{ diagnosa_penyakit }}`. Dengan hal tersebut, kami memohon agar yang bersangkutan bisa mendapatkan biaya bantuan kesehatan masyarakat miskin/Aktivasi jaminan kesehatan APBD (kelengkapan berkas terlampir)."* |
| **III — Pendidikan** (`pendidikan`) | `pdf/rekomendasi/pendidikan.blade.php` | Pembuka: *"...Permohonan Biaya Bantuan untuk pendidikan ... di `{{ lokasi_pelayanan }}` pada Hari `{{ hari }}`, Tanggal `{{ tanggal }}` dan berdasarkan Surat Keterangan Tidak Mampu Nomor : `{{ nomor_sktm }}`..."* -> Tabel Penerima -> *"Yang bersangkutan benar-benar dari warga tidak mampu dan sedang memerlukan bantuan `{{ jenis_bantuan_pendidikan }}`. Dengan hal tersebut, kami memohon agar yang bersangkutan bisa mendapatkan bantuan pendidikan (kelengkapan berkas terlampir)."* |
| **IV — Bansos & Ekonomi** (`bansos_ekonomi`) | `pdf/rekomendasi/bansos-ekonomi.blade.php` | Pembuka: *"...Permohonan `{{ jenis_bantuan_ekonomi }}` ... di `{{ lokasi_pelayanan }}` pada Hari `{{ hari }}`, Tanggal `{{ tanggal }}` dan berdasarkan Surat Keterangan Tidak Mampu Nomor : `{{ nomor_sktm }}`..."* -> Tabel Penerima -> *"Yang bersangkutan benar-benar dari warga tidak mampu (`{{ label_dtsen }}`) dan memerlukan `{{ jenis_bantuan_ekonomi }}`. Dengan hal tersebut, kami memohon agar yang bersangkutan bisa mendapatkan bantuan sosial dan ekonomi berupa `{{ jenis_bantuan_ekonomi }}` dengan menyesuaikan persyaratan yang diminta oleh `{{ instansi_penyalur }}` (kelengkapan berkas terlampir)."* |
| **V — Biaya Pendampingan** (`biaya_pendampingan`) | `pdf/rekomendasi/biaya-pendampingan.blade.php` | Pembuka: *"...Permohonan Dana Pendampingan Berobat ... di `{{ lokasi_pelayanan }}` pada Hari `{{ hari }}`, Tanggal `{{ tanggal }}` dan berdasarkan Surat Keterangan Tidak Mampu Nomor : `{{ nomor_sktm }}`..."* -> Tabel Penerima -> *"Yang bersangkutan benar-benar dari warga tidak mampu dan sedang memerlukan `{{ keperluan_bantuan }}`. Dengan hal tersebut, kami memohon agar yang bersangkutan bisa mendapatkan biaya bantuan pendampingan berobat (kelengkapan berkas terlampir)."* *(Dilanjutkan Halaman 2: SK Hasil Verifikasi!)* |
| **VI — Reaktivasi PBI JK** (`reaktivasi_pbi`) | `pdf/rekomendasi/reaktivasi-pbi.blade.php` | **Format Surat Keterangan (tanpa Yth. & tanpa SKTM):** Judul tengah **`SURAT KETERANGAN REAKTIVASI PBI JK`** + **`NOMOR {{ nomor_surat }}`** -> Blok Pejabat Yang Bertanda Tangan (`Nama`, `Jabatan`, `Instansi` dari `snapshot_pejabat`) -> *"dengan ini menerangkan bahwa :"* -> Blok Peserta (`Nama`, `NIK`, `Nomor Kartu JKN`, `Alamat`) -> Paragraf permohonan reaktivasi PBI JK yang telah dinonaktifkan sejak tanggal `{{ tanggal_nonaktif }}`, pernyataan kelayakan penduduk Kabupaten Banjar & pertanggungjawaban, serta penutup resmi. |
| **VII — Alat Bantu** (`alat_bantu`) | `pdf/rekomendasi/alat-bantu.blade.php` | Pembuka: *"...Permohonan Bantuan Alat Bantu ... di `{{ lokasi_pelayanan }}` pada Hari `{{ hari }}`, Tanggal `{{ tanggal }}` dan berdasarkan Surat Keterangan Tidak Mampu Nomor : `{{ nomor_sktm }}`..."* -> Tabel Penerima -> *"Yang bersangkutan benar-benar dari warga tidak mampu (`{{ label_dtsen }}`) dan sedang memerlukan `{{ jenis_alat_bantu }}`. Dengan hal tersebut, kami memohon agar yang bersangkutan bisa mendapatkan biaya bantuan Alat Bantu (kelengkapan berkas terlampir)."* |

---

## 4. Halaman 2 Khusus `biaya_pendampingan` — Surat Keterangan Hasil Verifikasi

File: `resources/views/pdf/rekomendasi/sk-hasil-verifikasi.blade.php` (dirender setelah `<div class="page-break"></div>` khusus untuk layanan `V`):

- Kop Surat resmi DINSOSP3AP2KB Kabupaten Banjar.
- Judul tengah: **`SURAT KETERANGAN HASIL VERIFIKASI`** dan Nomor Surat yang sama (`{{ $pelayanan->nomor_surat }}`).
- Paragraf pembuka: *"Berdasarkan hasil verifikasi dan validasi data oleh saudara/i `{{ petugas_verifikasi }}` selaku petugas pada tanggal `{{ tanggal_verifikasi }}` menerangkan bahwa :"*
- Tabel Identitas Penerima (`Nama`, `Tempat/Tgl Lahir`, `No. KK`, `NIK`, `Alamat`).
- Pernyataan kondisi: *"Adalah termasuk warga Miskin Pemerlu Pelayanan Kesejahteraan Sosial yang terdaftar dalam Data Tunggal Sosial Ekonomi Nasional (DTSEN) `{{ dtsen_desil }}` Kabupaten Banjar Tahun `{{ tahun }}` dengan kondisi sebagai berikut :"*
  1. `{{ kondisi_tempat_tinggal }}` *(contoh: Bertempat tinggal di rumah milik sendiri)*
  2. `{{ kondisi_aset }}` *(contoh: Tidak Memiliki Aset Apapun)*
  3. `{{ segmen_jaminan_kesehatan }}` *(contoh: Yang bersangkutan memiliki Jaminan Kesehatan segmen PB PU BP Pemda Aktif)*
  4. `{{ pekerjaan_kepala_keluarga }}` *(contoh: Kepala Keluarga dan Tidak Bekerja)*
  5. `{{ tanggungan_kepala_keluarga }}` *(contoh: Kepala Keluarga tidak Memiliki Tanggungan)*
- Penutup: *"Surat keterangan hasil verifikasi ini berlaku untuk 1 (satu) kali digunakan. Demikian permohonan ini disampaikan, atas bantuan dan kerjasamanya diucapkan terima kasih."*
- Blok Tanda Tangan Pejabat + catatan BSrE.

---

## 5. Blok Tanda Tangan Pejabat & Mode TTE BSrE (`pdf/partials/ttd-pejabat.blade.php`)

Dibaca dari `snapshot_pejabat` dan konfigurasi `pengaturan.mode_ttd`:
- **Jika `mode_ttd === 'tte_bsre'` (Default — sesuai Word asli):**
  - Baris pembuka: `Ditandatangani secara elektronik oleh`
  - `{{ $pejabat['atas_nama'] }}` *(contoh: `An. Kepala DINSOSP3AP2KB`)*
  - `{{ $pejabat['jabatan'] }}`
  - Ruang tanda tangan + `{{ $pejabat['nama'] }}`, `{{ $pejabat['pangkat_golongan'] }}`, `NIP. {{ $pejabat['nip'] }}`
  - Kotak catatan bawah: `[optional: ${ttd_pengirim} bila tampilkan_placeholder_tte = 1]` | `{{ $pengaturan['catatan_bsre'] }}`
  - Footer halaman: `{{ $pengaturan['footer_bsre'] }}`
- **Jika `mode_ttd === 'ttd_basah'`:**
  - Tanpa teks *"Ditandatangani secara elektronik oleh"*, tanpa kotak BSrE, dan tanpa footer BSrE — langsung ruang tanda tangan pulpen & stempel basah.

---

## 6. Halaman Terakhir — Surat Pernyataan (`pdf/surat-pernyataan.blade.php`)

Selaras 100% dengan `Surat Pernyataan (MPP) (1).doc`:
- Judul tengah: **`SURAT PERNYATAAN`** (bold, garis bawah, tanpa kop dinas).
- Blok 1 — *"Saya yang bertanda tangan di bawah ini :"* (dibaca dari `snapshot_pemohon`):
  - `Nama`, `Tempat/Tgl Lahir`, `NIK`, `Alamat`
- Blok 2 — **Bila `sama_dengan_pemohon = false`:**
  - *"Adalah `{{ hubungan_pemohon ?? 'Keluarga / Wali' }}` dari :"* (dibaca dari `snapshot_penerima`):
  - `Nama`, `Tempat/Tgl Lahir`, `No. KK`, `NIK`, `Alamat`
  - *(Bila `sama_dengan_pemohon = true`: cukup tampilkan 1 blok identitas pengadu lengkap dengan `No. KK` tanpa mengulang blok kedua.)*
- Isi Pernyataan resmi:
  > *"Menyatakan dengan sebenarnya bahwa yang tersebut namanya di atas benar-benar Keluarga Tidak Mampu (Miskin) dan belum termasuk dalam Data Tunggal Sosial Ekonomi Nasional (DTSEN)."*  
  > *"Demikian Surat Pernyataan ini saya buat dengan sebenarnya dan ditanda tangani di atas materai dengan ketentuan. Jika pernyataan ini tidak benar, saya siap dituntut sesuai hukum yang berlaku."*
- Blok Tanda Tangan (Kanan Bawah):
  - `{{ $pengaturan['kota_surat'] }}, {{ $tanggalIndonesia }}`
  - `Yang Membuat Pernyataan,`
  - Area ruang tanda tangan + kotak tipis `Materai Rp 10.000`
  - `{{ $pemohon['nama'] }}`

---

## 7. Validasi & Perilaku Otomatis Saat Cetak

Ketika `GET /pelayanan/{pelayanan}/cetak` diakses:
1. Tolak cetak bila `status === StatusPelayanan::Dibatalkan`.
2. Validasi seluruh persyaratan `is_wajib` aktif untuk layanan tersebut sudah ada pada `checklist_persyaratan` (kecuali cetak ulang untuk status `selesai`).
3. Seluruh identitas & pejabat dibaca dari `snapshot_pemohon`, `snapshot_penerima`, dan `snapshot_pejabat`.
4. `jumlah_cetak` bertambah `+1`, `dicetak_at = now()`, dan `draft` otomatis berubah ke `dicetak` (`selesai` tetap `selesai`).
5. PDF di-stream inline (`Content-Disposition: inline; filename="rekomendasi-{nomor_aman}.pdf"`).

---

## 8. Template PDF Laporan Rekap (`resources/views/pdf/rekap-laporan.blade.php`)

- **Kertas:** `A4`, orientasi `landscape`.
- **Isi:** Kop Surat Pemkab Banjar -> Judul *"LAPORAN REKAPITULASI PELAYANAN"* + Periode Tanggal -> Ringkasan 7 Layanan (6 Rekomendasi aktif + Pengaduan WA, mengecualikan `dibatalkan` & `softDeleted`) -> Tabel Rincian -> Blok Mengetahui Pejabat Default.
