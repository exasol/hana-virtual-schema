# Virtual Schema for SAP Hana 5.0.0, released 2026-12-22

Code name: Yasson and Commons Codec security fixes

## Summary

This update fixes two vulnerabilities in test dependencies.

## Breaking Changes

This project requires Java 17 for building and running.

## Security

* #61: Fixed CVE-2026-116486 in `org.objenesis:objenesis:jar:3.3:compile`
* Fixed CVE-2026-132043 (formatted-number parsing race condition) in dependency `org.eclipse:yasson:jar:3.0.4:test`
* Fixed CVE-2026-119078 (misleading key-derivation documentation) in dependency `commons-codec:commons-codec:jar:1.19.0:test`

## Dependency Updates

### Test Dependency Updates

* Updated `com.exasol:exasol-testcontainers:8.0.2` to `10.0.0`
* Updated `com.exasol:hamcrest-resultset-matcher:1.7.4` to `1.7.6`
* Updated `com.exasol:test-db-builder-java:4.0.3` to `5.0.0`
* Updated `com.exasol:udf-debugging-java:0.6.22` to `1.0.0`
* Updated `com.sap.cloud.db.jdbc:ngdbc:2.30.11` to `2.31.8`
* Updated `org.junit.jupiter:junit-jupiter:5.14.4` to `6.1.3`
* Updated `org.mockito:mockito-junit-jupiter:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Added `com.diffplug.spotless:spotless-maven-plugin:3.12.0`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.2` to `5.9.0`
* Updated `io.github.git-commit-id:git-commit-id-maven-plugin:10.0.1` to `10.0.2`
* Updated `org.apache.maven.plugins:maven-enforcer-plugin:3.6.3` to `3.7.0`
* Updated `org.codehaus.mojo:flatten-maven-plugin:1.8.0` to `1.10.1`
* Updated `org.codehaus.mojo:versions-maven-plugin:2.23.0` to `2.26.0`
* Updated `org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211` to `5.9.0.7382`
