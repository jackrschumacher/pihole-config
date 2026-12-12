# network-config
* PiHole Allowlists and other configurations

|Device name|Device|OS|Date deployed|Deployed?|
|:--------:|:--------:|:-----:|:-----:|:-----:|
|pihole-Local|[Raspberry Pi 5 8 GB](https://www.raspberrypi.com/products/raspberry-pi-5/?variant=raspberry-pi-5-8gb)|Ubuntu 26.04 LTS|12/6/2026|&#x2611;|


## Lists used
|List used|Publisher|Link|PiHole-Local|
|:--------:|:--------:|:-----:|:-----:|
|Default|Default|[Link](https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts)|&#x2611;|
|Big OSID|OSID|[Link](https://big.oisd.nl)|&#x2611;|
|Small OSID|OSID|[Link](https://small.oisd.nl)|&#9746;|
|Allowlist|jackrschumacher & [anudeepND](https://raw.githubusercontent.com/anudeepND/whitelist/refs/heads/master/domains/whitelist.txt)|[Link](https://github.com/jackrschumacher/network-config/blob/main/Pi-hole/whitelist/whitelist.txt)|&#x2611;|
|Light|jackr|[Link](https://raw.githubusercontent.com/jackrschumacher/network-config/refs/heads/main/Pi-hole/blocklist/light.txt)|&#x2611;|

## Pi-Hole Resources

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

