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

