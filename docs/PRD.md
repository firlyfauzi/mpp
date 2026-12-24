# Product Requirements Document (PRD)

**Nama Produk:** Sistem Informasi Pelayanan & Arsip DinsosP3AP2KB (MPP)  
**Target Pengguna:** Petugas Loket Pelayanan & Admin Bagian Pelayanan DinsosP3AP2KB  
**Versi Dokumen:** 1.0 (2026-12-17)

---

## 1. Latar Belakang & Masalah

Di loket pelayanan DinsosP3AP2KB, pengadu datang membawa berkas persyaratan fisik untuk mengurus surat rekomendasi bantuan sosial/kesehatan/pendidikan beserta surat pernyataannya. Sebelumnya, petugas harus:
1. Membuka file template Microsoft Word secara manual.
2. Mengganti data NIK, No. KK, nama, tempat/tanggal lahir, alamat, dan detail bantuan satu per satu.
3. Mencetak dokumen tanpa pencatatan terpusat yang terstruktur, sehingga menyulitkan pencarian arsip dan pembuatan laporan rekap bulanan.
4. Menyimpan bukti pengaduan masyarakat dari WhatsApp pelayanan secara terpisah tanpa indeks tanggal dan status tindak lanjut.

## 2. Tujuan Produk

1. **Mempercepat layanan loket:** Input sekali di formulir web -> klik simpan -> langsung cetak **1 file PDF A4** (Halaman 1 Surat Rekomendasi + Halaman 2 Surat Pernyataan).
2. **Menghilangkan ketik ulang:** Master Warga dengan fitur **auto-fill NIK 16 digit** sehingga warga yang datang kembali otomatis terisi datanya.
3. **Arsip otomatis & aman:** Setiap pelayanan yang disimpan/dicetak serta file bukti pengaduan WhatsApp tersimpan rapi di database.
4. **Rekap dinas instan:** Dashboard statistik + export laporan bulanan/periode ke Excel (`.xlsx`) dan PDF dalam satu klik.

---

## 3. Pengguna & Hak Akses (2 Role)

| Role | Deskripsi | Hak Akses |
|---|---|---|
| **Admin** (`admin`) | Koordinator / Pengelola sistem bagian pelayanan | Akses penuh seluruh fitur: Dashboard, 6 Layanan Rekomendasi (+ hapus), Pengaduan WA (+ hapus), Master Warga (+ hapus), Laporan & Export, **Master Pejabat Penandatangan**, **Master Checklist Persyaratan**, **Pengaturan Instansi & Penomoran**, dan **Manajemen Pengguna**. |
| **Petugas Loket** (`petugas`) | Staf loket / peserta magang yang melayani masyarakat | Dashboard, input/edit/cetak 6 Layanan Rekomendasi, ubah status layanan, input/edit/upload Pengaduan WA, tambah/edit/cari Master Warga, serta lihat & export Laporan Rekap. **Tidak boleh** menghapus data maupun mengakses menu Administrasi (`403 Forbidden`). |

---

## 4. Spesifikasi 7 Layanan Inti

### 4.1. Kelompok A — 6 Layanan Rekomendasi (Tatap Muka -> Cetak PDF A4)

| Kode Romawi | Kode Enum | Nama Layanan | Field Khusus yang Diinput (Selaras Word Resmi Kab. Banjar) |
|---|---|---|---|
| `II` | `bpjs_apbd` | Rekomendasi Permohonan Bantuan Biaya Berobat / Aktivasi Jaminan Kesehatan APBD (Bantuan BPJS) | Tujuan Surat (default `Kepala Dinas Kesehatan Kabupaten Banjar`), Lokasi Pelayanan, Nomor SKTM, Diagnosa Penyakit |
| `III` | `pendidikan` | Rekomendasi Permohonan Bantuan Pendidikan | Tujuan Surat (misal `Kepala SMPN 1 Gambut`), Lokasi Pelayanan, Nomor SKTM, Jenis Bantuan Pendidikan (misal `KIP Kuliah`) |
| `IV` | `bansos_ekonomi` | Rekomendasi Bantuan Sosial dan Ekonomi | Tujuan Surat (default `Kepala BAZNAS Kabupaten Banjar`), Lokasi Pelayanan, Nomor SKTM, Jenis Bantuan Ekonomi (misal `Bantuan Modal Usaha`), Instansi Penyalur |
| `V` | `biaya_pendampingan` | Rekomendasi Permohonan Biaya Pendampingan (Mendampingi Orang di RS) | Tujuan Surat (default `Direktur RSJ Sambang Lihum`), Lokasi Pelayanan, Nomor SKTM, Keperluan Bantuan + **Data SK Hasil Verifikasi Wajib** (Petugas Verifikasi, Tgl Verifikasi, Desil DTSEN, 5 poin kondisi rumah/aset/JKN/pekerjaan KK/tanggungan) |
| `VI` | `reaktivasi_pbi` | Rekomendasi Permohonan Reaktivasi PBI JK (APBN) | Format Surat Keterangan (tanpa Yth. & tanpa SKTM): Nomor Kartu JKN (13 digit), Tanggal Nonaktif |
| `VII` | `alat_bantu` | Rekomendasi Permohonan Bantuan Alat Bantu | Tujuan Surat (default `Kepala BAZNAS Kabupaten Banjar`), Lokasi Pelayanan, Nomor SKTM, Jenis Alat Bantu (misal `Alat Bantu Dengar`) |

