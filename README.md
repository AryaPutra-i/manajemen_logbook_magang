# Web Logbook Magang

Dokumen teknis dan panduan instalasi lokal untuk proyek **Web Logbook Magang**. Dokumentasi ini dirancang agar developer baru maupun tim pemeliharaan (*maintenance*) dapat menyiapkan, menjalankan, dan menguji aplikasi di lingkungan lokal secara mandiri dalam waktu kurang dari 15 menit.

## 📋 Informasi Umum Proyek

| Atribut | Detail Informasi |
| :--- | :--- |
| **Nama Project** | Web Logbook Magang |
| **Versi Aplikasi / Dokumen** | `v1.1.0` |
| **Tanggal Diperbarui** | 25 November 2026 |
| **Lokasi Repository** | [https://github.com/AryaPutra-i/manajemen_logbook_magang.git](https://github.com/AryaPutra-i/manajemen_logbook_magang.git) |

---

## 📖 Gambaran Umum & Ruang Lingkup Bisnis

**Web Logbook Magang** merupakan platform pencatatan logbook magang yang digunakan oleh mahasiswa magang dan dokter magang di lingkungan **Puskesmas** maupun **Dinas Kesehatan Kota Surabaya**.

Tujuan utama aplikasi ini adalah:
1. Memantau aktivitas harian yang dilakukan oleh mahasiswa magang dan dokter selama masa magang.
2. Menjadi pusat basis data rekapitulasi total pemagang yang telah melaksanakan magang di Dinas Kesehatan Kota Surabaya dan Puskesmas.

### ✨ Daftar Fitur Utama

* **Autentikasi & Otorisasi:** Sistem login dengan pemisahan hak akses (*Role-Based Access Control*) untuk **Super Admin**, **Admin Unit Kerja**, **Pembimbing Lapangan**, **Dokter Magang**, dan **Mahasiswa Magang**.
* **Manajemen Akun (CRUD):** Super Admin dan Admin Unit Kerja dapat mengelola akun Pembimbing Lapangan, Dokter Magang, dan Mahasiswa Magang (termasuk fitur unggah massal menggunakan template Excel).
* **Manajemen Logbook (CRUD):** Fitur pengajuan, penyuntingan, dan pencatatan log aktivitas magang yang diakses oleh Dokter Magang dan Mahasiswa Magang.
* **Manajemen Departemen:** Super Admin dan Admin Unit Kerja dapat menambahkan serta mengelola departemen pada unit kerja tertentu.
* **Ganti Password:** Fitur bagi pengguna untuk memperbarui kata sandi akun secara mandiri.

---

## 🏗️ Arsitektur Sistem & Tech Stack

### Spesifikasi Teknologi

| Layer / Kategori | Teknologi | Versi | Peran dalam Sistem |
| :--- | :--- | :--- | :--- |
| **Frontend** | Blade | `v14.2.x` | Antarmuka pengguna, *Server-Side Rendering* (SSR), dan manajemen *state* |
| **Backend** | Laravel | `v13.x` | REST API, autentikasi, otorisasi, dan logika bisnis |
| **Database Utama** | PostgreSQL | `v18.x` | Penyimpanan data relasional transaksional |
| **Package Manager** | Composer | `v2.x` | Manajemen pustaka PHP dan skrip *build* |

### Pola Arsitektur & Penyimpanan
* **Pola Arsitektur:** Model-View-Controller (MVC).
* **Object Storage:** Local `public` disk (`storage/app/public/uploads`) untuk penyimpanan unggahan gambar dan dokumen.

### Struktur Direktori Repository

```text
manajemen_logbook_magang/
├── app/
│   ├── Exceptions/
│   │   └── InvalidDepartemenStateException.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/
│   │   │   │   └── UserStatisticController.php
│   │   │   ├── Controller.php
│   │   │   ├── GantiPasswordController.php
│   │   │   ├── LogDokterController.php
│   │   │   ├── LoginController.php
│   │   │   ├── LogMahasiswaController.php
│   │   │   ├── ManajemenAkunController.php
│   │   │   ├── ManajemenDepartemen.php
│   │   │   ├── ManajemenLogbookController.php
│   │   │   ├── VerifikasiUbahDataController.php
│   │   │   └── VerifikasiUbahDataMahasiswaController.php
│   │   ├── Middleware/
│   │   │   ├── AuthenticateOnceWithBasicAuth.php
│   │   │   └── CheckRole.php
│   │   └── Requests/
│   │       ├── GantiPasswordRequest.php
│   │       ├── LogDokterMagangRequest.php
│   │       ├── LoginRequest.php
│   │       ├── LogMahasiswaMagangRequest.php
│   │       ├── ManajemenDepartemen.php
│   │       ├── TambahAkunRequest.php
│   │       ├── UbahDataRequest.php
│   │       └── UpdateUserRequest.php
│   ├── Imports/
│   │   └── UsersImport.php
│   ├── Models/
│   │   ├── Departemen.php
│   │   ├── KategoriPelayananKesehatan.php
│   │   ├── LogDokterMagang.php
│   │   ├── LogMahasiswaMagang.php
│   │   ├── RiwayatProfilDokterMagang.php
│   │   ├── RiwayatProfilMahasiswaMagang.php
│   │   ├── UnitKerja.php
│   │   └── User.php
│   ├── Providers/
│   │   └── AppServiceProvider.php
│   ├── Rules/
│   │   └── UniqueEncryptedUserIdentifier.php
│   ├── Services/
│   │   ├── ManajemenDepartemen.php
│   │   ├── StatusLogMagang.php
│   │   └── UserRole.php
│   └── View/
│       └── Components/
│           ├── BaseLayout.php
│           ├── Breadcrumb.php
│           ├── DesktopSideNavbar.php
│           ├── MobileNavbar.php
│           └── UploadAccountsDialog.php
├── bootstrap/
├── config/
├── database/
│   ├── Data Seeder Puskesmas.csv
│   ├── factories/
│   │   ├── DepartemenFactory.php
│   │   ├── KategoriPelayananKesehatanFactory.php
│   │   ├── LogMagangFactory.php
│   │   └── UserFactory.php
│   ├── migrations/
│   │   ├── 0001_01_01_000000_create_puskesmas_table.php
│   │   ├── 0001_01_01_000001_create_users_table.php
│   │   ├── 0001_01_01_000002_create_cache_table.php
│   │   ├── 0001_01_01_000003_create_jobs_table.php
│   │   ├── 0001_01_01_000004_create_kategori_pelayanan_kesehatans_table.php
│   │   ├── 0001_01_01_000005_create_log_magangs_table.php
│   │   ├── 2026_09_11_083135_create_riwayat_profil_dokter_magangs_table.php
│   │   ├── 2026_11_20_013225_update_puskesmas_table.php
│   │   ├── 2026_11_20_014009_create_departemens_table.php
│   │   ├── 2026_11_20_014406_update_users_table.php
│   │   ├── 2026_11_20_014600_update_log_dokter_magangs_table.php
│   │   ├── 2026_11_20_014800_create_riwayat_profil_mahasiswa_magangs_table.php
│   │   └── 2026_11_20_015000_create_log_mahasiswa_magangs_table.php
│   └── seeders/
│       ├── DatabaseSeeder.php
│       ├── DepartemenPuskesmasSeeder.php
│       ├── DepartemenSeeder.php
│       ├── KategoriPelayananKesehatanSeeder.php
│       ├── LogMagangSeeder.php
│       ├── UnitKerjaSeeder.php
│       └── UserSeeder.php
├── public/
│   ├── images/
│   ├── .htaccess
│   ├── favicon.ico
│   ├── index.php
│   ├── robots.txt
│   └── Template Daftar Akun Web Logbook Magang.xlsx
├── resources/
│   ├── css/
│   │   └── app.css
│   ├── js/
│   │   └── app.js
│   └── views/
│       ├── components/
│       │   ├── base-layout.blade.php
│       │   ├── breadcrumb.blade.php
│       │   ├── desktop-side-navbar.blade.php
│       │   ├── home-layout.blade.php
│       │   ├── mobile-navbar.blade.php
│       │   └── upload-accounts-dialog.blade.php
│       ├── edit-akun.blade.php
│       ├── edit-log-mahasiswa.blade.php
│       ├── edit-log.blade.php
│       ├── form-tambah-departemen.blade.php
│       ├── ganti-password.blade.php
│       ├── generate-rekapan-mahasiswa.blade.php
│       ├── generate-rekapan.blade.php
│       ├── home.blade.php
│       ├── kategori-pelayanan-kesehatan.blade.php
│       ├── login.blade.php
│       ├── lupa-password.blade.php
│       ├── manajemen-akun-menu.blade.php
│       ├── manajemen-akun.blade.php
│       ├── manajemen-departemen.blade.php
│       ├── manajemen-logbook.blade.php
│       ├── manajemen-ubah-data-mahasiswa.blade.php
│       ├── manajemen-ubah-data.blade.php
│       ├── tambah-akun.blade.php
│       ├── tambah-log-mahasiswa.blade.php
│       ├── tambah-log.blade.php
│       ├── ubah-data.blade.php
│       ├── verifikasi-ubah-data-mahasiswa.blade.php
│       └── verifikasi-ubah-data.blade.php
├── routes/
│   ├── api.php
│   ├── console.php
│   └── web.php
├── storage/
│   ├── app/
│   │   ├── private/
│   │   └── public/
│   │       └── uploads/
│   ├── framework/
│   └── logs/
├── tests/
│   ├── Feature/
│   └── Unit/
├── artisan
├── boost.json
├── CLAUDE.md
├── composer.json
├── composer.lock
├── package.json
├── package-lock.json
├── phpunit.xml
├── README.md
└── vite.config.js
```

---

## ⚙️ Prasyarat Sistem (Prerequisites)

Pastikan perangkat lunak berikut telah terpasang di mesin lokal sebelum memulai instalasi (pastikan juga PostgreSQL beserta pgAdmin sudah terpasang):

| Perangkat Lunak | Versi Direkomendasikan | Perintah Cek Versi | Status |
| :--- | :--- | :--- | :--- |
| **Git** | `>= v2.40` | `git --version` | Wajib |
| **Runtime PHP** | `PHP v8.5.12` | `php -v` | Wajib |
| **Database Engine** | `PostgreSQL v18.6` | `psql --version` | Wajib (atau via Docker) |
| **Docker Desktop** | `>= v29` | `docker --version` | Opsional / Direkomendasikan |

---

## 🚀 Panduan Instalasi Lokal (Local Setup Guide)

### Langkah 1: Clone Repository
Unduh kode sumber ke komputer lokal dan masuk ke direktori proyek:

```bash
git clone https://github.com/AryaPutra-i/manajemen_logbook_magang.git
cd manajemen_logbook_magang
```

### Langkah 2: Instalasi Dependensi
Pasang seluruh pustaka PHP dan aset frontend yang dibutuhkan proyek:

```bash
composer install
npm install
```

### Langkah 3: Konfigurasi Environment Variables (`.env`)
Salin berkas template environment terlebih dahulu:

```bash
cp .env.example .env
```

Buka berkas `.env` lalu sesuaikan variabel krusial di bawah ini dengan konfigurasi database lokal Anda:

> **Peringatan Keamanan:** Jangan pernah memasukkan berkas `.env` ke dalam commit Git dan jangan pernah mencantumkan kunci rahasia *production* di dalam dokumentasi.

| Nama Variabel | Contoh Nilai Lokal | Wajib? | Keterangan |
| :--- | :--- | :--- | :--- |
| `DB_CONNECTION` | `pgsql` | Ya | Jenis atau driver database yang digunakan pada proyek |
| `DB_HOST` | `127.0.0.1` | Ya | Host database (gunakan nama *service* bila via Docker) |
| `DB_PORT` | `5432` | Ya | Port standar PostgreSQL (`5432`) |
| `DB_DATABASE` | `db_project_lokal` | Ya | Nama database yang dibuat di mesin lokal |
| `DB_USERNAME` | `postgres` | Ya | Username database lokal |
| `DB_PASSWORD` | `password_lokal` | Ya | Password database lokal |

### Langkah 4: Setup Database (Migrasi & Seeding)
1. Pastikan *service* database lokal (**PostgreSQL**) sedang berjalan.
2. Buat database kosong baru dengan nama `db_project_lokal` melalui terminal atau aplikasi GUI **pgAdmin**.
3. Jalankan perintah pembuatan *application key*, migrasi tabel, pengisian data awal (*seeding*), dan *storage link*:

```bash
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
```

### Langkah 5: Menjalankan Aplikasi Secara Lokal
Jalankan server pengembangan Laravel dan Vite secara bersamaan di dua terminal terpisah:

```bash
# Terminal 1 - Backend Server
php artisan serve

# Terminal 2 - Asset Bundler
npm run dev
```

Setelah server aktif tanpa error, verifikasi aplikasi dengan membuka browser ke alamat `http://127.0.0.1:8000` (atau `http://localhost:3000` sesuai konfigurasi port proyek).

---

## 🔐 Akun Uji Coba Default (Dummy Credentials)

Gunakan kredensial hasil *seeding* berikut untuk menguji setiap hak akses secara lokal:

| Role / Hak Akses | Email / Username | Password Lokal | Catatan |
| :--- | :--- | :--- | :--- |
| **Super Admin** | `dinkes_administrator` | `password123` | Akses penuh seluruh modul |
| **Admin Unit Kerja** | `admin_unit` | `password123` | Akses penuh pada bagian unit kerja tertentu |
| **Pembimbing Lapangan** | `pembimbing.lapangan` | `password123` | Akses portal mentor magang |
| **Dokter Magang** | `dokter.magang` | `password123` | Akses portal sebagai dokter magang |
| **Mahasiswa Magang** | `mahasiswa.magang` | `password123` | Akses portal sebagai mahasiswa magang |

---

## 📝 Riwayat Revisi & Tim Penyusun

| Versi | Tanggal | Penulis | Ringkasan Perubahan |
| :--- | :--- | :--- | :--- |
| `1.0.0` | 25/11/2026 | Arya Putra Irwansyah, Rio Octavian Mangembulude, Mochamad Dzaki Raka Maulana | Pembuatan awal laporan dokumentasi & panduan instalasi lokal. |