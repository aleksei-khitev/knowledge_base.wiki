# Строки в Python
## title() - Первые буквы заглавными
```python
>>> name = "something from somewhere"
>>> print(name.title())
Something From Somewhere
>>> print(name)
something from somewhere
```
`title()` не меняет регистр в самой переменной<br/>
_Eric Matthes, Python Crash Course, 2nd Edition, p.20_

## upper() - Все в верхний регистр
```python
>>> name = "something from somewhere"
>>> print(name.upper())
SOMETHING FROM SOMEWHERE
>>> print(name)
something from somewhere
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.20_

## lower() - Все в нижний регистр
```python
>>> name = "Something from Somewhere"
>>> print(name.lower())
something from somewhere
>>> print(name)
Something from Somewhere
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.20_

## Форматированный вывод
```python
>>> first_name = "aleksei"
>>> last_name = "k"
>>> print("{} {}".format(first_name.title(), last_name.title()))
Aleksei K
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.22_

## f-strings
```python
>>> first_name = "aleksei"
>>> last_name = "k"
>>> full_name = f"{first_name.title()} {last_name.title()}"
>>> print(full_name)
Aleksei K
```
_Eric Matthes, Python Crash Course, 2nd Edition, p.21_

[Назад к TechSkills](TechSkills)