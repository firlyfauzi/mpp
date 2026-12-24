# Sistem Informasi Pelayanan & Arsip DinsosP3AP2KB Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Membangun aplikasi web Laravel 12 + Tailwind/TailAdmin (Blade & Alpine.js) untuk loket pelayanan DinsosP3AP2KB yang mencakup 6 layanan rekomendasi (cetak 1 PDF A4 gabungan: Surat Rekomendasi + Surat Pernyataan), 1 layanan pengaduan masyarakat via WhatsApp (upload file & tanggal upload), Master Warga auto-fill NIK, Master Pejabat/Persyaratan/Pengaturan, 2 role pengguna, serta Dashboard dan Laporan Rekap Excel/PDF.

**Architecture:** Aplikasi monolith Laravel 12 berbasis Blade + Alpine.js + Tailwind CSS v4 (layout TailAdmin). Enam layanan rekomendasi disimpan pada satu tabel `pelayanan` dengan validasi schema JSON per enum `JenisLayanan` dan dicetak via `barryvdh/laravel-dompdf` (A4 portrait 2 halaman); pengaduan masyarakat via WhatsApp dipisah ke tabel `pengaduan_masyarakat` + `pengaduan_lampiran` dengan penyimpanan private terautentikasi. Dashboard dan export laporan (`PhpSpreadsheet` + `DomPDF`) menggabungkan kedua sumber data melalui satu `LaporanQueryService`.

**Tech Stack:** Laravel 12, PHP 8.3 (floor >= 8.2), MySQL (Laragon) / SQLite `:memory:` (tests), Blade, Alpine.js 3, Tailwind CSS v4 (TailAdmin), ApexCharts, `barryvdh/laravel-dompdf`, `phpoffice/phpspreadsheet`, PHPUnit.

**Spec:** `docs/PRD.md`, `docs/DATABASE.md`, `docs/TEMPLATE-PDF.md`, `docs/UI-TAILADMIN.md`, `docs/ARCHITECTURE.md`, dan `docs/TASK.md` *(seluruhnya sudah difinalkan dari 7 file Word resmi DINSOSP3AP2KB Kabupaten Banjar pada T0.3)*

## Global Constraints

- PHP >= 8.2 (terdeteksi 8.3.29), Laravel 12, Composer 2.x, Node >= 20.
- Frontend wajib Blade + Alpine.js 3 + Tailwind CSS v4 dengan struktur visual TailAdmin (Sidebar Deep Navy `#304B8E`, Steel Blue `#4688BD`, Sky Cyan `#83D7EA`, canvas Warm Ivory `#F0EFE0`, card putih `#FFFFFF`; 4 grup menu + dropdown 6 layanan rekomendasi) — tanpa React/Vue/Livewire.
- Format nomor surat resmi DINSOSP3AP2KB Kabupaten Banjar: `400.9/{kode_layanan}/{urut}/DINSOSP3AP2KB` dengan kode layanan Romawi `II`–`VII` dan `nomor_urut` terpisah per `(jenis_layanan, tahun)` serta reset tahunan.
- Cetak dokumen rekomendasi wajib menggunakan `barryvdh/laravel-dompdf` kertas `A4` portrait dan selalu 1 file PDF gabungan: **2 halaman** (Surat Rekomendasi/Keterangan + Surat Pernyataan) untuk layanan `II, III, IV, VI, VII`, dan **3 halaman wajib** (Surat Rekomendasi + Surat Keterangan Hasil Verifikasi + Surat Pernyataan) khusus `biaya_pendampingan` (`V`).
- Mode tanda tangan Pejabat mendukung `tte_bsre` (catatan & footer BSrE/BSSN + opsi toggle `${ttd_pengirim}`) dan `ttd_basah` via Pengaturan; identitas & pejabat dikunci dalam `snapshot_pemohon`, `snapshot_penerima`, dan `snapshot_pejabat`.
- Status pelayanan memiliki 4 nilai (`draft`, `dicetak`, `selesai`, `dibatalkan`): status `selesai` mengunci edit secara permanen; `dibatalkan` memakai alasan opsional & dikecualikan dari rekap aktif; cetak PDF terkunci bila persyaratan `is_wajib` belum lengkap (tetap boleh simpan `draft`).
- Relasi FK ke `warga`, `pejabat`, dan `users` (`petugas_id`) wajib `restrictOnDelete()` agar arsip resmi tidak dapat terhapus berantai.
- Pengaduan Masyarakat tidak memiliki surat cetak, tidak memiliki surat pernyataan, dan tidak memiliki nomor surat dinas; fokus pada upload file (`jpg,jpeg,png,pdf`, maks 5 MB/file) dan `tanggal_upload`.
- Lampiran Pengaduan Masyarakat wajib disimpan di private storage (`local` disk, bukan `public`) dan diakses melalui route terautentikasi.
- 6 layanan rekomendasi menggunakan checklist persyaratan fisik tanpa upload file (`[{"id", "nama_dokumen", "is_wajib"}]`).
- 2 role pengguna: `admin` dan `petugas`; rute admin mengembalikan HTTP `403` untuk `petugas`.
- Seluruh label UI, pesan validasi, dan template dokumen dalam Bahasa Indonesia.
- Eksekusi wajib mengikuti urutan 24 micro-task spesifik di `docs/TASK.md` dan protokol checkpoint + Git di `AGENTS.md` (1 micro-task = berhenti & lapor; dilarang commit/push otomatis).

## Review Focus

1. **Race condition / bentrok Nomor Surat** saat dua petugas membuka form bersamaan: jika nomor surat hasil generate otomatis sudah dipakai saat submit, sistem harus meregenerasi nomor urut berikutnya secara transaksional; jika nomor hasil edit manual sudah dipakai, kembalikan error validasi `nomor_surat` (diuji di Task 4 & Task 5).
2. **Normalisasi NIK & skenario Pemohon = Penerima Manfaat**: NIK dengan spasi/strip dibersihkan sebelum validasi 16 digit, dan saat `sama_dengan_pemohon = true` sistem menggunakan `pemohon_id` sebagai `penerima_manfaat_id` tanpa memicu validasi penerima atau membuat duplikat `warga` (diuji di Task 3 & Task 5).
3. **Keamanan akses & validasi lampiran Pengaduan WA**: tamu tanpa login tidak boleh bisa mengunduh lampiran (`302` ke login), file berbahaya (`.php`, `.exe`) atau > 5 MB ditolak dengan `422`, dan petugas tidak boleh menghapus lampiran (`403`) (diuji di Task 7).
4. **Cetak PDF tahan error saat Logo belum diunggah atau Pejabat default kosong**: `PelayananPdfService` tetap merender PDF A4 valid (`application/pdf`, 200 OK) meskipun `logo_path` null/tidak ada di disk, dan saat cetak status `draft` otomatis berubah ke `dicetak` dengan `jumlah_cetak` bertambah (diuji di Task 6).
5. **Laporan & Dashboard pada periode kosong dan data soft-deleted**: ketika filter tanggal tidak menghasilkan data atau ada data yang di-soft-delete, Dashboard, Export Excel (`.xlsx`), dan Export PDF tetap sukses (`200`), mengecualikan data `softDeleted`, dan tidak error pada tabel/grafik kosong (diuji di Task 9).

