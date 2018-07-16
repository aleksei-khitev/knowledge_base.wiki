# Linux
## Рекурсивная автозамена и исключением каталогов
```sh
grep -rl --exclude-dir="*.git" "import org.apache.logging.log4j.Logger;" . | xargs sed -i s^"import org.apache.logging.log4j.Logger;"^"import org.apache.logging.log4j.Logger;\nimport
 org.apache.logging.log4j.LogManager;"^g
```

[Назад к Tech Skills](TechSkills)