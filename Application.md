# Application Class

The `Application` class in **MarwaPHP** is the heart of the framework. It acts as a service container, bootstrapper, and manager of core services.

---

## 📁 Namespace

```php
Marwa\Application\Application
```

---

## 🧠 Purpose

- Manages configuration, services, environment, and bootstrapping.
- Acts as the global dependency injection container.
- Orchestrates the request lifecycle and service providers.

---

## 🔓 Public Properties (Brief)

| Property     | Type     | Description |
|--------------|----------|-------------|
| `$basePath`  | string   | Base path of the application |
| `$config`    | Config   | Configuration handler |
| `$container` | Container | The IoC container |
| `$env`       | string   | Environment name (`local`, `prod`, etc.) |
| `$booted`    | bool     | Whether the app has booted |
| `$providers` | array    | List of service providers |

---

## 🔧 Public Methods (Brief & Examples)

### `__construct(string $basePath)`
Initialize the app with a given base path.

```php
$app = new Application(__DIR__);
```

---

### `run()`
Boot the app and begin handling requests.

```php
$app->run();
```

---

### `basePath(string $path = '') : string`
Returns base path or appended subpath.

```php
$app->basePath('storage'); // /var/www/storage
```

---

### `configPath()`
Get full path to config directory.

---

### `storagePath()`
Get path to storage directory.

---

### `envPath()`
Path to `.env` file.

---

### `registerProvider($provider)`
Register a service provider class.

```php
$app->registerProvider(MyServiceProvider::class);
```

---

### `registerCoreProviders()`
Load all core framework providers.

---

### `setEnv(string $env)`
Set app environment (`local`, `prod`, etc.)

```php
$app->setEnv('production');
```

---

### `getEnv() : string`
Get the current app environment.

---

### `isBooted() : bool`
Check if the app has already booted.

---

### `boot()`
Boot all service providers and prepare the container.

---

### `handleException(Throwable $e)`
Global exception handler.

---

### `terminate()`
Shutdown the app and cleanup.

---

## ✅ Usage Example

```php
use Marwa\Application\Application;

$app = new Application(__DIR__);
$app->run();
```

---

This class is the gateway to everything inside MarwaPHP. From service resolution to config access, routing to environment loading — `Application` manages it all.
