# Edge Service

[![Commit Stage](https://github.com/Antonio-p466/edge-service/actions/workflows/commit-stage.yml/badge.svg)](https://github.com/Antonio-p466/edge-service/actions/workflows/commit-stage.yml)

the api gateway for polar bookshop. its the one entry point, it sends /books/** to catalog-service and handles the stuff every request needs on the way.

## What it does
- routes /books/** to catalog-service. the url comes from CATALOG_SERVICE_URL, localhost:9001 by default, http://catalog-service in kubernetes
- GET requests that fail with a 5xx or a connection error get retried up to 3 times
- a circuit breaker opens after half of the last 20 calls failed. while its open GET falls back to an empty 200 and POST to 503
- rate limiting in redis, 10 requests a second with bursts up to 20, one bucket per logged in user and one shared bucket for everyone not logged in
- sessions are kept in redis under polar:edge so any replica knows who is logged in
- login with keycloak through openid connect. /oauth2/authorization/keycloak starts it, /user shows who is logged in, POST /logout also ends the keycloak session
- the users access token is passed on to catalog-service with TokenRelay

## Requirements
- Java 21
- Docker for the tests (they start redis with testcontainers)
- redis and keycloak from polar-deployment to run it

## Build and run
```
./gradlew build
./gradlew bootRun
```
runs on http://localhost:9000. keycloak is at http://polar-keycloak:8080, so polar-keycloak has to point to 127.0.0.1 in /etc/hosts when running it on your own computer.

## Image and kubernetes
- ./gradlew bootBuildImage makes the image with buildpacks
- k8s/ has the deployment and service, tilt up deploys it to minikube and forwards 9000
- the commit stage builds and tests, checks the manifests with kubeconform, and on main publishes ghcr.io/antonio-p466/edge-service:latest
