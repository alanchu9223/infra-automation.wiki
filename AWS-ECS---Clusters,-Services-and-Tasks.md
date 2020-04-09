# DevOps Infrastructure: Section 8: Docker on Amazon Using ECS and ECR (Udemy) 
Goal = 10:45 Start
11:30 Docker intro
12:30 ECS Part 1 and 2
1:30  Demo
2:30  Done

# Docker Intro

## 1. Docker for AWS - Development
1. Build Docker Image Manually 
- docker build (local) using a docker hub base image
```
docker build .
```
2. Run Docker Image 
- docker compose (local)

## 2. Docker for AWS - Staging/Production
1. Build Docker Image Automatically 
- Build a custom docker image using CircleCI
2. Push Docker Image into Docker Image Repo 
- Push the image into Amazon ECR using CircleCI
3. Run Docker Image 
- Load image from ECR and run it on ECS Cluster using CircleCI

## 3. Basic Docker file - nodeJS app
Dockerfile
```
FROM node:4.6
WORKDIR /app
ADD ./app
RUN npm install
EXPOSE 3000
CMD npm start
```
./index.js
```
const express = require('express')
const app = express()
const port = 3000
app.get('/', (req, res) => res.send('Hello World!'))
app.listen(port, () => console.log(`Example app listening at http://localhost:${port}`))
```
./package.json
```
"scripts": {
    "start":"node index.js"
  },
"engines": {
    "node":"^4.6.1"
  },
"dependencies":{
    "express":"^4.14.0"
  }
}
```
