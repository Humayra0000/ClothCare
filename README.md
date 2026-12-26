# ClothCare

**ClothCare** is a web-based clothing donation management system built with **PHP** and **MySQL** that connects **Donors**, **Beneficiaries**, **Volunteers**, and **Admins** on a single platform.

---

## Features by Role

- **Admin (`admin/`)**
  - Manage clothing donation requests (`clothing_request`) and overall system operations via the admin dashboard.
- **Donor (`donor/`)**
  - Donate clothing items, track donation history, view pickups, request pickups, and manage profile.
- **Beneficiary (`beneficiary/`)**
  - Submit clothing requests, track request status, and manage profile.
- **Volunteer (`volunteer/`)**
  - View assigned pickups via the volunteer dashboard and manage profile.
- **Authentication (`auth/`)**
  - Role-based registration, login, and logout system.

---

## Tech Stack

- **Backend:** PHP (MySQLi)
- **Database:** MySQL (`clothcare.sql`)
- **Frontend:** HTML, CSS (`css/style.css`)
- **Local Development:** XAMPP
- **Live Hosting:** InfinityFree

---

## Project Structure

```text
clothcare/
├── admin/          # Admin dashboard and management pages
├── auth/           # Login, logout, and registration processing
├── beneficiary/    # Beneficiary dashboard, requests, and profile
├── config/         # Database connection (db.php)
├── css/            # Stylesheets (style.css)
├── donor/          # Donor dashboard, donations, pickups, and profile
├── volunteer/      # Volunteer dashboard, pickups, and profile
├── clothcare.sql   # MySQL database schema and sample data
├── index.php       # Landing page
├── login.php       # Login page
└── register.php    # Registration page
