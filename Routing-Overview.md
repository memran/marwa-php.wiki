
# 🌐 Routing Overview – MarwaPHP

Routing is one of the core features of MarwaPHP. It defines how your application responds to HTTP requests. MarwaPHP provides a simple, clean syntax for defining routes.

---

## 📂 Route File Location

All routes are defined in the `routes/web.php` file.

---

## 🛣 Basic Routes

```php
Route::get('/', function () {
    return view('welcome.twig');
});
```

You can use `get`, `post`, `put`, `delete`, and `any` methods.

---

## 📦 Route with Controller

```php
Route::get('/users', 'UserController@index');
Route::post('/users', 'UserController@store');
Route::get('/user/{id}', 'UserController@show');
```

> MarwaPHP uses auto-resolving controllers from the `App\Controller` namespace.

---

## 🔁 Route Parameters

### Required Parameter:
```php
Route::get('/post/{id}', 'PostController@show');
```

### Optional Parameter:
```php
Route::get('/post/{id?}', function($id = null) {
    return "Post ID: " . $id;
});
```

---

## 🧱 Named Routes

```php
Route::get('/dashboard', 'DashboardController@index')->name('dashboard');
```

In Twig:
```twig
<a href="{{ route('dashboard') }}">Go to Dashboard</a>
```

---

## 🧩 Middleware

Add route-specific middleware:

```php
Route::get('/admin', 'AdminController@index')->middleware('auth');
```

Define your middleware in `App\Middleware`.

---

## 👥 Grouped Routes

```php
Route::group(['prefix' => 'admin', 'middleware' => 'auth'], function() {
    Route::get('/dashboard', 'AdminController@dashboard');
    Route::get('/users', 'AdminController@users');
});
```

---

## 📚 Resource Routes

Automatically create CRUD routes for a controller:

```php
Route::resource('products', 'ProductController');
```

Generates routes like:
- `GET /products` → index
- `GET /products/create` → create
- `POST /products` → store
- `GET /products/{id}` → show
- `GET /products/{id}/edit` → edit
- `PUT /products/{id}` → update
- `DELETE /products/{id}` → destroy

---

## 🔄 Redirect Routes

```php
Route::redirect('/old-url', '/new-url', 301);
```

---

## ✅ Summary

- All routes live in `routes/web.php`
- Supports closures, controllers, middleware, grouping, naming
- Clean and Laravel-inspired

For advanced route handling, check the [Controller Example](Controller-Example) page.