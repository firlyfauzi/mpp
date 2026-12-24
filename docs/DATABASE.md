# Desain Database & ERD (Final — Selaras Dokumen Resmi DINSOSP3AP2KB Kab. Banjar)

Dokumen ini mendefinisikan skema database MySQL (Laragon) dan SQLite (PHPUnit) yang telah **difinalkan berdasarkan analisa 7 file Word template resmi DINSOSP3AP2KB Kabupaten Banjar (T0.3)**.

---

## 1. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    users ||--o{ pelayanan : "menginput (petugas_id)"
    users ||--o{ pengaduan_masyarakat : "mencatat (petugas_id)"
    warga ||--o{ pelayanan : "sebagai pengadu (pemohon_id)"
    warga ||--o{ pelayanan : "sebagai penerima (penerima_manfaat_id)"
    pejabat ||--o{ pelayanan : "menandatangani (pejabat_id)"
    pengaduan_masyarakat ||--o{ pengaduan_lampiran : "memiliki lampiran (pengaduan_id)"

    users {
        bigint id PK
        string name
        string email UK
        string password
        string role "admin | petugas"
        boolean is_active
        timestamp created_at
    }

    warga {
        bigint id PK
        char nik UK "16 digit wajib"
        char no_kk "16 digit"
        string nama
        string tempat_lahir
        date tanggal_lahir
        text alamat
        string rt
        string rw
        string desa_kelurahan "Desa / Kelurahan"
        string kecamatan
        string status_dtsen "non_dtsen | dtsen"
        tinyint desil_dtsen "1-10 nullable"
        char jenis_kelamin "L | P nullable"
        string pekerjaan "nullable"
        string no_hp "nullable"
    }

    pejabat {
        bigint id PK
        string nama
        string nip
        string atas_nama "An. Kepala DINSOSP3AP2KB"
        string jabatan
        string pangkat_golongan
        string instansi
        boolean is_default
        boolean is_active
    }

    persyaratan {
        bigint id PK
        string jenis_layanan "indexed"
        string nama_dokumen
        boolean is_wajib
        smallint urutan
        boolean is_active
    }

    pengaturan {
        bigint id PK
        string key UK
        text value
    }

    pelayanan {
        bigint id PK
        string nomor_surat UK
        string kode_layanan_romawi "II | III | IV | V | VI | VII"
        int nomor_urut "per jenis_layanan & tahun"
        smallint tahun
        string jenis_layanan "6 enum layanan"
        date tanggal_pelayanan
        string sifat_surat "Biasa"
        string lampiran_surat "1 (Satu) Berkas"
        string tujuan_surat "Yth. ... (nullable utk PBI)"
        string lokasi_pelayanan "MPP / Plaza Gambut"
        string nomor_sktm "nullable utk PBI"
        bigint pemohon_id FK "RESTRICT"
        bigint penerima_manfaat_id FK "RESTRICT"
        boolean sama_dengan_pemohon
        string hubungan_pemohon
        json snapshot_pemohon
        json snapshot_penerima
        bigint pejabat_id FK "RESTRICT"
        json snapshot_pejabat
        bigint petugas_id FK "RESTRICT"
        bigint updated_by FK "SET NULL"
        json detail_layanan
        json checklist_persyaratan
        string status "draft | dicetak | selesai | dibatalkan"
        timestamp dicetak_at
        int jumlah_cetak
        timestamp selesai_at
        bigint selesai_by FK "SET NULL"
        timestamp dibatalkan_at
        text alasan_batal
        text catatan
        timestamp deleted_at
    }

    pengaduan_masyarakat {
        bigint id PK
        date tanggal_upload
        string nama_pelapor
        string no_whatsapp
        text keterangan
        string status "baru | diproses | selesai"
        bigint petugas_id FK "RESTRICT"
        bigint updated_by FK "SET NULL"
        timestamp deleted_at
    }

    pengaduan_lampiran {
        bigint id PK
        bigint pengaduan_id FK "CASCADE"
        string nama_asli
        string path_file
        string mime_type
        bigint ukuran_bytes
    }
```

---

## 2. Aturan Integritas Relasi (`ON DELETE`)

- **`pelayanan.pemohon_id`, `pelayanan.penerima_manfaat_id`, `pelayanan.pejabat_id`, `pelayanan.petugas_id`, `pengaduan_masyarakat.petugas_id`:** WAJIB `restrictOnDelete()` agar arsip surat dinas tidak pernah terhapus berantai atau kehilangan referensi. Data `warga` hanya boleh dihapus Admin jika belum memiliki riwayat pelayanan; data `pejabat` & `users` yang sudah bertransaksi cukup dinonaktifkan (`is_active = false`).
- **`updated_by` & `selesai_by`:** `nullOnDelete()` (nullable FK ke `users`).
- **`pengaduan_lampiran.pengaduan_id`:** `cascadeOnDelete()` karena lampiran sepenuhnya bagian dari pengaduan terkait.

---

## 3. Detail 8 Tabel Inti

### 3.1. `users`
- Tambahan dari migrasi bawaan Laravel:
  - `role` (`string(20)`, default `'petugas'`) -> nilai valid: `admin`, `petugas`.
  - `is_active` (`boolean`, default `true`).

### 3.2. `warga` (Master Warga — Auto-Fill NIK)
| Kolom | Tipe | Wajib/Opsional | Catatan |
|---|---|---|---|
| `id` | `bigIncrements` | PK | Primary Key |
| `nik` | `char(16)` | **Wajib, UNIQUE** | Hanya angka 16 digit (dinormalisasi sebelum simpan) |
| `no_kk` | `char(16)` | Wajib di form (nullable DB) | 16 digit numerik |
| `nama` | `string(150)` | **Wajib** | Diindeks untuk pencarian |
| `tempat_lahir` | `string(100)` | **Wajib** | Contoh: `Kelampayan`, `Banjar`, `Banjarmasin` |
| `tanggal_lahir` | `date` | **Wajib** | Dicetak format `dd-mm-YYYY` di surat |
| `alamat` | `text` | **Wajib** | Jalan / Gang / Komplek (contoh: `Jl. Seberang Masjid`) |
| `rt` / `rw` | `string(5)` | Opsional | Contoh: `003` / `001` |
| `desa_kelurahan` | `string(120)` | **Wajib** | Menyertakan awalan Desa/Kelurahan (contoh: `Desa Paku Alam`, `Kelurahan Gambut`) |
| `kecamatan` | `string(100)` | **Wajib** | Contoh: `Sungai Tabuk`, `Martapura`, `Gambut`, `Karang Intan` |
| `status_dtsen` | `string(20)` | **Wajib** (default `'non_dtsen'`) | `'non_dtsen'` (Non DTKS / Belum termasuk DTSEN) atau `'dtsen'` (Terdaftar DTSEN) |
| `desil_dtsen` | `unsignedTinyInteger` | Opsional | Nilai `1` s/d `10` jika `status_dtsen = 'dtsen'` |
| `jenis_kelamin` | `char(1)` | Opsional | `'L'` atau `'P'` (tidak tercetak di surat, untuk data internal) |
| `pekerjaan` | `string(100)` | Opsional | Untuk data internal |
| `no_hp` | `string(30)` | Opsional | Untuk kontak cepat petugas |

### 3.3. `pejabat` (Master Pejabat Penandatangan)
| Kolom | Tipe | Aturan / Catatan |
|---|---|---|
| `id` | `bigIncrements` | Primary Key |
| `nama` | `string(150)` | Contoh seed: `INA WANGSIH, S.Kep. Ns` |
| `nip` | `string(30)` | Contoh seed: `19820114 201001 2 015` |
| `atas_nama` | `string(150)` | Nullable; contoh seed: `An. Kepala DINSOSP3AP2KB` |
| `jabatan` | `string(200)` | Contoh seed: `Kepala Bidang Pemberdayaan Sosial dan Penanganan Fakir Miskin` |
| `pangkat_golongan` | `string(100)` | Nullable; contoh seed: `Penata / III.c` |
| `instansi` | `string(150)` | Default: `DINSOSP3AP2KB Kabupaten Banjar` (dipakai pada Surat Keterangan Reaktivasi PBI JK) |
| `is_default` | `boolean` | Hanya boleh 1 baris bernilai `true` pada satu waktu (dijaga dalam `DB::transaction()`) |
| `is_active` | `boolean` | Default `true` |

### 3.4. `persyaratan` (Master Checklist Persyaratan Fisik)
| Kolom | Tipe | Aturan / Catatan |
|---|---|---|
| `id` | `bigIncrements` | Primary Key |
| `jenis_layanan` | `string(50)` | Indexed; salah satu dari 6 enum `JenisLayanan` |
| `nama_dokumen` | `string(200)` | Contoh: `Fotokopi KTP`, `Fotokopi KK`, `SKTM dari Desa/Kelurahan` |
| `is_wajib` | `boolean` | Default `true` |
| `urutan` | `unsignedSmallInteger` | Default `1` |
| `is_active` | `boolean` | Default `true` |

### 3.5. `pengaturan` (Key-Value Pengaturan Instansi)
| Key | Nilai Default Resmi (Kabupaten Banjar) | Fungsi |
|---|---|---|
| `nama_pemda` | `PEMERINTAH KABUPATEN BANJAR` | Baris 1 Kop Surat |
| `nama_dinas` | `DINAS SOSIAL, PEMBERDAYAAN PEREMPUAN, PERLINDUNGAN ANAK, PENGENDALIAN PENDUDUK DAN KELUARGA BERENCANA` | Baris 2–3 Kop Surat |
| `alamat_dinas` | `Jl. Pendidikan Telp. (0511) 4721221 Martapura 70614 Kalimantan Selatan` | Baris 4 Kop Surat |
| `website_dinas` | `www.dinsosp3ap2kb.banjarkab.go.id` | Info kontak Kop Surat |
| `email_dinas` | `dinsosp3ap2kbbanjarkab@gmail.com` | Email utama Kop Surat |
| `kota_surat` | `Martapura` | Tempat tanggal surat & surat pernyataan |
| `lokasi_pelayanan_default` | `Mal Pelayanan Publik` | Default lokasi pada paragraf pembuka (bisa diubah ke `Plaza Pelayanan Publik Gambut`) |
| `logo_path` | `logos/logo-banjar.png` | Logo Pemkab Banjar di disk `public` |
| `format_nomor_surat` | `400.9/{kode_layanan}/{urut}/DINSOSP3AP2KB` | Pola generator nomor surat resmi (kode `II`–`VII` & urutan terpisah per layanan/tahun) |
| `mode_ttd` | `tte_bsre` | `tte_bsre` (blok TTE + catatan BSrE/BSSN) atau `ttd_basah` (ruang tanda tangan pulpen biasa) |
| `tampilkan_placeholder_tte` | `0` | `1` tampilkan `${ttd_pengirim}` untuk unggah Srikandi, `0` kosongkan ruang QR/TTD |
| `catatan_bsre` | `Sesuai dengan ketentuan perundang-undangan yang berlaku, surat ini telah ditandatangani secara elektronik yang tersertifikasi oleh Balai Sertifikasi Elektronik (BSrE) sehingga tidak diperlukan tandatangan dan stemple basah.` | Kotak keterangan BSrE bawah |
| `footer_bsre` | `Dokumen ini telah ditandatangani secara elektronik yang diterbitkan oleh Balai Sertifikasi Elektronik (BSrE), BSSN` | Footer halaman PDF |

### 3.6. `pelayanan` (Transaksi 6 Layanan Rekomendasi)
- Menggunakan `SoftDeletes`.
- **Index Penting:**
  - `unique(nomor_surat)`
  - `index(['jenis_layanan', 'tahun', 'nomor_urut'])` — nomor urut terpisah per masing-masing 6 jenis layanan dan reset setiap tahun.
  - `index(tanggal_pelayanan)` dan `index(status)`.
- **Kolom Surat Bersama (dari 7 dokumen resmi):**
  - `kode_layanan_romawi` (`II`–`VII`), `sifat_surat` (default `Biasa`), `lampiran_surat` (default `1 (Satu) Berkas`), `tujuan_surat` (`Yth. ...`, nullable untuk `reaktivasi_pbi`), `lokasi_pelayanan` (`Mal Pelayanan Publik` / `Plaza Pelayanan Publik Gambut`), `nomor_sktm` (nullable untuk `reaktivasi_pbi`).
- **Snapshot Arsip Immutable (3 JSON):**
  - `snapshot_pemohon` & `snapshot_penerima`: salinan lengkap identitas warga saat disimpan/diedit.
  - `snapshot_pejabat`: salinan `nama`, `nip`, `atas_nama`, `jabatan`, `pangkat_golongan`, `instansi` saat disimpan/diedit.
- **Checklist Persyaratan (`checklist_persyaratan` JSON):**
  - Menyimpan array objek terstruktur: `[{"id": 1, "nama_dokumen": "Fotokopi KTP", "is_wajib": true}, ...]` sehingga validasi syarat wajib tetap akurat meski Admin mengubah redaksi Master Persyaratan.
- **Status & Jejak Petugas:**
  - `status`: `draft` | `dicetak` | `selesai` | `dibatalkan`.
  - `updated_by` (FK `users`), `selesai_at`, `selesai_by` (FK `users`), `dibatalkan_at`, `alasan_batal` (opsional).

### 3.7. `pengaduan_masyarakat` & `pengaduan_lampiran` (Pengaduan via WhatsApp)
- `pengaduan_masyarakat`: `tanggal_upload` (indexed), `nama_pelapor`, `no_whatsapp` (nullable), `keterangan` (nullable), `status` (`baru` | `diproses` | `selesai`), `petugas_id` (`restrictOnDelete()`), `updated_by` (`nullOnDelete()`), `SoftDeletes`.
- `pengaduan_lampiran`: `pengaduan_id` (`cascadeOnDelete()`), `nama_asli`, `path_file` (disk `local`: `pengaduan/YYYY/MM/random.ext`), `mime_type`, `ukuran_bytes`.

---

## 4. Skema JSON `pelayanan.detail_layanan` per 6 Layanan Resmi

Dipusatkan di `App\Enums\JenisLayanan` dan sudah 100% mencerminkan variabel nyata pada 6 file Word DINSOSP3AP2KB Kabupaten Banjar:

| Kode Enum | Romawi | Tujuan Default (`tujuan_surat`) | Struktur Kunci JSON `detail_layanan` |
|---|---|---|---|
| `bpjs_apbd` | `II` | `Kepala Dinas Kesehatan Kabupaten Banjar` | `{ "diagnosa_penyakit": string (wajib) }` |
| `pendidikan` | `III` | *(diisi petugas, misal `Kepala SMPN 1 Gambut`)* | `{ "jenis_bantuan_pendidikan": string (wajib, misal "Kartu Indonesia Pintar (KIP) Kuliah") }` |
| `bansos_ekonomi` | `IV` | `Kepala BAZNAS Kabupaten Banjar` | `{ "jenis_bantuan_ekonomi": string (wajib, misal "Bantuan Modal Usaha"), "instansi_penyalur": string (default "BAZNAS Kabupaten Banjar") }` |
| `biaya_pendampingan` | `V` | `Direktur RSJ Sambang Lihum` *(bisa diubah, misal `Kepala BAZNAS Kabupaten Banjar`)* | `{ "keperluan_bantuan": string (wajib, misal "Keringanan Biaya Berobat"), "verifikasi": { "petugas_verifikasi": string (wajib), "tanggal_verifikasi": "YYYY-MM-DD" (wajib), "dtsen_desil": string (wajib, misal "Desil 7" / "Non DTSEN"), "kondisi_tempat_tinggal": string (wajib), "kondisi_aset": string (wajib), "segmen_jaminan_kesehatan": string (wajib), "pekerjaan_kepala_keluarga": string (wajib), "tanggungan_kepala_keluarga": string (wajib) } }` |
| `reaktivasi_pbi` | `VI` | *(null — tidak pakai Yth. & tidak pakai SKTM)* | `{ "nomor_kartu_jkn": string (wajib, 13 digit misal "0001065762404"), "tanggal_nonaktif": "YYYY-MM-DD" (wajib) }` |
| `alat_bantu` | `VII` | `Kepala BAZNAS Kabupaten Banjar` | `{ "jenis_alat_bantu": string (wajib, misal "Alat Bantu Dengar") }` |

---

## 5. Data Seed Awal (`DatabaseSeeder`)

1. **Akun Awal (`AdminUserSeeder`):**
   - Admin: `admin@dinsos.local` (role `admin`)
   - Petugas Loket: `petugas@dinsos.local` (role `petugas`)
2. **Master Data (`MasterDataSeeder`):**
   - Pengaturan resmi DINSOSP3AP2KB Kabupaten Banjar (Martapura) + salinan logo Pemkab Banjar dari aset dokumen resmi.
   - Pejabat default: `INA WANGSIH, S.Kep. Ns` (`NIP. 19820114 201001 2 015`, `An. Kepala DINSOSP3AP2KB`, `Kepala Bidang Pemberdayaan Sosial dan Penanganan Fakir Miskin`, `Penata / III.c`).
   - Checklist `persyaratan` fisik awal per 6 layanan (KTP, KK, SKTM untuk layanan II–V & VII; Kartu JKN/KIS untuk layanan VI; plus dokumen pendukung spesifik).
