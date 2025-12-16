### docker-compose.yml

```yml
services:
  homarr:
    container_name: homarr
    image: ghcr.io/homarr-labs/homarr:v1.39.0
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock # Optional, only if you want docker integration
      - ./mounts/appdata:/appdata
    ports:
      - '8449:7575'
    env_file:
      - .env
    networks:
      - homarr

networks:
  homarr:
    name: homarr
```
---

**Generate random 64-bytes base64-encoded secret to be used in the .env as SECRET_ENCRYPTION_KEY variable**

### .env

```env
SECRET_ENCRYPTION_KEY=21dfe266eb01b6f6486bad05c167168140aed0JKmdkikdi9896e095436098
```