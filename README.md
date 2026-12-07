<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/img/logo.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/img/logo_mobile.png" />
  <img src="assets/img/logo_mobile.png" alt="AbbyChicken Nashville" height="46" />
</picture>

<br />

<h1>ABBY CHICKEN NASHVILLE<br><small>CUSTOMER RELATIONSHIP</small></h1>

<p>
  <a href="README.md" title="Bahasa Indonesia (Aktif)"><img src="assets/img/badges/lang-id-active.svg" alt="Indonesia (Aktif)" width="124" height="36" /></a>
  &nbsp;
  <a href="README.en.md" title="Switch to English"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/img/badges/lang-en-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/img/badges/lang-en-light.svg" /><img src="assets/img/badges/lang-en-light.svg" alt="English" width="124" height="36" /></picture></a>
  &nbsp;
  <a href="README.zh.md" title="切换到简体中文"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/img/badges/lang-zh-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/img/badges/lang-zh-light.svg" /><img src="assets/img/badges/lang-zh-light.svg" alt="Chinese" width="124" height="36" /></picture></a>
</p>

<p>
  Aplikasi web CRM restoran berbasis PHP Native dan MySQL untuk operasional pegawai<br />
  serta layanan mandiri member AbbyChicken Nashville dalam satu repositori.
</p>

<p>
  <a href="#instalasi-lokal-xampp">Instalasi Lokal</a> &middot;
  <a href="#penyesuaian-database">Penyesuaian Database</a> &middot;
  <a href="#tech-stack">Tech Stack</a> &middot;
  <a href="#fitur-dan-hak-akses">Fitur &amp; Role</a> &middot;
  <a href="#akun-demo">Akun Demo</a> &middot;
  <a href="#troubleshooting">Troubleshooting</a><br />
  <a href="#anggota-kami">Anggota Kami</a>
</p>

</div>

<br />

---

## Ringkasan Proyek

**AbbyChicken Nashville CRM** menyatukan pencatatan pelanggan, antrian pesanan online, validasi ulasan Google Maps, tiket keluhan, dan kontrol stok harian ke dalam satu aplikasi web tanpa dependensi build eksternal.

Aplikasi ini terdiri dari dua antarmuka terpisah:

- **Portal Pegawai** (`index.php`): dipakai oleh Admin, Kasir, PIC Keluhan, dan Pimpinan untuk memantau KPI serta grafik 7 hari, mengelola data member (termasuk ekspor CSV), memproses antrian pesanan dengan nomor urut harian, memvalidasi klaim ulasan menjadi voucher, menindaklanjuti tiket keluhan beserta lampiran foto, mengatur ketersediaan menu dan timer restok otomatis refill nasi, mengirim notifikasi promo ke member tidak aktif (>= 30 hari), dan membaca pedoman SOP internal.
- **Portal Pelanggan** (`pages/user/login.php`): tampilan mobile untuk member agar dapat memesan menu secara online (termasuk level pedas per porsi), mengecek poin dan notifikasi promo, mengirim bukti ulasan, melaporkan keluhan dengan foto langsung dari kamera atau galeri, serta memantau status refill nasi secara berkala tiap 15 detik lengkap dengan alarm suara saat stok siap.

<br />

---

## Tech Stack

Proyek ini berjalan langsung di Apache + PHP + MySQL tanpa Composer, tanpa Node.js, dan tanpa proses kompilasi aset.

| Lapisan | Teknologi | Peran di Proyek |
| :--- | :--- | :--- |
| **Backend** | PHP Native 7.4+ / 8.x (prosedural) | Routing halaman, autentikasi sesi, proteksi CSRF, dan endpoint JSON |
| **Database** | MySQL 5.7+ / MariaDB 10.4+ (`mysqli`) | 11 tabel relasional InnoDB (`utf8mb4`), prepared statements, penyimpanan foto keluhan di `MEDIUMBLOB` |
| **Frontend** | HTML5, CSS3 modular, Vanilla JavaScript | Panel desktop (`assets/css/style.css`), antarmuka mobile member (`assets/css/member_mobile.css`), Fetch API, WebRTC kamera, kompresi Canvas, Web Audio API |
| **Visual & Font** | Chart.js 4.4.1 (CDN), Google Fonts (`Inter`) | Grafik tren pendapatan dan pesanan 7 hari pada dashboard |
| **Server Lokal** | XAMPP (Apache + MySQL) | Lingkungan pengembangan lokal di `htdocs` |
| **Multi-Environment** | Deteksi otomatis di `config/database.php` | Membedakan kredensial XAMPP lokal dan shared hosting (InfinityFree) |

