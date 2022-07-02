Before running docker containers make sure that the docker demon is running in the system. To start it in a Linux system you can use

`sudo systemctl start docker`

## Command reference
* [Image](Image)
* [Container](Container)
* [Network](Network)
* [Volume](Volume) 

## Docker compose
To run a composition of docker containers using docker compose change into the folder with the _docker-compose.yaml_ file. And run

`docker-compose up -d`

The _-d_ options starts the process in detached mode. That means the command line terminal will not be blocked and log message will not be shown.