
# 🌐 Routing Overview – MarwaPHP

Routing is a fundamental part of MarwaPHP. It defines how your application responds to HTTP requests and maps them to specific controllers or closures. MarwaPHP supports modern PHP callable syntax using `Class::method` format for better IDE support and cleaner code.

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

MarwaPHP uses modern callable syntax for controller methods:

```php
Route::get('/test', 'App\TestController::index');
Route::post('/submit', 'App\FormController::submit');
Route::get('/user/{id}', 'App\UserController::show');
```

> You must use fully qualified class names (FQCN) like `App\TestController`.

---

## 🔁 Route Parameters

### Required Parameter:
```php
Route::get('/post/{id}', 'App\PostController::show');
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
Route::get('/dashboard', 'App\DashboardController::index')->name('dashboard');
```

In Twig:
```twig
<a href="{{ route('dashboard') }}">Dashboard</a>
```

---

## 🧩 Middleware

Add middleware directly on the route:

```php
Route::get('/admin', 'App\AdminController::index')->middleware('auth');
```

---

## 👥 Grouped Routes

```php
Route::group(['prefix' => 'admin', 'middleware' => 'auth'], function() {
    Route::get('/dashboard', 'App\AdminController::dashboard');
    Route::get('/users', 'App\AdminController::users');
});
```

---

## 📚 Resource Routes

```php
Route::resource('products', 'App\ProductController');
```

Creates:
- GET `/products` → index
- GET `/products/create` → create
- POST `/products` → store
- GET `/products/{id}` → show
- GET `/products/{id}/edit` → edit
- PUT `/products/{id}` → update
- DELETE `/products/{id}` → destroy

---

## 🔄 Redirect Routes

```php
Route::redirect('/old', '/new', 301);
```

---

## ✅ Summary

- All routes are declared in `routes/web.php`
- MarwaPHP uses `Class::method` syntax (e.g., `'App\TestController::index'`)
- Supports route grouping, middleware, parameters, naming, and resource routes

See the [Controller Example](Controller-Example) for implementation details.