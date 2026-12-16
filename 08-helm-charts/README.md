# Helm and Helm Charts

## Preparation

* Before you begin with the actual exercise please make sure to follow these steps to work in your own environment:

  ```shell
  kubectl create ns <YOURNAME>
  kubectl config set-context --current --namespace=<YOURNAME>
  ```

* Clone this repository to your working station and change into the directory for this exercise

---

## Description

Helm is a package manager for Kubernetes. It simplifies creation and installation of bundled Kubernetes resources to form
a more complex piece of software. For example: wordpress, postgres cluster, etc.

## Work with the Helm client tool - Exercise

### Inspect your local Helm client

* Display version

  ```sh
  helm version
  ```

### Working with local Helm Charts

* Create your first local Helm Chart

  ```shell
  helm create my-first-chart
  ```

* Install you first Helm Chart in your namespace

  ```shell
  helm install my-first-chart my-first-chart
  ```

* Inspect the installation with kubectl

```shell
kubectl get all
```

You see different Kubernetes resources in your namespace.

  * Pod
  * Service
  * Deployment
  * Replicaset

---

* Now inspect the installation with helm

```shell
helm list
```

You will find only 1 Helm Release "my-first-chart"


### Cleanup (optional)

```shell
helm uninstall my-first-chart
```
