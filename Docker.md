The project includes a docker compose script to start the three needed containers:

- postgres database
- external webserver (a simple webserver in python 3 which responds a random percentage)
- api-rest-challenge spring boot api


The postgres database container is based on a public docker image from postgres:15.2-alpine.

The external webserver docker image is published [here](https://hub.docker.com/repository/docker/piacentini08/external-service/general).

You can download it executing the following:
```
docker pull piacentini08/external-service:latest
```

The external api-rest-challenge docker image is published [here](https://hub.docker.com/repository/docker/piacentini08/api-rest-challenge/general).

You can download it executing the following:
```
docker pull piacentini08/api-rest-challenge:latest
```

The docker images can also be locally built and published using [this script](https://github.com/fpiacentini08/api-rest-challenge/blob/main/scripts/buildAndPushDockerFiles.sh).

```
./scripts/buildAndPushDockerFiles.sh
```