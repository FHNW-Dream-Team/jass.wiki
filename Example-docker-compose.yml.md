Example `docker-compose.yml` file.

```yml
version: '2.0'

services:
  jass:
    #image: d3strukt0r/fhnw-jass
    build: .
    restart: on-failure
    ports:
      - 2000:1024
    volumes:
      - ./jass:/app/data
    labels:
      - traefik.enable=false
```