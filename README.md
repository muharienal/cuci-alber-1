<div align="center">

# Cuci Alber

**Heavy equipment washing log.** Operators report each wash of a forklift or wheel loader through a quick public form with photo proof, and supervisors monitor every zone from an admin dashboard.

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)

</div>

---

## Overview

Heavy equipment (*alat berat*, or *alber*) has to be washed at the end of every shift. Proof used to be scattered across chat groups, which made it hard to tell which units were washed, by whom, and when.

**Cuci Alber** gives the field team one link to report a wash in under a minute, without logging in, and gives the admin a live view per zone and per shift.

```text
Public form (no login)                         Admin (login)
Zone ─► Work area ─► Equipment type ─► Unit    Dashboard: totals, charts per zone and shift
      ─► Supervisor and operators (auto-filled) Wash records: filter and export to CSV
      ─► Photos ─► Summary ─► Submit            Master data: zones, areas, units, operators
```

## Screenshots

| Public form | Admin dashboard |
| :---: | :---: |
| ![Public wash form](docs/screenshots/public-form.jpg) | ![Admin dashboard](docs/screenshots/admin-dashboard.jpg) |

<sub>Names and records in the screenshots are sample data.</sub>

## Features

**Public form**
- Five-step wizard: location, unit, crew, photos, summary.
- Cascading choices: zone → work area → equipment type → unit number.
- Operators assigned to the selected unit (groups A to D and non-shift) are filled in automatically.
- Upload 1 to 10 photos per report (images up to 5 MB each).
- Location and unit details are saved as a snapshot, so old reports stay correct when master data changes.

**Admin panel**
- Dashboard with totals, reports today, washes per zone, and washes per shift over the last 30 days.
- Wash records with filters by zone, shift, and date range, links to the photos, and CSV export.
- Master data management: zones, work areas, work units, equipment types, units and their operators, operators, and supervisors.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | PHP 8.2, Laravel 11 |
| Database | MySQL / MariaDB |
| Frontend | Blade, Bootstrap 5, Bootstrap Icons, Choices.js, Chart.js |
| Storage | Laravel public disk for uploaded photos |

## Getting Started

### Prerequisites

- PHP 8.2 or newer
- Composer
- MySQL or MariaDB

### Installation

```bash
git clone https://github.com/muharienal/cuci-alber-1.git
cd cuci-alber-1

composer install
cp .env.example .env
php artisan key:generate
```

Create an empty database named `cuci_alber`, set your credentials in `.env`, then load the tables and master data in **one** of these ways:

```bash
# Option A: Laravel migrations and seeders
php artisan migrate --seed

# Option B: import the SQL file directly
mysql -u root cuci_alber < database/cuci_alber.sql
```

Then link the storage folder so uploaded photos can be displayed, and start the server:

```bash
php artisan storage:link
php artisan serve
```

| Page | URL |
| --- | --- |
| Public form | `http://localhost:8000/` |
| Admin login | `http://localhost:8000/admin/login` |

### Default Admin Account

| Email | Password |
| --- | --- |
| `admin@cucialber.local` | `admin123` |

**Change this password right after the first login.**

### Upgrading an Existing Database

If you imported an older version of `database/cuci_alber.sql` from before multi-photo support, run `database/upgrade-multi-foto.sql` once. It moves existing photos to the new `submission_photos` table without losing any records.

## Project Structure

```text
app/
├── Http/Controllers/
│   ├── Public/FormController.php   # public form, cascading AJAX endpoints
│   ├── Admin/                      # dashboard, wash records, master data CRUD
│   └── Auth/LoginController.php
└── Models/                         # Zona, AreaKerja, UnitKerja, UnitAlat, Operator, ...
database/
├── migrations/
├── seeders/                        # admin, supervisors, unit-operator assignments
├── cuci_alber.sql                  # schema and master data, ready to import
└── upgrade-multi-foto.sql
resources/views/
├── public/                         # form and thank-you page
└── admin/                          # admin pages
```

## Author

**Muhammad Arienal Haq** ([@muharienal](https://github.com/muharienal))

---

<sub>Built for the Heavy Equipment team, Region 1, PT Petrokopindo Cipta Selaras, in 2026.</sub>
