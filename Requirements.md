# Requirements
Product/Catalog: Users need to create, view, and search products (SKU, price, tags, active status) through a flexible API. Tool: catalog-service (Spring Boot WebFlux) + GraphQL + MongoDB.
Ordering: Users need to place orders for a product SKU and quantity, and the system must record/publish that action as an event for other services. Tool: order-service (WebFlux) + Spring Kafka producer.
Inventory: The system must react to new orders by attempting to reserve stock and updating inventory state independently from ordering. Tool: inventory-service + Spring Kafka consumer (and later persistence if desired).
Single entrypoint/API governance: Clients should talk to one endpoint and not know internal service addresses; traffic is routed to GraphQL and order APIs. Tool: Spring Cloud Gateway.
Event-driven integration: Services must be loosely coupled so inventory can evolve without changing ordering, using asynchronous events. Tool: Kafka topics + consumer groups.
Scalable, non-blocking services: The services should handle concurrent requests efficiently on a laptop-scale setup. Tool: WebFlux/Project Reactor.
Repeatable deployment: The whole system should be deployable the same way every time. Tools: containers + Kubernetes manifests.
Controlled change management: Deployments should be driven from Git, so changes are auditable and reproducible. Tools: Kustomize (desired state) + Argo CD (GitOps sync).

