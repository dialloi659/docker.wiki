### docker-compose

```yml
services:
  postgres-db:
    container_name: postgres-db
    image: postgres:17.2
    ports:
      - ${POSTGRES_DB_EXTERNAL_PORT}:${POSTGRES_DB_INTERNAL_PORT}
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    restart: unless-stopped
    volumes:
      - data:/var/lib/postgresql/data
    networks:
      - postgres
      
volumes:
  data:
    name: ${POSTGRES_DB_VOLUME_NAME}

networks:
  postgres:
    name: postgres
```
---

### .env

```env
POSTGRES_DB=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB_EXTERNAL_PORT=5858
POSTGRES_DB_INTERNAL_PORT=5432
POSTGRES_DB_VOLUME_NAME=postgres-db
```