
# 🗄️ Database Overview – MarwaPHP

MarwaPHP uses **MarwaDB**, a lightweight yet powerful ORM that simplifies interaction with databases. Whether you're creating tables, querying records, or building relationships, MarwaDB provides an expressive, fluent API for all your database needs.

---

## 🔌 Supported Databases

- MySQL / MariaDB
- PostgreSQL (experimental)
- SQLite (development only)

Configured via the `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=marwa
DB_USERNAME=root
DB_PASSWORD=secret
```

---

## 🧱 ORM Basics

MarwaDB models extend the base `Marwa\MVC\DB\Model` class:

```php
use Marwa\MVC\DB\Model;

class User extends Model
{
    protected $table = 'users';
    protected $fillable = ['name', 'email'];
}
```

---

## 🔍 Query Examples

### All Records

```php
$users = User::all();
```

### Find by ID

```php
$user = User::find(1);
```

### Where Clause

```php
$admins = User::where('role', 'admin')->get();
```

### Insert

```php
User::create([
  'name' => 'Emran',
  'email' => 'emran@example.com'
]);
```

### Update

```php
$user = User::find(1);
$user->email = 'new@example.com';
$user->save();
```

### Delete

```php
User::destroy(1);
```

---

## 🔁 Relationships

MarwaDB supports relationships like:

- `hasOne()`
- `hasMany()`
- `belongsTo()`
- `belongsToMany()`

Example:

```php
public function posts()
{
    return $this->hasMany(Post::class);
}
```

---

## ⚒ Schema, Migrations & Seeders

MarwaPHP ships with built-in support for:

- [Schema Builder](Schema-Builder)
- [Migration System](Migration)
- [Database Seeding](Seeder)

These tools allow you to manage your schema programmatically and run structured database changes.

---

## 🔄 Transactions

```php
DB::beginTransaction();

try {
    // operations...
    DB::commit();
} catch (\Exception $e) {
    DB::rollback();
}
```

---

## 📊 Raw Queries

```php
$results = DB::select("SELECT * FROM users WHERE email = ?", ['example@example.com']);
```

---

## ✅ Summary

- MarwaDB provides an expressive ActiveRecord-style ORM
- Easy CRUD operations and relationships
- Schema migration & seeding built-in
- Simple database config through `.env`

Explore next: [Schema Builder](Schema-Builder)
