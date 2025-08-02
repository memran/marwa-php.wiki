
# 🎯 Events – MarwaPHP

MarwaPHP supports an **Event Dispatcher** system that enables your application to fire, listen for, and respond to events throughout your codebase. This allows for a decoupled and modular architecture, especially useful in large applications.

---

## 🚀 Why Use Events?

- Separate concerns by decoupling logic
- Easily attach logging, notifications, or side-effects
- Promote scalability and flexibility

---

## 📁 Directory Structure

You can organize your events and listeners like:

```
/app/Events/
/app/Listeners/
```

---

## 🧨 Firing Events

You can trigger an event anywhere in your code:

```php
event('user.registered', ['user' => $user]);
```

This will dispatch the `user.registered` event to any registered listeners.

---

## 👂 Listening to Events

Register a listener for an event:

```php
on('user.registered', function($payload) {
    $user = $payload['user'];
    logger("User registered: {$user->email}");
});
```

Or using a class-based listener:

```php
on('user.registered', [App\Listeners\SendWelcomeEmail::class, 'handle']);
```

---

## 🧠 Listener Example

```php
namespace App\Listeners;

class SendWelcomeEmail
{
    public function handle($payload)
    {
        $user = $payload['user'];
        // Send email logic here
    }
}
```

---

## 📜 Registering Listeners

You can register event listeners in:

```
bootstrap/events.php
```

Example:

```php
on('user.registered', [App\Listeners\SendWelcomeEmail::class, 'handle']);
on('post.created', function($data) {
    logger("Post created: " . $data['title']);
});
```

---

## 🧪 Dispatch With Event Object

You can also dispatch a full object-based event:

```php
class UserRegisteredEvent
{
    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }
}
```

Dispatch:

```php
event(new UserRegisteredEvent($user));
```

---

## ⚙️ Queued Listeners (Optional)

Listeners can be queued using the built-in queue system if desired (see [Queue](Queue)):

```php
on('order.placed', [App\Listeners\SendInvoice::class, 'handle'], true); // true = queue it
```

---

## ✅ Summary

- Fire events with `event('name', payload)`
- Listen with `on('name', callback)`
- Support class-based or closure listeners
- Optional queued listeners
- Register globally in `bootstrap/events.php`

This keeps your app clean and reactive to changes without coupling business logic.

Next: Explore [Queue System](Queue) or [Task Scheduling](TaskSchedule).
