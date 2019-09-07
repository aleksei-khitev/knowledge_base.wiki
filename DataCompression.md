# Сжатие данных
## Классы для сжатия данных
| Класс | Назначение |
| --- | --- |
| `CheckedInpuStream` | Метод `getCheckSum()` возвращает контрольную сумму для любого входного потока `InputStream` |
| `CheckedOutputStream` | Метод `getCheckSum()` возвращает контрольную сумму для любого входного потока `OutputStream` |
| `DeflaterOutputStream` | Базовый класс для классов сжатия данных |
| `ZipoutputStream` | Производит сжатие данныхв формате *ZIP* |
| `GZIPOutputStream` | Производит сжатие данныхв формате *GZIP* |
| `InflaterInputStream` | Базовый класс для классов распаковки данных |
| `ZipInputStream` | Распаковывает сжатые данные, хранящиеся в формате *ZIP* |
| `GZIPInputStream` | Распаковывает сжатые данные, хранящиеся в формате *GZIP* |

_Эккель Б. Философия Java. 4-е полное изд. Стр. 780_

## Архивирование в GZip
Интерфейс сжатия в формате GZIP является наиболее простым и идеально подходит для ситуаций с одним потоком данных, который необходимо уплотнить.
```java
try (FileOutputStream fileOutputStream = new FileOutputStream("/home/aleksei_khitev/test_arch.gz");
     GZIPOutputStream gzipOutputStream = new GZIPOutputStream(fileOutputStream);
     BufferedOutputStream bufferedOutputStream = new BufferedOutputStream(gzipOutputStream)) {
    bufferedOutputStream.write("Test\nlines".getBytes());
} catch (IOException e) {
    e.printStackTrace();
}
```
Результат:
```sh
$ ls | grep "test_a"
test_arch.g
$ gzip -d test_arch.gz
$ tail test_arch 
Test
line
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 781_

[Назад к Stream](Steam)