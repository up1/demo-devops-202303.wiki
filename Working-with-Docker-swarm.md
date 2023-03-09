
### Create Docker Swarm
```
$docker swarm init
$docker node ls
```

### See join-token command
```
$docker swarm join-token worker
$docker swarm join-token manager
```

### Deploy stack with docker-compose file (v3+)
```
$docker stack deploy --compose-file docker-compose-deploy.yml demostack
$docker stack services demostack
```

### Scaling service
```
docker service ls
$docker service scale <service name>=<number of replica(s)>

$docker service ls
$docker service ps <service name>
```

### Testing with curl and see result
```
$curl http://localhost:9999
$curl http://localhost:9999/api/hi
```

### Delete services
```
$docker service rm <service name>
```

### Delete stack
```
$docker stack rm demostack
```

### Leave node from Swarm
```
$docker swarm leave --force
```