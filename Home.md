# Winter 4 Wiki

These pages mirror the versioned guides in the 4.0.0 branch's docs directory. For Winter 3, the latest release, read the [3.0.0 guides](https://github.com/thewinterframework/winter/tree/3.0.0/docs).

## Start here

Building a plugin with Codex? Install the public [`$winter-development` skill](https://github.com/thewinterframework/winter/tree/4.0.0/skills/winter-development) for Winter Paper and Velocity projects.

1. [Getting started](getting-started): dependencies, boot class, and a first component.
2. [Configuration](configuration): compile-time `winter.properties`, diagnostics, and YAML files.
3. [Architecture](architecture): generated metadata and the runtime pipeline.

## Build a plugin

- [Components](components): discovery, stereotypes, metadata, ordering, and threads.
- [Lifecycle and modules](lifecycle): plugin phases, module dependencies, callbacks, and cleanup.
- [Dependency injection](dependency-injection): Guice bindings, providers, and qualifiers.
- [Exposed APIs and multi-module builds](expose-and-multi-module): services shared between plugins with `@Expose`, and `@External` components.
- [Conditions and decorators](conditions-and-decorators): conditional components and method annotations.
- [Scheduling](scheduling): scheduler API, timed methods, and tick conversion.
- [Paper integration](paper-and-yaml): listeners, YAML configuration, and platform behavior.
- [Velocity integration](velocity): proxy lifecycle, Guice, tasks, and plugin setup.
- [Text, expressions, and utilities](utilities): Adventure text, JEXL, and common helpers.
- [Testing](testing): run a plugin in a unit test without a server.

## Official addons

- [Configuration](https://github.com/thewinterframework/configuration/tree/4.0.0): typed YAML files, configurable messages, and validated reloads. Use `4.0.0`.
- [Command](https://github.com/thewinterframework/command/tree/5.0.0): Incendo Cloud commands on Paper and Velocity. Use `5.0.0`.

## Extend and maintain Winter

- [Extension points](extensions): handlers, interceptors, decorators, and annotation processors.
- [API map](api-reference): public entry points by package and generated artifacts.
- [Migration](migration): from Winter 3 to 4, and from Winter 2 to 3.
- [Troubleshooting](troubleshooting): build, class loading, injection, and thread issues.

For class and method signatures, build the Javadocs with `./gradlew :core:javadoc :paper:javadoc :velocity:javadoc :winter-test:javadoc` (or `gradlew.bat` on Windows). This documentation focuses on behavior, integration, and examples.
