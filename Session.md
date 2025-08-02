
# 🗂️ Session Management – MarwaPHP

MarwaPHP provides a robust and flexible session management system out of the box. You can store, retrieve, delete, and flash session data easily using helper functions.

---

## 🚀 Getting Started

Session is automatically started with the application. No need for manual initialization.

---

## 📁 Session Configuration

You can configure session settings in your `.env` file:

```env
SESSION_DRIVER=file
SESSION_LIFETIME=120
SESSION_PATH=/tmp/marwa_sessions
```

Supported drivers: `file`, `database`, `redis`

---

## 🧰 Basic Usage

### 🔹 Set a Session Value

```php
session('user_id', 123);
```

### 🔹 Get a Session Value

```php
$userId = session('user_id');
```

### 🔹 Check If Key Exists

```php
if (session()->has('user_id')) {
    // do something
}
```

### 🔹 Remove a Session Key

```php
session()->remove('user_id');
```

### 🔹 Destroy Session

```php
session_destroy(); // logs out user and clears all session data
```

---

## 🌟 Flash Data (Temporary)

Flash data is stored for one request only (e.g., success messages).

### 🔹 Set Flash Message

```php
session()->flash('success', 'User created successfully!');
```

### 🔹 Get Flash Message (View)

```twig
{% if session.has('success') %}
  <div class="alert">{{ session.get('success') }}</div>
{% endif %}
```

---

## 🧪 Session Methods Reference

| Method                    | Description                                         |
|--------------------------|-----------------------------------------------------|
| `session($key, $value)`  | Get or set session key                              |
| `session()->get($key)`   | Get session value                                   |
| `session()->set($key, $value)` | Set session value                         |
| `session()->has($key)`   | Check if session key exists                         |
| `session()->remove($key)`| Remove session key                                  |
| `session()->clear()`     | Clear all session data                              |
| `session()->flash($key, $value)` | Store flash data                        |
| `session()->pull($key)`  | Get and remove a session key                        |
| `session()->all()`       | Get all session data                                |
| `session()->id()`        | Get the current session ID                          |
| `session()->regenerate()`| Regenerate session ID                               |

---

## 🔐 Security Tips

- Always regenerate session ID after login
- Use HTTPS for secure cookie transport
- Set appropriate session lifetime

---

## ✅ Example: Login with Session

```php
public function login()
{
    $user = User::where('email', input('email'))->first();

    if ($user && password_verify(input('password'), $user->password)) {
        session()->regenerate();
        session('user_id', $user->id);
        session()->flash('success', 'Welcome back!');
        return redirect('/dashboard');
    }

    return redirect('/login')->with('error', 'Invalid credentials');
}
```

---

## 📚 Summary

- Use `session()` helper for easy access
- Supports flash data and persistent storage
- Drivers: file, database, redis
- Security via regeneration and middleware

Explore next: [Authentication](Authentication)
