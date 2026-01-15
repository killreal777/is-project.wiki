# Refactoring Project: Plan and Results

[RU version](https://github.com/killreal777/is-project/wiki/Refactoring-Project-2025-RU)

> Modernization of a legacy Java monolith into a maintainable Kotlin-based modular system

This project involves a comprehensive refactoring of a **Space station information system** —
a Java/Spring Boot application for managing resource production, storage, and trade operations on a space station.

**Original System:** Monolithic Java application

**Goal System:** Modular Kotlin application

**Links:**
- [Repository](https://github.com/killreal777/is-project)
- [Project](https://github.com/users/killreal777/projects/3)

---

## Table of Contents

### Refactoring Plan

**Phase 1: Infrastructure Preparation**
- [1.1 Extract OpenAPI from code](#11-extract-openapi-from-code)
- [1.2 Extract Database Migrations from Application](#12-extract-database-migrations-from-application)
- [1.3 Migrate Build System to Gradle](#13-migrate-build-system-to-gradle)

**Phase 2: Codebase Modernization**
- [2.1 Rewrite Code from Java to Kotlin](#21-rewrite-code-from-java-to-kotlin)
- [2.2 Implement Type-Safe Configuration](#22-implement-type-safe-configuration)
- [2.3 Implement Structured Logging](#23-implement-structured-logging)
- [2.4 Update Dependencies](#24-update-dependencies)

**Phase 3: Modular Architecture**
- [3.1 Implement Modular Architecture with Spring Modulith](#31-implement-modular-architecture-with-spring-modulith)
- [3.2 Optimize Docker Configuration](#32-optimize-docker-configuration)
- [3.3 Update Documentation after Refactoring](#33-update-documentation-after-refactoring)

### Refactoring Results

**Phase 1: Infrastructure Preparation**
- [1.1 Extract OpenAPI from code](#11-extract-openapi-from-code)
- [1.2 Extract Database Migrations from Application](#12-extract-database-migrations-from-application)
- [1.3 Migrate Build System to Gradle](#13-migrate-build-system-to-gradle)

**Phase 2: Codebase Modernization**
- [2.1 Rewrite Code from Java to Kotlin](#21-rewrite-code-from-java-to-kotlin)
- [2.2 Implement Type-Safe Configuration](#22-implement-type-safe-configuration)
- [2.3 Implement Structured Logging](#23-implement-structured-logging)
- [2.4 Update Dependencies](#24-update-dependencies)

**Phase 3: Modular Architecture**
- [3.1 Implement Modular Architecture with Spring Modulith](#31-implement-modular-architecture-with-spring-modulith)
- [3.2 Optimize Docker Configuration](#32-optimize-docker-configuration)
- [3.3 Update Documentation after Refactoring](#33-update-documentation-after-refactoring)

---

# Refactoring Plan

## Phase 1: Infrastructure Preparation

### 1.1 Extract OpenAPI from code

**Problem:**
API documentation is only generated when the application is running, which makes it difficult for external developers and API clients to access the specification.

**Goal:**
- Make API documentation available 24/7 without running the application
- Provide public access to the API specification
- Separate documentation from the runtime environment

**Implementation:**
Export OpenAPI specification to static files (YAML and HTML) and publish on GitHub Pages.

### 1.2 Extract Database Migrations from Application

**Problem:**
Flyway migrations are executed during application startup, which creates a dependency between application deployment and database migrations.

**Goal:**
- Separate responsibilities: application and database migrations should run independently
- Ensure explicit control over the migration process
- Avoid issues when scaling (multiple application instances)

**Implementation:**
Add a separate Flyway service to `docker-compose.yml` to run migrations before the application starts.

### 1.3 Migrate Build System to Gradle

**Problem:**
Using Maven with XML configuration, which won't harmoniously combine with the subsequent transition to Kotlin.

**Goal:**
- Speed up build process (incremental compilation, build cache)
- Get type-safe build configuration through Kotlin DSL
- Simplify dependency management through version catalogs
- Prepare for transition to Kotlin (unified tooling ecosystem)

**Implementation:**
Replace Maven with Gradle, using Kotlin DSL for build configuration and version catalogs for dependency management.

## Phase 2: Codebase Modernization

### 2.1 Rewrite Code from Java to Kotlin

**Problem:**
Java code with excessive boilerplate, lack of null-safety, and less expressive syntax.

**Goal:**
- Get more concise and expressive code
- Use null-safety to eliminate NullPointerException at compile time
- Apply data classes for automatic generation of equals, hashCode, toString, copy
- Reduce boilerplate code
- Use modern language features

**Implementation:**
Completely rewrite all code from Java to Kotlin, applying idiomatic style (data classes, properties, extension functions, scope functions).

### 2.2 Implement Type-Safe Configuration

**Problem:**
Using `@Value` annotations is a bad practice: lack of type-safety, centralization, and configuration validation.

**Goal:**
- Ensure type-safety of configuration parameters
- Create centralized configuration
- Improve configuration validation at application startup
- Get IDE autocomplete support

**Implementation:**
Replace `@Value` annotations with type-safe `@ConfigurationProperties` classes with validation through Bean Validation.

### 2.3 Implement Structured Logging

**Problem:**
Lack of logging makes it difficult to diagnose problems and monitor the system.

**Goal:**
- Ensure system observability
- Create machine-readable logs for monitoring systems
- Simplify problem diagnosis and debugging
- Log important business events with context

**Implementation:**
Implement structured logging with KotlinLogging and Logstash Logback Encoder, configuring JSON output for machine processing.

### 2.4 Update Dependencies

**Problem:**
Outdated versions of Spring Boot and other libraries contain known vulnerabilities and don't support new features.

**Goal:**
- Get security patches
- Use new library and framework features
- Improve performance
- Ensure compatibility with modern tools

**Implementation:**
Update all project dependencies to current versions (Spring Boot, Kotlin, Spring Doc OpenAPI, JJWT, MapStruct, PostgreSQL driver).

## Phase 3: Modular Architecture

### 3.1 Implement Modular Architecture with Spring Modulith

**Problem:**
Monolithic application structure with no explicit boundaries between components makes architecture difficult to understand, increases coupling, and complicates maintenance.

**Goal:**
- Create clear separation of responsibilities between modules
- Ensure compile-time checking of architectural boundaries
- Improve maintainability through logical code grouping
- Prepare foundation for possible module extraction into microservices

**Implementation:**
Restructure the application into a modular monolith with Spring Modulith, dividing code into modules with explicit boundaries and public APIs.

### 3.2 Optimize Docker Configuration

**Problem:**
Complex local build and run process requiring installation of additional tools (Java, Gradle), which slows down onboarding and complicates project demonstration.

**Goal:**
- Enable running the entire stack with a single `docker-compose up` command
- Eliminate the need for local Java/Kotlin/Gradle installation
- Simplify onboarding for new developers
- Ensure environment uniformity

**Implementation:**
Create optimized Docker configuration with multi-stage Dockerfile and docker-compose for running the full stack (database, migrations, application).

### 3.3 Update Documentation after Refactoring

**Problem:**
After refactoring, documentation becomes outdated and doesn't reflect the current project state.

**Goal:**
- Ensure documentation matches the actual code state
- Document new modular architecture
- Update development and deployment instructions
- Describe changes in configuration and dependencies

**Implementation:**
Update all project documentation (README, instructions, API documentation) in accordance with changes made during refactoring.

---

# Refactoring Results

## 1.1 Extract OpenAPI from code

[Issue](https://github.com/killreal777/is-project/issues/2) | [Pull request](https://github.com/killreal777/is-project/pull/15)

### Overview

API documentation has been extracted from the application code and published as static files on GitHub Pages. This provides permanent access to the specification without the need to run the application.

### What Was Done

- Exported OpenAPI specification to `docs/api/api-docs.yaml`
- Created HTML version of Swagger UI in `docs/api/api-docs.html`
- Published documentation on GitHub Pages:
  - [HTML (Swagger UI)](https://killreal777.github.io/is-project/api/api-docs.html)
  - [YAML (specification)](https://killreal777.github.io/is-project/api/api-docs.yaml)

### Value Delivered

- **24/7 Availability**: API documentation is accessible without running the application
- **Public Access**: External developers and clients can explore the API via web link
- **Faster Development**: Frontend developers can study the API without backend access
- **Versioning**: API documentation changes are visible in Git history
- **Professional Image**: Public documentation enhances project quality presentation

---

## 1.2 Extract Database Migrations from Application

[Issue](https://github.com/killreal777/is-project/issues/3) | [Pull request](https://github.com/killreal777/is-project/pull/15)

### Overview

Database migrations have been separated from the application startup process and moved to a dedicated Flyway service in Docker Compose. This ensures independent database schema management and prevents issues when scaling.

### What Was Done

- Created a separate Flyway service in `docker-compose.yml`
- Flyway runs migrations before application starts via `depends_on`
- Removed Flyway dependencies from the application
- Application now only connects to an already-migrated database

### Value Delivered

- **Separation of Concerns**: Database schema management is separated from application logic
- **Independent Management**: Migrations can be run separately from application deployment
- **Safe Scaling**: Eliminates conflicts when running multiple application instances simultaneously
- **Faster Startup**: Application starts faster without checking and applying migrations
- **Explicit Control**: Clear visibility that migrations are completed before application starts

---

## 1.3 Migrate Build System to Gradle

[Issue](https://github.com/killreal777/is-project/issues/4) | [Pull request](https://github.com/killreal777/is-project/pull/16)

### Overview

The build system has been migrated from Maven to Gradle with Kotlin DSL. This provides type-safe build configuration, accelerated incremental builds, and better integration with the subsequent transition to Kotlin.

### What Was Done

- Created `build.gradle.kts` with Kotlin DSL instead of `pom.xml`
- Created `settings.gradle.kts` for project configuration
- Implemented `gradle/libs.versions.toml` for centralized dependency version management
- Configured plugins: Spring Boot, Kotlin (JVM, Spring, JPA), Kapt (for MapStruct)
- Added Gradle wrapper (`gradlew`, `gradlew.bat`) for reproducible builds
- Removed Maven files: `pom.xml`, `mvnw`, `mvnw.cmd`, `.mvn/`

### Value Delivered

- **Performance**: Incremental compilation and build cache significantly speed up repeated builds
- **Type Safety**: Kotlin DSL provides type-safe build configuration with IDE support
- **Version Catalogs**: Centralized version management simplifies dependency updates
- **Flexibility**: Rich Gradle API allows creating complex build logic when needed
- **Kotlin Preparation**: Unified tooling ecosystem (Kotlin DSL + Kotlin code)
- **Reproducibility**: Gradle wrapper ensures identical builds across all machines

---

## 2.1 Rewrite Code from Java to Kotlin

[Issue](https://github.com/killreal777/is-project/issues/6) | [Pull request](https://github.com/killreal777/is-project/pull/17)

### Overview

Successfully migrated the entire codebase from Java to Kotlin. This significant transformation included converting all source files while preserving application functionality and business logic. The migration utilized modern Kotlin features to improve readability, maintainability, and code safety.

### Detailed Description

**Build System Configuration:**
The migration began with updating build system configuration - updated `build.gradle.kts` to support Kotlin compilation and configured Kotlin plugins in `gradle/libs.versions.toml`.

**Class Migration:**
All Java classes were systematically converted to Kotlin using Kotlin language features: null safety, data classes, primary constructors, extension functions, and lambda expressions.

**Special Attention:**
Special attention was paid to refactoring entities and the repository layer. Entities inherited from base classes `AbstractEntity`, `IntIdEntity`, `EmbeddedIdEntity`. Fields were moved to primary constructors with default values. JPA annotation compatibility was preserved. `Optional` usage was replaced with nullable types.

### Value Delivered

- **Null safety**: Elimination of NullPointerException at compile time through Kotlin's type system
- **Conciseness**: Reduction of boilerplate code using data classes, properties, and type inference
- **Compatibility**: Seamless integration with existing Java libraries and frameworks preserved
- **Maintainability**: More readable and expressive code with less formality
- **Optimized Development**: Modern language features accelerated development workflows

---

## 2.2 Implement Type-Safe Configuration

[Issue](https://github.com/killreal777/is-project/issues/7) | [Pull request](https://github.com/killreal777/is-project/pull/18)

### Overview

Migrated from `@Value` annotations to type-safe configuration for JWT security settings. This improves code safety, enhances validation, and provides centralized configuration management.

### What Was Done

- Created `SecurityConfigProperties` class with `@ConfigurationProperties` and `@Validated` annotations
- Added validation annotations (`@NotBlank`, `@Positive`) for configuration values
- Updated `JwtService` to use constructor injection instead of `@Value` annotations
- Enabled configuration properties processing via `@EnableConfigurationProperties`

### Value Delivered

- **Type Safety**: Configuration values are strongly typed with compile-time checking
- **Startup Validation**: Jakarta Validation catches configuration errors at application startup
- **Centralization**: All security settings are collected in one place with clear separation from business logic
- **IDE Autocomplete**: IntelliJ IDEA provides autocompletion for configuration properties
- **Extensibility**: Easy to add new properties as the application grows
- **Refactoring-friendly**: IDE can automatically rename properties

---

## 2.3 Implement Structured Logging

[Issue](https://github.com/killreal777/is-project/issues/8) | [Pull request](https://github.com/killreal777/is-project/pull/19)

### Overview

Implemented structured logging using KotlinLogging and Logstash Logback Encoder to provide machine-readable logs. This ensures system observability and simplifies integration with monitoring systems.

### What Was Done

- Configured Logback in `logback-spring.xml`:
  - Console Appender for development
  - File Appender for human-readable logs (`logs/is-project.log`)
  - JSON File Appender for machine-readable logs (`logs/is-project.json`)
- Added logging to all service classes (12 files) using `withLoggingContext` pattern
- Variables are output as separate JSON fields for convenient filtering
- Configured camelCase field names and log rotation

### Value Delivered

- **Observability**: Complete business logic coverage with logging for debugging and monitoring
- **Machine Processing**: JSON logs are easily parsed by monitoring systems (ELK Stack, Splunk, Datadog, CloudWatch)
- **Filtering and Search**: Ability to search and filter by individual fields (`userId:123`, `level:ERROR`)
- **Dual Format**: Human-readable logs for development and machine-readable for production
- **Contextual Information**: All related data is logged together as structured fields
- **Scalability Ready**: As the system grows, structured logs become critical for analysis

---

## 2.4 Update Dependencies

[Issue](https://github.com/killreal777/is-project/issues/9) | [Pull request](https://github.com/killreal777/is-project/pull/20)

### Overview

Updated all project dependencies to current versions to get security fixes, new features, and performance improvements.

### What Was Done

- Updated Spring Boot to version 3.3.12
- Updated Kotlin to version 2.2.21
- Updated libraries:
  - Spring Doc OpenAPI
  - JJWT (JWT library)
  - MapStruct
  - PostgreSQL driver
  - KotlinLogging and Logback encoder
- Checked compatibility of all updated dependencies
- Verified that the application works correctly after the update

### Value Delivered

- **Security**: Eliminated known vulnerabilities in old library versions
- **New Features**: Access to new features in Spring Boot 3.3.12 and Kotlin 2.2.21
- **Performance Optimization**: New versions contain optimizations and improvements
- **Long-term Support**: Current versions receive updates longer
- **Compatibility**: Project is compatible with modern tools and libraries
- **Reduced Technical Debt**: No accumulation of lag from current versions

---

## 3.1 Implement Modular Architecture with Spring Modulith

[Issue](https://github.com/killreal777/is-project/issues/11) | [Pull request](https://github.com/killreal777/is-project/pull/21)

### Overview

Completed full restructuring of the monolithic application into a modular monolith using Spring Modulith 2.0.1. The application has been divided into modules with explicit boundaries and dependencies, providing better maintainability, testability, and understanding of the system architecture.

### Module Structure

- **shared** — common components available to all modules
  - **common** — base entities, mappers, utilities
  - **module** — station module abstractions
  - **resource** — resource management
  - **user** — users and roles

- **security** — authentication and authorization

- **trade** — trading system

- **dock** — docking module

- **storage** — warehouse management

- **production** — production facilities

### Value Delivered

- **Clear Module Boundaries**: Impossible to accidentally violate architecture, explicit contracts between modules

- **Improved Maintainability**: Logical grouping of related code, easier to find needed code, isolated module testing

- **Scalability**: Ability to extract modules into microservices, independent team development on modules

- **Documented Architecture**: Spring Modulith generates module diagrams, automatic verification of architectural rules

---

## 3.2 Optimize Docker Configuration

[Issue](https://github.com/killreal777/is-project/issues/12) | [Pull request](https://github.com/killreal777/is-project/pull/22)

### Overview

Created optimized Docker configuration with multi-stage build and full application stack. This eliminates the need for local development tools installation and allows running the entire application with a single command.

### What Was Done

- Created multi-stage Dockerfile:
  - **Build stage**: Uses `gradle:9.2.1-jdk21` to build the application with dependency caching
  - **Runtime stage**: Uses `eclipse-temurin:21-jre-alpine` for minimal production image
  - Optimized Docker layers for maximum cache utilization
  - Created logs directory with proper permissions
  - Application runs as non-root user for security
- Created `docker-compose-app.yml` for running the full stack:
  - PostgreSQL with health check
  - Flyway for migrations with database readiness dependency
  - Application with migration completion dependency
  - Volume mapping for logs (`./logs:/app/logs`) — logs accessible in project directory
  - Configuration via environment variables
  - Isolated Docker network for all services
- Created `.dockerignore` to speed up builds and reduce context size

### Value Delivered

- **Simple onboarding**: New developer can run the entire application with `docker-compose -f docker-compose-app.yml up`
- **No local installation required**: No need to install Java, Kotlin, Gradle on local machine
- **Incremental builds**: Gradle caches dependencies, Docker caches layers — rebuild only changed code
- **Environment uniformity**: Identical environment for development, testing, and demonstration
- **Log accessibility**: Application logs are written to `./logs/` project directory and available for analysis
- **Isolation**: Each service runs in its own network with explicit dependencies
- **Security**: Application runs as non-root user, minimal runtime image
- **Production-ready**: Multi-stage build creates optimized image without build tools

---

## 3.3 Update Documentation after Refactoring

[Issue](https://github.com/killreal777/is-project/issues/13) | [Pull request](https://github.com/killreal777/is-project/pull/23)

### Overview

Completed comprehensive documentation overhaul with separation into concise README and detailed Wiki documentation on GitHub Wiki. Documentation updated to match current project state after all refactoring stages.

### What Was Done

#### README

- Created concise **README.md** in Russian:
  - Wiki link at the beginning of document
  - Simplified technologies section (list instead of categories)
  - New **Scale** section with system metrics (19 database tables, 62 endpoints, 9 modules)
  - Brief domain description
  - **Architecture** section with module descriptions (station component modules, other modules, shared modules)
  - Link to module documentation on GitHub Pages
  - Two local run options (infrastructure in Docker + application locally; everything in Docker)
- Created **README_EN.md** (English version) with identical structure

#### GitHub Wiki

Created complete documentation structure on [GitHub Wiki](https://github.com/killreal777/is-project/wiki):

- **[Wiki Home](https://github.com/killreal777/is-project/wiki/Home-EN)** / **[Главная страница Wiki](https://github.com/killreal777/is-project/wiki/Home)** — documentation navigation
- **[Domain](https://github.com/killreal777/is-project/wiki/Domain-EN)** / **[Предметная область](https://github.com/killreal777/is-project/wiki/Domain-RU)** — detailed domain description with table of contents
- **[Database Schema](https://github.com/killreal777/is-project/wiki/Database-Schema-EN)** / **[Схема базы данных](https://github.com/killreal777/is-project/wiki/Database-Schema-RU)** — database schema with tables grouped by modules
- **[Refactoring Project 2025](https://github.com/killreal777/is-project/wiki/Refactoring-Project-2025-EN)** / **[Проект рефакторинга 2025](https://github.com/killreal777/is-project/wiki/Refactoring-Project-2025-RU)** — refactoring project with plan and results

#### Wiki Pages Structure

- **Bilingual:** All pages available in Russian and English with cross-references
- **Navigation:** Links to alternative language version in format `[EN version](page)` / `[RU version](page)`
- **Table of contents:** Domain pages contain detailed table of contents for section navigation
- **GitHub Pages:** All diagrams link to `https://killreal777.github.io/is-project/`

### Value Delivered

- **Clear separation:** Brief information in README, detailed documentation on GitHub Wiki
- **Accessibility:** Wiki available to all GitHub users without repository cloning
- **System metrics:** Explicit indication of project scale (19 tables, 62 endpoints, 9 modules)
- **Bilingual:** All documentation available in Russian and English
- **Centralized navigation:** Wiki home page with table of contents provides convenient access
- **Up-to-date:** Documentation precisely matches current code and database state
- **Architecture consistency:** Database tables grouped by Modulith modules
- **Material accessibility:** Diagrams and API documentation hosted on GitHub Pages
- **Professional appearance:** Structured documentation enhances project presentation quality

