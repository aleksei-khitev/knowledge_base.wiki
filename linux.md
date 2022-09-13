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

## Выключение логина через plex
В файле `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml` добавить `allowedNetworks`
```xml
<?xml version="1.0" encoding="utf-8"?>
<Preferences 
	allowedNetworks="192.168.1.0/255.255.255.0" 
	...
/>
```
[Статья](https://support.plex.tv/articles/200890058-authentication-for-local-network-access/)

## Отслючение wifi
```sh
sudo iwconfig wlan0 txpower off
```

[Назад к Tech Skills](TechSkills)