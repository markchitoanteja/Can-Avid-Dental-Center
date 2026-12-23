# Can-Avid Dental Center

Can-Avid Dental Center is a web-based dental clinic management system built for the Can-avid Dental Center. It gives patients a public-facing website and an authenticated portal for appointments and messages, while clinic staff use an administration dashboard to manage clients, appointments, dental services, and billing.

## Purpose

The system centralizes clinic operations and patient access so that:

- Patients can view clinic information and available services.
- Registered clients can book, view, and cancel appointments.
- Clients can maintain profile information and receive clinic messages.
- Administrators can manage clients and dental services.
- Staff can track appointments and create billing records.
- The clinic can provide a consistent, online self-service experience.

## Main Features

### Public Website

- Home page with clinic information and opening hours
- About, services, and contact pages
- Dental package and service listings
- Login and registration forms
- Login-required appointment booking section

### Client Portal

- Client dashboard
- Profile management
- Password changes
- Appointment booking and cancellation
- Clinic message inbox

### Administration

- Dashboard with totals and recent appointments
- Appointment management
- Client management
- Dental service management
- Billing and payment records
- Printable billing receipts
- QR-enabled billing receipts
- Administrator profile management

## Screenshots

### Home Page

![Home page](screenshots/home.png)

### Dental Services

![Dental services](screenshots/services.png)

### About Us

![About us](screenshots/about-us.png)

### Contact Page

![Contact page](screenshots/contact-us.png)

### Sign In

![Sign-in dialog](screenshots/sign-in.png)

### Administrator Dashboard

![Administrator dashboard](screenshots/admin-dashboard.png)

## Technology Stack

- PHP 8.2
- CodeIgniter 4
- MySQL / MariaDB
- AdminLTE
- Bootstrap
- jQuery
- DataTables
- Composer
- Endroid QR Code
- Ramsey UUID

## Requirements

- XAMPP or another Apache + PHP environment
- PHP 8.2 or newer
- PHP extensions:
  - `intl`
  - `mysqli`
  - `mbstring`
- MySQL or MariaDB
- Composer
- A modern web browser

## Installation

### 1. Clone or copy the project

Place the project in the XAMPP web root:

```text
C:\xampp\htdocs\Can-Avid-Dental-Center
```

### 2. Install PHP dependencies

Open a terminal in the project directory and run:

```bash
composer install
```

For this environment, package dependencies can be refreshed with:

```bash
composer update --with-dependencies
```

### 3. Start XAMPP services

Start Apache and MySQL from the XAMPP control panel, or start the corresponding Windows services from XAMPP.

### 4. Enable PHP Intl

Open `C:\xampp\php\php.ini` and uncomment or add:

```ini
extension=intl
```

Restart Apache after enabling the extension.

### 5. Create the MySQL database

The default database name is `u474266573_db_dcp`. Create it using phpMyAdmin or MySQL:

```sql
CREATE DATABASE IF NOT EXISTS u474266573_db_dcp
CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

The application initializes the administrator and required tables when controllers are loaded. The local setup also requires profiles, services, packages, appointments, messages, billings, and billing-items tables for full functionality.

The default database settings are in [app/Config/Database.php](app/Config/Database.php):

```php
'hostname' => 'localhost',
'username' => 'root',
'password' => '',
'database' => 'u474266573_db_dcp',
```

Update these values if MySQL credentials differ from the local XAMPP defaults.

### 6. Configure the base URL

The local base URL is configured in [app/Config/App.php](app/Config/App.php):

```php
public string $baseURL = 'http://localhost/Can-Avid-Dental-Center/';
```

Change it if the project is deployed under a different host or directory.

## Running the System

After Apache and MySQL are running, open:

```text
http://localhost/Can-Avid-Dental-Center/
```

If the root route is affected by local rewrite settings, use:

```text
http://localhost/Can-Avid-Dental-Center/index.php
```

## Default Administrator Account

The application initializer seeds an administrator account when the `users` table is empty:

```text
Email: admin@example.com
Password: admin123
```

Change this password after the first login in a production environment.

## Application Routes

| Route | Purpose |
| --- | --- |
| `/` | Public home page |
| `/about_us` | About the clinic |
| `/services` | Dental services and packages |
| `/contact_us` | Contact information |
| `/client/dashboard` | Client dashboard |
| `/client/profile` | Client profile |
| `/client/appointments` | Client appointments |
| `/client/messages` | Client messages |
| `/admin/dashboard` | Administrator dashboard |
| `/admin/appointments` | Appointment management |
| `/admin/clients` | Client management |
| `/admin/services` | Service management |
| `/admin/billing` | Billing management |

## Project Structure

```text
app/
  Config/         Application, routing, and database configuration
  Controllers/    Public, client, authentication, and admin controllers
  Libraries/      Database initialization logic
  Models/         Database models
  Views/          Public, client, and admin templates
public/           CSS, JavaScript, images, and third-party assets
screenshots/      README screenshots
system/           CodeIgniter framework files
vendor/           Composer dependencies
writable/         Logs, cache, uploads, and session data
```

## Troubleshooting

### Internal Server Error

- Verify Apache and MySQL are running.
- Confirm PHP `intl` and `mysqli` extensions are enabled.
- Confirm the database credentials and database name.
- Check `writable/logs/` and the Apache `error.log`.

### 404 for Public or Admin Routes

- Ensure Apache `mod_rewrite` is enabled.
- Confirm `.htaccess` is present.
- Try the `/index.php` URL before troubleshooting route configuration.
- Verify `app/Config/App.php` has the correct local base URL.

### Missing Vendor Packages

Run:

```bash
composer install
composer dump-autoload
```
