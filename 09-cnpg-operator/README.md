# Working with Operators - Example Postgres

## Task

In this exercise we will install the Cloudnative Postgres Operator in Kubernetes. It will deploy and manage mutliple Postgres databases.

## Preparation

* Before you begin with the actual exercise please make sure to follow these steps to work in your own environment:

  ```shell
  kubectl create ns <YOURNAME>
  kubectl config set-context --current --namespace=<YOURNAME>
  ```

* Clone this repository to your working station and change into the directory for this exercise

---

## Exercise Part 1 - This part is done by only 1 participant!

### CloudnativePG Upstream Helm repository

* Add the repository to your local helm client

  ```sh
  helm repo add cnpg https://cloudnative-pg.github.io/charts

  helm repo update
  ```

* Install the operator

  ```shell
  helm upgrade --install cnpg \
    --namespace cnpg-system \
    --create-namespace \
    cnpg/cloudnative-pg
  ```

* Now CloudNativePG operator should be installed in namespace "cnpg-system".

* Inspect the installation of the operator:

```shell
kubectl -n cnpg-system get po
helm -n cnpg-system list
```

## Exercise Part 2 - This part can be done by all participants

* You can now create a PostgreSQL cluster with 1 node as follows:

  ```shell
  kubectl apply -f postgres-cluster.yaml
  ```

* Now your personal postgres cluster is created in your namespace.

* Inspect the components:

  ```shell
  kubectl get pods,svc
  kubectl logs -f cluster-example-1
  kubectl get clusters.postgresql.cnpg.io
    ```

* Inspect what the operator did:

  ```shell
  kubectl -n cnpg-system logs -f -l app.kubernetes.io/name=cloudnative-pg
  ```

## Cleanup (optional)

* Delete your personal Postgres cluster

  * Option 1 - The old skool:

  ```shell
  kubectl delete -f postgres-cluster.yaml
  ```

  * Option 2 - The operator way:

  ```shell
  kubectl delete clusters.postgresql.cnpg.io cluster-example
  ```

* Inspect what the operator did:

  ```shell
  kubectl -n cnpg-system logs -f -l app.kubernetes.io/name=cloudnative-pg
  ```

## Uninstall the operator

  ```shell
  helm uninstall cnpg --namespace cnpg-system
  ```
