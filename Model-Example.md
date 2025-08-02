
# 🧬 Model Example – MarwaPHP

Models in MarwaPHP represent the data layer of your application. Using the built-in MarwaDB ORM, models provide a simple ActiveRecord-like interface to interact with your database.

---

## 📂 Model Directory

Models are typically stored in `app/Model`.

Example model: `app/Model/Post.php`

---

## 🧱 Creating a Model

```php
namespace App\Model;

use Marwa\MVC\DB\Model;

class Post extends Model
{
    protected $table = 'posts';
    protected $primaryKey = 'id';
    protected $fillable = ['title', 'body'];
}
```

---

## ⚙️ Model Properties

| Property        | Description                              |
|-----------------|------------------------------------------|
| `$table`        | Database table name                      |
| `$primaryKey`   | Primary key field name                   |
| `$fillable`     | Fields allowed for mass assignment       |
| `$timestamps`   | Enable/disable automatic timestamps      |

---

## 📚 Basic Usage

### Retrieve All Records

```php
$posts = Post::all();
```

### Find by ID

```php
$post = Post::find(1);
```

### Create a Record

```php
Post::create([
    'title' => 'New Post',
    'body' => 'Content goes here...'
]);
```

### Update a Record

```php
$post = Post::find(1);
$post->title = 'Updated Title';
$post->save();
```

### Delete a Record

```php
$post = Post::find(1);
$post->delete();
```

---

## 🧲 Query Builder

```php
$posts = Post::where('status', 'published')
            ->orderBy('created_at', 'desc')
            ->limit(10)
            ->get();
```

---

## 🔁 Relationships

### One to Many

```php
public function comments()
{
    return $this->hasMany(Comment::class);
}
```

### Belongs To

```php
public function author()
{
    return $this->belongsTo(User::class, 'user_id');
}
```

---

## ✅ Summary

MarwaDB Models are powerful yet easy to use:

- ActiveRecord-style ORM
- Mass assignment and timestamps
- Fluent Query Builder
- Relationship support

Continue with [Database Overview](Database-Overview) or [Migration](Migration) to define your schema.
