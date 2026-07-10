

## Prerequisites

- Node Version 22
 

### 1. For Run This Applications
```bash
# install packages
npm install 

# Testing The Applications
npm check

# For Run the application
npm start
```


### Deployment Process
1. **Cleanup**: Removes existing process if running
   ```bash
   pm2 delete node-app || true
   ```

2. **Start Application**: Launches with absolute path
   ```bash
   pm2 start "./src/server.js" --name node-app
   ```

3. **Save Process List**: Persists PM2 configuration
   ```bash
   pm2 save
   ```

### About The Applications
1. **Route**: This Application has 2 route
   ```bash
   / # this will show a hello world page
   ```
      ```bash
   /api # this will response a json
   ```

2. **Default Port**: The app actually defaults to port 5000 (`process.env.PORT || 5000` in `src/server.js`), not 3000.

## Docker

Build and test locally:
```bash
docker build -t mrkolincechatgpt/module12-app:v1 .
docker run -d -p 5000:5000 --name module12-test mrkolincechatgpt/module12-app:v1
curl http://localhost:5000/
curl http://localhost:5000/api
docker stop module12-test && docker rm module12-test
```

Push to Docker Hub:
```bash
docker login -u mrkolincechatgpt
docker push mrkolincechatgpt/module12-app:v1
```

Image: https://hub.docker.com/r/mrkolincechatgpt/module12-app

## Kubernetes

Manifests live in `k8s/` (`deployment.yaml`, `service.yaml`), targeting the `production` namespace, image `mrkolincechatgpt/module12-app:v1`, exposed via NodePort 30080.

```bash
kubectl create namespace production
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods -n production -o wide
kubectl get svc -n production
```


