# MediMatch

Medical appointment management system with an admin panel. Built with Laravel 12, Livewire 3, Jetstream and Spatie Permission.

## Features

- Authentication with Jetstream and Fortify: login, registration, two-factor authentication, API tokens
- Roles and permissions (Spatie Permission)
- Management of users, patients, doctors, roles and support tickets
- Patient records with blood type catalog
- Doctor schedules and availability
- Monthly calendar of doctor availability, with status colors
- Appointments and consultations
- Appointment reminders through an Artisan command (`SendAppointmentReminders`)
- Interactive data tables with Livewire

## Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 12, PHP 8.2 |
| Auth | Jetstream, Fortify |
| UI | Livewire 3, WireUI, Alpine.js, Tailwind CSS |
| Permissions | spatie/laravel-permission |

## Run locally

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install && npm run dev
php artisan serve
```

Seeders create roles, users, blood types, specialities and doctor availability.

## Test

```bash
php artisan test
```

## Docs

Progress report of the second month of the course: `REPORTE_MES2.md`.