<br />

---

## Instalasi Lokal (XAMPP)

### Prasyarat

- **XAMPP** dengan PHP 7.4 atau lebih baru (Apache + MySQL / MariaDB)
- **Git** (opsional jika mengunduh via ZIP)
- Browser modern (Chrome, Edge, atau Firefox)

<br />

### Langkah 1: Clone repositori ke `htdocs`

Masuk ke folder `htdocs` milik XAMPP, lalu clone repositori. Nama folder tujuan bebas (misalnya `CRM`), karena fungsi `base_url()` di `includes/functions.php` mendeteksi path folder secara otomatis.

**Windows (Command Prompt / PowerShell):**

```powershell
cd C:\xampp\htdocs
git clone https://github.com/nanditosetyawan/AbbyChickenNashville_CRM.git CRM
```

**Linux (XAMPP):**

```bash
cd /opt/lampp/htdocs
git clone https://github.com/nanditosetyawan/AbbyChickenNashville_CRM.git CRM
```

<br />

### Langkah 2: Aktifkan Apache dan MySQL

Buka **XAMPP Control Panel**, lalu klik **Start** pada layanan **Apache** dan **MySQL** hingga keduanya berstatus aktif.

<br />

### Langkah 3: Buat database dan import `abbychicken_crm.sql`

File `abbychicken_crm.sql` tidak menyertakan perintah `CREATE DATABASE`, jadi buat databasenya terlebih dahulu sebelum melakukan import.

**Opsi A: Lewat phpMyAdmin (Browser)**

1. Buka `http://localhost/phpmyadmin`.
2. Klik **New** (Basis data baru), beri nama `abbychicken_crm`, pilih collation `utf8mb4_unicode_ci`, lalu klik **Create**.
3. Pilih database `abbychicken_crm` di panel kiri, lalu buka tab **Import**.
4. Pilih file `C:\xampp\htdocs\CRM\abbychicken_crm.sql` dan klik **Import / Go**.

**Opsi B: Lewat terminal MySQL (Windows XAMPP)**

```powershell
C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS abbychicken_crm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
cmd /c "C:\xampp\mysql\bin\mysql.exe -u root abbychicken_crm < C:\xampp\htdocs\CRM\abbychicken_crm.sql"
```

<br />

### Langkah 4: Jalankan di browser

| Portal | URL Lokal |
| :--- | :--- |
| **Portal Pegawai** (Admin, Kasir, PIC Keluhan, Pimpinan) | `http://localhost/CRM/` |
| **Portal Pelanggan** (Member) | `http://localhost/CRM/pages/user/login.php` |

> [!NOTE]
> Jika folder clone Anda dinamai selain `CRM` (misalnya `AbbyChickenNashville_CRM`), cukup ganti segmen `CRM` pada URL di atas sesuai nama foldernya. Tidak ada konfigurasi base URL yang perlu diubah.

<br />

---

## Penyesuaian Database

Koneksi database diatur pada satu file: **`config/database.php`**.

Secara default, file ini otomatis membaca apakah aplikasi dibuka di mesin lokal (`localhost`, `127.0.0.1`, `::1`, atau CLI) dan langsung memakai setelan standar XAMPP (baris 11-19):

```php
$is_local = in_array($_SERVER['HTTP_HOST'] ?? '', ['localhost', '127.0.0.1', '::1'], true)
            || (php_sapi_name() === 'cli');

if ($is_local) {
    define('DB_HOST', '127.0.0.1');
    define('DB_USER', 'root');
    define('DB_PASS', '');
    define('DB_NAME', 'abbychicken_crm');
}
```

Jika konfigurasi XAMPP atau MySQL di komputer Anda berbeda dari bawaan, sesuaikan bagian berikut di `config/database.php`:

