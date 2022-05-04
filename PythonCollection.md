# Коллекции
## Создание списка
```python
>>> characters = ["эмеон","зантар","филеон"]
>>> characters
['эмеон', 'зантар', 'филеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.34_

## Вывод списка
```python
>>> characters = ["эмеон","зантар","филеон"]
>>> print(characters)
['эмеон', 'зантар', 'филеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.50_

## Проверка того, что список не пустой (но не существование переменной!)
```python
>>> characters = []
>>> if characters: print("список не пустой")
...
>>> characters = ["эмеон", "эндемеон"]
>>> if characters: print("список не пустой")
...
список не пустой
```
Однако, если этой переменной нет, то будет ошибка
```python
>>> del characters
>>> if characters: print("список не пустой")
...
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'characters' is not defined
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.87_

## Получение элемента списка
```python
>>> characters
['эмеон', 'зантар', 'филеон']
>>> characters[0].title()
'Эмеон'
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.34_

## Получение последнего элемента
```python
>>> characters
['эмеон', 'зантар', 'филеон']
>>> characters[-1].title()
'Филеон'
```
Если список пустой, это приведет к ошибке
```python
>>> characters = []
>>> characters[-1]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.35, 47_

## Элементы с конца
```python
>>> characters
['эмеон', 'зантар', 'филеон']
>>> characters[-2].title()
'Зантар'
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.35_

## Изменение элемента списка
```python
>>> characters
['эмеон', 'зантар', 'филеон']
>>> characters[0] = "эндемеон"
>>> characters
['эндемеон', 'зантар', 'филеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.37_

## Добавление элемента в список
```python
>>> characters
['эндемеон', 'зантар', 'филеон']
>>> characters.append("леон")
>>> characters.append("эмеон")
>>> characters
['эндемеон', 'зантар', 'филеон', 'леон', 'эмеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.37_

## Вставка элемента в позицию в списке
```python
>>> characters
['эндемеон', 'зантар', 'филеон', 'леон', 'эмеон']
>>> characters.insert(1, "Каснер")
>>> characters
['эндемеон', 'Каснер', 'зантар', 'филеон', 'леон', 'эмеон']
```
Остальные элементы сдвигаются
_Eric Matthes, Python Crash Course, 2nd Edition, p.38_

## Удаление элемента из списка по индексу
```python
>>> characters
['эндемеон', 'Каснер', 'зантар', 'филеон', 'леон', 'эмеон']
>>> del characters[1]
>>> characters
['эндемеон', 'зантар', 'филеон', 'леон', 'эмеон']
```
Остальные элементы сдвигаются
_Eric Matthes, Python Crash Course, 2nd Edition, p.39_

## Удаление элемента из списка по значению
```python
>>> characters
['эндемеон', 'филеон', 'леон']
>>> characters.remove("леон")
>>> characters
['эндемеон', 'филеон']
```
Метод `remove()` удаляет только первый найденный элемент в списке<br/>
Для удаления всех вхождений, нужно использовать цикл<br/>
_Eric Matthes, Python Crash Course, 2nd Edition, p.41-42_

## Вытягивание последнего элемента (получение и удаление) из списка
```python
>>> characters
['эндемеон', 'зантар', 'филеон', 'леон', 'эмеон']
>>> print(f"Last character is {characters.pop().title()}")
Last character is Эмеон
>>> characters
['эндемеон', 'зантар', 'филеон', 'леон']
```
По аналогии со стеком
_Eric Matthes, Python Crash Course, 2nd Edition, p.39_

## Вытягивание элемента из определенной позиции в списке
```python
>>> characters
['эндемеон', 'зантар', 'филеон', 'леон']
>>> print(f"Second character is {characters.pop(1).title()}")
Second character is Зантар
>>> characters
['эндемеон', 'филеон', 'леон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.40_

## Сортировка списка
```python
>>> characters
['эндемеон', 'филеон']
>>> characters.sort()
>>> characters
['филеон', 'эндемеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.43_

## Сортировка списка в обратном порядке
```python
>>> characters
['филеон', 'эндемеон']
>>> characters.sort(reverse=True)
>>> characters
['эндемеон', 'филеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.44_

## Получение сортированного вида списка без изменения порядка в самом списке
```python
>>> characters
['эндемеон', 'филеон']
>>> print(sorted(characters))
['филеон', 'эндемеон']
>>> characters
['эндемеон', 'филеон']
```
И аналогично, для обратной сортировки `sorted(characters, reverse=True)`<br/>
_Eric Matthes, Python Crash Course, 2nd Edition, p.44_

## Применение к списку обратного порядке следования элементов (не сортировка)
```python
>>> characters
['эмеон', 'зантар', 'филеон', 'каснер', 'эндемеон', 'меладан']
>>> characters.reverse()
>>> characters
['меладан', 'эндемеон', 'каснер', 'филеон', 'зантар', 'эмеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.45_

## Размер списка
```python
>>> characters
['меладан', 'эндемеон', 'каснер', 'филеон', 'зантар', 'эмеон']
>>> len(characters)
6
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.45_

## range() - создание нумерованного списка
```python
for value in range(3,9): print(value)
```
3
4
5
6
7
8
```
Диапазон создается включая левое значение и не включая правую границу<br/>
_Eric Matthes, Python Crash Course, 2nd Edition, p.57_

## range() с определенным шагом
3-ий аргумент отвечает за шаг при создании диапазона
```python
>>> for value in range(3,9,2): print(value)
...
3
5
7
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.58_

## min(), max(), sum() - агрегация над списком чисел
```python
>>> digits = [1, 2, 3, 4, 5, 6, 7, 8, 9, 0]
>>> min(digits)
0
>>> max(digits)
9
>>> sum(digits)
45
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.59_

## Создание списка с помощью генератора
```python
>>> doubled = [value*2 for value in range(1,9)]
>>> doubled
[2, 4, 6, 8, 10, 12, 14, 16]
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.60_

## Срезы списка
```python
>>> characters = ["эмеон","зантар","филеон","каснер","леон","меладан"]
>>> characters[0:3]
['эмеон', 'зантар', 'филеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.61_

## Срез с пропуском левой или правой границы
Если не указать левую границу, python начнет с начала списка<br/>
Если не указать правую границу, python выберет до последнего элемента
```python
>>> characters = ["эмеон","зантар","филеон","каснер","леон","меладан"]
>>> characters[:3]
['эмеон', 'зантар', 'филеон']
>>> characters[3:]
['каснер', 'леон', 'меладан']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.61-62_

## Срез последних n-элементов списка
```python
>>> characters = ["эмеон","зантар","филеон","каснер","леон","меладан"]
>>> characters[-2:]
['леон', 'меладан']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.62_

## Копирование списка
```python
>>> characters = ["эмеон","зантар","филеон","каснер","леон","меладан"]
>>> copy = characters[:]
>>> copy.sort()
>>> copy
['зантар', 'каснер', 'леон', 'меладан', 'филеон', 'эмеон']
>>> characters
['эмеон', 'зантар', 'филеон', 'каснер', 'леон', 'меладан']
```
Если этого не сделать, переменные будут ссылаться на один и тот же список в памяти
```python
>>> characters
['эмеон', 'зантар', 'филеон', 'каснер', 'леон', 'меладан']
>>> wrong_copy = characters
>>> characters.reverse()
>>> characters
['меладан', 'леон', 'каснер', 'филеон', 'зантар', 'эмеон']
>>> wrong_copy
['меладан', 'леон', 'каснер', 'филеон', 'зантар', 'эмеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.63_

## Tuples (Кортежи). Неизменяемые списки
Определяется как список, но вместо `[` и `]` идут `(` и `)`
```python
>>> dimentions = (800, 600)
>>> dimentions
(800, 600)
>>> dimentions[0] = 1200
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.65-66_

## Tuples из одного элемента
Чтобы сделать кортеж из одного элемента, нужно обязательно поставить запятую, так как python определяет, что перед ним кортеж именно по наличию запятой в круглых скобках
```python
>>> one_element_tuple = (5,)
>>> one_element_tuple
(5,)
>>> one_element = (5)
>>> one_element
5
>>> for value in one_element_tuple: print(value)
...
5
>>> for value in one_element: print(value)
...
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'int' object is not iterable
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.66_

## Перезапись кортежа
Изменить значения в кортеже можно только пересоздав его
```python
>>> dimentions
(800, 600)
>>> dimentions = (1200, 800)
>>> dimentions
(1200, 800)
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.67_

## Итератор
В python3
```python3
>>> i = iter(arr)
>>> i.next()
>>> i.__next__()
1
>>> i.__next__()
2
>>> i.__next__()
3
>>> 
```
В python2 - просто `next()`<br/>
_Прохоренок Н.А. Python. Самое необходимое. Стр.28_

## Итерация в for
```python3
>>> for i in arr:
	print(i)

	
1
2
3
>>> for i in "Строка":
	print(i)

	
С
т
р
о
к
а
>>> 
```
_Прохоренок Н.А. Python. Самое необходимое. Стр.28_

[Назад к TechSkills](TechSkills)
