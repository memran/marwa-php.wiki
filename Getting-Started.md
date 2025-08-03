
# 🚀 Getting Started with MarwaPHP

Welcome to the MarwaPHP Framework! This guide will walk you through setting up your first MarwaPHP project step by step.

---

## 📦 1. Installation

### Requirements

- PHP >= 8.0
- Composer
- MySQL or compatible DB
- Optional: Redis, Kafka, Docker

### Install via GitHub

```bash
git clone https://github.com/memran/marwa-php your-project
cd your-project
composer install
```

---

## ⚙️ 2. Configuration

Copy the example environment file and update database credentials:

```bash
cp .env.example .env
```

Edit `.env`:

```
APP_NAME=MarwaApp
APP_ENV=development
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=marwa
DB_USERNAME=root
DB_PASSWORD=secret
```

Generate the application key:

```bash
php marwa key:generate
```

---

## 🧱 3. Directory Structure

A quick overview:

```
app/                → Controllers, Models, Policies
config/             → App configuration files
database/           → Migrations, Seeders
public/             → Web root
resources/views/    → Twig templates
routes/             → Route definitions
```

---

## 🖥 4. Serve the App

```bash
php -S localhost:8000 -t public/
```

Open your browser: [http://localhost:8000](http://localhost:8000)

---

## 🌐 5. Frontend Integration

MarwaPHP supports Twig for templating, and you can integrate Vue, React, or Alpine.js easily via `public/` or build tools.

Place compiled assets in `public/` and link from Twig templates.

---

## 🚀 6. Deployment Tips

- Use Docker (see [Docker Setup](Docker-Tutorial))
- Set `APP_ENV=production` in `.env`
- Point your web server to `public/` directory
- Use Redis or Kafka for queues

---

## 🧪 7. Testing

Write PHPUnit tests inside `/tests` and run with:

```bash
php vendor/bin/phpunit
```

---

You're now ready to build awesome applications with MarwaPHP! 🎉