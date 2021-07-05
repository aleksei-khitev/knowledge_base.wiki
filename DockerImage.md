# Образ Docker
## Простейший образ и его сборка
* `FROM` - базовый образ
* `CMD` - просто команда, которую нужно выполнить в контейнере. Контейнер выполняет только одну такую команду.
```sh
helloimage$ cat Dockerfile 
FROM ubuntu

CMD echo "Hello World"
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Сборка образа
```sh
helloimage$ sudo docker image build -t helloworld .
Sending build context to Docker daemon  2.048kB
Step 1/2 : FROM ubuntu
latest: Pulling from library/ubuntu
c549ccf8d472: Pull complete 
Digest: sha256:aba80b77e27148d99c034a987e7da3a287ed455390352663418c0f2ed40417fe
Status: Downloaded newer image for ubuntu:latest
 ---> 9873176a8ff5
Step 2/2 : CMD echo "Hello World"
 ---> Running in d4a7cddbddba
Removing intermediate container d4a7cddbddba
 ---> 6536f319ac1c
Successfully built 6536f319ac1c
Successfully tagged helloworld:latest
```
Точка в конце задает контекст (включая расположение Dockerfile). Если что то в папке нужно игнорировать, для этого нужно использовать ignore-файл. Аттрбиут `-t` задает тег<br/>
В справке `docker image --help` можно найти много интересного, вклюая упаковку образа в tar-архив<br/>
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Список образов
```sh
helloimage$ sudo docker image ls
REPOSITORY       TAG          IMAGE ID       CREATED          SIZE
...
helloworld       latest       6536f319ac1c   48 seconds ago   72.7MB
jboss/wildfly    latest       a6ba50806be9   13 days ago      724MB
ubuntu           latest       9873176a8ff5   2 weeks ago      72.7M
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Просмотр истории образа (что было сделано)
```sh
helloimage$ sudo docker image history helloworld
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
6536f319ac1c   4 minutes ago   /bin/sh -c #(nop)  CMD ["/bin/sh" "-c" "echo…   0B        
9873176a8ff5   2 weeks ago     /bin/sh -c #(nop)  CMD ["bash"]                 0B        
<missing>      2 weeks ago     /bin/sh -c #(nop) ADD file:920cf788d1ba88f76…   72.7MB
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## Запуск образа
```sh
helloimage$ sudo docker container run helloworld
Hello World
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

[Назад к docker](docker)