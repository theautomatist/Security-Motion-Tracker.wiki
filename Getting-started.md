

# Docker-Compose <img  align="right" height="50"  src="https://miro.medium.com/max/1400/1*JUOITpaBdlrMP9D__-K5Fw.png"  >
***

This [Docker Image](https://hub.docker.com/repository/docker/carlkuhligk/securitymotiontracker) supports:
* linux/386
* linux/amd64
* linux/arm/v5
* linux/arm/v7
* linux/arm64

Attention! MariaDB is supported by **amd64** and **arm64 only**.


[Example](https://github.com/CarlKuhligk/Security-Motion-Tracker/blob/master/src/server/docker-compose.yml):

```yml
version: '3.3'
#########################
# SERVICE CONFIGURATION #
#########################
services:
# M A R I A  D B #
  mariadb:
    image: mariadb:10.7
    restart: unless-stopped
    container_name: mariadb
    environment:
      - MARIADB_ROOT_PASSWORD=${DB_ROOT}
      - MARIADB_USER=${DB_USER}
      - MARIADB_PASSWORD=${DB_PASSWORD}
      - MARIADB_DATABASE=security_motion_tracker
      - TZ=Europe/Berlin
    ports:
    - 3306:3306
    networks:
      securitytracker_internal:
          aliases:
                  - mariadb
    volumes:
      - securitytracker-sql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin" ,"ping", "-h", "localhost"]
      timeout: 20s
      retries: 10
  # P H P  M Y  A D M I N #
  phpmyadmin:
    image: phpmyadmin:5.1.3-apache
    restart: unless-stopped
    container_name: phpmyadmin
    depends_on:
      mariadb:
        condition: service_healthy
    
    ports:
      - 8888:80
      
    networks:
      securitytracker_internal:

    environment:
      - PMA_HOST=mariadb
# S E C U R I T Y T R A C K E R #
  app:
    image: carlkuhligk/securitymotiontracker:latest
    container_name: securitytracker
    restart: unless-stopped

    ports:
    # website
      - 80:80
    # websocket
      - 8080:8080
    networks:
      securitytracker_public:
          ipv4_address: ${SERVER_IP}
      securitytracker_internal:
    environment:
      - MYSQL_HOST=mariadb
      - MYSQL_USER=${DB_USER}
      - MYSQL_PASSWORD=${DB_PASSWORD}
      - TZ=Europe/Berlin

#########################
# NETWORK CONFIGURATION #
#########################
networks:
    securitytracker_internal:
        driver: bridge
        
    securitytracker_public:
        driver: ipvlan
        driver_opts:
            parent: ${ETHERNET_ADAPTER}
            ipvlan_mode: l2
        ipam:
            config:
                - subnet: ${SUBNET}
                  gateway: ${GATEWAY}

#########################
# STORAGE CONFIGURATION #
#########################

volumes:
  securitytracker-sql-data:


```

## Required environment variables
* SERVER_IP
* SUBNET
* GATEWAY
* ETHERNET_ADAPTER

Example environment file 'config.env':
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


