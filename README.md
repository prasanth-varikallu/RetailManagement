# Microservices Demo - Product, Order, and Inventory

This project is a microservices-based demo showcasing an event-driven architecture using Spring Boot (WebFlux), Kafka, MongoDB, Couchbase, and GraphQL.

## The Business Story: "The Resilient Retailer"

This demo project solves a common challenge for large-scale retailers: **How to handle a massive flash sale (e.g., Black Friday) without the website crashing or overselling products.**

### 1. The Challenge
Traditional, synchronous systems often struggle under heavy load. If the **Inventory Service** is slow or temporarily down, the **Order Service** might time out, leading to lost sales and frustrated customers. 

### 2. Our Solution: Event-Driven Resilience
By using a **Reactive Stack** and **Kafka**, we've built a system that remains responsive even when parts of it are under heavy pressure:

- **Browser-Ready Catalog**: When a new product is added to the **Catalog Service**, an event is fired to initialize inventory. The catalog doesn't wait for this—it's immediately ready for browsing.
- **Asynchronous Order Flow**: When a customer clicks "Buy," the **Order Service** accepts the request, records it, and tells the customer "We're processing your order." It then publishes an event to Kafka.
- **Reliable Inventory Reservation**: The **Inventory Service** picks up the event at its own pace. Even if there's a 2-second delay in the database, the customer's browser isn't "spinning." Once stock is reserved, another event flows back to confirm the order.
- **Eventually Consistent UI**: As stock levels change during the sale, the **Catalog Service** listens to these updates and reflects them back in the search results. While it might be a few milliseconds behind, the system is never blocked.

### 3. Business Value
- **Zero Downtime**: If the inventory database goes offline, the order service can still accept orders and "catch up" once the database is back.
- **Unlimited Scalability**: Each service can be scaled independently based on traffic patterns (e.g., more Catalog instances for browsing, more Order instances for checkout).
- **High Observability**: With **Zipkin**, business leaders and engineers can see the exact journey of a customer's order through the entire system, identifying bottlenecks in real-time.

## Architecture

1.  **Gateway (8081)**: Spring Cloud Gateway acting as the single entry point.
2.  **Catalog Service (8080)**: Manages product metadata using MongoDB and provides a GraphQL API. It now reflects real-time stock levels through event-driven updates.
3.  **Order Service (8080)**: Handles order placement, persists data in H2 (via R2DBC), and publishes events to Kafka.
4.  **Inventory Service (8080)**: Manages stock levels in Couchbase and reacts to "Product Created" and "Order Created" events from Kafka.

### System Context

```mermaid
flowchart LR
   A[User] -->|Uses| G[Gateway]
   G -->|Routes requests| C[Catalog Service]
   G -->|Routes requests| O[Order Service]
   G -->|Routes requests| I[Inventory Service]
   O --> H2DB[H2 DB]
   K[Kafka] <---> O
   K <---> I
   K <---> C
   C --> MDB[MongoDB]
   I --> CDB[Couchbase DB]
   A <--->|Sees outcomes| G

   subgraph "EV" [Event bus for loose coupling]
      K
   end
```

**Key Features:**
- A **single gateway** handles all external traffic.
- Services are decoupled via **Kafka** for asynchronous communication.
- **Integrated Flow**: Catalog updates trigger inventory initialization, and inventory updates reflect back in the catalog view (Eventually Consistent).
- Each service manages its own **independent database** (Polyglot Persistence).

### Container Diagram

```mermaid
flowchart TB
  subgraph "Gateway Container"
    GW[Spring Cloud Gateway] --> GraphQL[GraphQL Router]
  end

  subgraph "Catalog Container"
    CS[Catalog Service<br/>WebFlux + MongoDB]
  end

  subgraph "Order Container"
    OS[Order Service<br/>WebFlux + Kafka Producer + R2DBC + H2]
  end

  subgraph "Inventory Container"
    IS[Inventory Service<br/>WebFlux + Kafka Consumer + Couchbase]
  end

  subgraph "Infrastructure"
    KF[Kafka Topics]
    MDB[MongoDB Storage]
    CDB[Couchbase Storage]
    H2S[H2 Storage]
    K8S[Kubernetes<br/>+ Argo CD / Kustomize]
  end

  GW --> CS
  GW --> OS
  GW --> IS
  OS --> KF
  IS --> KF
  CS --> MDB
  IS --> CDB
  OS --> H2S
```

**Technical Stack:**
- **Reactive Stack**: Spring Boot WebFlux and Project Reactor for non-blocking I/O.
- **Data Storage**: MongoDB (Catalog), Couchbase (Inventory), and H2/R2DBC (Order).
- **Communication**: Kafka for event-driven coordination.

### Service Persistence & Kafka Integration

| Service | API | Persistence | Data Model | Consistency | Kafka Integration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Catalog** | **GraphQL** | **MongoDB** | Document Store | **Eventual** (Stock) | `products.v1` (P): `ProductCreated`<br/>`inventory.v1` (C): `StockUpdated` |
| **Order** | **REST** | **H2 / R2DBC** | Relational | **Strong** (ACID) | `orders.v1` (P): `OrderCreated`<br/>`inventory.v1` (C): `OutcomeStatus` |
| **Inventory** | **REST** | **Couchbase** | Key-Value / Doc | **Atomic** (Stock) | `inventory.v1` (P): `StockUpdates`<br/>`orders.v1` (C), `products.v1` (C) |

*(P) = Producer, (C) = Consumer*

**Note on Kafka Architecture**: Each service uses a dedicated Kafka Consumer Group (`catalog-group`, `orders`, or `inventory`) and standard **JSON serialization** to ensure interoperability and independent horizontal scaling.

### Sequence Diagrams

#### Order Placement (Asynchronous Flow)

