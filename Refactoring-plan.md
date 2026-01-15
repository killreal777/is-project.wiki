# Refactoring project

[RU version](https://github.com/killreal777/is-project/wiki/%D0%9F%D0%BB%D0%B0%D0%BD-%D1%80%D0%B5%D1%84%D0%B0%D0%BA%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3%D0%B0)

> Modernization of a legacy Java monolith into a maintainable Kotlin-based modular system

This project involves a comprehensive refactoring of a **Space station information system** —
a Java/Spring Boot application for managing resource production, storage, and trade operations on a space station.

**Original System:** Monolithic Java application

**Goal System:** Modular Kotlin application

**Links:**

- [Repository](https://github.com/killreal777/is-project)
- [Project](https://github.com/users/killreal777/projects/3)

---

## Table of content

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
