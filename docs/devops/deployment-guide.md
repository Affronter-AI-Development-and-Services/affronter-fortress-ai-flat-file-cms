# 🐳 DevOps & Deployment Guide

Affronter Fortress AI Flat File CMS is highly portable and runs smoothly across any modern PHP 8.2+ environment.

---

## Supported Hosting Environments

### 1. Docker & Alpine Containers
```dockerfile
FROM php:8.2-fpm-alpine
RUN docker-php-ext-install opcache
COPY . /var/www/html
RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/content
USER www-data
```

### 2. VPS & Dedicated Servers (Nginx + PHP-FPM)
- Fast execution with direct unix socket communication.
- Storage and content directories located outside the web document root where possible.

### 3. Shared Hosting (Apache / LiteSpeed)
- Out-of-the-box support via `.htaccess` URL rewrites.
- Requires only PHP 8.2+ and standard file permissions (`0755` for directories, `0644` for files).

### 4. Kubernetes & Container Clusters
- Stateless application pods mounted to shared ReadWriteMany (RWX) storage volumes for `/content` and `/storage`.
