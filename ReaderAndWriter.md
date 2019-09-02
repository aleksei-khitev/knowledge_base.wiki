# Reader / Writer
## Причины появления Reader и Writer
`Reader` и `Writer` не являютсязаменой `InputStream` и `OutputStream`<br/>
В отличии от `InputStream` и `OutputStream`, `Reader` и `Writer` позволяют проводить операции символьно-ориентированного ввода/вывода в кодировке Юникод, в то время, как `InputStream` и `OutputStream` являются байтово-ориентироваными<br/>
Помимо работы с Юникодом, классы `Reader` и `Writer` работают быстрее.
_Эккель Б. Философия Java. 4-е полное изд. Стр. 740_

## Классы-"преобразователя" для сочетания "байтовых" и "символьных" классов
Бывают ситуации, когда "байтовые" классы должны использоваться _в сочетании_ с "символьными".<br/>
Для этого в библиотеке появиились классы-"преобразователи".<br/>
К примеру, `InputStreamReader` конвертирует `InputStream` в `Reader`, а `OutputStreamWriter` трансформирует `OutputStream` во`Writer`
_Эккель Б. Философия Java. 4-е полное изд. Стр. 740_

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

[Назад к Вводу/Выводу](IO)