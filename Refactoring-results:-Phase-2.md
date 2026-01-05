[RU version](https://github.com/killreal777/is-project/wiki/%D0%A0%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D1%8B-%D1%80%D0%B5%D1%84%D0%B0%D0%BA%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3%D0%B0:-%D0%AD%D1%82%D0%B0%D0%BF-2)

# [2.1 Rewrite Code from Java to Kotlin](https://github.com/killreal777/is-project/issues/6)

[Pull request](https://github.com/killreal777/is-project/pull/17)

## Overview

As part of the refactoring, I have successfully migrated the entire codebase from Java to Kotlin. This significant transformation involved converting all source files while preserving the application's functionality and business logic. The migration leveraged Kotlin's modern features to improve code readability, maintainability, and safety.

## Detailed description

### Build system configuration

The migration began with updating the build system configuration:
- Updated `build.gradle.kts` to support Kotlin compilation
- Configured Kotlin plugins in `gradle/libs.versions.toml`

### Class migration

All Java classes were systematically converted to Kotlin, taking advantage of Kotlin's language features:
- Null safety
- Data classes
- Primary constructors
- Extension functions
- Lambda expressions

### Special attention

Special attention was paid to entity and repository layer refactoring:
- Inherited entities from `AbstractEntity`, `IntIdEntity`, `EmbeddedIdEntity` base classes
- Moved fields to primary constructors with default values
- Maintained JPA annotations compatibility
- Replaced `Optional` with nullable types

## Benefits

1. **Null Safety**: Eliminates NullPointerExceptions at compile time through Kotlin's type system
2. **Conciseness**: Reduced boilerplate code with data classes, properties, and type inference
3. **Interoperability**: Seamless integration with existing Java libraries and frameworks maintained
4. **Maintainability**: More readable and expressive code with less ceremony
5. **Streamlined development**: Modern language features accelerated development workflows

This migration represents a significant step forward in modernizing the codebase while maintaining all existing functionality and business logic.

# [2.2 Implement Type-Safe Configuration](https://github.com/killreal777/is-project/issues/7)

[Pull request](https://github.com/killreal777/is-project/pull/18)

## Overview

Migrated from `@Value` annotations to type-safe configuration for JWT security settings to improve code safety, maintainability, and developer experience. Previously, configuration values were injected directly using `@Value` annotations, which lacked compile-time safety and validation.

## How It Works

1. Created a dedicated `SecurityConfigProperties` class annotated with `@ConfigurationProperties` and `@Validated`
2. Added validation annotations (`@NotBlank`, `@Positive`) for configuration values
3. Updated `JwtService` to use constructor injection of `SecurityConfigProperties` instead of `@Value` annotations
4. Enabled configuration properties processing with `@EnableConfigurationProperties(SecurityConfigProperties::class)` in `SecurityConfig`

## Benefits

1. **Type Safety**: Configuration values are strongly typed with compile-time checking
2. **Validation**: Built-in validation with Jakarta Validation annotations catches configuration errors at startup
3. **Maintainability**: Centralized configuration management with clear separation from business logic
4. **Extensibility**: Easy to add new configuration properties as the application grows

# [2.3 Implement Structured Logging](https://github.com/killreal777/is-project/issues/8)

[Pull request](https://github.com/killreal777/is-project/pull/19)

## Overview

Implemented structured logging using KotlinLogging and Logstash Logback Encoder to provide machine-readable logs. Previously, the application had no logging system, which made debugging and monitoring difficult.

## How It Works

1. Configured Logback in `logback-spring.xml`:
   - Console Appender for development
   - File Appender for human-readable logs (`logs/is-project.log`)
   - JSON File Appender for machine-readable logs (`logs/is-project.json`)
   - Configured camelCase field names and log rotation

2. Added logging to all service classes (12 files) using the `withLoggingContext` pattern:
   ```kotlin
   withLoggingContext("userId" to userId.toString(), "username" to username) {
       logger.info { "User created" }
   }
   ```

3. Variables are output as separate JSON fields:
   ```json
   {
     "timestamp": "2026-01-05T00:31:09.135086+03:00",
     "message": "User created",
     "loggerName": "itmo.isproject.service.user.UserService",
     "level": "INFO",
     "userId": "123",
     "username": "testuser"
   }
   ```

## Benefits

1. **Observability**: Full coverage of business logic with logging for debugging and monitoring
2. **Machine Processing**: JSON logs are easily parsed by monitoring systems (ELK Stack, Splunk, Datadog, CloudWatch)
3. **Filtering**: Ability to search and filter by individual fields (`userId:123`, `level:ERROR`)
4. **Dual Format**: Human-readable logs for development and machine-readable for production

# [2.4 Update Dependencies](https://github.com/killreal777/is-project/issues/9)

[Pull request](https://github.com/killreal777/is-project/pull/20)

## Overview

Updated all project dependencies to the latest versions to gain new features, security fixes, and performance improvements. Upgraded Kotlin, Spring Boot and all libraries.

## Updated Versions

- Kotlin: `2.3.0`
- Spring Boot: `4.0.1`
- Spring Dependency Management: `1.1.7`
- SpringDoc OpenAPI: `3.0.1`
- JJWT: `0.13.0`
- MapStruct: `1.6.3`
- PostgreSQL Driver: `42.7.8`
- Kotlin Logging: `7.0.14`
- Logstash Logback Encoder: `9.0`

## Adapted Code

Updated `BuildService` signature for compatibility with new Kotlin API:
- Added explicit non-null bounds (`: Any`) for generic parameters `ModuleDto` and `BlueprintDto`
- Required for compatibility with stricter type checking in Kotlin 2.3.0

## Benefits

1. **Security**: Received latest vulnerability fixes
2. **Performance**: Performance improvements in new Spring and Kotlin versions
3. **Relevance**: Compatibility with modern standards and APIs
4. **Support**: Access to new features and framework improvements