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
  <a href="README.md" title="Ganti ke Bahasa Indonesia"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/img/badges/lang-id-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/img/badges/lang-id-light.svg" /><img src="assets/img/badges/lang-id-light.svg" alt="Indonesia" width="124" height="36" /></picture></a>
  &nbsp;
  <a href="README.en.md" title="English (Active)"><img src="assets/img/badges/lang-en-active.svg" alt="English (Active)" width="124" height="36" /></a>
  &nbsp;
  <a href="README.zh.md" title="切换到简体中文"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/img/badges/lang-zh-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/img/badges/lang-zh-light.svg" /><img src="assets/img/badges/lang-zh-light.svg" alt="Chinese" width="124" height="36" /></picture></a>
</p>

<p>
  A native PHP and MySQL restaurant CRM web application combining staff operations<br />
  and a mobile member portal for AbbyChicken Nashville in one repository.
</p>

<p>
  <a href="#local-setup-xampp">Local Setup</a> &middot;
  <a href="#database-configuration">Database Config</a> &middot;
  <a href="#tech-stack">Tech Stack</a> &middot;
  <a href="#features-and-roles">Features &amp; Roles</a> &middot;
  <a href="#demo-accounts">Demo Accounts</a> &middot;
  <a href="#troubleshooting">Troubleshooting</a><br />
  <a href="#our-team">Our Team</a>
</p>

</div>

<br />

---

## About the Project

**AbbyChicken Nashville CRM** brings customer membership tracking, online order queues, Google Maps review verification, complaint ticketing, and daily stock control into a single web application with zero build tooling required.

The repository ships two dedicated interfaces:

- **Staff Portal** (`index.php`): used by Admin, Cashier (Kasir), Complaint PIC (PIC Keluhan), and Management (Pimpinan) to track KPIs and 7-day charts, manage member records (with CSV export), process daily numbered order queues, validate review claims to issue discount vouchers, resolve complaint tickets with attached photo evidence, toggle menu availability and rice refill auto-restock timers, send promo notifications to inactive members (>= 30 days), and consult internal SOP guidelines.
- **Customer Portal** (`pages/user/login.php`): a mobile interface where members order online (including spice level selection per item), view points and promo alerts, submit Google Maps review claims, report complaints using live camera capture or gallery upload, and check rice refill status with 15-second background polling and an audio alert when rice is ready.

<br />

---

## Tech Stack

This project runs directly on Apache + PHP + MySQL with no Composer dependencies, no Node.js runtime, and no asset build pipeline.

| Layer | Technology | Role in This Project |
| :--- | :--- | :--- |
| **Backend** | Native PHP 7.4+ / 8.x (procedural) | Page routing, session auth, CSRF protection, and JSON AJAX endpoints |
| **Database** | MySQL 5.7+ / MariaDB 10.4+ (`mysqli`) | 11 InnoDB relational tables (`utf8mb4`), prepared statements, complaint photo storage in `MEDIUMBLOB` |
| **Frontend** | HTML5, modular CSS3, Vanilla JavaScript | Desktop staff UI (`assets/css/style.css`), mobile member UI (`assets/css/member_mobile.css`), Fetch API, WebRTC camera, Canvas compression, Web Audio API |
| **Charts & Font** | Chart.js 4.4.1 (CDN), Google Fonts (`Inter`) | 7-day revenue and order trend charts on the staff dashboard |
| **Local Server** | XAMPP (Apache + MySQL) | Local development environment under `htdocs` |
| **Multi-Environment** | Auto-detection in `config/database.php` | Switches automatically between local XAMPP credentials and shared hosting (InfinityFree) |

<br />

---

## Local Setup (XAMPP)

### Prerequisites

- **XAMPP** with PHP 7.4 or newer (Apache + MySQL / MariaDB)
- **Git** (optional if downloading as a ZIP archive)
- A modern web browser (Chrome, Edge, or Firefox)

<br />

### Step 1: Clone the repository into `htdocs`

Open your XAMPP `htdocs` directory and clone the repository. You can name the target folder anything you like (for example `CRM`), because `base_url()` in `includes/functions.php` detects the folder path automatically.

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

### Step 2: Start Apache and MySQL

Open **XAMPP Control Panel** and click **Start** on both **Apache** and **MySQL**.

<br />

### Step 3: Create the database and import `abbychicken_crm.sql`

The file `abbychicken_crm.sql` does not include a `CREATE DATABASE` statement, so create the database before importing.

**Option A: Using phpMyAdmin (Browser)**

