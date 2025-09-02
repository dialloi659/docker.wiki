
```yml
services:
    fossflow:
        image: 'stnsmith/fossflow:latest'
        container_name: fossflow
        environment:
            - ENABLE_SERVER_STORAGE=true
        ports:
            - '8688:80'
        networks:
            - fossflow
        restart: unless-stopped
        volumes:
            - fossflow:/data
volumes:
    fossflow:
        name: fossflow

networks:
  fossflow:
    external: false
    name: fossflow
```