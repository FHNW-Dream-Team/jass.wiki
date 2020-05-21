Example `docker-compose.yml` file.

## Dev env
```yml
version: '2'

services:
  jass:
    image: d3strukt0r/fhnw-jass:nightly
    restart: on-failure
    command: --verbose
    ports:
      - 2000:2000
    volumes:
      - ./data:/app/data
    labels:
      - traefik.enable=false
```

### With traefik and mariadb
```yml
version: '2'

services:
  db:
    image: mariadb
    command: --character-set-server=utf8 --collation-server=utf8_unicode_ci --init-connect='SET NAMES UTF8;'
    restart: always
    networks:
      - internal
    volumes:
      - ./database:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: ${DB_DATABASE}

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    restart: always
    depends_on:
      - db
    networks:
      - internal
      - web
    environment:
      UPLOAD_LIMIT: 100M
    labels:
      - traefik.enable=true
  
      - traefik.http.routers.phpmyadmin_jass0.entrypoints=http
      - traefik.http.routers.phpmyadmin_jass0.rule=Host(`phpmyadmin.example.com`)
      - traefik.http.routers.phpmyadmin_jass0.middlewares=phpmyadmin_jass0
      - traefik.http.middlewares.phpmyadmin_jass0.redirectscheme.scheme=https

      - traefik.http.routers.phpmyadmin_jass.entrypoints=https
      - traefik.http.routers.phpmyadmin_jass.rule=Host(`phpmyadmin.example.com`)
      - traefik.http.routers.phpmyadmin_jass.tls=true
      - traefik.http.routers.phpmyadmin_jass.tls.certresolver=le

  jass:
    image: d3strukt0r/fhnw-jass-server:nightly
    restart: always
    command: --verbose --db-location="mariadb://db:3306/${DB_DATABASE}" --db-username="${DB_USERNAME}" --db-password="${DB_PASSWORD}"
    ports:
      - 2000:2000
    depends_on:
      - db
    networks:
      - internal

networks:
  internal:
    external: false
  web:
    external: true
```

## Prod env
```yml
version: '2'

services:
  jass:
    image: d3strukt0r/fhnw-jass
    restart: on-failure
    command: --ssl --verbose
    ports:
      - 2000:2000
    volumes:
      - ./data:/app/data
    labels:
      - traefik.enable=false
```