# Просмотр сертификатов
Проверка jar-ника
```sh
jarsigner.exe -verify -verbose .\deployer.jar
```
Проверка keystore
```sh
keytool -list -v -keystore keystore
```

[Назад к CoreJava](CoreJava)