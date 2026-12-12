# network-config
Network devices, docker containers, and configurations

### Devices

|Device name|Device|OS|Date deployed|Deployed?|
|:--------:|:--------:|:-----:|:-----:|:-----:|
|Raspberry Pi 5|[Raspberry Pi 5 8 GB](https://www.raspberrypi.com/products/raspberry-pi-5/?variant=raspberry-pi-5-8gb)|Ubuntu 26.04 LTS|12/6/2026|&#x2611;|

### Containers

|     Container     |                           Version                            |
| :---------------: | :----------------------------------------------------------: |
|      Pi-hole      | [![Pi-hole](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjackrschumacher%2Fnetwork-config%2Fmain%2FPi-hole%2Fcompose.yml&query=%24.services.pihole.image&label=pi-hole&color=96060C&logo=pihole)](Pi-hole/compose.yml) |
|      Unbound      | [![Unbound](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjackrschumacher%2Fnetwork-config%2Fmain%2FPi-hole%2Fcompose.yml&query=%24.services.unbound.image&label=unbound&color=1E5AA8)](Pi-hole/compose.yml) |
| Speedtest Tracker | [![Speedtest Tracker](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjackrschumacher%2Fnetwork-config%2Fmain%2FSpeedtest%2520Tracker%2Fcompose.yml&query=%24.services.speedtest-tracker.image&label=speedtest-tracker&color=2E7D32&logo=speedtest)](Speedtest%20Tracker/compose.yml) |
|    Uptime Kuma    | [![Uptime Kuma](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjackrschumacher%2Fnetwork-config%2Fmain%2FUptime%2520Kuma%2Fcompose.yml&query=%24.services.uptime-kuma.image&label=uptime-kuma&color=5CDD8B&logo=uptimekuma)](Uptime%20Kuma/compose.yml) |



## Pi-Hole Resources

### Lists used
|List used|Publisher|Link|PiHole-Local|
|:--------:|:--------:|:-----:|:-----:|
|Default|Default|[Link](https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts)|&#x2611;|
|Big OSID|OSID|[Link](https://big.oisd.nl)|&#x2611;|
|Small OSID|OSID|[Link](https://small.oisd.nl)|&#9746;|
|Allowlist|jackrschumacher & [anudeepND](https://raw.githubusercontent.com/anudeepND/whitelist/refs/heads/master/domains/whitelist.txt)|[Link](https://raw.githubusercontent.com/jackrschumacher/network-config/refs/heads/main/Pi-hole/whitelist/whitelist.txt)|&#x2611;|
|Light|jackr|[Link](https://raw.githubusercontent.com/jackrschumacher/network-config/refs/heads/main/Pi-hole/blocklist/light.txt)|&#x2611;|

### Remove database, recreate container

```bash
sudo docker compose down
sudo rm ./etc-pihole/pihole-FTL.db
sudo docker compose up -d
```

### Update Gravity via terminal

```bash
sudo docker exec pihole pihole -g
```

### Speedtest Tracker

#### Generate openSSL `APP_KEY`

```bash
echo "base64:$(openssl rand -base64 32)"
```

