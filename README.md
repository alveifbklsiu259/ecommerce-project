# E-Commerce Microservices

This repository contains a multi-language e-commerce application designed to run on Kubernetes. The project is still under development, some of the services have not been implemented yet.

## Architecture Blueprint

This diagram outlines the planned structure for the platform. It serves as a roadmap and may not reflect the live state of the repository.

```mermaid
graph LR
    %% Define Styles and Themes
    classDef client fill:#333,stroke:#fff,stroke-width:2px,color:#fff;
    classDef gateway fill:#444,stroke:#fff,stroke-width:2px,color:#fff;
    classDef service fill:#1f618d,stroke:#fff,stroke-width:1px,color:#fff;
    classDef database fill:#7d6608,stroke:#fff,stroke-width:1px,color:#fff;
    classDef message fill:#78281f,stroke:#fff,stroke-width:2px,color:#fff;

    %% Client and Entry Point
    Client[Client]:::client
    Gateway[API Gateway]:::gateway

    %% Synchronous Core Services
    Auth[Auth Service]:::service
    Order[Order & Checkout Service]:::service
    Cart[Cart Service]:::service
    Inventory[Inventory Service]:::service
    Payment[Payment Service]:::service
    Product[Product Service]:::service
    Search[Search Service]:::service
    Review[Review Service]:::service
    Recommend[Recommendation Service]:::service

    %% Databases
    UserDB[(User DB)]:::database
    OrderDB[(Order DB)]:::database
    CartDB[(Cart DB)]:::database
    InvDB[(Inventory DB)]:::database
    PayDB[(Payment DB)]:::database
    ProdDB[(Product DB)]:::database
    Elastic[(Elasticsearch)]:::database
    ReviewDB[(Review DB)]:::database
    ShipDB[(Shipping DB)]:::database

    %% Event Infrastructure & Background Services
    Kafka[[Kafka]]:::message
    Shipping[Fulfillment & Shipping Service]:::service

    %% --- PIPELINE FLOW (LEFT TO RIGHT) ---

    %% Client Entry
    Client -->|HTTPS| Gateway

    %% Gateway Routing & Security Checks
    Gateway -->|Verify Token| Auth
    Auth --> UserDB
    Gateway --> Cart
    Gateway --> Search
    Gateway --> Product
    Gateway --> Review
    Gateway --> Recommend
    Gateway --> Order

    %% Synchronous Checkout Sub-flows
    Order --> Cart
    Cart --> CartDB

    Order --> Inventory
    Inventory --> InvDB

    Order --> Payment
    Payment --> PayDB
    Order --> OrderDB

    %% The Asynchronous Hand-off Boundary
    Order --> Kafka

    %% Asynchronous Background Consumers
    Kafka --> Shipping
    Shipping --> ShipDB

    %% Catalog System & Search Engine Ingestion
    Product --> ProdDB
    ProdDB -->|CDC| Elastic
    Search -->|Read Queries Only| Elastic
    Review --> ReviewDB
    ReviewDB -->|CDC| Elastic
```

| Service                      | Language           | Description                                                                                    |
| :--------------------------- | :----------------- | :--------------------------------------------------------------------------------------------- |
| [frontend](/src)             | React              | Web interface for browsing products, managing carts, viewing reviews, and user authentication. |
| [auth-service](/src)         | Node.js (Express)  | Handles user sessions via JWT and supports multi-provider OAuth.                               |
| [product-service](/src)      | Node.js (Express)  | Manages the main product catalog data.                                                         |
| [search-service](/src)       | Node.js (Express)  | Powers product search, filtering, and autocomplete suggestions using Elasticsearch.            |
| [review-service](/src)       | Python (FastAPI)   | Manages customer product ratings and text reviews.                                             |
| [cart-service](/src)         | Java (Spring Boot) | Handles persistent shopping cart storage for users.                                            |
| recommendation-service       | TBD                | Planned service to provide personalized product suggestions.                                   |
| checkout-order-service       | TBD                | Planned service to handle order creation and checkout flows.                                   |
| payment-service              | TBD                | Planned service to process financial transactions securely.                                    |
| inventory-service            | TBD                | Planned service to track product stock availability.                                           |
| fulfillment-shipping-service | TBD                | Planned service to manage logistics and order delivery tracking.                               |

_Most Databases are PostgreSQL, some are MongoDB_

## Demo

- videos
- screenshots

## Getting Started

