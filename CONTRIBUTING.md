# Contributing

Thanks for helping improve Testcontainers Emulator, a library that starts throwaway AWS Emulators for Java tests. This guide covers getting set up, the checks every change must pass, and how changes are reviewed. By taking part you agree to follow the [code of conduct](CODE_OF_CONDUCT.md).

## Setup

Requirements: JDK 17 and Docker. The library itself targets Java 8. Gradle comes with the wrapper.

On macOS, to run Gradle on JDK 17 when another version is your default:

```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
```

## The checks

Run what CI runs with one command:

```sh
./gradlew build --console=plain
```

The first run builds the emulator image from AWS's signed package. The console tests skip themselves unless the Emulator Console image is present, and CI fails if any test is skipped. Pull the image named in `EmulatorConsoleTest.java` to run them:

```sh
docker pull "$(grep -oE 'ghcr\.io/seelan-tech/emulator-console:[^"]+' \
  src/test/java/com/seelantech/testcontainers/emulator/EmulatorConsoleTest.java)"
```

New behaviour needs tests. Bug fixes start with a test that fails.

## Try it

With Docker running and Emulator Console on port 3000:

```sh
./gradlew demo --console=plain   # press Enter to stop
```

`-PconsoleUrl=http://127.0.0.1:<port>` points the demo at another console.

## Pull requests

1. Branch from `main`; keep a PR to one logical change.
2. Use [Conventional Commits](https://www.conventionalcommits.org) for commit messages and the PR title (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
3. CI must be green before a change is merged (the `main` branch requires it). Say in the description how you tested the change.
4. A change a user can see updates the README and the Javadoc in the same PR.
5. Never commit secrets.

## Changing the emulator version

Update `DEFAULT_VERSION` and `ARG EMULATOR_VERSION` in
`src/main/resources/com/seelantech/testcontainers/emulator/Dockerfile`.

## Releasing

For maintainers.

Before releasing, move the `[Unreleased]` entries in [CHANGELOG.md](CHANGELOG.md) under a new `[<version>] - <date>` heading, and add its link at the bottom. Add a line to `[Unreleased]` for any change users would notice.

Publish a GitHub release tagged `v<version>`. After CI passes and the `maven-central` environment is approved, the
workflow uploads the version and waits for the Central Portal to validate it. Check the deployment, then publish it in the
[Central Portal](https://central.sonatype.com/publishing/deployments), or drop it. A released version cannot be changed
or removed.

The `maven-central` environment needs these secrets: `MAVEN_CENTRAL_USERNAME` and `MAVEN_CENTRAL_PASSWORD` (a Central
Portal user token), `SIGNING_KEY` (the ASCII-armored GPG private key) and `SIGNING_PASSWORD`. The public key must be
on a key server.

## Reporting problems

Open an issue. For security problems follow [SECURITY.md](SECURITY.md) instead.

## Licensing of contributions

Testcontainers Emulator is released under the [MIT license](LICENSE). By submitting a pull request you confirm that you wrote the change (or have the right to submit it) and that it may be distributed under that license.