---

## File Structure Map

- **Enums & Support:**
  - `app/Enums/JenisLayanan.php` — 6 jenis layanan rekomendasi + metadata label, kode, skema field khusus, dan view partial PDF.
  - `app/Enums/StatusPelayanan.php` — `draft`, `dicetak`, `selesai`, `dibatalkan`.
  - `app/Enums/StatusPengaduan.php` — `baru`, `diproses`, `selesai`.
  - `app/Enums/UserRole.php` — `admin`, `petugas`.
  - `app/Support/IndonesianFormat.php` — helper angka Romawi bulan, tanggal Indonesia, sanitasi NIK.
- **Models:** `User`, `Warga`, `Pejabat`, `Persyaratan`, `Pengaturan`, `Pelayanan`, `PengaduanMasyarakat`, `PengaduanLampiran`.
- **Services:**
  - `app/Services/NomorSuratGenerator.php` — generate preview & alokasi transaksional nomor surat unik per tahun.
  - `app/Services/WargaUpsertService.php` — cari/simpan/perbarui Master Warga berdasarkan NIK ter-normalisasi.
  - `app/Services/PelayananPdfService.php` — bangun PDF A4 2 halaman via DomPDF & update status cetak.
  - `app/Services/LaporanQueryService.php` — agregasi & rincian gabungan `pelayanan` + `pengaduan_masyarakat`.
  - `app/Services/RekapExcelExport.php` — generator `.xlsx` via `PhpSpreadsheet`.
- **Middleware & Requests:**
  - `app/Http/Middleware/EnsureUserHasRole.php`
  - `app/Http/Middleware/EnsureUserIsActive.php`
  - Form Requests per modul (`StoreWargaRequest`, `StorePelayananRequest`, `UpdatePelayananRequest`, `StorePengaduanRequest`, dll.).
- **Controllers:** `AuthController`, `DashboardController`, `PelayananController`, `PelayananCetakController`, `PengaduanController`, `PengaduanLampiranController`, `WargaController`, `WargaLookupController`, `PejabatController`, `PersyaratanController`, `PengaturanController`, `UserController`, `LaporanController`.
- **Views (TailAdmin Blade + Alpine.js):**
  - `resources/views/layouts/app.blade.php` (shell TailAdmin: sidebar, header, flash alerts)
  - `resources/views/layouts/guest.blade.php` (halaman login)
  - `resources/views/components/tailadmin/*` (stat-card, badge, modal, pagination, form inputs)
  - `resources/views/pdf/pelayanan-gabungan.blade.php`, `resources/views/pdf/partials/kop-surat.blade.php`, `resources/views/pdf/rekomendasi/*.blade.php`, `resources/views/pdf/surat-pernyataan.blade.php`, `resources/views/pdf/rekap-laporan.blade.php`
  - Views CRUD per modul di `resources/views/{dashboard,pelayanan,pengaduan,warga,pejabat,persyaratan,pengaturan,users,laporan}/`.

---

### Task 1: Project Scaffolding, Auth, Role Middleware & TailAdmin Base Layout

**Files:**
- Create: `composer.json`, `package.json`, `vite.config.js`, `.env.example` (via Laravel 12 installer)
- Create: `app/Enums/UserRole.php`
- Create: `app/Http/Middleware/EnsureUserHasRole.php`
- Create: `app/Http/Middleware/EnsureUserIsActive.php`
- Create: `app/Http/Controllers/AuthController.php`
- Create: `database/migrations/xxxx_add_role_and_is_active_to_users_table.php`
- Create: `database/seeders/AdminUserSeeder.php`
- Create: `resources/views/layouts/app.blade.php`
- Create: `resources/views/layouts/guest.blade.php`
- Create: `resources/views/auth/login.blade.php`
- Modify: `app/Models/User.php`, `bootstrap/app.php`, `routes/web.php`, `phpunit.xml`
- Test: `tests/Feature/AuthAndRoleAccessTest.php`

**Interfaces:**
- Consumes: Laravel 12 framework default auth & session.
- Produces:
  - `App\Enums\UserRole` (`Admin = 'admin'`, `Petugas = 'petugas'`)
  - `User::isAdmin(): bool`, `User::isActive(): bool`
  - Middleware aliases: `role:admin`, `active`
  - Named routes: `login`, `login.store`, `logout`, `dashboard`
  - Base Blade layout `@extends('layouts.app')` with `@yield('title')` and `@yield('content')`.

- [ ] **Step 1: Initialize Laravel 12 project & install dependencies**

Run in `c:\laragon\www\mpp` (without touching `docs/`):
- Install Laravel 12, then require `barryvdh/laravel-dompdf` and `phpoffice/phpspreadsheet`.
- Install NPM packages: `alpinejs`, `apexcharts`, Tailwind CSS v4 Vite setup; configure `phpunit.xml` to use `sqlite` `:memory:`.

- [ ] **Step 2: Write the failing auth & role access tests**

Create `tests/Feature/AuthAndRoleAccessTest.php`:
```php
public function test_guest_is_redirected_to_login(): void
{
    $this->get('/')->assertRedirect(route('login'));
}

public function test_active_user_can_login_and_inactive_user_is_rejected(): void
{
    $active = User::factory()->create(['role' => UserRole::Petugas, 'is_active' => true]);
    $inactive = User::factory()->create(['role' => UserRole::Petugas, 'is_active' => false]);

    $this->post(route('login.store'), ['email' => $inactive->email, 'password' => 'password'])
        ->assertSessionHasErrors('email');

    $this->post(route('login.store'), ['email' => $active->email, 'password' => 'password'])
        ->assertRedirect(route('dashboard'));
}

public function test_petugas_receives_403_on_admin_only_route(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas, 'is_active' => true]);
    $this->actingAs($petugas)->get('/admin-check')->assertForbidden();
}
```

- [ ] **Step 3: Run test to verify it fails**

Run: `php artisan test tests/Feature/AuthAndRoleAccessTest.php`
Expected: FAIL (routes/columns/enum not defined).

- [ ] **Step 4: Implement migration, `UserRole` enum, middlewares, `AuthController`, and TailAdmin base layout**