**Aturan Bisnis Kelompok A:**
- **Pengadu vs Penerima Manfaat:** Secara default dicentang *"Penerima manfaat sama dengan pengadu"*. Jika tidak dicentang, form menampilkan blok identitas Penerima Manfaat (mendukung auto-fill NIK) beserta field `hubungan_pemohon` (misal: Istri, Suami, Anak, Orang Tua, Saudara).
- **Checklist Persyaratan Fisik & Aturan Wajib (`is_wajib`):** Setiap layanan menampilkan daftar checklist dokumen persyaratan dari Master Persyaratan (tanpa upload file). Daftar yang dicentang disimpan sebagai *snapshot* pada transaksi pelayanan. Jika ada persyaratan bertanda `is_wajib` yang belum dicentang, petugas **tetap boleh menyimpan sebagai `Draft`** (dengan peringatan kuning *"Persyaratan wajib belum lengkap"*), tetapi **tombol/endpoint Cetak PDF terkunci** sampai seluruh persyaratan wajib tercentang.
- **Snapshot Identitas Arsip:** Saat pelayanan disimpan/diedit, sistem menyimpan salinan snapshot identitas pengadu & penerima manfaat (JSON) sehingga arsip surat lama selalu 100% identik dengan bukti fisik yang pernah dicetak meskipun Master Warga diperbarui di masa depan.
- **Nomor Surat Otomatis + Edit Manual:** Mengikuti format resmi DINSOSP3AP2KB Kabupaten Banjar **`400.9/{kode_layanan}/{urut}/DINSOSP3AP2KB`**, di mana kode Romawi `II`–`VII` adalah kode tetap per jenis layanan dan nomor urut terpisah per layanan serta reset tiap tahun. Jika petugas tidak mengubahnya dan terjadi input bersamaan oleh 2 loket, sistem otomatis menggeser ke nomor urut berikutnya. Jika petugas mengedit manual (nomor sisipan), sistem memvalidasi keunikannya.
- **Pejabat Penandatangan & Mode TTE:** Terpilih otomatis dari Pejabat aktif default (`INA WANGSIH, S.Kep. Ns`, `An. Kepala DINSOSP3AP2KB`), dapat diganti per transaksi, dan dikunci ke `snapshot_pejabat`. Mode tanda tangan mendukung format **TTE BSrE/BSSN** (dengan opsi tampil/sembunyi `${ttd_pengirim}`) atau **Tanda Tangan Basah** via Pengaturan.
- **Cetak PDF A4 Gabungan:** 1 tombol cetak menghasilkan 1 file PDF A4 portrait:
  - Untuk 5 layanan (`II`, `III`, `IV`, `VI`, `VII`): **2 halaman** (Halaman 1 Surat Rekomendasi/Keterangan + Halaman 2 Surat Pernyataan).
  - Khusus `biaya_pendampingan` (`V`): **3 halaman** (Halaman 1 Surat Rekomendasi + Halaman 2 Surat Keterangan Hasil Verifikasi + Halaman 3 Surat Pernyataan).
