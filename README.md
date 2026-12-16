# Student REST API with Validation

Academic lab: student REST API with DTOs, validation, exception handling and OpenAPI documentation.

## What this project demonstrates

StudentRequestDTO and StudentResponseDTO separate transport objects from persistence. StudentMapper converts objects and GlobalExceptionHandler handles errors. CRUD routes are under /api/students/; Swagger UI is at /swagger-ui/index.html. MySQL student_db is configured in application.properties.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-validation`
- `mysql-connector-j`
- `springdoc-openapi-starter-webmvc-ui`
- `spring-boot-starter-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [pom.xml](pom.xml) | Build and dependency definitions |
| [src/main/java/](src/main/java/) | Application source |
| [src/main/resources/application.properties](src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from the repository root. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.
