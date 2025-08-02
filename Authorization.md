
# 🛡️ Authorization (Roles & Policy) – MarwaPHP

MarwaPHP supports simple and extendable role and policy-based access control. You can define roles and restrict access to specific routes or actions based on user roles or abilities.

---

## 📁 Folder Structure

```
app/
├── Policies/
│   └── UserPolicy.php
├── Model/
│   └── User.php
```

---

## 👤 User Model with Role

```php
namespace App\Model;

use Marwa\MVC\DB\Model;

class User extends Model
{
    protected $fillable = ['name', 'email', 'password', 'role'];

    public function isAdmin()
    {
        return $this->role === 'admin';
    }

    public function hasRole($role)
    {
        return $this->role === $role;
    }
}
```

---

## 🧑‍⚖️ Creating a Policy

```php
namespace App\Policies;

class UserPolicy
{
    public function delete($authUser, $targetUser)
    {
        return $authUser->role === 'admin';
    }

    public function update($authUser, $targetUser)
    {
        return $authUser->id === $targetUser->id || $authUser->role === 'admin';
    }
}
```

---

## 🧩 Register Policies

In `bootstrap/policies.php`:

```php
use App\Policies\UserPolicy;

Gate::define('user.delete', [UserPolicy::class, 'delete']);
Gate::define('user.update', [UserPolicy::class, 'update']);
```

---

## 🛠 Using Authorization in Controller

```php
use App\Model\User;

public function destroy($id)
{
    $target = User::find($id);

    if (!can('user.delete', $target)) {
        abort(403);
    }

    $target->delete();
    return redirect('/users');
}
```

Or use ability shortcuts:

```php
if (auth()->user()->cannot('user.update', $target)) {
    abort(403);
}
```

---

## 🔐 Middleware for Role-Based Access

```php
$router->middleware('admin', function ($request, $next) {
    if (!auth()->check() || !auth()->user()->isAdmin()) {
        abort(403);
    }
    return $next($request);
});
```

Apply middleware:

```php
Route::get('/admin', 'AdminController::index')->middleware('admin');
```

---

## 🧪 Route Protection with Roles

```php
Route::group(['middleware' => 'admin'], function () {
    Route::get('/users', 'AdminController::users');
});
```

---

## 🧰 Helper Functions

| Function                        | Description                                  |
|--------------------------------|----------------------------------------------|
| `auth()->user()->isAdmin()`    | Check if current user is admin               |
| `auth()->user()->hasRole('x')` | Check if user has a specific role            |
| `can('ability', target)`       | Check if current user can perform action     |
| `Gate::define()`               | Register a policy/ability                    |
| `abort(403)`                   | Deny access with Forbidden error             |

---

## ✅ Summary

- Define roles on user model (`admin`, `editor`, etc.)
- Use policies to manage complex authorization logic
- Protect routes using middleware or controller checks
- Extendable for permissions, scopes, or groups

Explore next: [Session Management](Session) or [Authentication](Authentication)
