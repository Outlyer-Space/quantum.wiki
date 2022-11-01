This page documents how to install and admin Quantum. 

# Deployment Modes
You can run Quantum in either production, developer, or debug mode:

* Production Mode - app runs source code inside the docker container
* Developer Mode - app runs source code from host shared volume inside docker
* Debug Mode - app runs locally on the host

# Authentication & Secrets
Works with Microsoft (AzureAD), Google, or email/pwd stored in MongoDB. 

 * Run time configuration is passed as environment variables.
 * Default environment is set in the /start.sh script file.
 * A custom config should be saved in the secrets.env file.

# Database Setup
Supports both co-hosted (local) MongoDB community edition, and remote clusters on Mongo Atlas service (recommended for production).

## Mongo (local)

 * Uses the credentials in the start.sh to create the 1st user
 * User: sys.admin@localhost, Pass: 2infinity
 * Create a 'secrets.env' file to change the default values

# Proxy Server

It is assumed that quantum runs behind a proxy that provides SSL access.
The proxy (nginx, apache) can be the docker host, or a load balancer if
deployed in a cluster. Configuration templates are in the 'proxy' folder.