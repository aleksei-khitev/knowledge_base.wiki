# Локальный merge
```sh
# Создание ветки new-feature из master
git checkout -b new-feature master
# Какие то изменения и commit
git add <file>
git commit -m "СCHange something"
# Переход на ветку В КОТОРУЮ нужно мерджить
git checkout master
# merge ветки
git merge new-feature
# удаление ветки new-feature
git branch -d new-feature
```

[Назад к TechSkills](TechSkills)