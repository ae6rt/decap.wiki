## Common dev scripts

commonrc looks like this

```
set -ux

USER=vagrant
PASSWORD=vagrant
MASTER_IP=10.245.1.2
```
### Get teams

#!/bin/bash

. commonrc

curl  -u ${USER}:${PASSWORD} -k https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/teams  | jq 

### Get projects

```
#!/bin/bash

. commonrc

curl  -u ${USER}:${PASSWORD} -k https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/projects | jq .
```

### Reload build-scripts

```
#!/bin/bash

set -ux

. commonrc

curl -i -k -u ${USER}:${PASSWORD} -d "anyvalue" https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/hooks/buildscripts
```

### Tail a build pod log

```
#!/bin/bash

set -ux

kubectl --namespace=decap logs -f $1 -c build-server
```

### Manually execute a build

```
#!/bin/bash

. commonrc

curl -i -k -u ${USER}:${PASSWORD} -X POST https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/builds/ae6rt/hello-world-java?branch=master
```

### Get refs on a project

```
#!/bin/bash

. commonrc

curl -k -u ${USER}:${PASSWORD} https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/projects/ae6rt/hello-world-java/refs | jq
```

### Simulate a git-push to induce a build

```
#!/bin/bash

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


