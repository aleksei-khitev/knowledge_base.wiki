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

[Назад к Java 6](CoreJava)