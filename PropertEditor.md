# Редакторый свойств
## PropertyEditor
`PropertyEditor` - это интерфейс, предназначенный для взаимного преобразования типов внутреннего представления значений свойств и типов String.<br/>
Изначально, ввод значений свойств String и последующего преобраования в нужный тип.<br/>
Механизм `PropertyEditor` позволяет вместо искусственного создания целого ряда свойств String  в компонентах можно определить редакторы свойств, чтобы управлять процессом преобразования заданный строковых значений в нужный типы.<br/>
Редакторый свойств входят в состав spring-beans`<br/>
Наиболее употребительные редакторы свойств:
* ByteArrayPropertyEditor
* CharacterEditor
* ClassEditor
* CustomBooleanEditor
* CustomCollectionEditor
* CustomDateEditor
* FileEditor
* InputStreamEditor
* LocaleEditor
* PatternEditor
* PropertiesEditor
* StringTrimmerEditor
* URLEditor
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 238,245_

## java.beans.PropertyEditor и java.beans.PropertyEditorSupport
В редакторах свойств Spring обеспечивается полная поддержка интерфейса `java.beans.PropertyEditor` и единственный его недостаток в том, что в нем слишком много методов, но начиная с Java5, в JDK предоставляется класс `java.beans.PropertyEditorSupport`, который можно расширить и реализовать только один метод `setAsText()`<br/>
К примеру, класс `org.springframework.beans.propertyeditors.FileEditor`
```java
public class FileEditor extends PropertyEditorSupport {
	// Поле и конструкторы

	@Override
	public void setAsText(String text) throws IllegalArgumentException {...}

	@Override
	public String getAsText() {...}

}
```
```java
public class PropertyEditorSupport implements PropertyEditor {...}
```
```java
public interface PropertyEditor {
    void setValue(Object var1);
    Object getValue();
    boolean isPaintable();
    void paintValue(Graphics var1, Rectangle var2);
    String getJavaInitializationString();
    String getAsText();
    void setAsText(String var1) throws IllegalArgumentException;
    String[] getTags();
    Component getCustomEditor();
    boolean supportsCustomEditor();
    void addPropertyChangeListener(PropertyChangeListener var1);
    void removePropertyChangeListener(PropertyChangeListener var1);
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 246_

[Назад к Spring](Spring)