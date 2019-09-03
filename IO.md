# Ввод/Вывод
* [File: операции с файлами, каталогами и применение FilenameFilter](FileAndFilenameFilter)
* [Stream](Steam)
* [Reader / Writer](ReaderAndWriter)
* [RandomAccessFile](RandomAccessFile)

## Разделение у Stream и Reader/Writer
Ввод и вывод в Java разделены на 2 части - одни осуществляют ввод, а другие - вывод.<br/>
Вследствии примененного наследования все классы, производные от базовых классов `InputStream` или `Reader` имеют методы с именами `read(...)` для чтения одиночных байтов илимассивов байтов.<br/>
Аналогично, все классы унаследованные от `OutputStream` или `Writer` имеют методы с именами `write(...)`<br/>
Эти методы редко используются напрямую. Чаще применяются более удобные _декарированные_ подклассы (в которых классы "наслаиваются" друг на друга для получения необходимой функциональности).<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 734_

## Соотвествие InputStream/OutputStream и Reader/Writer
| Поток | Reader/Writer |
| --- | --- |
| `InputStream` | `Reader`<br/>Адаптер: `InputStreamReader` |
| `OutputStream` | `Writer`<br/>Адаптер: `OutputStreamWriter` |
| `FileInputStream` | `FileReader` |
| `FileOutputStream` | `FileWriter` |
| `StringBufferInputStream`<br/>_deprecated_ | `StringReader` |
| - | `StringWriter` |
| `ByteArrayInputStream` | `CharArrayReader` |
| `ByteArrayOutputStream` | `CharArrayWriter` |
| `PipedInputStream` | `PipedReader` |
| `PipedOutputStream` | `PipedWriter` |

_Эккель Б. Философия Java. 4-е полное изд. Стр. 740-741_

## Соотвествие FilterInputStream/FilterOutputStream и Reader/Writer
| Поток | Reader/Writer |
| --- | --- |
| `FilterInputStream` | `FilterReader` |
| `FilterOutputStream` | `FilterWriter` |
| `BufferedInputStream` | `BufferedReader`<br/>Также есть метод для чтения строк `readLine()` |
| `BufferedOutputStream` | `BufferedWriter` |
| `DataInputStream` | Использовать `DataInputStream`<br/> |
| `PrintStream` | `PrintWriter` |
| `LineNumberInputStream` | `LineNumberReader` |
| `StreamTokenizer` | `StreamTokenizer` (конструктор с `Reader`) |
| `PushBackInputStream` | `PushBackReader` |

_Эккель Б. Философия Java. 4-е полное изд. Стр. 741_

## Зачем нужна буферизация
Буферизация применяется при вводе/выводе практически всегда.<br/>
Если попробовать прочитать файл без нее, можно увидеть,насколько ее отсутствие скажется на производительности - скорость чтения уменьшится в несколько раз.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 746_

[Назад к Java 6](CoreJava)