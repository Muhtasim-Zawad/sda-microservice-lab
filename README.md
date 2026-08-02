# Microservice Project

A Spring Boot microservice-based application built with Spring Cloud. It provides REST APIs for managing employees, customers, products, and orders, with an API Gateway as the single entry point and a Eureka Service Registry for discovery.

## Architecture

```
                  ┌─────────────────┐
   Client  ─────▶ │  API Gateway     │  (port 8080)
                  └────────┬────────┘
                           │  (load-balanced via Eureka)
        ┌─────────┬────────┴─────────┬──────────┐
        ▼         ▼                  ▼          ▼
 Employee   Customer    Product   Order
 Service    Service     Service    Service
 (9001)     (9002)      (9003)     (9004)
        └─────────┴─────────┬─────────┴──────────┘
                            ▼
               Eureka Service Registry (8761)
```

- **API Gateway** – Spring Cloud Gateway (WebFlux). Single entry point that routes and load-balances requests to the downstream services.
- **Service Registry** – Netflix Eureka Server. All services register here and discover each other.
- **Business services** – Each exposes its own REST API and owns its own MongoDB database.

## Tech Stack

- Java 21
- Spring Boot 4.1.0
- Spring Cloud 2025.1.2
- Spring Cloud Gateway
- Spring Cloud Netflix Eureka (Client & Server)
- Spring Data MongoDB
- Lombok
- Maven

## Services & Ports

| Service | Port | Description |
|---|---|---|
| service-registry | 8761 | Eureka Server for service discovery |
| api-gateway | 8080 | Spring Cloud Gateway (entry point) |
| employee-service | 9001 | Employee CRUD APIs |
| customer-service | 9002 | Customer CRUD APIs |
| product-service | 9003 | Product CRUD APIs |
| order-service | 9004 | Order CRUD APIs |

## Gateway Routes

| Path | Target service |
|---|---|
| `/employees/**` | employee-service |
| `/customers/**` | customer-service |
| `/products/**` | product-service |
| `/orders/**` | order-service |

## API Endpoints (through the Gateway)

Each service exposes:

- `POST /{resource}/` – create a new entity
- `GET /{resource}/{id}` – find an entity by ID

Example: `POST http://localhost:8080/customers/`

## Database

Data is stored in MongoDB (one database per service: `employee_db`, `customer_db`, `product_db`, `order_db`). Connection details live in each service's local configuration.

> **Note:** `application.properties` / `application-local.properties` files are intentionally **gitignored**. They contain environment-specific settings such as the MongoDB connection URI. Create your own copies and set the correct connection strings for your environment.

## Getting Started

### Prerequisites

- JDK 21
- Maven
- A running MongoDB instance (e.g., MongoDB Atlas or local MongoDB)

### Run

Each service is an independent Spring Boot application. Start them in the following order:

1. `service-registry`
2. `api-gateway`
3. `employee-service`, `customer-service`, `product-service`, `order-service` (any order)

Run each from its own directory:

```bash
mvn spring-boot:run
```

The services register with Eureka, so the API Gateway can discover and route to them automatically.

## Project Structure

```
api-gateway/          Spring Cloud Gateway entry point
service-registry/     Eureka Server
customer-service/     Customer REST API + persistence
employee-service/     Employee REST API + persistence
order-service/        Order REST API + persistence
product-service/      Product REST API + persistence
```
