# E-Commerce Microservices

This repository contains a multi-language e-commerce application designed to run on Kubernetes. The project is still under development, some of the services have not been implemented.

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

<table style="border: 1px solid black; border-collapse: collapse; width: 100%;">
  <thead>
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: left;">Service</th>
      <th style="border: 1px solid black; padding: 8px; text-align: left;">Language / Tech</th>
      <th style="border: 1px solid black; padding: 8px; text-align: left;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>frontend</strong></td>
      <td style="border: 1px solid black; padding: 8px;">React</td>
      <td style="border: 1px solid black; padding: 8px;">Web interface for browsing products, managing carts, viewing reviews, and user authentication.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>auth-service</strong></td>
      <td style="border: 1px solid black; padding: 8px;">Express (Node.js)</td>
      <td style="border: 1px solid black; padding: 8px;">Handles user sessions via JWT and supports multi-provider OAuth.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>product-service</strong></td>
      <td style="border: 1px solid black; padding: 8px;">Express (Node.js)</td>
      <td style="border: 1px solid black; padding: 8px;">Manages the main product catalog data.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>search-service</strong></td>
      <td style="border: 1px solid black; padding: 8px;">Express (Node.js)</td>
      <td style="border: 1px solid black; padding: 8px;">Powers product search, filtering, and autocomplete suggestions using Elasticsearch.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>review-service</strong></td>
      <td style="border: 1px solid black; padding: 8px;">FastAPI (Python)</td>
      <td style="border: 1px solid black; padding: 8px;">Manages customer product ratings and text reviews.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>cart-service</strong></td>
      <td style="border: 1px solid black; padding: 8px;">Spring Boot (Java)</td>
      <td style="border: 1px solid black; padding: 8px;">Handles persistent shopping cart storage for users.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>recommendation-service</strong></td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">TBD</td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">Planned service to provide personalized product suggestions.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>checkout-order-service</strong></td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">TBD</td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">Planned service to handle order creation and checkout flows.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>payment-service</strong></td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">TBD</td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">Planned service to process financial transactions securely.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>inventory-service</strong></td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">TBD</td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">Planned service to track product stock availability.</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px;"><strong>fulfillment-shipping-service</strong></td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">TBD</td>
      <td style="border: 1px solid black; padding: 8px; color: gray;">Planned service to manage logistics and order delivery tracking.</td>
    </tr>
  </tbody>
</table>

_Most Databases are PostgreSQL, some are MongoDB_

## Demo

- videos
- screenshots

## Get Started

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
   git clone <your-repo-url>
   # - `git clone --recurse-submodules repo`
   cd <your-repo-folder>
   ```

2. **Start your local Kubernetes cluster:**

Please make sure your machine has enough resources

- 4 CPUs
- 10.0 GiB memory
- 20 GB disk space

```bash
minikube start --driver=docker --memory=10240 --cpus=4
```

1. **Install Cluster deps**

`helmfile sync`

1. **minikube tunnel**

2. **DNS ??**

get the internal ip

kubectl get svc traefik??

then `sudoedit /etc/hosts/

add them to the bottom of the file

<ip> ecommercelocal.com
<ip> es.ecommercelocal.com
<ip> kibana.ecommercelocal.com

open tunnel

`minikube tunnel`

once the cluster deps are installed,

`skaffold dev --namespace ecommerce`

NOTICE Env need to be set

---

Run skaffold run (first time will be slow, it can take ~20 minutes). This will build and deploy the application. If you need to rebuild the images automatically as you refactor the code, run skaffold dev command.

Run kubectl get pods to verify the Pods are ready and running.

Run kubectl port-forward deployment/frontend 8080:8080 to forward a port to the frontend service.

Navigate to localhost:8080 to access the web frontend.
