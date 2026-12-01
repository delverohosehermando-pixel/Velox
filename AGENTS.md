# AGENTS.md

## Project context
Velox is a Laravel 9 car-rental management app (PHP 8+, MySQL). As of the initial commit it is still the stock skeleton: `routes/web.php` only serves the welcome view, and `database/migrations` contains only Laravel's default tables. The product spec is `agent/prd.md`; the UI spec is `agent/design.md`. Read both before any feature or UI work. UI copy is Indonesian.

`agent/task-instruction.md` is the working agreement: after each task, update `.agents/tasklist.md` with completed items and overall progress. The spec folder is `agent/` (no dot), and `.agents/` does not exist yet—create it when you start tracking tasks.

## Setup and run
- Start MySQL from XAMPP. Create the `Velox` database manually; `php artisan migrate` will not create it.
- `.env` is already configured for MySQL DB `Velox`; `.env.example` still says `laravel`. Do not blindly copy it over `.env`.
- `composer install`
- `npm install && npm run dev` (Laravel Mix, not Vite; use `npm run watch` while developing)
- `php artisan migrate` (add `--seed` once seeders exist)
- `php artisan serve` -> http://127.0.0.1:8000. If using XAMPP Apache, the entrypoint is `/Velox/public`.

## Verification
- All tests: `php artisan test`
- Single test: `php artisan test --filter=ExampleTest`
- No-DB unit suite: `php artisan test --testsuite=Unit`
- **Test DB gotcha:** `phpunit.xml` has the SQLite overrides commented out, so feature tests use the real MySQL `Velox` DB from `.env`; `RefreshDatabase` can migrate/reset it. Use a dedicated test DB or uncomment the SQLite lines before DB-backed tests.
- No CI, lint, formatter, or typecheck command exists. `.styleci.yml` is a remote StyleCI config, not a local script.

## Architecture gotchas
- No auth scaffolding (Breeze/Jetstream/UI) is installed. `User` has no role field, and `RouteServiceProvider::HOME = '/home'` points to a route that does not exist. Admin login/roles must be built.
- Frontend: Mix entrypoints are `resources/js/app.js` (requires `./bootstrap`) and `resources/css/app.css` (empty), output to `public/js` and `public/css`.
- `design.md` uses Bootstrap 5.3.3 via CDN (not in `package.json`) and avoids jQuery. Follow its public navbar/admin sidebar, 16-page list, status badges (text + color), WCAG 2.1 AA basics, and 360/768/1366 responsive targets.
- Branding/localization is still default: `APP_NAME=Laravel`, locale `en`, timezone `UTC`; the spec brand is VELOX and UI copy is Indonesian. Change these deliberately when working on branding/localization.

## Domain invariants (from PRD)
- Customers book and check status with a booking code; there is no customer account/login. The status lookup must only return the matching booking, never other customers' data.
- Admin pages require server-side auth. New bookings start as `Menunggu Verifikasi`; only admin verifies or rejects.
- Never allow overlapping confirmed/active bookings for the same car; re-check availability at approval.
- Prefer disabling cars with rental history over deleting them.
- Payments are recorded manually; `Lunas` only when the paid amount meets the obligation; revenue comes from recorded payments.
- Out of scope for v1: payment gateway, GPS tracking, automated WhatsApp/email notifications.
