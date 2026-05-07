# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Apache Solr is an open-source search platform built on Apache Lucene. This is a Gradle multi-project build (JDK 21+ required). Key build commands are documented in `README.md` and `dev-docs/solr-source-code.adoc`.

### Environment

- **JDK 21+** is required. Set `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64` before running any Gradle or Solr commands.
- Gradle Wrapper (`./gradlew`) auto-downloads the correct Gradle version. No manual Gradle install is needed.
- `gradle.properties` is already checked into the repo with sensible defaults.

### Quick reference

| Task | Command |
|---|---|
| Build dev distribution | `./gradlew dev` |
| Run lint/format | `./gradlew tidy` |
| Check formatting only | `./gradlew checkJavaFormat` |
| Run all tests | `./gradlew test` |
| Run single module tests | `./gradlew -p solr/<module> test` |
| Run specific test class | `./gradlew -p solr/<module> test --tests "com.example.TestClass"` |
| Full validation (tests + lint) | `./gradlew check` (requires `perl` and `python3` on PATH) |
| Start Solr (after `./gradlew dev`) | `cd solr/packaging/build/dev && bin/solr start` |
| Stop Solr | `cd solr/packaging/build/dev && bin/solr stop` |

### Gotchas

- Solr starts in **SolrCloud mode** by default (with embedded ZooKeeper on port 9983). No external ZooKeeper is needed for development.
- The dev distribution is written to `solr/packaging/build/dev/` and **is fully rewritten on each `./gradlew dev` build**. Any manual changes in that directory will be lost.
- `bin/solr start -f` runs in foreground (useful for seeing logs directly); `bin/solr start` runs as a background daemon.
- Solr listens on `127.0.0.1:8983` by default. The Admin UI is at `http://localhost:8983/solr/`.
- Tests use **RandomizedTesting** with seed-based randomization. If a test fails, look for the "reproduce with..." message to get the exact seed for re-running.
- The `./gradlew tidy` command auto-formats code using Spotless (Google Java Format + ktlint). Always run this before committing.
- The UI module (`solr/ui`) can be disabled by setting `disableUiModule=true` in `gradle.properties` if compilation fails on certain environments.
