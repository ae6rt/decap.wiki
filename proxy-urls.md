## Kubernetes API and the _proxy_ URL

Consider this curl

```
curl  -u u:p https://${MASTER_IP}/api/v1/proxy/namespaces/decap-system/services/decap/api/v1/teams  
```

This GET request is routed through the Kubernetes master on through to the named decap web service.

This portion

```
/api/v1/proxy/namespaces/decap-system/services/decap
```

of the URL comes from the Swagger docs for the Master REST API

```
http://kubernetes.io/third_party/swagger-ui/
```

The rest of the URL

```
/api/v1/teams 
```

comes from our httprouter routing in main.go.

### Where does _decap-system_ and _decap_ come from in the Kubernetes part of the URL?

I choose to locate the decap webapp in the Kubernetes namespace named _decap_system_.  In our decap creation script located
at the top level of the decap git repository

```
#!/bin/sh

set -ux

# Create the namespaces of interest
kubectl create -f k8s-resources/decap-namespaces.yaml        

# Put the secrets in both namespaces because the webapp and build pods both need them
for i in decap-system decap; do 
    kubectl --namespace=$i create -f k8s-resources/real-secrets.yaml      
done

# Create the webapp itself
kubectl create -f k8s-resources/decap.yaml    
```

we first create the Kubernetes namespaces we want our various
Kubernetes objects to reside in.  I chose _decap-system_ as the
namespace in which to locate the webapp, and _decap_ as the namespace
in which to locate actual build pods.  I could have let the webapp
and build pods reside in a single namespace, even the _default_
namespace, but I wanted to segment these things in a way I thought
natural.  The webapp and build pods could be running in a cluster
shared by other users doing totally unrelated work, so the namespacing
helps differentiate decap work from that other work.  After namespaces
are created in the creation script above, we create the app resources
in those namespaces.

In _k8s-resources/decap.yaml_, you can see we locate the webapp Service and Pod in the decap-system namespace

```
---
  kind: "Service"
  spec: 
    ports: 
      - 
        protocol: "TCP"
        targetPort: 2379
        port: 2379
    selector: 
      name: "decap"
  apiVersion: "v1"
  metadata: 
    name: "lockservice"
    namespace: "decap-system"
---
  kind: "Service"    # <<< create the decap logical Kubernetes Service in the decap-system namespace
  spec: 
    ports: 
      - 
        protocol: "TCP"
        targetPort: 9090
        port: 9090
    selector: 
      name: "decap"
  apiVersion: "v1"
  metadata: 
    name: "decap"
    namespace: "decap-system"
---
  apiVersion: "v1"
  kind: "ReplicationController"
  metadata: 
    labels: 
      name: "decap"
    name: "decap"
    namespace: "decap-system"    # <<< create the decap Kubernetes ReplicationController, which keeps 1 replica of the webapp pod running at all times, in the decap-system namespace
  spec: 
    replicas: 1
...
```


So in the Kubernetes Master part of the URL for the example _teams_,
the prefix _/api/v1/proxy/namespaces/{namespace}/services/{name}_
in our case has a namespace == "decap-system", and service ==
_decap_.  The Master will proxy HTTP calls to the service in that
namespace.

Backing up a bit, if we knew which physical node the webapp was
running on, we could dispense with the proxy URL prefix and just
hit the service on that node directly.  But with the amount of
traffic we expect to route through the master, namely low traffic,
the master can easily handle proxying requests for us.  And in so
doing, its a quick way to get our requests service without knowing
anything other than the master IP address.  In a 100 node cluster,
the proxying relieves us of having to know exactly where the webapp
is actually running.

Hope that helps.
