# Getting started developing Decap

Once you clone the Decap repository, what to do next?

## Build the webapp

The Decap webapp is the main Kubernetes application that gets
deployed into the cluster to execute builds.

```
$ cd web
```

Build the Decap OSX and Linux binaries

```
$ make
```

The OSX binary is useful for local development, and is configured
via command options to override the normal in-container defaults.

The Linux binary is baked into the Docker container that would
normally get deployed into the cluster as part of the _decap_
replication controller.

### Testing

You can stop short of building the binaries by executing tests only

```
$ make test
```

### Packaging into a container

Package Decap in a Docker container

```
$ make container
```

This creates a container with the Decap binary and static frontend
content in /static.

### Push the container to DockerHub

By default, the container is pushed to DockerHub account _ae6rt_.
Change the account in the Makefile

```
DOCKER_USER := yourdockerhubusername
```

```
$ make push
```

### Deploy the webapp into the Kubernetes cluster

In the top level directory of the repository there is a script _start-decap.sh_

```
#!/bin/sh

set -ux

kubectl create -f k8s-resources/decap-namespaces.yaml
kubectl --namespace=decap create -f k8s-resources/decap-secrets.yaml
kubectl --namespace=decap-system create -f k8s-resources/decap-secrets.yaml
kubectl create -f k8s-resources/decap.yaml 
```

The only file that needs editing here is
_k8s-resources/decap-secrets.yaml_.  This file needs to be updated
to reference your Github OAuth2 credentials, and your AWS _decap_
user access id and secret.  Once that's done, deploy the application into the cluster

```
$ sh start-decap.sh
```

```
$ kubectl --namespace=decap-system  get pods
NAME          READY     STATUS    RESTARTS   AGE
decap-j9smp   2/2       Running   0          1h
```

## Build the build container

The build container is the container that the Decap webapp will
launch to actually execute your builds.

From the top level of the repository, cd into _build-container_ and make and push this container.

Again, modify the Dockerhub user as you did for the webapp container in the Makefile

```
# Change this to your DockerHub user when developing decap
DOCKER_USER := yourdockerhubusername
```

```
$ cd build-container
$ make push
```

You will most likely want to create another container with this
container as a base, as you'll want tools and state baked into your
build container that the base container lacks.

The build container has baked into it simple AWS tooling to push
console logs and build artifacts to S3, and build metadata to
DynamoDb.  This tooling is Go app located in main.go in the
build-container directory.


