# Welcome to the Generational Heritage wiki! / Üdv a Generációról Generációra Wikin!

## Use case diagram / Eset diagram
![Use case diagram of user flows](assets/use-case-diagram.png)


## Design / Dizájn:

### Tech overview / Technológiai körkép:
![Design overview of the used tech.](assets/design-overview.drawio.png)

#### Application stack
- Ingress/LoadBalancer: *[Traefik](https://traefik.io/)*
- Authentication and user management: *[Zitadel](https://zitadel.com/)*
- Authorization: *A [Go](https://go.dev/) microservice that checks user relationship with other data*
- Frontend: *[Svelte-kit](https://kit.svelte.dev/)*
- Backend: *[Go](https://go.dev/) microservice that does the business logic*

#### Infrastructure / Infrastruktúra:
- Cloud provider: *OCI* ([freetier 6ocpu and 26gb ram](https://www.oracle.com/cloud/free/?intcmp=ohp052322ocift#free-cloud-trial))
- Static Hosting: *[Cloudflare](https://www.cloudflare.com/) pages*
- Container orchestration: *[OKE](https://www.oracle.com/cloud/cloud-native/container-engine-kubernetes/)*
- Deployment: *[ArgoCD](https://argoproj.github.io/)*
- DNS and proxy provider: *[Cloudflare](https://www.cloudflare.com/)*

##### Infrastructure code repository / Az infrastrukúra kódba foglalva:
*[OCI Kubernetes cluster with traefik and argo](https://github.com/vcscsvcscs/OCI-Kubernetes-cluster-with-traefik)*

## Backend Service
![Diagram of the backend service](assets/backend-diagram.drawio.png)


### List of Endpoints

