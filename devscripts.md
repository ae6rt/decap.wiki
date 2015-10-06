## Common dev scripts

commonrc looks like this

```
set -ux

USER=vagrant
PASSWORD=vagrant
MASTER_IP=10.245.1.2
```
### Get teams

```
. commonrc

curl  -u ${USER}:${PASSWORD} -k https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/teams  | jq 
```

### Get projects

```
. commonrc

curl  -u ${USER}:${PASSWORD} -k https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/projects | jq .
```

### Reload build-scripts

```
. commonrc

curl -i -k -u ${USER}:${PASSWORD} -d "anyvalue" https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/hooks/buildscripts
```

### Manually execute a build

```
. commonrc

curl -i -k -u ${USER}:${PASSWORD} -X POST https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/builds/ae6rt/hello-world-java?branch=master
```

### Get builds on a project

```
. commonrc 

curl  -u ${USER}:${PASSWORD} -k https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/builds/ae6rt/dynamodb-lab?since=0 | jq 
```

### Get refs on a project

```
. commonrc

curl -k -u ${USER}:${PASSWORD} https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/projects/ae6rt/hello-world-java/refs | jq
```

### Simulate a git-push to induce a build

```
. commonrc

curl -i -k -u ${USER}:${PASSWORD} --data-binary @github-master.json -H"X-Github-Event: push" https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/hooks/github
```

where the json input is

```
{
  "ref": "refs/heads/master",
  "repository": {
    "id": 35129377,
    "name": "hello-world-java",
    "full_name": "ae6rt/hello-world-java",
    "owner": {
      "name": "ae6rt",
      "email": "ae6rt@users.noreply.github.com"
    }
  }
}
```

### Tail the webapp container logs

```
#!/bin/bash

set -ux

kubectl --namespace=decap-system  get --no-headers pods | awk '{if ($3 == "Running") { print "kubectl --namespace=decap-system logs -f " $1 " -c decap" } else { print $3 } }'  | sh
```

### Tail a build pod log

```
kubectl --namespace=decap logs -f $1 -c build-server
```

### Redeploy the webapp

Presumably you have pushed a new webapp container to Dockerhub and now you want to deploy it.  

```
#!/bin/bash

set -ux

kubectl  --namespace=decap-system scale --replicas=0 rc decap
sleep 1
kubectl  --namespace=decap-system scale --replicas=1 rc decap
```

