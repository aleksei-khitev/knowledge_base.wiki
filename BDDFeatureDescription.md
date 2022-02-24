# Features, Stories, Acceptance criteria Description in BDD
## First option
> In order to **achieve a business goal or deliver business value**<br/>
As a **stakeholder**<br/>
I want **something**<br/>

> In order to **achieve a business goal or deliver business value**

What business outcomes are you trying to achieve?

> As a **stakeholder**

Who needs it

> I want **something**

What must you do to help achieve this outcome?<br/>
_BDD in Action, p.36_

## Second option
> As a **stakeholder**
I want **something**
So that **I can achieve some business goal**

_BDD in Action, p.36_

## Feature to Story
Далее фича с достаточно общим описанием разбивается на story по схожему принципу

> Story: **Short Description**
In order to **achieve a business goal or deliver business value**<br/>
As a **stakeholder**<br/>
I want **something**<br/>

_BDD in Action, p.36_

## Stories to Acceptance criteria
> Given **a context**
When **something happens**
Then **you expect some outcome**

_BDD in Action, p.39_

## Feature file в Gherkin (Cucumber)
```feature
Feature: Все конверсии сразу

  Как PM
  Я хочу посчитать все конверсии сразу
  Чтобы предоставить метрику руководству

  Scenario: Считать конверсию, имея все данные
    Given Имея 60 целевых лидов, 77 записей на пробные, 40 состоявшихся пробных, 8 оплат
    When Я считаю конверсию
    Then Я получаю результат:
    """
    Из целевого лида в состоявшиеся пробные = 40.0/60.0*100 = 66.7%
    Из целевого лида в оплату = 8.0/60.0*100 = 13.3%
    Из проведенного пробного в оплату = 8.0/40.0*100 = 20.0%
    Из записей на пробные в оплату = 8.0/77.0*100 = 10.4%
    Из записи на пробное в проведенное пробное = 40.0/77.0*100 = 51.9%
    """
```
_BDD in Action, p.120_

[Назад к TechSkills](TechSkills)