The following guide shows how to run this project locally with `skaffold`

### Requirements

- minikube 1.38+
- kubectl
- helm 4.1.3+
- skaffold 2.18.3+
- helmfile 1.4.4+
- docker 29.4+

### Steps

1. **Clone the repository:**

   ```bash
   git clone --recurse-submodules https://github.com/alveifbklsiu259/ecommerce-project.git
   ```

2. **Start your local Kubernetes cluster:**

Please make sure your machine has enough resources

- 4 CPUs
- 10.0 GiB memory
- 20 GB disk space

```bash
minikube start --driver=docker --memory=10240 --cpus=4
```

1. **Install Cluster-level infrastructures**

    - `cd cluster-infra`
    - `helmfile sync`
    - This will take a few minutes to install cluster-level infrastructures
    - Then run `kubectl get pods -A | grep -v "kube-system"`, you should see that they are ready

```
```

NAMESPACE        NAME                                                READY   STATUS      RESTARTS        AGE
cnpg-system      cnpg-operator-cloudnative-pg-7488c48dc4-b7v75       1/1     Running     0               4m7s
ecommerce        ecommerce-es-stack-eck-kibana-kb-6bff88dc8f-vnbh5   1/1     Running     0               3m49s
ecommerce        elasticsearch-es-default-0                          1/1     Running     0               3m49s
elastic-system   elastic-operator-0                                  1/1     Running     0               4m7s
traefik          traefik-5f754bc647-vqkm6                            1/1     Running     0               4m7s

```
```

- Then run `minikube tunnel` (run it in one session, or in the background)
- get the external IP by:
  - `kubectl get svc -n traefik`
    you should see:

```
NAME      TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)                                     AGE
traefik   LoadBalancer   10.103.58.208   10.103.58.208   8000:30556/TCP,80:30336/TCP,443:31294/TCP   6m49s
```

Copy the external IP `10.103.58.208`

- Run `sudoedit /etc/hosts/

add them to the bottom of the file

<ip> ecommercelocal.com
<ip> es.ecommercelocal.com
<ip> kibana.ecommercelocal.com

for example

```
10.103.58.208 ecommercelocal.com
10.103.58.208 es.ecommercelocal.com
10.103.58.208 kibana.ecommercelocal.com
```

Then start provisioning the application services by running:

First go back to  `ecommerce-project` by `cd ..`

Make sure envs for each service is properly set!

`skaffold dev --namespace ecommerce`
This may take a few minutes to provision

Then you should see the services Running:

```
 ~  kc get pods -A | grep -v 'kube-system'
NAMESPACE        NAME                                                READY   STATUS      RESTARTS        AGE
cnpg-system      cnpg-operator-cloudnative-pg-7488c48dc4-b7v75       1/1     Running     0               21m
ecommerce        auth-app-db-6869486f44-qbg98                        1/1     Running     0               106s
ecommerce        cart-app-db-1                                       1/1     Running     0               97s
ecommerce        cert-copy-job-cert-copier-lkqj7                     0/1     Completed   0               21m
ecommerce        ecommerce-es-stack-eck-kibana-kb-6bff88dc8f-vnbh5   1/1     Running     0               20m
ecommerce        ecommerce-project-auth-app-79576665fd-gspf9         1/1     Running     0               106s
ecommerce        ecommerce-project-cart-app-6f496c58d6-4zrpk         1/1     Running     0               106s
ecommerce        ecommerce-project-frontend-app-7fdf9fc456-xwt4g     1/1     Running     0               106s
ecommerce        ecommerce-project-product-app-6bc4d8f445-rndrm      1/1     Running     0               106s
ecommerce        ecommerce-project-review-app-5b4d9f975f-w2knr       1/1     Running     0               106s
ecommerce        elasticsearch-es-default-0                          1/1     Running     0               20m
ecommerce        product-app-db-1                                    1/1     Running     0               97s
ecommerce        review-app-db-1                                     1/1     Running     0               97s
elastic-system   elastic-operator-0                                  1/1     Running     0               21m
traefik          generate-self-signed-cert-7kwws                     0/1     Completed   0               21m
traefik          traefik-5f754bc647-vqkm6                            1/1     Running     0               21m
```

After that, open your browser, visit `https://ecommercelocal.com/`,
you will see Warning for "Your connection is not private"

Press "Advanced", then "Proceed to ecommercelocal.com (unsafe)"

And you'll see the frontend page
