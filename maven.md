# Maven
## Запуск maven в режиме debug
В папке `bin` есть лаунчеры `mvnDebug` для Windows и Linux/UNIX
```cmd
...\apache-maven-3.6.3\bin> tree /f
    m2.conf
    mvn
    mvn.cmd
    mvnDebug
    mvnDebug.cmd
    mvnyjp
```
Они содержат аргументы debug, позволяющие **подключать IDE** для удаленного debug-а<br/>
К примеру, `cmd` файл выглядит так
```cmd
@setlocal
@set MAVEN_DEBUG_OPTS=-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000
@call "%~dp0"mvn.cmd %*
```
_Balaji Varanasi. Introducing Maven. A Build Tool for Today's Java Developers. Second Edition. page 12_

## Логирование по умолчанию
В папке `apache-maven-3.6.3\conf\logging` есть файл `simplelogger.properties`, в котором можно задать параметры логирования.<br/>
К примеру, `defaultLogLevel` поменять на `debug` или в `logFile` заменть `System.out` на какой то файл<br/>
По умолчанию, конфиг выглядет так
```properties
org.slf4j.simpleLogger.defaultLogLevel=info
org.slf4j.simpleLogger.showDateTime=false
org.slf4j.simpleLogger.showThreadName=false
org.slf4j.simpleLogger.showLogName=false
org.slf4j.simpleLogger.logFile=System.out
org.slf4j.simpleLogger.cacheOutputStream=true
org.slf4j.simpleLogger.levelInBrackets=true
org.slf4j.simpleLogger.log.Sisu=info
org.slf4j.simpleLogger.warnLevelString=WARNING

org.slf4j.simpleLogger.log.org.apache.maven.wagon.providers.http.httpclient=off
org.slf4j.simpleLogger.log.org.apache.maven.wagon.providers.http.httpclient.wire=off
```
_Balaji Varanasi. Introducing Maven. A Build Tool for Today's Java Developers. Second Edition. page 13_