# Spring-debugger

A Spring Boot playground project used to practice and demonstrate debugging techniques in IntelliJ IDEA. It models a simple customer management application whose service layer is intentionally built with multiple layers of indirection (nested transaction levels, a chain of display name resolvers, etc.) so that stepping through the code, inspecting call stacks, and using conditional/evaluate-and-log breakpoints is non-trivial and instructive.

## Features

- **Customer management**: a basic `Customer` entity backed by Spring Data JPA, exposed through a simple web controller (`HomeController`) and Thymeleaf views.
- **Nested transaction services**: `TransactionLevel1Service` through `TransactionLevel7Service` chain calls into one another to showcase deep call stacks and transactional boundaries useful for debugging exercises.
- **Display name resolver chain**: a `CompositeDisplayNameResolver` delegates to multiple `DisplayNameResolver` implementations (database, LDAP, Active Directory, Gravatar, social media, cached, mocked, randomized, internationalized, OID-based, simple, debug, etc.) to simulate a realistic, pluggable resolution pipeline.
- **Dockerized MySQL**: a `compose.yaml` file spins up a MySQL database for local development via Spring Boot's Docker Compose support.
- **Testcontainers-based tests**: integration tests rely on Testcontainers to run against a real MySQL instance.
- **Profile-specific configuration**: an `application-prod.properties` profile is provided alongside the default configuration to demonstrate debugging across different environments.

## Requirements

- Java 21
- Maven (or the bundled `mvnw`/`mvnw.cmd` wrapper)
- Docker (for the MySQL database via `compose.yaml` and for Testcontainers-based tests)

## Getting Started

1. Clone the repository.
2. Start the application with the Maven wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
   Spring Boot's Docker Compose support will automatically start the MySQL container defined in `compose.yaml`.
3. Open the application in your browser (default port `8080`).

## Running Tests

```bash
./mvnw test
```

Tests use Testcontainers, so Docker must be running locally.

## Project Structure

```
src/main/java/org/example/springdebugger/
├── controller/        # Web controllers
├── model/              # JPA entities
├── repository/         # Spring Data repositories
├── service/customer/    # Customer service and nested transaction levels
├── service/displayname/ # Chain of display name resolvers
└── util/                # Miscellaneous utilities
```
 # Content Body

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. 
At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. 
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. 
At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.