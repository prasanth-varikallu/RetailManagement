# Architectural Design

Below is a concise summary of the requirements for both technical and non-technical audiences.

---

## Overview of Requirements

1.  **Catalog Management**  
    -   Create, view, and search products (SKU, price, tags, etc.) via a flexible API.  
    -   Uses a catalog service (Spring Boot WebFlux + GraphQL + MongoDB).

2.  **Order Management**  
    -   Place orders (product SKU and quantity).  
    -   Publish order events for other services.  
    -   Uses an order service (Spring Boot WebFlux + Kafka producer + R2DBC + H2 for persistence).

3.  **Inventory Management**  
    -   React to new orders, reserve stock, and update inventory.  
    -   Uses an inventory service (Kafka consumer, and Couchbase DB for persistence).  
    -   Publishes "Inventory Reserved" or "Inventory Out of Stock" events.

4.  **Single Entry Point**  
    -   Clients communicate through one endpoint, which routes internally.  
    -   Uses a gateway (Spring Cloud Gateway).

5.  **Event-Driven Integration**  
    -   Services remain loosely coupled via asynchronous events.  
    -   Implemented using Kafka topics and consumer groups.

6.  **Scalability & Non-Blocking**  
    -   Services use non-blocking I/O (WebFlux/Project Reactor).  
    -   Efficiently handle concurrent requests.

7.  **Repeatable Deployment**  
    -   Deploy consistently with containers plus Kubernetes manifests.  

8.  **Controlled Change Management**  
    -   Source-controlled configs with GitOps (Kustomize + Argo CD).  

---

**Key Points**
- Independent services each handle their own logic.
- Kafka topics facilitate asynchronous communication.
- MongoDB is used for product data storage, Couchbase for inventory data, and H2 for order data.

---

## System Context

```mermaid
flowchart LR
   A[User] -->|Uses| G[Gateway]
   G -->|Routes requests| C[Catalog Service]
   G -->|Routes requests| O[Order Service]
   G -->|Routes requests| I[Inventory Service]
   O --> H2DB[H2 DB]
   K[Kafka] .-> O
   O .-> K
   K .-> I
   I --> CDB[Couchbase DB]
   A <--->|Sees outcomes| G

   subgraph "EV" [Event bus for loose coupling]
      K
   end
```
**Key Points**
- A single gateway handles all external traffic.
- Catalog, Order, and Inventory services publish/consume events via Kafka.
- Users do not see or know about internal service addresses.
- Inventory Service uses Couchbase DB and Order Service uses H2 DB for persistence.

---

## Container Diagram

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
**Key Points**
- Independent services each handle their own logic.
- Kafka topics facilitate asynchronous communication.
- MongoDB is used for product data storage, Couchbase for inventory data, and H2 for order data.

---

## High-Level Sequence Diagram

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

**Flow Explanation**
1.  The user places an order via the gateway.
2.  Order Service publishes the event to Kafka.
3.  Inventory Service reacts, checks stock in Couchbase DB, and attempts reservation.
4.  Based on stock availability, Inventory Service publishes either an "Inventory Reserved" or "Inventory Out of Stock" event to Kafka.
5.  Order Service consumes this event and updates the order status in H2 accordingly.
6.  An acknowledgment of the final order status is sent back to the user.

---

## Summary

-   **Non-Blocking Services**: Use of WebFlux/Project Reactor ensures scalability.
-   **Loose Coupling**: Kafka decouples services, enabling independent evolution.
-   **Single Endpoint**: Users only know the gateway, not the internal addresses.
-   **GitOps**: Deployments are managed through a Git-based workflow for traceability.
