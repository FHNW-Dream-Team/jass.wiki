Example `docker-compose.yml` file.

Dev env
```yml
version: '2'

services:
  jass:
    image: d3strukt0r/fhnw-jass:nightly
    restart: on-failure
    command: --verbose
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
    image: d3strukt0r/fhnw-jass
    restart: on-failure
    command: --ssl --verbose
    ports:
      - 2000:1024
    volumes:
      - ./data:/app/data
    labels:
      - traefik.enable=false
```