# Bonus Processing Spring Template

## Project Overview

This is a contemporary Spring Boot 3.4.0 application with Java 21 that processes bonus and payment transactions. The application follows modern Spring practices including REST API design, comprehensive testing, and API documentation.

## Technology Stack

- **Framework**: Spring Boot 3.4.0
- **Language**: Java 21
- **Build Tool**: Maven 3.x
- **Database**: H2 (embedded)
- **ORM**: Spring Data JPA
- **Testing**: JUnit 5, Spring Boot Test
- **API Documentation**: SpringDoc OpenAPI (Swagger 3)
- **Utilities**: Lombok

## Project Structure

```
src/
├── main/java/ru/spimex/shoppingbonus/bonus/
│   ├── BonusApplication.java                 # Spring Boot entry point
│   ├── Configuration.java                    # Spring configuration
│   ├── controller/
│   │   ├── HealthCheckController.java       # Health check endpoint
│   │   └── BonusController.java             # Payment and balance endpoints
│   ├── dto/
│   │   ├── error/ErrorResponse.java
│   │   └── responses/
│   │       ├── BonusBalanceResponseDTO.java
│   │       ├── AccountBalanceResponseDTO.java
│   │       └── PaymentResponseDTO.java
│   ├── exceptions/
│   │   ├── AccountNotFoundException.java
│   │   └── InsufficientBalanceException.java
│   ├── model/
│   │   ├── PaymentContext.java
│   │   ├── PaymentType.java
│   │   ├── SecurityContext.java
│   │   ├── PaymentState.java
│   │   ├── PaymentTransaction.java
│   │   ├── TransactionStatusType.java
│   │   └── states/
│   │       ├── PaymentStateFactory.java
│   │       ├── OnlinePurchaseState.java
│   │       ├── RefundOnlinePurchaseState.java
│   │       ├── ShopPurchaseState.java
│   │       └── LargePurchaseState.java
│   ├── repository/
│   │   ├── TransactionRepository.java
│   │   └── BankAccountRepository.java
│   └── service/
│       └── PaymentService.java
└── test/java/ru/spimex/shoppingbonus/bonus/
    ├── controller/
    │   └── HealthCheckControllerTest.java
    └── PaymentControllerTests (existing tests)
```

## Key Features

### REST API Endpoints

- `GET /api/health` - Health check endpoint
- `GET /api/payment/{shopType}/{amount}` - Process payment
- `GET /api/bankAccountOfEMoney` - Get bonus balance
- `GET /api/money` - Get account balance

### Architecture Patterns

- **State Pattern**: Payment state management for different payment types
- **DTO Pattern**: Data transfer objects for request/response handling
- **Repository Pattern**: Spring Data JPA repositories for data access
- **Service Layer**: Business logic encapsulation
- **Exception Handling**: Controller-level exception handlers

### Testing Strategy

- **Integration Tests**: Using `@SpringBootTest` and `MockMvc`
- **Unit Tests**: For individual components
- **Test Coverage**: Controllers, services, repositories

## Building and Running

### Build the Project

```bash
./mvnw clean package
```

### Run the Application

```bash
./mvnw spring-boot:run
```

### Run Tests

```bash
# Run all tests
./mvnw test

# Run specific test class
./mvnw test -Dtest=HealthCheckControllerTest
```

### Build with Tests

```bash
./mvnw clean verify
```

## Configuration

### Application Properties

Create `src/main/resources/application.properties` or `application.yml`:

```properties
# Server configuration
server.port=8080
server.servlet.context-path=/

# JPA/Database configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect

# H2 Database
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# H2 Console (optional)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# Swagger/OpenAPI
springdoc.swagger-ui.path=/swagger-ui.html
springdoc.api-docs.path=/v3/api-docs
```

## Development Workflow

### Adding New Endpoints

1. Create a new controller in `controller/` package
2. Annotate with `@RestController` and `@RequestMapping`
3. Add OpenAPI `@Operation` annotations for documentation
4. Create integration tests in `test/java/` mirror directory

### Adding New Services

1. Create service class in `service/` package
2. Annotate with `@Service`
3. Inject repositories and dependencies
4. Write unit tests

### Adding New Entities

1. Create entity class in `model/` package
2. Annotate with `@Entity` and `@Table`
3. Use Lombok `@Data` for boilerplate
4. Create corresponding repository interface

## Testing Guidelines

### Integration Tests

- Use `@SpringBootTest` for full Spring context
- Use `@AutoConfigureMockMvc` for MockMvc
- Test complete request/response flow

### Example Test Structure

```java
@SpringBootTest
@AutoConfigureMockMvc
class MyControllerTest {
    @Autowired
    private MockMvc mockMvc;

    @Test
    void testEndpoint() throws Exception {
        mockMvc.perform(get("/api/endpoint"))
                .andExpect(status().isOk());
    }
}
```

## API Documentation

API documentation is automatically generated by SpringDoc OpenAPI and available at:
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **OpenAPI JSON**: http://localhost:8080/v3/api-docs
- **OpenAPI YAML**: http://localhost:8080/v3/api-docs.yaml

## Common Commands

```bash
# Clean build
./mvnw clean

# Compile
./mvnw compile

# Run tests with coverage
./mvnw clean test

# Build for production
./mvnw clean package -DskipTests

# Check dependency tree
./mvnw dependency:tree

# Find security vulnerabilities in dependencies
./mvnw dependency-check:check
```

## Dependencies Management

### Current Dependencies

| Dependency | Purpose |
|-----------|---------|
| spring-boot-starter-data-jpa | JPA/Hibernate ORM |
| spring-boot-starter-web | REST API support |
| spring-boot-starter-test | Testing framework |
| h2 | Embedded database |
| lombok | Reduce boilerplate |
| springdoc-openapi-starter-webmvc-ui | Swagger/OpenAPI UI |
| jackson-databind | JSON serialization |

### Adding Dependencies

```bash
./mvnw dependency:tree
./mvnw help:describe -Dplugin=org.springframework.boot:spring-boot-maven-plugin
```

## Troubleshooting

### Common Issues

**Issue**: Tests fail with "No qualifying bean of type"
- **Solution**: Ensure `@SpringBootTest` loads full context, or use `@MockBean` for specific beans

**Issue**: Port already in use
- **Solution**: Change `server.port` in properties or kill the existing process

**Issue**: H2 console not accessible
- **Solution**: Enable it in `application.properties`: `spring.h2.console.enabled=true`

## Development Tools

- **IDE**: IntelliJ IDEA, VS Code, Eclipse
- **JDK**: Java 21
- **Maven**: 3.6+
- **Git**: Version control

## Best Practices

1. **Use Spring Annotations**: Prefer Spring annotations over manual bean creation
2. **Write Tests First**: Practice TDD for new features
3. **Follow REST Conventions**: Use proper HTTP methods and status codes
4. **Document APIs**: Use OpenAPI annotations for endpoints
5. **Handle Exceptions**: Use `@ExceptionHandler` for consistent error responses
6. **Use DTOs**: Never expose entities directly in API responses
7. **Validate Input**: Use Bean Validation (`@Valid`, `@NotNull`, etc.)
8. **Log Appropriately**: Use SLF4J with Logback

## Additional Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data JPA Guide](https://spring.io/projects/spring-data-jpa)
- [SpringDoc OpenAPI](https://springdoc.org/)
- [Lombok Documentation](https://projectlombok.org/)

## Project Maintenance

- Keep Spring Boot version up to date
- Monitor for security vulnerabilities in dependencies
- Maintain test coverage above 80%
- Review and refactor code regularly
- Keep documentation in sync with code changes
