# Simple docker command

## Smtp container for local dev testing
1. Pull image: `docker run -p 5250 -p 2525:25 runwood/smtp4dev`
1. Create container: `docker run -d --name smtp4dev -p 5250:80 -p 2525:25 rnwood/smtp4dev:latest`
1. Stop and remove container: `docker container remove smtp4dev --force`


---

# Docker compose

## docker-compose.yml

```yml
services:
  smtp4dev:
    image: rnwood/smtp4dev:latest
    container_name: smtp4dev
    restart: unless-stopped
    ports:
      - "${SMTP_PORT}:25"          # SMTP server
      - "${MANAGEMENT_PORT}:80"    # Web UI
      - "${IMAP_PORT}:143"         # Optional IMAP
    environment:
      # - ServerOptions__HostName=${SMTP_HOSTNAME}
      - ServerOptions__SmtpPort=25
      - ServerOptions__ImapPort=143
      - ServerOptions__AuthenticationRequired=false
      # - ServerOptions__Login=${SMTP_LOGIN}
      # - ServerOptions__Password=${SMTP_PASSWORD}
      - UiOptions__ApiKey=${SMTP4DEV_API_KEY}
    volumes:
      - smtp4dev:/smtp4dev
    networks:
      - smtp4dev
volumes:
  smtp4dev:
    name: smtp4dev

networks:
  smtp4dev:
    name: smtp4dev
```


## .env file

```env
# Ports mapped on host
SMTP_PORT=2525
MANAGEMENT_PORT=8788
IMAP_PORT=1043

# Hostname to advertise
# SMTP_HOSTNAME=localhost

# Optional: Protect UI API
SMTP4DEV_API_KEY=devapikey123

SMTP_LOGIN=test@example.com
SMTP_PASSWORD=test!

```
