#API testing with Postman
* [newman](https://www.npmjs.com/package/newman)

## Run newman
```
$newman run collection.json
```

## Run [newman with docker](https://learning.postman.com/docs/collections/using-newman-cli/newman-with-docker/)
* [Docker image](https://hub.docker.com/r/postman/newman/)



```
$cd api-test
$sh run.sh
```

or 

```
$docker container run --rm -t \
   -v $(pwd)/devops-api.postman_collection.json:/etc/newman/demo.json \
   postman/newman run demo.json
```

## Run with Docker compose
```
$docker compose build api_test
$docker compose up api_test
```