- Add `role` (string, default `'petugas'`) and `is_active` (boolean, default `true`) columns to `users`.
- Cast `role` to `UserRole` and `is_active` to `boolean` on `User`; add `isAdmin(): bool` and `isActive(): bool`.
- Register `role` (`EnsureUserHasRole`) and `active` (`EnsureUserIsActive`) middleware aliases in `bootstrap/app.php`.
- Implement `AuthController::create()`, `store()`, `destroy()` with inactive-user rejection.
- Build TailAdmin responsive shell in `resources/views/layouts/app.blade.php` (Alpine.js sidebar toggle, menu grouping: Utama, Pelayanan, Master Data [khusus admin], Laporan, Pengaturan [khusus admin]) and `resources/views/auth/login.blade.php`.
- Seed default admin (`admin@dinsos.local`) and petugas (`petugas@dinsos.local`) in `AdminUserSeeder`.

- [ ] **Step 5: Run tests & Vite build to verify**

Run: `php artisan test tests/Feature/AuthAndRoleAccessTest.php` and `npm run build`
Expected: PASS (3 tests passing, assets built cleanly).

- [ ] **Step 6: Commit**

```bash
git add .
git commit -m "feat: scaffold laravel 12 with tailadmin layout, auth, and role middleware"
```

---

### Task 2: Master Data — Pengaturan Instansi, Pejabat Penandatangan, & Persyaratan

**Files:**
- Create: `app/Enums/JenisLayanan.php`
- Create: `app/Support/IndonesianFormat.php`
- Create: `database/migrations/xxxx_create_pejabat_table.php`
- Create: `database/migrations/xxxx_create_persyaratan_table.php`
- Create: `database/migrations/xxxx_create_pengaturan_table.php`
- Create: `app/Models/Pejabat.php`
- Create: `app/Models/Persyaratan.php`
- Create: `app/Models/Pengaturan.php`
- Create: `database/seeders/MasterDataSeeder.php`
- Create: `app/Http/Controllers/PejabatController.php`
- Create: `app/Http/Controllers/PersyaratanController.php`
- Create: `app/Http/Controllers/PengaturanController.php`
- Create: `resources/views/pejabat/{index,form}.blade.php`
- Create: `resources/views/persyaratan/{index,form}.blade.php`
- Create: `resources/views/pengaturan/edit.blade.php`
- Modify: `routes/web.php`, `database/seeders/DatabaseSeeder.php`
- Test: `tests/Feature/MasterDataManagementTest.php`

**Interfaces:**
- Consumes: Task 1 `role:admin`, `active`, `layouts.app`.
- Produces:
  - `App\Enums\JenisLayanan` cases: `BpjsApbd = 'bpjs_apbd'`, `Pendidikan = 'pendidikan'`, `BansosEkonomi = 'bansos_ekonomi'`, `BiayaPendampingan = 'biaya_pendampingan'`, `ReaktivasiPbi = 'reaktivasi_pbi'`, `AlatBantu = 'alat_bantu'`; methods `label(): string`, `shortLabel(): string`, `detailRules(): array`, `detailFields(): array`, `pdfPartialView(): string`, `allValues(): array`.
  - `App\Support\IndonesianFormat::bulanRomawi(int $month): string`, `tanggalIndonesia(\Carbon\CarbonInterface $date): string`, `sanitizeNik(?string $value): string`.
  - `Pengaturan::getValue(string $key, ?string $default = null): ?string`, `Pengaturan::setValue(string $key, ?string $value): void`, `Pengaturan::allAsMap(): array`.
  - `Pejabat::scopeActive($query)`, `Pejabat::defaultActive(): ?Pejabat`.
  - `Persyaratan::forLayanan(JenisLayanan $layanan): Collection`.
  - Routes (admin-only): `pejabat.*`, `persyaratan.*`, `pengaturan.edit`, `pengaturan.update`.

- [ ] **Step 1: Write the failing feature tests**

Create `tests/Feature/MasterDataManagementTest.php`:
```php
public function test_admin_can_manage_pejabat_and_only_one_default_is_active(): void
{
    $admin = User::factory()->create(['role' => UserRole::Admin]);
    $this->actingAs($admin)->post(route('pejabat.store'), [
        'nama' => 'Drs. Budi Santoso', 'nip' => '197001011998031001',
        'jabatan' => 'Kepala Dinas', 'is_default' => true, 'is_active' => true,
    ])->assertRedirect(route('pejabat.index'));

    $this->actingAs($admin)->post(route('pejabat.store'), [
        'nama' => 'Siti Aminah, S.Sos', 'nip' => '197502022000032002',
        'jabatan' => 'Sekretaris Dinas', 'is_default' => true, 'is_active' => true,
    ])->assertRedirect(route('pejabat.index'));

    $this->assertSame(1, Pejabat::where('is_default', true)->count());
    $this->assertSame('Siti Aminah, S.Sos', Pejabat::defaultActive()->nama);
}

public function test_admin_can_update_pengaturan_and_upload_logo(): void
{
    Storage::fake('public');
    $admin = User::factory()->create(['role' => UserRole::Admin]);
    $this->actingAs($admin)->put(route('pengaturan.update'), [
        'nama_pemda' => 'PEMERINTAH KABUPATEN CONTOH',
        'nama_dinas' => 'DINAS SOSIAL P3AP2KB',
        'alamat_dinas' => 'Jl. Merdeka No. 1',
        'kota_surat' => 'Contoh',
        'format_nomor_surat' => '460/{urut}/DINSOSP3AP2KB/{bulan_romawi}/{tahun}',
        'logo' => UploadedFile::fake()->image('logo.png', 200, 200),
    ])->assertRedirect(route('pengaturan.edit'));

    $this->assertSame('DINAS SOSIAL P3AP2KB', Pengaturan::getValue('nama_dinas'));
    Storage::disk('public')->assertExists(Pengaturan::getValue('logo_path'));
}

public function test_petugas_cannot_access_master_admin_routes(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $this->actingAs($petugas)->get(route('pejabat.index'))->assertForbidden();
    $this->actingAs($petugas)->get(route('persyaratan.index'))->assertForbidden();
    $this->actingAs($petugas)->get(route('pengaturan.edit'))->assertForbidden();
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/MasterDataManagementTest.php`
Expected: FAIL (classes/routes not defined).

- [ ] **Step 3: Implement `JenisLayanan`, `IndonesianFormat`, migrations, models, seeders, controllers & TailAdmin views**

