
# 🌱 Database Seeder – MarwaPHP

Seeding in MarwaPHP allows you to populate your database with test or default data. This is useful for development, testing, or setting up initial configuration for your application.

---

## 📁 Seeder Directory

All seeders are located in:

```
/database/seeders/
```

You can create seeders manually or use the CLI.

---

## 🚀 Creating a Seeder

Generate a new seeder file:

```bash
php cli make:seeder UserSeeder
```

This will create:

```php
// database/seeders/UserSeeder.php

use App\Model\User;

return new class {
    public function run()
    {
        User::create([
            'name' => 'Admin',
            'email' => 'admin@example.com',
            'password' => password_hash('secret', PASSWORD_BCRYPT)
        ]);
    }
};
```

---

## 🌾 Running Seeders

Run all seeders:

```bash
php cli db:seed
```

Run a specific seeder:

```bash
php cli db:seed --class=UserSeeder
```

You can also chain multiple seeders in a master seeder:

```php
// database/seeders/DatabaseSeeder.php

return new class {
    public function run()
    {
        require_once __DIR__.'/UserSeeder.php';
        require_once __DIR__.'/PostSeeder.php';

        (new UserSeeder())->run();
        (new PostSeeder())->run();
    }
};
```

---

## 🧪 Example Seeder

```php
use App\Model\Post;

return new class {
    public function run()
    {
        for ($i = 1; $i <= 10; $i++) {
            Post::create([
                'title' => "Post $i",
                'body' => "This is the content for post $i"
            ]);
        }
    }
};
```

---

## 📦 Seeder Best Practices

- Use seeders for development and testing environments
- Avoid inserting sensitive or production data
- Use `faker` (optional) to generate dummy data

---

## ✅ Summary

- Seeders live in `/database/seeders`
- Create with `php cli make:seeder`
- Run with `php cli db:seed`
- Populate tables programmatically and consistently

Next up: [Queue System](Queue)
