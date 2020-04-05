261: Build a back-end that consists of REDIS-API-Database, then connect it to a load balancer

262: Installation of docker

263: Docker resources

# 264: Build Dockerfile
``` 
# FROM node:10-jessie
CMD ["/bin/bash"]
```
docker build -t superawesomecontainer .
docker run -it superawesomecontainer

Note that the base container image is being cached in the local machine - next time it will build faster

# 266: Docker Commands
* docker build -t superawesomecontainer .
* docker run -it <container> .      [Run container]
* docker run -it -d <container> .   [Run container background]
* docker ps                         [List running containers]
* docker exec -it <process-id> bash [Run container command]
* docker stop <process-id>          [Stop container]

# 267: WorkDIR
```
FROM node:10-jessie
WORKDIR /usr/src/smart-brain-api
COPY ./ ./
RUN npm install
```
CMD ["/bin/bash"]


* docker run -it -p 3000:3000 <container>  [Map the port of the container to the host]

 