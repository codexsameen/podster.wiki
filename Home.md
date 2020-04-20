Welcome to the podster wiki!

This wiki will contain stuff that could be useful in the course of the development and deployment process. It works as a running documentation of the system.

# Docker

## Cleanup
Docker provides a single command that will clean up any resources — images, containers, volumes, and networks — that are dangling (not associated with a container):
`docker system prune`

## Removing container
Use the docker ps command with the -a flag to locate the name or ID of the containers you want to remove:
````
docker ps -a
````

````
docker rm <ID_or_Name>
````

## Connect to container shell
You can connect to a running container to check if the docker filesystem is in sync with your local one by using shell commands such as `ls`. Opening a shell to a connected container involves two steps:
1. Find the container ID of the running container using `docker ps -a`
2. Attach to shell using `docker exec -it <container-id> /bin/sh`

## Installing NPM packages
Make sure you are in `/podster/podster-react-web` folder and take down the running container before installing and use the `--save` flag when installing new packages. For example, to install `<package_name>`:
`npm install --save <package_name>`. After that, go back to `/podster` folder and bring up the app using `docker-compose` as usual. 

Troubleshooting: If the new dependency is not compiling, try these steps:
-  `cd /podster/podster-react-web` then `npm start` and verify app compiles to rule out any non-Docker related issues.
- Verify the new dependency has been added to `/podster/podster-react-web/package.json` and connect to the shell of the running container and check this has been mirrored. 
- Remove the container (see section 'Removing container' above) and use `docker-compose` to bring it up again.