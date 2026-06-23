# SUMO BSB — Sistem Surat Masuk & Keluar Bank Sumsel Babel

Sistem pencatatan & pendistribusian surat masuk/keluar untuk Divisi Sekretaris Perusahaan (SKP) Bank Sumsel Babel Kantor Pusat. Dibangun dengan Laravel 12, Livewire 3, Tailwind CSS 4, MySQL/SQLite. Sesuai blueprint teknis di repo root.

## ✨ Fitur Utama

- Pencatatan surat masuk dengan auto-generate nomor agenda + upload scan multi-file
- **Alur Disposisi "1 Pintu" oleh Sekretaris**: Pemdiv → Pembag → Pengelola → Pegawai penerima
- Pipeline status surat masuk lengkap dengan validasi transisi di server
- Foto bukti penyerahan wajib (auto-resize via intervention/image)
- Surat keluar end-to-end (DRAFT → DIAJUKAN → DINOMORI → DIVERIFIKASI → DIKIRIM → DITERIMA_TUJUAN → ARSIP)
- Penomoran surat resmi atomic dengan row-lock (anti-race-condition)
- Role-based access control (6 role default) via `spatie/laravel-permission`
- Visibility filter per role (surat rahasia tidak bocor lintas role)
- Audit log lengkap per aksi user + akses surat rahasia
- Notifikasi in-app (database channel) per event pipeline
- Dashboard per role + tren 14 hari (Chart.js)
- Laporan PDF (DomPDF) & Excel (Maatwebsite/Excel)
- Audit log export CSV
- Auto-arsip surat keluar (artisan command + scheduler)
- Soft delete + force delete (super admin only)

## 🛠️ Tech Stack

- PHP 8.2+ dengan ekstensi: pdo_sqlite, gd, mbstring, xml, dom, zip, fileinfo, curl, iconv
- Laravel 12
- Livewire 3 + Alpine.js
- Tailwind CSS 4 (via Vite)
- spatie/laravel-permission 6
- barryvdh/laravel-dompdf 3
- maatwebsite/excel 3
- intervention/image 3

## 📋 Prasyarat Sistem

### 1. PHP 8.2 atau lebih baru

Cek versi:
```bash
php -v
```

### 2. Ekstensi PHP yang WAJIB di-enable di `php.ini`

Untuk Windows (XAMPP/Laragon/WAMP), buka `php.ini` dan uncomment (hapus `;`) baris berikut:

```ini
extension=pdo_sqlite
extension=gd
extension=mbstring
extension=xml
extension=dom
extension=zip
extension=fileinfo
extension=curl
extension=iconv
extension=intl
extension=bcmath
```

Cek ekstensi yang aktif:
```bash
php -m
```

### 3. Composer 2.x

Download dari https://getcomposer.org/

### 4. Node.js 18+ dan NPM (untuk build frontend)

Download dari https://nodejs.org/

## 🚀 Setup Cepat (Windows / Linux / macOS)

### Opsi A: One-command setup (rekomendasi)

```bash
composer setup
```

Perintah ini akan otomatis:
1. Install dependency PHP (`composer install`)
2. Copy `.env.example` ke `.env` (jika belum ada)
3. Generate APP_KEY
4. Create file `database/database.sqlite` (jika belum ada)
5. Migrate database + seed demo data
6. Create symlink `public/storage`
7. Install dependency JS (`npm install`)
8. Build frontend assets (`npm run build`)

### Opsi B: Manual setup

Jika `composer setup` gagal, jalankan langkah-langkah berikut satu per satu:

```bash
# 1. Install dependency PHP
composer install

# 2. Copy .env (jika belum ada)
copy .env.example .env        # Windows
cp .env.example .env          # Linux/macOS

# 3. Generate APP_KEY
php artisan key:generate

# 4. Database file akan auto-created oleh AppServiceProvider saat pertama boot.
#    Tapi bisa juga dibuat manual:
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"

# 5. Migrate + seed demo data
php artisan migrate:fresh --seed

# 6. Create storage symlink
php artisan storage:link

# 7. Install & build frontend (skip jika public/build/ sudah ada)
npm install
npm run build

# 8. Jalankan server
php artisan serve
```

Buka http://localhost:8000

### Catatan untuk Windows

