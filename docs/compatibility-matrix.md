# Java and Spring Boot Compatibility Matrix

## 1. Purpose

This document defines the compatibility requirements for migrating Java applications from:

- Java 8
- Spring Boot 2.3.9.RELEASE

To:

- Java 25
- Spring Boot 4.x

The migration must follow sequential stages.

**Important:** This matrix is a planning reference. The exact versions must be verified against official documentation and dependency-management metadata before every migration.

## 2. Migration Roadmap

| Stage | Java | Spring Boot | Spring Framework generation |
|---|---:|---|---|
| Baseline | 8 | 2.3.9.RELEASE | 5.2.x |
| 1 | 8 | 2.7.18 | 5.3.x |
| 2 | 11 | 2.7.18 | 5.3.x |
| 3 | 17 | 2.7.18 | 5.3.x |
| 4 | 17 | 3.5.x | 6.2.x |
| 5 | 21 | 3.5.x | 6.2.x |
| 6 | 25 | 3.5.x | 6.2.x |
| 7 | 25 | 4.x | 7.x |

The Spring Boot 4.x version must be resolved to an exact stable release before execution.

## 3. Java Compatibility

| Java version | Migration requirement |
|---|---|
| Java 8 | Baseline runtime |
| Java 11 | Verify removed APIs, JVM behavior and dependencies |
| Java 17 | Required minimum for Spring Boot 3.x and 4.x |
| Java 21 | Verify library and framework compatibility |
| Java 25 | Verify runtime, compiler, plugins and dependencies |

Rules:

1. Install the required JDK for every stage.
2. Verify the build-tool runtime JDK.
3. Verify the compiler toolchain.
4. Verify bytecode compatibility.
5. Verify JVM arguments.
6. Verify runtime behavior.

Do not assume the JDK configured in JAVA_HOME is automatically used by every build tool.

## 4. Spring Boot Compatibility

| Spring Boot version | Minimum Java | Spring Framework | Migration considerations |
|---|---:|---|---|
| 2.3.9.RELEASE | 8 | 5.2.x | Existing application baseline |
| 2.7.18 | 8 | 5.3.x | Intermediate upgrade before Boot 3 |
| 3.5.x | 17 | 6.2.x | Jakarta EE migration and Hibernate 6 |
| 4.x | 17 | 7.x | Major framework and dependency migration |

The exact maximum supported Java version and build-tool requirements must be checked for the selected Spring Boot patch release.

## 5. Spring Framework Compatibility

| Spring Boot line | Spring Framework line | Important considerations |
|---|---|---|
| 2.3.x | 5.2.x | Existing application behavior |
| 2.7.x | 5.3.x | Deprecations and framework changes |
| 3.5.x | 6.2.x | Jakarta APIs and Framework 6 changes |
| 4.x | 7.x | Framework 7 APIs and compatibility changes |

Do not independently override Spring Framework dependencies managed by Spring Boot unless there is a documented requirement.

## 6. Hibernate and Persistence Compatibility

| Spring Boot line | Hibernate generation | Migration considerations |
|---|---|---|
| 2.3.x | Hibernate 5.x | Existing JPA mappings |
| 2.7.x | Hibernate 5.x | Review version changes and query behavior |
| 3.5.x | Hibernate 6.x | Major ORM changes |
| 4.x | Hibernate 7.x | New ORM compatibility requirements |

The exact Hibernate version must always be obtained from the selected Spring Boot BOM.

### Hibernate migration checklist

- Entity mappings.
- Identifier generation.
- JPQL queries.
- Native SQL queries.
- Criteria API.
- Custom Hibernate types.
- Attribute converters.
- Hibernate dialects.
- Lazy loading.
- Transaction management.
- Second-level caching.
- Schema generation.
- Hibernate annotation processing.

Check the hibernate-jpamodelgen to hibernate-processor transition where applicable.

Validate database operations against the actual database engine.

## 7. Spring Security Compatibility

| Spring Boot line | Spring Security generation | Migration considerations |
|---|---|---|
| 2.3.x | 5.x | Existing configuration |
| 2.7.x | 5.x | Review deprecated configuration |
| 3.5.x | 6.x | Security configuration migration |
| 4.x | 7.x | Security API and dependency compatibility |

