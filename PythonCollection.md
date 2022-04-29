# Коллекции
## Создание списка
```python
>>> characters = ["эмеон","зантар","филеон"]
>>> characters
['эмеон', 'зантар', 'филеон']
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.34_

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
