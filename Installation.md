# BetterKtor Installation Guide

This guide will help you add BetterKtor to your Ktor project.

## Gradle Dependency

### Basic Gradle Setup

```kotlin
dependencies {
	implementation("codes.rorak.betterktor:betterktor:2.0.0")
}
```

### Using Version Catalog (libs.versions.toml)

Add to your `libs.versions.toml`:

```toml
[versions]
# Other versions...
betterktor = "2.0.0"

[libraries]
# Other libraries...
betterktor = { group = "codes.rorak.betterktor", name = "betterktor", version.ref = "betterktor" }
```

Then in your `build.gradle.kts`:

```kotlin
dependencies {
	implementation(libs.betterktor)
}
```

## Maven Dependency

```xml

<dependency>
    <groupId>codes.rorak.betterktor</groupId>
    <artifactId>betterktor</artifactId>
    <version>2.0.0</version>
</dependency>
```

## Prerequisites

BetterKtor requires Ktor as its foundation. You need to include the core Ktor dependency:

```kotlin
implementation("io.ktor:ktor-server-core:$VERSION"); // replace $VERSION with the desired version of BetterKtor
```

## Feature-Specific Dependencies

Depending on which BetterKtor features you plan to use, you'll need to add the corresponding Ktor dependencies:

| Feature                  | Required Ktor Dependency                |
|--------------------------|-----------------------------------------|
| Error Handlers           | `io.ktor:ktor-server-status-pages`      |
| WebSockets               | `io.ktor:ktor-server-websockets`        |
| Server-Sent Events (SSE) | `io.ktor:ktor-server-sse`               |
| Authentication           | `io.ktor:ktor-server-auth`              |
| Template Rendering       | One of the supported templating engines |

**Supported templating engines:**

- Freemarker (`io.ktor:ktor-server-freemarker`)
- Velocity (`io.ktor:ktor-server-velocity`)
- Mustache (`io.ktor:ktor-server-mustache`)
- Thymeleaf (`io.ktor:ktor-server-thymeleaf`)
- Pebble (`io.ktor:ktor-server-pebble`)
- JTE (`io.ktor:ktor-server-jte`)