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
`Hello World` в выводе - результат команды `CMD`<br/>
К примеру для образа с выводом версии джавы, аналогичный вывод будет такой
```sh
chapter2/helloworldjava$ cat Dockerfile
FROM openjdk

CMD java -version

chapter2/helloworldjava$ sudo docker image build -t hellojava .
[sudo] пароль для aleksei_khitev: 
Sending build context to Docker daemon  2.048kB
Step 1/2 : FROM openjdk
latest: Pulling from library/openjdk
9660ffb7976c: Pull complete 
e4f8b4ca74ea: Pull complete 
1d9cb8f68ad4: Pull complete 
Digest: sha256:e0e86bf6675712b0116831045fbb44bd6cc3ba5706b4377e0d5e884aebcfbd0b
Status: Downloaded newer image for openjdk:latest
 ---> f4f1dadedfab
Step 2/2 : CMD java -version
 ---> Running in 5eaad7b131df
Removing intermediate container 5eaad7b131df
 ---> eb258bb7b127
Successfully built eb258bb7b127
Successfully tagged hellojava:latest

chapter2/helloworldjava$ sudo docker container run hellojava
openjdk version "16.0.1" 2021-04-20
OpenJDK Runtime Environment (build 16.0.1+9-24)
OpenJDK 64-Bit Server VM (build 16.0.1+9-24, mixed mode, sharing)
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

[Назад к docker](docker)