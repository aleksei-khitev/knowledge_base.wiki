# Docker Container
## Запуск контейнера
Запуск контейнера `jboss/wildfly` к примеру (его локально нет).<br/>
Если образа нет (как сейчас), docker загрузит последнюю версию
```sh
~$ sudo docker container run jboss/wildfly
[sudo] пароль для aleksei_khitev: 
Unable to find image 'jboss/wildfly:latest' locally
latest: Pulling from jboss/wildfly
75f829a71a1c: Pull complete 
7b11f246b3d3: Pull complete 
b765648c2a58: Pull complete 
506aff4a9c5a: Pull complete 
7b9c6d08c8d3: Pull complete 
Digest: sha256:1f39dbbe874367e008c6d70fa687f1afec00a0304a53a8cf7d832b77221f6922
Status: Downloaded newer image for jboss/wildfly:latest
=========================================================================

  JBoss Bootstrap Environment

  JBOSS_HOME: /opt/jboss/wildfly

  JAVA: /usr/lib/jvm/java/bin/java
...
11:42:10,052 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: WildFly Full 24.0.0.Final (WildFly Core 16.0.0.Final) started in 3117ms - Started 319 of 558 services (344 services are lazy, passive or on-demand)
11:42:10,053 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management
11:42:10,053 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:9990

```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Интерактивный режим
Для запуска контейнера в интерактивном режиме, нужно добавить аттрибут `-it`<br/>
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Режим detached
```sh
~$ sudo docker container run -d jboss/wildfly
3cea55172ee896659df19c20c5aa7037f91deff82109f84138bf48ee0a45588a
~$ sudo docker container list
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS         PORTS      NAMES
3cea55172ee8   jboss/wildfly   "/opt/jboss/wildfly/…"   10 seconds ago   Up 9 seconds   8080/tcp   great_tu
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Список контейнеров
### Список работающих контейнеров
```sh
~$ sudo docker container list
[sudo] пароль для aleksei_khitev: 
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS          PORTS      NAMES
ebe2f919f1b3   jboss/wildfly   "/opt/jboss/wildfly/…"   20 seconds ago   Up 20 seconds   8080/tcp   agitated_poincare
```
### Список всех контейнеров
```sh
$ sudo docker container list -a
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS                      PORTS     NAMES
ebe2f919f1b3   jboss/wildfly   "/opt/jboss/wildfly/…"   8 minutes ago    Exited (0) 7 minutes ago              agitated_poincare
f015ee8c9e35   jboss/wildfly   "/opt/jboss/wildfly/…"   9 minutes ago    Exited (0) 8 minutes ago              zen_lamport
1b84c3d0beb8   jboss/wildfly   "/opt/jboss/wildfly/…"   14 minutes ago   Exited (0) 10 minutes ago             hopeful_sinoussi
79fd095a4a99   27ed921be277    "/bin/sh -c 'cd /u01…"   11 months ago    Exited (2) 11 months ago              focused_kalam
e0aec28b03cf   5c12d483d60e    "/bin/sh -c 'cd /u01…"   11 months ago    Exited (2) 11 months ago              vigilant_diffie
22ad500c5140   760dce04e891    "/bin/sh -c 'mkdir u…"   11 months ago    Exited (1) 11 months ago              condescending_antonelli
fbdc617d3b56   7f041ad9ac51    "/bin/sh -c 'mkdir -…"   11 months ago    Exited (1) 11 months ago              xenodochial_bose
19cd6557c723   hello-world     "/hello"                 12 months ago    Exited (0) 12 months ago              pedantic_khayyam
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Остановка контейнера через команду
Для остановки можно использовать как id контейнера, так и имя
```sh
~$ sudo docker container list
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS         PORTS      NAMES
3cea55172ee8   jboss/wildfly   "/opt/jboss/wildfly/…"   10 seconds ago   Up 9 seconds   8080/tcp   great_tu
~$ sudo docker container stop 3cea55172ee8
3cea55172ee8
~$ sudo docker container list
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Удаление остановленного контейнера
```sh
~$ sudo docker container rm great_tu
great_tu
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Удаление контейнера с принудительной остановкой
```sh
~$ sudo docker container list
CONTAINER ID   IMAGE           COMMAND                  CREATED         STATUS         PORTS      NAMES
2acbcdf27bab   jboss/wildfly   "/opt/jboss/wildfly/…"   4 seconds ago   Up 3 seconds   8080/tcp   test_app_server
~$ sudo docker container rm -f test_app_server
test_app_server
aleksei_khitev@aleksei-PC:~$ sudo docker container list
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Запуск контейнера со своим заданны именем, а не автосгенерированным
```sh
~$ sudo docker container run -d --name test_app_server jboss/wildfly
2acbcdf27bab341ed3025028261d3e367172fc18fb7fee5b8184154dc8de43f8
~$ sudo docker container list
CONTAINER ID   IMAGE           COMMAND                  CREATED         STATUS         PORTS      NAMES
2acbcdf27bab   jboss/wildfly   "/opt/jboss/wildfly/…"   4 seconds ago   Up 3 seconds   8080/tcp   test_app_server
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Запуск контейнера со входом в его консоль
Как я понял, при указании команды bash, команда запуска не сработает, а вместо этого будет выполнена команда bash (*уточнить*)<br/>
Запуск консоли не сработает с режимом detached
```sh
~$ sudo docker container run -it --name test_app_server jboss/wildfly bash
[jboss@c9047b9f01c3 ~]$ ps -aux | grep java
jboss         21  0.0  0.0   9108   848 pts/0    S+   12:06   0:00 grep --color=auto java
[jboss@c9047b9f01c3 ~]$ exit
exit
aleksei_khitev@aleksei-PC:~$ sudo docker container list
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
При этом, выход из консоли контейнера останавливает контейнер
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## [Назад к Docker](docker)