# mariadb
## Установка на Fedora
```sh
sudo dnf install mariadb mariadb-server
```
[Источник](https://www.if-not-true-then-false.com/2013/install-mariadb-on-fedora-centos-rhel/)

## Настройка безопасности
```sh
sudo /usr/bin/mysql_secure_installation
```
[Источник](https://www.if-not-true-then-false.com/2013/install-mariadb-on-fedora-centos-rhel/)

## Запуск
```sh
sudo systemctl start mariadb.service
sudo systemctl enable mariadb.service
```
[Источник](https://www.if-not-true-then-false.com/2013/install-mariadb-on-fedora-centos-rhel/)

## Подключение
```sh
mysql -u root -p
```
[Источник](https://www.if-not-true-then-false.com/2013/install-mariadb-on-fedora-centos-rhel/)

## Создание базы, пользователя, назначение и перезагрузка привелегий
```sql
CREATE DATABASE somedb;
CREATE USER 'someuser' IDENTIFIED BY 'someuserpassword';
GRANT ALL ON somedb.* TO 'someuser';
FLUSH PRIVILEGES;
```
[Источник](https://www.if-not-true-then-false.com/2013/install-mariadb-on-fedora-centos-rhel/)

## Выбор базы для следующих действий
```sql
use somedatabase;
```

## Создание таблиц
```sql
CREATE TABLE ship (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    type VARCHAR(50) NOT NULL,
    ship_class VARCHAR(50) NOT NULL,
    fleet_unit_id INT NOT NULL,
    UNIQUE uq_ship_1 (name, ship_class, fleet_unit_id),
    PRIMARY KEY(id),
    CONSTRAINT fk_fleet_unit FOREIGN KEY(fleet_unit_id) REFERENCES fleet_unit(id)
);
```
```sql
CREATE TABLE fleet_unit (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE,
    PRIMARY KEY(id)
);
```
`UNIQUE uq_ship_1 (name, ship_class)` - не может быть двух строк с идентичной комбинацией значений полей<br/>
Про UNIQUE в [этой статье](https://sql-language.ru/unique.html)

[Назад к TechSkills](TechSkills)