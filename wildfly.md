# Open wildfly server and management console for network
В файле `wildfly-8.2.0.Final/standalone/configuration` заменить
```xml
<interface name="management">
	<inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
</interface>
<interface name="public">
	<inet-address value="${jboss.bind.address:0.0.0.0}"/>
</interface>
```
на 
```xml
<interface name="management">
	<any-address/>
</interface>
<interface name="public">
	<any-address/>
</interface>
```

# Добавление пользователя
`wildfly-8.2.0.Final/bin/add-user.sh`

# Определение DS для standalone
Через консоль или в файле `wildfly-8.2.0.Final/standalone/configuration`
```xml
<datasource jndi-name="java:jboss/datasources/droidH2DS" pool-name="DroidH2DS" enabled="true" use-java-context="true">
    <connection-url>jdbc:...</connection-url>
    <driver>h2</driver>
    <security>
        <user-name>???</user-name>
        <password>???</password>
    </security>
</datasource>

```
Тогда в приложении достаточно иметь
```yaml
spring:
  datasource:
    jndi-name: java:jboss/datasources/droidH2DS
```
вместо
```yaml
spring:
    url: "jdbc:..."
    platform: ???
    username: ???
    password:
    driver-class-name: org.h2.Driver
```

# Сделать сервис для WildFly
```sh
sudo cp $WILDFLY_HOME/bin/init.d/wildfly-init-debian.sh /etc/init.d/wildfly
sudo cp $WILDFLY_HOME/bin/init.d/wildfly.conf /etc/default/wildfly
sudo adduser --system --group --disabled-login wildfly
sudo chown -R wildfly:wildfly $WILDFLY_HOME
sudo update-rc.d wildfly defaults
```
Для нужд редактировать `/etc/default/wildfly`