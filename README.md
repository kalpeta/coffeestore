# CoffeeStore

Spring Boot 3.5.x (Java 21). Modular monolith roadmap (28 days).

## Status
- **Day 1**: Running app exposing `GET /products` (hardcoded list)
- Layers: controller → service → repository

## Run
```bash
./mvnw spring-boot:run
# then visit http://localhost:8080/products