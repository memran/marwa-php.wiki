
# 📬 Queue System – MarwaPHP

MarwaPHP offers a lightweight and flexible Queue system for deferring time-consuming tasks like email, notifications, file processing, and more.

---

## 🚀 Why Use Queues?

- Improves response time by offloading work
- Enables retry mechanisms
- Supports asynchronous job handling
- Integrates with Redis, database, Kafka, and others

---

## 🧱 How It Works

1. Define your job class in `app/Jobs/`
2. Push job to queue using `dispatch()`
3. Run worker to process queue jobs

---

## 📁 Folder Structure

```
app/
├── Jobs/
│   └── SendEmailJob.php
```

---

## 🧪 Example: Create a Job

### File: `app/Jobs/SendEmailJob.php`

```php
namespace App\Jobs;

use Marwa\MVC\Queue\Job;

class SendEmailJob extends Job
{
    protected $email;

    public function __construct($email)
    {
        $this->email = $email;
    }

    public function handle()
    {
        mail($this->email, 'Welcome!', 'Thanks for registering.');
    }
}
```

---

## 🚚 Dispatching Jobs

Anywhere in your code:

```php
dispatch(new \App\Jobs\SendEmailJob('user@example.com'));
```

Or with delay:

```php
dispatch(new \App\Jobs\SendEmailJob('user@example.com'))->delay(10); // delay in seconds
```

---

## 🔧 Configuration (.env)

```env
QUEUE_CONNECTION=redis
QUEUE_NAME=default
```

Supported drivers: `sync`, `redis`, `database`, `kafka`

---

## 🧰 Queue Drivers

| Driver     | Description                      |
|------------|----------------------------------|
| `sync`     | Immediate execution (no queue)   |
| `redis`    | Stores queue in Redis            |
| `database` | Stores jobs in DB (table `jobs`) |
| `kafka`    | Kafka-based distributed queues   |

---

## ▶️ Running the Worker

```bash
php artisan queue:work
```

With custom queue name:

```bash
php artisan queue:work --queue=emails
```

To retry failed jobs:

```bash
php artisan queue:retry all
```

---

## ⛔ Failed Job Handling

Use a `try-catch` inside `handle()`:

```php
public function handle()
{
    try {
        // logic
    } catch (\Exception $e) {
        $this->fail($e->getMessage());
    }
}
```

---

## 💡 Helper Functions

| Function                  | Description                      |
|---------------------------|----------------------------------|
| `dispatch(Job)`           | Push job to queue                |
| `queue()->push(Job)`      | Manually push to queue           |
| `queue()->later(Job, 10)` | Push with delay (in seconds)     |
| `queue()->size()`         | Get number of jobs in queue      |

---

## 🛑 Terminating a Job

Inside your `Job` class:

```php
public function failed($error)
{
    logger('Job failed: ' . $error);
}
```

---

## ✅ Summary

- Define jobs in `app/Jobs/`
- Push with `dispatch()`
- Run using `queue:work`
- Use Redis, DB, Kafka, or sync
- Ideal for emails, async processing, 3rd party APIs

Explore next: [Task Scheduling](TaskSchedule) | [Events](Events)