```mermaid
sequenceDiagram
  participant U as User
  participant GW as Gateway
  participant OS as Order Service
  participant KF as Kafka
  participant IS as Inventory Service
  participant H2 as H2 DB

  U->>GW: Place an order request
  GW->>OS: Order details (Order Placement)
  OS->>KF: Publish "Order Placed" event
  KF->>IS: "Order Placed" event (Consume)
  IS->>IS: Check stock & attempt reservation in Couchbase DB
  alt Stock available
    IS->>KF: Publish "Inventory Reserved" event
    KF->>OS: "Inventory Reserved" event (Consume)
    OS->>H2: Update order status to "Reserved"
    OS-->>U: Order status update (e.g., "Processing")
  else Out of stock
    IS->>KF: Publish "Inventory Out of Stock" event
    KF->>OS: "Inventory Out of Stock" event (Consume)
    OS->>H2: Update order status to "Failed" / "Canceled"
    OS-->>U: Order status update (e.g., "Out of Stock - Order Failed")
  end
```

#### Catalog Management (Event-Driven Integration)

```mermaid
sequenceDiagram
  participant U as User
  participant GW as Gateway
  participant CS as Catalog Service
  participant DB as MongoDB
  participant KF as Kafka
  participant IS as Inventory Service

  U->>GW: Create Product (GraphQL)
  GW->>CS: Create Product
  CS->>DB: Persist Metadata
  CS->>KF: Publish "Product Created" event
  KF->>IS: Consume "Product Created"
  IS->>IS: Initialize Stock in Couchbase

  Note over CS, IS: Eventual Consistency for Stock level

  IS->>KF: Publish "Stock Updated" event
  KF->>CS: Consume "Stock Updated"
  CS->>DB: Update stockLevel in MongoDB

  U->>GW: Query Product (GraphQL)
  GW->>CS: Get Product
  CS->>DB: Fetch Metadata + stockLevel
  CS-->>U: Return Product info with Stock
```

## How to Run (Kubernetes via Colima)

### 1. Start Colima with Kubernetes
For an Apple Silicon Mac with 16GB RAM, start Colima with 8GB memory and the virtualization framework for better performance.

```bash
colima start --cpu 4 --memory 8 --kubernetes --vm-type vz --mount-type virtiofs
```

Ensure your context is set to Colima:
```bash
docker context use colima
```

### 2. Build and Load Local Images
Since the Kubernetes manifests use local images (`catalog-service:0.0.1`, etc.), you must build them within the Colima Docker environment.

```bash
# From the project root
docker build -t catalog-service:0.0.1 ./catalog-service
docker build -t order-service:0.0.1 ./order-service
docker build -t inventory-service:0.0.1 ./inventory-service
docker build -t gateway:0.0.1 ./gateway
```

### 3. Deploy the Full App
Apply all infrastructure and microservice manifests using Kustomize.

```bash
kubectl apply -k demo-gitops/k8s/demo/
```

Wait for all pods to be in the `Running` state:
```bash
kubectl get pods -w
```

### 4. Access the Gateway and Infrastructure
Use port-forwarding to access the internal services from your Mac.

```bash
# In a separate terminal:
# Gateway (API Entry Point)
kubectl port-forward service/gateway 8081:8081

# Zipkin (Distributed Tracing UI)
kubectl port-forward service/zipkin 9411:9411
```

### 5. Demo Flow

#### Step 1: Create a Product in Catalog
Use the GraphQL endpoint via the Gateway:

```bash
curl -X POST http://localhost:8081/catalog/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation { createProduct(input: { sku: \"PROD-123\", name: \"Amazing Gadget\", price: 99.99, tags: [\"electronics\"] }) { sku name price } }"
  }'
```

#### Step 2: Seed Stock in Inventory
Use the REST API via the Gateway:

```bash
curl -X POST http://localhost:8081/inventory/inventory/PROD-123/stock \
  -H "Content-Type: application/json" \
  -d '{"qty": 100}'
```

#### Step 3: Place an Order
Use the REST API via the Gateway:

```bash
curl -X POST http://localhost:8081/order/orders \
  -H "Content-Type: application/json" \
  -d '{"orderId": "ORD-001", "sku": "PROD-123", "qty": 5}'
```

#### Step 4: Verify Results
- **Check Order Status**: 
  ```bash
  curl -X GET http://localhost:8081/order/orders/ORD-001
  ```
  (Expected status: `RESERVED`)

- **Check Stock in Inventory (Direct)**: 
  ```bash
  curl -X GET http://localhost:8081/inventory/inventory/PROD-123
  ```
  (Expected stock: `95`)

- **Check Stock in Catalog (Eventually Consistent)**: 
  ```bash
  curl -X POST http://localhost:8081/catalog/graphql \
    -H "Content-Type: application/json" \
    -d '{ "query": "query { productBySku(sku: \"PROD-123\") { sku stockLevel } }" }'
  ```
  (Expected `stockLevel`: `95`)

## Distributed Tracing with Zipkin

All services in this project are instrumented with Micrometer Tracing and OpenTelemetry to provide full observability.

### How to View Traces:
1.  **Perform the Demo Flow**: Complete Steps 1-3 in the "Demo Flow" section.
2.  **Open Zipkin**: Navigate to [http://localhost:9411](http://localhost:9411).
3.  **Run Query**: Click "Run Query" to find the latest traces.
4.  **Analyze**: 
    -   **Gateway Span**: Shows the initial request entry.
    -   **Order Service Span**: Shows the order being persisted and the Kafka event being published.
    -   **Inventory Service Span**: Shows the consumer reacting to the "Order Created" event and updating Couchbase.
    -   **Propagation**: Notice how the trace ID is preserved across the HTTP gateway call and the asynchronous Kafka message.
