# 🧾 Console Application in MarwaPHP

MarwaPHP's CLI allows powerful input handling for interactive command-line tools. Below is a full list of input methods you can use in your `Command` class.

---

## 📦 Base Usage

All methods are used within a class extending:

```php
use Marwa\Console\Command;
```

---

## 1️⃣ `argument($key)`

Retrieve a CLI argument:

```php
public function handle()
{
    $name = $this->argument('name');
    $this->info("Hello, $name!");
}
```

**Usage:**

```bash
php marwa greet John
```

---

## 2️⃣ `option($key)`

Access options passed with `--` prefix:

```php
public function handle()
{
    $force = $this->option('force');
    if ($force) {
        $this->info("Force mode enabled");
    }
}
```

**Usage:**

```bash
php marwa deploy --force
```

---

## 3️⃣ `ask($question)`

Ask a basic question:

```php
$email = $this->ask("Enter your email");
```

---

## 4️⃣ `secret($question)`

Ask a hidden input (e.g., passwords):

```php
$password = $this->secret("Enter your password");
```

---

## 5️⃣ `confirm($question)`

Yes/No confirmation:

```php
if ($this->confirm("Proceed?")) {
    // yes
}
```

---

## 6️⃣ `choice($question, array $choices, $default = null)`

Multiple-choice selection:

```php
$role = $this->choice("Select role", ['Admin', 'Editor', 'Viewer'], 0);
```

---

## 🧪 Full Command Example

```php
class RegisterUser extends Command
{
    protected $name = 'register:user';
    protected $description = 'Register a new user via CLI';

    public function handle()
    {
        $name = $this->ask("Enter your name");
        $email = $this->ask("Enter your email");
        $password = $this->secret("Enter password");
        $role = $this->choice("Choose role", ['admin', 'user'], 1);

        if ($this->confirm("Do you want to save?")) {
            // Save logic
            $this->info("User $name registered as $role");
        } else {
            $this->warn("Registration cancelled.");
        }
    }
}
```

---

This example demonstrates the interactive power of MarwaPHP CLI. Combine arguments, options, and questions for full flexibility.
