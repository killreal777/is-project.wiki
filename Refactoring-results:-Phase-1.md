[RU version](https://github.com/killreal777/is-project/wiki/%D0%A0%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D1%8B-%D1%80%D0%B5%D1%84%D0%B0%D0%BA%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3%D0%B0:-%D1%8D%D1%82%D0%B0%D0%BF-1)

# [1.1 Extract OpenAPI from Code](https://github.com/killreal777/is-project/issues/2)

[Pull request](https://github.com/killreal777/is-project/pull/15)

## Overview

API documentation has been extracted from the application code to provide independent access to API specifications. Previously, API documentation was only available when the application was running, but now it is statically hosted to GitHub Pages and accessible without starting the application.

## Access Points

The API documentation is available in two formats:
- **HTML (Swagger UI)**: `api-docs.html` [on GitHub Pages](https://killreal777.github.io/is-project/api/api-docs.html) or in the project files
- **YAML (Raw OpenAPI spec)**: `api-docs.yaml` [on GitHub Pages](https://killreal777.github.io/is-project/api/api-docs.yaml) or in the project files

# [1.2 Extract Database Migrations from Application](https://github.com/killreal777/is-project/issues/3)

[Pull request](https://github.com/killreal777/is-project/pull/15)

## Overview

Database migrations have been separated from the application startup process 
to provide better control and separation of concerns. 
Previously, migrations were executed automatically when the application started, 
but now they are handled by a dedicated Flyway service in Docker Compose.

## How It Works

1. When starting the application using Docker Compose, `postgres` and `flyway` services run first
2. The Flyway service executes all pending migrations against the database
3. Once migrations are complete, the application is ready to start and connect to the migrated database
4. The application no longer handles migrations itself since flyway dependencies were deleted

## Benefits

1. **Separation of Concerns**: Database schema management is now separate from application logic
2. **Better Control**: Migrations can be run independently of application deployment
3. **Reduced Startup Time**: Application startup is faster since it doesn't need to check for and apply migrations
4. **Reliability**: Database schema changes are applied consistently across environments

# [1.3 Migrate Build System to Gradle](https://github.com/killreal777/is-project/issues/4)

[Pull request](https://github.com/killreal777/is-project/pull/16)

## Overview

The build system has been migrated from Maven to Gradle with Kotlin DSL to provide a modern and performant build experience. Previously, the project used Maven which, while functional, lacks some of the flexibility and performance benefits of Gradle. Now the project uses Gradle with Kotlin DSL.

## How It Works

1. Gradle with Kotlin DSL replaces Maven as the primary build tool
2. Dependencies are managed through `build.gradle.kts` instead of `pom.xml`
3. Project structure is defined in `settings.gradle.kts`
4. Version management is handled through `gradle/libs.versions.toml` (version catalog)
5. Gradle wrapper scripts (`gradlew`, `gradlew.bat`) provide consistent build execution
6. All existing functionality is preserved while gaining Gradle's incremental build capabilities
7. Kotlin support is built-in with proper configuration for Spring Boot applications
8. Uses modern Kotlin compilerOptions DSL for JVM target configuration
9. Java toolchain configuration ensures consistent builds across environments

## Benefits

1. **Performance**: Gradle's incremental build and build cache features significantly reduce build times
2. **Flexibility**: Gradle's rich API allows for more customizable build logic compared to Maven
3. **Kotlin DSL**: Type-safe build scripts with excellent IDE support and autocomplete
4. **Dependency Management**: Improved dependency resolution and conflict handling with version catalogs
5. **Modern Tooling**: Better integration with modern development workflows and CI/CD pipelines
6. **Wrapper Support**: Consistent build execution across different environments with Gradle wrapper
7. **Version Catalogs**: Centralized dependency version management for better maintainability
8. **Toolchain Support**: Uses Java 21 with Gradle 9.2.1 for optimal performance and compatibility

