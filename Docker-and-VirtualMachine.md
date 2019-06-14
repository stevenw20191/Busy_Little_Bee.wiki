- Difference between Docker and VirtualMachine
   - VirtualMachine is virtual OS based on same hardware
   - Docker is virtual Application (container) based on same OS

- Docker Objects: docker-Image, Docker-Containers, docker-volumns, docker-nerwork and docker-plugins

- When try to run app(for example, "hello-world" - just print one line), Docker will take the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub (Repository) (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

- Benefit of Docker
   - More easy to deploy code.
   - Docker enables us to separate our applications our your infrastructure

- Useful Link:
  - [https://docs.docker.com/engine/docker-overview/](https://docs.docker.com/engine/docker-overview/)
  - [https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes)
  - https://docs.docker.com/get-started/[https://docs.docker.com/get-started/](https://docs.docker.com/get-started/)

- How to delete docker image and container on Mac:
  - https://docs.docker.com/docker-for-mac/space/
- Docker on Mac have difference with on Linux
  - On Mac, docker deamon will start real virtual machine to simulate linux