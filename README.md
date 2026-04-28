
# Deploy with docker compose

This repository contains a Docker Compose file that sets up services for Open OnDemand (https://github.com/OSC/ondemand).

To **build** the services: 
navigate to the directory containing the `docker-compose.yml` file and run:

`docker-compose build --no-cache`

To **start** the services: 

- **build** and navigate to the directory containing the `docker-compose.yml` file then run:
  - `docker-compose up`
- visit localhost
- login to ondemand
  - username: hpc.user
  - password: password


To **stop** the services: 

`docker-compose down`

# Deploy on minikube (local K8s cluster)

Assuming the docker images have been build, add the images to minikube's local cache.
For each image run:

`minikube cache add <image_name>`

You can see the docker images with: `docker image ls`

To *deploy* to minikube, navigate to the directory `k8s` and run:

`kubectl apply -f .`

Forward the port for onDemand:

`kubectl port-forward service/ondemand 8080:8080`

- visit localhost:8080
- login to ondemand
  - username: hpc.user
  - password: password

## Requirements
- Docker
- Docker Compose
- minikube
- kubectl
