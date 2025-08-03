# 📁 Setting Permissions for the `storage/` Folder

The `storage/` directory is a **critical part** of your MarwaPHP application. It is used for caching, logs, sessions, compiled views, and more. Ensuring it is **writable by the web server** is essential for proper functionality.

---

## ✅ Why It Must Be Writable

MarwaPHP uses the `storage/` directory for:

- Log files (`storage/logs/`)
- Cache (`storage/cache/`)
- Session files (`storage/sessions/`)
- View compilation
- File uploads (if configured)

If this directory or its subfolders are not writable, your app may throw errors or silently fail to store data.

---

## 🔐 Correct Permissions (Linux/macOS)

### CLI Command

```bash
chmod -R 775 storage
chown -R www-data:www-data storage
```

> Replace `www-data` with your web server user (e.g., `nginx`, `apache`, or `_www` on macOS).

---

### Alternative: More Permissive (for development)

```bash
chmod -R 777 storage
```

⚠️ **Warning:** This is insecure for production environments and should only be used locally for testing.

---

## 🐳 Docker Setup

If using Docker, you can add the following to your `docker-compose.yml`:

```yaml
app:
  volumes:
    - ./:/var/www
  command: >
    sh -c "
      chown -R www-data:www-data /var/www/storage &&
      chmod -R 775 /var/www/storage &&
      php-fpm
    "
```

---

## 📌 .gitignore Setup

Your `storage/` folder should **not** be version-controlled, except for subfolders and `.gitignore` placeholders.

Add to your `.gitignore`:

```gitignore
/storage/*
!/storage/.gitignore
!/storage/logs/
/!storage/sessions/
```

---

## ✅ Summary

- Ensure `storage/` and all its subdirectories are **writable**.
- Use `775` permissions and assign ownership to your web server.
- Avoid setting `777` in production.
- When using Docker, manage permissions via entrypoint or container command.
