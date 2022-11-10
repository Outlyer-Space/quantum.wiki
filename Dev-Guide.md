This guide covers how to contribute to the development of Quantum. Please use GitHub Issue Tracking for issues, bug reports, feature requests, etc. To make a submission, 

* Ensure it hasn't been previously reported by searching [Issues](./quantum/issues).
* If you open a new issue, use a descriptive title, steps to reproduce, expected and actual behavior. Include code samples, screenshots wherever needed.

# Pre-requisites / Dev Setup

* Install Git, e.g. `yum install -y git`
* Install Docker (https://docs.docker.com/engine/installation/)
* Install MongoDB on your desktop/server (https://docs.mongodb.com/manual/administration/install-community/).

# Style Guides
Please run ESLint on your files and resolve any issues:

`$ cd quantum/node`
`$ npx eslint <filename>`

Additional style guidance can be found here:

* [Angular v1 Guide](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md)
* [Javascript Guide](https://google.github.io/styleguide/jsguide.html)
* [CSS+JS Guide](https://github.com/airbnb/javascript/tree/master/css-in-javascript)
* [HTML5 Guide](https://www.w3schools.com/html/html5_syntax.asp)

# Folder Structure

    quantum
    |
    |- docker                               : docker build files
    |
    |- node                                 : quantum NodeJS application
    |  |- app                               : frontend app
    |  |  |- css                            : CSS style files
    |  |  |- fonts                          : fonts files
    |  |  |- js                             : AngularJS folder
    |  |  |  |- components                  : AngularJS components
    |  |  |  |- controllers                 : the main controller
    |  |  |  |- services                    : AngularJS services
    |  |  |    
    |  |  |- media                          : logos, icons, images
    |  |  |- scripts                        : JS scripts(Bootstrap, etc.)
    |  |  |- views                          : HTML pages rendered with EJS
    |  |
    |  |- config
    |  |  |- config.js                      : dynamic config from environment
    |  |  |- role.js                        : defines available operator roles
    |  |
    |  |- server                            : backend server
    |  |  |- controllers                    : API route controller functions
    |  |  |- models                         : MongoDB schema models
    |  |  |- routes.js                      : API routes for the application
    |  |  
    |  |- package.json                      : package requirements (install with "npm install")
    |
    |- proxy
    |  |-apache.conf                        : apache host proxy config
    |  |-nginx.conf                         : nginx  host proxy config
    |
    |- test                                 : test framework (karma) & example procedures
    |
    |- LICENSE
    |- README.md
    |
    |- secrets.env                           : db & oidc access credentials (saved to env)
    |- setup.s                               : install prereqs & build image (requires sudo)
    |- start.sh                              : start docker container / application
    |- stop.sh                               : stop docker container / application


# Code Structure

    start.sh
    |- ./node/server.js
        |- ./node/config/config.js
        |- ./node/server/lib/app.js
        |- ./node/server/lib/mongo.js
        |- ./node/server/lib/oidc.js
        |- ./node/server/routes.js
          |
          |- ./node/views/index.ejs
          |
          |- ./node/views/dashboard.ejs
            |
            |- ./node/app/js/components/homepage/homepage.js
            |  |- ./node/app/js/components/homepage/homepage.html
            |
            |- ./node/app/js/components/homepage/userSettings.js
            |- ./node/app/js/components/homepage/adminMenu.js
            |- ./node/app/js/components/procedures/procedure.js
            |- ./node/app/js/components/sections/section.js
            |- ./node/app/js/components/runIndex/running.js
            |- ./node/app/js/components/archivedIndex/archived.js
            |- ./node/app/js/components/runIndex/running.js
            |- ./node/app/js/components/archivedIndex/archivedInstance.js
            |- ./node/app/js/components/runIndex/runningInstance.js
            |- ./node/app/js/components/rightSidebar/rightSidebar.js
            |- ./node/app/js/components/sections/preview.js
            |- ./node/app/js/components/procedures/uploads.js
            |
            |- ./node/app/js/services/userService.js
            |- ./node/app/js/services/procedureService.js
            |- ./node/app/js/services/timeService.js
            |- ./node/app/js/services/dashboardService.js

# DevOps Work Flow
Clone the Quantum github repository in a single folder, such as ~/repositories

    cd ~
    mkdir repositories
    cd repositories
    git clone https://github.com/AudacySpace/quantum.git

## Build/Run Docker Container
Follow steps to build and deploy the container on localhost. Shared Drives feature of Docker is used to create a developer environment, where in the changes in your code are reflected on the docker container running locally on your computer.

    cd ~/repositories/quantum
    docker build -t quantum-app .
    npm install
    docker run -d -t --name quantum --cap-add SYS_PTRACE -v /proc:/host/proc:ro -v /sys:/host/sys:ro -v $(pwd):/node/ -p 80:80 -p 443:443 quantum-app

The UI should be up and running on: https://<span></span>localhost. Click on Login to get started.

Notes:

1. $(pwd) is the present working directory which over here is the path on your local machine to quantum repository. Windows users can replace $(pwd) with the absolute path to the quantum directory.

2. For Windows users, enable Shared Drives in Docker settings to use the above docker run command.

3. Update the environment variables in /server/config/config.env.js in the first "if" block (default values if configuration not present). For Google Authentication, create credentials following this [link](https://developers.google.com/adwords/api/docs/guides/authentication#webapp). Add credentials (client ID and client secret) with the callback URL in the config file. For database connection, it is generic(written below) currently as it assumes that user has a mongo database named "quindar" on localhost on port 27017. Update as needed for your project.

        mongodb://localhost:27017/quindar

    The format to be used for databaseURL is given below

        mongodb://<host IP address>:<host port>/<database name>

## Building new features
1. Create your own branch

        git checkout -b <your_branch_name>

2. Write/Edit the code in your own branch.
3. Manually test the code as changes would be reflected in the browser (https://<span></span>localhost).
4. Add unit test cases by creating or updating the existing .spec.js files. Test them using command as follows:

        npm test

5. Commit the changes using a descriptive commit message.

        git add <filename(s)>
        git commit -m "<commit message>"

6. Update your branch, as they are likely to be changes in the base branch since you started working.

        git checkout master
        git pull --rebase
        git checkout <your_branch_name>
        git rebase master

    Check for the conflicts after rebasing with the latest changes on master.
7. Fork the Quantum repository and push your branch to remote.
8. Issue a pull request for your code changes to be merged with the Quantum repository. Refer this [link](https://help.github.com/articles/creating-a-pull-request-from-a-fork/) for the documentation.

