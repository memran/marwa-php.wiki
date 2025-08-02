
# 🖼️ View Guide – MarwaPHP

MarwaPHP uses the **Twig** templating engine to render views, allowing you to write elegant, readable templates with powerful features like inheritance, loops, conditionals, filters, and custom extensions.

---

## 📁 View File Location

All view files are located in:

```
/resources/views/
```

Views use the `.twig` file extension, e.g. `welcome.twig`.

---

## 🚀 Returning a View

In a controller or route closure:

```php
return view('welcome');
```

This renders: `/resources/views/welcome.twig`

You can also pass data to the view:

```php
return view('profile', ['user' => $user]);
```

---

## 🧱 Template Inheritance

Define a base layout:

```twig
{# resources/views/layout.twig #}
<html>
  <head><title>{% block title %}App{% endblock %}</title></head>
  <body>
    <div class="container">
      {% block content %}{% endblock %}
    </div>
  </body>
</html>
```

Extend the layout:

```twig
{# resources/views/home.twig #}
{% extends "layout.twig" %}

{% block title %}Home Page{% endblock %}

{% block content %}
  <h1>Welcome {{ user.name }}!</h1>
{% endblock %}
```

---

## 🔁 Loops & Conditionals

```twig
<ul>
  {% for post in posts %}
    <li>{{ post.title }}</li>
  {% else %}
    <li>No posts available.</li>
  {% endfor %}
</ul>

{% if user %}
  Hello, {{ user.name }}
{% else %}
  Please login.
{% endif %}
```

---

## 🛠 Filters & Functions

Twig comes with many built-in filters:

```twig
{{ name|upper }}
{{ date|date("Y-m-d") }}
{{ description|length }}
```

---

## 🧩 Custom Functions

You can register your own Twig functions using service providers or bootstrap code:

```php
$twig->addFunction(new \Twig\TwigFunction('route', function($name) {
    return route($name);
}));
```

---

## 📦 View Helpers

Use built-in helpers:

- `view('file', [data])`
- `route('name')` inside Twig
- `url('path')` to generate full URLs

---

## 🔐 Escaping

All output is automatically escaped for security. Use `|raw` to bypass if needed (use with caution):

```twig
{{ html|raw }}
```

---

## 🧹 Clean Structure

Organize your views:

```
views/
├── layouts/
│   └── master.twig
├── partials/
│   └── navbar.twig
├── home.twig
└── dashboard.twig
```

Include partials:

```twig
{% include "partials/navbar.twig" %}
```

---

## ✅ Summary

- Views are stored in `/resources/views`
- Use Twig syntax for templating
- Supports layout inheritance, includes, filters
- Use `view()` helper to render from controllers

Next, explore [Routing Overview](Routing-Overview) or [Controller Example](Controller-Example) for complete flow.
