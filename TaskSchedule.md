
# ⏰ Task Scheduling – MarwaPHP

MarwaPHP includes a flexible and developer-friendly **Task Scheduler** that allows you to define scheduled jobs using expressive syntax. It's ideal for cron-like tasks, periodic jobs, and automation flows.

---

## 🧱 How It Works

Instead of writing raw cron jobs, you define your scheduled logic in PHP, and MarwaPHP runs them on a single cron entry (`* * * * *`).

---

## 📁 Default Directory

```
app/Tasks/
```

Create a class for each scheduled job.

---

## 🧪 Example: Create Task

### File: `app/Tasks/CleanUpTask.php`

```php
namespace App\Tasks;

use Marwa\MVC\Task\Task;

class CleanUpTask extends Task
{
    public function handle()
    {
        logger('Cleaning up logs at: ' . date('Y-m-d H:i:s'));
        // your logic here
    }
}
```

---

## 🛠 Register Tasks

### File: `bootstrap/tasks.php`

```php
$schedule->job(App\Tasks\CleanUpTask::class)->everyMinute();
$schedule->job(App\Tasks\CleanUpTask::class)->dailyAt('02:00');
```

---

## 🧭 Scheduler Methods

| Method                   | Description                           |
|--------------------------|---------------------------------------|
| `->everyMinute()`        | Run every minute                      |
| `->hourly()`             | Run hourly                            |
| `->daily()`              | Run once daily                        |
| `->dailyAt('14:00')`     | Run daily at specified time           |
| `->weekly()`             | Run once a week                       |
| `->monthly()`            | Run once a month                      |
| `->cron('* * * * *')`    | Custom cron expression                |
| `->withoutOverlapping()`| Prevents task overlap                 |

---

## 🔁 Run Scheduler (Cron Job)

Create a cron entry to run every minute:

```bash
* * * * * php /path/to/artisan schedule:run >> /dev/null 2>&1
```

---

## 📜 Command: schedule:run

This command checks `bootstrap/tasks.php` and runs due jobs.

You can run manually:

```bash
php artisan schedule:run
```

---

## ✅ Tips

- Define small, focused classes in `app/Tasks/`
- Register them in `bootstrap/tasks.php`
- Use `logger()` or `mail()` inside `handle()` for result tracking
- Always test with `php artisan schedule:run`

---

## 🔐 Securing Scheduled Jobs

For sensitive tasks, combine with role-based policies or job-specific middleware (e.g., locking files, Redis locks).

---

## ✅ Summary

- Define task classes in `app/Tasks/`
- Register using `$schedule->job(...)` in `bootstrap/tasks.php`
- Use expressive timing (`dailyAt`, `weekly`, `cron`)
- Single cron entry for all jobs
- Built-in `schedule:run` command

Explore next: [Events](Events) | [Queue](Queue)
