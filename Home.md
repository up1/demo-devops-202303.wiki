# Workshop
* Docker
* [Docker Swarm](https://github.com/up1/course-introduction-docker/tree/master/workshop/swarm)
  * [Architecture](https://docs.docker.com/engine/swarm/how-swarm-mode-works/nodes/)
* Kubernetes
* Helm

## Docker workshop
* Frontend with ReactJS
* Backend with Spring boot 2.x
* Testing
  * [API Testing with Postman](API-testing-with-Postman)
  * [UI Testing with Selenium](UI-Testing-with-Selenium)

### Frontend with ReactJS
```
$cd web-react
$docker image build -t web:1.0 . 
$docker container run -d --name c1 -p 9999:80 web:1.0
```

For development mode
```
$cd web-react
$docker image build -t web:dev -f Dockerfile_dev . 
$docker container run -d -p 5173:5173 web:dev
```

Run with Docker compose
```
$docker compose build frontend
$docker compose up -d frontend
$docker compose ps
```

Access to web
* http://localhost:9999/

### Backend with Spring boot 2.x
* Create Dockerfile

Run
```
$./mvnw test
$./mvnw package -Dmaven.test.skip
$java -jar target/api.jar
```

Run with Docker compose
```
$docker compose build backend
$docker compose up -d backend
$docker compose ps
```

Access to API
* http://localhost:8080/hi

## How to create a Docker image with Java and Spring Boot ?

### Solution 1 :: Copy jar file
```
FROM openjdk:11-jre-slim-buster      
WORKDIR /app                        
COPY ./target/api.jar api.jar       
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "api.jar"]
```

### Solution 2 :: Use multi-stage build
```
FROM openjdk:11-slim-buster as step_01
WORKDIR /app
COPY .mvn .mvn
COPY mvnw .
COPY pom.xml .
COPY src src
# For windows problem :: ./mvnw not found
RUN apt-get update && apt-get install dos2unix -y && dos2unix mvnw && chmod +x mvnw

RUN ./mvnw -B package

FROM openjdk:11-jre-slim-buster
WORKDIR /app
COPY --from=step_01 /app/target/api.jar .
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "api.jar"]
```

### Solution 3 :: Improvement
```
FROM openjdk:11-slim-buster as step_01
WORKDIR /app
COPY .mvn .mvn
COPY mvnw .
COPY pom.xml .
RUN ./mvnw -B dependency:go-offline
COPY src src
RUN ./mvnw -B package

FROM openjdk:11-jre-slim-buster
WORKDIR /app
COPY --from=step_01 /app/target/api.jar .
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "api.jar"]
```

### Solution 4 :: Working with [Docker cache with mount](https://docs.docker.com/engine/reference/builder/#run---mount)
```
FROM openjdk:11-slim-buster as step_01
WORKDIR /app
COPY .mvn .mvn
COPY mvnw .
COPY pom.xml .
COPY src src
RUN --mount=type=cache,target=/root/.m2,rw ./mvnw -B package

FROM openjdk:11-jre-slim-buster
WORKDIR /app
COPY --from=step_01 /app/target/api.jar .
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "api.jar"]
```

### Solution 5 :: Spring Boot 3  and GraalVM support
* [GraalVM Native Image Support](https://docs.spring.io/spring-boot/docs/current/reference/html/native-image.html)
* [Build packs](https://buildpacks.io/)

## Integrate Frontend and Backend
* nginx :: Reverse proxy

nginx.conf
```
worker_processes 1;

events {
    worker_connections 1024;
}

http {
    server {
        listen 80;
        server_name localhost;
        root  /usr/share/nginx/html;
        include /etc/nginx/mime.types;

        location / {
            try_files $uri /index.html;
        }

        location /api {
            rewrite /api/(.*) /$1  break;
            proxy_pass http://backend:8080;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

Dockerfile of Frontend
```
FROM node:16-alpine3.16 as step01
WORKDIR /app
COPY package.json package.json
RUN npm install
COPY . .
RUN npm run build

# Multi stage build
FROM nginx:1.23.3
COPY --from=step01 /app/dist /usr/share/nginx/html
COPY --from=step01 /app/nginx.conf /etc/nginx/nginx.conf
```

### Run with docker compose
docker-compose.yml
```
version: '3'
services:
  frontend:
    build: 
      context: ./web-react
    ports:
      - 8888:80
  
  backend:
    build: 
      context: ./back-springboot2
```

Run
```
$docker compose build
$docker compose up -d
$docker compose ps
$docker compose logs --follow
```

Testing
* http://localhost:8888/
* http://localhost:8888/api
* http://localhost:8888/api/hi


### Referene Websites
* https://www.springcloud.io/post/2022-02/docker-layer-spring-boot
* https://blog.frankel.ch/faster-maven-builds/2/
* https://www.somkiat.cc/note-improve-maven-in-docker/





