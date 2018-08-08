# Безопасность в Java
## Проерка подписанности jar-файла
```sh
jarsigner -verify someName.jar
```

## Просмотр данных сертификата
```sh
keytool -list -v -keystore someCodeSignStore.jks
```

[Назад к Java 6](CoreJava)