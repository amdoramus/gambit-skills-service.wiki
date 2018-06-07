## Cloning the Repos
To clone this repository, change directory to the desired location and run: 

`git clone https://github.com/revalution/gambit-skills-service.git`

You will also need to run the following commands to clone the projects that must be run at the same time as Question Service:

`git clone https://github.com/revalution/gambit-discovery-service.git`

`git clone https://github.com/revalution/gambit-gateway-service`

`git clone https://github.com/revalution/gambit-config-server`

## Setting environment variables
### Windows

* Control Panel, view by small icons
* System
* On the sidebar, Advanced System Settings
* Advanced tab
* Near the bottom, Environmental Variables...

### Mac
Programs in macs have a limited scope for environment variables

* Right-click on a project
* Run As...
* Run Configurations
* For each new run configuration, set the Environment variable in the Environment tab

### What are the environment variables?
For the username and password configuration repo variables, and for the Kafka location, ask somebody with permission.

`CONFIG_HOME`
`http://localhost:8888`

`CONFIG_REPO_USERNAME`

`CONFIG_REPO_PASSWORD`

`CONFIG_REPO_URL`
`https://gitlab.com/revalution/gambit-configuration.git`

`EUREKA_HOME`
`http://localhost:8761/eureka`

`KAFKA_URL`