- Implement `JenisLayanan` enum with exact 6 service keys, labels, `detailRules()`, `detailFields()`, and `pdfPartialView()` matching Spec Section 3A.
- Implement `IndonesianFormat` helper (`bulanRomawi`, `tanggalIndonesia`, `sanitizeNik`).
- Create `pejabat`, `persyaratan`, `pengaturan` migrations and models. Setting `is_default = true` on a `Pejabat` clears `is_default` on all other rows inside a transaction.
- Seed default `pengaturan`, 1 default `pejabat`, and realistic checklist `persyaratan` for each of the 6 services in `MasterDataSeeder` (e.g., Fotokopi KTP, Fotokopi KK, SKTM, Surat Rujukan RS / Surat Keterangan Sekolah / Foto Kondisi).
- Implement `PejabatController`, `PersyaratanController`, `PengaturanController` behind `['auth', 'active', 'role:admin']`, plus TailAdmin Blade views.

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/MasterDataManagementTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add master pejabat, persyaratan, pengaturan, and JenisLayanan enum"
```

---

### Task 3: Master Warga & Endpoint Auto-Fill NIK

**Files:**
- Create: `database/migrations/xxxx_create_warga_table.php`
- Create: `app/Models/Warga.php`
- Create: `app/Services/WargaUpsertService.php`
- Create: `app/Http/Requests/StoreWargaRequest.php`
- Create: `app/Http/Requests/UpdateWargaRequest.php`
- Create: `app/Http/Controllers/WargaController.php`
- Create: `app/Http/Controllers/WargaLookupController.php`
- Create: `resources/views/warga/{index,create,edit,show}.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/WargaManagementTest.php`

**Interfaces:**
- Consumes: Task 1 auth/role middleware, Task 2 `IndonesianFormat::sanitizeNik()`.
- Produces:
  - `App\Models\Warga` (casts: `tanggal_lahir => 'date'`, `status_dtks => 'boolean'`).
  - `App\Services\WargaUpsertService::upsertByNik(array $attributes): Warga`
  - Named routes: `warga.index`, `warga.create`, `warga.store`, `warga.show`, `warga.edit`, `warga.update`, `warga.destroy` (admin-only), `api.warga.cari-nik`.

- [ ] **Step 1: Write the failing feature tests (including Review Focus #2 NIK normalization)**

Create `tests/Feature/WargaManagementTest.php`:
```php
public function test_nik_with_spaces_or_dashes_is_normalized_and_stored_as_16_digits(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $this->actingAs($petugas)->post(route('warga.store'), [
        'nik' => '3201-0112 0399 0001',
        'no_kk' => '3201011203990002',
        'nama' => 'Ahmad Fauzi',
        'tempat_lahir' => 'Bandung',
        'tanggal_lahir' => '1999-03-12',
        'jenis_kelamin' => 'L',
        'alamat' => 'Jl. Melati No. 5',
        'kelurahan' => 'Sukamaju',
        'kecamatan' => 'Cidadap',
    ])->assertRedirect(route('warga.index'));

    $this->assertDatabaseHas('warga', ['nik' => '3201011203990001', 'nama' => 'Ahmad Fauzi']);
}

public function test_lookup_by_nik_returns_warga_json_or_not_found(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    Warga::factory()->create(['nik' => '3201011203990001', 'nama' => 'Ahmad Fauzi']);

    $this->actingAs($petugas)
        ->getJson(route('api.warga.cari-nik', ['nik' => '3201 0112 0399 0001']))
        ->assertOk()
        ->assertJsonPath('found', true)
        ->assertJsonPath('data.nama', 'Ahmad Fauzi');

    $this->actingAs($petugas)
        ->getJson(route('api.warga.cari-nik', ['nik' => '9999999999999999']))
        ->assertOk()
        ->assertJsonPath('found', false);
}

