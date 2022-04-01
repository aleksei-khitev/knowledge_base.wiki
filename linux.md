# Linux
* [Разные варианты получения информации о командах/программах](linuxCmdProgramInfo)
* [Жесткие и символические ссылки](linuxLinks)
* [Работа с псевдонимами](linuxAlias)
----
* [Основные команды](MainTerminalCommands)
* [ssh](ssh)
* [Рекурсивная автозамена и исключением каталогов](replacementInCatalogsWithExclusion)
* [Смена темы Midnight Commander](MidnightCommanderThemes)
* [Nano Editor](Nano)
* [Screen](Screen)
* [Open Connect and it's DNS](OpenConnectDNS)
* [LOTRO + Steam + Proton](LotroSteamProton)

## Если посла установки Ubuntu не залогиниться
Убрать автологин

## Обновление Plex
```sh
curl https://downloads.plex.tv/plex-keys/PlexSign.key | sudo apt-key add -
echo deb https://downloads.plex.tv/repo/deb public main | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
sudo apt-get update
sudo apt-get upgrade
```

## Отслючение wifi
```sh
sudo iwconfig wlan0 txpower off
```

[Назад к Tech Skills](TechSkills)