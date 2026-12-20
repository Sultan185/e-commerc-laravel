# E-Commerce (Laravel)

A Laravel e-commerce project with a storefront and an admin area for managing the catalog.

## Features

- **Storefront** that lists products by category
- **Admin area** with its own login
- **Products and categories** managed from the admin side
- **User authentication**: register, login, email verification and password reset (Laravel UI)

## Tech stack

- PHP, Laravel, Laravel UI
- Blade views
- MySQL

## Getting started

```bash
git clone https://github.com/Sultan185/e-commerc-laravel.git
cd e-commerc-laravel
composer install
npm install
cp .env.example .env
php artisan key:generate
# set DB_* values in .env
php artisan migrate
npm run dev
php artisan serve
```

---

Built by [Mohamed Ashraf Sultan](https://sultan185.github.io/pro)
