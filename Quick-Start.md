### Prerequisites

Install docker and docker-compose on machine you want carrier to be installed

Ports required for minimal installation to work:

80/443 - basic port where Galloper will be serving (443 is recommended if you concerned with security at transfer and have a valid and piblic DNS name)

8086 - InfluxDB port

3100 - Loki port for logs aggregartion

6379 - Redis as task brocker

4444 - WebDriver port for UI performance


## Installation from sources

Clone [carrier-io](https://github.com/carrier-io/carrier-io) repository to server where you plan to install Carrier instance

1. Select proper installation scripts within `installation_scripts/` folder - SSL or NO_SSL depends on your installation preferences
2. Create `carrier` folder within `/opt`, i.e. `mkdir /opt/carrier`
3. Copy content of selected folder to `/opt/carrier`, i.e. `cp -R installation_scripts/ssl/* /opt/carrier/` (Assuming you are within cloned folder)
4.  edit .env file accoring to your domain/installation:
    1. You'd need to modify at least `APP_HOST` and `CARRIER_PATH` to make it work.
        1. `APP_HOST` is URL of your machine including protocol (e.g. http://server)  
        2. `CARRIER_PATH` is the path on your machine where you saved content of `installation_scripts/` i.e. `/opt/carrier`
    2. `SSL Only:` you would need to modify `APP_DOMAIN`
    3. Production deployment requires also change of `REDIS_PASSWORD`, `INFLUX_USERNAME` and `INFLUX_PASSWORD`
5. `SSL Only:` edit `/opt/carrier/traefik/traefik.toml` with valid email for letsencrypt
6. run `docker-compose up -d` within `/opt/carrier` folder
7. After some time (required for all objects to boot ~5 minutes) you need to run bootstrap.sh script to set up some necessary configuration 
(You need to replace the influx user and influx password with the ones you specified in the .env file).
8. After that you can access your deployment through browser

default login is `user` with password `user`

to configure auth you need to access http://YOUR_IP/auth/admin and use credentials `carrier\carrier`


## Configuration of interceptor (scale unit)

As easy as export couple of vars and run a single container

```
export REDIS_PASSWORD=password
export CPU_CORES=`nproc --all`
export FULLHOST=<hostname of carrier>

docker run -d --rm -v /var/run/docker.sock:/var/run/docker.sock \
	   -e CPU_CORES=$CPU_CORES -e REDIS_PASSWORD=$REDIS_PASSWORD \
     -e REDIS_HOST=$FULLHOST getcarrier/interceptor:latest
```
       
## Minimal System Requirements

Server | CPU | RAM | HDD
------- | ---- | ---- | ----
carrier | 4 | 16Gb | 200Gb
interceptor | 1 | 3Gb | 20Gb
