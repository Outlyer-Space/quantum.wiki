# Admin Guide

This page documents how to install and admin Quantum.

## Installation

There are multiple ways to run quantum for different use scenarios:

1. _Demonstration_ - see [Quick Start](https://github.com/Outlyer-Space/quantum/blob/main/README.md) in the main README file
1. _Development_ - see [DevGuide wiki](https://github.com/Outlyer-Space/quantum/wiki/Dev-Guide) for setup instructions
1. _Production_ - follow the steps in this guide below

### Prerequisites

The following are required:

* **Container Registry** - a registry to hold the production image (Docker Hub, Azure Container Registry, Amazon Elastic Container Registry, etc.).
* **MongoDB** - quantum supports both co-hosted (local) MongoDB community edition, and remote clusters (AWS Atlas, Azure Cosmos). The development setup runs MongoDB in a second docker container via Docker Compose, but for production use a separate database deployment is recommended.
* **Host / Service** - a host machine to run the quantum docker image, usually a virtual Linux machine or container application service (Amazon, Azure, Google, etc.)
* **Proxy Server** - the quantum docker image exposes port 3000; in production use it is assumed that quantum runs behind a proxy that provides SSL access, load balancing, etc. The proxy (nginx, apache) can be on the docker host itself, a load balancer if deployed in a cluster, or the proxy included with a cloud-based container application service. Basic configuration templates are in the 'proxy' folder.

Optional services:

* **Key Vault** - store/auto-load secrets when spooling up containers in a cluster/pipeline
* **Domain Registrar** - use a custom domain for the production URL
* **OIDC Provider** - single sign on (SSO) authentication (Google, Microsoft)

### Build & Test

1. **docker build** - build the docker image for production use.  

    ```bash
    docker build --pull -f docker/Dockerfile.azure -t quantum_azure:latest .
    ```

2. **secrets.env** - prepare the secrets file with your production credentials at `/secrets.env` to tell quantum how to connect to the database and what user authentication ("Mongo", "Microsoft", or "Google") to use. Test the production image on a local machine before pushing it to the container registry. Below is an example using a remote MongoDB and Quantum's internal (email based) authentication.

    ````text
    # Node running mode
    NODE_ENV=production

    # Database credentials
    MONGO_DB_URL=mongodb://cosmos-quantum.mongo.cosmos.azure.com:10255/
    MONGO_DB_USR=cosmos-quantum
    MONGO_DB_PWD=my_super_secret_production_database_master_password

    # User authentication
    AUTH_PROVIDER=Mongo
    AUTH_TENANT_ID=
    AUTH_CALLBACK_URL=
    AUTH_CLIENT_ID=sys.admin@localhost
    AUTH_CLIENT_SECRET=2infinity
    ````

3. **docker run** - test/debug the image on your local machine.  
Run the image locally, exposing ports and loading your secrets file into the environment. The image includes a "live" ssh port to enter the container for debugging. The default credentials are hard coded in the `/docker/Dockerfile` but the port (2222) should not be exposed in your final deployment. If you want to retain SSH access in the  cloud deployment, update the Dockerfile to use key access instead.

    ```bash
    # run the container mapping SSH/node (host:container) + env vars
    docker run -d \
        --name quantum_azure \
        --env-file ./secrets.env \
        -p 3000:3000 \
        -p 2222:22 \
        quantum_azure:latest

    # check docker logs
    docker logs quantum_azure

    # test ssh connection
    ssh devuser@127.0.0.1 -p 2222 # pwd: Password123!

    # common diagnostic commands
    pm2 status
    pm2 logs --lines 20
    ps aux | grep sshd
    ```

### Deploy

1. **docker push** - push the final/tested production image to your container registry

    ```bash
    # Export credentials to env variables & login
    ACR_URL=<mycr.azurecr.io>
    ACR_USR=<mycr_user>
    ACR_PWD=<mycr_password>

    docker login $ACR_URL -u $ACR_USR -p $ACR_PWD

    # Set image parameters & push it
    IMG=quantum                 # image name
    TAG=latest                  # or a version like v1.2.3

    docker tag quantum_azure:${TAG} ${ACR_URL}/${IMG}:${TAG}
    docker push ${ACR_URL}/${IMG}:${TAG}

    # confirm image can be pulled
    docker pull ${ACR_URL}/${IMG}:${TAG}
    ```

2. **cloud deploy** - run the production image on a server
   Set the environment variables from secrets.env and run the production image on your desired production host. The details depend on    what deployment you use. The first signed-in user is created with the admin (MD) role. If the dbase was previously created, delete it before switching to OAUTH/SSO or no admin privileges will be given.

3. **Jenkins pipeline** - maintain your deployment  
   Quantum is still in active development. If you want to maintain your deployment with the latest available, use a CI/CD pipeline to automate the process. An example Jenkins file is included under `/conf/Jenkinsfile`


## Administration

### User Roles - the first time a user logs in they will be given the "VIP" (observer) role only. Use the User Admin menu (top-right) to assign additional roles.