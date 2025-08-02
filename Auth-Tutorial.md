
# 🔐 Authentication Tutorial – MarwaPHP

MarwaPHP provides a flexible and secure foundation for implementing user authentication. This guide walks you through a complete login system, including registration, password hashing, email verification, and user sessions.

---

## 🧩 Prerequisites

- A `users` table in your database
- `User` model created under `App\Model\User`
- Session and CSRF middleware enabled
- Mail configuration set in `.env`

---

## 🧾 1. Create User Model

```php
namespace App\Model;

use Marwa\MVC\DB\Model;

class User extends Model
{
    protected $table = 'users';
    protected $fillable = ['name', 'email', 'password', 'is_verified'];
}
```

---

## 🛠 2. Register Route & Controller

```php
Route::get('/register', 'AuthController::showRegister');
Route::post('/register', 'AuthController::register');
```

```php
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
        'email' => input('email'),
        'password' => password_hash(input('password'), PASSWORD_BCRYPT),
        'is_verified' => 0
    ]);

    event('user.registered', ['user' => $user]);

    return redirect('/login');
}
```

---

## 📩 3. Email Verification via Event

```php
on('user.registered', [App\Listeners\SendVerificationEmail::class, 'handle']);
```

**SendVerificationEmail Listener:**

```php
public function handle($payload)
{
    $user = $payload['user'];
    $token = sha1($user->email . time());

    // Store token in DB or cache, then email
    mail($user->email, "Verify Your Email", "Click here: " . url('verify/' . $token));
}
```

---

## 🔐 4. Login Logic

```php
Route::get('/login', 'AuthController::showLogin');
Route::post('/login', 'AuthController::login');
```

```php
public function login()
{
    $user = User::where('email', input('email'))->first();

    if ($user && password_verify(input('password'), $user->password)) {
        if ($user->is_verified) {
            session('user_id', $user->id);
            return redirect('/dashboard');
        } else {
            return redirect('/login')->with('error', 'Please verify your email.');
        }
    }

    return redirect('/login')->with('error', 'Invalid credentials');
}
```

---

## 🧾 5. Middleware for Auth Pages

```php
// bootstrap/middleware.php
$router->middleware('auth', function($request, $next) {
    if (!session('user_id')) {
        return redirect('/login');
    }
    return $next($request);
});
```

```php
Route::get('/dashboard', 'DashboardController::index')->middleware('auth');
```

---

## 🧳 6. Logout

```php
Route::get('/logout', function() {
    session_destroy();
    return redirect('/login');
});
```

---

## ✅ Summary

- User registration with password encryption
- Email verification using events
- Secure login with session-based middleware
- Easy logout and dashboard access
- Ready for extension with OAuth or JWT

You can now build profile pages, password resets, and social login flows. See also: [Session Management](wiki_Session.md)
