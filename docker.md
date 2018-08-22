# Docker
## Увидеть информацию о контейнерах
`docker ps -a`

## Compose
### build
sudo docker-compose build --no-cache

### start
sudo docker-compose up -d

### stop
sudo docker-compose down

## Shell inside container
sudo docker exec -t -i container_name /bin/bash

[Назад к Tech Skills](TechSkills)