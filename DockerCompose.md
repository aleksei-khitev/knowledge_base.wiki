# docker-compose
## Версия Docker Compose
```sh
~$ sudo docker-compose -v
ocker-compose version 1.25.0, build unknown
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## help
```sh
~$ sudo docker-compose --help
Define and run multi-container applications with Docker.

Usage:
  docker-compose [-f <arg>...] [options] [COMMAND] [ARGS...]
  docker-compose -h|--help

Options:
  -f, --file FILE             Specify an alternate compose file
                              (default: docker-compose.yml)
  -p, --project-name NAME     Specify an alternate project name
                              (default: directory name)
  --verbose                   Show more output
  --log-level LEVEL           Set log level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
  --no-ansi                   Do not print ANSI control characters
  -v, --version               Print version and exit
  -H, --host HOST             Daemon socket to connect to

  --tls                       Use TLS; implied by --tlsverify
  --tlscacert CA_PATH         Trust certs signed only by this CA
  --tlscert CLIENT_CERT_PATH  Path to TLS certificate file
  --tlskey TLS_KEY_PATH       Path to TLS key file
  --tlsverify                 Use TLS and verify the remote
  --skip-hostname-check       Don't check the daemon's hostname against the
                              name specified in the client certificate
  --project-directory PATH    Specify an alternate working directory
                              (default: the path of the Compose file)
  --compatibility             If set, Compose will attempt to convert keys
                              in v3 files to their non-Swarm equivalent
  --env-file PATH             Specify an alternate environment file

Commands:
  build              Build or rebuild services
  bundle             Generate a Docker bundle from the Compose file
  config             Validate and view the Compose file
  create             Create services
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Запуск в detached mode
```sh
chapter3/hellojava$ cat docker-compose.yml 
version: '3'
services:
  web:
    image: jboss/wildfly
    volumes:
      - ~/Загрузки/docker-for-java-master/chapter2:/opt/jboss/wildfly/standalone/deployments
    ports:
      - 8080:8080
chapter3/hellojava$ sudo docker-compose up -d
Creating network "hellojava_default" with the default driver
Creating hellojava_web_1 ... done
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Просмотр запущенных сервисов
Для работы ps, нужно находиться в папке с файлом docker-compose.yml, иначе возникает ошибка
```sh
chapter3/hellojava$ sudo docker-compose ps
     Name                    Command               State           Ports         
---------------------------------------------------------------------------------
hellojava_web_1   /opt/jboss/wildfly/bin/sta ...   Up      0.0.0.0:8080->8080/tcp
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Просмтр логов
Для работы ps, нужно находиться в папке с файлом docker-compose.yml, иначе возникает ошибка
```sh
chapter3/hellojava$ sudo docker-compose logs
Attaching to hellojava_web_1
web_1  | =========================================================================
web_1  | 
web_1  |   JBoss Bootstrap Environment
web_1  | 
web_1  |   JBOSS_HOME: /opt/jboss/wildfly
web_1  | 
web_1  |   JAVA: /usr/lib/jvm/java/bin/java
...
```
### Логи в режиме реального времени
```sh
chapter3/hellojava$ sudo docker-compose logs -f
Attaching to hellojava_web_1
web_1  | =========================================================================
web_1  | 
web_1  |   JBoss Bootstrap Environment
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## volume
При использовании volume
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

[Назад к docker](docker)