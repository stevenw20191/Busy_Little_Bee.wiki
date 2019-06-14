- **Difference between Docker and VirtualMachine**
   - VirtualMachine is virtual OS based on same hardware
   - Docker is virtual Application (container) based on same OS

- **Docker Objects:** docker-Image, Docker-Containers, docker-volumns, docker-nerwork and docker-plugins

- **When try to run app(for example, "hello-world" - just print one line), Docker will take the following steps:**
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub (Repository) (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

**- Benefit of Docker**
   - More easy to deploy code.
   - Docker enables us to separate our applications our your infrastructure

**- Useful Link:**
  - [https://docs.docker.com/engine/docker-overview/](https://docs.docker.com/engine/docker-overview/)
  - [https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes)
  - https://docs.docker.com/get-started/[https://docs.docker.com/get-started/](https://docs.docker.com/get-started/)

**- How to delete docker image and container on Mac:**
  - https://docs.docker.com/docker-for-mac/space/
**- Docker on Mac have difference with on Linux**
  - On Mac, docker deamon will start real virtual machine to simulate linux

**- Common docker commands:**
1. docker build -t test-data/flyway . 
   -> build docker image named as test-data/flyway from dockerfile in same folder.
2. docker run --env password=${DB_PASSWD} --env databasehost=${DB_HOST_URL} test-data/flyway
   -> run docker image "test-data/flyway", and pass two environment variables, in below dockerfile, "ENTRYPOINT" can use these variables:
   ENTRYPOINT ["sh", "-c","/flyway-5.2.4/flyway -user=MigrationUser -password=$password -url=jdbc:mysql://$databasehost:3306 -sqlMigrationPrefix=v -X -schemas=test_schema migrate"]
3. docker ps 
  -> List all container which is running
4. docker exec -it xxxxxxx (container ID) /bin/bash
  -> enter into one container
5. docker images ls -a
  -> list all images
6. docker containers ls -a
  -> list all containers

**- How to find more docker images, from docker hub, like:**
  https://hub.docker.com/_/ubuntu (for example, to find ubuntu image)