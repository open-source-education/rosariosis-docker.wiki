To build execute this

```sh
docker build -t rosariosis:v10.6.3 .
```

Create a new mysql database and import this dump:  `database/rosariosis_ready.sql`

Finally, execute this

```sh
docker run -d -p 80:80  \
-e "LOCALE=es_ES.utf8l"  \
-e "DB_ENGINE=mysql"  \
-e "DB_HOST=192.168.0.20" \
-e "DB_PORT=3306"  \
-e "DB_NAME=rosariosis"  \
-e "DB_USER=root"  \
-e "DB_PASSWORD=secret"  \
--name rosariosis rosariosis:v10.6.3
```