| Kondisi di Mesin Lokal Anda | Bagian yang Perlu Diubah di `config/database.php` |
| :--- | :--- |
| **MySQL memakai password** (mis. MAMP atau custom setup) | Ubah `DB_PASS` dari `''` ke password MySQL Anda |
| **Username MySQL bukan `root`** | Ubah `DB_USER` sesuai user MySQL yang memiliki akses ke database |
| **Nama database berbeda** | Ubah `DB_NAME` agar sama persis dengan nama database yang dibuat di phpMyAdmin |
| **Port MySQL bukan `3306`** (mis. `3307`) | Ubah `DB_HOST` menjadi `'127.0.0.1:3307'` atau tambahkan parameter port pada `mysqli_connect()` |
| **Port Apache bukan `80`** (mis. `localhost:8080`) | Tambahkan `'localhost:8080'` ke array `$is_local` di baris 11 agar aplikasi tidak beralih ke konfigurasi hosting |
| **Deploy ke hosting (InfinityFree / cPanel)** | Ganti kredensial pada blok `else` (baris 21-26) dengan `MySQL Hostname`, `Username`, `Password`, dan `Database Name` dari panel hosting |

<br />

---

## Fitur dan Hak Akses

Setiap halaman di `pages/` diproteksi oleh `cek_akses()` di `includes/auth_check.php`.

| Role | Akses Modul |
| :--- | :--- |
| **Admin** | Semua modul internal: Dashboard KPI, Membership (CRUD & ekspor CSV), Pesan Online, Ulasan & Voucher, Keluhan, Stok & Menu, Kontrol Refill Nasi, Promo & Notifikasi, Control Promosi (reaktivasi member tidak aktif 30 hari), Manajemen Pegawai, Aturan & SOP |
| **Kasir** | Dashboard, Pesan Online (buat pesanan & ubah status antrian), Ulasan & Voucher, Stok & Menu (lihat katalog + kontrol refill nasi), Aturan & SOP |
| **PIC Keluhan** | Dashboard, Keluhan (daftar tiket, detail beserta foto bukti, pembaruan status & resolusi), Aturan & SOP |
| **Pimpinan** | Dashboard KPI & grafik laporan operasional, Aturan & SOP |
| **Member / User** | Portal mobile pelanggan: Dashboard poin & status refill nasi real-time, Pesan Online (pilihan level pedas), Riwayat & Pengiriman Keluhan dengan foto kamera/galeri, Klaim Ulasan Google Maps |

<br />

---

## Akun Demo

Data akun berikut sudah tersedia setelah mengimport `abbychicken_crm.sql`. Pada halaman login, setiap baris akun demo dapat diklik untuk mengisi form secara otomatis.

### Pegawai

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@abbychicken.id` | `admin123` |
| **Kasir** | `kasir@abbychicken.id` | `kasir123` |
| **PIC Keluhan** | `pic@abbychicken.id` | `pic123` |
| **Pimpinan** | `pimpinan@abbychicken.id` | `123` |

### Member

| Nama | Email | Password |
| :--- | :--- | :--- |
| Wilda Ghoniyu Jannah | `wilda.ghoniyu@mail.com` | `123456` |
| Fatihah Nafis Azzahra | `fatihah.nafis@mail.com` | `123456` |
| Rangga Pratama | `rangga.pratama@mail.com` | `123456` |

<br />

---

## Struktur Proyek & Referensi Teknis

<details>
<summary>Lihat struktur direktori, daftar 11 tabel database, dan endpoint API</summary>

<br />

### Struktur Direktori

```text
CRM/
├── abbychicken_crm.sql          # Skema lengkap (11 tabel) + data awal
├── index.php                    # Halaman login pegawai
├── logout.php                   # Penghapus sesi aktif
├── config/
│   └── database.php             # Koneksi mysqli (otomatis lokal / hosting)
├── includes/
│   ├── auth_check.php           # Session guard & peta menu per role
│   ├── functions.php            # Helper escaping, CSRF, format, base_url(), refill
│   ├── header.php               # Layout header desktop & shell mobile member
│   ├── footer.php               # Footer, notifikasi member, Chart.js & watcher
│   └── refill_card.php          # Komponen kontrol stok & timer refill nasi
├── api/
│   ├── get_refill_status.php    # GET status refill nasi + auto-restock
│   ├── update_refill.php        # POST ubah status & timer refill (Admin/Kasir)
│   ├── update_status.php        # POST ubah ketersediaan menu (Admin)
│   └── notifikasi_member.php    # POST tandai notifikasi promo terbaca (Member)
├── assets/
│   ├── css/                     # style.css (pegawai) & member_mobile.css (member)
│   ├── js/                      # main.js, dashboard.js, menu.js, orders.js, refill_*.js
│   ├── img/                     # logo, badges/ (tombol bahasa), team/ (poster tim)
│   └── sound_refill_ready.wav   # Aset audio alarm refill nasi siap
└── pages/
    ├── dashboard/               # Dashboard KPI & grafik 7 hari
    ├── membership/              # CRUD member, detail transaksi, ekspor CSV
    ├── orders/                  # Antrian pesanan, buat pesanan, detail nota
    ├── menu/                    # Katalog stok menu & kontrol refill
    ├── voucher/                 # CRUD voucher & validasi klaim ulasan
    ├── complaints/              # Tiket keluhan, detail, viewer foto MEDIUMBLOB
    ├── promo/                   # Pengumuman promo & control promosi dormant 30 hari
    ├── pegawai/                 # Manajemen akun pegawai (Admin)
    ├── aturan/                  # Halaman SOP & tata tertib internal
    └── user/                    # Portal mobile pelanggan (login, dashboard, pesan, keluhan, ulasan)
