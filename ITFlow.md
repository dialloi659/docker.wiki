## .env

```env
ITFLOW_NAME=ITFlow
ITFLOW_URL=itflow.domain.com
ITFLOW_PORT=8080
ITFLOW_REPO=github.com/itflow-org/itflow
ITFLOW_REPO_BRANCH=master
ITFLOW_LOG_LEVEL=info
ITFLOW_DB_HOST=itflow-db
ITFLOW_DB_PASS=12345Paswword

# DATABASE

MARIADB_RANDOM_ROOT_PASSWORD=false
MARIADB_DATABASE=itflow
MARIADB_USER=sssflm89
```
---

## docker-compose.yml

```yml
services:
  itflow:
    platform: linux/amd64
    hostname: itflow
    container_name: itflow
    image: itfloworg/itflow
    restart: unless-stopped
    depends_on: 
      - itflow-db
    networks:
      - itflow
    ports:
      - "8777:8443"
    volumes:
      - itflow:/var/www/html

  itflow-db:
    container_name: itflow-db
    image: mariadb:10.6.11
    restart: unless-stopped
    networks:
      - itflow
    environment:
      - MARIADB_RANDOM_ROOT_PASSWORD=${MARIADB_RANDOM_ROOT_PASSWORD}
      - MARIADB_DATABASE=${MARIADB_DATABASE}
      - MARIADB_USER=${MARIADB_USER}
      - MARIADB_PASSWORD=${ITFLOW_DB_PASS}
    volumes:
      - itflow-db:/var/lib/mysql

volumes:
  itflow:
    name: itflow-web
  itflow-db:
    name: itflow-db

networks:
  itflow:
    name: itflow
    external: false
```