Validate:

- Authentication.
- Authorization.
- SecurityFilterChain.
- JWT.
- OAuth2.
- CORS.
- CSRF.
- Method-level security.
- Custom security filters.
- Password encoding.
- Security test cases.

Security behavior must not be weakened during migration.

## 8. Jakarta EE and Servlet Compatibility

| Spring Boot line | Jakarta / Java EE considerations | Servlet baseline |
|---|---|---|
| 2.3.x | Java EE / javax APIs | Servlet 4.0 |
| 2.7.x | Java EE / javax APIs | Servlet 4.0 |
| 3.5.x | Jakarta EE 10 generation | Servlet 6.0 |
| 4.x | Jakarta EE 11 | Servlet 6.1 |

Important package changes include:

| Old package | New package |
|---|---|
| javax.persistence | jakarta.persistence |
| javax.servlet | jakarta.servlet |
| javax.validation | jakarta.validation |
| javax.transaction | jakarta.transaction |

Do not replace all javax packages.

The following are Java SE packages and must remain unchanged:

- javax.sql
- javax.crypto
- javax.xml
- javax.naming
- javax.management

Verify the compatibility of external servlet containers and embedded servers.

## 9. Jackson Compatibility

| Spring Boot line | JSON library generation | Migration considerations |
|---|---|---|
| 2.3.x | Jackson 2 | Existing implementation |
| 2.7.x | Jackson 2 | Existing implementation |
| 3.5.x | Jackson 2 | Verify managed version |
| 4.x | Jackson 3 preferred | Package and artifact changes |

Boot 4 migration must review:

- ObjectMapper.
- JsonSerializer.
- JsonDeserializer.
- Custom modules.
- Jackson annotations.
- JSON configuration properties.
- HTTP message converters.
- Third-party libraries requiring Jackson 2.

Jackson 3 uses the tools.jackson namespace for most APIs, while jackson-annotations retains its com.fasterxml.jackson.annotation package.

A temporary Jackson 2 compatibility module may be considered where required.

Do not introduce JSON API contract changes without explicit approval.

## 10. Spring Data Compatibility

| Spring Boot line | Spring Data generation | Migration considerations |
|---|---|---|
| 2.3.x | Older Spring Data generation | Existing repositories |
| 2.7.x | Compatible 2021 generation | Repository and driver review |
| 3.5.x | 2025 generation | Framework and Jakarta compatibility |
| 4.x | Compatible 2025/2026 generation | Verify against selected BOM |

Inspect:

- Spring Data JPA.
- Spring Data JDBC.
- Spring Data MongoDB.
- Spring Data Redis.
- Spring Data Elasticsearch.
- Spring Data REST.
- Repository query methods.
- Custom repository implementations.
- Auditing.
- Pagination and sorting.

Do not assume that all Spring Data modules have identical migration requirements.

## 11. Spring Cloud Compatibility

Spring Cloud versions are not automatically managed as part of every Spring Boot dependency upgrade.

The agent must:

1. Identify the current Spring Cloud release train.
2. Identify the selected Spring Boot version.
3. Verify the official compatibility matrix.
4. Select a compatible Spring Cloud release train.
5. Inspect each Spring Cloud component.
6. Validate runtime integrations.

Review:

- Spring Cloud Config.
- Spring Cloud Gateway.
- Eureka.
- OpenFeign.
- Circuit breakers.
- Load balancing.
- Distributed tracing.
- Bootstrap configuration.

Never upgrade Spring Cloud independently without verifying compatibility.

## 12. Servlet Container Compatibility

| Spring Boot line | Servlet baseline | Examples to verify |
|---|---|---|
| 2.3.x | Servlet 4.0 | Tomcat 9 generation |
| 2.7.x | Servlet 4.0 | Tomcat 9 generation |
| 3.5.x | Servlet 6.0 | Tomcat 10.1, Jetty 12.0 |
| 4.x | Servlet 6.1 | Tomcat 11, Jetty 12.1 |

For Boot 4, verify:

- Embedded server compatibility.
- External container compatibility.
- Servlet API compatibility.
- Deployment packaging.
- WAR deployment behavior.
- Server-specific customizations.

