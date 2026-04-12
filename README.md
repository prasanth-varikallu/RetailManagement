# Microservices Demo - Product, Order, and Inventory

This project is a microservices-based demo showcasing an event-driven architecture using Spring Boot (WebFlux), Kafka, MongoDB, Couchbase, and GraphQL.

## Architecture

1.  **Gateway (8081)**: Spring Cloud Gateway acting as the single entry point.
2.  **Catalog Service (8080)**: Manages product metadata using MongoDB and provides a GraphQL API.
3.  **Order Service (8080)**: Handles order placement, persists data in H2 (via R2DBC), and publishes events to Kafka.
4.  **Inventory Service (8080)**: Manages stock levels in Couchbase and reacts to "Order Created" events from Kafka.

## Justification for Catalog Service

The `catalog-service` is kept separate from `inventory-service` to demonstrate:
- **Separation of Concerns**: Product metadata (name, description, price) vs. dynamic stock availability.
- **Heterogeneous Tech Stack**: Using MongoDB and GraphQL for Catalog vs. Couchbase and Kafka for Inventory.
- **Independent Scalability**: Catalog is high-read (browsing), while Inventory is high-write (stock updates).

## How to Run

### 1. Build and Run with Docker Compose
Ensure you have Docker and Docker Compose installed.

```bash
docker-compose up --build
```

This will start:
- Infrastructure: Kafka, MongoDB, Couchbase.
- Services: Catalog, Order, Inventory, and Gateway.
- Auto-setup: A `couchbase-setup` container will automatically initialize the Couchbase cluster and create the `inventory-bucket`.

### 2. Demo Flow

#### Step 1: Create a Product in Catalog
Use the GraphQL endpoint via the Gateway: `POST http://localhost:8081/catalog/graphql`

**Payload:**
```json
{
  "query": "mutation { createProduct(input: { sku: \"PROD-123\", name: \"Amazing Gadget\", price: 99.99, tags: [\"electronics\"] }) { id sku name } }"
}
```

#### Step 2: Seed Stock in Inventory
Use the REST API via the Gateway: `POST http://localhost:8081/inventory/inventory/PROD-123/stock`

**Payload:**
```json
{ "qty": 50 }
```

#### Step 3: Place an Order
Use the REST API via the Gateway: `POST http://localhost:8081/order/orders`

**Payload:**
```json
{
  "orderId": "ORD-001",
  "sku": "PROD-123",
  "qty": 2
}
```

#### Step 4: Verify Result
- **Check Order Status**: `GET http://localhost:8081/order/orders/ORD-001` (Should be `RESERVED`)
- **Check Inventory**: `GET http://localhost:8081/inventory/inventory/PROD-123` (Stock should be `48`)

## Kubernetes Deployment
Kustomize manifests are located in `demo-gitops/k8s/demo/`.

```bash
kubectl apply -k demo-gitops/k8s/demo/
```
