This page documents how to install and admin Quantum. 

## Installation
### minimal dev setup

 * install mongdb on localhost
 * clone the github repo
 * run ./start.sh debug

### minimal use setup

 * setup mongodb server (e.g. Atlas)
 * clone the github repo
 * create secrets.env from template
 * configure proxy server
 * run ./start.sh pm2

### production setup (single server)

 * setup mongodb server (e.g. Atlas)
 * clone the github repo
 * run ./setup.sh to buiild docker image
 * create secrets.env from template
 * configure proxy server
 * run ./start docker

### production setup (server cluster)

 * setup mongodb server (e.g. Atlas)
 * clone the github repo
 * run ./setup.sh to buiild docker image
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