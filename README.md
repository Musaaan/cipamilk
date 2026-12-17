# Cipamilk

**A marketplace for local processed-milk businesses (UMKM), with admin approval, product management, and order tracking.**

Cipamilk was built by a small team as a university course project, and is still maintained by [@Musaaan](https://github.com/Musaaan). The interface is in Indonesian.

<!-- TODO: add 3 to 4 screenshots (landing page, catalog, UMKM dashboard, admin approval) -->
<!-- ![Catalog](docs/screenshots/catalog.png) -->

## Who uses it

| Role | What they can do |
|---|---|
| **Consumer** (`konsumen`) | Browse the product catalog, read each business's profile, read the journal articles |
| **UMKM owner** (`umkm`) | Register, wait for admin approval, then manage products (stock and discounts), orders, reports, articles, and their own profile |
| **Admin** (`admin`) | Approve or reject businesses and products, and remove them when needed |

A business that has not been approved yet only sees a "pending approval" page. This flow is covered by a feature test (`tests/Feature/UmkmApprovalTest.php`).

## Features

- Public catalog (`/katalog`) with product detail pages, business pages (`/mitra/{id}`), and a journal (`/jurnal`)
- Role-based access with Laravel Breeze authentication and email verification
- Two-step moderation: businesses and products are both verified by an admin before they are public
- Product management with image upload, stock updates, and discounts
- Order creation and status updates
- Sales reports for each business
- Articles written by businesses

## Tech stack

| Area | Technology |
|---|---|
| Backend | PHP 8.3+, Laravel 13, Laravel Breeze |
| Frontend | Blade templates, Alpine.js, Tailwind CSS, Vite |
| Database | SQLite by default (any database supported by Laravel works) |
| Testing | PHPUnit |

## Getting started

### Requirements

PHP 8.3 or higher, Composer, and Node.js with npm.

### Setup

```bash
git clone https://github.com/Musaaan/cipamilk.git
cd cipamilk

composer install
cp .env.example .env
php artisan key:generate

php artisan migrate --seed
php artisan storage:link

npm install
npm run build
php artisan serve
```

Then open `http://127.0.0.1:8000`. For development with live reloading, run `npm run dev` in a second terminal.

### Demo accounts

`php artisan migrate --seed` creates an admin (`admin@cipamilk.com`), a consumer (`test@example.com`), and three sample businesses. These accounts are **for local development only**.

> **Security:** never run the seeders on a production server. Before deploying, delete the seeded accounts or change their passwords.

### Email

By default `MAIL_MAILER=log`, so no real email is sent. New accounts must verify their email, and the verification link is written to `storage/logs/laravel.log`. Seeded accounts are already verified.

### Run the tests

```bash
php artisan test
```

## Team

| GitHub | Role in the project |
|---|---|
| [@Musaaan](https://github.com/Musaaan) | Backend (controllers, migrations), Blade components, UMKM dashboard, tests |
| Other contributors | <!-- add names and GitHub usernames --> |

## License

<!-- Add a LICENSE file if you want others to reuse this code, but only if all contributors agree. -->
