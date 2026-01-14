# Refactoring project

[RU version](https://github.com/killreal777/is-project/wiki/%D0%9F%D0%BB%D0%B0%D0%BD-%D1%80%D0%B5%D1%84%D0%B0%D0%BA%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3%D0%B0)

> Modernization of a legacy Java monolith into a maintainable Kotlin-based modular system

## Project Overview

This project involves a comprehensive refactoring of a **Space station information system** — 
a Java/Spring Boot application for managing resource production, storage, and trade operations on a space station.

**Original System:** Monolithic Java application

**Goal System:** Modular Kotlin application

**Links:** 

- [Repository](https://github.com/killreal777/is-project)
- [Project](https://github.com/users/killreal777/projects/3)
- [Refactoring results: Phase 1](https://github.com/killreal777/is-project/wiki/Refactoring-results:-Phase-1)

---

# Refactoring Plan

## Phase 1

[**Results**](https://github.com/killreal777/is-project/wiki/Refactoring-results:-Phase-1)

### 1.1 Extract OpenAPI from code

**Problem:** API documentation is only generated when the application is running

**Goal:** Independent, up-to-date API documentation decoupled from code

### 1.2 Extract Database Migrations from Application

**Problem:** Database migrations are executed during application startup

**Goal:** Separation of responsibilities and control over migrations

### 1.3 Migrate Build System to Gradle

**Problem:** Use of an outdated Maven build system

**Goal:** Modern and performant build system

## Phase 2

### 2.1 Rewrite Code from Java to Kotlin

**Problem:** Outdated Java code with boilerplate

**Goal:** Modern, safe, and concise code

### 2.2 Implement Type-Safe Configuration

**Problem:** Scattered `@Value` annotations throughout the code

**Goal:** Centralized and safe configuration

### 2.3 Implement Structured Logging

**Problem:** Unstructured logs with string concatenation

**Goal:** Machine-readable logs for monitoring

### 2.4 Update Dependencies

**Problem:** Outdated versions of Spring Boot and other libraries

**Goal:** Up-to-date and secure dependencies

## Phase 3

### 3.1 Implement Modular Architecture with Spring Modulith

**Problem:** Monolithic application structure

**Goal:** Clear separation of responsibilities

### 3.2 Split Database into Schemas

**Problem:** Single database schema for the entire system

**Goal:** Data isolation and reduced coupling

### 3.3 Optimize Docker Configuration

**Problem:** Complex local build and run process requiring installation of additional tools

**Goal:** Run the entire system with a single `docker-compose up` command without needing Java/Kotlin environment installed locally
