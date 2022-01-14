# Работа с тегами
## Создание тега
Перейти на нужную ветку, откуда нужно сделать тег<br/>
Выполнить создание тега (в примере, `v1.4`)
```sh
git tag -a v1.4 -m "my version 1.4"
```
Далее push-аем тег или теги<br/>
[Основы Git - Работа с тегами](https://git-scm.com/book/ru/v2/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%82%D0%B5%D0%B3%D0%B0%D0%BC%D0%B8)

## Push тега или всех тегов
Чтобы запушать все теги, выполняем
```sh
git push origin --tags
```
Чтобы запушить конкретный тег, выполняем (в примере, тег `v1.5`)
```sh
git push origin v1.5
```
[Основы Git - Работа с тегами](https://git-scm.com/book/ru/v2/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%82%D0%B5%D0%B3%D0%B0%D0%BC%D0%B8)

## Переход на тег
```sh
git checkout v1.5
```
[Основы Git - Работа с тегами](https://git-scm.com/book/ru/v2/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%82%D0%B5%D0%B3%D0%B0%D0%BC%D0%B8)

## Удаление тега
Для лоакального удаления тега выполняем (в примере, тег `v1.4`)
```sh
git tag -d v1.4
```
Удаление из внешнего репозитория
```sh
git push origin --delete <tagname>
```
[Основы Git - Работа с тегами](https://git-scm.com/book/ru/v2/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%82%D0%B5%D0%B3%D0%B0%D0%BC%D0%B8)

[Назад к TechSkills](TechSkills)