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

[Demo Video (Youtube)](https://www.youtube.com/watch?v=wv8Dpw4mbP8)

| Product Catalog | Product Detail |
| :---: | :---: |
| ![Product Catalog Listing](./screenshots/products.png) | ![Product Detail Page](./screenshots/product.png) |
| **Shopping Cart Page** | |
| ![Shopping Cart Page](./screenshots/cart-page.png) | |

## Getting Started

This guide walks you through setting up and running the entire e-commerce locally using **Skaffold** and **Minikube**.

### Prerequisites

#### System Requirements

Ensure your local development machine has at least these available resources allocated:

- **CPUs**: 4 cores
- **Memory**: 10.0 GiB
- **Disk Space**: 20 GB

#### Required CLI Tools

Install the following versions (or higher) before proceeding:

- **Docker**: v29.4+
- **Minikube**: v1.38+
- **Kubectl**: Latest stable
- **Helm**: v4.2.2+
- **Helmfile**: v1.4.4+
- **Skaffold**: v2.18.3+

### Deployment Steps

#### Step 1: Clone the Repository

Clone the project with all submodules:

```bash
git clone --recurse-submodules https://github.com/alveifbklsiu259/ecommerce-project.git
cd ecommerce-project
```

#### Step 2: Start Minikube

Initialize local Kubernetes cluster with the required resource limits using the Docker driver:

```bash
minikube start --driver=docker --memory=10240 --cpus=4
```

#### Step 3: Install Cluster Infrastructure

Deploy core infrastructure components (Traefik, CloudNativePG, and Elastic Operators) via Helmfile:

```bash
cd cluster-infra
helmfile sync
```

_Note: This process provisions the base cluster layers and will take a few minutes to complete._

To verify that the cluster infrastructure is up and running, execute:

```bash
kubectl get pods -A | grep -v "kube-system"
```

Ensure all operator and stack pods show a status of `Running`:

```text
NAMESPACE        NAME                                                READY   STATUS      RESTARTS        AGE
cnpg-system      cnpg-operator-cloudnative-pg-7488c48dc4-b7v75       1/1     Running     0               4m7s
ecommerce        ecommerce-es-stack-eck-kibana-kb-6bff88dc8f-vnbh5   1/1     Running     0               3m49s
ecommerce        elasticsearch-es-default-0                          1/1     Running     0               3m49s
elastic-system   elastic-operator-0                                  1/1     Running     0               4m7s
traefik          traefik-5f754bc647-vqkm6                            1/1     Running     0               4m7s
```

#### Step 4: Configure Local Networking

1. **Start the Network Tunnel:**  
   Open a **new terminal session** and start the Minikube network bridge to assign an external IP to your LoadBalancer service:

   ```bash
   minikube tunnel
   ```

   _Keep this terminal window running in the background._

2. **Retrieve the External IP:**  
   In another terminal window, fetch the target routing IP address for Traefik:

   ```bash
   kubectl get svc -n traefik
   ```

   Locate and copy the value from the `EXTERNAL-IP` column:

   ```text
   NAME      TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)                                     AGE
   traefik   LoadBalancer   10.103.58.208   10.103.58.208   8000:30556/TCP,80:30336/TCP,443:31294/TCP   6m49s
   ```

3. **Map Local Hostnames:**  
   Open your local hosts routing table:
   - **Linux / macOS:**  
     `sudoedit /etc/hosts`.
   - **Windows (PowerShell as Admin):**  
     Run `Start-Process notepad.exe C:\Windows\System32\drivers\etc\hosts -Verb RunAs`

   Append your mapped Traefik External IP to the bottom of the configuration file, for example:

   ```text
   10.103.58.208 ecommercelocal.com
   10.103.58.208 es.ecommercelocal.com
   10.103.58.208 kibana.ecommercelocal.com
   ```

#### Step 5: Provision Application Services

Navigate back up to the root project directory.

```bash
cd ..
```

> [!Note]
> For demonstration purpose, the secret file for each service is included in the repository, ensure that the data is configured properly before continuing. You can find them in `./ecommerce-project/charts/{service}/templates/secret.yaml`

Launch Skaffold in development mode inside your active target namespace:

```bash
skaffold dev --namespace ecommerce
```

This may take a few minutes. Once complete, running `kubectl get pods -A | grep -v "kube-system"` will confirm all components are running:

```text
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

#### Step 6: Accessing the Web Interface

1. Open your browser and navigate to: **`https://ecommercelocal.com/`**
2. Because the deployment uses a self-signed certificate, your browser will display a security warning (_"Your connection is not private"_).
3. Click **"Advanced"** and select **"Proceed to ecommercelocal.com (unsafe)"**.
