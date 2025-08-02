
# 🧬 Migration Guide – MarwaPHP

Migrations in MarwaPHP allow you to version-control your database schema. Think of them as code-based blueprints for your database tables. You can create, modify, and delete tables using PHP instead of SQL.

---

## 📁 Migration Directory

All migration files live in:

```
/database/migrations/
```

Each file should export a class with `up()` and `down()` methods.

---

## 🚀 Creating a Migration

Use the CLI to generate a new migration file:

```bash
php cli make:migration create_users_table
```

This creates a file like:

```php
// database/migrations/20230801_create_users_table.php

use Marwa\MVC\DB\Schema;

return new class {
    public function up()
    {
        Schema::create('users', function($table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamps();
        });
    }

    public function down()
    {
        Schema::drop('users');
    }
};
```

---

## 🧪 Running Migrations

Run all pending migrations:

```bash
php cli migrate
```

Rollback the last migration batch:

```bash
php cli migrate:rollback
```

Rollback all migrations:

```bash
php cli migrate:reset
```

Re-run all migrations from scratch:

```bash
php cli migrate:refresh
```

---

## 🧱 Best Practices

- Use `up()` to define schema changes
- Use `down()` to reverse them
- Group related schema updates together
- Always test migrations in dev/staging before production

---

## 🧩 Migration Table

MarwaPHP maintains a special `migrations` table in the database to track which migrations have been executed.

---

## 🧰 Useful Schema Helpers

Inside migrations, you can use:

- `$table->id()`
- `$table->string()`, `$table->integer()`, `$table->boolean()`
- `$table->timestamps()`
- `$table->softDeletes()`
- `$table->foreign()`, `$table->unique()`

See [Schema Builder](Schema-Builder) for full reference.

---

## ✅ Summary

- Migrations define database changes as code
- Use `php cli make:migration` to scaffold
- Run with `php cli migrate`
- Fully reversible and version-controlled

Now proceed to [Seeder](Seeder) to learn how to populate your tables.