Undertow compatibility must be reviewed carefully because Boot 4.0's Servlet 6.1 baseline affects its availability.

## 13. Messaging and Integration Compatibility

Review the following components at every migration stage:

| Technology | Compatibility checks |
|---|---|
| Kafka | Spring Kafka, Kafka client, serializers and consumers |
| RabbitMQ | Spring AMQP and Rabbit client |
| Redis | Spring Data Redis and Lettuce/Jedis |
| PostgreSQL | JDBC driver and Hibernate dialect |
| Oracle | JDBC driver and Hibernate dialect |
| MySQL | JDBC driver and Hibernate dialect |
| MongoDB | Spring Data MongoDB and MongoDB driver |
| Elasticsearch | Client and Spring Data integration |
| Flyway | Database migration compatibility |
| Liquibase | Database migration compatibility |

Validate message serialization, retry behavior, transactions and dead-letter processing.

## 14. Build Tool Compatibility

### Maven

| Component | Requirement |
|---|---|
| Maven | Verify selected Spring Boot release requirements |
| Maven Compiler Plugin | Compatible with target JDK |
| Maven Surefire | Compatible with test framework |
| Maven Failsafe | Compatible with integration tests |
| Spring Boot Maven Plugin | Same compatible Boot release |
| Maven Toolchains | Configure required JDKs |

### Gradle

| Component | Requirement |
|---|---|
| Gradle Wrapper | Verify selected Spring Boot release requirements |
| Java Toolchains | Configure required JDKs |
| Spring Boot Gradle Plugin | Compatible Boot release |
| Test tasks | Compatible test framework |
| Annotation processors | Compatible with target JDK |

Do not use the same plugin version across all stages without compatibility verification.

## 15. Official Compatibility Sources

The migration agent must use official sources as its primary reference.

1. Spring Boot system requirements:
   https://docs.spring.io/spring-boot/system-requirements.html

2. Spring Boot 3.5 system requirements:
   https://docs.spring.io/spring-boot/3.5/system-requirements.html

3. Spring Boot 4.0 system requirements:
   https://docs.spring.io/spring-boot/4.0/system-requirements.html

4. Spring Boot 4.0 migration guide:
   https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide

5. Spring Boot managed dependency versions:
   https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html

6. Spring Framework documentation:
   https://docs.spring.io/spring-framework/reference/

7. Hibernate ORM documentation:
   https://hibernate.org/orm/documentation/

8. Spring Security documentation:
   https://docs.spring.io/spring-security/reference/

9. Spring Cloud documentation:
   https://spring.io/projects/spring-cloud

10. OpenRewrite documentation:
    https://docs.openrewrite.org/

Use version-specific documentation whenever possible. Do not rely on an old migration guide for a newer major or maintenance release.

## 16. Version Resolution Rules

Before each migration stage:

1. Identify the target Spring Boot release line.
2. Retrieve available stable versions.
3. Select the latest compatible stable release according to the migration configuration.
4. Verify Java requirements.
5. Verify Maven or Gradle requirements.
6. Retrieve the official managed dependency versions.
7. Verify third-party dependency compatibility.
8. Record exact resolved versions.
9. Obtain user approval before changing the project.

Never use version placeholders such as 3.5.x or 4.x directly as Maven dependency versions.

## 17. Final Migration Validation

The final application must satisfy:

- Java 25 runtime.
- Spring Boot 4.x stable release.
- Compatible Spring Framework 7.x.
- Compatible Hibernate 7.x where JPA is used.
- Compatible Spring Security 7.x where security is used.
- Compatible Spring Data modules.
- Compatible Jakarta EE and Servlet APIs.
- Compatible Jackson implementation.
- Compatible Spring Cloud release train, if applicable.
- Compatible database drivers.
- Compatible messaging integrations.
- Successful build.
- Successful unit tests.
- Successful integration tests.
- Successful application startup.
- Verified API contracts.
- Verified security behavior.
- No unresolved critical dependency conflicts.

## 18. Important Note

This matrix describes platform generations and migration checkpoints. It is not a guarantee that every library listed is compatible with every patch release.

The exact selected Spring Boot BOM, official system requirements, and individual library compatibility documentation take precedence over this matrix.