```

### Tabel Database (`abbychicken_crm.sql`)

`member`, `pegawai`, `menu`, `pemesanan`, `detail_pesanan`, `voucher`, `klaim_review`, `tiket`, `pengumuman`, `notifikasi_promo`, `pengaturan`.

### Endpoint AJAX (`api/`)

| Endpoint | Metode | Akses | Fungsi |
| :--- | :--- | :--- | :--- |
| `api/get_refill_status.php` | `GET` | Publik / Member | Mengambil status refill nasi & memicu auto-restock jika timer selesai |
| `api/update_refill.php` | `POST` | Admin, Kasir | Mengubah status `ready` / `habis` dan menyetel timer restok otomatis |
| `api/update_status.php` | `POST` | Admin | Mengubah status ketersediaan menu tanpa memuat ulang halaman |
| `api/notifikasi_member.php` | `POST` | Member / User | Menandai satu atau seluruh notifikasi promo sebagai sudah dibaca |

</details>

<br />

---

## Troubleshooting

| Pesan Error / Gejala | Penyebab Umum | Solusi |
| :--- | :--- | :--- |
| **Gagal Terhubung ke Database MySQL: `Unknown database 'abbychicken_crm'`** | Database belum dibuat sebelum import SQL | Buat database `abbychicken_crm` di phpMyAdmin, lalu import ulang `abbychicken_crm.sql` |
| **Gagal Terhubung ke Database MySQL: `Access denied for user 'root'`** | MySQL lokal memakai password atau user berbeda | Sesuaikan `DB_USER` dan `DB_PASS` pada blok `$is_local` di `config/database.php` |
| **Gagal terhubung ke `*.infinityfree.com` saat dibuka di lokal** | Apache lokal berjalan di port selain 80 (mis. `localhost:8080`) sehingga `$is_local` bernilai `false` | Tambahkan host beserta port (mis. `'localhost:8080'`) ke array `$is_local` di baris 11 `config/database.php` |
| **MySQL error `Connection refused` pada `127.0.0.1`** | Layanan MySQL di XAMPP belum dijalankan atau berjalan di port selain `3306` | Nyalakan MySQL di XAMPP Control Panel; jika port diubah (mis. `3307`), perbarui `DB_HOST` di `config/database.php` |
| **Kamera tidak muncul saat lapor keluhan di HP / perangkat lain** | Browser memblokir akses `getUserMedia` pada alamat HTTP selain `localhost` | Gunakan `http://localhost/...` saat uji lokal, pakai HTTPS saat online, atau pilih opsi **Galeri** |

<br />

---

<a id="anggota-kami"></a>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/team/team-id-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/img/team/team-id-light.svg" />
    <img src="assets/img/team/team-id-light.svg" alt="Anggota Kami - Miftahul Jannah (124240076), Sultannang Nandito Setiyawan (124240083), Wilda Ghoniyu Jiddan (124240085), Fatihah Nafis Az Zahra (124240106), Ardi Gunawan Pratama (124240115)" width="800" />
  </picture>
</div>

<br />

---

<div align="center">
  <sub>Manajemen Hubungan Pelanggan (CRM) &middot; Sistem Informasi &middot; UPN Veteran Yogyakarta</sub>
</div>
