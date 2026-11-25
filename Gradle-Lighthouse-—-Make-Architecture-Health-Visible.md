
# Gradle Lighthouse

### Make architecture health visible.

A green build tells you that your build completed. It doesn't necessarily tell you whether your architecture is healthy, your modules are well structured, or your Gradle configuration is becoming difficult to maintain.

**Gradle Lighthouse** is an open-source Gradle plugin for Android and Kotlin Multiplatform projects. It analyzes project structure and selected build configuration to help developers identify architectural risks, dependency issues, and build-hygiene problems.

The goal is simple:

**Understand the health of your codebase before its complexity becomes your next engineering bottleneck.**

---

## Why Gradle Lighthouse?

As Android projects grow, engineering complexity grows with them.

- Modules become increasingly interconnected.
- Circular dependencies make architectural boundaries harder to maintain.
- Dependency declarations accumulate and become difficult to manage.
- Gradle configuration can become more complicated over time.
- Build and maintenance risks become harder to spot across a large project.

A successful build doesn't automatically mean a maintainable project.

Gradle Lighthouse helps make these signals visible through automated diagnostics and reports.

## What does it analyze?

### 1. Module architecture

Understand relationships between Gradle modules and identify detected dependency cycles.

### 2. Build configuration

Inspect selected Gradle configuration patterns that may affect build hygiene and maintainability.

### 3. Dependency hygiene

Identify dependency declarations and repository patterns that may deserve attention, including possible unused dependencies and dynamic versions.

### 4. Architecture rules

Configure supported module and layer constraints to help maintain intended architectural boundaries.

### 5. Baselines and CI reporting

Record existing findings and use supported report formats to review changes and integrate diagnostics into development workflows.

### 6. HTML reports and visualizations

Explore audit findings through HTML reports and available project/module visualizations.

---

## Get started

Gradle Lighthouse is published on the Gradle Plugin Portal.

**Plugin ID**

`io.github.dev-vikas-soni.lighthouse`

**Version**

`2.5.0`

### Step 1 — Add the plugin

In your root `build.gradle.kts`:

```kotlin
plugins {
    id("io.github.dev-vikas-soni.lighthouse") version "2.5.0"
}
```

### Step 2 — Run your first audit

```bash
./gradlew lighthouseAudit
```

### Step 3 — Aggregate a multi-module project

Where root-level aggregation is configured:

```bash
./gradlew lighthouseAudit lighthouseAggregate
```

### Step 4 — Explore the reports

Look under:

```text
build/reports/lighthouse/
```

Report availability and names depend on the task and project configuration. Supported outputs include HTML and machine-readable formats such as JSON, SARIF, and JUnit XML.

---

## Understanding the results

Gradle Lighthouse provides findings and a heuristic health score to help prioritize areas for investigation.

Use the reports to:

- Identify areas that deserve architectural attention.
- Understand detected module relationships.
- Review dependency and build-configuration findings.
- Track existing findings through baselines.
- Inspect available project and module visualizations.

**Important:** The health score is a diagnostic heuristic, not an industry benchmark, quality certification, or prediction of production reliability. Findings should be validated against your project before taking action.

---

## Compatibility

The installation guide documents these minimum requirements:

| Component | Documented requirement |
|---|---|
| Gradle | 8.0 or later |
| JDK | 17 or later |
| Android Gradle Plugin | Required for Android-specific checks |

These are minimum requirements, not a guarantee that every later version combination has been verified. Check the compatibility notes before adopting the plugin in a production build.

Kotlin Multiplatform diagnostics are evolving and should be treated as partial analysis.

---

## Telemetry and privacy

Gradle Lighthouse includes anonymous usage telemetry to understand plugin adoption and Gradle-version compatibility.

The repository README documents the telemetry fields, storage location, and ways to disable collection.

You can disable telemetry with:

```bash
./gradlew lighthouseAudit -PgradleLighthouseTelemetry=false
```

Or:

```bash
export GRADLE_LIGHTHOUSE_TELEMETRY=false
```

Or in your build script:

```kotlin
lighthouse {
    enableTelemetry.set(false)
}
```

See the repository README for the complete telemetry disclosure.

---

## Useful links

- [GitHub Repository](https://github.com/dev-vikas-soni/gradle-lighthouse)
- [Gradle Plugin Portal](https://plugins.gradle.org/plugin/io.github.dev-vikas-soni.lighthouse)
- [Installation Guide](https://github.com/dev-vikas-soni/gradle-lighthouse/blob/main/docs/getting-started/installation.md)
- [Quick Start](https://github.com/dev-vikas-soni/gradle-lighthouse/blob/main/docs/getting-started/quick-start.md)
- [Understanding Reports](https://github.com/dev-vikas-soni/gradle-lighthouse/blob/main/docs/getting-started/understanding-report.md)
- [Auditor Catalog](https://github.com/dev-vikas-soni/gradle-lighthouse/blob/main/docs/reference/auditor-catalog.md)
- [Compatibility Notes](https://github.com/dev-vikas-soni/gradle-lighthouse/blob/main/docs/compatibility.md)
- [Issue Tracker](https://github.com/dev-vikas-soni/gradle-lighthouse/issues)

---

## Contributing

Gradle Lighthouse is open source, and contributions are welcome.

You can help by:

- Reporting bugs and compatibility issues.
- Sharing reproducible examples.
- Improving documentation.
- Contributing new diagnostics and architecture checks.
- Testing the plugin against real-world Android and Kotlin Multiplatform projects.

Please include your Gradle, JDK, AGP, and Kotlin versions when reporting compatibility issues.

---

## The bigger picture

As development gets faster, keeping large codebases maintainable becomes an increasingly important engineering responsibility.

Gradle Lighthouse is built around one idea:

**Don't just monitor whether your build succeeds. Make the health of your engineering foundations visible.**
