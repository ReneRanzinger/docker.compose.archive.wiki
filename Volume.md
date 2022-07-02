Commands related to docker volumes. In a Linux system volumes are usual located in _/var/lib/docker/volumes/_. 

** List all volumes**

`docker volume ls`

** Remove a volume**

`docker volume rm <volume-id>`

** Remove unused volumes**

`docker volume prune`

Please note: This will remove all unused volumes and can lead to data loss.

