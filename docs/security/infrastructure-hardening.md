# 🌐 Infrastructure Hardening & Server Directives

Hardening specifications for hosting servers running Apache, Nginx, or Docker:

---

## Recommended HTTP Security Headers
```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'; img-src 'self' data: https://img.shields.io; style-src 'self' 'unsafe-inline'; font-src 'self'; object-src 'none'; base-uri 'self';
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

## Web Server Directives

### Nginx Configuration
```nginx
location /content {
    deny all;
    return 404;
}

location /storage {
    deny all;
    return 404;
}

location ~ /\. {
    deny all;
}
```

### Apache `.htaccess` Hardening
```apache
RewriteEngine On
RewriteRule ^(content|storage|config|tests|vendor) - [F,L]
Options -Indexes -ExecCGI
ServerSignature Off
```
