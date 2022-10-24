You can run Quantum in either production, developer, or debug mode:

###Production Mode###

* app runs source code inside the docker container
* security credentials passed via environment at startup

### Developer Mode

* app runs source code on the host / shared volume 
* security credentials passed via environment at startup

## Debug Mode

* app runs locally on the host
* security credentials read from local config file
