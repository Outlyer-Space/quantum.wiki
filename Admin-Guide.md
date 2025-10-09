This page documents how to install and admin Quantum. 

## Installation

There are multiple ways to run the application using the scripts included in the repo for different use scenarios:

1. _Demonstration_ - see [Quick Start](https://github.com/Outlyer-Space/quantum/blob/main/README.md) in the main README file
1. _Development_ - see [DevGuide wiki](https://github.com/Outlyer-Space/quantum/wiki/Dev-Guide) for setup instructions
1. _Production_ - follow the steps below


***

### Prerequisites

The following are required:
* **Container Registry** - a container registry to hold the production image (Docker Hub, Azure Container Registry, Amazon Elastic Container Registry, etc.).
* **MongoDB** - quantum supports both co-hosted (local) MongoDB community edition, and remote clusters on Mongo's Atlas service, AWS, Azure Cosmos, etc. The development setup runs MongoDB in a separate docker container via Docker Compose, but for production use a separate database deployment is required. 
* **Host / Service** - a host machine to run the docker image, usually a Linux machine or container application service provided by a cloud service (Amazon, Azure, Google, etc.)
* **Proxy Server** - the quantum docker image exposes port 3000; in production use it is assumed that quantum runs behind a proxy that provides SSL access, load balancing, etc. The proxy (nginx, apache) can be on the docker host itself, a load balancer if deployed in a cluster, or the proxy included with a cloud-based container application service. Basic configuration templates are in the 'proxy' folder.

Optional services:
* **Key Vault** - store secrets and reload them when spooling up a new container in a cluster or build pipeline
* **Domain Registrar** - use a custom domain for the production URL
* **OIDC Provider** - single sign on (SSO) authentication (Google, Microsoft)


***


### Build & Test
1. **docker build** - build the docker image for production use.  

    ```bash
    docker build --pull -f docker/Dockerfile.azure -t quantum_azure:latest .
    ```

2. **secrets.env** - prepare the secrets file with your production credentials.  
The content of the `/secrets.env` file tells quantum how to connect to the database and what authentication mechanism to use. It is required to test the production image on the local machine before pushing it to the container registry. Below is an example using a remote MongoDB and Quantum's internal (email based) authentication.

    ````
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
Run the docker image on your local machine, exposing ports and loading your secrets file into the environment. The image includes a "live" ssh port to enter the container for debugging. The default credentials are hard coded in the `/docker/Dockerfile` but the port (2222) should not be exposed in your final deployment. If you want to retain SSH access in the final cloud deployment update the Dockerfile to use key access instead.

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
    ssh devuser@127.0.0.1 -p 2222

    # common diagnostic commands
    pm2 status
    pm2 logs --lines 20
    ps aux | grep sshd
    
    # list files etc.
    docker ps
    docker exec <container ID> ls -l ../node    
    

    ```

***

### Deploy

1. **docker push** - push the final/tested production image to your container registry

    ```bash
    # Export credentials to env variables & login
    ACR_URL=<mycr.azurecr.io>
    ACR_USR=<mycr_user>
    ACR_PWD=<mycr_password>

    docker login $ACR_URL -u $ACR_USR -p $ACR_PWD

    # Set image parameters & push it
    REGISTRY=outlyernetwork.azurecr.io  # server used for docker login
    REPO=quantum                        # image repository name
    TAG=latest                          # or a version like v1.2.3

    docker tag quantum_azure:${TAG} ${REGISTRY}/${REPO}:${TAG}
    docker push ${REGISTRY}/${REPO}:${TAG}

    # confirm image can be pulled
    docker pull ${REGISTRY}/${REPO}:${TAG}
    ```



2. **cloud deploy** - run the production image on a server   
   Set the environment variables from secrets.env and run the production image on your desired production host. The details depend on what deployment you use, but below is an example of doing this on Azure's Web App Service using [terraform](https://developer.hashicorp.com/terraform):

    ```terraform
    # App Service Plan
    resource "azurerm_service_plan" "plan" {
      location            = azurerm_resource_group.usw.location
      resource_group_name = azurerm_resource_group.usw.name
      name                = "outlyer-quantum"
      os_type             = "Linux"
      sku_name            = "S1"
    }

    # Linux Web App (container host)
    resource "azurerm_linux_web_app" "webapp" {
      name                = azurerm_service_plan.plan.name
      location            = azurerm_resource_group.usw.location
      resource_group_name = azurerm_resource_group.usw.name
      service_plan_id     = azurerm_service_plan.plan.id

      site_config {
        application_stack {
          docker_image_name        = "quantum:latest"
          docker_registry_url      = "https://${azurerm_container_registry.acr.login_server}"
          docker_registry_username = azurerm_container_registry.acr.admin_username
          docker_registry_password = azurerm_container_registry.acr.admin_password
        }
      }

      app_settings = {
        NODE_ENV = "production"

        MONGO_DB_URL = local.MONGO_DB_URL
        MONGO_DB_USR = local.MONGO_DB_USR
        MONGO_DB_PWD = local.MONGO_DB_PWD

        AUTH_PROVIDER      = "Mongo"
        AUTH_TENANT_ID     = ""
        AUTH_CALLBACK_URL  = ""
        AUTH_CLIENT_ID     = "sys.admin@localhost"
        AUTH_CLIENT_SECRET = "2infinity"
      }
    }

    # Output (website URL)
    output "quantum_host_url" {
      description = "Application URL of the deployed container"
      value       = "http://${azurerm_linux_web_app.webapp.default_hostname}"
    }
    ```

3. **Jenkins pipeline** - maintain your deployment  
   Quantum is still in active development. If you want to maintain your deployment with the latest available, use a CI/CD pipeline to automate the process. An example Jenkins file is included under `/conf/Jenkinsfile`



