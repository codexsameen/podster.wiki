Welcome to the podster wiki!

This wiki will contain stuff that could be useful in the course of the development and deployment process. It works as a running documentation of the system.

# Docker

## Cleanup
Docker provides a single command that will clean up any resources — images, containers, volumes, and networks — that are dangling (not associated with a container):
`docker system prune`

## Connect to container shell
You can connect to a running container to check if the docker filesystem is in sync with your local one by using shell commands such as `ls`. Opening a shell to a connected container involves two steps:
1. Find the container ID of the running container using `docker ps -a`
2. Attach to shell using `docker exec -it <container-id> /bin/sh`