public function test_petugas_cannot_delete_warga_but_admin_can(): void
{
    $warga = Warga::factory()->create();
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $admin = User::factory()->create(['role' => UserRole::Admin]);

    $this->actingAs($petugas)->delete(route('warga.destroy', $warga))->assertForbidden();
    $this->actingAs($admin)->delete(route('warga.destroy', $warga))->assertRedirect(route('warga.index'));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/WargaManagementTest.php`
Expected: FAIL (model/routes not defined).

- [ ] **Step 3: Implement `warga` migration, model, factory, `WargaUpsertService`, controllers & TailAdmin views**

- In `StoreWargaRequest` and `UpdateWargaRequest`, normalize `nik` and `no_kk` via `prepareForValidation()` using `IndonesianFormat::sanitizeNik()` before validating `digits:16` and `unique:warga,nik`.
- Implement `WargaUpsertService::upsertByNik(array $attributes): Warga` using `Warga::updateOrCreate(['nik' => $cleanNik], $payload)`.
- Implement `WargaLookupController::__invoke(Request $request)` returning JSON `{ found: bool, data: array|null }` with formatted `tanggal_lahir` (`Y-m-d`).
- Build searchable/paginated `warga/index.blade.php` (search by NIK, No. KK, Nama, Kelurahan) and TailAdmin forms.

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/WargaManagementTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add master warga CRUD, NIK normalization, and auto-fill lookup API"
```

---

### Task 4: Skema Pelayanan Rekomendasi & Service Generator Nomor Surat

**Files:**
- Create: `app/Enums/StatusPelayanan.php`
- Create: `database/migrations/xxxx_create_pelayanan_table.php`
- Create: `app/Models/Pelayanan.php`
- Create: `database/factories/PelayananFactory.php`
- Create: `app/Services/NomorSuratGenerator.php`
- Test: `tests/Unit/NomorSuratGeneratorTest.php`

**Interfaces:**
- Consumes: Task 2 `JenisLayanan`, `Pengaturan`, `IndonesianFormat`, `Pejabat`; Task 3 `Warga`.
- Produces:
  - `App\Enums\StatusPelayanan` (`Draft = 'draft'`, `Dicetak = 'dicetak'`, `Selesai = 'selesai'`).
  - `App\Models\Pelayanan` (relations: `pemohon()`, `penerimaManfaat()`, `pejabat()`, `petugas()`; casts: `jenis_layanan => JenisLayanan::class`, `status => StatusPelayanan::class`, `tanggal_pelayanan => 'date'`, `sama_dengan_pemohon => 'boolean'`, `detail_layanan => 'array'`, `checklist_persyaratan => 'array'`, `dicetak_at => 'datetime'`; `SoftDeletes`).
  - `App\Services\NomorSuratGenerator::previewNext(\Carbon\CarbonInterface $tanggal): array` returning `['nomor_surat' => string, 'nomor_urut' => int, 'tahun' => int]`.
  - `App\Services\NomorSuratGenerator::allocate(\Carbon\CarbonInterface $tanggal, ?string $customNomor = null, bool $isManualOverride = false): array` returning `['nomor_surat' => string, 'nomor_urut' => int, 'tahun' => int]`.

- [ ] **Step 1: Write the failing unit tests (including Review Focus #1 sequence & collision handling)**

Create `tests/Unit/NomorSuratGeneratorTest.php`:
```php
public function test_preview_formats_number_with_roman_month_and_padded_sequence(): void
{
    Pengaturan::setValue('format_nomor_surat', '460/{urut}/DINSOSP3AP2KB/{bulan_romawi}/{tahun}');
    $result = app(NomorSuratGenerator::class)->previewNext(Carbon::parse('2026-12-17'));

    $this->assertSame('460/001/DINSOSP3AP2KB/XII/2026', $result['nomor_surat']);
    $this->assertSame(1, $result['nomor_urut']);
    $this->assertSame(2026, $result['tahun']);
}

public function test_allocate_skips_taken_automatic_number_and_resets_per_year(): void
{
    Pengaturan::setValue('format_nomor_surat', '460/{urut}/DINSOSP3AP2KB/{bulan_romawi}/{tahun}');
    Pelayanan::factory()->create([
        'nomor_surat' => '460/001/DINSOSP3AP2KB/XII/2026',
        'nomor_urut' => 1,
        'tahun' => 2026,
    ]);

    $gen = app(NomorSuratGenerator::class);
    $next2026 = $gen->allocate(Carbon::parse('2026-12-17'), '460/001/DINSOSP3AP2KB/XII/2026', false);
    $first2027 = $gen->allocate(Carbon::parse('2027-01-05'));

    $this->assertSame('460/002/DINSOSP3AP2KB/XII/2026', $next2026['nomor_surat']);
    $this->assertSame('460/001/DINSOSP3AP2KB/I/2027', $first2027['nomor_surat']);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Unit/NomorSuratGeneratorTest.php`
Expected: FAIL.

- [ ] **Step 3: Implement `StatusPelayanan`, `pelayanan` migration/model/factory, and `NomorSuratGenerator`**

- `NomorSuratGenerator::allocate()` checks `Pelayanan::withTrashed()->where('tahun', $tahun)->max('nomor_urut')` (so soft-deleted numbers are never reused accidentally) and increments while `Pelayanan::withTrashed()->where('nomor_surat', $candidate)->exists()` when `$isManualOverride === false`.
- When `$isManualOverride === true` and `$customNomor` is filled, return `$customNomor` directly (uniqueness enforced by Form Request validation).

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Unit/NomorSuratGeneratorTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add pelayanan schema and collision-safe NomorSuratGenerator"
```

---

### Task 5: Formulir & Manajemen 6 Layanan Rekomendasi (Dynamic TailAdmin Form)

**Files:**
- Create: `app/Http/Requests/StorePelayananRequest.php`
- Create: `app/Http/Requests/UpdatePelayananRequest.php`
- Create: `app/Http/Controllers/PelayananController.php`
- Create: `resources/views/pelayanan/index.blade.php`
- Create: `resources/views/pelayanan/create.blade.php`
- Create: `resources/views/pelayanan/edit.blade.php`
- Create: `resources/views/pelayanan/show.blade.php`
- Create: `resources/views/pelayanan/partials/form-fields.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/PelayananWorkflowTest.php`

**Interfaces:**
- Consumes: Task 2 (`JenisLayanan`, `Pejabat`, `Persyaratan`), Task 3 (`WargaUpsertService`, `api.warga.cari-nik`), Task 4 (`Pelayanan`, `StatusPelayanan`, `NomorSuratGenerator`).
- Produces:
  - Named routes: `pelayanan.index`, `pelayanan.create`, `pelayanan.store`, `pelayanan.show`, `pelayanan.edit`, `pelayanan.update`, `pelayanan.status`, `pelayanan.destroy` (admin-only).
  - Form action parameter `after_save` (`draft` -> redirect `pelayanan.show`, `cetak` -> redirect `pelayanan.show` with flash flag/auto-open `pelayanan.cetak`).

- [ ] **Step 1: Write the failing feature tests (including Review Focus #1 & #2)**

Create `tests/Feature/PelayananWorkflowTest.php`:
```php
public function test_petugas_can_create_pelayanan_with_same_beneficiary_and_auto_upsert_warga(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $pejabat = Pejabat::factory()->create(['is_default' => true, 'is_active' => true]);

    $response = $this->actingAs($petugas)->post(route('pelayanan.store'), [
        'jenis_layanan' => JenisLayanan::BpjsApbd->value,
        'tanggal_pelayanan' => '2026-12-17',
        'pejabat_id' => $pejabat->id,
        'sama_dengan_pemohon' => '1',
        'pemohon' => [
            'nik' => '3201011203990001', 'nama' => 'Budi', 'tempat_lahir' => 'Makassar',
            'tanggal_lahir' => '1990-01-01', 'jenis_kelamin' => 'L', 'alamat' => 'Jl. A',
            'kelurahan' => 'Kel A', 'kecamatan' => 'Kec A',
        ],
        'detail' => [
            'nama_faskes' => 'RSUD Wahidin', 'diagnosa' => 'DBD', 'jenis_perawatan' => 'rawat_inap',
        ],
        'checklist_persyaratan' => ['Fotokopi KTP', 'Fotokopi KK'],
        'after_save' => 'draft',
    ]);

    $response->assertRedirect();
    $pelayanan = Pelayanan::firstOrFail();
    $this->assertSame($pelayanan->pemohon_id, $pelayanan->penerima_manfaat_id);
    $this->assertSame(1, Warga::count());
    $this->assertSame('RSUD Wahidin', $pelayanan->detail_layanan['nama_faskes']);
}

public function test_different_beneficiary_creates_two_warga_records_and_validates_service_specific_fields(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $pejabat = Pejabat::factory()->create(['is_default' => true, 'is_active' => true]);

    $this->actingAs($petugas)->post(route('pelayanan.store'), [
        'jenis_layanan' => JenisLayanan::AlatBantu->value,
        'tanggal_pelayanan' => '2026-12-17',
        'pejabat_id' => $pejabat->id,
        'sama_dengan_pemohon' => '0',
        'hubungan_pemohon' => 'Anak Kandung',
        'pemohon' => [
            'nik' => '3201011203990001', 'nama' => 'Pemohon', 'tempat_lahir' => 'A',
            'tanggal_lahir' => '1990-01-01', 'jenis_kelamin' => 'L', 'alamat' => 'Jl. A',
            'kelurahan' => 'Kel A', 'kecamatan' => 'Kec A',
        ],
        'penerima' => [
            'nik' => '3201011203990002', 'nama' => 'Penerima', 'tempat_lahir' => 'A',
            'tanggal_lahir' => '1955-01-01', 'jenis_kelamin' => 'P', 'alamat' => 'Jl. A',
            'kelurahan' => 'Kel A', 'kecamatan' => 'Kec A',
        ],
        'detail' => [], // missing jenis_alat_bantu & kondisi_medis
    ])->assertSessionHasErrors(['detail.jenis_alat_bantu', 'detail.kondisi_medis']);
}

public function test_concurrent_auto_number_collision_reallocates_without_error_while_manual_duplicate_fails(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $pejabat = Pejabat::factory()->create(['is_default' => true, 'is_active' => true]);
    Pelayanan::factory()->create([
        'nomor_surat' => '460/001/DINSOSP3AP2KB/XII/2026', 'nomor_urut' => 1, 'tahun' => 2026,
    ]);

    // Auto-generated (is_manual_nomor = 0) with stale preview should auto-advance to 002
    $payload = [
        'jenis_layanan' => JenisLayanan::AlatBantu->value,
        'tanggal_pelayanan' => '2026-12-17',
        'nomor_surat' => '460/001/DINSOSP3AP2KB/XII/2026',
        'is_manual_nomor' => '0',
        'pejabat_id' => $pejabat->id,
        'sama_dengan_pemohon' => '1',
        'pemohon' => [
            'nik' => '3201011203990009', 'nama' => 'Warga X', 'tempat_lahir' => 'A',
            'tanggal_lahir' => '1980-01-01', 'jenis_kelamin' => 'L', 'alamat' => 'Jl. A',
            'kelurahan' => 'Kel A', 'kecamatan' => 'Kec A',
        ],
        'detail' => ['jenis_alat_bantu' => 'Kursi Roda', 'kondisi_medis' => 'Lumpuh'],
    ];
    $this->actingAs($petugas)->post(route('pelayanan.store'), $payload)->assertRedirect();
    $this->assertDatabaseHas('pelayanan', ['nomor_surat' => '460/002/DINSOSP3AP2KB/XII/2026']);

    // Manual override duplicate must fail validation
    $payload['is_manual_nomor'] = '1';
    $payload['nomor_surat'] = '460/001/DINSOSP3AP2KB/XII/2026';
    $this->actingAs($petugas)->post(route('pelayanan.store'), $payload)
        ->assertSessionHasErrors('nomor_surat');
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/PelayananWorkflowTest.php`
Expected: FAIL.

- [ ] **Step 3: Implement Requests, `PelayananController`, and dynamic TailAdmin + Alpine.js views**

- `StorePelayananRequest` merges `JenisLayanan::from($this->jenis_layanan)->detailRules()` dynamically, sanitizes `pemohon.nik` & `penerima.nik`, skips `penerima.*` rules when `sama_dengan_pemohon` is true, and validates unique `nomor_surat` only when `is_manual_nomor` is true.
- `PelayananController::store()` runs inside `DB::transaction()`: upserts `pemohon` (and `penerima` if different), allocates `nomor_surat` via `NomorSuratGenerator::allocate()`, stores snapshot of checked `checklist_persyaratan`, and creates `Pelayanan`.
- `PelayananController::index()` supports search (`nomor_surat`, `nik`, `nama` pemohon/penerima), filter `jenis_layanan`, `status`, and date range.
- `resources/views/pelayanan/partials/form-fields.blade.php` uses Alpine.js `x-data` for:
  - Selecting 1 of 6 services -> dynamically showing that service's `detail.*` fields and its `persyaratan` checklist.
  - Typing 16-digit NIK -> debounced `fetch` to `api.warga.cari-nik` to auto-fill Pemohon/Penerima fields with a visual status pill.
  - Checkbox `sama_dengan_pemohon` toggling Penerima section.
  - Tracking whether user manually edited `nomor_surat` (`is_manual_nomor`).
  - Two submit buttons: **"Simpan & Cetak PDF"** (`after_save=cetak`) and **"Simpan Draft"** (`after_save=draft`).

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/PelayananWorkflowTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add 6 recommendation services CRUD with dynamic Alpine form and NIK auto-fill"
```

---

### Task 6: Cetak PDF A4 Gabungan (Surat Rekomendasi + Surat Pernyataan)

**Files:**
- Create: `app/Services/PelayananPdfService.php`
- Create: `app/Http/Controllers/PelayananCetakController.php`
- Create: `resources/views/pdf/pelayanan-gabungan.blade.php`
- Create: `resources/views/pdf/partials/kop-surat.blade.php`
- Create: `resources/views/pdf/rekomendasi/bpjs-apbd.blade.php`
- Create: `resources/views/pdf/rekomendasi/pendidikan.blade.php`
- Create: `resources/views/pdf/rekomendasi/bansos-ekonomi.blade.php`
- Create: `resources/views/pdf/rekomendasi/biaya-pendampingan.blade.php`
- Create: `resources/views/pdf/rekomendasi/reaktivasi-pbi.blade.php`
- Create: `resources/views/pdf/rekomendasi/alat-bantu.blade.php`
- Create: `resources/views/pdf/surat-pernyataan.blade.php`
- Modify: `routes/web.php`, `resources/views/pelayanan/show.blade.php`
- Test: `tests/Feature/PelayananCetakPdfTest.php`

**Interfaces:**
- Consumes: Task 2 (`Pengaturan`, `JenisLayanan`, `IndonesianFormat`), Task 4 (`Pelayanan`, `StatusPelayanan`).
- Produces:
  - `App\Services\PelayananPdfService::generateCombinedA4(Pelayanan $pelayanan): \Barryvdh\DomPDF\PDF`
  - `App\Services\PelayananPdfService::recordPrintAndStream(Pelayanan $pelayanan): \Illuminate\Http\Response`
  - Named route: `pelayanan.cetak` (`GET /pelayanan/{pelayanan}/cetak`).

- [ ] **Step 1: Write the failing feature tests (including Review Focus #4 missing logo resilience)**

Create `tests/Feature/PelayananCetakPdfTest.php`:
```php
public function test_cetak_streams_combined_a4_pdf_and_updates_status_from_draft_to_dicetak(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $pelayanan = Pelayanan::factory()->create([
        'status' => StatusPelayanan::Draft,
        'jumlah_cetak' => 0,
        'dicetak_at' => null,
    ]);

    $response = $this->actingAs($petugas)->get(route('pelayanan.cetak', $pelayanan));

    $response->assertOk()->assertHeader('content-type', 'application/pdf');
    $pelayanan->refresh();
    $this->assertSame(StatusPelayanan::Dicetak, $pelayanan->status);
    $this->assertSame(1, $pelayanan->jumlah_cetak);
    $this->assertNotNull($pelayanan->dicetak_at);
}

public function test_cetak_renders_cleanly_for_all_6_services_even_without_logo(): void
{
    Pengaturan::setValue('logo_path', 'logos/missing-file.png');
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);

    foreach (JenisLayanan::cases() as $jenis) {
        $pelayanan = Pelayanan::factory()->create(['jenis_layanan' => $jenis]);
        $this->actingAs($petugas)->get(route('pelayanan.cetak', $pelayanan))
            ->assertOk()
            ->assertHeader('content-type', 'application/pdf');
    }
}

public function test_reprinting_selesai_pelayanan_increments_count_without_downgrading_status(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $pelayanan = Pelayanan::factory()->create([
        'status' => StatusPelayanan::Selesai,
        'jumlah_cetak' => 2,
    ]);

    $this->actingAs($petugas)->get(route('pelayanan.cetak', $pelayanan))->assertOk();
    $pelayanan->refresh();
    $this->assertSame(StatusPelayanan::Selesai, $pelayanan->status);
    $this->assertSame(3, $pelayanan->jumlah_cetak);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/PelayananCetakPdfTest.php`
Expected: FAIL.

- [ ] **Step 3: Implement `PelayananPdfService`, `PelayananCetakController`, and A4 Blade templates**

- `PelayananPdfService::generateCombinedA4()` resolves logo to base64 data URI only if `Storage::disk('public')->exists($logoPath)` (never passing a broken file path to DomPDF), sets `->setPaper('a4', 'portrait')`, and loads `pdf.pelayanan-gabungan`.
- `pdf/pelayanan-gabungan.blade.php` renders:
  - Page 1: `kop-surat` + Nomor/Sifat/Lampiran/Perihal + dynamic `@include($pelayanan->jenis_layanan->pdfPartialView())` + Pejabat signature block.
  - `<div style="page-break-after: always;"></div>`
  - Page 2: `pdf.surat-pernyataan` (identitas pengadu/pemohon, pernyataan kebenaran dokumen & kesediaan mempertanggungjawabkan secara hukum, kota/tanggal, kotak Materai Rp 10.000, nama terang pengadu).
- `recordPrintAndStream()` increments `jumlah_cetak`, updates `dicetak_at`, transitions `draft` -> `dicetak` (leaving `selesai` intact), and streams inline PDF (`Content-Disposition: inline`).
- Add **"Cetak PDF (Surat + Pernyataan)"** button (`target="_blank"`) on `pelayanan/show.blade.php` and `pelayanan/index.blade.php`.

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/PelayananCetakPdfTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add combined A4 DomPDF generator for 6 recommendation letters and statement letter"
```

---

### Task 7: Modul Pengaduan Masyarakat via WhatsApp (Upload File & Tanggal Upload)

**Files:**
- Create: `app/Enums/StatusPengaduan.php`
- Create: `database/migrations/xxxx_create_pengaduan_masyarakat_table.php`
- Create: `database/migrations/xxxx_create_pengaduan_lampiran_table.php`
- Create: `app/Models/PengaduanMasyarakat.php`
- Create: `app/Models/PengaduanLampiran.php`
- Create: `database/factories/PengaduanMasyarakatFactory.php`
- Create: `app/Http/Requests/StorePengaduanRequest.php`
- Create: `app/Http/Requests/UpdatePengaduanRequest.php`
- Create: `app/Http/Controllers/PengaduanController.php`
- Create: `app/Http/Controllers/PengaduanLampiranController.php`
- Create: `resources/views/pengaduan/{index,create,edit,show}.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/PengaduanMasyarakatTest.php`

**Interfaces:**
- Consumes: Task 1 auth/role middleware & `layouts.app`.
- Produces:
  - `App\Enums\StatusPengaduan` (`Baru = 'baru'`, `Diproses = 'diproses'`, `Selesai = 'selesai'`).
  - `App\Models\PengaduanMasyarakat` (`lampiran()`, `petugas()`, `SoftDeletes`) & `App\Models\PengaduanLampiran` (`pengaduan()`).
  - Named routes: `pengaduan.index`, `pengaduan.create`, `pengaduan.store`, `pengaduan.show`, `pengaduan.edit`, `pengaduan.update`, `pengaduan.destroy` (admin-only), `pengaduan.lampiran.download`, `pengaduan.lampiran.destroy` (admin-only).

- [ ] **Step 1: Write the failing feature tests (including Review Focus #3 private attachment security)**

Create `tests/Feature/PengaduanMasyarakatTest.php`:
```php
public function test_petugas_can_create_pengaduan_with_private_attachments_and_upload_date(): void
{
    Storage::fake('local');
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);

    $this->actingAs($petugas)->post(route('pengaduan.store'), [
        'tanggal_upload' => '2026-12-17',
        'nama_pelapor' => 'Ibu Rina',
        'no_whatsapp' => '081234567890',
        'keterangan' => 'Pengaduan kartu KIS tidak aktif',
        'lampiran' => [
            UploadedFile::fake()->image('chat-wa.jpg'),
            UploadedFile::fake()->create('lampiran.pdf', 500, 'application/pdf'),
        ],
    ])->assertRedirect(route('pengaduan.index'));

    $pengaduan = PengaduanMasyarakat::with('lampiran')->firstOrFail();
    $this->assertSame('2026-12-17', $pengaduan->tanggal_upload->toDateString());
    $this->assertCount(2, $pengaduan->lampiran);
    Storage::disk('local')->assertExists($pengaduan->lampiran[0]->path_file);
}

public function test_invalid_mime_type_or_oversized_attachment_is_rejected(): void
{
    Storage::fake('local');
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);

    $this->actingAs($petugas)->post(route('pengaduan.store'), [
        'tanggal_upload' => '2026-12-17',
        'nama_pelapor' => 'Test',
        'lampiran' => [UploadedFile::fake()->create('exploit.php', 10, 'application/x-php')],
    ])->assertSessionHasErrors('lampiran.0');

    $this->actingAs($petugas)->post(route('pengaduan.store'), [
        'tanggal_upload' => '2026-12-17',
        'nama_pelapor' => 'Test',
        'lampiran' => [UploadedFile::fake()->create('besar.pdf', 6000, 'application/pdf')],
    ])->assertSessionHasErrors('lampiran.0');
}

public function test_guest_cannot_download_attachment_and_petugas_cannot_delete_pengaduan(): void
{
    Storage::fake('local');
    $pengaduan = PengaduanMasyarakat::factory()->create();
    $path = UploadedFile::fake()->image('bukti.png')->store('pengaduan/2026/12', 'local');
    $lampiran = $pengaduan->lampiran()->create([
        'nama_asli' => 'bukti.png', 'path_file' => $path, 'mime_type' => 'image/png', 'ukuran_bytes' => 100,
    ]);

    $this->get(route('pengaduan.lampiran.download', $lampiran))->assertRedirect(route('login'));

    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $this->actingAs($petugas)->get(route('pengaduan.lampiran.download', $lampiran))->assertOk();
    $this->actingAs($petugas)->delete(route('pengaduan.destroy', $pengaduan))->assertForbidden();
    $this->actingAs($petugas)->delete(route('pengaduan.lampiran.destroy', $lampiran))->assertForbidden();
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/PengaduanMasyarakatTest.php`
Expected: FAIL.

- [ ] **Step 3: Implement migrations, models, requests, controllers & TailAdmin views**

- Validate `lampiran` (`required` on create, `array`, `min:1`), each item `file|mimes:jpg,jpeg,png,pdf|max:5120`.
- Store uploaded files in `Storage::disk('local')->putFile("pengaduan/{$year}/{$month}", $file)` (private storage).
- `PengaduanLampiranController::download()` streams/downloads via `Storage::disk('local')->response($lampiran->path_file, $lampiran->nama_asli)`.
- Build TailAdmin views for Pengaduan Masyarakat (index with date/status/search filter, drag-and-drop/multi-file upload form with `tanggal_upload` defaulting to today, detail page with image/PDF preview & download links).

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/PengaduanMasyarakatTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add WhatsApp pengaduan masyarakat module with private file attachments"
```

---

### Task 8: Manajemen Pengguna (Admin Only)

**Files:**
- Create: `app/Http/Requests/StoreUserRequest.php`
- Create: `app/Http/Requests/UpdateUserRequest.php`
- Create: `app/Http/Controllers/UserController.php`
- Create: `resources/views/users/{index,create,edit}.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/UserManagementTest.php`

**Interfaces:**
- Consumes: Task 1 `User`, `UserRole`, `role:admin`.
- Produces:
  - Named routes (admin-only): `users.index`, `users.create`, `users.store`, `users.edit`, `users.update`, `users.toggle-active`.

- [ ] **Step 1: Write the failing feature tests**

Create `tests/Feature/UserManagementTest.php`:
```php
public function test_admin_can_create_petugas_and_cannot_deactivate_self(): void
{
    $admin = User::factory()->create(['role' => UserRole::Admin, 'is_active' => true]);

    $this->actingAs($admin)->post(route('users.store'), [
        'name' => 'Petugas Loket 1',
        'email' => 'loket1@dinsos.local',
        'password' => 'rahasia123',
        'password_confirmation' => 'rahasia123',
        'role' => UserRole::Petugas->value,
        'is_active' => true,
    ])->assertRedirect(route('users.index'));

    $this->assertDatabaseHas('users', ['email' => 'loket1@dinsos.local', 'role' => 'petugas']);

    $this->actingAs($admin)->patch(route('users.toggle-active', $admin))
        ->assertSessionHasErrors('user');
    $this->assertTrue($admin->fresh()->is_active);
}

public function test_petugas_cannot_access_user_management(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    $this->actingAs($petugas)->get(route('users.index'))->assertForbidden();
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/UserManagementTest.php`
Expected: FAIL.

- [ ] **Step 3: Implement `UserController`, Form Requests, and TailAdmin views**

- Password optional on edit (only hashed & updated if filled).
- Prevent admin from deactivating their own account or changing their own role away from `admin` if they are the last active admin.

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/UserManagementTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add admin-only user management with self-lockout protection"
```

---

### Task 9: Dashboard Statistik & Laporan Rekapitulasi (Export Excel `.xlsx` & PDF)

**Files:**
- Create: `app/Services/LaporanQueryService.php`
- Create: `app/Services/RekapExcelExport.php`
- Create: `app/Http/Controllers/DashboardController.php`
- Create: `app/Http/Controllers/LaporanController.php`
- Create: `resources/views/dashboard/index.blade.php`
- Create: `resources/views/laporan/index.blade.php`
- Create: `resources/views/pdf/rekap-laporan.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/DashboardAndLaporanTest.php`

**Interfaces:**
- Consumes: Task 2 (`JenisLayanan`, `Pengaturan`, `Pejabat`), Task 3 (`Warga`), Task 4 (`Pelayanan`, `StatusPelayanan`), Task 7 (`PengaduanMasyarakat`).
- Produces:
  - `App\Services\LaporanQueryService::dashboardSummary(int $year): array` (keys: `kpi`, `monthly_series`, `per_layanan`, `recent_pelayanan`, `recent_pengaduan`).
  - `App\Services\LaporanQueryService::rekapData(array $filters): array` (keys: `ringkasan_per_layanan`, `pelayanan`, `pengaduan`, `total_semua`).
  - `App\Services\RekapExcelExport::buildSpreadsheet(array $rekapData, array $filters): \PhpOffice\PhpSpreadsheet\Spreadsheet`.
  - Named routes: `dashboard`, `laporan.index`, `laporan.export.excel`, `laporan.export.pdf`.

- [ ] **Step 1: Write the failing feature tests (including Review Focus #5 empty range & soft-deleted exclusion)**

Create `tests/Feature/DashboardAndLaporanTest.php`:
```php
public function test_dashboard_and_laporan_combine_pelayanan_and_pengaduan_and_exclude_soft_deleted(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    Pelayanan::factory()->create([
        'jenis_layanan' => JenisLayanan::BpjsApbd, 'tanggal_pelayanan' => '2026-12-10',
    ]);
    $deleted = Pelayanan::factory()->create([
        'jenis_layanan' => JenisLayanan::Pendidikan, 'tanggal_pelayanan' => '2026-12-11',
    ]);
    $deleted->delete();
    PengaduanMasyarakat::factory()->create(['tanggal_upload' => '2026-12-12']);

    $this->actingAs($petugas)->get(route('dashboard'))->assertOk()->assertSee('Total Pelayanan');

    $rekap = app(LaporanQueryService::class)->rekapData([
        'tanggal_mulai' => '2026-12-01', 'tanggal_selesai' => '2026-12-31',
    ]);
    $this->assertSame(2, $rekap['total_semua']);
    $this->assertCount(1, $rekap['pelayanan']);
    $this->assertCount(1, $rekap['pengaduan']);
}

public function test_export_excel_and_pdf_succeed_with_data_and_on_empty_range(): void
{
    $petugas = User::factory()->create(['role' => UserRole::Petugas]);
    Pelayanan::factory()->create(['tanggal_pelayanan' => '2026-12-10']);

    $this->actingAs($petugas)->get(route('laporan.export.excel', [
        'tanggal_mulai' => '2026-12-01', 'tanggal_selesai' => '2026-12-31',
    ]))->assertOk()
        ->assertHeader('content-type', 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');

    $this->actingAs($petugas)->get(route('laporan.export.pdf', [
        'tanggal_mulai' => '2025-01-01', 'tanggal_selesai' => '2025-01-31',
    ]))->assertOk()
        ->assertHeader('content-type', 'application/pdf');
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/DashboardAndLaporanTest.php`
Expected: FAIL.

- [ ] **Step 3: Implement `LaporanQueryService`, `RekapExcelExport`, controllers & TailAdmin/PDF views**

- `LaporanQueryService` handles filter `jenis_layanan` accepting `'semua'`, `'pengaduan_masyarakat'`, or any of the 6 `JenisLayanan` enum values; excludes soft-deleted rows automatically via `SoftDeletes`.
- `RekapExcelExport` builds a 3-sheet workbook (`Ringkasan`, `Layanan Rekomendasi`, `Pengaduan WA`) with styled headers and auto-sized columns, streamed via `Xlsx` writer.
- `resources/views/pdf/rekap-laporan.blade.php` renders A4 landscape report with Kop Surat, summary table for all 7 services, detail rows, and signature block.
- `resources/views/dashboard/index.blade.php` renders 4 TailAdmin KPI cards, ApexCharts monthly trend chart, ApexCharts 7-service breakdown chart, and latest transactions table.

- [ ] **Step 4: Run full test suite & production build**

Run: `php artisan test` and `npm run build`
Expected: ALL tests PASS, assets compile with zero errors.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "feat: add TailAdmin dashboard with ApexCharts and Excel/PDF recap reporting"
```
