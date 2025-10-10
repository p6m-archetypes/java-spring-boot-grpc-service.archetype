# Java Spring Boot gRPC Service Archetype

![Latest Release](https://img.shields.io/github/v/release/p6m-archetypes/java-spring-boot-grpc-service.archetype?style=flat-square&label=Latest%20Release&color=blue)

Production-ready archetype for generating modular Spring Boot gRPC microservices with JPA, Liquibase, and comprehensive observability built on enterprise-grade Java patterns.

## 🎯 What This Generates

This archetype creates a complete, production-ready gRPC service with:

- **🏗️ Modular Architecture**: Clean separation of API, domain, and infrastructure layers
- **⚡ Spring Boot Stack**: Spring Boot 3+ with Spring Data JPA and Hibernate
- **🔌 gRPC Communication**: High-performance gRPC APIs with automatic client stub generation and publication
- **💾 Flexible Persistence**: CockroachDB with JPA/Hibernate or no database option
- **🔄 Database Migrations**: Liquibase for versioned database schema management
- **📊 Built-in Monitoring**: Spring Boot Actuator with health checks, metrics, and diagnostics
- **🐳 Container-Ready**: Docker and Kubernetes deployment manifests
- **🧪 Comprehensive Testing**: Unit and integration tests with Testcontainers (Postgres and LocalStack)
- **⚡ Load Testing**: k6 performance tests for both HTTP and gRPC endpoints
- **🔧 Local Development**: Tilt integration for Kubernetes development

## 📦 Generated Project Structure

```
my-shopping-cart-service/
├── src/
│   ├── main/
│   │   ├── java/com/example/shoppingcart/
│   │   │   ├── api/           # gRPC service implementations
│   │   │   ├── domain/        # Domain models and business logic
│   │   │   ├── repository/    # JPA repositories
│   │   │   └── config/        # Spring configuration
│   │   ├── proto/             # Protocol Buffer definitions
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/changelog/  # Liquibase changesets
│   └── test/
│       ├── java/              # Unit and integration tests
│       └── resources/
├── k6/                        # Load testing scripts
├── k8s/                        # Kubernetes manifests
├── .gitlab-ci.yml             # GitLab CI/CD pipeline
├── Dockerfile
├── Tiltfile
└── pom.xml                    # Maven build configuration
```

## 🚀 Quick Start

### Prerequisites

- [Archetect](https://archetect.github.io/) CLI tool
- Java 17+ (Java 21 recommended)
- Maven 3.8+
- Docker Desktop (for containerized development and testing)

### Generate a New Service

```bash
# Using SSH
archetect render git@github.com:p6m-archetypes/java-spring-boot-grpc-service.archetype.git

# Using HTTPS
archetect render https://github.com/p6m-archetypes/java-spring-boot-grpc-service.archetype.git

# Example prompt answers:
# project: Shopping Cart
# suffix: Service
# group-prefix: com.example
# team-name: Platform
# persistence: CockroachDB
```

### Development Workflow

```bash
cd shopping-cart-service

# 1. Build the project
mvn clean install

# 2. Run tests
mvn test

# 3. Start the service
mvn spring-boot:run

# 4. Access endpoints
# - gRPC Service: localhost:9010
# - Health Check: http://localhost:9011/actuator/health
# - Health Liveness: http://localhost:9011/actuator/health/liveness
# - Health Readiness: http://localhost:9011/actuator/health/readiness
# - Metrics: http://localhost:9011/actuator/metrics
# - Info: http://localhost:9011/actuator/info
# - All Actuator Endpoints: http://localhost:9011/actuator
```

## 📋 Configuration Prompts

When rendering the archetype, you'll be prompted for the following values:

| Property | Description | Example | Required |
|----------|-------------|---------|----------|
| `project` | Service domain name used for package names, entities, and RPC stub names | Shopping Cart | Yes |
| `suffix` | Appended to project name for artifact naming | Service | Yes |
| `group-prefix` | Maven group ID prefix (reverse domain notation) | com.example | Yes |
| `team-name` | Owning team identifier for artifacts and documentation | Platform | Yes |
| `persistence` | Database persistence option | CockroachDB | Yes |

**Derived Properties:**
- `service-port`: Set to 9010 for gRPC traffic
- `management-port`: Set to 9011 for Spring Boot Actuator HTTP endpoints
- `database-port`: Set to 9012 for database connections
- `debug-port`: Set to 9019 for remote debugging

For complete property relationships, see [archetype.yaml](./archetype.yaml).

## ✨ Key Features

### 🏛️ Architecture & Design

- **Layered Architecture**: Clear separation of API, domain, repository, and configuration layers
- **Domain-Driven Design**: Entity-centric business logic organization
- **Dependency Injection**: Spring Framework IoC container for loose coupling
- **Repository Pattern**: Spring Data JPA repositories for data access abstraction
- **Contract-First Design**: Protocol Buffer definitions drive API implementation

### 🔧 Technology Stack

- **Spring Boot 3+**: Enterprise-grade framework with auto-configuration
- **gRPC & Protobuf**: High-performance RPC with Protocol Buffers
- **Spring Data JPA**: Data access abstraction with Hibernate ORM
- **Liquibase**: Database migration and versioning tool
- **Maven**: Dependency management and build automation
- **Testcontainers**: Integration testing with containerized Postgres and LocalStack
- **k6**: High-performance load testing for HTTP and gRPC
- **Tilt**: Local Kubernetes development with hot reload

### 📊 Observability & Monitoring

- **Spring Boot Actuator**: Production-ready monitoring endpoints
- **Health Checks**: Liveness and readiness endpoints for Kubernetes probes
- **Metrics**: Micrometer metrics with Prometheus format support
- **Environment Info**: Runtime environment and configuration inspection
- **Database Metrics**: Liquibase migration status and connection pool stats
- **Thread Dumps**: JVM thread diagnostics endpoint

### 🧪 Testing & Quality

- **Unit Tests**: JUnit 5 for business logic validation
- **Integration Tests**: Full service testing with Testcontainers
- **Testcontainers Support**: Postgres and LocalStack for realistic testing
- **gRPC Testing**: Service method testing with test client
- **Load Tests**: k6 scripts for gRPC and HTTP performance testing
- **Test Coverage**: Maven plugin integration for coverage reporting

### 🚢 DevOps & Deployment

- **Docker**: Multi-stage Dockerfile for optimized production images
- **Kubernetes**: Complete deployment manifests with ConfigMaps and Secrets
- **GitLab CI**: Pre-configured CI/CD pipeline for build, test, and deploy
- **Tilt**: Hot-reload development in local Kubernetes clusters
- **Artifactory**: Maven artifact and Docker image publication configuration
- **Health Probes**: Kubernetes liveness and readiness probe configuration

## 🎯 Use Cases

This archetype is ideal for:

1. **Internal Microservices**: High-performance service-to-service communication within a service mesh
   - Federated by GraphQL or REST gateways for frontend consumption
   - Direct gRPC client communication from other backend services
   - Not typically exposed directly to frontend applications

2. **Platform Services**: Core domain services (products, users, orders, inventory)
   - Strong typing with Protocol Buffers ensures API contracts
   - Client stubs published as Maven artifacts for consumption by other services
   - Often aggregated by GraphQL domain gateways for unified APIs

3. **Enterprise Applications**: Services with complex relational data models and Spring patterns
   - Spring Data JPA with Hibernate for ORM
   - Liquibase for versioned database migrations
   - Spring Boot Actuator for comprehensive monitoring

4. **Financial & Data-Intensive Services**: Applications requiring ACID transactions and high throughput
   - CockroachDB support for distributed SQL with strong consistency
   - Efficient binary serialization with Protocol Buffers
   - Streaming support for real-time data pipelines

**Architectural Note**: gRPC services are typically internal and consumed by:
- GraphQL gateways (federation/BFF pattern)
- REST gateways (HTTP-to-gRPC proxy)
- Other gRPC services (direct service-to-service)
- Backend applications requiring high performance

## 📚 What's Inside

### Core Components

#### gRPC Service Definition
Protocol Buffer definitions with CRUD operations. Maven plugin generates Java classes for both server implementation and client consumption.

#### Client Stub Package
Pre-built client library (proto-generated classes) ready for publication to Artifactory as a Maven artifact. Other teams can include this dependency for type-safe gRPC communication.

#### Spring Data JPA Repositories
Data access layer with Spring Data JPA repositories providing CRUD operations, custom queries, and transaction management. Hibernate handles ORM and connection pooling.

#### Liquibase Migrations
Database changelog files in `src/main/resources/db/changelog/` for versioned schema management. Tracks applied migrations and handles rollback scenarios.

#### Spring Boot Actuator
Comprehensive monitoring and management endpoints including health checks, metrics, environment info, Liquibase status, and thread dumps.

### Development Tools

- **Tilt Configuration**: Auto-reload development in Kubernetes with live code updates
- **Docker Compose**: Local development stack with database services
- **k6 Load Tests**: Performance testing scripts for both HTTP and gRPC endpoints
- **grpcurl Support**: Command-line tool compatibility for gRPC service testing
- **Maven Wrapper**: Included `mvnw` for consistent Maven version across environments

### Configuration Management

- **application.yml**: Spring Boot configuration with profiles for dev, test, and prod
- **Environment Variables**: 12-factor app configuration support
- **Spring Profiles**: Environment-specific configuration activation
- **External Configuration**: Property file override support for deployment flexibility

## 🔧 gRPC-Specific Features

### Service Definition

- **Protocol Buffers**: Type-safe service contracts with strong typing
- **Code Generation**: Maven plugin generates Java server and client stubs
- **Multi-Language Support**: Proto files can generate clients for .NET, Python, Go, Node.js
- **Versioning**: Proto package versioning with backward compatibility
- **Documentation**: JavaDoc generation from proto comments

### Client Stub Publication

- **Maven Artifact**: Client stubs packaged as Maven dependency
- **Type Safety**: Strongly-typed request/response objects
- **Async Support**: CompletableFuture-based asynchronous client API
- **Connection Management**: gRPC channel pooling and configuration
- **Easy Integration**: Simple Maven dependency for consuming services

### Advanced Features

- **Streaming**: Support for server streaming, client streaming, and bidirectional streaming
- **Interceptors**: Spring-managed interceptors for authentication, logging, and metrics
- **Error Handling**: gRPC status codes with detailed error messages
- **Deadline Propagation**: Request timeout and cancellation support
- **Service Discovery**: Integration with Spring Cloud for service registration

### Performance

- **HTTP/2**: Multiplexing requests over single TCP connection
- **Binary Protocol**: Efficient Protocol Buffer serialization
- **Connection Pooling**: Database connection pooling with HikariCP
- **JVM Optimization**: Tuned for Spring Boot and gRPC performance
- **Compression**: Optional gzip compression for reduced bandwidth

## 📋 Validation & Quality Assurance

Generated services are production-ready and include:

- ✅ Successful Maven build with all dependencies resolved
- ✅ All unit and integration tests pass
- ✅ Docker image builds successfully
- ✅ Service starts and responds to health checks
- ✅ gRPC service accepts and responds to calls
- ✅ Liquibase migrations execute successfully
- ✅ Client stub package builds and can be published

Validate your generated service:

```bash
mvn clean verify
docker build -t my-service .
```

### Manual Testing with grpcurl

Test gRPC endpoints using grpcurl:

```bash
# List available services
grpcurl -plaintext localhost:9010 list

# Describe a service
grpcurl -plaintext localhost:9010 describe com.example.shoppingcart.v1.ShoppingCartService

# Call a method
grpcurl -plaintext -d '{"id": "123"}' \
  localhost:9010 com.example.shoppingcart.v1.ShoppingCartService/Get
```

### Spring Boot Actuator Endpoints

Explore management endpoints:

```bash
# Health check
curl http://localhost:9011/actuator/health

# Metrics list
curl http://localhost:9011/actuator/metrics

# Liquibase migration status
curl http://localhost:9011/actuator/liquibase

# Application info
curl http://localhost:9011/actuator/info
```

### Load Testing

Run k6 performance tests:

```bash
k6 run k6/grpc-load-test.js
k6 run k6/http-load-test.js
```

## 🛠️ Advanced Features

### Database Migrations

Liquibase changesets are in `src/main/resources/db/changelog/`:

```bash
# View migration status
mvn liquibase:status

# Generate migration SQL
mvn liquibase:updateSQL
```

### Maven Profiles

Switch between environments:

```bash
# Development profile
mvn spring-boot:run -Pdev

# Production profile
mvn spring-boot:run -Pprod
```

### Publishing Artifacts

Publish service stubs to Artifactory:

```bash
# Build and deploy to Artifactory
mvn clean deploy -DaltDeploymentRepository=artifactory::default::https://p6m.jfrog.io/artifactory/maven-local
```

## 🔗 Related Archetypes

- **[.NET gRPC Service](../dotnet-grpc-service-basic.archetype)** - .NET alternative with Entity Framework
- **[Python gRPC Service](../python-grpc-service-uv.archetype)** - Python alternative with modern tooling
- **[Java GraphQL Gateway](../java-spring-boot-graphql-domain-gateway.archetype)** - Spring Boot GraphQL federation gateway
- **[.NET REST Service](../dotnet-rest-service-basic.archetype)** - For REST APIs instead of gRPC

## 🤝 Contributing

This archetype is actively maintained. For issues or enhancements:

1. Check existing issues in the repository
2. Create detailed bug reports or feature requests
3. Follow the contribution guidelines
4. Test changes with Maven verify
5. Validate with different persistence options

## 📄 License

This archetype is released under the MIT License. Generated services inherit this license but can be changed as needed for your organization.

---

**Ready to build production-grade gRPC services with Spring Boot?** Generate your first service and start building in minutes! 🚀
