
# 🖼️ Twig Templating – MarwaPHP

MarwaPHP integrates the powerful [Twig](https://twig.symfony.com/) templating engine with additional built-in features and extensions to provide a clean, efficient, and elegant view layer for your application.

---

## 🚀 Why Twig?

- Secure: auto-escaping by default
- Fast: compiled templates
- Clean: separates logic from presentation
- Extensible: add your own filters/functions

---

## 📁 Views Folder

Your `.twig` files live in:

```
/resources/views/
```

---

## 🧰 Basic Usage

```twig
<h1>Hello, {{ name }}</h1>
```

Render from controller:

```php
return view('home', ['name' => 'Emran']);
```

---

## 📦 View Folder Structure Example

```
resources/views/
├── layout.twig
├── home.twig
└── auth/
    ├── login.twig
    └── register.twig
```

---

## 📚 Template Inheritance

### layout.twig

```twig
<!DOCTYPE html>
<html>
<head>
  <title>{% block title %}My App{% endblock %}</title>
</head>
<body>
  <header>{% block header %}{% endblock %}</header>
  <main>{% block content %}{% endblock %}</main>
</body>
</html>
```

### home.twig

```twig
{% extends "layout.twig" %}

{% block title %}Home{% endblock %}

{% block content %}
  <h2>Welcome, {{ name }}!</h2>
{% endblock %}
```

---

## 🔐 CSRF Token

```twig
<form method="POST" action="/login">
  <input type="hidden" name="_token" value="{{ csrf_token() }}">
</form>
```

---

## 🌐 URL & Asset Helpers

```twig
<a href="{{ url('login') }}">Login</a>
<link href="{{ asset('css/app.css') }}" rel="stylesheet">
```

---

## 🧩 Flash Messages

```twig
{% if session.has('success') %}
  <div class="alert">{{ session.get('success') }}</div>
{% endif %}
```

---

## 🧪 Control Structures

```twig
{% if user %}
  Hello {{ user.name }}
{% else %}
  Please log in.
{% endif %}

{% for item in items %}
  <li>{{ item }}</li>
{% endfor %}
```

---

## 🛠 MarwaPHP Custom Extensions

### `csrf_token()`

Returns current CSRF token string.

### `url(path)`

Generates full app URL.

### `asset(path)`

Returns asset URL from `/public`.

### `session.get('key')`, `session.has('key')`

Access session inside views.

---

## 🧬 Custom Twig Filters

You can define your own Twig filters in a service provider or bootstrap file:

```php
$twig->addFilter(new \Twig\TwigFilter('reverse', function ($str) {
    return strrev($str);
}));
```

Then use in `.twig`:

```twig
{{ 'hello'|reverse }}
```

---

## ✅ Summary

- Clean MVC-friendly templating with Twig
- Built-in functions: `csrf_token`, `asset`, `url`, `session`
- Secure, extendable, and fast
- Supports inheritance, logic blocks, and includes

Explore next: [Routing](Routing Overview) | [Authentication](Authentication)
