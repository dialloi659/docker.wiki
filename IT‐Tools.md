```yml
services:
    it-tools:
        image: 'corentinth/it-tools:latest'
        ports:
            - '8984:80'
        restart: unless-stopped
        container_name: it-tools
        networks:
            - ittools

networks:
  ittools:
    external: false
    name: ittools
```