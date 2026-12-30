# Changelog

All notable changes to Testcontainers Emulator are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-12-30

### Changed

- The default AWS Emulator build is now 1.0.1421, up from 1.0.1046 (`EmulatorContainer.DEFAULT_VERSION`). It matches the version bundled with Emulator Console 0.6.1.
- Tested against Emulator Console 0.6.1.
- Updated dependencies: jackson-databind 2.18.13, and the build and test tooling (Gradle 9.9.4, AWS SDK bom 2.60.2, logback 1.6.10).

### Added

- A manual workflow to publish the SNAPSHOT version to Maven Central.

## [0.1.0] - 2026-12-06

First release.

### Added

- `EmulatorContainer` starts a throwaway AWS Emulator over HTTPS, with new credentials and a new certificate on every start.
- The image is built on first use from AWS's signed package, version 1.0.1046, with the GPG signature checked.
- `withConsole()` shows a test emulator in Emulator Console.
- Java 8 or later, and Docker.

[Unreleased]: https://github.com/Seelan-Tech/testcontainers-emulator/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/Seelan-Tech/testcontainers-emulator/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Seelan-Tech/testcontainers-emulator/releases/tag/v0.1.0
