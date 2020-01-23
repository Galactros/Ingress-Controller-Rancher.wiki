## 1. Create Project and Namespace in Rancher Server

* kubectl create namespace games

## 2. Deploy 2048 web application and services clusterIP

* kubectl create deployment games-2048 --image=alexwhen/docker-2048
* kubectl expose deployment games-2048 --type=ClusterIP--port 80 --target-port 80

## 3. Add Nginx Ingress via Rancher Apps

* Search for Nginx-Ingress in Catalogs
* Change Name for games-nginx-ingress and namespace for games
* Add a answer **controller.ingressClass: games**