1. Open `http://localhost/phpmyadmin`.
2. Click **New**, enter `abbychicken_crm` as the database name, choose `utf8mb4_unicode_ci` collation, and click **Create**.
3. Select `abbychicken_crm` in the left sidebar and open the **Import** tab.
4. Choose `C:\xampp\htdocs\CRM\abbychicken_crm.sql` and click **Import / Go**.

**Option B: Using MySQL CLI (Windows XAMPP)**

```powershell
C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS abbychicken_crm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
cmd /c "C:\xampp\mysql\bin\mysql.exe -u root abbychicken_crm < C:\xampp\htdocs\CRM\abbychicken_crm.sql"
```

<br />

### Step 4: Open in your browser

| Portal | Local URL |
| :--- | :--- |
| **Staff Portal** (Admin, Cashier, Complaint PIC, Management) | `http://localhost/CRM/` |
| **Customer Portal** (Member) | `http://localhost/CRM/pages/user/login.php` |

> [!NOTE]
> If you cloned into a different folder name (such as `AbbyChickenNashville_CRM`), replace `CRM` in the URLs above with your folder name. No base URL setting needs to be edited.

<br />

---

## Database Configuration

All database connection settings live in one file: **`config/database.php`**.

By default, the file detects local hosts (`localhost`, `127.0.0.1`, `::1`, or CLI) and uses standard XAMPP defaults (lines 11-19):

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

If your local XAMPP or MySQL setup differs from the defaults, update the matching field in `config/database.php`:

| Your Local Environment | What to Adjust in `config/database.php` |
| :--- | :--- |
| **MySQL has a password** (e.g., MAMP `root` or custom setup) | Change `DB_PASS` from `''` to your MySQL password |
| **MySQL username is not `root`** | Update `DB_USER` to the MySQL user with privileges on the database |
| **Different database name** | Set `DB_NAME` to match the exact database name you created in phpMyAdmin |
| **MySQL port is not `3306`** (e.g., `3307`) | Set `DB_HOST` to `'127.0.0.1:3307'` or pass the port argument to `mysqli_connect()` |
| **Apache port is not `80`** (e.g., `localhost:8080`) | Add `'localhost:8080'` to the `$is_local` array on line 11 so it does not fall back to hosting credentials |
| **Deploying to shared hosting (InfinityFree / cPanel)** | Update the `else` block (lines 21-26) with your hosting panel's `MySQL Hostname`, `Username`, `Password`, and `Database Name` |

<br />

---

## Features and Roles

Every page under `pages/` enforces role access through `cek_akses()` in `includes/auth_check.php`.

| Role | Module Access |
| :--- | :--- |
| **Admin** | All internal modules: KPI Dashboard, Membership (CRUD & CSV export), Online Orders, Reviews & Vouchers, Complaints, Menu & Stock, Rice Refill Control, Promo Announcements, Promo Control (30-day dormant member reactivation), Staff Management, Rules & SOP |
| **Kasir** (Cashier) | Dashboard, Online Orders (create orders & update queue status), Reviews & Vouchers, Menu & Stock (view catalog + rice refill control), Rules & SOP |
| **PIC Keluhan** (Complaint PIC) | Dashboard, Complaints (ticket queue, detail view with photo evidence, status & resolution updates), Rules & SOP |
| **Pimpinan** (Management) | KPI Dashboard & operational trend charts, Rules & SOP |
| **Member / User** | Mobile customer portal: Points & real-time rice refill status, Online Orders (with spice level options), Complaints & history (with camera/gallery photo upload), Google Maps Review Claims |

<br />

---

## Demo Accounts

The following seed accounts are ready immediately after importing `abbychicken_crm.sql`. On both login pages, clicking any demo account row fills the form automatically.

