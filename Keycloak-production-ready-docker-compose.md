## Docker Compose file (docker-compose.yml)

```yml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.1.2
    container_name: keycloak
    restart: unless-stopped
    command: ["start"]
    ports:
      - "127.0.0.1:${KC_HOSTNAME_PORT}:8080"
      - "127.0.0.1:${KC_MANAGEMENT_PORT}:9000"
    env_file:
      - .env
    environment:
      # jdbc:postgresql://<DB_USER>:<DB_PASSWORD>@<DB_CONTAINER_NAME>:<PORT>/<DB_NAME>
      # - KC_DB_URL=jdbc:postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${DB_CONTAINER_NAME}:5432/${POSTGRES_DB}
      - KC_DB_URL=jdbc:postgresql://${DB_CONTAINER_NAME}:5432/${POSTGRES_DB}
      - KC_DB_USERNAME=${POSTGRES_USER}
      - KC_DB_PASSWORD=${POSTGRES_PASSWORD}
    depends_on:
      - db
    networks:
      - keycloak

  db:
    image: postgres:17.2-alpine
    container_name: ${DB_CONTAINER_NAME}
    restart: unless-stopped
    ports:
      - "127.0.0.1:5888:5432"
    env_file:
      - .env
    volumes:
      - keycloak-db:/var/lib/postgresql/data
    networks:
      - keycloak

volumes:
  keycloak-db:
    name: keycloak-db

networks:
  keycloak:
    name: keycloack
    driver: bridge

```

---

## Environment file (.env)

```env
# Keycloak temporary Admin user Credentials to be changed
# KEYCLOAK_ADMIN=temp_user_to_define
# KEYCLOAK_ADMIN_PASSWORD=STRONG_Password_Here
KC_BOOTSTRAP_ADMIN_USERNAME=admin
KC_BOOTSTRAP_ADMIN_PASSWORD=admin

# Keycloak Configuration
KC_HOSTNAME=localhost # When using keycloack in local
KC_HOSTNAME_PORT=8086  # Force Keycloak to only use 8080
KC_MANAGEMENT_PORT=9100  # Restrict admin endpoints to the same port
KC_PROXY=edge  # Trust reverse proxy for SSL
KC_HTTP_ENABLED=true  # Allow HTTP (since reverse proxy handles SSL)
KC_HEALTH_ENABLED=true
KC_METRICS_ENABLED=true
KC_LOG_LEVEL=INFO
# KC_PROXY_HEADERS="xforwarded" # Use it only if keycloack is behind of a reverse proxy

# Keycloack Database
KC_DB=postgres # DB type (mysql, mariadb, postgres)
POSTGRES_DB=keycloack
POSTGRES_USER=postgres
POSTGRES_PASSWORD=MyPassword12345
DB_CONTAINER_NAME=keycloak-db
```

---

## Docker compose commands

```bash
docker-compose up -d
```