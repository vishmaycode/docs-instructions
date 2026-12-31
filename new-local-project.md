# Add a website on WEB (Debian VM)

Example: `wordgame.vishcodes.in`  
Run commands as `root` on `10.10.10.33` (`root@web`). Replace `wordgame` with the new lowercase project name each time. Use only letters, numbers and underscores.

## 1. Linux user, SSH/SFTP, and directories

```bash
adduser --disabled-password --gecos "" wordgame
passwd wordgame

mkdir -p /srv/www/wordgame/public /srv/www/wordgame/logs

usermod --home /srv/www/wordgame wordgame

chown -R wordgame:wordgame /srv/www/wordgame
chmod 750 /srv/www/wordgame /srv/www/wordgame/public /srv/www/wordgame/logs
setfacl -m u:www-data:--x /srv/www/wordgame
setfacl -m u:www-data:r-x /srv/www/wordgame/public
setfacl -d -m u:www-data:r-x /srv/www/wordgame/public

# Create the three log files. PHP-FPM writes as wordgame; Apache's root
# parent process opens its access/error log files on startup/reload.
touch /srv/www/wordgame/logs/access.log \
      /srv/www/wordgame/logs/error.log \
      /srv/www/wordgame/logs/php-error.log
chown wordgame:wordgame /srv/www/wordgame/logs/*.log
chmod 640 /srv/www/wordgame/logs/*.log
```

SSH and SFTP use this Linux account; no separate SFTP user is needed.

## 2. SMB share

Set the SMB password to the same password used with `passwd` above:

```bash
smbpasswd -a wordgame
smbpasswd -e wordgame
```

Append this share to `/etc/samba/smb.conf`:

```ini
[wordgame]
   path = /srv/www/wordgame
   browseable = yes
   read only = no
   valid users = wordgame
   force group = wordgame
   create mask = 0640
   directory mask = 0750
   hide unreadable = yes
```

Validate and restart Samba:

```bash
testparm -s
systemctl restart smbd
```

## 3. PHP-FPM pool

```bash
cat > /etc/php/8.4/fpm/pool.d/wordgame.conf <<'POOL'
[wordgame]
user = wordgame
group = wordgame
listen = /run/php/php8.4-fpm-wordgame.sock
listen.owner = www-data
listen.group = www-data
listen.mode = 0660
pm = ondemand
pm.max_children = 5
pm.process_idle_timeout = 10s
pm.max_requests = 500
clear_env = yes

; Keep PHP application/runtime errors outside the public document root.
php_admin_flag[log_errors] = on
php_admin_flag[display_errors] = off
php_admin_value[error_reporting] = E_ALL
php_admin_value[error_log] = /srv/www/wordgame/logs/php-error.log
POOL

php-fpm8.4 -t && systemctl reload php8.4-fpm
```

## 4. Database and project user

```bash
mariadb
```

At the MariaDB prompt, replace `PUT_GENERATED_PASSWORD_HERE` and run:

```sql
CREATE DATABASE wordgame_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wordgame'@'127.0.0.1' IDENTIFIED BY 'PUT_GENERATED_PASSWORD_HERE';
CREATE USER 'wordgame'@'localhost' IDENTIFIED BY 'PUT_GENERATED_PASSWORD_HERE';
GRANT ALL PRIVILEGES ON wordgame_db.* TO 'wordgame'@'127.0.0.1';
GRANT ALL PRIVILEGES ON wordgame_db.* TO 'wordgame'@'localhost';
EXIT;
```

Use host `127.0.0.1`, database `wordgame_db`, username `wordgame` in the application's DB configuration. The `localhost` account also enables phpMyAdmin login with the same credentials.

## 5. Apache virtual host

```bash
cat > /etc/apache2/sites-available/wordgame.vishcodes.in.conf <<'VHOST'
<VirtualHost *:80>
    ServerName wordgame.vishcodes.in
    DocumentRoot /srv/www/wordgame/public
    DirectoryIndex index.php index.html

    <Directory /srv/www/wordgame/public>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php/php8.4-fpm-wordgame.sock|fcgi://localhost"
    </FilesMatch>

    ErrorLog /srv/www/wordgame/logs/error.log
    CustomLog /srv/www/wordgame/logs/access.log combined
</VirtualHost>
VHOST

a2ensite wordgame.vishcodes.in.conf
apache2ctl configtest && systemctl reload apache2
```

## 6. Log rotation

Create `/etc/logrotate.d/wordgame` so the three project logs rotate daily, retain 14 rotations, and are compressed. The `su` directive lets logrotate safely manage files in the project-owned logs directory. Its post-rotation commands run as the invoking user (root), so Apache and PHP-FPM can be reloaded to reopen the logs.

```bash
cat > /etc/logrotate.d/wordgame <<'LOGROTATE'
/srv/www/wordgame/logs/access.log
/srv/www/wordgame/logs/error.log
/srv/www/wordgame/logs/php-error.log
{
    daily
    rotate 14
    missingok
    notifempty
    compress
    delaycompress
    dateext
    create 0640 wordgame wordgame
    su wordgame wordgame
    sharedscripts
    postrotate
        /usr/sbin/apachectl graceful >/dev/null 2>&1 || true
        /bin/systemctl reload php8.4-fpm >/dev/null 2>&1 || true
    endscript
}
LOGROTATE

chmod 0644 /etc/logrotate.d/wordgame
logrotate -d /etc/logrotate.d/wordgame
systemctl status logrotate.timer --no-pager
```

`logrotate -d` is a dry run; it checks the configuration without rotating files. Debian's logrotate timer normally runs rotation daily. Keep the project logs directory owned by `wordgame:wordgame` with mode `0750` so the PHP-FPM pool can write its PHP log.

## 7. Temporary page and local test

```bash
cat > /srv/www/wordgame/public/index.html <<'HTML'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Wordgame</title></head>
<body><h1>Wordgame virtual host works</h1></body>
</html>
HTML
chown wordgame:wordgame /srv/www/wordgame/public/index.html
chmod 644 /srv/www/wordgame/public/index.html

curl -i -H 'Host: wordgame.vishcodes.in' http://127.0.0.1/
```

Expect `HTTP/1.1 200 OK` and the Wordgame test page.

## 8. Nginx Proxy Manager (NPM)

In NPM → Hosts → Proxy Hosts → Add Proxy Host:

- Domain: `wordgame.vishcodes.in`
- Scheme: `http`
- Forward IP: `10.10.10.33`
- Forward port: `80`
- Websockets: Off unless the application needs them
- SSL: select the existing `*.vishcodes.in` certificate and enable **Force SSL**

The existing Pi-hole wildcard DNS record already sends `*.vishcodes.in` to NPM, so no per-site Pi-hole record is normally needed.

Test: `https://wordgame.vishcodes.in`.

## Notes

- Deploy the repository into `/srv/www/wordgame`; its web root must be `/srv/www/wordgame/public`. Keep `.git` outside `public`.
- Keep logs in `/srv/www/wordgame/logs` (a sibling of `public`), never inside the document root. `access.log` and `error.log` are Apache virtual-host logs; `php-error.log` is the PHP-FPM pool's PHP error log.
- Use the `wordgame` database account in phpMyAdmin to manage `wordgame_db`; do not use MariaDB root for the application.
- Do not expose MariaDB port `3306` publicly. Add remote database access only when a specific homelab service needs it, with restricted firewall rules and a dedicated account.
- Enable Websockets in the NPM host only if the application needs them.
