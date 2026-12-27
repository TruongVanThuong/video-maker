# Video Maker

## Local development

Use PHP 8.5.x with PDO SQLite and PDO MySQL, Composer 2.x, Node.js 22.x
and bundled npm (tested with npm 11). Sail provides PHP and MySQL 8.4.
For host tools, install [Composer 2](https://getcomposer.org/download/)
with PHP 8.5 and run `nvm install && nvm use` from this directory.

### Start Sail

On a fresh clone with Docker Compose v2, create a local environment file.
Keep existing keys on subsequent runs. Set a private local DB_PASSWORD,
use DB_HOST=mysql and choose a dedicated development database.
Keep AI credentials empty for tests. LocalStack may require a local token.

```sh
cp -n .env.example .env
composer install --no-interaction --prefer-dist
./vendor/bin/sail build laravel.test
./vendor/bin/sail up -d
./vendor/bin/sail node -v
```

If host PHP is unavailable, replace the Composer command above with

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/var/www/html" -w /var/www/html laravelsail/php85-composer:latest composer install --no-interaction --prefer-dist
```

Rebuild existing Sail images to pick up Node 22. Generate an application
key only for a new environment with an empty APP_KEY. Wait for MySQL to
be healthy and check the database name before applying migrations.

```sh
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
./vendor/bin/sail npm ci
./vendor/bin/sail npm run dev
```

### Verification

Run these after installing dependencies. Stop the Vite dev server before
building. TypeScript resolves Ziggy from Composer's vendor directory.

```sh
./vendor/bin/sail composer validate --strict
./vendor/bin/sail composer check-platform-reqs
./vendor/bin/sail composer audit
./vendor/bin/sail npm audit
./vendor/bin/sail npm run build
./vendor/bin/sail artisan config:clear
./vendor/bin/sail artisan test
```

For CI, run the equivalent commands directly with PHP 8.5 and Node 22,
using a fresh .env and generated key. Skip MySQL migrations and Sail startup.
PHPUnit uses in-memory SQLite, array cache, sessions and mail, and a sync
queue. Use Http::fake() for HTTP integrations. SQLite tests do not cover
MySQL-specific behavior or live AI and storage services.

### Dependency updates

Keep both lock files under version control. Resolve stable releases against
PHP 8.5.0 and stay on Laravel 12. Preview targeted Composer changes with
`composer update vendor/package -W -m --dry-run` before repeating without
`--dry-run`. For npm, update named packages within compatible ranges and
keep lifecycle scripts disabled as configured in .npmrc. Review lock diffs,
repeat clean installs, audits, build and tests before submitting changes.

---

<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
