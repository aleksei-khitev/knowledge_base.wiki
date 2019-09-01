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

## Создание файла, переименование, удаление с помощью File
```java
String testFile_1 = "/home/aleksei_khitev/test_1.txt";
        String testFile_2 = "/home/aleksei_khitev/test_2.txt";
        File testFile = new File(testFile_1);
        System.out.println("testFile.exists before creation: " + testFile.exists());
        System.out.println("testFile.createNewFile: " + testFile.createNewFile());
        System.out.println("testFile.exists after creation: " + testFile.exists());
        System.out.println("testFile.renameTo: " + testFile.renameTo(new File(testFile_2)));
        System.out.println("testFile.getName after renaming: " + testFile.getName());
        System.out.println("is exists test_1.txt: " + new File(testFile_1).exists());
        System.out.println("is exists test_2.txt: " + new File(testFile_2).exists());
        System.out.println("testFile.delete: " + testFile.delete());
        System.out.println("is exists test_1.txt: " + new File(testFile_1).exists());
        System.out.println("is exists test_2.txt: " + new File(testFile_2).exists());
        System.out.println("testFile.delete: " + new File(testFile_2).delete());
        System.out.println("is exists test_1.txt: " + new File(testFile_1).exists());
        System.out.println("is exists test_2.txt: " + new File(testFile_2).exists());
```
Вывод:
```
testFile.exists before creation: false
testFile.createNewFile: true
testFile.exists after creation: true
testFile.renameTo: true
testFile.getName after renaming: test_1.txt
is exists test_1.txt: false
is exists test_2.txt: true
testFile.delete: false
is exists test_1.txt: false
is exists test_2.txt: true
testFile.delete: true
is exists test_1.txt: false
is exists test_2.txt: false
```
*Важно:* после переименование, у старого `File` остался внутри путь к файлу до переименования.<br/>
Операции к нему будут давать результат, как у несуществующего файла.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 733_

## Создание каталогов и пути, удаление каталогов с содержиым и без с помощью File
```java
File testDir = new File("/home/aleksei_khitev/test_dir");
        System.out.println("testFile.exists before creation: " + testDir.exists());
        System.out.println("testFile.mkdir: " + testDir.mkdir());
        System.out.println("testFile.exists after creation: " + testDir.exists());
        System.out.println("testDir.isDirectory: " + testDir.isDirectory());
        System.out.println(testDir.delete());
        System.out.println("testFile.exists after remove: " + testDir.exists());
        File testSubDir = new File("/home/aleksei_khitev/test_dir/sub_dir");
        System.out.println("testSubDir.exists before creation: " + testSubDir.exists());
        System.out.println("testSubDir.mkDirS: " + testSubDir.mkdirs());
        System.out.println("testSubDir.exists before creation: " + testSubDir.exists());
        System.out.println("testSubDir.getAbsolutePath: " + testSubDir.getAbsolutePath());
        System.out.println("testFile.exists after mkdirs and before deletion: " + testDir.exists());
        System.out.println("testDir.delete with subdir inside: " + testDir.delete());
        System.out.println("testFile.exists after deletion: " + testDir.exists());
        System.out.println("testSubDir.exists after parent deletion: " + testSubDir.exists());
        System.out.println("testSubDir.delete: " + testSubDir.delete());
        System.out.println("testDir.delete without anything inside: " + testDir.delete());
        System.out.println("testFile.exists after deletion: " + testDir.exists());
        System.out.println("testSubDir.exists after parent deletion: " + testSubDir.exists());
```
Вывод:
```
testFile.exists before creation: true
testFile.mkdir: false
testFile.exists after creation: true
testDir.isDirectory: true
false
testFile.exists after remove: true
testSubDir.exists before creation: true
testSubDir.mkDirS: false
testSubDir.exists before creation: true
testSubDir.getAbsolutePath: /home/aleksei_khitev/test_dir/sub_dir
testFile.exists after mkdirs and before deletion: true
testDir.delete with subdir inside: false
testFile.exists after deletion: true
testSubDir.exists after parent deletion: true
testSubDir.delete: true
testDir.delete without anything inside: true
testFile.exists after deletion: false
testSubDir.exists after parent deletion: false
```
Метод `mkdirs` создает и родительский каталог, если надо, и подкаталог<br/>
Если в каталоге что то есть, то его удаление не произойдет (и вернет `false`)<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 733_

[Назад к Java 6](CoreJava)