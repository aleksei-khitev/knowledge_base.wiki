# Docker
* [Основная информация и базовые команды](DockerMain)
* [Контейнер Docker](docker-container)

## Версия docker
### Короткая версия
```sh
~$ docker --version
Docker version 20.10.2, build 20.10.2-0ubuntu2
```
### Подробная версия
```sh
~$ docker version
Client:
 Version:           20.10.2
 API version:       1.41
 Go version:        go1.13.8
 Git commit:        20.10.2-0ubuntu2
 Built:             Tue Mar  2 05:51:34 2021
 OS/Arch:           linux/amd64
 Context:           default
 Experimental:      true
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.24/version: dial unix /var/run/docker.sock: connect: permission denied
aleksei_khitev@aleksei-PC:~$ docker --version
Docker version 20.10.2, build 20.10.2-0ubuntu2
aleksei_khitev@aleksei-PC:~$ sudo docker --version
Docker version 20.10.2, build 20.10.2-0ubuntu2
aleksei_khitev@aleksei-PC:~$ sudo docker version
Client:
 Version:           20.10.2
 API version:       1.41
 ...

Server:
 Engine:
  Version:          20.10.2
  API version:      1.41 (minimum version 1.12)
  ...      
 runc:
  Version:          1.0.0~rc95-0ubuntu1~21.04.1
  GitCommit:        
 docker-init:
  Version:          0.19.0
  GitCommit:
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Информация о докере
```sh
~$ sudo docker info
[sudo] пароль для aleksei_khitev: 
Client:
 Context:    default
 Debug Mode: false

Server:
 Containers: 5
  Running: 0
  Paused: 0
  Stopped: 5
 Images: 189
 Server Version: 20.10.2
 Storage Driver: overlay2
  Backing Filesystem: extfs
  Supports d_type: true
  Native Overlay Diff: true
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Cgroup Version: 1
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local logentries splunk syslog
 Swarm: inactive
 ...
```
Приведена информация о контенерах, образах, дисках, swam-е и прочем
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Список команд докера
```sh
~$ docker --help

Usage:  docker [OPTIONS] COMMAND

A self-sufficient runtime for containers

Options:
      --config string      Location of client config files (default
                           "/home/aleksei_khitev/.docker")
  -c, --context string     Name of the context to use to connect to the
                           daemon (overrides DOCKER_HOST env var and
                           default context set with "docker context use")
  -D, --debug              Enable debug mode
...
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Справка по команде
```sh
~$ docker image --help

Usage:  docker image COMMAND

Manage images

Commands:
  build       Build an image from a Dockerfile
  history     Show the history of an image
  import      Import the contents from a tarball to create a filesystem image
  inspect     Display detailed information on one or more images
  load        Load an image from a tar archive or STDIN
  ls          List images
  prune       Remove unused images
  pull        Pull an image or a repository from a registry
  push        Push an image or a repository to a registry
  rm          Remove one or more images
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE

Run 'docker image COMMAND --help' for more information on a command.
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)



# Docker Compose
## Строение Dockerfile
```yaml
# Имя образа из docker hub
FROM jboss/base-jdk:11
# переменная среды окружение и значение через пробел
ENV WILDFLY_VERSION 20.0.0.Final
ENV JBOSS_HOME /opt/jboss/wildfly
# команда, которую нужно выполнить при сборке. Может быть несколько
RUN cd /opt/jboss && curl https://download.jboss.org/wildfly/$WILDFLY_VERSION/wildfly-$WILDFLY_VERSION.tar.gz | tar zx && mv /opt/jboss/wildfly-$WILDFLY_VERSION /opt/jboss/wildfly 
# Какие порты открываем наружу?
EXPOSE 8080
EXPOSE 8787
# Копирование чего либо в образ.
# Файлы должны быть в том же каталоге или подкаталоге, что и конфиг. По абсолютному пути куда то еще не попасть - ошибка
COPY log4j.properties /tmp/some_app_conf/log4j.properties

