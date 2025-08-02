
# 🧩 Controller Example – MarwaPHP

Controllers in MarwaPHP help organize your application logic. A controller handles incoming requests and returns a response — typically a view or a JSON payload.

---

## 📂 Controller Directory

Controllers live in the `app/Controller` namespace by default.

Example file: `app/Controller/PostController.php`

---

## 🛠 Creating a Controller

You can manually create a controller like this:

```php
namespace App\Controller;

use Marwa\MVC\Controller\Controller;

class PostController extends Controller
{
    public function index()
    {
        return view('posts/index.twig', ['posts' => ['One', 'Two']]);
    }

    public function show($id)
    {
        return "Showing post with ID: " . $id;
    }

    public function create()
    {
        return view('posts/create.twig');
    }

    public function store()
    {
        $title = input('title');
        // Save to database logic...
        return redirect('/posts');
    }
}
```

---

## 📌 Registering Controller Routes

In your `routes/web.php`:

```php
Route::get('/posts', 'App\PostController::index');
Route::get('/posts/create', 'App\PostController::create');
Route::post('/posts', 'App\PostController::store');
Route::get('/posts/{id}', 'App\PostController::show');
```

---

## 🧪 Return Types

Controllers can return:

- A view: `return view('welcome.twig');`
- A redirect: `return redirect('/dashboard');`
- JSON: `return response()->json(['status' => 'ok']);`
- Raw text: `return response('Hello');`

---

## ✅ Dependency Injection

You can use constructor injection or method injection:

```php
public function show(Request $request)
{
    $id = $request->get('id');
    return view('post/show.twig', compact('id'));
}
```

---

## 🔐 Controller Middleware

Apply middleware to a controller method:

```php
Route::get('/admin', 'App\AdminController::index')->middleware('auth');
```

---

## 🧼 Best Practices

- Use `Request` class for type-hinting.
- Separate business logic into Services.
- Use Twig templates to render views.
- Follow RESTful naming: index, show, create, store, edit, update, destroy.

---

## 🧭 Summary

MarwaPHP Controllers are:

- Simple to create and register
- Compatible with route parameters and middleware
- Flexible with view, redirect, and JSON response options
- Familiar if you’ve used Laravel or Symfony

Ready to build more? Explore [Model Example](Model-Example) next.
