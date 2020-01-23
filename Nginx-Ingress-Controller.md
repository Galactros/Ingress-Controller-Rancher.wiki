## 1. Create Project and Namespace in Rancher Server

* kubectl create namespace games

## 2. Deploy 2048 web application and services clusterIP

* kubectl create deployment games-2048 --image=alexwhen/docker-2048
* kubectl expose deployment games-2048 --type=ClusterIP--port 80 --target-port 80

## 3. Add Nginx Ingress via Rancher Apps

* Search for Nginx-Ingress in Catalogs
* Change Name for games-nginx-ingress and namespace for games
* Add a answer **controller.ingressClass: games**
* Configure dns for games-nginx-ingress. See external Ip in Tab LoadBalancer in Resourses through "View/Edit Yaml"
* Configure dns in Azure Dns

## 4. Cluster Issuer

* Add two cluster issues via Import Yaml in tab Resourses in Rancher Server
* Add letsencrypt-staging issue

```
apiVersion: certmanager.k8s.io/v1alpha1
kind: ClusterIssuer
metadata:
 labels:
   name: letsencrypt-staging
 name: letsencrypt-staging
spec:
  acme:
    ## The ACME server URL
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    # Email address used for ACME registration
    email: youremail@email.com
    # Name of a secret used to store the ACME account private key
    privateKeySecretRef:
      name: letsencrypt-staging
    # Enable HTTP01 validations
    http01: {}
```

* Add letsencrypt-prod issue

```
apiVersion: certmanager.k8s.io/v1alpha1
kind: ClusterIssuer
metadata:
 labels:
   name: letsencrypt-prod
 name: letsencrypt-prod
spec:
  acme:
    ## The ACME server URL
    server: https://acme-v02.api.letsencrypt.org/directory
    # Email address used for ACME registration
    email: youremail@email.com
    # Name of a secret used to store the ACME account private key
    privateKeySecretRef:
      name: letsencrypt-prod
    # Enable HTTP01 validations
    http01: {}
```

## 5. Install and Configure Cert-Manager

* Install the CustomResourceDefinition resources separately

**kubectl apply --validate=false -f https://raw.githubusercontent.com/jetstack/cert-manager/v0.13.0/deploy/manifests/00-crds.yaml**

* Label the games namespace to disable resource validation

**kubectl label namespace games certmanager.k8s.io/disable-validation=true**

* Add Jetstack Helm Repo catalog in Rancher Server: https://charts.jetstack.io
* Search for Cert-Manager in Catalogs
* See the version is equal the CustomResourceDefinition command
* Add a answer **ingressShim.defaultIssuerName: letsencrypt-staging**
* Add a answer **ingressShim.defaultIssuerKind: ClusterIssue**
* Add two answers **webhook.enabled: disable** and **global.leaderElection.namespace: cert-manager** because deploy bug in Rancher
* After deploy change answer **webhook.enabled: enable**
