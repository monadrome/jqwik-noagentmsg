
[![Upstream Javadocs](http://javadoc.io/badge/net.jqwik/jqwik-api.svg)](https://jqwik.net/docs/current/javadoc/index.html)
[![CI Status](https://github.com/monadrome/jqwik-noagentmsg/actions/workflows/gradle.yml/badge.svg?branch=main)](https://github.com/monadrome/jqwik-noagentmsg/actions/workflows/gradle.yml)

# jqwik (noagentmsg fork)

> **Unofficial fork**: This repository is a fork of upstream [jqwik](https://github.com/jqwik-team/jqwik) (`1.10.2`), published under the `io.github.monadrome` Maven groupId (`1.10.2-noagentmsg`) with only the runtime coding-agent stdout output removed. It is not affiliated with or endorsed by the upstream jqwik team. Licensed under the [Eclipse Public License v2.0](./LICENSE.md).

An alternative 
[test engine for the JUnit 5 platform](https://docs.junit.org/current/advanced-topics/engines.html#custom)
that focuses on Property-Based Testing.


## See the [jqwik website](http://jqwik.net) for further details and documentation.


## Usage

Replace `net.jqwik` coordinates with `io.github.monadrome` (`1.10.2-noagentmsg`):

**Maven**
```xml
<dependency>
    <groupId>io.github.monadrome</groupId>
    <artifactId>jqwik</artifactId>
    <version>1.10.2-noagentmsg</version>
    <scope>test</scope>
</dependency>
```

**Gradle**
```groovy
testImplementation 'io.github.monadrome:jqwik:1.10.2-noagentmsg'
```

> **Avoid mixing `net.jqwik` and `io.github.monadrome` on the same test classpath**: Both artifacts use the `net.jqwik.*` Java packages and register the same JUnit Platform engine ID (`jqwik`). If another dependency brings in `net.jqwik:*` transitively, exclude `net.jqwik` or substitute it with `io.github.monadrome:*:1.10.2-noagentmsg` so the JUnit launcher does not fail on duplicate engine IDs.


## Fork Scope & Maintenance Policy

This fork exists solely to provide a clean drop-in redistribution of upstream `jqwik` without the runtime coding-agent stdout message.

- **No new features**: There is no plan to develop new features, change public APIs, or diverge functionally from upstream `jqwik`.
- **Dependency updates only (best-effort, no SLA)**: Maintenance is limited to tracking upstream releases and/or routine compatible dependency updates on a best-effort basis.
- **No major platform rewrites**: Supporting breaking major platform upgrades (such as future JUnit 6/7 platform changes) is **out of scope** unless upstream `jqwik` implements them first.
- **No support commitment**: Feature requests and major-upgrade issues will be closed as out of scope. Because this project is licensed under EPL-2.0, anyone who needs new features or broader platform support is welcome to fork it further.
- **Sunset policy**: If upstream `jqwik` reverses its anti-AI stance or removes the runtime coding-agent stdout output in a future release, this fork may be archived and discontinued in favor of upstream `net.jqwik`.


## AI Disclosure

Upstream `jqwik` was authored by the [jqwik team](https://github.com/jqwik-team/jqwik). Fork-specific modifications, build configuration, documentation updates, and maintenance in this repository are prepared with the assistance of AI coding agents under human direction, review, and verification. The human maintainer takes full responsibility for all published commits and releases.
