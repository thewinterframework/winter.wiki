# Winter 3 Wiki

These pages mirror the versioned guides in the 3.0.0 branch's docs directory.

## Start here

Building a plugin with Codex? Install the public [`$winter-development` skill](https://github.com/thewinterframework/winter/tree/3.0.0/skills/winter-development) for Winter 3 Paper and Velocity projects.

1. [Getting started](getting-started): dependencies, boot class, and a first component.
2. [Configuration](configuration): compile-time `winter.properties`, diagnostics, and YAML files.
3. [Architecture](architecture): generated metadata and the runtime pipeline.

## Build a plugin

- [Components](components): discovery, stereotypes, metadata, ordering, and threads.
- [Lifecycle and modules](lifecycle): plugin phases, module dependencies, callbacks, and cleanup.
- [Dependency injection](dependency-injection): Guice bindings, providers, and qualifiers.
- [Exposed APIs and multi-module builds](expose-and-multi-module): `@Expose`, `@External`, and consumer wiring.
- [Conditions and decorators](conditions-and-decorators): conditional components and method annotations.
- [Scheduling](scheduling): scheduler API, timed methods, and tick conversion.
- [Paper integration](paper-and-yaml): listeners, YAML configuration, and platform behavior.
- [Velocity integration](velocity): proxy lifecycle, Guice, tasks, and plugin setup.
- [Text, expressions, and utilities](utilities): Adventure text, JEXL, and common helpers.

## Extend and maintain Winter

- [Extension points](extensions): handlers, interceptors, decorators, and annotation processors.
- [API map](api-reference): public entry points by package and generated artifacts.
- [Migration to 3.0](migration): changes from the legacy component model.
- [Troubleshooting](troubleshooting): build, class loading, injection, and thread issues.

For class and method signatures, build the Javadocs with `./gradlew :core:javadoc :paper:javadoc :velocity:javadoc` (or `gradlew.bat` on Windows). This documentation focuses on behavior, integration, and examples.
