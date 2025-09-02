
```yml
services:
  minio:
    image: minio/minio:latest
    container_name: ${CONTAINER_NAME}
    environment:
      # Replace with your preferred values
      MINIO_ROOT_USER: ${ADMIN_USER}
      MINIO_ROOT_PASSWORD: ${ADMIN_PASSWORD}
    command: server /data --console-address ":9001"
    ports:
      - "9002:9000" # MinIO server
      - "9003:9001" # MinIO console
    volumes:
      - ${MINIO_DATA_VOLUME_PATH}:/data # Persistent data storage
      - ${MINIO_CONFIG_VOLUME_PATH}:/root/.minio # Persistent configuration
    restart: unless-stopped
```

----

```env
ADMIN_USER=Your_admin
ADMIN_PASSWORD=YourUserPassword
CONTAINER_NAME=minio

MINIO_DATA_VOLUME_PATH=./data
MINIO_CONFIG_VOLUME_PATH=./config
```