# Spring Security: Custom Login

Academic lab: custom login pages and role-based dashboards with Spring Security and Thymeleaf.

## What this project demonstrates

AuthController serves the custom login view. SecurityConfig configures /authenticate and separates user and admin dashboards. Demonstration accounts are documented in the module README.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-security`
- `spring-boot-starter-thymeleaf`
- `thymeleaf-extras-springsecurity6`
- `spring-boot-devtools`
- `spring-boot-starter-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [tp10-spring-security-custom-login-main/pom.xml](tp10-spring-security-custom-login-main/pom.xml) | Build and dependency definitions |
| [tp10-spring-security-custom-login-main/src/main/java/](tp10-spring-security-custom-login-main/src/main/java/) | Application source |
| [tp10-spring-security-custom-login-main/src/main/resources/application.properties](tp10-spring-security-custom-login-main/src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd tp10-spring-security-custom-login-main
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from `tp10-spring-security-custom-login-main`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.

## Module documentation

The [original module guide](tp10-spring-security-custom-login-main/README.md) contains additional endpoints and configuration examples. Run its commands from the module directory shown above.
