# Netzgrafik Editor Helm Charts

This repository provides all-in-one [Helm Charts](https://helm.sh/docs/topics/charts/) for deployment on a [Kubernetes](https://kubernetes.io/) (k8s) cluster
of [Netzgrafik Editor](https://github.com/SchweizerischeBundesbahnen/netzgrafik-editor-frontend) (frontend, backend, DB for backend).

It is based on the published images from the ghcr (GitHub container registry) at
[SchweizerischeBundesbahnen](https://github.com/orgs/SchweizerischeBundesbahnen/packages).
No local dev setup (`mvn`, `npm` etc.) beyond `docker` and `docker-compose` are required.

If you just want to spin up on a local machine (without a Kubernetes cluster), then you can use the docker compose setup at

* https://github.com/flatland-association/netzgrafik-editor-docker-compose

For local dev setup, please refer to:

* [netzgrafik-editor-frontend](https://github.com/SchweizerischeBundesbahnen/netzgrafik-editor-frontend)
* [netzgrafik-editor-backend](https://github.com/SchweizerischeBundesbahnen/netzgrafik-editor-backend)

## Architecture

The following diagram shows the network wiring of the different components:

![Network Wiring](images/k8s_network.drawio.png)

The following diagram shows the k8s resources deployed by the Helm charts and how they refer to each other:

![helm_deployment.png](images/helm_deployment.drawio.png)

## Prerequisites

* k8s cluster
* DB service running (we use a cloud service)
* Keycloak running (we use a separate Helm deployment)

## TL;DR;

1. Edit config to your needs:

```shell
cp values.yaml.template values.yaml
cp secret-values.yaml.template secret-values.yaml
vi values.yaml
vi secret-values.yaml
```

2. Install TLS secret:

```bash
namespace=nge
kubectl --context external create -n ${namespace} secret tls tls  --cert=tls.crt  --key=tls.key --save-config -o yaml --dry-run=client | kubectl --context external -n ${namespace} apply -f -
```

3. Install Helm Release in default namespace:

```shell
helm install nge -f values.yaml -f secret-values.yaml .
```

4. Update Release in default namespace:

```shell
helm upgrade nge -f values.yaml -f secret-values.yaml .
```

> [!WARNING]   
> A container using a ConfigMap as a subPath volume mount will not receive ConfigMap updates.
> https://kubernetes.io/docs/concepts/storage/volumes/#secret

### Database secret created outside the chart

By default the backend chart renders the secret `netzgrafikeditor-db-auth` from `NETZGRAFIKEDITOR_DB_USER`,
`NETZGRAFIKEDITOR_DB_PASSWORD` and `NETZGRAFIKEDITOR_DB_URL` in `secret-values.yaml`. To create that secret yourself
(by hand, by External Secrets Operator, ...), name it in `existingSecret` (as in Bitnami charts) and leave the three
values out; the chart then renders no secret:

```yaml
netzgrafik-editor-backend:
  existingSecret: netzgrafikeditor-db-auth
```

The chart doesn't read the secret itself: the backend gets the variables through the `secretKeyRef`s in `extraEnv`,
so they must name the same secret. The render fails unless `extraEnv` has all three `NETZGRAFIKEDITOR_DB_*` variables,
each with `valueFrom.secretKeyRef.name` set to `existingSecret`; otherwise an upgrade would delete
`netzgrafikeditor-db-auth` while the pods still read it. The secret must exist in the release's namespace before the
backend starts, with the same keys:

```shell
kubectl -n ${namespace} create secret generic netzgrafikeditor-db-auth \
  --from-literal=NETZGRAFIKEDITOR_DB_USER=<user> \
  --from-literal=NETZGRAFIKEDITOR_DB_URL=jdbc:postgresql://<host>:5432/<db> \
  --from-file=NETZGRAFIKEDITOR_DB_PASSWORD=<file with the password>
```

Setting `existingSecret` on an existing release makes `helm upgrade` delete the rendered secret: create
your own one right after the upgrade, or keep the old one with `kubectl annotate secret netzgrafikeditor-db-auth
helm.sh/resource-policy=keep` before it.

### Preview k8s definitions

```
helm template -f values.yaml -f secret-values.yaml .  
```