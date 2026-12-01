# 🛒 E-Commerce Platform

A full-stack e-commerce application built with **Angular** (frontend), **Spring Boot** (backend), and **Redis** caching for fast product and catalog queries.

## ✨ Features

- Product catalog with search, filtering, and pagination
- Product details and category browsing
- Shopping cart and checkout flow
- User authentication and authorization (JWT)
- Order management and order history
- Admin dashboard (manage products, categories, orders)
- Redis caching for frequently accessed data
- RESTful API with validation and global error handling

## 🧰 Tech Stack

| Layer     | Technology                                   |
|-----------|----------------------------------------------|
| Frontend  | Angular 17+, TypeScript, RxJS, Angular Material |
| Backend   | Spring Boot 3, Spring Web, Spring Data JPA, Spring Security |
| Database  | PostgreSQL / MySQL                           |
| Cache     | Redis (Spring Cache abstraction)             |
| Build     | Maven, npm / Angular CLI                     |
| DevOps    | Docker, Docker Compose                       |

## 🏗️ Architecture

```
┌──────────────┐     HTTP/REST     ┌──────────────────┐
│   Angular    │ ────────────────► │   Spring Boot    │
│   Frontend   │ ◄──────────────── │   REST API       │
└──────────────┘                   └────────┬─────────┘
                                            │
                          ┌─────────────────┼─────────────────┐
                          ▼                                   ▼
                   ┌─────────────┐                    ┌─────────────┐
                   │    Redis    │  (cache hit)       │  PostgreSQL │
                   │    Cache    │                    │   Database  │
                   └─────────────┘                    └─────────────┘
```

## 📁 Project Structure

```
ecommerce/
├── backend/                  # Spring Boot application
│   ├── src/main/java/com/example/ecommerce/
│   │   ├── config/           # Security, Cache, CORS config
│   │   ├── controller/       # REST controllers
│   │   ├── dto/              # Data transfer objects
│   │   ├── entity/           # JPA entities
│   │   ├── exception/        # Global exception handling
│   │   ├── repository/       # Spring Data repositories
│   │   ├── service/          # Business logic (with caching)
│   │   └── EcommerceApplication.java
│   ├── src/main/resources/
│   │   └── application.yml
│   └── pom.xml
├── frontend/                 # Angular application
│   ├── src/app/
│   │   ├── core/             # Interceptors, guards, services
│   │   ├── shared/           # Shared components and pipes
│   │   ├── features/         # products, cart, checkout, orders, admin
│   │   └── app.routes.ts
│   ├── angular.json
│   └── package.json
├── docker-compose.yml
└── README.md
```

## ✅ Prerequisites

- Java 17+
- Maven 3.8+
- Node.js 18+ and npm
- Angular CLI (`npm install -g @angular/cli`)
- Docker & Docker Compose (recommended)

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ecommerce.git
cd ecommerce
```

### 2. Start infrastructure (PostgreSQL + Redis)

```bash
docker-compose up -d
```

### 3. Run the backend

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

The API runs at **http://localhost:8080**.

### 4. Run the frontend

```bash
cd frontend
npm install
ng serve
```

The app runs at **http://localhost:4200**.

## ⚙️ Configuration

`backend/src/main/resources/application.yml`:

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ecommerce
    username: postgres
    password: postgres
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
  cache:
    type: redis
    redis:
      time-to-live: 600000   # 10 minutes
  data:
    redis:
      host: localhost
      port: 6379

jwt:
  secret: change-me-to-a-long-random-secret
  expiration-ms: 86400000
```

### Docker Compose

```yaml
version: "3.8"
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

## ⚡ Caching Strategy

Caching is implemented with Spring's cache abstraction backed by **Redis**.

### Enable caching

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {
        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(
                    RedisSerializationContext.SerializationPair.fromSerializer(
                        new GenericJackson2JsonRedisSerializer()));
    }
}
```

### Use in services

```java
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id")
    public ProductDto getProductById(Long id) { ... }

    @Cacheable(value = "productList", key = "#page + '-' + #size")
    public Page<ProductDto> getProducts(int page, int size) { ... }

    @CachePut(value = "products", key = "#result.id")
    public ProductDto updateProduct(Long id, ProductDto dto) { ... }

    @CacheEvict(value = {"products", "productList"}, allEntries = true)
    public void deleteProduct(Long id) { ... }
}
```

### What is cached

| Cache         | Data                       | TTL    | Evicted on                  |
|---------------|----------------------------|--------|-----------------------------|
| `products`    | Single product details     | 10 min | Product update / delete     |
| `productList` | Paginated product listings | 10 min | Any product change          |
| `categories`  | Category tree              | 30 min | Category change             |

> **Note:** Cart, orders, and user data are **not** cached, to avoid stale data.

### Verify caching

```bash
docker exec -it <redis-container> redis-cli
127.0.0.1:6379> KEYS *
```

> Prefer an in-memory cache without Redis? Swap to **Caffeine** by setting `spring.cache.type: caffeine`.

## 📡 API Endpoints

| Method | Endpoint                  | Description              | Auth   |
|--------|---------------------------|--------------------------|--------|
| POST   | `/api/auth/register`      | Register a new user      | Public |
| POST   | `/api/auth/login`         | Login and get JWT        | Public |
| GET    | `/api/products`           | List products (paged)    | Public |
| GET    | `/api/products/{id}`      | Get product details      | Public |
| POST   | `/api/products`           | Create product           | Admin  |
| PUT    | `/api/products/{id}`      | Update product           | Admin  |
| DELETE | `/api/products/{id}`      | Delete product           | Admin  |
| GET    | `/api/categories`         | List categories          | Public |
| GET    | `/api/cart`               | Get current user's cart  | User   |
| POST   | `/api/cart/items`         | Add item to cart         | User   |
| POST   | `/api/orders`             | Place an order           | User   |
| GET    | `/api/orders`             | Get order history        | User   |

## 🧪 Testing

```bash
# Backend
cd backend
mvn test

# Frontend
cd frontend
ng test
ng e2e
```

## 📦 Production Build

```bash
# Backend JAR
cd backend
mvn clean package -DskipTests

# Frontend bundle
cd frontend
ng build --configuration production
```

## 🗺️ Roadmap

- [ ] Payment gateway integration (Stripe / PayPal)
- [ ] Product reviews and ratings
- [ ] Wishlist
- [ ] Email notifications
- [ ] Elasticsearch-powered search

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 👤 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- Email: your.email@example.com
