# 🏁 Getting Started

Get your API up and running in 5 minutes.

## Prerequisites

- PHP 8.3+
- MySQL 8.0+ (or 5.7 with caution)
- Composer
- Laragon/XAMPP/Valet or Laravel Sail

## Quick Installation

### Clone the repository
```bash
git clone https://github.com/programmeria-id/app2u-laravel.git
cd app2u-laravel
```

### Install dependencies
```bash
composer install
```

### Copy environment file
```bash
cp .env.example .env
```

### Generate key
```bash
php artisan key:generate
```

### Run migrations
```bash
php artisan migrate
```

### Start the server
```bash
php artisan serve
```

## Next Steps
- Read the [Installation Guide](https://02-installation/) for detailed setup
- Explore [API Endpoints](https://03-api-reference/01-Authentication)
- Learn about our [i18n System](https://05-features/01-i18n-Database)
