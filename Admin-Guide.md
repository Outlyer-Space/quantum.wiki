This page documents how to install and admin Quantum. 

## Installation

There are four different ways to run the application using the scripts included in the repo. 

### minimal dev setup (NodeJS + MongDB)

 * install mongdb on localhost https://www.mongodb.com/docs/manual/installation/
 * clone the github repo: `git clone https://github.com/Xenon130/quantum.git`
 * run `./start.sh debug`
 * use `Ctrl-C` to shutdown

### minimal use setup (Proxy + PM2 + NodeJS + MongDB)

 * setup mongodb server / service (e.g. Atlas)
 * clone the github repo: `git clone https://github.com/Xenon130/quantum.git`
 * create secrets.env from template
 * configure proxy server
 * run `./start.sh pm2`
 * run `./stop.sh` to shutdown

### docker dev setup (Proxy + docker/source_on_host + PM2 + NodeJS + MongDB)

 * setup mongodb server (e.g. Atlas)
 * setup docker on host: https://docs.docker.com/get-docker/
 * clone the github repo: `git clone https://github.com/Xenon130/quantum.git`
 * run `./setup.sh` to build docker image
 * create secrets.env from template
 * configure proxy server
 * run `./start.sh docker`

### docker production setup (Proxy + docker/source_in_container + PM2 + NodeJS + MongDB, source on HOST)

 * setup mongodb server (e.g. Atlas)
 * setup docker on host: https://docs.docker.com/get-docker/
 * clone the github repo
 * run `./setup.sh` to build docker image
 * upload image to container service
 * create secrets.env from template
 * configure proxy server / ALB
 * deploy container instances


## Authentication & Secrets
Works with Microsoft (AzureAD), Google, or email/pwd stored in MongoDB. 

 * Run time configuration is passed as environment variables.
 * Default environment is set in the /start.sh script file.
 * A custom config should be saved in the secrets.env file.

## Database Setup
Supports both co-hosted (local) MongoDB community edition, and remote clusters on Mongo Atlas service (recommended for production).

### Mongo (local)

 * Uses the credentials in the start.sh to create the 1st user
 * User: sys.admin@localhost, Pass: 2infinity
 * Create a 'secrets.env' file to change the default values

## Proxy Server

It is assumed that quantum runs behind a proxy that provides SSL access.
The proxy (nginx, apache) can be the docker host, or a load balancer if
deployed in a cluster. Configuration templates are in the 'proxy' folder.