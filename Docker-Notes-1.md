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

Note: npm start to execute the application

# 270: Docker compose

docker-compose.yml

```
version: "3.6"

services:
  smart-brain-api:
    container_name: backend
    # image: node:10-jessie
    build: ./
    command: npm start
    working_dir: /usr/src/smart-brain-api
    ports:
      - "3000:3000"
```
 
* docker-compose build
* docker-compose up [TO RUN ALL SERVICES]
* docker-compose down [TP SHUT DOWN ALL SERVICES]
* docker-compose run smart-brain-api [TO RUN A SELECTED SERVICE]
* Install morgan to perform logging: npm install morgan, app.use(morgan("combined"))

# 271: Docker compose part 2
```
    volumes:
      - ./:/usr/src/smart-brain-api
```
* volumes allow the system to access the filesystem
* console.log messages can be observed by nodemon, and displays on the log output for tracing events
* docker-compose exec smart-brain-api bash

# 275: Docker compose part 4
```version: "3.6"

services:
  smart-brain-api:
    container_name: backend
    build: ./
    command: npm start
    working_dir: /usr/src/smart-brain-api
    environment:
      POSTGRES_URI: postgres://sally:secret@postgres:5432/smart-brain-docker
    links:
      - postgres
    ports:
      - "3000:3000"
    volumes:
      - ./:/usr/src/smart-brain-api
  postgres:
    image: postgres
    ports:
      - "5432:5432"
    build: ./
    command: npm start
    working_dir: /usr/src/smart-brain-api
    environment:
      POSTGRES_USER: sally
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: smart-brain-docker
      POSTGRES_HOST: postgres

    volumes:
      - ./:/usr/src/smart-brain-api

```
# 276: Docker compose part 5