### Staff

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@abbychicken.id` | `admin123` |
| **Kasir** | `kasir@abbychicken.id` | `kasir123` |
| **PIC Keluhan** | `pic@abbychicken.id` | `pic123` |
| **Pimpinan** | `pimpinan@abbychicken.id` | `123` |

### Members

| Name | Email | Password |
| :--- | :--- | :--- |
| Wilda Ghoniyu Jannah | `wilda.ghoniyu@mail.com` | `123456` |
| Fatihah Nafis Azzahra | `fatihah.nafis@mail.com` | `123456` |
| Rangga Pratama | `rangga.pratama@mail.com` | `123456` |

<br />

---

## Project Structure & Technical Reference

<details>
<summary>View directory tree, 11 database tables, and AJAX API endpoints</summary>

<br />

### Directory Tree

```text
CRM/
├── abbychicken_crm.sql          # Full schema (11 tables) + seed data
├── index.php                    # Staff login entry point
├── logout.php                   # Active session termination
├── config/
│   └── database.php             # mysqli connection (auto local / hosting)
├── includes/
│   ├── auth_check.php           # Session guard & per-role menu map
│   ├── functions.php            # Escaping, CSRF, formatting, base_url(), refill helpers
│   ├── header.php               # Desktop staff layout & mobile member shell
│   ├── footer.php               # Footer, member notifications, Chart.js & refill watcher
│   └── refill_card.php          # Rice refill toggle & auto-restock timer widget
├── api/
│   ├── get_refill_status.php    # GET rice refill status + auto-restock trigger
│   ├── update_refill.php        # POST update refill status & timer (Admin/Kasir)
│   ├── update_status.php        # POST toggle menu availability (Admin)
│   └── notifikasi_member.php    # POST mark member promo notifications as read
├── assets/
│   ├── css/                     # style.css (staff) & member_mobile.css (member)
│   ├── js/                      # main.js, dashboard.js, menu.js, orders.js, refill_*.js
│   ├── img/                     # logo, badges/ (language buttons), team/ (team posters)
│   └── sound_refill_ready.wav   # Audio alert asset for rice refill ready state
└── pages/
    ├── dashboard/               # KPI dashboard & 7-day charts
    ├── membership/              # Member CRUD, order history, CSV export
    ├── orders/                  # Order queue, order creation, receipt detail
    ├── menu/                    # Menu stock catalog & refill control
    ├── voucher/                 # Voucher CRUD & review claim validation
    ├── complaints/              # Complaint tickets, details, MEDIUMBLOB photo viewer
    ├── promo/                   # Promo announcements & 30-day dormant promo control
    ├── pegawai/                 # Staff account management (Admin)
    ├── aturan/                  # Internal SOP & guidelines
    └── user/                    # Mobile customer portal (login, dashboard, order, complaint, review)
```

### Database Tables (`abbychicken_crm.sql`)

`member`, `pegawai`, `menu`, `pemesanan`, `detail_pesanan`, `voucher`, `klaim_review`, `tiket`, `pengumuman`, `notifikasi_promo`, `pengaturan`.

### AJAX Endpoints (`api/`)

| Endpoint | Method | Access | Purpose |
| :--- | :--- | :--- | :--- |
| `api/get_refill_status.php` | `GET` | Public / Member | Returns rice refill status and triggers auto-restock when the timer expires |
| `api/update_refill.php` | `POST` | Admin, Kasir | Updates `ready` / `habis` status and sets an auto-restock countdown timer |
| `api/update_status.php` | `POST` | Admin | Toggles menu availability in place without reloading the page |
| `api/notifikasi_member.php` | `POST` | Member / User | Marks one or all member promo notifications as read |

</details>

<br />

---

## Troubleshooting

| Error / Symptom | Common Cause | Fix |
| :--- | :--- | :--- |
| **Database connection error: `Unknown database 'abbychicken_crm'`** | The database was not created before importing the SQL file | Create `abbychicken_crm` in phpMyAdmin, then import `abbychicken_crm.sql` again |
| **Database connection error: `Access denied for user 'root'`** | Local MySQL uses a password or a different user | Update `DB_USER` and `DB_PASS` inside the `$is_local` block in `config/database.php` |
| **Attempts to connect to `*.infinityfree.com` locally** | Local Apache runs on a non-80 port (such as `localhost:8080`), making `$is_local` evaluate to `false` | Add your host and port (e.g., `'localhost:8080'`) to the `$is_local` array on line 11 of `config/database.php` |
| **MySQL `Connection refused` on `127.0.0.1`** | MySQL is stopped in XAMPP or bound to a custom port (such as `3307`) | Start MySQL in XAMPP Control Panel; if using a custom port, update `DB_HOST` in `config/database.php` |
| **Camera does not open when submitting a complaint on mobile** | Browsers block `getUserMedia` over plain HTTP except on `localhost` | Test on `http://localhost/...`, serve over HTTPS online, or select the **Gallery** upload option |

<br />

---

<a id="our-team"></a>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/team/team-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/img/team/team-en-light.svg" />
    <img src="assets/img/team/team-en-light.svg" alt="Our Team - Miftahul Jannah (124240076), Sultannang Nandito Setiyawan (124240083), Wilda Ghoniyu Jiddan (124240085), Fatihah Nafis Az Zahra (124240106), Ardi Gunawan Pratama (124240115)" width="800" />
  </picture>
</div>

<br />

---

<div align="center">
  <sub>Customer Relationship Management (CRM) &middot; Information Systems &middot; UPN Veteran Yogyakarta</sub>
</div>
