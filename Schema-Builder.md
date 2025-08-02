
# 🏗️ Schema Builder – MarwaPHP

MarwaPHP includes a powerful and expressive **Schema Builder** to create and modify your database structure using PHP code. It works through a fluent API to define tables, columns, indexes, and constraints.

---

## 📁 Location

Schema changes are defined in migration files under:

```
/database/migrations/
```

Each migration is a PHP file with `up()` and `down()` methods.

---

## 🧱 Creating a Table

```php
use Marwa\MVC\DB\Schema;

Schema::create('users', function($table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamps();
});
```

---

## ✏️ Modifying a Table

```php
Schema::table('users', function($table) {
    $table->string('phone')->nullable();
});
```

---

## ❌ Dropping a Table or Column

```php
Schema::drop('users');

Schema::table('users', function($table) {
    $table->dropColumn('phone');
});
```

---

## 🔐 Common Column Types

| Type        | Example                            |
|-------------|------------------------------------|
| ID          | `$table->id()`                     |
| String      | `$table->string('title')`          |
| Integer     | `$table->integer('age')`           |
| Boolean     | `$table->boolean('active')`        |
| DateTime    | `$table->timestamp('created_at')`  |
| Text        | `$table->text('description')`      |
| Enum        | `$table->enum('status', ['on','off'])` |

---

## 📌 Indexes & Constraints

```php
$table->unique('email');
$table->primary('id');
$table->index(['email', 'name']);
```

---

## 🔄 Foreign Keys

```php
$table->unsignedInteger('user_id');
$table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');
```

---

## 🕒 Timestamps

```php
$table->timestamps();         // created_at, updated_at
$table->softDeletes();        // deleted_at for soft delete
```

---

## 📜 Run Migrations

```bash
php cli migrate
```

Rollback last migration:

```bash
php cli migrate:rollback
```

---

## ✅ Summary

- Fluent, readable syntax for schema creation
- Add/remove columns, indexes, constraints
- Timestamps, soft deletes, and foreign keys
- Tightly integrated with MarwaDB and migration system

Next up: [Migration](Migration)
