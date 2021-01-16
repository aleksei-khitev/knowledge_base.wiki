# Linux
* [Основные команды](MainTerminalCommands)
* [Рекурсивная автозамена и исключением каталогов](replacementInCatalogsWithExclusion)
* [Смена темы Midnight Commander](MidnightCommanderThemes)
* [Nano Editor](Nano)
* [Screen](Screen)
* [Open Connect and it's DNS](OpenConnectDNS)
* [LOTRO + Steam + Proton](LotroSteamProton)

## Если посла установки Ubuntu не залогиниться
Убрать автологин

## Доступы для ключей и конфига ssh
```sh
chmod 400 ~/.ssh/some_key
chmode 644 ~/.ssh/config
```

## Обновление Plex
```sh
curl https://downloads.plex.tv/plex-keys/PlexSign.key | sudo apt-key add -
```
```sh
echo deb https://downloads.plex.tv/repo/deb public main | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
```
В результате
```sh
deb https://downloads.plex.tv/repo/deb public main
```
```sh
sudo apt-get update
```
```sh
sudo apt-get upgrade
```

[Назад к Tech Skills](TechSkills)