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
_Eric Matthes, Python Crash Course, 2nd Edition, p.35_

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

## Удаление элемента из списка
```python
>>> characters
['эндемеон', 'Каснер', 'зантар', 'филеон', 'леон', 'эмеон']
>>> del characters[1]
>>> characters
['эндемеон', 'зантар', 'филеон', 'леон', 'эмеон']
```
Остальные элементы сдвигаются
_Eric Matthes, Python Crash Course, 2nd Edition, p.39_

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
