# Static code Analysis with SoanrQube
* SonarQuber server
* Sonar scanner

## SonarQube Server
```
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192

$docker container run -d -p 9000:9000 sonarqube:10.1.0-community
```

## Config project
File sonar-project.properties
```
sonar.projectKey=demo
sonar.projectName=demo
sonar.projectVersion=1.0

sonar.sources=src
sonar.java.source=src/main/java
sonar.java.binaries=build/classes
sonar.language=java
sonar.sourceEncoding=UTF-8

sonar.junit.reportPaths=build/test-results
```

## Docker compose with [Sonar scanner cli](https://github.com/SonarSource/sonar-scanner-cli-docker)
```
version: '3'
services:
  sonarscanner:
    image: sonarsource/sonar-scanner-cli
    environment:
      - SONAR_HOST_URL=http://188.166.216.162:9000
      - SONAR_LOGIN=admin
      - SONAR_PASSWORD=xitgmLwmp
      - SONAR_PROJECT_BASE_DIR=/app
    volumes:
      - ./back-springboot2:/app
```