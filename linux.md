# Linux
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

## Доступы для ключей и конфига ssh
```sh
chmod 400 ~/.ssh/some_key
chmode 644 ~/.ssh/config
```

## Proxy через bastion или другой сервер
```conf
Host bastion_name
    User [username to go through bastion or another system]
    HostName [bastion or another system to go through]

Host target_server
        User [target server username]
        HostName [target server]
        IdentityFile [.pem key file to connect to target server]
        ProxyCommand C:\Windows\System32\OpenSSH\ssh.exe bastion_name -W %h:%p
        ServerAliveInterval 120
        ServerAliveCountMax 2
```

## Туннель SSH
```conf
Host oracle_tunnel_snapshot
        User [username to go through bastion or another system]
        HostName [bastion or another system to go through]
        IdentityFile [.pem key file to connect to target server]
        LocalForward [localport to be used] [target server]:[target server port]
        ServerAliveInterval 120
        ServerAliveCountMax 2   
```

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