- **Storage symlink**: Jalankan Command Prompt sebagai Administrator, ATAU aktifkan Developer Mode di Windows Settings → Update & Security → For developers.
- **Path**: Gunakan backslash (`\`) di Command Prompt, forward slash (`/`) di PowerShell.
- **PHP**: Jika PHP tidak terdeteksi, tambahkan path PHP ke environment variable `PATH`.

## 🔑 Akun Demo (Setelah Seed)

| Username | Password | Role |
|----------|----------|------|
| admin | admin123 | Super Admin |
| pelayan_masuk | password | Pelayan Surat Masuk |
| pelayan_keluar | password | Pelayan Surat Keluar |
| sek_skp | password | Sekretaris SKP |
| sek_dti | password | Sekretaris DTI |
| sek_dir | password | Sekretaris DIR |
| sek_dsdm | password | Sekretaris DSDM |
| sek_dops | password | Sekretaris DOPS |
| andi | password | Pegawai (DIR) |
| citra | password | Pegawai (DTI) |

## 🧪 Testing

```bash
composer test
# atau
php vendor/bin/phpunit tests/
```

## 📂 Struktur Folder Utama

```
app/
  Domain/
    SuratMasuk/{Services,Events}
    SuratKeluar/{Services,Events}
    Notifikasi/{Listeners,Notifications}
  Http/
    Controllers/{Auth,SuratMasuk,SuratKeluar,Master,Laporan,...}
    Requests/{SuratMasuk,SuratKeluar}
    Middleware/
  Models/
  Policies/
  Services/{PenomoranService,AuditService,SuratStatusGuard}
  Console/Commands/
  Exports/
  Support/
config/sumo.php          # konfigurasi aplikasi (upload, penomoran, retensi)
database/{migrations,seeders}
resources/views/{layouts,components,auth,dashboard,surat-masuk,surat-keluar,master,laporan,...}
routes/{web.php,console.php}
storage/app/private/surat-masuk/*  # scan, bukti (PRIVATE - tidak bisa diakses publik)
storage/app/public/surat/*         # file publik (surat final, tanda terima)
```

## 🔄 Status Pipeline

### Surat Masuk

```
TERCATAT → DIANTAR_KE_SEKRETARIS → DITERIMA_SEKRETARIS → DIVERIFIKASI
  ↓                                                          ↓
  (mulai pemdiv)                                             (mulai pemdiv)
  ↓                                                          ↓
DISPOSISI_PEMDIV ──(selesai)──▶ DITERIMA_SEKRETARIS (kembali ke sekretaris)
  ↓ (mulai pembag)
DISPOSISI_PEMBAG ──(selesai)──▶ DITERIMA_SEKRETARIS
  ↓ (mulai pengelola)
DISPOSISI_PENGGELOLA ──(selesai)──▶ DIANTAR_KE_PEGAWAI
  ↓
  (upload dokumen disposisi — history entry DISPOSISI_DIUPLOAD)
  ↓
DISERAHKAN → DIKONFIRMASI → DIPROSES → SELESAI
                ↓ (sekretaris finalisasi)
                └──────────────────────▶ SELESAI (skip DIKONFIRMASI & DIPROSES)
                ↓ (sekretaris re-route)
                └──────────▶ DITERIMA_SEKRETARIS (intra-divisi, ke pegawai lain)
                └──────────▶ DIANTAR_KE_SEKRETARIS (cross-divisi, ke unit lain)
```

**Revisi 23 Juni 2026 — fitur baru:**
- **Upload Dokumen Disposisi**: setelah chain Pemdiv → Pembag → Pengelola selesai,
  sekretaris wajib upload dokumen/foto disposisi sebagai bukti final disposisi.
  Tersimpan di tab Dokumen (`surat_masuk_files.jenis_file='disposisi'`) dan
  tab Bukti (`surat_masuk_distribusi.status_kode='DISPOSISI_DIUPLOAD'`).
- **Selesai oleh Sekretaris**: dari status DISERAHKAN, sekretaris bisa langsung
  finalisasi surat ke SELESAI (skip DIKONFIRMASI & DIPROSES) — use case: pegawai
  tidak punya akun / paraf fisik di buku ekspedisi sudah cukup.
- **Re-Route dari DISERAHKAN**: dari status DISERAHKAN, sekretaris bisa menarik
  balik surat untuk di-rute-kan ke pegawai lain (intra-divisi) atau divisi lain
  (cross-divisi) — use case: surat sudah diserahkan tapi ternyata salah pegawai
  atau salah divisi.
- **Sekretaris Surat Keluar scope divisi**: bug fix — sekretaris hanya boleh
  melihat/detail/export Surat Keluar milik divisinya sendiri (`divisi_pengaju_id`
  match `user.pegawai.divisi_id`). Super Admin & Pelayan SK tetap lintas divisi.

Validasi transisi di-enforce di `App\Services\SuratStatusGuard`. Semua aksi pipeline lewat service domain (`SuratMasukService`, `SuratKeluarService`).

### Surat Keluar

```
DRAFT → DIAJUKAN → DITERIMA_PELAYAN → DIVERIFIKASI → DIKEMAS → DIKIRIM → DITERIMA_TUJUAN → ARSIP
   \-> DIBATALKAN                    \-> DITOLAK_VERIFIKASI -> DRAFT
```

## 🚨 Troubleshooting

### Error: "Database file does not exist"

**Sudah diperbaiki di versi ini.** File `database/database.sqlite` akan di-auto-create oleh `AppServiceProvider` saat pertama boot. Jika masih error:

```bash
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"
php artisan migrate:fresh --seed
```

### Error: "no such table: users" / halaman "Setup Diperlukan"

Aplikasi belum di-migrate. Jalankan:
```bash
php artisan migrate:fresh --seed
```

### Error: "could not find driver" (pdo_sqlite)

Ekstensi PHP `pdo_sqlite` belum di-enable. Buka `php.ini`, uncomment `extension=pdo_sqlite`, restart web server.

### Error: storage:link gagal di Windows

Jalankan Command Prompt sebagai Administrator, atau aktifkan Developer Mode di Windows Settings.

### Error: "Vite manifest not found"

Frontend assets belum di-build. Jalankan:
```bash
npm install
npm run build
```

### Login gagal padahal kredensial benar

Coba reset database demo:
```bash
php artisan migrate:fresh --seed
```

## 📊 Operasional

```bash
# Auto-arsip surat keluar yang sudah diterima > 7 hari
php artisan sumo:auto-arsip
php artisan sumo:auto-arsip --dry-run

# Scheduler (di production setup cron)
* * * * * cd /path/sumo-bsb && php artisan schedule:run >> /dev/null 2>&1
```

## 📝 Catatan Produksi

Untuk production, ubah konfigurasi berikut di `.env`:

```env
APP_ENV=production
APP_DEBUG=false
SESSION_DRIVER=database    # lebih aman untuk production
CACHE_STORE=database       # lebih cepat untuk multi-instance
QUEUE_CONNECTION=database  # untuk async job processing
LOG_STACK=daily
LOG_LEVEL=warning
```

## License

Internal use — Bank Sumsel Babel & tim KP MI Polsri.
