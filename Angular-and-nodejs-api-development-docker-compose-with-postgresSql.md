## docker-compose.yaml

```yaml
version: '3'

services:
  ddt_db:
    container_name: ddt_db
    image: postgres:15.3
    restart: unless-stopped
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PW}
      - POSTGRES_DB=${POSTGRES_DB} # optional (specify default database instead of $POSTGRES_DB)
    volumes:
      - ./volumes/ddt_db_data:/var/lib/postgresql/data
    ports:
      - ${DB_EXTERNAL_PORT}:${DB_INTERNAL_PORT}

  dtt_api:
    image: node:16
    container_name: dtt_api
    restart: unless-stopped
    volumes:
      - ./ddt-api:/app
    working_dir: /app
    ports:
      - ${API_EXTERNAL_PORT}:${API_INTERNAL_PORT}
    depends_on:
      - ddt_db
    command: npm run dev:start

  ddt_ui:
    container_name: ddt_ui
    image: node:16
    restart: unless-stopped
    ports:
    - ${UI_EXTERNAL_PORT}:${UI_INTERNAL_PORT}
    volumes:
    - ./ddt-ui:/app
    working_dir: /app   
    command: npm start -- --host 0.0.0.0 
```

## .env
```env
POSTGRES_USER=ddt_user
POSTGRES_PW=ddt@password!
POSTGRES_DB=dtt-db
PGADMIN_MAIL=ddt@infrabel.be
PGADMIN_PW=ddt@password!

######## PORTS ######
# DATABASE
DB_EXTERNAL_PORT=6000
DB_INTERNAL_PORT=5432

# API
API_EXTERNAL_PORT=4000
API_INTERNAL_PORT=4000

# UI
UI_EXTERNAL_PORT=4200
UI_INTERNAL_PORT=4200

# PGADMIN

PGADMIN_EXTERNAL_PORT=8282
PGADMIN_INTERNAL_PORT=80
```