ENV APP_CONF=/tmp/some_app_conf
```
## Строение docker-compose
``` yaml
version: '2'
services:
  # имена сервисов могут быть произвольными
  nginx:
    # Имя образа из docker hub
    image: nginx
    # Подключаемые файлы и папки. Можно использовать переменные среды. Имена могут отличаться.
    volumes:
        - $PROJECT_CONF_ROOT/some_project-conf/local/docker/nginx/nginx_snapshot.conf:/etc/nginx/nginx.conf:ro
    # Команда, которая должна быть выполнена по завершении загрузки
    command: nginx -g "daemon off;"
    container_name: proxy
    # Без этого параметра, контейнер не будет доступен по localhost другим контейнерам. К примеру, http://localhost:80
    network_mode: host
    # Открытые порты. Если не путаю, слева наружный порт, справа- внутренний.
    ports:
        - "80:80"
  bg:
    image: openjdk:8-jre-slim
    network_mode: host
    # Дождаться загрузки другого сервиса
    depends_on:
        - nginx
    # Задание переменной среды.
    environment:
        - APP_CONF=/tmp/some-another-conf/local
    volumes:
        # ...
    working_dir: # ...
    command: # ...
    container_name: bg
    ports:
      - "59669:59669"  
  workers:
    image: openjdk:8-jre-slim
    network_mode: host
    depends_on:
        - nginx
        - bg
    environment:
        # ...
    volumes:
        # ...
    command: # ...
    container_name: workers
    ports:
      - "5005:5005"
  gat:
    # Так определяется использование образа Docker. Где образ и какой файл
    build:
      context: .
      dockerfile: Dockerfile-j11-wildfly15.0.0.Final
    network_mode: host
    depends_on:
        - nginx
        - bg
        - workers
    environment:
        # ...
    volumes:
        # ...
    command: /opt/wildfly/bin/standalone.sh --debug 8787 -b 0.0.0.0 -bmanagement 0.0.0.0
    container_name: gat
```

## Замена "network_mode: host" в Windows
В Windows `network_mode: host` не поддерживается.<br/>
Для того, чтобы контейнеры видели друг друга, нужно создать общую сеть.
```yaml
version: '3.8'
services:
  nginx:
    ...
    networks:
      - main_network
...
networks:
    main_network:
```

## Обращение к контейнеру по имени от хоста
Чтобы хост мог обращаться к контейнерам по имени, нужно добавить их в hosts<br/>
Для Windows, он лежит в `C:\Windows\System32\drivers\etc`. К примеру
```sh
127.0.0.1 it-rganizer-backend
```

## Разрешение конфликта с hosts хоста за счет внутреннего DNS  Docker-а
Чтобы контейнер использовал DNS docker-а, а не hosts хоста, нужно использовать резолвер `127.0.0.11`<br/>
К примеру, в nginx это можно сделать так:
```yaml
http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       80;
        ...
        location ~ \.jar$ {
            resolver 127.0.0.11;
            proxy_pass   http://it-organizer-backend:8080;
        }
```

## Открытие порта для хоста
Если использовать `EXPOSE`, то порт будет открыт для других контейнеров<br/>
Если в docker-config использовать `ports`, то порт будет открыт и для хоста

## Увидеть информацию о контейнерах
``` sh
docker ps -a
```

## Compose
### build
``` sh
sudo docker-compose build --no-cache
```

### start
``` sh
sudo docker-compose up -d
```

### Запуск с пересборкой
```sh
sudo docker-compose -f docker-compose-snapshot.yml up -d --force-recreate --build
```

### stop
``` sh
sudo docker-compose down
```

## Shell inside container
``` sh
sudo docker exec -t -i container_name /bin/bash
```

## Просмотр логов контейнера
```sh
sudo docker logs gat
```

Просмотр логов в режиме follow (как tail -f)
```sh
sudo docker logs --follow gat
```

[Назад к Tech Skills](TechSkills)