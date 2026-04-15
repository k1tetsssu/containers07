# IWNO7: Создание многоконтейнерного приложения

## Цель работы

Ознакомиться с работой многоконтейнерного приложения на базе docker-compose. Также научиться организовать взаимодействие между контейнерами nginx, php-fpm, mariadb, используя docker-compose.

## Задание

Создать php приложение на базе трех контейнеров: nginx, php-fpm, mariadb, используя docker-compose.

## Выполнение

### Сайт на php

В директории containers07 создал директорию mounts/site. В данную директорию переписал сайт на php, созданный в рамках предмета по php.

![img](img/img1.png)

### Конфигурационные файлы

Чтобы не загружать код сайта, добавляю в .gitignore

```
# Ignore files and directories
mounts/site/*
```

Создал в директории containers07 файл nginx/default.conf со следующим содержимым:

```conf
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.php;
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    location ~ \.php$ {
        fastcgi_pass backend:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

Создал в директории containers07 файл docker-compose.yml со следующим содержимым:

```yml
version: '3.9'

services:
  frontend:
    image: nginx:1.19
    volumes:
      - ./mounts/site:/var/www/html
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    ports:
      - "80:80"
    networks:
      - internal
  backend:
    image: php:7.4-fpm
    volumes:
      - ./mounts/site:/var/www/html
    networks:
      - internal
    env_file:
      - mysql.env
  database:
    image: mysql:8.0
    env_file:
      - mysql.env
    networks:
      - internal
    volumes:
      - db_data:/var/lib/mysql

networks:
  internal: {}

volumes:
  db_data: {}
```

Создал файл mysql.env в корне проекта и добавил в него строки:

```env
MYSQL_ROOT_PASSWORD=secret
MYSQL_DATABASE=app
MYSQL_USER=user
MYSQL_PASSWORD=secret
```

## Запуск и тестирование

Запустил контейнеры командой:

```docker
docker-compose up -d
```

![img](img/img2.png)

Сайт успешно запустился 

![img](img/img3.png)

## Ответы на вопросы

### В каком порядке запускаются контейнеры?

В конфигурации порядок запуска контейнеров не задан явно. Docker Compose запускает все сервисы параллельно. Это означает, что frontend, backend и database стартуют одновременоо, без гарантии, что один из них будет полностью готов к работе раньше другого. Несмотря на это взаймодействие между контейнерами обеспечивается благодаря общей сети iternal, где сервисы могут обращаться друг к другу по именам.

### Где хранятся данные базы данных?

Данные базы данных хранятся в Docker-томе db_data, который подключён к контейнеру database

```yml
  database:
    volumes:
      - db_data:/var/lib/mysql
```

### Как называются контейнеры проекта?

Docker Compose автоматически формирует имена контейнеров по шаблону

```
<имя_проекта>_<имя_сервиса>_<номер>
```

![img](img/img4.png)

### Вам необходимо добавить еще один файл app.env с переменной окружения APP_VERSION для сервисов backend и frontend. Как это сделать?

#### Создание файла app.env

```
APP_VERSION=1.0
```

#### Подключение файла в docker-compose.yml

```yml
services:
  frontend:
      env_file:
      - app.env
  backend:
    env_file:
      - mysql.env
      - app.env
```

## Вывод

В ходе лаборатоной работы было создано многонтейнерное PHP-приложение с импользованием Docker Compose, включающее сераисы nginx, php-fpm, MySQL 