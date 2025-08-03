# 🧾 Command Console (CLI) in MarwaPHP

MarwaPHP comes with a built-in **command-line interface (CLI)** to help you interact with your application through custom commands, scaffolding tools, migrations, queues, and more.

---

## 🚀 Running Console Commands

To use the CLI, run:

```bash
php marwa make:command
```

This will trigger the `ConsoleApplication` class found in:

```
Marwa\Console\ConsoleApplication
```

---

## 🔧 Key Functions & Description

| Function | Description |
|----------|-------------|
| `register(string $name, Command $command)` | Register a custom CLI command |
| `run()` | Run the application and parse command line input |
| `bootFromContainer(Application $app)` | Integrates the container into CLI environment |
| `addDefaultCommands()` | Register framework-specific commands |
| `add(Command $command)` | Add additional commands |

---

## 🛠 Built-in Commands

You can view all available commands by running:

```bash
php marwa list
```

Example output:

```bash
Available commands:
  make:controller   Create a new controller
  make:model        Create a new model
  make:migration    Create a new migration file
  migrate           Run database migrations
  db:seed           Seed the database
  cache:clear       Clear application cache
  queue:work        Process the next job in queue
```

---

## ✨ Creating Custom Commands

You can generate a new command with:

```bash
php marwa make:command HelloWorld
```

This will create a class in `app/Console/Commands/HelloWorld.php`.

Example:

```php
namespace App\Console\Commands;

use Marwa\Console\Command;

class HelloWorld extends Command
{
    protected $name = 'hello';
    protected $description = 'Display Hello World';

    public function handle()
    {
        $this->info('Hello World from MarwaPHP!');
    }
}
```

Then register it in a service provider or bootstrap file:

```php
$this->app->console()->register('hello', new HelloWorld());
```

---

## 🧪 Running the Command

```bash
php marwa hello
```

Output:

```
Hello World from MarwaPHP!
```

---

## ✅ Summary

- CLI enhances productivity for repetitive tasks
- Use `php marwa` to interact with CLI
- Create custom commands to automate workflows
- Integrate with queue, scheduler, and environment operations
