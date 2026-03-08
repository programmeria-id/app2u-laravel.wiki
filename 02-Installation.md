# 🔧 Installation Guide

Detailed installation instructions for different environments.

## 📦 Environment Setup

### Option 1: Laragon (Windows)

1. Download [Laragon](https://laragon.org/download)
2. Create new project:
   ```bash
laragon new app2u-api
   ```
3. Configure PHP 8.3 and MySQL 8.0
4. Follow the quick installation steps

### Option 2: Laravel Sail (Docker)

```bash
curl -s https://laravel.build/app2u-api | bash
cd app2u-api
./vendor/bin/sail up -d
```

### Option 3: Valet (Mac)

```bash
composer global require laravel/valet
valet install
cd ~/Sites
laravel new app2u-api
cd app2u-api
valet link app2u-api
```

## 🗄️ Database Configuration

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=app2u_api
DB_USERNAME=root
DB_PASSWORD=
```

## 🌐 CORS Configuration

For SPA and mobile apps, configure config/cors.php:
```php
'paths' => ['api/*', 'sanctum/csrf-cookie'],
'allowed_methods' => ['*'],
'allowed_origins' => ['*'], // Restrict in production!
'allowed_headers' => ['*'],
```

## ✅ Verify Installation

```bash
php artisan --version
php artisan migrate:status
php artisan route:list
```

