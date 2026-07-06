# 📚 Online Book Store API

[![Java 21](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot 3.2.0](https://img.shields.io/badge/Spring%20Boot-3.2.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![MySQL 8.0](https://img.shields.io/badge/MySQL-8.0-blue.svg)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Infrastructure-Docker-blue.svg)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🌟 Introduction

Welcome to the **Online Book Store API**—a robust, production-ready RESTful web service designed to manage digital bookstore operations. This project solves a common real-world problem: providing a secure, highly scalable, and stateless backend to handle catalog curation, categories grouping, shopping cart persistence, and order fulfillment.

Whether you are an administrator managing catalog items or a customer browsing titles and ordering, this API coordinates complex actions under strong security constraints (RBAC) and data validations.

---

## 🛠 Tech Stack & Tools

- **Core Framework:** Java 21, Spring Boot 3.2.0
- **Data & Relational Mapping:** Spring Data JPA, Hibernate, MapStruct (Data Transfer Objects conversion)
- **Database Migration:** Liquibase (Declarative versioned migrations)
- **Security:** Spring Security, Stateless JSON Web Tokens (JWT)
- **API Documentation & Exploration:** OpenAPI 3 / Swagger UI
- **Testing Infrastructure:** JUnit 5, Testcontainers (MySQL 8.0 containerized instances for isolated integration testing)
- **Deployment & Orchestration:** Docker, Docker Compose

---

## 📐 Architecture & Relational Schema

Below is the database relationship diagram illustrating the entity model designed for cart-to-order lifecycle management:

```mermaid
erDiagram
    USERS {
        Long id PK
        String email
        String password
        String firstName
        String lastName
        String shippingAddress
        Boolean isDeleted
    }
    ROLES {
        Long id PK
        String name
    }
    BOOKS {
        Long id PK
        String title
        String author
        String isbn
        BigDecimal price
        String description
        String coverImage
        Boolean isDeleted
    }
    CATEGORIES {
        Long id PK
        String name
        String description
        Boolean isDeleted
    }
    SHOPPING_CARTS {
        Long id PK
        Long userId FK
    }
    CART_ITEMS {
        Long id PK
        Long shoppingCartId FK
        Long bookId FK
        Integer quantity
    }
    ORDERS {
        Long id PK
        Long userId FK
        String status
        BigDecimal total
        LocalDateTime orderDate
        String shippingAddress
    }
    ORDER_ITEMS {
        Long id PK
        Long orderId FK
        Long bookId FK
        Integer quantity
        BigDecimal price
    }

    USERS ||--o{ USERS_ROLES : "assigns"
    ROLES ||--o{ USERS_ROLES : "resolves"
    USERS ||--|| SHOPPING_CARTS : "owns"
    SHOPPING_CARTS ||--o{ CART_ITEMS : "contains"
    CART_ITEMS }o--|| BOOKS : "references"
    BOOKS }o--o{ BOOKS_CATEGORIES : "groups"
    CATEGORIES ||--o{ BOOKS_CATEGORIES : "groups"
    USERS ||--o{ ORDERS : "places"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    ORDER_ITEMS }o--|| BOOKS : "references"
```

---

## 🚀 Key Features & Controller Operations

### 🔑 Authentication Controller (`/api/auth`)
- **`POST /registration`** — Registers a new user. Assigns the `ROLE_USER` by default and initializes an empty shopping cart.
- **`POST /login`** — Validates user credentials and returns a secure, stateless JWT token.

### 📚 Book Controller (`/api/books`)
- **`GET /`** — Lists all books. Fully paginated, sorted, and filtered to protect server resources (`ROLE_USER`).
- **`GET /{id}`** — Retrieves details of a specific book by ID (`ROLE_USER`).
- **`POST /`** — Inserts a new book into the library (`ROLE_ADMIN`).
- **`PUT /{id}`** — Updates book metadata by ID (`ROLE_ADMIN`).
- **`DELETE /{id}`** — Performs a safe, logical soft-delete of a book by ID (`ROLE_ADMIN`).

### 📁 Category Controller (`/api/categories`)
- **`GET /`** — Retrieves all book categories (`ROLE_USER`).
- **`GET /{id}`** — Retrieves details of a specific category (`ROLE_USER`).
- **`GET /{id}/books`** — Retrieves all books belonging to a specific category (`ROLE_USER`).
- **`POST /`** — Creates a new category (`ROLE_ADMIN`).
- **`PUT /{id}`** — Updates category details (`ROLE_ADMIN`).
- **`DELETE /{id}`** — Performs a logical soft-delete of a category (`ROLE_ADMIN`).

### 🛒 Shopping Cart Controller (`/api/cart`)
- **`GET /`** — Retrieves the authenticated user's current shopping cart and active items (`ROLE_USER`).
- **`POST /`** — Adds a book to the user's shopping cart (`ROLE_USER`).
- **`PUT /items/{cartItemId}`** — Updates the quantity of a specific item in the cart (`ROLE_USER`).
- **`DELETE /items/{cartItemId}`** — Removes an item from the shopping cart (`ROLE_USER`).

### 📦 Order Controller (`/api/orders`)
- **`POST /`** — Places an order. It transfers all active items from the user's shopping cart to a newly created order and clears the cart (`ROLE_USER`).
- **`GET /`** — Retrieves the logged-in user's order history (`ROLE_USER`).
- **`GET /{orderId}/items`** — Retrieves all order items for a specific order (`ROLE_USER`).
- **`GET /{orderId}/items/{itemId}`** — Retrieves a specific order item (`ROLE_USER`).
- **`PATCH /{id}`** — Updates the status of an order (`ROLE_ADMIN`).

---

## 🏗 Setup & Installation

### Prerequisites
- **JDK 21**
- **Maven 3.x**
- **Docker & Docker Compose**

### Running with Docker Compose (Recommended)
This spins up the MySQL 8.0 database and the Spring Boot application container synchronously:

1. Clone the repository:
   ```bash
   git clone https://github.com/IGORECHEKST/book-store.git
   cd book-store
   ```
2. Build the JAR package:
   ```bash
   mvn clean package -DskipTests
   ```
3. Start the stack:
   ```bash
   docker-compose up --build -d
   ```
4. Stop the stack:
   ```bash
   docker-compose down
   ```

### Running Locally
To run the Spring Boot application locally outside of Docker:
1. Ensure you have a MySQL server running on port `3307` or configure the `.env` variables.
2. Launch the application:
   ```bash
   mvn spring-boot:run
   ```

---

## 🧪 Testing

The suite uses **Testcontainers** to spin up an ephemeral MySQL 8.0 instance inside Docker. You do not need to install or configure a local MySQL instance for testing.
To execute unit and integration tests:
```bash
mvn test
```

---

## 📖 API Documentation & Swagger UI

Once the application is running, the live API documentation is automatically compiled and exposed via Swagger UI:
- **URL:** [http://localhost:8080/api/swagger-ui.html](http://localhost:8080/api/swagger-ui.html) (redirects to `/api/swagger-ui/index.html`)

---

## 📇 Postman Collection

To make testing and grading easy, a pre-configured Postman Collection is included in the project:
- **Location:** [postman/Book-Store-API.postman_collection.json](postman/Book-Store-API.postman_collection.json)

### How to use it:
1. **Import:** Open Postman and drag-and-drop the JSON file into your workspace.
2. **Auto-Auth Script:** The collection contains an automated test script on the `Login User` request. When you login, the response JWT token is automatically captured and saved as a collection variable (`{{jwtToken}}`).
3. **Stateless Authenticated Requests:** All other requests in the collection inherit this Bearer Token, allowing you to browse, edit cart items, and place orders seamlessly without copying tokens manually!

---

## 🧠 Engineering Challenges & Key Solutions

### 🚀 1. Stateful Database Integration in Test Suites
- **The Challenge:** Hardcoding SQL scripts or relying on H2 in-memory databases often misses database-specific behavior (e.g., specific MySQL syntax or lock constraints), leading to tests passing locally but failing in production.
- **The Solution:** Leveraged **Testcontainers** to dynamically provision a real, lightweight MySQL 8.0 instance inside a Docker container for the duration of the test suite. This guarantees parity with production database behaviors and constraint checks.

### 🔒 2. Securing Endpoints with Stateless JWT & Role-Based Security
- **The Challenge:** Transitioning to stateless REST APIs requires securely parsing and validating JWT authentication tokens on every request without creating session overhead, while enforcing role-based permissions (`USER` vs `ADMIN`).
- **The Solution:** Designed a stateless security filter intercepting requests to validate the `Authorization` header. Enabled method-level security (`@PreAuthorize`) on REST controllers to granularly enforce access rights.

### 🔄 3. Versioned Database Schema Evolution
- **The Challenge:** Coordinating changes to the relational database structure as features are added (like introducing categories and shopping carts) can lead to drift and synchronization errors between team members.
- **The Solution:** Integrated **Liquibase** database migrations. Outlined every schema mutation, constraints (primary/foreign keys), and seed data as versioned, declarative changelog sets (`.yaml` format). This ensures that running the application on any clean database instance reproduces the exact schema structure deterministically.

---

## 📺 Walkthrough & Demo Video

Watch a detailed walkthrough of the project, including its features and API testing demo:
- **Loom Presentation:** [Link to my Loom Presentation](https://www.loom.com/share/8801548b8384423f8a79b946dc9cc41a)

---

## 👨‍💻 Developed by
**Igor** - [GitHub Profile](https://github.com/IGORECHEKST)