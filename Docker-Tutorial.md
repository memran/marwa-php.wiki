
# 🐳 Docker Setup – MarwaPHP

This tutorial walks you through setting up a **Dockerized development and production environment** for your MarwaPHP project using `docker-compose`. It includes:

- PHP & PHP-FPM
- Nginx
- MySQL
- Redis
- Kafka (optional)
- Python (optional)

---

## 🧱 Directory Structure

```
marwaphp/
├── docker/
│   ├── nginx/
│   │   └── default.conf
│   ├── php/
│   │   └── Dockerfile
│   └── docker-compose.yml
├── .env
├── public/
├── app/
└── ...
```

---

## 🐘 docker/php/Dockerfile

```Dockerfile
FROM php:8.2-fpm

RUN apt-get update && apt-get install -y \
    git unzip curl libzip-dev zip libonig-dev \
    libpq-dev libxml2-dev libcurl4-openssl-dev \
    libssl-dev && \
    docker-php-ext-install pdo pdo_mysql zip

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www
```

---

## 🌐 docker/nginx/default.conf

```nginx
server {
    listen 80;
    server_name localhost;

    root /var/www/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

---

## 🧩 docker/docker-compose.yml

```yaml
version: '3.8'

services:
  php:
    build: ./php
    volumes:
      - ../:/var/www
    depends_on:
      - mysql
    networks:
      - appnet

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ../:/var/www
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
    networks:
      - appnet

  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: marwa
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - appnet

  redis:
    image: redis:alpine
    networks:
      - appnet

  kafka:
    image: bitnami/kafka:latest
    environment:
      KAFKA_CFG_ZOOKEEPER_CONNECT: zookeeper:2181
    depends_on:
      - zookeeper
    networks:
      - appnet

  zookeeper:
    image: bitnami/zookeeper:latest
    networks:
      - appnet

  python:
    image: python:3.10
    volumes:
      - ../:/code
    working_dir: /code
    entrypoint: tail -f /dev/null
    networks:
      - appnet

volumes:
  db_data:

networks:
  appnet:
```

---

## 🚀 Launch Development Server

```bash
cd docker
docker-compose up -d --build
```

Your app will be available at: [http://localhost:8080](http://localhost:8080)

---

## 🔄 One-Line Launcher

Add to your `Makefile`:

```make
up:
	cd docker && docker-compose up -d --build
```

Now run:

```bash
make up
```

---

## 🔄 Updating MarwaPHP Codebase

Since the code is mounted via volume (`../:/var/www`), any updates to your code will reflect immediately inside the container. To update the framework itself:

```bash
composer update marwa/marwaphp
```

---

## 🧹 Cleanup

```bash
docker-compose down -v
```

---

## 🧪 Verify Services

```bash
docker ps        # check running containers
docker logs php  # check PHP logs
```

---

## ✅ Summary

- Fully isolated development & production environment
- Auto-rebuild with hot-reloading PHP code
- Support for MySQL, Redis, Kafka, Python
- Extensible and scalable via Docker Compose

Explore next: [Queue](Queue) | [TaskSchedule](TaskSchedule)
