# Доступ к ресурсам
## org.springframework.core.io.Resource
В основу всей поддержки ресурсов в Spring положен интерфейс `org.springframework.core.io.Resource`
```java
public interface Resource extends InputStreamSource {
	boolean exists();
	default boolean isReadable() {
		return true;
	}
	default boolean isOpen() {
		return false;
	}
	default boolean isFile() {
		return false;
	}
	URL getURL() throws IOException;
	URI getURI() throws IOException;
	File getFile() throws IOException;
	default ReadableByteChannel readableChannel() throws IOException {
		return Channels.newChannel(getInputStream());
	}
	long contentLength() throws IOException;
	long lastModified() throws IOException;
	Resource createRelative(String relativePath) throws IOException;
	@Nullable
	String getFilename();
	String getDescription();

}
```
В `Resource` интересен метод `createRelative(String)`, в котором получается новый эзмепляр `Resource` по относительному пути к тому экземпляру, для которого он вызывается.<br/>
И хотя можно создать свою реализацию, но обычно применяются встроенные:
* `FileSystemResource`
* `ClassPathResource`
* `UrlResource`

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 259_

## ResourceLoader, DefaultResourceLoader и ApplicationContext
Для обнаружения и получения экземлпяров типа `Resource` в Spring применяется другой интерфейс `org.springframework.core.io.ResourceLoader` и его стандратная реализация `DefaultResourceLoader`<br/>
Однако, обычно не приходится работать непосредственно с `DefaultResourceLoader` а вместо этого используется другая реализация `ResourceLoader` - `ApplicationContext`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 259_

[Назад к Spring](Spring)