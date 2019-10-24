# Optional
## Разные варианты создания Optional
| Способ | Комментарий |
| --- | --- |
| `Optional<Car> optCar = Optional.empty()` | Пустой |
| `Optional<Car> optCar = Optional.of(car)` | С существующим объектом |
| `Optional<Car> optCar = Optional.ofNullable(car)` | С объектом, который может быть `null` |

_Urma R.G,.... Java 8 in Action: Lambdas, streams, and functional-style programming. Page 292_

## Optional.map()
Метод `map()` схож с одноименным методом в `stream`.<br/>
Если `Optional` пуст, то ничго не произойдет
```java
class Team {
    private Developer developer;
    private Optional<BusinessAnalyst> businessAnalyst;
    private Optional<QaEngineer> qaEngineer;

    Team(Developer developer, Optional<BusinessAnalyst> businessAnalyst, Optional<QaEngineer> qaEngineer) {
        this.developer = developer;
        this.businessAnalyst = businessAnalyst;
        this.qaEngineer = qaEngineer;
    }

    Developer getDeveloper() { return developer; }
    Optional<BusinessAnalyst> getBusinessAnalyst() { return businessAnalyst; }
    Optional<QaEngineer> getQaEngineer() { return qaEngineer; }
}
```
```java
public class TeamObserver {
    public static void main(String[] args) {
        mapExample(prepareNullTeam());
        mapExample(prepareTeamWithDeveloperOnly());
    }

    private static void mapExample(Optional<Team> team) {
        System.out.println("--- mapExample ---");
        System.out.println(team.map(Team::getDeveloper));
        System.out.println(team.map(Team::getBusinessAnalyst));
        System.out.println(team.map(Team::getQaEngineer));
        System.out.println("------");
    }

    private static Optional<Team> prepareNullTeam() {
        return Optional.empty();
    }

    private static Optional<Team> prepareTeamWithDeveloperOnly() {
        return Optional.of(new Team(new Developer(), Optional.empty(), Optional.empty()));
    }
...
```
Вывод
```
--- mapExample ---
Optional.empty
Optional.empty
Optional.empty
------
--- mapExample ---
Optional[ru.akhitev.kb.java8.optional.Developer@7ba4f24f]
Optional[Optional.empty]
Optional[Optional.empty]
------
```
_Urma R.G,.... Java 8 in Action: Lambdas, streams, and functional-style programming. Page 293_

## Optional.flatMap()

_Urma R.G,.... Java 8 in Action: Lambdas, streams, and functional-style programming. Page 294-296_

[Назад к Java 8](CoreJava)