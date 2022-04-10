

# Docker-Compose <img  align="right" height="50"  src="https://miro.medium.com/max/1400/1*JUOITpaBdlrMP9D__-K5Fw.png"  >
***

This [Docker Image](https://hub.docker.com/repository/docker/carlkuhligk/securitymotiontracker) supports:
* linux/386
* linux/amd64
* linux/arm/v5
* linux/arm/v7
* linux/arm64

Attention! MariaDB is supported by **amd64** and **arm64 only**.

[Example compose file](https://github.com/CarlKuhligk/Security-Motion-Tracker/blob/master/src/server/docker-compose.yml):

## Required environment variables
* SERVER_IP
* SUBNET
* GATEWAY
* ETHERNET_ADAPTER

[Example environment file](https://github.com/CarlKuhligk/Security-Motion-Tracker/blob/master/src/server/config.env) 'config.env':
```yml
DB_ROOT="secret"
DB_USER="securitymotiontracker"
DB_PASSWORD="NGyOxz_.8jfzBp_E"

SERVER_IP=192.168.0.144
SUBNET=192.168.0.0/24
GATEWAY=192.168.0.1
ETHERNET_ADAPTER=ens1
```

## Run the app

```console
docker-compose --env-file config.env up -d  
```


# portainer.io <img  align="right" height="50"  src="https://www.portainer.io/hs-fs/hubfs/PortainerTM-blue-landscape-small-web-300px.png?width=300&name=PortainerTM-blue-landscape-small-web-300px.png">
## Add a new Stack

<img  align="center" height="300"  src="https://github.com/CarlKuhligk/Security-Motion-Tracker/blob/master/doc/Install%20with%20portainer.io/opera_mRsRzE7O4z.png">

## Settings up the stack, using Git repository

<img  align="center" height="800"  src="https://github.com/CarlKuhligk/Security-Motion-Tracker/blob/master/doc/Install%20with%20portainer.io/XREwUi18D8.png">

## Import environment variables

Donwload 'config.env' file [here](https://raw.githubusercontent.com/CarlKuhligk/Security-Motion-Tracker/master/src/server/config.env) for the next steps.

<img  align="center" height="500"  src="https://github.com/CarlKuhligk/Security-Motion-Tracker/blob/master/doc/Install%20with%20portainer.io/rd0M1i85kf.png">


