# Ossama App - Invoice Management System

A Laravel web application for managing invoices. It handles sections (departments), products, invoices with VAT and commission calculations, payment status tracking, file attachments, archiving, reports, and user/role management. The interface is in Arabic and built on a Bootstrap admin dashboard template.

## Features

- **Authentication** with Laravel UI (the home page shows the login form and redirects signed-in users to the dashboard)
- **Sections**: create, edit and delete sections
- **Products**: manage products linked to a section; products of a section are loaded dynamically when creating an invoice (`/section/{id}`)
- **Invoices**
  - Create invoices with invoice number, dates, section, product, collection amount, commission, discount, VAT rate/value and total
  - Upload an attachment when creating an invoice (stored under `public/Attachments/<invoice_number>`)
  - Edit, delete and print invoices
  - Update the payment status (paid / partially paid) with a payment date; each change is logged in the invoice details history
  - Filtered lists of paid, unpaid and partially paid invoices
- **Invoice details page** showing the status history and attachments, with view and download of attached files
- **Archive**: soft-delete invoices to an archive and restore them later
- **Reports**
  - Invoice report: search by invoice type/status over a date range, or by invoice number
  - Customer report: search by section and product over a date range
- **Users and roles** management pages (protected by the `auth` middleware)

## Tech Stack

- PHP 8.1+
- Laravel 10 with Laravel UI 4 and Laravel Sanctum
- Blade templates with a Bootstrap-based admin template (DataTables, Select2, notifications)
- Vite (laravel-vite-plugin) for front-end assets
- MySQL (or any database supported by Laravel)

## Project Structure

```
app/
├── Http/Controllers/     # Invoices, Sections, Products, Attachments, Archive, Reports, Users, Roles
├── invoices.php          # Eloquent models (invoices, sections, products,
├── sections.php          #   invoices_details, invoice_attachments, vehicule)
└── ...
database/migrations/      # sections, products, invoices, invoices_details, invoice_attachments, vehicule
resources/views/
├── invoices/             # List, add, edit, details, print, status, paid/unpaid/partial, archive
├── sections/  products/  # Section and product management
├── reports/              # Invoice and customer reports
├── users/  roles/        # User and role management
└── layouts/              # Master layout, header, sidebar
routes/web.php            # Application routes
```

## Getting Started

### Prerequisites

- PHP 8.1 or later and Composer
- Node.js and npm
- A MySQL database

### Installation

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Set your database connection (database name, user and password) in `.env`, then run the migrations:

```bash
php artisan migrate
```

Build the front-end assets and start the development server:

```bash
npm install
npm run dev
php artisan serve
```

Open http://localhost:8000 and sign in.

### Notes

- The role management pages use `spatie/laravel-permission` and the invoice export (`/export_invoices`) uses `maatwebsite/excel` with an `App\Exports\InvoicesExport` class. These packages are not yet listed in `composer.json` and the export class is not included, so they need to be added before those features work.
- Deleting an invoice removes its attachment folder through a `public_uploads` filesystem disk, which must be defined in `config/filesystems.php`.

## Usage

Main pages (available from the sidebar):

| URL                 | Description                                 |
|---------------------|---------------------------------------------|
| `/home`             | Dashboard                                   |
| `/sections`         | Manage sections                             |
| `/products`         | Manage products                             |
| `/invoices`         | List, add, edit and delete invoices         |
| `/Invoice_Paid`     | Paid invoices                               |
| `/Invoice_UnPaid`   | Unpaid invoices                             |
| `/Invoice_Partial`  | Partially paid invoices                     |
| `/Archive`          | Archived invoices                           |
| `/invoices_report`  | Invoice report                              |
| `/customers_report` | Customer report                             |
| `/users`, `/roles`  | User and role management                    |
