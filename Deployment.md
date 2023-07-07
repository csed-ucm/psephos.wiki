# Deployment of the API

Get the latest version of the API from the [releases page](https://github.com/unipoll/API/releases)


## Prerequisites

The API uses MongoDB as a database. You can either use a local instance of MongoDB or use a cloud service such as [MongoDB Atlas](https://www.mongodb.com/cloud/atlas). Specify the connection string in the `MONGODB_URI` environment variable.

## Running in Docker
Running in docker 
```console
docker run unipoll/api -e MONGODB_URI=<your connection string>
```

## Kubernetes deployment
```yaml
--- Deployment.yaml ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: unipoll-api
  labels:
    app: unipoll-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: unipoll-api
  template:
    metadata:
      labels:
        app: unipoll-api
    spec:
      containers:
      - name: unipoll-api
        image: unipoll/api:latest
        ports:
        - containerPort: 80
        env:
        - name: MONGODB_URL
          value: "mongodb://10.0.0.195:27017"
--- Service.yaml ---
apiVersion: v1
kind: Service
metadata:
  name: unipoll-api
spec:
  selector:
    app: unipoll-api
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
    name: http
--- Ingress.yaml ---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: unipoll-api
  labels:
    name: unipoll-api
spec:
  rules:
  - host: unipoll-api.1cl.cc
    http:
      paths:
      - pathType: Prefix
        path: "/"
        backend:
          service:
            name: unipoll-api
            port:
              number: 80
```

# Installation the package
Make sure you have the following installed on your system:
    - Python 3.11
    - pip

```console
$ pip install .
```

This will install the package and all its dependencies on your system. 
The you can run the API as a service using systemd.