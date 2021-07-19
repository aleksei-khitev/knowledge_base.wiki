# Docker Monitoring
## Команда для просмотра статистики
```sh
$ sudo docker stats --help
[sudo] пароль для aleksei_khitev: 

Usage:  docker stats [OPTIONS] [CONTAINER...]

Display a live stream of container(s) resource usage statistics

Options:
  -a, --all             Show all containers (default shows just running)
      --format string   Pretty-print images using a Go template
      --no-stream       Disable streaming stats and only pull the first result
      --no-trunc        Do not truncate output
```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

## 
```sh
$ sudo docker container stats angry_mendel

CONTAINER ID   NAME           CPU %     MEM USAGE / LIMIT    MEM %     NET I/O       BLOCK I/O         PIDS
486afc392f77   angry_mendel   0.08%     302.9MiB / 7.78GiB   3.80%     5.02kB / 0B   13.5MB / 69.6kB   78

```
[Курс Docker for Java Developers](https://www.linkedin.com/learning/docker-for-java-developers/docker-cli?u=2113185)

[Назад к docker](docker)