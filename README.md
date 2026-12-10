<div align="center">

[![Testcontainers Emulator](docs/assets/headline.svg)](https://github.com/Seelan-Tech/testcontainers-emulator)

**[Testcontainers](https://testcontainers.com) support for the [AWS Emulator](https://github.com/aws/aws-emulator).**
Start a throwaway emulator from a Java test, with its own port, credentials and certificate.

[![Maven Central](https://img.shields.io/maven-central/v/com.seelantech/testcontainers-emulator?label=maven%20central)](https://central.sonatype.com/artifact/com.seelantech/testcontainers-emulator)
[![CI](https://img.shields.io/github/actions/workflow/status/Seelan-Tech/testcontainers-emulator/ci.yml?branch=main&label=CI)](https://github.com/Seelan-Tech/testcontainers-emulator/actions/workflows/ci.yml)
[![Javadoc](https://javadoc.io/badge2/com.seelantech/testcontainers-emulator/javadoc.svg)](https://javadoc.io/doc/com.seelantech/testcontainers-emulator)
![Java 8+](https://img.shields.io/badge/java-8%2B-orange.svg)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Quick start](#quick-start) · [What you get](#what-you-get) · [Emulator Console](#emulator-console) · [Documentation](#documentation) · [Contributing](#contributing)

</div>

## What is Testcontainers Emulator?

The AWS Emulator speaks the real AWS wire protocols over HTTPS, with credentials and a certificate of its own. This library runs it as a [Testcontainers](https://testcontainers.com) container and hands your test everything an AWS SDK client needs to connect.

```mermaid
flowchart LR
    T["Your Java test<br/>(AWS SDK)"] -- HTTPS --> E["AWS Emulator<br/>throwaway container"]
    C["Emulator Console<br/>(optional)"] -. inspect .-> E
```

## What you get

- **An emulator per test run**, on a random port, mounting nothing from your home directory, so it runs beside your own.
- **Verified TLS.** `getTrustManagers()` trusts this run's certificate only. Nothing needs to skip verification.
- **A signed image.** Built on first use from AWS's signed RPM, with the GPG signature checked.
- **Safe defaults.** Telemetry off, memory capped at 2 GiB, and on a local Docker daemon the port is published on `127.0.0.1` only.
- **[Emulator Console](#emulator-console) integration** to look inside a test emulator while you debug.

## Quick start

You need Java 8 or later, and Docker.

**1. Add the dependency** from [Maven Central](https://central.sonatype.com/artifact/com.seelantech/testcontainers-emulator).

Gradle:

```groovy
testImplementation 'com.seelantech:testcontainers-emulator:0.1.0'
```

Maven:

```xml
<dependency>
    <groupId>com.seelantech</groupId>
    <artifactId>testcontainers-emulator</artifactId>
    <version>0.1.0</version>
    <scope>test</scope>
</dependency>
```

The AWS SDK is not included. Add the modules your tests use, such as `software.amazon.awssdk:s3` and `software.amazon.awssdk:apache5-client`.

**2. Start an emulator** and point a client at it.

```java
try (EmulatorContainer emulator = new EmulatorContainer()) {
    emulator.start();

    S3Client s3 = S3Client.builder()
        .endpointOverride(emulator.getEndpoint())
        .region(Region.of(emulator.getRegion()))
        .credentialsProvider(StaticCredentialsProvider.create(
            AwsBasicCredentials.create(emulator.getAccessKey(), emulator.getSecretKey())))
        .overrideConfiguration(c -> c.putAdvancedOption(SdkAdvancedClientOption.DISABLE_HOST_PREFIX_INJECTION, true))
        .httpClient(Apache5HttpClient.builder().tlsTrustManagersProvider(emulator::getTrustManagers).build())
        .build();
}
```

To try unreleased changes, use a composite build, which needs Gradle 9 or later.

## Emulator Console

[Emulator Console](https://github.com/Seelan-Tech/emulator-console) is a local web console for the AWS Emulator. Add `withConsole()` to browse what your test created.

```java
try (EmulatorContainer emulator = new EmulatorContainer().withConsole()) {
    emulator.start();
    // set a breakpoint here, then open the link from the log
}
```

With your console running, a target named `Test emulator <container id>` appears and is removed when the container
stops. `withConsole(URI)` takes another local address. No change to the console is needed.

- The library joins the emulator to the console's Docker network before it starts, and gives the console this run's keys and
  certificate. Only a console on `localhost` is accepted.
- If no console answers, the test runs as usual and a warning is logged.
- A target left by a killed test run is removed the next time `withConsole` is used.
- `docker compose down` on the console cannot remove its network while a test emulator is still attached.

## Behaviour

| Topic | What happens |
| --- | --- |
| **Image** | Built on first use from AWS's signed RPM, version `EmulatorContainer.DEFAULT_VERSION`, with the GPG signature checked. To use a prebuilt one, such as Emulator Console's: `new EmulatorContainer("aws-emulator")`. |
| **Isolation** | It gets a random port and mounts nothing from your home directory, so it runs beside your own emulator. |
| **Telemetry** | Off. `withEnv("EMULATOR_TELEMETRY", "on")` allows it. |
| **Memory** | Capped at 2 GiB, without swap: `withMemoryLimit(bytes)`. |
| **Network** | With a local Docker daemon the port is published on `127.0.0.1` only. |
| **Credentials and certificate** | New on every start. Read them after `start()`. |

### TLS

The certificate names only `localhost`, `127.0.0.1` and `::1`. If Docker runs on another host, `getEndpoint()` points
at a forwarder in the test JVM, on loopback, which relays the encrypted bytes. Nothing needs to skip verification.

### Limitations

- Other containers cannot use `getEndpoint()`. Connecting by network alias fails the certificate's name check unless
  the client can verify it as `localhost`.
- Resource endpoints that the emulator opens on extra ports (databases, WebSocket APIs) are not published.
- The region is fixed at `us-east-1`.

## Documentation

| Start here | Go deeper |
| --- | --- |
| [Quick start](#quick-start) | [Behaviour](#behaviour), [TLS](#tls) and [limitations](#limitations) |
| [API reference (Javadoc)](https://javadoc.io/doc/com.seelantech/testcontainers-emulator) | [Emulator Console user guide](https://github.com/Seelan-Tech/emulator-console/blob/main/docs/index.md) |
| [Releases](https://github.com/Seelan-Tech/testcontainers-emulator/releases) | [Testcontainers for Java](https://java.testcontainers.org) |

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and the [code of conduct](CODE_OF_CONDUCT.md). Report security problems privately, as described in [SECURITY.md](SECURITY.md).

```sh
./gradlew build     # needs JDK 17 and Docker
```

If this library saves you time, a star on the repository helps others find it.

## License

[MIT](LICENSE), copyright Seelan Technologies LLC. The AWS Emulator is a separate project with its own license; this
repository does not contain it.

## Disclaimer

Testcontainers Emulator is an independent open-source project. It is not affiliated with, endorsed by or sponsored by Amazon Web Services, Amazon.com, Inc. or the Testcontainers project. "AWS" and "Amazon Web Services" are trademarks of Amazon.com, Inc. or its affiliates; they are used here only to say what the project works with.

---

<div align="center">

Maintained by [Seelan Technologies LLC](https://www.seelantech.com)

</div>
