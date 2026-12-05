---
title: "Quarkus 4: what changes without breaking the build"
date: 2026-12-06T10:00:00-03:00
draft: false
tags: ["Quarkus", "Java", "Migration", "Jackson", "Hibernate", "PostgreSQL", "OpenTelemetry"]
author: "Matheus Oliveira"
slug: "quarkus-4-changes-that-still-compile"
summary: "I ran quarkus update on a small application and sent the same requests to 3.40.2 and 4.0.1. JSON fields changed order, an enum changed its value, production tracing dropped to about 10%, the application stopped starting on PostgreSQL 15 and the update deleted a line that was not redundant."
description: "A Quarkus 4 migration guide organized by symptom: how to use quarkus update and what to review in the diff, Jackson 3 behavior changes, the new OpenTelemetry sampling and protocol defaults, the new minimum database versions for Hibernate and the settings that bring back the previous behavior, all compared between Quarkus 3.40.2 and 4.0.1."
cover:
  image: "cover.png"
  vector: true
  alt: "Quarkus logo on a dark background"
  relative: true
---

Quarkus 4.0 was released on November 25, 2026. The new features are in the [official announcement](https://quarkus.io/blog/quarkus-4-0-released/) and the breaking changes, organized by component, are in the [migration guide](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0). I won't repeat either of them.

This post answers a different question: **what changes without the compiler telling you?** I created a small application on Quarkus 3.40.2, copied it, ran the official update to 4.0.1 on the copy and sent the same requests to both, on Java 25.

## quarkus update in one minute

Create a branch, make sure your JDK is 21 or newer (25 is recommended) and run one of these:

```bash
quarkus update --stream=4.0

./mvnw io.quarkus.platform:quarkus-maven-plugin:4.0.1:update -N -Dstream=4.0

./gradlew -PquarkusPluginVersion=4.0.1 quarkusUpdate --stream=4.0
```

The first one uses the CLI (update the CLI itself first), the second Maven and the third Gradle. With Maven, the command shows what it intends to do and asks whether to apply it, cancel or do a `dry-run`.

The [command guide](https://quarkus.io/guides/update-quarkus) warns that it is experimental and automates only part of the migration. Treat the result like someone else's pull request: read the diff.

## What the update did to my application

Besides bumping versions and replacing `com.fasterxml.jackson.databind` imports with `tools.jackson.databind`, it went through this class:

```java
@Singleton
public class MapperSetup implements ObjectMapperCustomizer {

    @Override
    public void customize(ObjectMapper mapper) {
        mapper.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS);
    }
}
```

The result:

```java
@Singleton
public class MapperSetup implements ObjectMapperCustomizer {

    @Override
    public void customize(ObjectMapper mapper) {
    }
}
```

The project does not compile after this, because `ObjectMapperCustomizer` is now called `JsonMapperBuilderCustomizer`. That is the easy problem. The hard one is that **the `disable` line is gone**, and if you only fix the compile error you end up with an empty method.

The OpenRewrite log shows why: the generic Jackson recipe removes flags that became redundant, and in plain Jackson 3 `FAIL_ON_EMPTY_BEANS` is already off. Quarkus 4, however, [keeps it on](https://github.com/quarkusio/quarkus/blob/4.0.1/extensions/jackson/runtime/src/main/java/io/quarkus/jackson/runtime/JacksonBuildTimeConfig.java) to preserve the old behavior. After renaming the interface and compiling, an endpoint that returned an object with no properties went from `200 {}` to `500`.

The same happens with durations. In a second test, with `mapper.disable(SerializationFeature.WRITE_DURATIONS_AS_TIMESTAMPS)` in the same customizer, `quarkus update` deleted both lines. Quarkus 4 also [keeps this flag on](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0#default-behavior-changes), so a 90 second `Duration`, written as `"PT1M30S"` on 3.40.2, came out as `90.000000000`. If your application disabled this flag, put the line back on the builder (in Jackson 3 it lives in `DateTimeFeature`):

```java
import tools.jackson.databind.cfg.DateTimeFeature;

builder.disable(DateTimeFeature.WRITE_DURATIONS_AS_TIMESTAMPS);
```

I saw this with `quarkus-update-recipes` 1.16.1 and `rewrite-jackson` 1.28.4. Before accepting the diff, look for removed lines in any customizer:

```bash
git diff | grep -E '^-.*(enable|disable|configure)\('
```

Two other details from the same run:

- `quarkus.log.console.enable` stayed in `application.properties`. The property was removed in 4.0 (the name is `enabled`), and the application only logs an unrecognized property warning. If the value had been `false`, console logging would come back.
- `quarkus.vertx.prefer-native-transport` stayed too. That one is expected, since the guide does not mark it as automatic: the replacement is `quarkus.vertx.native-transport`.

## Same request, different response

None of the following causes a compile error:

| Scenario | Quarkus 3.40.2 | Quarkus 4.0.1 |
|---|---|---|
| Query string `a=1;b=2` | two parameters, `a` and `b` | one parameter `a` with value `1;b=2` |
| Body missing an `int` field of the record | `200`, field is `0` | `400` |
| Body with `"quantity": null` on an `int` | `200`, field is `0` | `400` |
| Garbage after valid JSON | `200` | `400` |
| Serializing a regular class | `{"zeta":…,"mike":…,"alpha":…}` | `{"alpha":…,"mike":…,"zeta":…}` |
| Enum with an overridden `toString()`, in the response | `"PAID"` | `"Paid"` |
| The same enum, request sending `"PAID"` | `200` | `400` |

This is the enum from the test:

```java
public enum Status {
    PAID, PENDING;

    @Override
    public String toString() {
        return name().charAt(0) + name().substring(1).toLowerCase();
    }
}
```

The last two rows and the field order deserve special attention, because they are not in the table of Jackson defaults in the Quarkus guide. They appear in [Jackson 3's own migration guide](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md), which the Quarkus guide links to: `READ_ENUMS_USING_TO_STRING`, `WRITE_ENUMS_USING_TO_STRING` and `SORT_PROPERTIES_ALPHABETICALLY` are now on by default.

If you have a "pretty" `toString()` on an enum that travels through an API or a message, your contract changed. In my test, the record kept its declaration order; the class with public fields switched to alphabetical order.

## The tracing that disappears only in production

The test endpoint returns `Span.current().getSpanContext().isSampled()`. Over 1,000 calls against the production jar:

- Quarkus 3.40.2: 1,000 sampled.
- Quarkus 4.0.1: about 100 (between 95 and 103 per 1,000 across repeated runs).

The default is now `parentbased_traceidratio` with a `0.1` ratio. The catch is that in dev and test modes Quarkus [forces 100%](https://github.com/quarkusio/quarkus/blob/4.0.1/extensions/opentelemetry/deployment/src/main/java/io/quarkus/opentelemetry/deployment/tracing/TracerProcessor.java). Your test suite passes, `quarkus dev` shows everything and the difference appears in the real environment.

The OTLP exporter changed as well: the default moved from `grpc` on port `4317` to `http/protobuf` on `4318`. If your collector only listens on gRPC and you never configured the endpoint, the logs show `Connection refused` on `4318`.

## New minimum database versions

Hibernate picks the dialect at build time, assuming a database version. In Quarkus 4 that default version went up, and **the application does not start** if the server is older. There is also a second number: the oldest version Hibernate ORM 8 [declares as supported](https://docs.hibernate.org/orm/8.0/dialect/).

| Database | Default in 3.40 | Default in 4.0 | Hibernate ORM 8.0 CR2 minimum |
|---|---|---|---|
| PostgreSQL | 14 | **16** | 15 |
| MySQL | 8.0 | **8.4** | 8.0 |
| MariaDB | 10.6 | **11.4** | 10.6 |
| Oracle | 19 | **23** | 19 |
| SQL Server | 13 (2016) | **16 (2022)** | 12 (2014) |
| Db2 | 11.1 | **12.1** | 11.1 |

I tested PostgreSQL with containers (13, 14.24 and 15.17):

| Server | 3.40.2, default | 4.0.1, default | 4.0.1, `db-version=15` | 4.0.1, `db-version=14` |
|---|---|---|---|---|
| PostgreSQL 13 | does not start | not tested | not tested | not tested |
| PostgreSQL 14 | starts | does not start | does not start | starts, with a warning |
| PostgreSQL 15 | starts | does not start | starts | starts, with a warning |

The error is straightforward:

```text
Persistence unit '<default>' was configured to run with a database version of at least
'16.0.0' (Quarkus default), but the actual version is '15.17.0'.
```

The fix for PostgreSQL 15 is a **build time** property, so it requires a rebuild:

```properties
quarkus.datasource.db-version=15
```

On PostgreSQL 14 you can still start by declaring `14`, but Hibernate warns (`HHH000511`) that the version is no longer supported and some features may not work. Use it to buy time, not as a destination. The rows for the other databases come from source code and documentation, not from my tests. According to the guide, Hibernate Reactive adopts the same new defaults.

Check your real production version before anything else:

```sql
SELECT version();
```

## Getting the previous behavior back

To migrate first and change contracts later, these settings made 4.0.1 return the same responses as 3.40.2 in the tested scenarios:

```properties
quarkus.http.use-semicolon-as-query-param-delimiter=true
quarkus.jackson.fail-on-null-for-primitives=false
quarkus.jackson.fail-on-trailing-tokens=false
quarkus.otel.traces.sampler.arg=1.0
quarkus.otel.exporter.otlp.protocol=grpc
quarkus.otel.exporter.otlp.endpoint=http://localhost:4317
```

Field order, enums and empty beans go in a customizer:

```java
import tools.jackson.databind.MapperFeature;
import tools.jackson.databind.SerializationFeature;
import tools.jackson.databind.cfg.EnumFeature;
import tools.jackson.databind.json.JsonMapper;

import io.quarkus.jackson.JsonMapperBuilderCustomizer;
import jakarta.inject.Singleton;

@Singleton
public class MapperSetup implements JsonMapperBuilderCustomizer {

    @Override
    public void customize(JsonMapper.Builder builder) {
        builder.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS);
        builder.disable(MapperFeature.SORT_PROPERTIES_ALPHABETICALLY);
        builder.disable(EnumFeature.WRITE_ENUMS_USING_TO_STRING);
        builder.disable(EnumFeature.READ_ENUMS_USING_TO_STRING);
    }
}
```

Don't paste all of it by reflex. Going back to 100% sampling has a cost, and accepting `null` for primitives hides client errors. Choose line by line.

## Other silent traps

I took these from the migration guide and did not test them:

- `quarkus.vertx.resolver.host-refresh-period` is now a duration. A number without a unit now means **seconds**, and it used to mean milliseconds.
- Brotli became an optional dependency. With `quarkus.http.enable-decompression=true` and no `brotli4j`, the server stops decoding `br` bodies.
- A named log handler with its own `format` now uses that format, even with the JSON extension present.
- `quarkus.otel.traces.enabled=false` no longer generates trace IDs in the logs. To keep propagation without exporting, use `quarkus.otel.traces.exporter=none`.
- OpenTelemetry metrics and logs are enabled by default. If you also use the Micrometer Prometheus registry, you can turn off the OpenTelemetry metrics with `quarkus.otel.metrics.enabled=false`.

And these are loud, but worth knowing in advance: Gradle 9.6 is the minimum, the separate gRPC server on port `9000` no longer exists (services run on the HTTP port), and having `import.sql` together with `schema.sql` or `data.sql` fails the build.

## Can you migrate now?

Check your extensions. When I queried the registry on December 5, the 4.0.1 platform did not yet include Camel, Quarkus Flow, Google Cloud Services, Operator SDK and Blaze-Persistence, all present in 3.40.2. If you are not in a hurry, 3.40 LTS gets fixes until September 2027 and 3.33 LTS until March 2027.

My checklist:

1. Check the version of every production database.
2. Run `quarkus update` on a branch and read the diff, especially the removed lines.
3. Compare the actual JSON of responses and messages before and after.
4. Set OpenTelemetry sampling and protocol explicitly.
5. Only then remove the compatibility settings, one by one.

For the execution model in Quarkus 4 (event loop, workers and virtual threads), see [part 4 of the series on the reactive core](/en/posts/quarkus-4-reactive-or-virtual-threads/).

## Sources

- [Quarkus 4.0, our new major release, is here!](https://quarkus.io/blog/quarkus-4-0-released/)
- [Migration Guide 4.0](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0)
- [Update projects to the latest Quarkus version](https://quarkus.io/guides/update-quarkus)
- [Migrating to Jackson 3](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md)
- [Hibernate ORM 8.0 dialects](https://docs.hibernate.org/orm/8.0/dialect/)
- [Default database versions in the Quarkus 4.0.1 build](https://github.com/quarkusio/quarkus/blob/4.0.1/build-parent/pom.xml)