- **Siklus Status & Kunci Edit (4 Status):**
  - `draft` — Baru diinput, belum dicetak (masih bisa diedit & dibatalkan; boleh simpan walau syarat wajib belum lengkap).
  - `dicetak` — Otomatis aktif saat tombol Cetak PDF diakses (mencatat `dicetak_at` & menambah `jumlah_cetak`), menandakan surat sedang diproses/menunggu tanda tangan pejabat. Petugas masih bisa mengedit jika ada revisi sebelum ditandatangani, atau membatalkan.
  - `selesai` — Diubah manual oleh petugas loket setelah mendapat konfirmasi dari WA grup bahwa surat sudah jadi/ditandatangani (mencatat `selesai_at` & `selesai_by`). **Begitu berstatus `selesai`, data terkunci dan tidak bisa diedit lagi** (cetak ulang arsip PDF dari snapshot tetap diperbolehkan tanpa menurunkan status).
  - `dibatalkan` — Untuk permohonan yang batal/salah input (kolom `alasan_batal` bersifat **opsional**), otomatis dikecualikan dari total rekap aktif, disembunyikan di tampilan default daftar agar bersih (muncul saat dipilih di filter), dan dapat diaktifkan kembali ke `draft`.
- **Jejak Petugas:** Setiap transaksi mencatat `petugas_id` (pembuat), `updated_by` (terakhir mengubah), serta `selesai_by` & `selesai_at`.

### 4.2. Kelompok B — 1 Layanan Pengaduan Masyarakat (via WhatsApp Pelayanan)

| No | Kode | Nama Layanan | Alur & Data |
|---|---|---|---|
| 7 | `pengaduan_masyarakat` | Pengaduan Masyarakat (WhatsApp) | Tanpa cetak surat, tanpa surat pernyataan, tanpa nomor surat. Petugas mengisi `tanggal_upload` (default hari ini), `nama_pelapor`, `no_whatsapp` (opsional), `keterangan` (opsional), `status` (`baru` / `diproses` / `selesai`), dan mengunggah 1 atau beberapa file bukti (`jpg`, `jpeg`, `png`, `pdf`, maks `5 MB`/file). |

---

## 5. Alur Kerja (Flowchart)

```mermaid
flowchart TD
    A["Masyarakat Mengajukan Layanan"] --> B{"Saluran Layanan?"}
    B -- "Datang ke Loket (6 Rekomendasi)" --> C["Petugas Pilih Jenis Layanan & Cek Berkas Fisik"]
    C --> D["Input NIK Pengadu (Auto-fill Master Warga)"]
    D --> E{"Penerima Sama dengan Pengadu?"}
    E -- "Ya" --> F["Isi Field Khusus Layanan & Checklist Persyaratan"]
    E -- "Tidak" --> E2["Input NIK & Data Penerima Manfaat + Hubungan"] --> F
    F --> G["Cek Nomor Surat Otomatis & Pejabat Penandatangan"]
    G --> H["Simpan Data (Auto-Upsert Master Warga)"]
    H --> I["Klik Cetak PDF A4 (Hal 1 Rekomendasi + Hal 2 Pernyataan)"]
    I --> J["Status Otomatis: Dicetak -> Serahkan ke Pengadu -> Selesai"]

    B -- "WhatsApp Pelayanan (Pengaduan)" --> K["Petugas Buka Menu Pengaduan Masyarakat"]
    K --> L["Isi Tanggal Upload, Nama/No WA Pelapor, Keterangan"]
    L --> M["Upload File Bukti WA (JPG/PNG/PDF ke Private Storage)"]
    M --> N["Simpan & Pantau Status (Baru -> Diproses -> Selesai)"]

    J --> O["Terekap Otomatis di Dashboard & Laporan Excel/PDF"]
    N --> O
```

---

## 6. Kebutuhan Non-Fungsional & Kriteria Keberhasilan

1. **Kecepatan Loket:** Pencarian auto-fill NIK merespons < 300ms pada jaringan lokal Laragon; cetak PDF 2 halaman A4 selesai < 2 detik.
2. **Keamanan Data Pribadi:** File bukti pengaduan WA disimpan di private storage dan hanya bisa diakses oleh user yang login (`auth` middleware).
3. **Integritas Data:** Tidak boleh ada duplikat NIK pada Master Warga, tidak boleh ada bentrok Nomor Surat, dan data `softDeleted` tidak muncul di laporan maupun dashboard.
4. **Kesiapan Penyesuaian Template:** Template cetak PDF disusun modular per layanan di Blade sehingga mudah disesuaikan 100% dengan contoh dokumen resmi kantor saat file Word diberikan.
