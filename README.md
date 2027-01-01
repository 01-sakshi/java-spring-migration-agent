# Java Spring Migration Agent

A migration toolkit for upgrading enterprise Java applications from older Java and Spring Boot releases to modern, supported versions.

This repository provides agent instructions, migration skills, compatibility guidance, configuration, scripts, and OpenRewrite placeholders for a staged migration workflow.

## Purpose

The migration agent is designed to:

- Preserve existing business logic and API contracts.
- Upgrade Java and Spring Boot in controlled stages.
- Separate Java upgrades from Spring Boot upgrades.
- Identify dependency and framework compatibility risks before changing code.
- Validate each migration stage before proceeding.
- Generate traceable migration reports.
- Prevent destructive database changes and automatic commits or pushes.

> This is the initial version of the migration agent. It will be improved as it is tested with additional Spring Boot applications.

## Migration roadmap

The default migration sequence is:

| Stage | Java | Spring Boot |
|---|---:|---|
| Baseline | 8 | 2.3.9.RELEASE |
| 1 | 8 | 2.7.18 |
| 2 | 11 | 2.7.18 |
| 3 | 17 | 2.7.18 |
| 4 | 17 | Latest stable 3.5.x |
| 5 | 21 | Latest stable 3.5.x |
| 6 | 25 | Latest stable 3.5.x |
| 7 | 25 | Latest stable compatible 4.x |

The Spring Boot 3.5 to 4.x migration is treated as a separate major-version migration and requires focused compatibility review.

## Repository layout

```text
.github/
  agents/                  Migration agent definition
  instructions/            Repository-specific Java and Spring guidance
  skills/                  Analysis, upgrade, dependency and validation skills

docs/
  compatibility-matrix.md  Java, Spring and dependency compatibility guidance
  migration-architecture.md
  troubleshooting.md

migration/
  config/migration.yml     Staged migration configuration
  scripts/                 Discovery and validation scripts
  reports/                 Generated stage and validation reports

rewrite/
  pom.xml                  OpenRewrite Maven recipe configuration

README.md
```

## Agent workflow

Each migration stage follows this workflow:

1. Inspect the complete project and Git working tree.
2. Detect Maven or Gradle and its modules.
3. Record the source Java and Spring Boot versions.
4. Create a migration plan.
5. Require approval before migration changes.
6. Apply staged Java or Spring Boot changes.
7. Review all generated diffs.
8. Compile and run tests.
9. Compare results with the baseline.
10. Generate a stage report.
11. Require approval before the next stage.

## Included capabilities

- Project and build-system discovery
- Java 8 through Java 25 upgrade guidance
- Spring Boot 2.3 to 2.7 upgrade guidance
- Spring Boot 2.7 to 3.5 migration guidance
- Spring Boot 3.5 to 4.x major-version guidance
- javax to jakarta migration review
- Jackson 2 to Jackson 3 compatibility review
- Maven and Gradle dependency analysis
- OpenRewrite recipe integration guidance
- Build, test, startup and configuration validation
- Migration reporting

## Discovery scripts

The scripts under `migration/scripts` support project discovery and validation.

Discover a Maven or Gradle project:

```bash
./migration/scripts/detect-project.sh .
```

Validate the available Java and build-tool environment:

```bash
./migration/scripts/validate-environment.sh
```

Run the standard compilation and test checks:

```bash
./migration/scripts/run-validation.sh
```

Validation output is written to `migration/reports/validation-report.md`.

> The scripts require a Bash-compatible environment. On Windows, run them through Git Bash or WSL.

## OpenRewrite

OpenRewrite dependencies and plugin configuration are defined in `rewrite/pom.xml`.

Before applying recipes:

- Verify the target migration stage.
- Verify that the recipe and dependency versions are available.
- Confirm that the recipe supports the current and target versions.
- Inspect the generated diff.
- Compile and run tests after applying the recipe.

The placeholder recipe versions must be resolved and replaced with verified, compatible versions before use.

## Reports

The migration workflow maintains:

- `project-analysis.md`
- `migration-plan.md`
- `dependency-report.md`
- `validation-report.md`
- `migration-report.md`

Stage reports should be kept under `migration/reports` and include source and target versions, dependency changes, modified files, build and test results, unresolved issues, and recommended next steps.

## Safety

The migration agent follows these safety rules:

- Never overwrite unrelated working-tree changes.
- Never change business logic solely to resolve a compilation error.
- Never remove existing tests to make a build pass.
- Never silently change API contracts.
- Never modify secrets or production infrastructure.
- Never execute destructive database commands.
- Never commit or push without explicit approval.
- Never claim success unless validation was actually executed.

## Migration configuration

The default staged workflow is configured in `migration/config/migration.yml`.

This file defines:

- Source and target versions
- Sequential migration stages
- Required approvals
- Validation checks
- Spring Boot 4.x compatibility checks
- Git and report behavior

## Prerequisites

Before running migrations, the target repository should provide:

- A Maven or Gradle build
- A compatible JDK for the current and target stages
- Maven or Gradle wrappers where available
- Existing tests and baseline build results
- A clean review of any existing uncommitted changes

## Compatibility note

Java, Spring Framework, Spring Boot, Jakarta EE, Hibernate, servlet containers, and third-party libraries have independent compatibility constraints. Do not assume that changing a version alone makes the application compatible.

The migration configuration and documentation use stable-stage targets and require exact target versions to be resolved from official release metadata at execution time.
