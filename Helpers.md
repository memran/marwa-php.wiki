
# 🧰 Helper Functions – MarwaPHP

MarwaPHP includes a collection of convenient **global helper functions** to speed up development. These helpers provide shortcuts for common tasks such as data retrieval, redirection, validation, configuration access, and more.

---

## 📂 Location

All helpers are autoloaded and globally available across your application. No need for importing namespaces.

---

## 🔧 Common Helpers

### 🔹 `view($name, $data = [])`

Renders a Twig view with data.

```php
return view('home', ['name' => 'Emran']);
```

---

### 🔹 `input($key, $default = null)`

Fetch input value from request (GET/POST).

```php
$name = input('name');
```

---

### 🔹 `redirect($url)`

Redirect to a URL.

```php
return redirect('/dashboard');
```

---

### 🔹 `config($key, $default = null)`

Access configuration values.

```php
$dbHost = config('database.host');
```

---

### 🔹 `env($key, $default = null)`

Access `.env` variables.

```php
$appName = env('APP_NAME', 'MarwaPHP');
```

---

### 🔹 `logger($message)`

Log a message to the system log.

```php
logger('User registered');
```

---

### 🔹 `session($key, $value = null)`

Get or set session data.

```php
session('user_id', 123);         // Set
$userId = session('user_id');    // Get
```

---

### 🔹 `route($name, $params = [])`

Generate a URL for a named route.

```php
$url = route('dashboard');
```

---

### 🔹 `url($path = '')`

Generate a full application URL.

```php
echo url('login');  // https://yourdomain.com/login
```

---

### 🔹 `csrf_token()`

Get the CSRF token string.

```twig
<input type="hidden" name="_token" value="{{ csrf_token() }}">
```

---

### 🔹 `asset($path)`

Get full URL to asset path (e.g., CSS, JS).

```twig
<link rel="stylesheet" href="{{ asset('css/app.css') }}">
```

---

### 🔹 `old($key, $default = null)`

Retrieve previously submitted input (after validation failure).

```twig
<input name="email" value="{{ old('email') }}">
```

---

### 🔹 `abort($code)`

Abort and show HTTP error code.

```php
abort(404);  // Show 404 page
```

---

## 📚 Summary

These helpers simplify development by reducing boilerplate. They follow Laravel-style conventions, so transitioning is easy for Laravel developers.

For custom helper usage, explore the source or extend with your own functions in `app/helpers.php`.