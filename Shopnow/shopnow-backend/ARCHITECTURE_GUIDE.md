# ShopNow Microservices Architecture Guide

This guide provides a comprehensive documentation of the ShopNow e-commerce platform backend, which is built using Spring Boot microservices architecture. This documentation serves as a blueprint for recreating the exact same system.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture Overview](#architecture-overview)
4. [Microservices Breakdown](#microservices-breakdown)
5. [Database Schema](#database-schema)
6. [API Endpoints](#api-endpoints)
7. [Configuration Details](#configuration-details)
8. [Security Implementation](#security-implementation)
9. [Docker Setup](#docker-setup)
10. [Deployment Instructions](#deployment-instructions)
11. [Development Setup](#development-setup)

## Project Overview

ShopNow is an e-commerce platform backend built with Spring Boot microservices. It consists of:

- **Product Service**: Manages product catalog and inventory
- **User Service**: Handles user authentication, registration, and management
- **Shopping Cart Service**: Manages user shopping carts and product associations
- **API Gateway**: Routes requests to appropriate services and handles authentication
- **Config Server**: Centralized configuration management
- **Discovery Server**: Service registry and discovery (Eureka)
- **Keycloak**: Identity and access management
- **PostgreSQL**: Primary database

## Technology Stack

- **Framework**: Spring Boot 3.1.7
- **Language**: Java 17
- **Build Tool**: Maven
- **Database**: PostgreSQL
- **Security**: OAuth2 Resource Server, JWT, Keycloak
- **Service Discovery**: Netflix Eureka
- **API Gateway**: Spring Cloud Gateway
- **Configuration Management**: Spring Cloud Config
- **Documentation**: Swagger/OpenAPI 3.0
- **Containerization**: Docker, Docker Compose
- **Testing**: JUnit, Spring Boot Test

## Architecture Overview

```
┌─────────────────┐    ┌──────────────────┐
│   API Gateway   │────│   Keycloak       │
│   (Port: 5860)  │    │   (Port: 8080)   │
└─────────────────┘    └──────────────────┘
         │                        │
         └────────────┬────────────┘
                      │
         ┌────────────▼────────────┐
         │   Discovery Server      │
         │   (Eureka, Port: 8761) │
         └────────────┬────────────┘
                      │
    ┌─────────────────┼─────────────────┐
    │                 │                 │
┌─────────┐  ┌─────────────┐  ┌─────────────┐
│Product  │  │  User       │  │Shopping Cart│
│Service  │  │  Service    │  │  Service    │
│(5861)   │  │  (5865)     │  │  (5863)     │
└─────────┘  └─────────────┘  └─────────────┘
    │              │                 │
    └──────────────┼─────────────────┘
                   │
         ┌─────────▼─────────┐
         │  PostgreSQL       │
         │  (Port: 5432)     │
         └───────────────────┘
```

## Microservices Breakdown

### 1. Product Service (Port: 5861)

**Purpose**: Manages product catalog, inventory, and product-related operations.

**Maven Dependencies**:
- spring-boot-starter-data-jpa
- spring-boot-starter-web
- spring-cloud-starter-config
- spring-cloud-starter-netflix-eureka-client
- spring-cloud-starter-bootstrap
- spring-cloud-starter-openfeign
- postgresql (runtime)
- spring-boot-starter-tomcat (provided)
- springdoc-openapi-starter-webmvc-ui (2.3.0)

**Key Components**:

#### Entity: Product
```java
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private long id;

    private String name;
    private long price;
    private String description;
    private String category;

    // Getters and setters...
}
```

#### Repository: ProductRepository
```java
public interface ProductRepository extends JpaRepository<Product, Long> {
    // Standard JPA repository methods
}
```

#### Service: ProductService
```java
@Service
public class ProductService {
    @Autowired
    ProductRepository productRepository;

    public ResponseEntity<List<Product>> allProducts() {
        return ResponseEntity.ok(productRepository.findAll());
    }

    public ResponseEntity<Product> getProductById(Long productId) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new RuntimeException("Product not found in DB"));
        return ResponseEntity.ok(product);
    }

    public ResponseEntity<Product> createProduct(Product product) {
        return ResponseEntity.ok().body(productRepository.save(product));
    }

    public ResponseEntity<Product> updateProduct(Long productId, Product updatedProduct) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new RuntimeException("Product not found in DB"));

        product.setName(updatedProduct.getName());
        product.setPrice(updatedProduct.getPrice());
        product.setCategory(updatedProduct.getCategory());
        product.setDescription(updatedProduct.getDescription());

        productRepository.save(product);
        return ResponseEntity.ok(product);
    }

    public ResponseEntity<String> deleteProduct(Long id) {
        if (productRepository.existsById(id)) {
            productRepository.deleteById(id);
            return ResponseEntity.ok("Product deleted successfully");
        } else {
            throw new RuntimeException("Product not found in DB");
        }
    }
}
```

#### Controller: ProductController
```java
@RestController
@RequestMapping("api/product")
@Tag(name = "product", description = "Product Endpoints")
public class ProductController {
    @Autowired
    ProductService productService;

    @GetMapping
    public ResponseEntity<List<Product>> getAll() {
        return productService.allProducts();
    }

    @GetMapping("{id}")
    public ResponseEntity<Product> getProductById(@PathVariable("id") Long productId) {
        return productService.getProductById(productId);
    }

    @PostMapping
    public ResponseEntity<Product> createProduct(@RequestBody Product product) {
        return productService.createProduct(product);
    }

    @PutMapping("{id}")
    public ResponseEntity<Product> updateProduct(@PathVariable("id") Long productId,
            @RequestBody Product updatedProduct) {
        return productService.updateProduct(productId, updatedProduct);
    }

    @DeleteMapping("{id}")
    public ResponseEntity<String> deleteById(@PathVariable("id") Long id) {
        return productService.deleteProduct(id);
    }

    @DeleteMapping("/deleteAll")
    public ResponseEntity<String> deleteAll() {
        return productService.deleteAllProducts();
    }
}
```

### 2. User Service (Port: 5865)

**Purpose**: Handles user authentication, registration, and user management.

**Additional Dependencies**:
- spring-boot-starter-validation

**Key Components**:

#### Entity: User
```java
@Entity
@Table(name = "userservice_users", uniqueConstraints = {
    @UniqueConstraint(columnNames = "username"),
    @UniqueConstraint(columnNames = "email") })
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;

    @NotBlank
    @Size(max = 20)
    private String username;

    @NotBlank
    @Size(max = 50)
    @Email
    private String email;

    @NotBlank
    @Size(max = 120)
    private String password;

    // Constructors, getters and setters...
}
```

#### DTOs:
- LoginRequest: username, password
- SignupRequest: username, email, password
- UpdateUserRequest: email, password
- JwtResponse: accessToken, id, username, email
- MessageResponse: message

#### Service: UserService
Key features:
- User authentication with BCrypt password encoding
- JWT token generation via Keycloak
- User registration with uniqueness validation
- User deletion with cascading shopping cart removal
- User profile updates

### 3. Shopping Cart Service (Port: 5863)

**Purpose**: Manages shopping carts and product associations.

**Key Components**:

#### Entity: ShoppingCart
```java
@Entity
public class ShoppingCart {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private long id;

    @Column(unique = true)
    private String shoppingCartName;

    @ManyToMany
    @JoinTable(name = "shopping_cart_product",
        joinColumns = @JoinColumn(name = "shopping_cart_id"),
        inverseJoinColumns = @JoinColumn(name = "product_id"))
    Set<Product> products;

    // Getters and setters...
}
```

#### Entity: Product (in Shopping Cart Service)
```java
@Entity
public class Product {
    @Id
    private long id;
    private String name;
    private long price;
    private String description;
    private String category;

    @ManyToMany(mappedBy = "products")
    private Set<ShoppingCart> shoppingCarts;

    // Getters and setters...
}
```

#### Service: ShoppingCartService
Key features:
- Create shopping carts by name
- Add/remove products to/from carts
- Calculate total cart price (integrates with Product Service)
- Retrieve carts by ID or name

### 4. API Gateway (Port: 5860)

**Purpose**: Routes requests to appropriate services and handles authentication.

**Additional Dependencies**:
- spring-cloud-starter-gateway
- spring-boot-starter-oauth2-resource-server
- spring-boot-starter-security
- spring-boot-starter-actuator

**Route Configuration**:
- `/api/product/**` → PRODUCT-SERVICE
- `/api/shopping-cart/**` → SHOPPING-CART-SERVICE
- `/api/user/**` → USER-SERVICE

**Security Configuration**:
- OAuth2 Resource Server with JWT validation
- CORS enabled for all HTTP methods
- Public endpoints: signin, signup, swagger docs, eureka

### 5. Config Server (Port: 5859)

**Purpose**: Centralized configuration management.

**Configuration**:
- Native profile for local development
- Git backend for production (recommended)

### 6. Discovery Server (Port: 8761)

**Purpose**: Service registry and discovery using Netflix Eureka.

**Configuration**:
- Disabled self-registration
- No registry fetching

## Database Schema

### PostgreSQL Database (Port: 5432)

**Tables**:
1. `product` - Product catalog
2. `userservice_users` - User accounts
3. `shopping_cart` - Shopping cart information
4. `shopping_cart_product` - Many-to-many relationship table

**Initial Data** (from product-data.sql):
```sql
INSERT INTO public.product (id,category,description,name,price) VALUES
 (3,'Thời trang nữ','Màu sắc thực tế của mặt hàng có thể hơi khác so với hình ảnh hiển thị trên trang web','Áo len ren màu hồng cardigan nữ',200000),
 (2,'Điện thoại','IPhone 15 Pro Max là sản phẩm cao cấp nhất trong bộ sưu tập 15 series','Điện thoại Apple iPhone 15 Pro Max 256GB',29690000),
 (4,'Giày dép nữ','một phiên bản mới của mẫu giày huyền thoại Air Jordan 1','Nike Air Jordan 1 Mid Chicago Toe Like Auth',1190000),
 (5,'Điện thoại','MacBook Pro 14 inch M4 2024','MacBook Pro 14 inch M4 2024',40000000),
 (6,'Sắc đẹp','Emmié Soothing & Hydrating Derma Cleansing','Gel Rửa Mặt Emmié Soothing',280000),
 (7,'Thời trang nữ','Chiếc quần legging với thiết kế cao cấp','Quần Tập Gym Nữ Cạp Chéo',299000),
 (8,'Thời trang','Đế dép thường được thiết kế chống trượt','Dép đi trong nhà siêu xinh nam nữ',387000),
 (9,'Thiết bị điện tử','Công nghệ UltraMix hòa tan bột giặt','Máy giặt Electrolux Inverter 11 kg',15690000);
```

## API Endpoints

### Product Service Endpoints
- `GET /api/product` - Get all products
- `GET /api/product/{id}` - Get product by ID
- `POST /api/product` - Create new product
- `PUT /api/product/{id}` - Update product
- `DELETE /api/product/{id}` - Delete product
- `DELETE /api/product/deleteAll` - Delete all products

### User Service Endpoints
- `POST /api/user/signin` - User authentication
- `POST /api/user/signup` - User registration
- `DELETE /api/user/delete/{userId}` - Delete user account
- `PUT /api/user/update/{userId}` - Update user account

### Shopping Cart Service Endpoints
- `POST /api/shopping-cart?name={name}` - Create shopping cart
- `POST /api/shopping-cart/{id}` - Add products to cart
- `DELETE /api/shopping-cart/{id}/products/{productId}` - Remove product from cart
- `GET /api/shopping-cart/totalprice/{id}` - Get cart total price
- `GET /api/shopping-cart/{id}` - Get cart by ID
- `GET /api/shopping-cart/by-name/{name}` - Get cart by name
- `GET /api/shopping-cart` - Get all carts
- `DELETE /api/shopping-cart/{id}` - Delete cart

## Configuration Details

### Application Properties (YAML)

#### Product Service (application.yaml)
```yaml
spring:
  application:
    name: product-service
  profiles:
    active: localhost

server:
  port: 5861

---
spring:
  config:
    activate:
      on-profile: localhost
  cloud:
    config:
      uri: http://config-server:5859

eureka:
  instance:
    hostname: product-service
    instance-id: ${spring.application.name}
  client:
    service-url:
      defaultZone: http://discovery-server:8761/eureka/

---
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/postgres?useSSL=false
    username: postgres
    password: admin
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format-sql: true
```

#### User Service (application.yaml)
```yaml
spring:
  application:
    name: user-service
  profiles:
    active: localhost

server:
  port: 5865

---
spring:
  config:
    activate:
      on-profile: localhost
  cloud:
    config:
      uri: http://config-server:5859

eureka:
  instance:
    hostname: user-service
    instance-id: ${spring.application.name}
  client:
    service-url:
      defaultZone: http://discovery-server:8761/eureka/

---
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/postgres?useSSL=false
    username: postgres
    password: admin
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format-sql: true

jwt:
  issuer_uri: http://keycloak:8080/realms/java-microservice-realm/protocol/openid-connect/token
  client_id: spring-cloud-client
  client_secret: AJufwN1eof8P5Gga5Y9atCFqdMuZEuKd
  grant_type: client_credentials
  scope: openid offline_access
```

#### Shopping Cart Service (application.yaml)
```yaml
spring:
  application:
    name: shopping-cart-service
  profiles:
    active: localhost

server:
  port: 5863

---
spring:
  config:
    activate:
      on-profile: localhost
  cloud:
    config:
      uri: http://config-server:5859

eureka:
  instance:
    hostname: shopping-cart-service
    instance-id: ${spring.application.name}
  client:
    service-url:
      defaultZone: http://discovery-server:8761/eureka/

---
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/postgres?useSSL=false
    username: postgres
    password: admin
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format-sql: true
```

### API Gateway Configuration (application.properties)
```properties
spring.application.name=api-gateway
server.port=5860
eureka.instance.hostname=api-gateway
eureka.instance.instance-id=${spring.application.name}
eureka.client.service-url.defaultZone=http://discovery-server:8761/eureka/
management.endpoints.web.base-path=/actuator
management.endpoints.web.exposure.include=*
spring.main.web-application-type=reactive

spring.cloud.gateway.discovery.locator.enabled=true

spring.cloud.gateway.routes[0].id=PRODUCT-SERVICE
spring.cloud.gateway.routes[0].uri=lb://PRODUCT-SERVICE
spring.cloud.gateway.routes[0].predicates[0]=Path=/api/product/**

spring.cloud.gateway.routes[1].id=SHOPPING-CART-SERVICE
spring.cloud.gateway.routes[1].uri=lb://SHOPPING-CART-SERVICE
spring.cloud.gateway.routes[1].predicates[0]=Path=/api/shopping-cart/**

spring.cloud.gateway.routes[2].id=USER-SERVICE
spring.cloud.gateway.routes[2].uri=lb://USER-SERVICE
spring.cloud.gateway.routes[2].predicates[0]=Path=/api/user/**

spring.security.oauth2.resourceserver.jwt.issuer-uri=http://keycloak:8080/realms/java-microservice-realm
```

## Security Implementation

### Authentication Flow
1. User registers/logs in through User Service
2. User Service validates credentials and generates JWT token via Keycloak
3. API Gateway validates JWT tokens for protected endpoints
4. Services communicate internally without additional authentication

### Keycloak Configuration
- **Realm**: java-microservice-realm
- **Client**: spring-cloud-client
- **Grant Type**: client_credentials
- **Scope**: openid offline_access

## Docker Setup

### Docker Compose Configuration
```yaml
services:
  api-gateway:
    build:
      context: ./api-gateway
      dockerfile: Dockerfile
    image: api-gateway:latest
    ports:
      - "5860:5860"
    depends_on:
      - keycloak
      - config-server
      - discovery-server
      - product-service
      - shopping-cart-service
      - user-service
      - postgres

  # ... other services similarly configured

  postgres:
    image: postgres:latest
    platform: linux/amd64
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: admin
    ports:
      - "6543:5432"

  keycloak-mysql:
    container_name: keycloak-mysql
    image: mysql:5.7
    platform: linux/amd64
    volumes:
      - ./mysql_keycloak_data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: keycloak
      MYSQL_USER: keycloak
      MYSQL_PASSWORD: password

  keycloak:
    container_name: keycloak
    image: quay.io/keycloak/keycloak:23.0.3
    command: [ "start-dev", "--import-realm" ]
    depends_on:
      - keycloak-mysql
    environment:
      DB_VENDOR: MYSQL
      DB_ADDR: keycloak-mysql
      DB_DATABASE: keycloak
      DB_USER: keycloak
      DB_PASSWORD: password
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"
    volumes:
      - ./keycloak-realms/:/opt/keycloak/data/import/
```

### Dockerfile Template (for all services)
```dockerfile
# Stage 1: Build the application
FROM openjdk:17-jdk-slim AS builder

WORKDIR /app
COPY . .
RUN ./mvnw clean package -DskipTests

# Stage 2: Run the application
FROM openjdk:17-jdk-slim

WORKDIR /app
COPY --from=builder /app/target/{service-name}-0.0.1-SNAPSHOT.war /app/{service-name}.war

CMD ["java", "-jar", "{service-name}.war"]
```

## Deployment Instructions

### Prerequisites
- Docker and Docker Compose installed
- Java 17
- Maven

### Steps
1. **Clone the repository**
2. **Navigate to project directory**
3. **Start the infrastructure services:**
   ```bash
   docker-compose up postgres keycloak-mysql keycloak -d
   ```
4. **Initialize the database:**
   ```bash
   docker exec -i postgres psql -U postgres -d postgres < product-data.sql
   ```
5. **Start the microservices:**
   ```bash
   docker-compose up discovery-server config-server -d
   ```
6. **Start the application services:**
   ```bash
   docker-compose up product-service shopping-cart-service user-service -d
   ```
7. **Start the API Gateway:**
   ```bash
   docker-compose up api-gateway -d
   ```

### Access Points
- **API Gateway**: http://localhost:5860
- **Keycloak Admin Console**: http://localhost:8080
- **Eureka Dashboard**: http://localhost:8761
- **Swagger UI**: http://localhost:5860/webjars/swagger-ui/index.html

## Development Setup

### Running Services Individually

1. **Start PostgreSQL:**
   ```bash
   docker run --name postgres -e POSTGRES_PASSWORD=admin -e POSTGRES_DB=postgres -p 5432:5432 -d postgres
   ```

2. **Start Keycloak with MySQL:**
   ```bash
   # Start MySQL for Keycloak
   docker run --name keycloak-mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=keycloak -e MYSQL_USER=keycloak -e MYSQL_PASSWORD=password -d mysql:5.7

   # Start Keycloak
   docker run -p 8080:8080 --name keycloak --link keycloak-mysql:keycloak-mysql -e DB_VENDOR=MYSQL -e DB_ADDR=keycloak-mysql -e DB_DATABASE=keycloak -e DB_USER=keycloak -e DB_PASSWORD=password -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:23.0.3 start-dev
   ```

3. **Start Discovery Server:**
   ```bash
   cd discovery-server
   ./mvnw spring-boot:run
   ```

4. **Start Config Server:**
   ```bash
   cd config-server
   ./mvnw spring-boot:run
   ```

5. **Start Product Service:**
   ```bash
   cd product-service
   ./mvnw spring-boot:run
   ```

6. **Start Shopping Cart Service:**
   ```bash
   cd shopping-cart-service
   ./mvnw spring-boot:run
   ```

7. **Start User Service:**
   ```bash
   cd user-service
   ./mvnw spring-boot:run
   ```

8. **Start API Gateway:**
   ```bash
   cd api-gateway
   ./mvnw spring-boot:run
   ```

## Key Implementation Details

### Inter-Service Communication
- Services use RestTemplate for HTTP communication
- Load balancing handled by Spring Cloud
- Service discovery via Eureka

### Data Consistency
- Shopping Cart Service fetches product details from Product Service for price calculations
- User deletion cascades to shopping cart deletion

### Error Handling
- Custom exception handling in User Service (GlobalExceptionHandler)
- Runtime exceptions for missing resources
- HTTP status codes properly returned

### Validation
- JPA validation on User entity (@NotBlank, @Email, @Size)
- Input validation in controllers

## Testing

### Postman Collection
The project includes a comprehensive Postman collection (`Spring Boot Microservice.postman_collection.json`) with all API endpoints and example requests.

### Sample API Calls

**Create Product:**
```bash
POST http://localhost:5860/api/product
{
    "name": "Sample Product",
    "price": 1000,
    "description": "Product description",
    "category": "Electronics"
}
```

**User Registration:**
```bash
POST http://localhost:5860/api/user/signup
{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
}
```

**User Login:**
```bash
POST http://localhost:5860/api/user/signin
{
    "username": "testuser",
    "password": "password123"
}
```

## Troubleshooting

### Common Issues

1. **Port Conflicts**: Ensure all ports (5860-5865, 8761, 5859, 8080, 5432) are available
2. **Database Connection**: Verify PostgreSQL is running and accessible
3. **Keycloak Configuration**: Ensure Keycloak realm is properly imported
4. **Service Dependencies**: Start services in the correct order (infrastructure first)

### Logs
- Check service logs using `docker-compose logs {service-name}`
- Monitor Eureka dashboard for service registration status
- Verify API Gateway routes are properly configured

This guide provides all the necessary information to recreate the ShopNow microservices architecture exactly as implemented in the original codebase.
