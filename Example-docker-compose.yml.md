Example `docker-compose.yml` file.

Dev env
```yml
version: '2'

services:
    jass:
        build: .
        restart: on-failure
        command: --ssl --verbose
        ports:
            - 2000:1024
        volumes:
            - ./data:/app/data
        labels:
            - traefik.enable=false
```

Prod env
```yml
version: '2'

services:
    jass:
        image: d3strukt0r/fhnw-jass:0.0.1
        restart: on-failure
        command: --ssl
        ports:
            - 2000:1024
        volumes:
            - ./data:/app/data
        labels:
            - traefik.enable=false
```