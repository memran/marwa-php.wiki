
# 🔐 Authentication System – MarwaPHP

MarwaPHP provides a flexible, session-based authentication system that you can fully customize. Here's a complete example with routes, controller, views, and utilities.

---

## 📁 Folder Structure

```
app/
├── Controllers/
│   └── AuthController.php
├── Model/
│   └── User.php
resources/views/
├── auth/
│   ├── login.twig
│   └── register.twig
```

---

## 👤 User Model

```php
namespace App\Model;

use Marwa\MVC\DB\Model;

class User extends Model
{
    protected $table = 'users';
    protected $fillable = ['name', 'email', 'password'];
}
```

---

## 🚏 Routes

```php
Route::get('/login', 'AuthController::showLogin')->name('login');
Route::post('/login', 'AuthController::login');
Route::get('/register', 'AuthController::showRegister');
Route::post('/register', 'AuthController::register');
Route::get('/logout', 'AuthController::logout');
```

---

## 🎮 AuthController

```php
namespace App\Controllers;

use App\Model\User;

class AuthController
{
    public function showLogin()
    {
        return view('auth/login');
    }

    public function login()
    {
        $user = User::where('email', input('email'))->first();

        if ($user && password_verify(input('password'), $user->password)) {
            session()->regenerate();
            session('user_id', $user->id);
            return redirect('/dashboard');
        }

        session()->flash('error', 'Invalid login.');
        return redirect('/login');
    }

    public function showRegister()
    {
        return view('auth/register');
    }

    public function register()
    {
        $this->validate(request(), [
            'email' => 'required|email|unique:users',
            'password' => 'required|min:6'
        ]);

        $user = User::create([
            'name' => input('name'),
            'email' => input('email'),
            'password' => password_hash(input('password'), PASSWORD_BCRYPT)
        ]);

        session()->flash('success', 'Registration successful. Please log in.');
        return redirect('/login');
    }

    public function logout()
    {
        session_destroy();
        return redirect('/login');
    }
}
```

---

## 🧪 View: `login.twig`

```twig
{% if session.has('error') %}
  <div>{{ session.get('error') }}</div>
{% endif %}

<form method="post" action="/login">
  <input name="email" type="email" placeholder="Email" required />
  <input name="password" type="password" placeholder="Password" required />
  <button type="submit">Login</button>
</form>
```

---

## 🧪 View: `register.twig`

```twig
<form method="post" action="/register">
  <input name="name" type="text" placeholder="Name" required />
  <input name="email" type="email" placeholder="Email" required />
  <input name="password" type="password" placeholder="Password" required />
  <button type="submit">Register</button>
</form>
```

---

## 🧰 Helper Functions

| Function               | Description                            |
|------------------------|----------------------------------------|
| `auth()`               | Returns current user (model instance)  |
| `auth()->check()`      | Returns true if user is logged in      |
| `auth()->user()`       | Returns authenticated user             |
| `session('key')`       | Get or set session key                 |
| `session()->regenerate()` | Prevent session fixation          |
| `redirect('url')`      | Redirect user                          |
| `view('name')`         | Render Twig view                       |

---

## 🧱 Middleware Auth (Optional)

```php
$router->middleware('auth', function ($request, $next) {
    if (!session('user_id')) {
        return redirect('/login');
    }
    return $next($request);
});
```

Apply to protected route:

```php
Route::get('/dashboard', 'DashboardController::index')->middleware('auth');
```

---

## ✅ Summary

- Secure authentication using hashed passwords and sessions
- Simple helpers for login, logout, and registration
- Fully extendable for email verification, roles, or JWT

Explore next: [Authorization (Roles & Policies)](Authorization)