### Prerequisites

Install docker and docker-compose on machine you want carrier to be installed

Ports required for minimal installation to work:

80/443 - basic port where Galloper will be serving (443 is recommended if you concerned with security at transfer and have a valid and public DNS name)

8086 - InfluxDB port

3100 - Loki port for logs aggregartion

5672 - Redis as task brocker

4444 - WebDriver port for UI performance


## Local installation

Use [Installer](https://github.com/carrier-io/installer/blob/master/README.md)

## Installation in Clouds (AWS, AZURE, GCP)

[Installation in Clouds guide](https://github.com/carrier-io/carrier-io/wiki/Installation-in-Clouds)

## Configuration of interceptor (scale unit)

[Interceptor config](https://github.com/carrier-io/carrier-io/wiki/Performance-Testing.-Distributed-Mode)
       
## Minimal System Requirements

Server | CPU | RAM | HDD
------- | ---- | ---- | ----
carrier | 8 | 32Gb | 200Gb
interceptor | 1 | 3Gb | 20Gb
