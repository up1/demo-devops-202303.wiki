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


