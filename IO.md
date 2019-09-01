# Ввод/Вывод
## Получение списка файлов у каталогачерез File
Если `File` является каталогом, то получить список его файлов в виде массива строк можно через метод `list()`
```java
    public static void main(String[] args) {
        File root = new File("/");
        if (root.exists() && root.isDirectory()) {
            System.out.println(Arrays.toString(root.list()));
        }
    }
```
Вывод
```
[lib32, vmlinuz.old, initrd.img.old, boot, proc, tmp, snap, var, initrd.img, development, home, etc, usr, run, cdrom, lost+found, dev, lib64, root, mnt, bin, vmlinuz, lib, opt, sbin, sys, media, srv]
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 724_

## Фильтрация каталогов в File.list() с помощью FilenameFilter
Для фильтрации списка файлов нужно реализовать `FilenameFilter` и добавить его, как аргумент в метод `list()`
```java
public class FileListWithFilenameFilter {
    public static void main(String[] args) {
        File homeDir = new File("/home/aleksei_khitev");
        String[] filteredNames = homeDir.list(new OnlyLogsFilenameFilter());
        System.out.println(Arrays.toString(filteredNames));
    }

    private static class OnlyLogsFilenameFilter implements FilenameFilter {

        @Override
        public boolean accept(File dir, String name) {
            return name.endsWith(".log");
        }
    }
}
```
Вывод:
```
[steam-32470.log, steam-220240.log, steam-298110.log]
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 724-725_

## Некоторые методы File
Имя:
```java
File testFile = new File("/home/aleksei_khitev/test.txt");
```
С содержимым:
```sh
$ tail /home/aleksei_khitev/test.txt
12345
```
| Метод | Пример вывода для файла _test.txt_ |
| --- | --- |
| `testFile.canRead()` | `true` |
| `testFile.canWrite()` | `true` |
| `testFile.getName()` | `test.txt` |
| `testFile.getParent()` | `/home/aleksei_khitev` |
| `testFile.getPath()` | `/home/aleksei_khitev/test.txt` |
| `testFile.getAbsolutePath()` | `/home/aleksei_khitev/test.txt` |
| `testFile.getLength()` | `6` |
| `testFile.isFile()` | `true` |
| `testFile.isDirectory()` | `false` |

_Эккель Б. Философия Java. 4-е полное изд. Стр. 732-733_

## Создание файла, каталога, переименование, удаление с помощью File
```java

```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 733_

[Назад к Java 6](CoreJava)