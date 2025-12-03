### Intro
Put all the following files in the same directory: matomo/docker-compose.yml, matomo/.env, matomo/matomo.conf
### docker-compose.yml

```yml
services:
  db:
    image: mariadb:lts
    container_name: ${MATOMO_DB_CONTAINER_NAME}
    command: --max-allowed-packet=64MB
    restart: unless-stopped
    volumes:
      - db:/var/lib/mysql:Z
    environment:
      - MARIADB_AUTO_UPGRADE=${MARIADB_AUTO_UPGRADE}
      - MARIADB_DISABLE_UPGRADE_BACKUP=${MARIADB_DISABLE_UPGRADE_BACKUP}
      - MARIADB_INITDB_SKIP_TZINFO=${MARIADB_INITDB_SKIP_TZINFO}
      - MARIADB_PASSWORD=${MATOMO_PASSWORD}
      - MARIADB_ROOT_PASSWORD=${MARIADB_ROOT_PASSWORD}
      - MARIADB_DATABASE=${MATOMO_DATABASE_NAME}
      - MARIADB_USER=${MATOMO_DB_USER}

    networks:
      - matomo
  app:
    image: matomo:fpm-alpine
    container_name: ${MATOMO_CONTAINER_NAME}
    restart: unless-stopped
    depends_on:
      - db
    volumes:
      - ./mounts/config:/var/www/html/config:z
      - ./mounts/logs:/var/www/html/logs:z
      - matomo:/var/www/html:z
    environment:
      - MATOMO_DATABASE_ADAPTER=mysql
      - MATOMO_DATABASE_DBNAME=${MATOMO_DATABASE_NAME}
      - MATOMO_DATABASE_HOST=${MATOMO_DB_CONTAINER_NAME}
      - MATOMO_DATABASE_PASSWORD=${MATOMO_PASSWORD}
      - MATOMO_DATABASE_TABLES_PREFIX=matomo_
      - MATOMO_DATABASE_USERNAME=${MATOMO_DB_USER}
      - PHP_MEMORY_LIMIT=2048M
    networks:
      - matomo

  web:
    image: nginx:alpine-slim
    container_name: ${MATOMO_NGINX__CONTAINER_NAME}
    restart: unless-stopped
    depends_on:
      - app
    volumes:
      - matomo:/var/www/html:z,ro
      # see https://github.com/matomo-org/matomo-nginx
      - ./matomo.conf:/etc/nginx/conf.d/default.conf:z,ro
    ports:
      - 8775:80
    networks:
      - matomo

volumes:
  db:
    name: matomo-db
  matomo:
    name: matomo-web

networks:
  matomo:
    name: matomo

```
---
### .env

```env
MARIADB_AUTO_UPGRADE=1
MARIADB_INITDB_SKIP_TZINFO=1
MARIADB_DISABLE_UPGRADE_BACKUP=1

MATOMO_DATABASE_NAME=matomo
MATOMO_DB_USER=matomo
MATOMO_PASSWORD=YourPassword@!
MARIADB_ROOT_PASSWORD=AnotherPassword@

# Containers name
MATOMO_DB_CONTAINER_NAME=matomo-db
MATOMO_CONTAINER_NAME=matomo-app
MATOMO_NGINX__CONTAINER_NAME=matomo-web
```
---
### matomo.conf

```nginx
resolver 127.0.0.11 valid=2s;
upstream php-handler {
	zone backends 64k;
	server app:9000 resolve;
}

server {
	listen [::]:80; # remove this if you don't want Matomo to be reachable from IPv6
	listen 80;

	add_header Referrer-Policy origin always; # make sure outgoing links don't show the URL to the Matomo instance
	add_header X-Content-Type-Options "nosniff" always;
	add_header X-XSS-Protection "1; mode=block" always;

	root /var/www/html;

	index index.php;

	## only allow accessing the following php files
	location ~ ^/(index|matomo|piwik|js/index|plugins/HeatmapSessionRecording/configs)\.php$ {
		include fastcgi_params; # if your Nginx setup doesn't come with a default fastcgi-php config, you can fetch it from https://github.com/nginx/nginx/blob/master/conf/fastcgi.conf
		try_files $fastcgi_script_name =404; # protects against CVE-2019-11043. If this line is already included in your snippets/fastcgi-php.conf you can comment it here.
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		fastcgi_param PATH_INFO $fastcgi_path_info;
		fastcgi_param HTTP_PROXY ""; # prohibit httpoxy: https://httpoxy.org/
		fastcgi_pass php-handler;
	}

	## deny access to all other .php files
	location ~* ^.+\.php$ {
		deny all;
		return 403;
	}

	## serve all other files normally
	location / {
		try_files $uri $uri/ =404;
	}

	## disable all access to the following directories
	location ~ ^/(config|tmp|core|lang) {
		deny all;
		return 403; # replace with 404 to not show these directories exist
	}

	location ~ /\.ht {
		deny all;
		return 403;
	}

	location ~ js/container_.*_preview\.js$ {
		expires off;
		add_header Cache-Control 'private, no-cache, no-store';
	}

	location ~ \.(gif|ico|jpg|png|svg|js|css|htm|html|mp3|mp4|wav|ogg|avi|ttf|eot|woff|woff2)$ {
		allow all;
		## Cache images,CSS,JS and webfonts for an hour
		## Increasing the duration may improve the load-time, but may cause old files to show after an Matomo upgrade
		expires 1h;
		add_header Pragma public;
		add_header Cache-Control "public";
	}

	location ~ ^/(libs|vendor|plugins|misc|node_modules) {
		deny all;
		return 403;
	}

	## properly display textfiles in root directory
	location ~/(.*\.md|LEGALNOTICE|LICENSE) {
		default_type text/plain;
	}
}
# vim: filetype=nginx
```
  