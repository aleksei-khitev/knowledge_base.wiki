# Java 11
## Подключение Lombok в проект Java 11
```xml
<plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-compiler-plugin</artifactId>
	<version>3.8.0</version>
	<configuration>
		<source>11</source>
		<target>11</target>
		<annotationProcessorPaths>
			<path>
				<groupId>org.projectlombok</groupId>
				<artifactId>lombok</artifactId>
				<version>1.18.8</version>
			</path>
		</annotationProcessorPaths>
	</configuration>
</plugin>
```

[Назад к TechSkills](TechSkills)