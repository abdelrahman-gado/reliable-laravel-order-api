# Reliable Laravel Order API

A production-focused Laravel REST API demonstrating strict PHP typing, explicit order state management, and concurrency-safe order processing.

## Key Engineering Highlights

- **Strict Typing & Backed Enums:** Enforces `declare(strict_types=1)` across the codebase and models order lifecycles with backed enums (`OrderStatusEnum`) to prevent invalid state transitions.
- **Idempotency & Concurrency Safety:** Designed to handle duplicate client requests, callback retries, and concurrent updates without race conditions or inconsistent order states.
- **Clean Architecture:** Separates HTTP validation, domain actions/services, and persistence layers for predictable testing and maintainability.
- **Async-Ready Design:** Structured for queued side effects (notifications, downstream syncs) with retry and backoff handling.

## Tech Stack

- **Runtime & Framework:** PHP 8.x, Laravel
- **Database & Cache:** MySQL (InnoDB), Redis
- **Environment:** Docker / Docker Compose

## Local Setup

```bash
git clone [https://github.com/abdelrahman-gado/reliable-laravel-order-api.git](https://github.com/abdelrahman-gado/reliable-laravel-order-api.git)
cd reliable-laravel-order-api

cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan serve
