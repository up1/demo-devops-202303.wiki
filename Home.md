# Workshop
* Docker
* Kubernetes

## Docker workshop
* Frontend with ReactJS
* Backend with Spring boot 2.x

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


### Backend with Spring boot 2.x
* Create Dockerfile

Run
```
$./mvnw package
$./mvnw spring-boot:run
```

Solution 1 :: Copy jar file
```
FROM openjdk:11-jre-slim-buster      
WORKDIR /app                        
COPY ./target/api.jar api.jar       
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "api.jar"]
```

Solution 2 :: Use multi-stage build
```
FROM openjdk:11-slim-buster as step_01
WORKDIR /app
COPY .mvn .mvn
COPY mvnw .
COPY pom.xml .
COPY src src
RUN ./mvnw -B package

FROM openjdk:11-jre-slim-buster
WORKDIR /app
COPY --from=step_01 /app/target/api.jar .
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "api.jar"]
```

Solution 3 :: Improvement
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

Solution 4 :: Working with [Docker cache with mount](https://docs.docker.com/engine/reference/builder/#run---mount)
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

### Integrate Frontend and Backend
* nginx :: Reverse proxy

nginx.conf
```
```


### Referene Websites
* https://www.springcloud.io/post/2022-02/docker-layer-spring-boot
* https://blog.frankel.ch/faster-maven-builds/2/
* https://www.somkiat.cc/note-improve-maven-in-docker/





