# EazeCart: Scalable E-Commerce Backend

EazeCart is the backend of an online store, built with **Java and Spring Boot**. It exposes REST APIs that let a mobile app or website register users, browse products, manage a shopping cart, track stock, and place orders, while keeping data correct when many customers buy at the same time.

<!-- DRAFT NOTE: This README is written from the project description. Before publishing, check every command, endpoint, table and folder name against your code, and delete this note. -->

---

## Table of contents

1. [What problem it solves](#what-problem-it-solves)
2. [Features](#features)
3. [Architecture](#architecture)
4. [Tech stack](#tech-stack)
5. [Key design decisions](#key-design-decisions)
6. [Authentication and roles](#authentication-and-roles)
7. [API reference](#api-reference)
8. [Getting started](#getting-started)
9. [Configuration](#configuration)
10. [Testing](#testing)
11. [Project structure](#project-structure)
12. [Future work](#future-work)
13. [Author](#author)

---

## What problem it solves

An online store needs more than a list of products. It must know who is logged in, what they are allowed to do, how many items are really in stock, and it must never sell the same last item to two people. EazeCart is the server-side system that handles all of this and is designed so the product catalog can grow without slowing down.

## Features

- **User accounts and login** with secure password handling and JWT tokens.
- **Role-based access:** customers can shop; admins can manage products and stock.
- **Product catalog** with create, read, update and delete, search and pagination.
- **Shopping cart:** add, change quantity, remove items.
- **Inventory management:** stock is checked and reduced when an order is placed.
- **Order management:** orders are created in a single database transaction, so they either fully succeed or fully roll back.
- **Caching:** frequently viewed product data is cached in Redis for faster responses.
- **Validation and error handling:** invalid requests get clear error messages.
- **Containerized:** runs the same way everywhere with Docker.

## Architecture

```
 Client (web / mobile / Postman)
        |  HTTPS + JWT
        v
 Controller layer      -> receives requests, validates input
        |
 Service layer         -> business rules (stock checks, order logic)
        |
 Repository layer      -> database access (Spring Data / JPA)
        |
 PostgreSQL            <- source of truth
 Redis                 <- cache for hot product data
```

The code is split into layers so each one has a single job. This makes the project easier to test and change.

## Tech stack

| Area | Technology | Why |
|------|-----------|-----|
| Language | Java | Strong typing, widely used in enterprise backends |
| Framework | Spring Boot | Fast setup for REST APIs |
| Security | Spring Security + JWT | Stateless authentication and role checks |
| Database | PostgreSQL | Reliable transactions and indexing |
| Cache | Redis | Fast reads for popular products |
| Containers | Docker | Consistent environments |
| Testing | JUnit | Unit tests for services and logic |

## Key design decisions

- **Transactions for orders.** Placing an order touches the cart, inventory and order tables. Doing it in one transaction prevents half-finished orders and overselling.
- **Indexing and pagination.** Indexes on commonly searched columns and paged results keep product listing fast even with many products.
- **Caching.** Product details rarely change but are read often, so they are cached in Redis and refreshed when a product is updated.
- **Stateless authentication.** JWT tokens mean the server does not store sessions, so it can be scaled across several instances.
- **Validation at the edge.** Requests are validated before reaching business logic, which keeps bad data out of the database.

## Authentication and roles

1. The user registers and logs in. The server returns a **JWT token**.
2. The client sends the token with every request: `Authorization: Bearer <token>`.
3. Spring Security checks the token and the user's role before running the request.

| Role | Can do |
|------|--------|
| `USER` | Browse products, manage own cart, place and view own orders |
| `ADMIN` | Everything a user can do, plus manage products and inventory |

## API reference

<!-- Replace this table with your real endpoints, or link to your Swagger / Postman documentation. -->

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/auth/register` | Create an account | Public |
| POST | `/api/auth/login` | Log in and receive a JWT | Public |
| GET | `/api/products` | List products (supports `page` and `size`) | Public |
| GET | `/api/products/{id}` | Get one product | Public |
| POST | `/api/products` | Create a product | Admin |
| PUT | `/api/products/{id}` | Update a product | Admin |
| DELETE | `/api/products/{id}` | Delete a product | Admin |
| GET | `/api/cart` | View my cart | User |
| POST | `/api/cart/items` | Add an item to the cart | User |
| DELETE | `/api/cart/items/{id}` | Remove an item | User |
| POST | `/api/orders` | Place an order from the cart | User |
| GET | `/api/orders` | List my orders | User |

**Example: log in**

```http
POST /api/auth/login
Content-Type: application/json

{ "email": "user@example.com", "password": "your-password" }
```

```json
{ "token": "eyJhbGciOiJIUzI1NiJ9..." }
```

**Common error responses**

| Status | Meaning |
|--------|---------|
| 400 | Invalid input |
| 401 | Missing or invalid token |
| 403 | Not allowed for your role |
| 404 | Item not found |
| 409 | Not enough stock |

## Getting started

### Prerequisites

- Java 17 or later
- PostgreSQL
- Redis
- Docker (optional)

### Run locally

```bash
git clone https://github.com/Pawann30/EazeCart.git
cd EazeCart
# set the environment variables from the Configuration section, then:
./mvnw spring-boot:run
```

The API starts on http://localhost:8080.

### Run with Docker

```bash
docker build -t eazecart .
docker run -p 8080:8080 --env-file .env eazecart
```

## Configuration

| Variable | Purpose |
|----------|---------|
| `DB_URL` | PostgreSQL connection URL |
| `DB_USERNAME` / `DB_PASSWORD` | Database credentials |
| `REDIS_HOST` / `REDIS_PORT` | Redis connection |
| `JWT_SECRET` | Secret used to sign tokens |

Never commit real passwords or secrets to GitHub.

## Testing

```bash
./mvnw test
```

Unit tests are written with JUnit.

## Project structure

<!-- Replace with your real folders. -->

```
src/main/java/.../eazecart/
├── controller/   # REST endpoints
├── service/      # business logic
├── repository/   # database access
├── model/        # entities
├── security/     # JWT and Spring Security config
└── config/       # Redis and app configuration
src/test/         # JUnit tests
Dockerfile
```

## Future work

- Payment gateway integration.
- Product search with filters and sorting.
- Order status tracking and email notifications.
- API documentation with Swagger / OpenAPI.

## Author

Pawan Raj Prajapati: [GitHub](https://github.com/Pawann30) | [LinkedIn](https://www.linkedin.com/in/pawan-raj-prajapati30/)
